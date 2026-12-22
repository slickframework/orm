# Slick Object-relational mapping (ORM) package

[![Latest Version](https://img.shields.io/github/release/slickframework/orm.svg?style=flat-square)](https://github.com/slickframework/orm/releases)
[![Software License](https://img.shields.io/badge/license-MIT-brightgreen.svg?style=flat-square)](LICENSE.md)
[![Build Status](https://img.shields.io/github/actions/workflow/status/slickframework/orm/continuous-integration.yml?style=flat-square)](https://github.com/slickframework/orm/actions/workflows/continuous-integration.yml)
[![Quality Score](https://img.shields.io/scrutinizer/g/slickframework/orm/master.svg?style=flat-square)](https://scrutinizer-ci.com/g/slickframework/orm?branch=master)
[![Total Downloads](https://img.shields.io/packagist/dt/slick/orm.svg?style=flat-square)](https://packagist.org/packages/slick/orm)


`Slick\Orm` This module offers Migrations, Database Abstraction (DBA), and Object-Relational Mapping (ORM)
features utilizing the doctrine/migrations and doctrine/orm packages.

This package is compliant with PSR-2 code standards and PSR-4 autoload standards.
It also applies the semantic version 2.0.0 specification.

## Install

Via Composer

``` bash
$ composer require slick/orm
```

## Usage

### Saving changes

The module does not save anything by itself: call `EntityManagerInterface::flush()` where your
application ends a unit of work.

To save the changes of every entity manager after each HTTP request, turn on `autoFlush` in
`config/modules/orm.php`:

``` php
return [
    "autoFlush" => true,
    "databases" => [
        // ...
    ]
];
```

Before version 3.0.0 this was always on.

### Documentation
Please read `slick/orm` documentation at [https://www.slick-framework.com/modules/orm.html](https://www.slick-framework.com/modules/orm.html)

## Testing

``` bash
$ vendor/bin/phpunit
```

## Contributing

Please see [CONTRIBUTING](CONTRIBUTING.md) for details.

## Security

If you discover any security related issues, please email silvam.filipe@gmail.com instead of using the issue tracker.

## Credits

- [Slick framework](https://github.com/slickframework)
- [All Contributors](https://github.com/slickframework/orm/graphs/contributors)

## License

The MIT License (MIT). Please see [License File](LICENSE.md) for more information.
