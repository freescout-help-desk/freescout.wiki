Before upgrading make sure to backup your application.

## Method 1. Upgrading using upgrade script

1. Go to the root of your FreeScout application.
2. Run upgrade script:
```
tools/upgrade.sh
```
3. Follow instructions.

## Method 2. Manual upgrading

1. Pull updates from GitHub:
```
git pull
```

2. Run the following console commands:
```
php artisan clear-compiled
php artisan cache:clear
php artisan config:cache
php artisan migrate
php artisan queue:restart
```