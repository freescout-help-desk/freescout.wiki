## Available Modules
* Coming soon

If you want to add your module to the list, please create an [issue](https://github.com/freescout-helpdesk/freescout/issues).

## Installing Modules

1. Unpack module into `/Modules` folder.

2. Go to `Manage » Modules` and enable the module.

2. Run the following console commands:
```
php artisan cache:clear
php artisan config:cache
php artisan migrate
php artisan queue:restart
```

## Developing Modules
[FreeScout Modules Development Guide](https://github.com/freescout-helpdesk/freescout/wiki/FreeScout-Modules-Development)