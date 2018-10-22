1. [Prerequisites](#1-prerequisites)
1. [Installing Package Dependencies](#2-installing-package-dependencies)
1. [Configuring PHP7](#3-configuring-php7)
1. [Configuring MySQL](#4-configuring-mysql)
1. [Downloading the Application](#5-downloading-the-application)
1. [Installing the Application Environment](#6-configuring-the-application-environment)
1. [Configuring Web Server](#7-configuring-web-server)
    1. [Nginx](#71-nginx) 
    1. [Apache](#72-apache) 
1. [Restarting Services](#8-restarting-services)
1. [Creating Admin User](#9-creating-admin-user)
1. [Configuring Cron Jobs](#10-configuring-cron-jobs)
1. [Checking Installation](#11-checking-installation)
1. [Configuring Application](#12-configuring-application)

## 1. Prerequisites

Prerequisites required to run FreeScout are listed [here](https://github.com/freescout-helpdesk/freescout#requirements). In this tutorial we are going to install FreeScout on Ubuntu 16.04 and use Nginx/Apache as a web server, but you can use any web server you like (Nginx, Apache, IIS, etc).

Before you start installation of the **FreeScout** please make sure to read about [choosing a server](https://github.com/freescout-helpdesk/freescout/wiki/Choosing-a-Server) and [blacklists check](https://github.com/freescout-helpdesk/freescout/wiki/Blacklists-Check) and learn about [sending emails](https://github.com/freescout-helpdesk/freescout/wiki/Sending-Emails). You will also need a mailbox email address which will be used to send outgoing emails and fetch incoming emails, so you need IMAP or POP3 access to this email.

Keep in mind that for the browser **push notifications** to work, **HTTPS** protocol is required.

<img src="https://freescout-helpdesk.github.io/img/screenshots/push.png" width="362" height="82" />

## 2. Installing Package Dependencies

#### Nginx

```
sudo apt-get update
sudo apt remove apache2
sudo apt install nginx
```

#### PHP7

Install PHP7.1 in FPM mode and all required extensions.

```
sudo apt install php7.0 php7.0-mysqli php7.0-fpm php7.0-mbstring php7.0-xml php7.0-imap php7.0-json php7.0-zip
```
Make sure that extensions are also enabled in console version by running: `php -m`

#### MySQL

```
sudo apt install mariadb-server libmysqlclient-dev
```

#### Git

```
sudo apt install git
```



## 3. Configuring PHP7

For FPM we need to fix_pathinfo:

```
echo ‘cgi.fix_pathinfo=0’ >> /etc/php/7.0/fpm/php.ini
```

## 4. Configuring MySQL

Log into the MySQL root administrative account:

```
mysql -u root -p
```

Create FreeScout database and user:

```sql
CREATE DATABASE `freescout` CHARSET utf8mb4 COLLATE utf8mb4_unicode_ci;
GRANT ALL PRIVILEGES ON `freescout`.* TO `freescout`@`localhost` IDENTIFIED BY "XXX";
EXIT;
```

## 5. Downloading the Application

Create the new directory, set permissions (make sure to specify your system user instead of **freescout**):
```
mkdir -p /var/www/html
sudo chown freescout:freescout /var/www/html
cd /var/www/html
```

Download the application using Git:
```
git clone https://github.com/freescout-helpdesk/freescout .
```

This will install the app from `dist` branch with all the composer dependencies included.

If you are planning to use composer and **contribute to the project**, run also the following commands:

```
git pull origin master
git checkout master
```

## 6. Configuring the Application Environment

By default FreeScout comes with a .env.example file. You'll need to rename this file to just .env:

```
sudo cp /var/www/html/.env.example /var/www/html/.env
sudo nano /var/www/html/.env
```

Make sure to update settings with the appropriate values:
```
APP_URL=https://example.com

# Run the following console command to generate the key: php artisan key:generate
# Otherwise application will show the following error: "Whoops, looks like something went wrong"
APP_KEY=

# Uncomment to set timezone: https://github.com/freescout-helpdesk/freescout/wiki/PHP-Timezones
# Otherwise default timezone from php.ini will be used.
#APP_TIMEZONE=

DB_CONNECTION=mysql
DB_HOST=localhost
DB_PORT=3306
DB_DATABASE=freescout
DB_USERNAME=freescout
DB_PASSWORD=XXX
```

Set the application key in `.env` file by running:
```
php artisan key:generate
```

Create a cache file for faster configuration loading and link to storage in your `public` folder:
```
php artisan config:cache
php artisan storage:link
```

> ATTENTION: Every time you are making changes in .env file, in order changes to take an effect you need to run:
> `php artisan config:cache`

Next, we have to run database migrations, which will populate the newly created database with necessary tables:
```
php artisan migrate
```

## 7. Configuring Web Server

We are installing application in `/var/www/html/` (application directory), so server's web root directory must be `/var/www/html/public`. Web server runs as `www-data` user.

The application directory is owned by our system user, **freescout**, and is readable but not writable by the web server.  But there are few directories where the web server must be able to write files. So we are changing the group ownership of the `storage` and `bootstrap/cache` directories to **www-data** (or **apache** for CentOS/RedHat):

```
sudo chgrp -R www-data storage bootstrap/cache
sudo chmod -R ug+rwx storage bootstrap/cache
```

### 7.1 Nginx

Create a new server config file for  by copying over the default file:
```
sudo cp /etc/nginx/sites-available/default /etc/nginx/sites-available/example.com
sudo nano /etc/nginx/sites-enabled/example.com
```

The modified Nginx configuration file will look like this:

```nginx
server {
    listen 80;
    listen [::]:80;

    root /var/www/html/public;
    index index.php index.html index.htm index.nginx-debian.html;

    server_name example.com www.example.com;

    error_log /var/www/html/storage/logs/web-server.log;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }
    location ~ \.php$ {
	try_files $uri =404;
	fastcgi_split_path_info ^(.+\.php)(/.+)$;
	fastcgi_pass unix:/run/php/php7.0-fpm.sock;
	fastcgi_index index.php;
	fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
	include fastcgi_params;
    }
    location ~* \.(?:jpg|jpeg|gif|png|ico|cur|gz|svg|svgz|mp4|ogg|ogv|webm|htc|svg|woff|woff2|ttf)$ {
        expires 1M;
	access_log off;
	add_header Cache-Control "public";
    }
    location ~* \.(?:css|js)$ {
	expires 7d;
	access_log off;
	add_header Cache-Control "public";
    }
    location ~ /\. {
        deny  all;
    }
}
```

### 7.2 Apache

Make sure that Apache **mod_rewrite** is enabled.

Apache virtual host configuration:

```
<VirtualHost *:80>
  ServerName example.com
  DocumentRoot "/var/www/html/public"
  Options Indexes FollowSymLinks
  ErrorLog /var/www/html/storage/logs/web-server.log
  <Directory "/var/www/html/public">
    AllowOverride All
    Require all granted
  </Directory>
</VirtualHost>
```

## 8. Restarting Services

Nginx:
```
nginx -t
service nginx restart
service php7.0-fpm restart
```

Apache:
```
service apache2 restart
service php7.0-fpm restart
```

## 9. Creating Admin User

```
php artisan freescout:create-user
```
This will guide you through setting up a new user for your FreeScout installation. You'll be prompted for a role (make sure to choose “admin”), first and last name, e-mail address and password. You can then use these when you first login.

## 10. Configuring Cron Jobs

Set up a cron task for your SSH user (in our installation example it is **freescout** user). If you don't know how to do it, contact your hosting provider.

```
crontab -e

* * * * * php /var/www/html/artisan schedule:run >> /dev/null 2>&1
```

Make sure to replace `/var/www/html/` with the path your installation. On some shared hostings you may need to specify full path to the PHP executable (for example, `/usr/local/bin/php-7.0`)

## 11. Checking Installation

Open and check your FreeScout installation at https://example.com

> If you are receiving the following error message upon logging in:
> ```
> file_put_contents(/var/www/html/storage/framework/cache/data/): failed to open stream: no such file or directory
> ```
> just run again the following commands:
> ```
> sudo chgrp -R www-data storage bootstrap/cache
> sudo chmod -R ug+rwx storage bootstrap/cache
> ```

Make sure that your system configuration is fine in `Manage » System`

If you get any errors, check log files in `/var/www/html/storage/logs`

You can also enable debugging to see error messages in your browser by uncommenting the following in `.env` file (_don't forget to remove it when you finish debugging_):
```
APP_DEBUG=true
```

## 12. Configuring Application

Go to `Manage » Settings » Mail Settings` and configure mail settings for sending system notifications to admin and invitation emails to users.