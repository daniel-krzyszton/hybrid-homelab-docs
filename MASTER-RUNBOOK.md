# MASTER RUNBOOK: Infrastruktura Sieciowa, Windows Server, Rocky Linux, Git i Podstawy SOC
**Środowisko:** VMware Workstation | **Domena:** `lab.wsei.local` | **Sieć:** `192.168.117.0/24` (Brama/NAT: `192.168.117.2`)

---

## 0. Architektura Laboratorium i Mapa Snapshotów

| Maszyna | System operacyjny | Rola w sieci | Adres IP | Nazwa DNS (FQDN) |
| :--- | :--- | :--- | :--- | :--- |
| **`DC01`** | Windows Server 2022 | Domain Controller, AD DS, DNS, File Server | `192.168.117.10` | `dc01.lab.wsei.local` |
| **`CLIENT01`** | Windows 11 | Stacja robocza admina / użytkownika domenowego (`C:\homelab-docs`) | DHCP (`192.168.117.x`) | `client01.lab.wsei.local` |
| **`SRV01-Rocky9`** | Rocky Linux 9 | Serwer aplikacyjny / WWW (Nginx), SSH | `192.168.117.20` | `srv01.lab.wsei.local` / `intranet.lab.wsei.local` |

### Historia punktów kontrolnych (Snapshots)
* `01_Clean_Install` — czyste instalacje systemów przed konfiguracją ról.
* `02_AD_DNS_DomainJoin` — skonfigurowany kontroler domeny `DC01` i dołączony `CLIENT01`.
* `03_GPO_And_Users` — utworzona struktura OU (`Firma_WSEI`), konta użytkowników i pierwsze polityki GPO.
* `04_FileServer_And_RockyLinux` — serwer plików z mapowaniem dysków przez GPO oraz wpięty do sieci i DNS serwer `SRV01-Rocky9` z dostępem SSH po kluczach `Ed25519`.
* `05_Intranet_Logs_And_Permissions` — wdrożony serwer WWW Nginx, otwarty firewall, skonfigurowany Intranet (`intranet.lab.wsei.local`), opanowane uprawnienia `chmod` i analiza logów.
* `06_Git_Documentation_Workflow` — zainstalowany Git na `CLIENT01`, podpięte repozytorium GitHub (`hybrid-homelab-docs`) oraz wdrożony obieg dokumentacji Runbooków.

---

## Moduł 1: Windows Server — Active Directory, DNS i File Server

### 1.1 Struktura Active Directory (`dsa.msc`)
* **Organizational Units (OU):** `Firma_WSEI` $\rightarrow$ podfoldery `Uzytkownicy`, `Komputery`, `Grupy`.
* **Zasada AGDLP (Dobre praktyki uprawnień):**
  * **A**ccounts (Konta użytkowników: `j.kowalski`, `a.nowak`, `t.zielinski`) dodajemy do $\rightarrow$
  * **G**lobal Security Groups (Grupy działowe: `G_Ksiegowosc`, `G_IT`) $\rightarrow$ którym nadajemy uprawnienia do zasobów. *Nigdy nie nadajemy uprawnień pojedynczym użytkownikom bezpośrednio na folderach!*
* **Weryfikacja tokenu użytkownika na stacji roboczej (`CLIENT01`):**
  * `whoami` — sprawdza aktualnie zalogowanego użytkownika (`lab\t.zielinski`).
  * `whoami /groups` — wyświetla wszystkie grupy bezpieczeństwa załadowane do bieżącego tokenu sesji (jeśli grupy brakuje po dodaniu w AD, użytkownik musi się wylogować i zalogować ponownie).
  * `echo %logonserver%` — sprawdza, który kontroler domeny uwierzytelnił sesję (lub czy zadziałało logowanie z lokalnej pamięci podręcznej *Cached Credentials*, gdy `DC01` jest wyłączony).

### 1.2 Zasada Dwóch Zamków: Uprawnienia Share vs NTFS
Dostęp sieciowy do folderu na serwerze plików zawsze przechodzi przez dwie niezależne bariery (system wybiera **bardziej restrykcyjną** z nich):
1. **Zamek 1 — Uprawnienia udziału sieciowego (*Share Permissions*):**
   * Brama wejściowa przez sieć (SMB).
   * Ustawienie standardowe: usuwamy `Everyone`, dodajemy **`Authenticated Users`** z prawem **`Full Control`** (pełna kontrola na bramie, właściwe cięcie robimy na dysku).
