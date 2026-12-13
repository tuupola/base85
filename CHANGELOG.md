# Changelog

All notable changes to this project will be documented in this file, in reverse
chronological order by release.

## [2.1.2](https://github.com/tuupola/base85/compare/2.1.1...2.1.2) - 2026-12-13

### Fixed

- An `InvalidArgumentException` is now thrown if input contains groups larger than 32 bits ([#32](https://github.com/tuupola/base85/issues/32)).

## [2.1.1](https://github.com/tuupola/base85/compare/2.1.0...2.1.1) - 2025-12-29

### Fixed

- Encoding an empty string with modern PHP and PHP older than 8.2 produced different outputs ([#28](https://github.com/tuupola/base85/issues/28), [#29](https://github.com/tuupola/base85/pull/29)).

## [2.1.0](https://github.com/tuupola/base85/compare/2.0.0...2.1.0) - 2021-08-02

### Fixed

- ZeroMQ (Z85) was using wrong character set ([#22](https://github.com/tuupola/base85/issues/22), [#23](https://github.com/tuupola/base85/pull/23)).

  HEADS UP! Even though this is a bugfix it does break BC if you rely on the
  wrong behaviour. Still, I decided it does not warrant a major version number bump.
  If you do rely on the wrong behaviour use the new `Base85::Z85BUG` character
  set instead.

  ```php
  use Tuupola\Base85;

  $z85 = new Base85([
      "characters" => Base85::Z85BUG,
      "compress.spaces" => false,
      "compress.zeroes" => false
  ]);
  ```

### Added

- New character set `Base85::Z85BUG` ([#23](https://github.com/tuupola/base85/pull/23)).

## [2.0.0](https://github.com/tuupola/base85/compare/1.0.0...2.0.0) - 2021-06-11

### Added

- Allow installing with PHP 8 ([#8](https://github.com/tuupola/base85/pull/8)).

### Changed

- PHP 7.1 is now minimum requirement
- All methods have return types ([#14](https://github.com/tuupola/base85/pull/14)).
- All methods are typehinted ([#14](https://github.com/tuupola/base85/pull/14)).
- All type juggling is removed ([#14](https://github.com/tuupola/base85/pull/14)).
- InvalidArgumentException is now thrown if trying to decode empty string as integer ([#18](https://github.com/tuupola/base85/pull/18)).

### Fixed

- Autoselection was always choosing the PHP encoder([#15](https://github.com/tuupola/base85/pull/15)).

## [1.0.0](https://github.com/tuupola/base85/compare/0.4.0...1.0.0) - 2021-02-01

This is same as previous but released as stable.

## [0.4.0](https://github.com/tuupola/base85/compare/0.3.1...0.4.0) - 2019-04-27

### Added

- Implicit `decodeInteger()` and `encodeInteger()` methods ([#3](https://github.com/tuupola/base85/pull/3/files)).
- Character set validation for both configuration and data going to be encoded ([#5](https://github.com/tuupola/base85/pull/5/files)).

### Removed

- The unused and undocumented `$options` parameter from static proxy methods ([#6](https://github.com/tuupola/base85/pull/6/files)).

## [0.3.1](https://github.com/tuupola/base85/compare/0.3.0...0.3.1) - 2017-04-01

### Removed

- Removed final keyword from classes.

## [0.3.0](https://github.com/tuupola/base85/compare/0.2.0...0.3.0) - 2017-02-28

### Added

- New `prefix` and `suffix` setting to support Adobe85 mode.
- Static proxy to optionally enable `Base85::decode($data)` and `Base85::encode($data)` style usage.

## [0.2.0](https://github.com/tuupola/base85/compare/0.1.0...0.2.0) - 2017-02-28

### Removed

- Static functions ie `Base85::decode($data)` and `Base85::encode($data)`.

## 0.1.0 - 2017-02-20

Initial realese.
