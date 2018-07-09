There are 3 approaches to send outgoing emails:
* Send emails from the server where FreeScout is installed (via PHP's `mail()` function or sendmail).
* Set up your own SMTP server and use it to send emails (for example [Postal](https://github.com/atech/postal)).
* Use one of the email service providers to send emails (Amazon SES, Mailgun, SendGrid, etc).

## FreeScout Email Sending Methods 

**FreeScout** provides out of the box the following methods of sending emails to customers and support agents:
* PHP's `mail()` function - emails are sent from your server.
* Sendmail - emails are sent from your server.
* SMTP - emails are sent from your SMTP server or by email service provider.

## Email Service Providers
You are free to use any of the existing email delivery services:
* [Amazon SES](https://aws.amazon.com/ses/pricing/) - if your are using their EC2 server you get free 62,000 emails sent per month, and $0.10 per 1,000 emails sent thereafter.
* [Mailgun](https://www.mailgun.com) - 10,000 free emails sent per month.
* [SendinBlue](https://www.sendinblue.com/?tap_a=30591-fb13f0&tap_s=294678-0b81e5) - 300 free emails sent per day (9,000 per month)
* [SendGrid](https://sendgrid.com) - 100 free emails sent per day (3,000 per month).
* etc.

Just sign up with them, configure your domain and enter SMTP connection settings in your FreeScout installation under `Manage » Mailboxes » Connection Settings`