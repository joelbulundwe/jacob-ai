# Example Runbook: Restart a Web Server

This runbook is made up. It only shows the format.

## Purpose

Bring a website back after its web server stops responding.

## Environment

| Role | Address |
|---|---|
| Web server | `<WEB_SERVER_IP>` |

## Steps

1. Check the service: `systemctl status nginx`
2. Test the configuration: `sudo nginx -t`
3. Reload it: `sudo systemctl reload nginx`
4. Open the site and confirm it loads.

## If that does not work

Read the newest lines of the error log before changing anything.
