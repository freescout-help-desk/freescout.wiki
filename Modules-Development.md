Modules are developed using [Laravel-Modules](https://github.com/nWidart/laravel-modules) package.

* [Documentation](https://nwidart.com/laravel-modules/v3/introduction)
* [Creating a module](https://nwidart.com/laravel-modules/v3/basic-usage/creating-a-module)
* [Sample module](https://github.com/AsgardCms/Blog)

## Module Development Guidelines

* No composer dependencies (`require` or `require-dev`) in modules is allowed, as eventually it will lead to requirements conflicts between different plugins and end user will have to deal with this, this is the last thing we want for the end user.
