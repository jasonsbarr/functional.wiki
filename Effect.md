Monad type for composing and abstracting away computations with side effects.

## Constructors

- `Effect(fn)`
- `Effect.of(value)`

## Instance Methods

- `map(fn)`
- `chain(fn)`
- `fold(fn)`
- `ap(other)`
- `run(x)` - passes `x` to the wrapped effect and runs it