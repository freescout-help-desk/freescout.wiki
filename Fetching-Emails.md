## Diagnosing Fetchings Issues
1. Check **Fetching Emails** errors in `Manage » Logs`.
1. Check **fetch-emails.log** in `Manage » Logs » App Logs`.
1. Make sure that `schedule:run` cron job is [configured](https://github.com/freescout-helpdesk/freescout/wiki/Installation-Guide#10-configuring-cron-jobs) are running in `System » Status`

## Fetching from Gmail (G Suite)
* Protocol: IMAP
* Server: imap.gmail.com
* Port: 993
* Username: your-email@gmail.com
* Password: your-password
* Encryption: SSL

**Gmail:**

On https://myaccount.google.com/lesssecureapps enable "Allow less secure apps".

**G Suite:**

When setting up FreeScout to fetch from a **G Suite** account (as opposed to a free Gmail account), do the following to resolve the above error:

1. As G Suite admin in `Security --> Less secure apps` enable **Allow users to manage their access to less secure apps**.
4. As G Suite admin in `Apps --> G Suite --> Settings for Gmail --> End User Access` make sure that **POP and IMAP access** is enabled.
2. While signed in to the G Suite account from which you plan to fetch messages, go to the [less secure apps](https://myaccount.google.com/lesssecureapps) section of the account.
3. Toggle **Allow less secure apps** to turn it on. If this setting is not available, the G Suite admin may have not enabled it. See [this support topic for more information](https://support.google.com/accounts/answer/6010255).
5. In FreeScout, confirm that the "Encryption" dropdown at `Mailbox Settings --> Connection Settings --> Fetching Emails` is set to "SSL" as opposed to "TLS".

### Possible Error #1
> Error: imap_open(): Couldn't open stream {imap.gmail.com:993/imap/ssl}. Retrying PLAIN authentication after [ALERT] Please log in via your web browser: https://support.google.com/mail/acco;

Allow **Unknown device** at https://myaccount.google.com/u/1/device-activity

You may also need to do Google's "Captcha Unlock" (https://accounts.google.com/DisplayUnlockCaptcha) to unblock FreeScout from Gmail if you are getting this error.

If you keep getting this error over and over, make sure you turn on 2FA in your Google account and set up an ["App Specific Password"](https://www.lifewire.com/get-a-password-to-access-gmail-by-pop-imap-2-1171882) for FreeScout. Google seems less likely to block FreeScout using this method.

### Possible Error #2
> imap_open(): Couldn't open stream {imap.gmail.com:993/imap/ssl}. Certificate failure for imap.gmail.com

This happens due to some issues on your hosting provider, just disable `Validate Certificate` option on Fetching page.