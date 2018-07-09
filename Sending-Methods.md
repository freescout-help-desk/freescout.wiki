There are 3 ways to send outgoing emails to customers and support agents:
* Send emails from the server where FreeScout is installed (via PHP's mail() function or sendmail).
* Set up your own SMTP server and use it to send emails (for example [Postal](https://github.com/atech/postal)).
* Use one of the email service providers (Amazon SES, Mailgun, SendGrid, etc)

FreeScout provides out of the box the following methods of sending outgoing emails to customers and support agents:
* PHP's mail() function
* Sendmail
* SMTP

## Email Service Providers
You are free to use any of the existing email delivery services:
* [Amazon SES](https://aws.amazon.com/ses/pricing/) (If your are using their EC2 server you get free 62,000 emails sent per month, and $0.10 per 1,000 emails sent thereafter)
* [Mailgun](https://www.mailgun.com) (10,000 free emails sent per month)
* [SendGrid](https://sendgrid.com) (100 free emails sent per day)
* etc

Just sign up with them, configure your domain and enter SMTP connection settings in your FreeScout installation under `Manage » Mailboxes » Connection Settings`