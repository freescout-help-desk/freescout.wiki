Modules allow to extend FreeScout functionality according to your needs.

## Available Modules
* Coming soon

## Installing Modules

Go to `Maganage > Modules` and install modules which you need.

If you want to install custom module:

1. Unpack module into `/Modules` folder.

2. Go to `Maganage > Modules` and activate module.

## Troubleshooting
If application is not working after installing some module:

1. Check application logs in `System » Logs`
2. Run the following console command:
```
php artisan freescout:module-install
```
3. If application still not working, remove module from `/Modules` folder and run console command:
```
php artisan freescout:module-install
```