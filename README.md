[![Build Status](https://github.com/pqrs-org/cpp-osx-machine/workflows/CI/badge.svg)](https://github.com/pqrs-org/cpp-osx-machine/actions)
[![License](https://img.shields.io/badge/license-Boost%20Software%20License-blue.svg)](https://github.com/pqrs-org/cpp-osx-machine/blob/main/LICENSE.md)

# cpp-osx-machine

This is a library for obtaining machine information.

## Requirements

cpp-osx-machine depends the following classes.

- [pqrs::cf::string](https://github.com/pqrs-org/cpp-cf-string)
- [type_safe](https://github.com/foonathan/type_safe)

## Install

Copy `include/pqrs` and `vendor/vendor/include` directories into your include directory.

## Refreshing vendored dependencies

Run the following command from the repository root.

```shell
make -C vendor update
```
