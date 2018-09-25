1. Pull updates from GitHub:
```
git pull
```

2. Run the following console commands:
```
php artisan clear-compiled
php artisan cache:clear
php artisan migrate
php artisan queue:restart
```