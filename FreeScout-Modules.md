## Available Modules
* Coming soon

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