2. **Zamek 2 — Uprawnienia systemu plików (*NTFS Permissions*):**
   * Właściwy sejf na dysku (działa zarówno lokalnie, jak i przez sieć).
   * Procedura izolacji folderu (np. `C:\Dane_Ksiegowosc`, `C:\Dane_IT`):
     1. *Properties* $\rightarrow$ *Security* $\rightarrow$ *Advanced* $\rightarrow$ **`Disable inheritance`** (*Convert inherited permissions into explicit permissions*).
     2. Usuwamy ogólne grupy `Users` / `Authenticated Users`.
     3. Dodajemy wyłącznie dedykowaną grupę działową (np. `G_Ksiegowosc` lub `G_IT`) z uprawnieniem **`Modify`** (odczyt, zapis, edycja, usuwanie plików — bez prawa zmiany uprawnień i przejmowania własności).

### 1.3 Group Policy (`gpmc.msc`) — Automatyzacja i Item-Level Targeting
* **Polityka:** `GPO_Mapowanie_Dyskow` podlinkowana do OU `Firma_WSEI`.
* **Ścieżka konfiguracji:** *User Configuration* $\rightarrow$ *Preferences* $\rightarrow$ *Windows Settings* $\rightarrow$ *Drive Maps* $\rightarrow$ *New Mapped Drive*.
* **Mapowanie z jednym wspólnym GPO dla wielu działów (*Item-Level Targeting*):**
  * Dysk `Z:` (`\\DC01\Dane_Ksiegowosc`) $\rightarrow$ zakładka *Common* $\rightarrow$ *Item-level targeting* $\rightarrow$ *New Item* $\rightarrow$ *Security Group* $\rightarrow$ `LAB\G_Ksiegowosc`.
  * Dysk `I:` (`\\DC01\Dane_IT`) $\rightarrow$ zakładka *Common* $\rightarrow$ *Item-level targeting* $\rightarrow$ *New Item* $\rightarrow$ *Security Group* $\rightarrow$ `LAB\G_IT`.
* **Wymuszanie i diagnostyka GPO na kliencie:**
  * `gpupdate /force` — wymusza natychmiastowe pobranie i odświeżenie polityk z `DC01`.
  * `gpresult /r` — raportuje, które obiekty GPO faktycznie zastosowały się dla komputera i zalogowanego użytkownika (*Applied Group Policy Objects*).

### 1.4 Serwer DNS (`dnsmgmt.msc`)
* **Forward Lookup Zones (`lab.wsei.local`)** — tłumaczy nazwy domenowe na adresy IP (rekordy typu **Host (A)**):
  * `dc01` $\rightarrow$ `192.168.117.10`
  * `srv01` $\rightarrow$ `192.168.117.20`
  * `intranet` $\rightarrow$ `192.168.117.20`
* **Diagnostyka DNS z wiersza poleceń:**
  * `nslookup intranet.lab.wsei.local` — odpytuje serwer DNS i pokazuje, jaki adres IP zwraca dla danej nazwy.
  * `ipconfig /flushdns` — czyści lokalną pamięć podręczną DNS na stacji Windows.

---

## Moduł 2: Rocky Linux 9 — Sieć, SSH, Usługi, Firewall i Uprawnienia

### 2.1 Konfiguracja statycznego adresu IP (`nmcli` — NetworkManager)
Zmiany wprowadzane przez `nmcli connection modify` zapisują się na stałe w plikach profili sieciowych na dysku (`/etc/NetworkManager/system-connections/`).

