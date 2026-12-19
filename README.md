<picture>
  <source media="(prefers-color-scheme: dark)" srcset="art/laravel-sub-request-banner-dark.png">
  <img alt="laravel-sub-request" src="art/laravel-sub-request-banner-light.png">
</picture>

# Laravel Sub Request
> A helper and facade for making internal sub requests to your application API

[![Latest Stable Version](https://poser.pugx.org/myerscode/laravel-sub-request/v/stable)](https://packagist.org/packages/myerscode/laravel-sub-request)
[![Total Downloads](https://poser.pugx.org/myerscode/laravel-sub-request/downloads)](https://packagist.org/packages/myerscode/laravel-sub-request)
[![PHP Version Require](http://poser.pugx.org/myerscode/laravel-sub-request/require/php)](https://packagist.org/packages/myerscode/laravel-sub-request)
[![License](https://poser.pugx.org/myerscode/laravel-sub-request/license)](https://github.com/myerscode/laravel-sub-request/blob/main/LICENSE)
[![Tests](https://github.com/myerscode/laravel-sub-request/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/myerscode/laravel-sub-request/actions/workflows/tests.yml)
[![codecov](https://codecov.io/gh/myerscode/laravel-sub-request/graph/badge.svg)](https://codecov.io/gh/myerscode/laravel-sub-request)

## Why is this package helpful?

By sending a sub request within the application, you can consume your application's API without sending separate, slower HTTP requests.

## Requirements

- PHP ^8.5
- Laravel ^13.0

## Install

```bash
composer require myerscode/laravel-sub-request
```

## Documentation

Usage, configuration and examples are in the [documentation](docs/index.md).

## License

The MIT License (MIT). Please see [License File](LICENSE) for more information.
