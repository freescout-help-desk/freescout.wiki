> **Before apdating make sure to backup application files and database.**

## Method 1. Update Using Script

This method requires SSH console and GIT.

1. Go to the root of your FreeScout application.
2. Run upgrade script:
```
tools/upgrade.sh
```
3. Follow instructions.

## Method 2. Manual Updating

This method requires SSH console and GIT.

1. Pull updates from GitHub:
```
git pull
```

2. Run the following console command:
```
php artisan freescout:after-app-update
```