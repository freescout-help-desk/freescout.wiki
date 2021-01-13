## IMAP Folders
Make sure NOT to fetch emails from `INBOX.Sent` kind of folders, as it will lead to [unexpected issues](https://github.com/freescout-helpdesk/freescout/issues/984).

## Troubleshooting Fetching Issues
1. Check **Fetching Emails** errors in `Manage » Logs`.
1. Check **fetch-emails.log** in `Manage » Logs » App Logs`.
1. Make sure that `schedule:run` cron job is [configured](https://github.com/freescout-helpdesk/freescout/wiki/Installation-Guide#10-configuring-cron-jobs) are running in `System » Status`. Some shared hostings may require to specify full path to the PHP executable (for example, `/usr/local/bin/php-7.2`).
1. If emails are still not being fetched try to add to add the following cron job:
```
crontab -u www-data -e

* * * * * php /var/www/html/artisan freescout:fetch-emails >> /dev/null 2>&1
```

## G Suite
* Protocol: IMAP
* Server: imap.gmail.com
* Port: 993
* Username: your-email@gmail.com
* Password: [App-Specific Password](https://github.com/freescout-helpdesk/freescout/wiki/Connect-G-Suite-to-FreeScout)
* Encryption: SSL

1. As G Suite admin in [Apps --> G Suite --> Settings for Gmail --> End User Access](https://admin.google.com/u/1/ac/apps/gmail/enduseraccess?hl=en) make sure that **POP and IMAP access** is enabled.
2. Enable 2-Step Verification, create an App Password and use it in FreeScout ([read more](https://github.com/freescout-helpdesk/freescout/wiki/Connect-G-Suite-to-FreeScout)). After G Suite enforces [oAuth 2.0 authentication](https://github.com/freescout-helpdesk/freescout/issues/390), App Passwords will continue to work.
3. Log in as a user in Gmail and enable IMAP in `Settings --> Forwarding and POP/IMAP`.
4. In FreeScout, confirm that the "Encryption" dropdown at `Mailbox Settings --> Connection Settings --> Fetching Emails` is set to "SSL" as opposed to "TLS".

## Gmail
* Protocol: IMAP
* Server: imap.gmail.com
* Port: 993
* Username: your-email@gmail.com
* Password: your-password
* Encryption: SSL

On https://myaccount.google.com/lesssecureapps enable "Allow less secure apps".

**Possible Error #1**
> Error: imap_open(): Couldn't open stream {imap.gmail.com:993/imap/ssl}. Retrying PLAIN authentication after [ALERT] Please log in via your web browser: https://support.google.com/mail/acco;

Allow **Unknown device** at https://myaccount.google.com/u/1/device-activity

You may also need to do Google's "Captcha Unlock" (https://accounts.google.com/DisplayUnlockCaptcha) to unblock FreeScout from Gmail if you are getting this error.

If you keep getting this error over and over, make sure you turn on 2FA in your Google account and set up an ["App Specific Password"](https://www.lifewire.com/get-a-password-to-access-gmail-by-pop-imap-2-1171882) for FreeScout. Google seems less likely to block FreeScout using this method.

**Possible Error #2**
> imap_open(): Couldn't open stream {imap.gmail.com:993/imap/ssl}. Certificate failure for imap.gmail.com

This happens due to some issues on your hosting provider, just disable `Validate Certificate` option on Fetching page.

## Microsoft 365 Office Exchange
* Protocol: IMAP
* Server: outlook.office365.com
* Port: 993
* Encryption: SSL

Follow [this](https://github.com/freescout-helpdesk/freescout/wiki/Connect-Microsoft-Office-365-Exchange-to-FreeScout) instruction for OAuth.

## Yandex.com
* Protocol: IMAP
* Server: imap.yandex.com
* Port: 993
* Encryption: SSL