Modules allow to extend FreeScout functionality. All modules are open source (AGPL-3.0 license). Modules source code is downloaded to your server upon installation.

Official modules are developed and maintained by FreeScout team. Third party modules can be developed by anyone.

1. [Modules](#modules)
1. [Installing Official Modules](#2-installing-official-modules)
1. [Installing Custom Modules](#3-installing-custom-modules)
1. [Troubleshooting](#4-troubleshooting)
1. [Modifying Modules](#5-modifying-modules)
1. [Modules Development](#6-modules-development)
1. [FAQ](#7-faq)

## 1. Modules

* [Official Modules](https://freescout.net/modules/)
* [Community Modules](https://github.com/freescout-helpdesk/freescout/wiki/Community-Modules)

## 2. Installing Official Modules

To install a module:

1. Open your FreeScout and go to `Maganage > Modules`

2. Choose a module and enter [Lincense Key](https://freescout.net/modules/).

![2019-08-20_08-42-15](https://user-images.githubusercontent.com/40499291/63321267-df103400-c328-11e9-80b1-03d70c631d5f.png)

3. Click "Install Module" button.

![2019-08-20_09-00-45](https://user-images.githubusercontent.com/40499291/63321324-0d8e0f00-c329-11e9-8ef7-386706ed0591.png)

4. Click "Activate" button.

![2019-08-20_09-03-02](https://user-images.githubusercontent.com/40499291/63321447-6f4e7900-c329-11e9-95b4-644d2a375c8d.png)

## 3. Installing Custom Modules

Instruction on developing custom modules can be found [here](https://github.com/freescout-helpdesk/freescout/wiki/Modules-Development).

If you want to install a custom module:

1. Unpack module into `/Modules` folder.

2. Go to `Maganage > Modules` and activate module.

### 4. Troubleshooting

#### — One of official modules does not work properly or just stopped working

1) Try to deactivate all non-official modules.

2) Check errors in "Manage » System » Logs".

#### — 'File /modules/modulename/js/laroute.js does not exist' or 'File /modules/modulename/css/module.css does not exist'

#### — Error occurred creating [...] symlink: symlink(): No such file or directory

These errors means that you have a [Permissions issue](https://github.com/freescout-helpdesk/freescout/wiki/Installation-Guide#-permissions-issue).

> In `/public/modules` folder during installation each module creates a symlink. DO NOT create manually folders instead of symlinks in this directory - it will lead to unexpected problems (like [this one](https://github.com/freescout-helpdesk/freescout/issues/1134)).

#### — "Error occurred downloading/activating the module".

1) Make sure that everything is ok in "Manage » System » Status", especially file permissions.

2) Check errors in Manage >> Logs >> App Logs.

3) Make sure you have PHP `curl` extension enabled.

4) Make sure that /Modules folder is writable by the web server user.

5) Make sure file [permissions are correct](https://github.com/freescout-helpdesk/freescout/wiki/Installation-Guide#-permissions-issue)

Try to install/activate the module again.

#### — Application or module is not working after installing a module

1. Check application logs in "Manage » System » Logs".
2. Try to run "Migrate DB" in "Manage » System » Tools" or run console command: `php artisan migrate`.
3. [Clear app cache](https://github.com/freescout-helpdesk/freescout/wiki/Clearing-the-Cache).
4. If application is not functioning at all, rename the module (`/Modules/Test` into `/Modules/Test2` for example), open https://your-freescout.com/modules/list two times, now the module will be deactivated. Rename module back and try to activate. [Clear app cache](https://github.com/freescout-helpdesk/freescout/wiki/Clearing-the-Cache).
5. Try to reinstall the module.

#### — Base table or view not found

By some reason DB table migration did not work during module activation on your FreeScout installation:
1) Try to reactivate the module.
2) Try to run "Migrate DB" in "Manage » System » Tools" or run console command: `php artisan migrate`.
3) If still no luck, find a developer who can find out why migration does not work on your FreeScout installation.

#### — License for the module has been activated but the module has not been downloaded into /www/html/Modules/

Try to deactivate the license for the module and activate again, it will start downloading process again.

#### — I'm activating (deactivating) a module but it stays inactive (active).

It means that in `/storage/framework/cache/data/` there are files created by a user different from www-data, and www-data user can not completely clear the cache ([read more](https://github.com/freescout-helpdesk/freescout/wiki/Installation-Guide#6-configuring-web-server)). Run the following command to make www-data user an owner of all the FreeScout files:
```
sudo chown -R www-data:www-data /var/www/html
```

#### — After updating to the new version the module does not work properly

Modules require a symlink in `/public/modules/`. If somehow instead of a symlink you've manually created a folder there, this will cause problems ([example](https://github.com/freescout-helpdesk/freescout/issues/1134)).

To fix this do the following (during this process no data is lost):

1. Deactivate problematic modules
1. Delete problematic modules
1. Install and activate modules one by one
1. Login via SSH and check the `/public/modules/` folder to see if the new install has created symlinks
1. Check if modules are working properly

## 5. Modifying Modules

You can change official modules code according to your needs. If you add some awesome features to modules or fix some bugs feel free to send us updated module at support@freescout.net. We will revise your additions and maybe update the module in the Modules Directory.

## 6. Modules Development

See [this](https://github.com/freescout-helpdesk/freescout/wiki/Modules-Development).

## 7. FAQ

### Do I need to pay for official modules only once or every month?

All payments are one-time only.

### What payment methods are supported for official modules?

Bank Cards, PayPal, Amazon Pay, Wire Transfer.

![2019-08-21_09-59-08](https://user-images.githubusercontent.com/40499291/63409907-bd7f7d00-c3fa-11e9-9bd1-c60913179e69.png)

### Do you offer bulk discounts? Do you offer discount for nonprofits?

No, as modules are already super cheap.

### Do modules work if FreeScout is installed on a subdomain or subdirectory?

Yes.

### Can you send me a tax invoice?

We don't send invoices by request. You receive an invoice to the email address you provide during the payment.

### Payment is not working?

If our payment gateway (FastSpring) rejects your bank card, try using PayPal instead (usually FastSpring can not do anything when the bank card is being rejected).

Sometimes FastSpring also experiences technical issues. In such cases just try to make the purchase again after some time.


### Are the pricing inclusive of tax?

You can read about taxes [here](https://fastspring.com/docs/about-vat-and-sales-tax/).

### Where can I find license codes after purchasing?

Find an email with "[FreeScout] Purchase Receipt" subject in your mailbox (make sure to check a spam folder) or request your license keys using [this form](https://freescout.net/remind-license-keys/).

### How will I get the code of the module? How can I download the files locally as a backup?

Module source code will be downloaded into /Modules/ folder in your FreeScout. You can download modules from there.

### Will it be possible to use one license on different subdomains?

No. Use `Deactivate License` button to transfer module between domains/subdomains.

### Will all the modules be backward compatible with new FreeScout releases.

Yes.

### Is it possible to transfer/disable the module licenses from the old domain and reactivate them on the new domain?

Yes. License can be deactivated on any instance - old or new. First install the **LATEST VERSION** of the FreeScout (otherwise this method will not work). Use `Deactivate License` button. You don't need to know your previous domain, only license key.

![2020-06-14_10-30-42](https://user-images.githubusercontent.com/40499291/84584981-36d4da00-ae2a-11ea-8b0a-a96412c652d7.png)

### Can I use same license for test and production domain?

No. You need a separate license for each domain.

### Can I change module's code according to my needs?

Sure. If you add some awesome features to modules or fix some bugs feel free to send us the module, so that we add your updates to Modules Directory.

### If a module does not work on my FreeScout installation will you help me?

No. FreeScout Team only fixes confirmed bugs in modules, but does not provide a personal assistance. You may need to find a developer who can take a look into your issue.

### Will I receive a support after purchasing a module?

Technical support is limited to fixing bugs.

### How can I translate modules?

Before translating make sure that you have the latest version of the FreeScout installed.

1. Log in as admin and go to `Manage » Translate`.
1. Click `Import translations`.
1. Choose a group in the dropdown to display translations.
1. Translate texts.
1. Click `Publish translations` to apply translations in your app.
1. Click `Send Translations` to send translations to FreeScout team. If sending does not work, download translations using `Download as ZIP` button and send to support@freescout.net

### How do official paid modules comply with AGPL-license?

Modules are open source and licensed under AGPL-3.0 license. Open source license does not mean that software has to be free. GPL licenses do not prohibit to sell the software.

Official modules are acquired by purchasing a license key. FreeScout is using the same approach as for example used to sell GPL-plugins for WordPress — each license key can be activated only on one FreeScout instance. See Codecanyon for example: https://codecanyon.net/category/wordpress?term=plugin

![2022-01-02_14-06-05](https://user-images.githubusercontent.com/40499291/147873856-bd215667-9fd0-4752-ae55-a183481ace4c.png)
