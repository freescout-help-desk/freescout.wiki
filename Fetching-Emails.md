## Diagnosing Fetchings Issues
1. Check `fetching emails` errors in `Manage » Logs`.
1. Check fetchings command logs: `/storage/logs/fetch-emails.log`
1. Make sure that `schedule:run` cron job is [configured](https://github.com/freescout-helpdesk/freescout/wiki/Installation-Guide#10-configuring-cron-jobs) are running.

## Webmail Providers IMAP Configuration

### Gmail
* Protocol: IMAP
* Server: imap.gmail.com
* Port: 993
* Username: your-email@gmail.com
* Password: your-password
* Encryption: SSL

Your "Fetch From" and "Username" **must** be a Gmail address: `your-email@gmail.com`

If you get the following error:
> Error: imap_open(): Couldn't open stream {imap.gmail.com:993/imap/ssl}. Retrying PLAIN authentication after [ALERT] Please log in via your web browser: https://support.google.com/mail/acco;

Allow **Unknown device** at https://myaccount.google.com/u/1/device-activity