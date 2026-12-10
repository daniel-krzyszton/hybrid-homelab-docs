# Runbook: Nginx 403 Forbidden

## Root Cause
Missing read/execute permissions on web root directory.

## Fix
chmod 755 /var/www/html
