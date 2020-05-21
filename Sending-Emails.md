1. [FreeScout Email Sending Methods](#1-freescout-email-sending-methods)
1. [Email Delivery Services](#2-email-delivery-services-overview)
1. [Email Service Providers (ESP)](#3-email-service-providers-esp-overview)

## Introduction 

Each mailbox in FreeScout has an **email address**. This email is set as a sender for all outgoing emails sent to customers and support agents.

There are 3 main approaches for sending emails:
* Send emails from the server where FreeScout is installed (via `PHP's mail() function` or `sendmail`).
* Set up your own SMTP server and use it to send emails (for example [Postal](https://github.com/atech/postal)).
* Use one of the [email delivery services](#email-delivery-services) (SendGrid, SendinBlue, Mailgun, etc) or [email service providers](#email-service-providers-esp) (Gmail, G Suite, Office 365, Yahoo, Hotmail, etc.) to send emails. Popular email service providers do have some [limitations](#send-rate-limits-for-email-service-providers) on amount of emails sent per day, so keep this in mind.

## 1. FreeScout Email Sending Methods 

**FreeScout** provides out of the box the following methods of sending emails to customers and support agents:
* `PHP's mail() function` — emails are sent directly from your server.
* `Sendmail` — emails are sent from your server.
* `SMTP` — emails are sent via SMTP by email service provider (Gmail, Yahoo, Hotmail, etc.) or by email delivery service (Mailgun, SendGrid, etc).

## 2. Email Delivery Services Overview
You are free to use any of the existing email delivery services to send emails from FreeScout:
* [Elastic Email](https://elasticemail.com/account#/create-account?r=bc0975e9-3d6b-462f-be7c-629e7672a4a8) — 150,000 free emails per month (5,000 per day), requires to specify your company address in each outgoing email.
* [Amazon SES](https://aws.amazon.com/ses/pricing/) — If your are using their [EC2 server](https://aws.amazon.com/ec2/) you get free 62,000 emails sent per month, and $0.10 per 1,000 emails sent thereafter.
* [Mailgun](https://www.mailgun.com) — 10,000 free emails per month.
* [SendinBlue](https://www.sendinblue.com/?tap_a=30591-fb13f0&tap_s=294678-0b81e5) — 9,000 free emails per month (300 per day).
* [Mailjet](https://www.mailjet.com/?tap_a=25852-4bddf6&tap_s=545617-55177a&aff=545617-55177a) — 6,000 free emails per month (200 per day).
* [SendGrid](https://sendgrid.com) — 6,000 free emails per month (100 per day).
* etc.

Just sign up with any email delivery service and fill out SMTP connection settings in your FreeScout installation under `Manage » Mailboxes » Connection Settings`

#### Amazon SES

* Regions and Amazon SES: https://docs.aws.amazon.com/ses/latest/DeveloperGuide/regions.html

* Obtaining Amazon SES SMTP Credentials: https://docs.aws.amazon.com/ses/latest/DeveloperGuide/smtp-credentials.html

* Configuring SPF-record for the domain: https://docs.aws.amazon.com/ses/latest/DeveloperGuide/spf.html

SMTP server: https://docs.aws.amazon.com/ses/latest/DeveloperGuide/smtp-connect.html

SMTP Port: 465 ([How to open access to external hosts on Amazon instance](https://serverfault.com/questions/377093/ec2-instance-is-blocking-all-outbound-connections-how-to-diagnose-fix))

Encryption: SSL

## 3. Email Service Providers (ESP) Overview

### Send Rate Limits for Email Service Providers
* **[G Suite](https://gsuite.google.com/intl/en_sg/pricing.html)** (paid, [free for nonprofits](https://www.google.com/nonprofits/offerings/apps-for-nonprofits/)): 3000 unique recipients per day (10 000 with relay configured).
* **[Microsoft Office 365 Echange](https://www.microsoft.com/en-ww/microsoft-365/exchange/exchange-online)** (paid, [free for nonprofits](https://www.microsoft.com/en/microsoft-365/nonprofit/office-365-nonprofit)): 10 000 emails per day.
* **[Yandex.Connect](https://connect.yandex.com/pricing/connect)** (free, unlimited inbox space): 3000 emails per day
* **Gmail**: 100-150 emails per day.
* **Yahoo**: 500 recipients per day.
* **Hotmail / Live / Outlook**: 100 emails per day.

### SMTP Configuration

#### Gmail
* SMTP Server: smtp.gmail.com
* Port: 465
* Username: example@gmail.com
* Encryption: SSL

Enable less secure apps [here](https://myaccount.google.com/lesssecureapps?pli=1). More info [here](https://github.com/freescout-helpdesk/freescout/wiki/Fetching-Emails#fetching-from-gmail-g-suite)

#### G Suite
* SMTP Server: smtp.gmail.com
* Port: 465
* Username: example@gmail.com
* Encryption: SSL

Enable 2-Step Verification, create an App Password and use it in FreeScout ([read more](https://github.com/freescout-helpdesk/freescout/wiki/Connect-G-Suite-to-FreeScout)). After G Suite enforces [oAuth 2.0 authentication](https://github.com/freescout-helpdesk/freescout/issues/390), App Passwords will continue to work.

#### Microsoft Office 365 Exchange
* SMTP Server: smtp.office365.com
* Port: 587
* Username: example@gmail.com
* Encryption: TLS

Create and use an [App Password](https://github.com/freescout-helpdesk/freescout/wiki/Connect-Microsoft-Office-365-Exchange-to-FreeScout).

#### Yandex.Connect Mail
* SMTP Server: smtp.yandex.com
* Port: 465
* Username: example@domain.com
* Encryption: SSL

More info [here](https://yandex.com/support/mail/mail-clients.html)