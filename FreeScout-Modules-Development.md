Modules allow to extend application functionality (just like WordPress plugins). Modules are developed using [Laravel-Modules v2](https://github.com/nWidart/laravel-modules) package.

## Documentation

* [Laravel-Modules Documentation](https://nwidart.com/laravel-modules/v2/introduction)

## Sample Module

Sample FreeScout module is available [here](https://github.com/AsgardCms/Blog).

## Development Guidelines

* Module folder name must be in a singular form (for example, `TelegramNotification`), it never changes and must be unique.
* Module `name` in module.json can be any text, it can be changed in future, no quotes allowed.
* Module `alias` in module.json is the identifier of the module, it must be equal to the module folder name, it never changes and must be unique, no spaces allowed.
* To search modules in FreeScout use only `\Module::findByAlias('ModulAlias')` function, as other functions like `Module::find('Name')` as searching modules by `name` which may change.
* Composer dependencies (`require` or `require-dev`) are **not allowed** in modules, as eventually they will lead to requirements conflicts between different plugins and end user will have to deal with this, which is not acceptable.

## Step-by-Step Instruction

1. Generate module files in /Modules folder:
```
php artisan module:make SampleModule
```

2. Change parameters in `module.json`:
```
    "name": "Sample Module",
    "alias": "SampleModule",
    "description": "Sample module which displays a text in the dashboard",
```
You can set any name as you wish. `alias` parameter will be automatically converted to lowercase, you need to change it back to Studly case (`SampleModule`).

3. Develop your module.

4. Run the following console command to create public symlinks and migrate DB:
```
php artisan freescout:install-module
```

## Module Settings

Default module settings can be set in module's `Config/config.php`:
```
return [
    'title_max_length' => '190'
];
```

Get single module option:
```
\Module::getOption('telegramnotification', 'title_max_length')
```
_where the first argument is the module's alias from `module.json`, the second - option name._

Save module option:
```
\Module::setOption('telegramnotification', 'title_max_length', 255);
```

## Actions and Filters

Modules interact with the application via **actions & filters** ([read more](https://github.com/tormjens/eventy)).

If you need to add some action/filter to the application to use in your module, just create a [pull request](https://github.com/freescout-helpdesk/freescout/wiki/Development-Guide#step-by-step-instruction).

## Module Assets

## Module Composer Dependencies

Composer dependencies (require or require-dev) are not allowed in modules, as eventually they will lead to requirements conflicts between different plugins and end user will have to deal with this, which is not acceptable.


