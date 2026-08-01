## Translate core application and modules

This instruction allows to translate the core application and Modules.

1. Log in as admin and update application to the latest version in "Manage » System".

1. Go to "Manage » Modules" and update all modules to the latest versions.

1. Go to "Manage » Translate".

1. Click `Import Translations` (_if your FreeScout is in debug mode and importing is not working, disable debugging in `.env` file: `#APP_DEBUG=true`_). If importing process timeouts, you can execute importing using the following console command: `php artisan translations:import`

1. Choose a group in the dropdown to display translations.
1. Translate texts.
1. Click `Publish translations` to apply translations in your app.
1. Now there are two ways to add translations to the FreeScout build:
    - If you are a developer, commit translations and create a [pull request](https://github.com/freescout-help-desk/freescout/wiki/Development-Guide#step-by-step-instruction) into **master** branch.
    - Otherwise click `Send Translations` to send translations to FreeScout team. If sending does not work, download translations using `Download as ZIP` button and send to support@freescout.net

If after switching to the newly added language you receive "File '/public/js/flatpickr/l10n/xx.js" does not exist` error simply create an empty `/public/js/flatpickr/l10n/xx.js` file as a workaround.

## Change English texts

1. Go to "Manage » Translations".
1. Click "Import Translations".
1. Select "App" in "Choose a group to display translations".
1. Select English in "Language" dropdown.
1. Add translations for words/phrases you want to change.
1. Click "Back" button.
1. Click "Publish translations".

## Troubleshooting

If some string or modules are missing after importing translations, it means the process of importing could fail due to memory limits or script execution time limits of your server.