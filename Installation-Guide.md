Before you start installation of the **FreeScout** please make sure to read about [choosing a server](https://github.com/freescout-helpdesk/freescout/wiki/Choosing-a-Server) and [blacklists check](https://github.com/freescout-helpdesk/freescout/wiki/Blacklists-Check) and learn about [sending methods](https://github.com/freescout-helpdesk/freescout/wiki/Sending-Methods).

Prerequisites required to run FreeScout are listed [here](https://github.com/freescout-helpdesk/freescout#requirements). In this tutorial we are going to use Nginx as a web server, but you can use any web server you like (Nginx, Apache, IIS, etc).

1. [Installing Packages](#installing-packages)

## 1. Installing Packages

### Nginx

```
sudo apt remove apache2
sudo apt install nginx
```

### PHP7

Install PHP7.1 in FPM mode and all required extensions.

```
sudo apt install php7.1 php7.1-fpm php7.1-xml php7.1-mbstring php7.1-mysql php7.1-json php7.1-curl php7.1-cli php7.1-common php7.1-mcrypt php7.1-gd libapache2-mod-php7.1 php7.1-zip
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

## 3. Configuring MySQL

Create FreeScout database and user:

```sql
CREATE DATABASE `freescout` CHARSET utf8mb4 COLLATE utf8mb4_unicode_ci;
GRANT ALL ON `freescout`.* TO `freescout`@`127.0.0.1` IDENTIFIED BY "XXX";
```