# Fluent Functional Programming in JavaScript

This library is a collection of functional data types that use a fluent object-oriented interface so you can chain methods to your heart's content and still take advantage of better null checking with Option, better error handling with Result, and more. There is also a growing collection of utility functions and functional helpers like pipeline, compose, and curry to help make your JavaScript more functional.

I like to think of it as a functional programming library that also takes seriously the object-oriented features of JavaScript. I think it's an error to say functional programming and OOP are incompatible; it's just about using the best tools for a particular task. Hopefully this library will give you some useful tools.

## Types

- [Effect](https://github.com/jasonsbarr/functional/wiki/Effect)
- [Either](https://github.com/jasonsbarr/functional/wiki/Either)
- [Future](https://github.com/jasonsbarr/functional/wiki/Futures)
- [Identity](https://github.com/jasonsbarr/functional/wiki/Identity)
- [Option](https://github.com/jasonsbarr/functional/wiki/Option)
- [Range](https://github.com/jasonsbarr/functional/wiki/Range)
- [Result](https://github.com/jasonsbarr/functional/wiki/Result)
- [Record](https://github.com/jasonsbarr/functional/wiki/Records)
- All
- Any
- Max
- Min
- Product
- Sum
- Pair

### Collections

- List
- Nil (basically a Left type for List that implements the exact same interface but (mostly) returns values that are safe to work with)
- Tuple

## Utility functions

- Dict functions (functions that treat Objects like immutable Dictionaries)
- Helper functions
- [Iterable functions](https://github.com/jasonsbarr/functional/wiki/Iterable-Functions)
- Function functions (functions that transform functions)
- Math and functions
- Number functions
- Object functions
- Predicate functions
- String functions
- Functions related to types and type conversions
