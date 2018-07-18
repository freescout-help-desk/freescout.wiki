Before you start installation of the **FreeScout** please make sure to read about [choosing a server](https://github.com/freescout-helpdesk/freescout/wiki/Choosing-a-Server) and [blacklists check](https://github.com/freescout-helpdesk/freescout/wiki/Blacklists-Check) and learn about [sending methods](https://github.com/freescout-helpdesk/freescout/wiki/Sending-Methods).

In this tutorial we are going to use Nginx as a web server, but you can use any web server you like.

* [Requirements](#requirements)
* [Installing Packages](#installing-packages)

## Requirements
Prerequisites required to run FreeScout are listed [here](https://github.com/freescout-helpdesk/freescout#requirements).

## 1. Installing Packages

**Nginx**
`sudo apt remove apache2`
`sudo apt install nginx`

**PHP7**
`sudo apt install php7.0 php7.0-fpm`

**MySQL**
`sudo apt install mariadb-server libmysqlclient-dev`

**Git**
`sudo apt install git`