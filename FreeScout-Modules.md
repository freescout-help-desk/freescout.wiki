Modules allow to extend FreeScout functionality according to your needs. Official modules are developed and maintained by FreeScout team. Third party modules can be developed by anyone.

## Official Modules

[FreeScout Modules](https://freescout.net/modules/)

## Installing Modules

By default FreeScout has not any preinstalled modules. 

To install a module:

1. Go to `Maganage > Modules`
2. Choose a module and enter the Lincense Keys ([here](https://freescout.net/modules/)).
3. Click `Install Module` button.

If you want to install a custom module:

1. Unpack module into `/Modules` folder.

2. Go to `Maganage > Modules` and activate module.

## Troubleshooting
If application is not working after installing some module:

1. Check application logs in `System » Logs`
2. Run the following console command:
```
php artisan freescout:clear-cache
```
3. If application still not working, remove module from `/Modules` folder and run console command:
```
php artisan freescout:clear-cache
```