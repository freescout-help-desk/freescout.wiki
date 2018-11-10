> **Before apdating make sure to backup application files and database.**

## Method 1. Update from web interface

Open FreeScout and go to `System » Status`. In `App Version` click `Check for updates` and follow instructions:
![](https://freescout-helpdesk.github.io/img/misc/check_for_updates.png)

## Method 2. Update using console script

This method requires SSH console and GIT.

1. Go to the root of your FreeScout application.
2. Run upgrade script:
```
tools/upgrade.sh
```
3. Follow instructions.

## Method 3. Updating using GIT

This method requires SSH console and GIT.

1. Pull updates from GitHub:
```
git pull
```

2. Run the following console command:
```
php artisan freescout:after-app-update
```

## Method 4. Manual updating

Use this method only if you can not use console and GIT.


