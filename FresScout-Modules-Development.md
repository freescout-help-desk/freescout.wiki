Modules allow to extend application's core functionality (just like WordPress plugins). Modules are developed using [Laravel-Modules](https://github.com/nWidart/laravel-modules) package.

## Documentation

* [Documentation](https://nwidart.com/laravel-modules/v3/introduction)
* [Creating a module](https://nwidart.com/laravel-modules/v3/basic-usage/creating-a-module)
* [Sample module](https://github.com/AsgardCms/Blog)

## Module Settings

* Module name must be in a singular form (for example, `WorkShop`)
* Module can store it's settings using `\Option:get()` and `\Option::set()`.
* Module options **must be prefixed** with the lowercased module name (for example, `work_shop.photo_max_width`)

## Module Assets

## Module Composer Dependencies

No composer dependencies (`require` or `require-dev`) in modules is allowed, as eventually it will lead to requirements conflicts between different plugins and end user will have to deal with this, this is the last thing we want for the end user.
