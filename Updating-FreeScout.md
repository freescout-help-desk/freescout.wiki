* [Method 1. Update from web interface](#method-1-update-from-web-interface) (recommended)
* [Method 2. Update using console script](#method-2-update-using-console-script)
* [Method 3. Updating using GIT](#method-3-updating-using-git)
* [Method 4. Manual updating](#method-4-manual-updating)

> **Before apdating make sure to backup application files and database.**

## Method 1. Update from web interface

This method is supported starting from FreeScout `1.0.3`.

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

1. [Download](https://freescout.net/download/) latest release.
2. Extract archive and copy files into your FreeScout folder replacing existing files.
3. Open https://example.com/update.php
4. Enter APP_KEY from your `.env` file and click **Update App** button.
4. Open and check application.

