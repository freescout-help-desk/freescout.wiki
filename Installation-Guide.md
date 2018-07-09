## Choose Server

FreeScout can be ran on any hosting which allows to use PHP7, even on a shared hosting (for example [DreamHost](https://mbsy.co/mVSLc)).

If you are planning to provide support via FreeScout to customers with Chinese emails (qq.com for example), it is highly recommended to set up your server closer to China, as qq.com may simply reject emails sent from servers located far from China with "550 Ip frequency limited" error message.

So if you are using [DigitalOcean]() or [Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html) you can get a server in Singapore and most likely your server will be able to send emails to qq.com. If using Amazon EC2 you also will be able to send 62,000 emails per month for free with Amazon SES (https://aws.amazon.com/ses/pricing/) and $0.10 per 1,000 emails sent thereafter.

## Blacklists Check

Make sure that server's IP from which you are going to send emails is not blacklisted by email blacklists. If you are sending emails from FreeScout via PHP's mail() function or sendmail, you need to check your server's IP address. If you are sending via SMTP, you need to check SMTP's server IP address.

You can check IP against blacklists using the following tools:
* https://www.whatismyip.com/blacklist-check/
* https://www.dnsbl.info/dnsbl-database-check.php
* https://whatismyipaddress.com/blacklist-check
* https://www.webiron.com/i/ (There should be no any errors in BLACKLIST STATUS section)
* [HetrixTools](https://hetrixtools.com/661050.html) (You can also configure permanent monitoring of up to 3 IPs for free with HetrixTools)

If any of blacklists says that IP is listed in **dnsbl.spfbl.net** or **UCEPROTECTL3**, just ignore it, you still will be able to send emails without any problems.

If your server is blacklisted, just recreate an instance/droplet to get a new IP address and check again.