## Diagnosing Fetchings Issues
1. Check `fetching emails` errors in `Manage » Logs`.
1. Check fetchings command logs: `/storage/logs/fetch-emails.log`
1. Make sure that [Background Jobs](https://github.com/freescout-helpdesk/freescout/wiki/Background-Jobs) are running.

## Configuring Popular Email Service Providers

### Gmail

* Protocol: IMAP
* Server: imap.gmail.com
* Port: 993
* Username: your-email@gmail.com
* Password: your-password
* Encryption: SSL

**Errors:**
> Error: imap_open(): Couldn't open stream {imap.gmail.com:993/imap/ssl}. Retrying PLAIN authentication after [ALERT] Please log in via your web browser: https://support.google.com/mail/acco;

Allow **Unknown device** at https://myaccount.google.com/u/1/device-activity