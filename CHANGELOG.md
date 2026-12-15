# Changelog

All notable changes to `laravel-liquid` will be documented in this file.

## v0.7.2 - 2026-12-15

### What's changed

* Added support for `keepsuit/liquid` `1.0`. It ships its own breaking changes: see the `keepsuit/liquid` [UPGRADING guide](https://github.com/keepsuit/php-liquid/blob/main/UPGRADING.md). (#44)
* Calls `EnvironmentFactory::setFileSystem()` with the casing used by `keepsuit/liquid` 1.0; nothing changes on 0.13 and 0.14. (#44)

**Full Changelog**: https://github.com/keepsuit/laravel-liquid/compare/v0.7.1...v0.7.2

## v0.7.1 - 2026-12-10

### Security

* Requires `keepsuit/liquid` `^0.13.1 || ^0.14.1`, the releases that fix [GHSA-66qm-hr9q-2q24](https://github.com/keepsuit/php-liquid/security/advisories/GHSA-66qm-hr9q-2q24) (`#[Hidden]` public `Drop` properties readable from templates).

### What's changed

* Added support for `keepsuit/liquid` `0.14`. It ships its own breaking changes (lazy range iteration, `slice` render score, `Range::slice()` and `ForTag` signatures): see the `keepsuit/liquid` [v0.14.0 release notes](https://github.com/keepsuit/php-liquid/releases/tag/v0.14.0).
* Tested on PHP 8.6 (Laravel 13).

**Full Changelog**: https://github.com/keepsuit/laravel-liquid/compare/v0.7.0...v0.7.1

## v0.7.0 - 2026-11-02

### Breaking changes

* Requires `keepsuit/liquid` `^0.13`; support for `0.7`-`0.12` is dropped, and `illuminate/contracts` must be `^12.0` or newer (Laravel 11 is no longer supported).
* Output changes inherited from `keepsuit/liquid` 0.13: integral floats keep the `.0` (`{{ 3.0 }}` renders `3.0`), math filters use decimal arithmetic, and incomplete `if`/`elsif`/`unless` conditions, empty tags, duplicate `for` `else` sections and missing filter arguments throw `SyntaxException` at parse time. See the `keepsuit/liquid` changelog for the full list.

### What's changed

* Liquid views are compiled to PHP artifacts, shared between `view()` and the `Liquid` facade.
* Added the `liquid:cache` command, also run by `php artisan optimize`.
* Added `Liquid::stream()` to stream a view.
* `auth`, `guest` and `env` tags are compiled.

**Full Changelog**: https://github.com/keepsuit/laravel-liquid/compare/v0.6.3...v0.7.0

## v0.6.3 - 2026-08-31

### What's changed

* Added support for `keepsuit/liquid` v0.12

**Full Changelog**: https://github.com/keepsuit/laravel-liquid/compare/v0.6.2...v0.6.3

## v0.6.2 - 2026-07-23

### What's Changed

* Bump actions/checkout from 6 to 7 by @dependabot\[bot\] in https://github.com/keepsuit/laravel-liquid/pull/41
* Added support for `keepsuit/liquid` v0.11

**Full Changelog**: https://github.com/keepsuit/laravel-liquid/compare/v0.6.1...v0.6.2

## v0.6.1 - 2026-06-15

### What's Changed

* Bump ramsey/composer-install from 3 to 4 by @dependabot\[bot\] in https://github.com/keepsuit/laravel-liquid/pull/38
* Bump dependabot/fetch-metadata from 2.5.0 to 3.0.0 by @dependabot\[bot\] in https://github.com/keepsuit/laravel-liquid/pull/39
* Bump dependabot/fetch-metadata from 3.0.0 to 3.1.0 by @dependabot\[bot\] in https://github.com/keepsuit/laravel-liquid/pull/40
* Added support for keepsuit/liquid 0.10

**Full Changelog**: https://github.com/keepsuit/laravel-liquid/compare/v0.6.0...v0.6.1

## v0.6.0 - 2026-03-05

### What's Changed

* drop php 8.1 and laravel 10, add php 8.5 and laravel 13 by @cappuc in https://github.com/keepsuit/laravel-liquid/pull/36
* feat: configure liquid by @cappuc in https://github.com/keepsuit/laravel-liquid/pull/37

**Full Changelog**: https://github.com/keepsuit/laravel-liquid/compare/v0.5.5...v0.6.0

## v0.5.5 - 2026-03-04

### What's Changed

* Allow `symfony/var-exporter` v8
* Improve DebugFilters on nested structures
* Bump stefanzweifel/git-auto-commit-action from 5 to 6 by @dependabot\[bot\] in https://github.com/keepsuit/laravel-liquid/pull/29
* Bump aglipanci/laravel-pint-action from 2.5 to 2.6 by @dependabot\[bot\] in https://github.com/keepsuit/laravel-liquid/pull/32
* Bump actions/checkout from 4 to 5 by @dependabot\[bot\] in https://github.com/keepsuit/laravel-liquid/pull/31
* Bump stefanzweifel/git-auto-commit-action from 6 to 7 by @dependabot\[bot\] in https://github.com/keepsuit/laravel-liquid/pull/33
* Bump actions/checkout from 5 to 6 by @dependabot\[bot\] in https://github.com/keepsuit/laravel-liquid/pull/34
* Bump dependabot/fetch-metadata from 2.4.0 to 2.5.0 by @dependabot\[bot\] in https://github.com/keepsuit/laravel-liquid/pull/35

**Full Changelog**: https://github.com/keepsuit/laravel-liquid/compare/v0.5.4...v0.5.5

## v0.5.4 - 2025-06-15

### What's Changed

* Added support for `keepsuit/liquid` `v0.9`

**Full Changelog**: https://github.com/keepsuit/laravel-liquid/compare/v0.5.3...v0.5.4

## v0.5.3 - 2025-04-30

### What's Changed

* Added `vite_asset` filter to generate url of a vite versioned asset by @cappuc in https://github.com/keepsuit/laravel-liquid/pull/27

**Full Changelog**: https://github.com/keepsuit/laravel-liquid/compare/v0.5.2...v0.5.3

## v0.5.2 - 2025-03-15

### What's changed

- Refactoring of `vite` tag and added support for custom `hot` file path.

**Full Changelog**: https://github.com/keepsuit/laravel-liquid/compare/v0.5.1...v0.5.2

## v0.5.1 - 2025-02-23

### What's changed

* Added support for `keepsuit/liquid` `v0.8`
* Added support for `laravel` `v12`

**Full Changelog**: https://github.com/keepsuit/laravel-liquid/compare/v0.5.0...v0.5.1

## v0.5.0 - 2025-02-22

### What's Changed

* update to liquid 0.7 by @cappuc in https://github.com/keepsuit/laravel-liquid/pull/23
* Improve compile by @cappuc in https://github.com/keepsuit/laravel-liquid/pull/26
* export compiled templates with `symfony/var-exporter`

**Full Changelog**: https://github.com/keepsuit/laravel-liquid/compare/v0.4.0...v0.5.0

## v0.4.0 - 2024-05-28

### What's Changed

* Added csrf tag by @cappuc in https://github.com/keepsuit/laravel-liquid/pull/15
* Added session tag by @cappuc in https://github.com/keepsuit/laravel-liquid/pull/16
* Added error tag by @cappuc in https://github.com/keepsuit/laravel-liquid/pull/17
* Added trans filter by @cappuc in https://github.com/keepsuit/laravel-liquid/pull/18
* Added env tag by @cappuc in https://github.com/keepsuit/laravel-liquid/pull/19
* Added auth & guest tags by @cappuc in https://github.com/keepsuit/laravel-liquid/pull/20
* Added else subtag to conditional tags by @cappuc in https://github.com/keepsuit/laravel-liquid/pull/21

**Full Changelog**: https://github.com/keepsuit/laravel-liquid/compare/v0.3.0...v0.4.0

## v0.3.0 - 2024-05-10

### What's Changed

* Update liquid version to v0.6
* Bump dependabot/fetch-metadata from 1.6.0 to 2.0.0 by @dependabot in https://github.com/keepsuit/laravel-liquid/pull/7
* Bump aglipanci/laravel-pint-action from 2.3.1 to 2.4 by @dependabot in https://github.com/keepsuit/laravel-liquid/pull/8
* Bump dependabot/fetch-metadata from 2.0.0 to 2.1.0 by @dependabot in https://github.com/keepsuit/laravel-liquid/pull/9

**Full Changelog**: https://github.com/keepsuit/laravel-liquid/compare/v0.2.1...v0.3.0

## v0.2.1 - 2024-03-06

### What's Changed

* Added support for laravel v11
* Added support for liquid v0.5
* Bump ramsey/composer-install from 2 to 3 by @dependabot in https://github.com/keepsuit/laravel-liquid/pull/6

**Full Changelog**: https://github.com/keepsuit/laravel-liquid/compare/v0.2.0...v0.2.1

## v0.2.0 - 2024-01-31

### What's Changed

* Bump stefanzweifel/git-auto-commit-action from 4 to 5 by @dependabot in https://github.com/keepsuit/laravel-liquid/pull/3
* Bump aglipanci/laravel-pint-action from 2.3.0 to 2.3.1 by @dependabot in https://github.com/keepsuit/laravel-liquid/pull/4
* Updated liquid to v0.4 by @cappuc in https://github.com/keepsuit/laravel-liquid/pull/5

**Full Changelog**: https://github.com/keepsuit/laravel-liquid/compare/v0.1.0...v0.2.0

## v0.1.0 - 2023-09-05

### What's Changed

- First release
