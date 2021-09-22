`Dict` is an immutable Dictionary type, meant to contain keys and values each of a single type. Like all JavaScript objects, keys can only be strings or symbols. Values can be any type, but again for the ability to use methods like `map` it's beneficial for all values to be of the same type.

Iterating over a `Dict`'s keys will always happen in insertion order, as per the ES2015 spec for objects.

`Dict`s are iterable, so you can use them with a `for...of` loop. Items will be accessible as a `[key, value]` pair.

## Constructors

- `Dict(seq)` - takes a sequence of keys and values and can be any type that can be iterated as `[key, value]`. This includes an array of pairs and a Map.
- `Dict.of(obj)` - takes an object and converts it to a Dict.
- `Dict.empty()` - returns a Dict with no keys or values 

## Constructor Methods

- `Dict.isDict()`

## Instance Properties and Methods

Dicts are immutable. Any method that changes data returns a new Dict.

- `size` - the number of keys a Dict contains
- `all(search)` - `search` can be a function, a RegExp, or any value (including an object); returns true if all items satisfy `search`
- `any(search)` - `search` can be a function, a RegExp, or any value (including an object); returns true if any items satisfy `search`
- `ap(dict)` - applies functions in another Dict to items in the current Dict
- `append(item)` - `item` can be a single-item object or Map, or an array pair [key, value]
- `chain(fn)` - combines `flatten` and `map`
- `clear()` - returns a Dict with all the same keys, all values set to `undefined`
- `compact()` - removes items with a `null` or `undefined` value
- `concat(other)`
- `clone()` - creates a deep clone, including the prototype
- `copy()` - creates a shallow copy that holds references to object values
- `count(search)` - search can be either a function, RegExp, or any value (including an object)
- `delete(key)`
- `each(fn)`
- `eachWithKey(fn)`
- `empty()` - alias for `clear`
- `entries()`
- `equals(other)`
- `exclude(pred)` - alias for `reject`
- `filter(pred)`
- `filterKeys(pred)`
- `find(pred)` - returns `Some` of the value if `pred` returns true, otherwise `None`
- `findEntry(pred)` - same as `find`, but returns `Some` of an array pair `[key, value]` or `None`
- `findKey(pred)` - same as `find`, but returns `Some` of the key or `None`
- `first()` - returns the value of the first key in insertion order
- `flatMap(fn)` - alias for `chain`
- `flatten(level)` - flattens Dicts inside a Dict up to `level` number of nested Dicts; `level` defaults to `Infinity`
- `forEach(fn)` - alias for `eachWithKey`
- `get(key)` - returns Option
- `getWithDefault(key, defaultValue)`
- `has(key)` - returns `true` if `key` exists in Dict
- `hash()`
- `hashEquals()`
- `index(value)` - returns `true` if `value` exists in Dict
- `inspect()`
- `isEmpty()`
- `join(sep)` - joins a Dict's values into a string using `sep`, which defaults to an empty string
- `keys()`
- `last()` - returns value of the last key in insertion order
- `map(fn)`
- `mapEntries(fn)`
- `mapKeys(fn)`
- `merge(...others)`
- `none(search)` - `search` can be a function, a RegExp, or any value (including an object); returns `true` if _no_ items satisfy `search`
- `pluck(numItems)` - returns a Dict of the first `numItems` entries in the Dict, following insertion order
- `prepend(item)` - `item` can be a single-entry object or Map, or an array pair `[key, value]`
- `reduce(fn, initial)` - `fn` takes 3 parameters: the accumulator, the value of the current item, and the key of the current item
- `reduceRight(fn, initial)` - `fn` takes same parameters as `reduce`
- `reject(pred)`
- `reverse()`
- `removeByKey(key)` - remove entry with specified `key` from the Dict
- `removeByValue(value)` - remove entry or entries with specified `value`, which can be any value including an object
- `set(key, value)`
- `sequence(point)` - like `traverse`, but with the identity function as the function argument
- `sort({ key, fn, reverse })` - sorts a Dict by its values; don't provide both `key` and `fn` as `fn` will take precedence; will properly sort numbers, strings, and booleans unlike the regular JavaScript Array sort, which sorts everything by its lexicographical order
- `toJSON()`
- `toMap()`
- `toObject()`
- `toQueryString()`
- `toString()`
- `traverse(point, fn)` - swaps a Dict full of an applicative functor type to an instance of the applicative functor holding a Dict - `point` is the constructor for the functor and `fn` constructs the values to be held by the Dict
- `unset(key)` - alias for `delete`
- `update(key, updater)` - `updater` is a function used to calculate the new value of `key`
- `values()`
- `valueOf()` - returns an object with the Dict's keys and values
