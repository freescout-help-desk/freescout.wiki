Before you start installation of the **FreeScout** please make sure to read about [choosing a server](https://github.com/freescout-helpdesk/freescout/wiki/Choosing-a-Server) and [blacklists check](https://github.com/freescout-helpdesk/freescout/wiki/Blacklists-Check) and learn about [sending methods](https://github.com/freescout-helpdesk/freescout/wiki/Sending-Methods).

1. [Installing Packages](#installing-packages)

## Prerequisites

Prerequisites required to run FreeScout are listed [here](https://github.com/freescout-helpdesk/freescout#requirements). In this tutorial we are going to install FreeScout on Ubuntu 16.04 and use Nginx as a web server, but you can use any web server you like (Nginx, Apache, IIS, etc).

## 1. Installing Package Dependencies

### Nginx

```
sudo apt-get update
sudo apt remove apache2
sudo apt install nginx
```

### PHP7

Install PHP7.1 in FPM mode and all required extensions.

```
sudo apt install php7.0 php7.0-mysql php7.0-fpm php7.0-mbstring php7.0-xml
```

### MySQL

```
sudo apt install mariadb-server libmysqlclient-dev
```

### Git

```
sudo apt install git
```

## 2. Configuring Nginx

Adjust settings like root and server_name:

```
server {
    listen 80 default_server;
    listen [::]:80 default_server ipv6only=on;
root /var/www/html/public;
    index index.php index.html index.htm;
server_name localhost;
    charset   utf-8;
gzip on;
    gzip_vary on;
    gzip_disable "msie6";
    gzip_comp_level 6;
    gzip_min_length 1100;
    gzip_buffers 16 8k;
    gzip_proxied any;
    gzip_types
        text/plain
        text/css
        text/js
        text/xml
        text/javascript
        application/javascript
        application/x-javascript
        application/json
        application/xml
        application/xml+rss;
location / {
        try_files \$uri \$uri/ /index.php?\$query_string;
    }
location ~ \.php\$ {
        try_files \$uri /index.php =404;
        fastcgi_split_path_info ^(.+\.php)(/.+)\$;
        fastcgi_pass unix:/run/php/php7.0-fpm.sock;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME \$document_root\$fastcgi_script_name;
        include fastcgi_params;
    }
location ~* \.(?:jpg|jpeg|gif|png|ico|cur|gz|svg|svgz|mp4|ogg|ogv|webm|htc|svg|woff|woff2|ttf)\$ {
      expires 1M;
      access_log off;
      add_header Cache-Control "public";
    }
location ~* \.(?:css|js)\$ {
      expires 7d;
      access_log off;
      add_header Cache-Control "public";
    }
location ~ /\.ht {
        deny  all;
    }
}
```

## 3. Configuring PHP7

For FPM we need to fix_pathinfo:

```
echo ‘cgi.fix_pathinfo=0’ >> /etc/php/7.0/fpm/php.ini
```

## 4. Configuring MySQL

Log into the MySQL root administrative account:


Create FreeScout database and user:

```sql
CREATE DATABASE `freescout` CHARSET utf8mb4 COLLATE utf8mb4_unicode_ci;
GRANT ALL ON `freescout`.* TO `freescout`@`127.0.0.1` IDENTIFIED BY "XXX";
```

## 5. Restarting Services

```
mkdir -p /var/www/html
service nginx restart
service php7.0-fpm restart
```