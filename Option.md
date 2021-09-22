Type that allows you to handle `null`, `undefined`, and `NaN` values without having to use a bunch of imperative code to check for them. The `Some` variant holds the value of a computation, whereas `None` handles the `null`, `undefined`, and `NaN` cases.

## Type Representative

- `Option`

## Constructors

- `Option.of(x)` - `None(x)` if `null`, `undefined`, or `NaN`, `Some(x)` otherwise
- `Some(x)` - creates a `Some` wrapping `x`
- `None(x)` - creates a `None` wrapping `x`

## Type Representative Methods

- `isSome(x)`
- `isNone(x)`
- `isOption(x)`
- `safe(pred)` - returns a function that takes one argument and returns `Some(arg)` if the arg passes and `None(arg)` if it doesn't
- `zero()` - returns an empty `None`
- `empty()` - returns an empty `None`

## Instance Methods

- `map(fn)`
- `chain(fn)`
- `fold(f, g)` - first function is for folding a `None`, second is for folding a `Some`
- `inspect()`
- `isNone()`
- `isSome()`
- `concat(other)`
- `ap(other)` - applies a function wrapped inside an `Option` to a value also wrapped in an `Option`
- `alt(other)` - a chain of `alt`s returns either the first `Some` or the last `None`
- `bimap(noneFunc, someFunc)`
- `bichain(noneFunc, someFunc)`
- `toString()`