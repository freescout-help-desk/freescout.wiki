You may have two issues of two kinds:
1) Emails are not sent.
2) Emails are sent but not delivered to the recipient (in this case see [Delivery Issues](https://github.com/freescout-helpdesk/freescout/wiki/Delivery-Issues)

## If emails are not sent

1. Check `sending emails` errors in `Manage » Logs`.
1. Make sure that you have all the required PHP extensions enabled in `Manage » System » PHP`
1. Check your mail driver's logs according to the sending method specified for the mailbox (in `Connection Settings`):
    * PHP's mail() function: `/var/log/mail.log` or `/var/log/exim4/mainlog`
    * Sendmail: `/var/log/mail.log`
    * SMTP: see your SMTP server logs
    * Email Service Provider: see your Email Service Provider's logs
3. Make sure that [Background Jobs](https://github.com/freescout-helpdesk/freescout/wiki/Background-Jobs) are running.

## Send email rate limits for webmail providers
If you are using one of the webmail providers as your mailbox email, the following limitations are applied:
* **Gmail**: 100-150 emails per day
* **Yahoo**: 500 recipients per day
* **Hotmail / Live / Outlook**: 100 emails per day