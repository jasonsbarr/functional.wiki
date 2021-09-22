Monadic type for putting values in a "box" so you can `map` and compose functionally over them.

## Constructors

- `Identity(x)`
- `Identity.of(x)`

## Constructor Methods

- `Identity.isIdentity(x)`

## Instance Methods

- `map(fn)`
- `chain(fn)`
- `fold(fn)`
- `inspect()`
- `concat(other)`
- `ap(other)` - applies a function lifted into `other`, an `Identity`, to an argument also wrapped in an `Identity`
- `toString()`