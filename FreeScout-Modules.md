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