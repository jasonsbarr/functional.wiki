# Fluent Functional Programming in JavaScript

This library is a collection of functional data types that use a fluent object-oriented interface so you can chain methods to your heart's content and still take advantage of better null checking with Option, better error handling with Result, and more. There is also a growing collection of utility functions and functional helpers like pipeline, compose, and curry to help make your JavaScript more functional.

I like to think of it as a functional programming library that also takes seriously the object-oriented features of JavaScript. I think it's an error to say functional programming and OOP are incompatible; it's just about using the best tools for a particular task. Hopefully this library will give you some useful tools.

## Types

- [Dict](https://github.com/jasonsbarr/functional/wiki/Dict) - immutable Dictionary type, meant for all values to be of the same type
- [Effect](https://github.com/jasonsbarr/functional/wiki/Effect)
- [Either](https://github.com/jasonsbarr/functional/wiki/Either)
- [Future](https://github.com/jasonsbarr/functional/wiki/Futures)
- [Identity](https://github.com/jasonsbarr/functional/wiki/Identity)
- [Option](https://github.com/jasonsbarr/functional/wiki/Option)
- [Range](https://github.com/jasonsbarr/functional/wiki/Range)
- [Record](https://github.com/jasonsbarr/functional/wiki/Records)
- [Result](https://github.com/jasonsbarr/functional/wiki/Result)


### Monoids

- All
- Any
- Assign
- First,
- Last
- Max
- Min
- Product
- Sum
- Pair

### Collections

- The [collection interface](https://github.com/jasonsbarr/functional/wiki/Collection-Interface)
- [List](https://github.com/jasonsbarr/functional/wiki/List)
- [Nil](https://github.com/jasonsbarr/functional/wiki/Nil)
- [Tuple](https://github.com/jasonsbarr/functional/wiki/Tuple)

## Functions

The goal is to eventually replicate all native JavaScript object methods with a functional (and curried) interface. There are also many other useful functions here.

- [Dict functions](https://github.com/jasonsbarr/functional/wiki/Functions---Dict) (functions that treat Objects like immutable Dictionaries)
- [Helper functions](https://github.com/jasonsbarr/functional/wiki/Functions---Helper)
- [Iterable functions](https://github.com/jasonsbarr/functional/wiki/Functions---Iterable)
- [Function functions](https://github.com/jasonsbarr/functional/wiki/Functions---Lambda) (functions that transform functions)
- [Math functions](https://github.com/jasonsbarr/functional/wiki/Functions---Math)
- [Number functions](https://github.com/jasonsbarr/functional/wiki/Functions---Number)
- [Object functions](https://github.com/jasonsbarr/functional/wiki/Functions---Object)
- [Predicate functions](https://github.com/jasonsbarr/functional/wiki/Functions---Predicate)
- [String functions](https://github.com/jasonsbarr/functional/wiki/Functions---String)
- [Type functions](https://github.com/jasonsbarr/functional/wiki/Functions---Type)

## Usage

Currently, installing the library requires cloning this repo. Eventually I will publish it as an NPM package, but we're not there yet.

All functions and types are individually exported, so import directly from the source, e.g.

```js
import { Option } from "src/types/Option";
import { bigint } from "src/functions/numbers/bigint";
// and so on
```