* `nmcli connection show` — wyświetla listę interfejsów i nazwę aktywnego profilu (np. `ens160`).
* `nmcli connection modify ens160 ipv4.addresses 192.168.117.20/24` — ustawia statyczne IP i maskę podsieci (`/24` = `255.255.255.0`).
* `nmcli connection modify ens160 ipv4.gateway 192.168.117.2` — ustawia bramę domyślną (*Default Gateway* — wyjście na świat).
* `nmcli connection modify ens160 ipv4.dns 192.168.117.10` — wskazuje nasz serwer `DC01` jako główny serwer DNS.
* `nmcli connection modify ens160 ipv4.method manual` — wyłącza DHCP (`auto`) i przełącza kartę w tryb ręczny (`manual`).
* `nmcli connection up ens160` — przeładowuje profil i aktywuje nowe ustawienia w pamięci RAM.
* `ip a` / `ip r` — weryfikacja przypisanego IP (`ip address`) oraz tablicy routingu i bramy (`ip route`).

### 2.2 Uwierzytelnianie SSH bez hasła (Kryptografia asymetryczna `Ed25519`)
* **Zasada działania:** Klucz prywatny (`id_ed25519`) zostaje **wyłącznie na komputerze klienta** (`C:\Users\<user>\.ssh\`), natomiast klucz publiczny (`id_ed25519.pub`) trafia na serwer docelowy (`~/.ssh/authorized_keys`).
* **Generowanie pary kluczy na `CLIENT01`:**
  * `ssh-keygen -t ed25519`
    * `-t ed25519` (*type*) — nowoczesny, szybki i bezpieczny algorytm krzywych eliptycznych.
* **Instalacja klucza publicznego na `SRV01-Rocky9` i wymagane uprawnienia:**
  * Katalog `~/.ssh` musi mieć prawa **`700`** (`drwx------`), a plik `~/.ssh/authorized_keys` prawa **`600`** (`-rw-------`) — w przeciwnym razie demon `sshd` odrzuci klucz ze względów bezpieczeństwa.
* **Połączenie zdalne:**
  * `ssh root@srv01` — loguje bezpośrednio na serwer Linux po krótkiej nazwie DNS bez pytania o hasło.

### 2.3 Zarządzanie pakietami (`dnf`) i usługami (`systemd` / `systemctl`)
* `dnf install -y nginx` — instaluje serwer WWW Nginx z oficjalnych repozytoriów (`-y` automatycznie potwierdza instalację).
* **Zasada RAM vs Dysk (*Persistence*):**
  * `systemctl start nginx` — uruchamia usługę **teraz w pamięci RAM** (nie przetrwa restartu).
  * `systemctl enable nginx` — wpisuje usługę do autostartu **na dysku** (uruchomi się przy następnym starcie systemu).
  * `systemctl enable --now nginx` — **komenda łączona**: uruchamia teraz w RAM oraz zapisuje w autostarcie na dysku.
  * `systemctl status nginx` — sprawdza aktualny status procesu (`active (running)`), wyjście klawiszem `q`.

### 2.4 Zapora sieciowa Linuxa (`firewalld`)
* `firewall-cmd --add-service=http --permanent` — dodaje regułę przepuszczającą ruch HTTP (port TCP `80`) i zapisuje ją na stałe na dysku (`--permanent`).
* `firewall-cmd --reload` — ładuje zapisane reguły z dysku do aktywnej pamięci RAM zapory.
* `firewall-cmd --list-all` — wyświetla aktywną strefę (`public`), przypisane interfejsy oraz listę otwartych usług (`cockpit dhcpv6-client http ssh`).

### 2.5 Struktura katalogów Linuxa (FHS) i uprawnienia (`chmod`)
* **Kluczowe katalogi:**
  * `/etc/` — wszystkie pliki konfiguracyjne systemu i usług (np. `/etc/nginx/nginx.conf`).
  * `/var/log/` — logi systemowe, aplikacyjne i bezpieczeństwa.
  * `/usr/share/nginx/html/` — katalog główny serwera WWW (*Document Root*), w którym leży plik `index.html`.
* **System ósemkowy `chmod` (wagi bitów: `r` = 4, `w` = 2, `x` = 1):**
  * Układ: `[Właściciel (User)] [Grupa (Group)] [Reszta świata (Others)]`.
  * **`755` (`rwxr-xr-x`)** — standard dla katalogów (np. `/usr/share/nginx/html`). Dla katalogu `x` oznacza prawo **wejścia do środka (*traverse*)**, a `r` prawo wyświetlenia listy plików.
  * **`644` (`rw-r--r--`)** — standard dla zwykłych plików (np. `index.html`). Właściciel edytuje (`rw-`), grupa i inni mogą tylko czytać (`r--`).
  * **`600` (`rw-------`)** — pliki tajne (klucze SSH, hasła) — brak dostępu dla kogokolwiek poza właścicielem.
  * **`750` (`rwxr-x---`)** — folder współdzielony dla konkretnej grupy (brak dostępu dla reszty systemu).
* **Diagnostyka uprawnień:**
  * `ls -la /usr/share/nginx/html` — wyświetla szczegółową listę wszystkich plików (łącznie z ukrytymi `.`) wraz z uprawnieniami i właścicielem.
  * `ls -ld /usr/share/nginx/html` — wyświetla uprawnienia **samego katalogu** (`-d`), a nie jego zawartości.

---

## Moduł 3: Analiza Logów i Podstawy Bezpieczeństwa (Admin & SOC Level 1)

### 3.1 Kluczowe pliki logów w Rocky Linux 9
* `/var/log/nginx/access.log` — historia wszystkich żądań HTTP do serwera WWW (adres IP klienta, znacznik czasu, metoda `GET`, kod statusu: `200` OK, `403` Forbidden, `404` Not Found).
* `/var/log/nginx/error.log` — błędy silnika Nginx (np. brak uprawnień do odczytu pliku).
* `/var/log/secure` — logi uwierzytelniania i eskalacji uprawnień (każda próba logowania przez `ssh`, użycie `sudo`, zmiana haseł).

### 3.2 Narzędzia do podglądu i filtrowania logów
* `tail -f /var/log/nginx/access.log`
  * Wyświetla końcówkę pliku i śledzi go **na żywo** (`-f` = *follow*) w czasie rzeczywistym. Wyjście: `Ctrl + C`.
* `grep "403" /var/log/nginx/access.log`
  * Wyszukuje i wypisuje z pliku wszystkie linijki zawierające wzorzec `"403"`.
* `grep "Accepted" /var/log/secure`
  * Filtruje udane logowania SSH i pozwala odróżnić metodę uwierzytelniania:
    * `Accepted publickey` — bezpieczne logowanie kluczem kryptograficznym.
    * `Accepted password` — logowanie hasłem (w środowisku produkcyjnym na koncie `root` traktowane jako sygnał ostrzegawczy).

---

## Moduł 4: Kontrola Wersji i Dokumentacja (Git & GitHub na `CLIENT01`)

### 4.1 Jednorazowa konfiguracja środowiska (Setup)
* `git config --global user.name "Imie Nazwisko"` — ustawia autora commitów (`--global` = dla całego konta użytkownika w systemie).
* `git config --global user.email "email@domena.pl"` — przypisuje adres e-mail powiązany z kontem GitHub.
* `git init` — inicjuje nowe, puste repozytorium Git w bieżącym katalogu (`C:\homelab-docs`).
* `git remote add origin <URL>` / `git remote set-url origin <URL>` — przypisuje lub nadpisuje zdalny adres serwera GitHub pod skrótem `origin`.
* `git branch -M main` — wymusza zmianę nazwy głównej gałęzi na `main` (`-M` = *Move/force-rename*).
* `git push -u origin main` — pierwsza wysyłka na serwer z zapamiętaniem powiązania (`-u` = *upstream*).

### 4.2 Codzienny cykl publikacji Runbooków (3 kroki rutynowe)
1. `git status` — diagnostyka: pokazuje, jakie pliki zostały utworzone lub zmodyfikowane.
2. `git add .` — pakuje wszystkie zmiany z bieżącego folderu i podfolderów (`.`) do poczekalni (*Staging Area*).
3. `git commit -m "Opis zmiany"` — tworzy lokalny punkt zapisu w historii z opisem (`-m` = *message*).
4. `git push` — wysyła zatwierdzone commity do zdalnego repozytorium na GitHubie (`origin/main`).
5. `git log --oneline` — weryfikacja historii commitów w skróconym, jednoliniowym widoku.

---

## Moduł 5: Słownik Branżowy PL $\leftrightarrow$ EN (IT)

| Termin angielski (IT) | Znaczenie i kontekst praktyczny |
| :--- | :--- |
| **Domain Controller (DC)** | Kontroler domeny — serwer zarządzający tożsamością, kontami i politykami w sieci Windows. |
| **Organizational Unit (OU)** | Jednostka organizacyjna w AD — kontener grupujący użytkowników/komputery pod kątem GPO. |
| **Group Policy Object (GPO)** | Obiekt zasad grupy — centralne narzędzie konfiguracji i automatyzacji ustawień w domenie. |
| **Inheritance** | Dziedziczenie uprawnień z folderu nadrzędnego na podfoldery i pliki (Windows NTFS). |
| **Item-Level Targeting** | Warunkowe nakładanie ustawienia GPO (np. tylko dla członków konkretnej grupy bezpieczeństwa). |
| **Cached Credentials** | Poświadczenia zapisane w pamięci podręcznej stacji — pozwalają zalogować się offline bez `DC01`. |
| **Default Gateway** | Brama domyślna — adres routera, przez który ruch wychodzi poza lokalną podsieć. |
| **Daemon / Service** | Usługa systemowa działająca w tle (np. `sshd`, `nginx`). |
| **Persistence** | Trwałość — utrzymanie ustawienia lub działania usługi po restarcie maszyny. |
| **Package Manager** | Menedżer pakietów — narzędzie instalujące i aktualizujące oprogramowanie z repozytoriów (`dnf`). |
| **Traverse (`x` bit)** | Prawo przejścia przez katalog w Linuxie (wymagane, aby dostać się do plików wewnątrz). |
| **Access Denied / 403 Forbidden** | Odmowa dostępu (odpowiednio na poziomie systemu plików lub serwera WWW). |
| **Repository (`repo`)** | Repo — katalog projektu śledzony przez system kontroli wersji Git (lokalnie lub na GitHubie). |
| **Staging Area** | Poczekalnia w Gicie — miejsce, do którego trafiają pliki po `git add` przed wykonaniem `git commit`. |
| **Commit** | Migawka (punkt zapisu) zmian w historii repozytorium opatrzona unikalnym identyfikatorem i opisem. |
| **Upstream (`-u`)** | Zdalna gałąź powiązana z naszą lokalną gałęzią (pozwala używać skróconego `git push`). |

## 6. Diagnostyka Warstwowa Sieci (4-Piętrowy Model L1) & Szybkie Naprawy Windows

### 4-Piętrowa Diagnostyka Sieci (od dołu do góry — zatrzymujemy się na pierwszym błędzie)
1. **Piętro 1 — Konfiguracja lokalna klienta (IP / Brama / DNS):**
   * Komenda: `ipconfig /all`
   * Cel: sprawdzenie, czy klient ma poprawny adres IP (`192.168.117.x`), bramę oraz DNS (`192.168.117.10`), czy adres awaryjny APIPA (`169.254.x.x`).
2. **Piętro 2 — Łączność sieciowa po IP (ICMP):**
   * Komenda: `ping 192.168.117.20`
   * Cel: weryfikacja trasy i osiągalności hosta po samym numerze IP (bez udziału DNS).
3. **Piętro 3 — Rozwiązywanie nazw (DNS):**
   * Komenda: `nslookup intranet.lab.wsei.local`
   * Cel: bezpośrednie odpytanie serwera DNS (`DC01`) o rekord **Host (A)**; w razie nieaktualnych wpisów u klienta: `ipconfig /flushdns`.
4. **Piętro 4 — Port usługi / Aplikacja:**
   * Komenda (PowerShell): `Test-NetConnection 192.168.117.20 -Port 80`
   * Cel: sprawdzenie, czy docelowa usługa (np. `nginx` na porcie `80`) nasłuchuje i nie jest blokowana przez zaporę (`firewalld`).

### Szybkie Naprawy Windows (Help Desk L1)
* **Zablokowana kolejka wydruku:** zatrzymać usługę `Print Spooler` (`spooler`), wyczyścić zawartość katalogu `C:\Windows\System32\spool\PRINTERS`, uruchomić usługę ponownie.
* **Odświeżenie grup w tokenie użytkownika po zmianach w AD:** `gpupdate /force`, weryfikacja przez `whoami /groups`, a następnie pełne wylogowanie i ponowne zalogowanie (`Logoff` / `Logon`).