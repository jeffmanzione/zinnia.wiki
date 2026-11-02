# `module builtin`

The core types and functions. `builtin` is imported automatically into every
module, so nothing here needs a prefix.

## Functions

### Conversion and type checks

| Function | Description |
| --- | --- |
| `str(x)` | Converts `x` to a string. Calls `x.to_s()` on objects. |
| `Int(x)` | Converts to an `Int`: parses strings, truncates floats, and `None` becomes `0`. |
| `Float(x)` | Converts to a `Float`. Parses strings. |
| `Bool(x)` | Converts to a `Bool`. Parses `'true'` and `'false'`. Uses truthiness for other values. |
| `tuple(arr)` | Converts an `Array` to a `Tuple`. |
| `is_string(x)` | `True` for `String` or `IString`. |
| `is_int(x)`, `is_float(x)`, `is_bool(x)` | `True` if `x` is a primitive of that type. Use these instead of `is`, which only works on objects. |

### Strings

| Function | Description |
| --- | --- |
| `cat(a, b, ...)` | Concatenates `str()` of each argument into a new `String`. |
| `strfmt(fmt, args...)` | Formats a string. See below. |
| `color(code)` | Returns the ANSI escape sequence for `code`, for example `color('31;1')` for bold red. `color(0)` resets. |

`strfmt` specifiers:

| Specifier | Output |
| --- | --- |
| `%v` | `str(arg)` |
| `%d` | `Int(arg)` |
| `%f` | `Float(arg)` |
| `%b` | `Bool(arg)` |
| `%p` | The object's address, in hex |
| `%%` | A literal `%` |

```zinnia
strfmt('%v scored %d%%', 'Ana', 97.5)   ; 'Ana scored 97%'
```

Passing fewer arguments than specifiers raises an `Error`.

### Comparison, hashing and sorting

| Function | Description |
| --- | --- |
| `cmp(a, b)` | Returns a negative number, `0` or a positive number. Uses `a.__cmp__(b)` when defined. |
| `hash(x)` | Hash of `x`. Calls `x.hash()` on objects; returns `Int(x)` for primitives. |
| `sort(seq, cmp=cmp)` | Sorts an `Array` in place in **ascending** order of `cmp` and returns it. Pass a reversed comparator for descending order: `sort(a, (x, y) -> y - x)`. |

### Functional helpers

| Function | Description |
| --- | --- |
| `range(start, end)`, `range(start, step, end)` | Creates a `Range`. The same as `start:end` and `start:end:step`. Note the argument order of the three-argument form. |
| `memoize(fn)` | Wraps a one-argument function with a cache. |

```zinnia
fib = memoize((i) {
  if (i == 0) or (i == 1) {
    return 1
  }
  return fib(i - 1) + fib(i - 2)
})
```

## Classes

### `Object`

The root class.

* `to_s()`: the string form. Defaults to `Instance of module.Class`.
* `class()`: the object's `Class`.
* `hash()`: hash code, based on identity by default.
* `copy()`: a shallow copy.
* `$get(name)`, `$set(name, value)`: reflective member access.
* `$adr()`, `$hex_addr()`: the object's address, as an `Int` or a hex string.

### `String` and `IString`

`'...'` literals are mutable `String`s. `i'...'` literals are immutable,
interned `IString`s. Both support:

| Method | Description |
| --- | --- |
| `len()` | Number of characters. |
| `s[i]` | Character at `i`. |
| `substr(start, n=None)` | `n` characters from `start`, or to the end. |
| `find(sub, index=0)` | Index of the first `sub` at or after `index`, or `None`. |
| `find_all(sub, index=0)` | Array of all indices of `sub`. |
| `starts_with(s)`, `ends_with(s)` | Prefix and suffix tests. |
| `sub in s` | Substring test. |
| `split(delim)` | Array of the pieces between occurrences of `delim`. |
| `trim()`, `ltrim()`, `rtrim()` | Copies without surrounding whitespace. |
| `join(items)` | Joins `str()` of each item, with this string as the separator. |
| `copy()` | A new mutable `String` with the same characters. |
| `==`, `!=`, `cmp` | Compare by content. A `String` and an `IString` with the same characters are equal and hash the same. |

`String` only:

| Method | Description |
| --- | --- |
| `extend(s)` | Appends `s` in place and returns the string. |
| `s[i] = c` | Replaces the character at `i`. |
| `lshrink(n)`, `rshrink(n)` | Removes `n` characters from the start or end, in place. |

### `Array`

A growable list. `a[i] = v` past the end pads with `None`.

| Method | Description |
| --- | --- |
| `len()` | Number of elements. |
| `append(v)` | Adds `v` to the end. |
| `remove(i)` | Removes and returns the element at `i`. |
| `remove_value(v)` | Removes the first element equal to `v`; returns whether one was found. |
| `each(fn)` | Calls `fn(e)` for each element. |
| `map(fn)` | New array of `fn(e)`. |
| `where(fn)` | New array of the elements for which `fn(e)` is truthy. |
| `count(fn)` | Number of elements for which `fn(e)` is truthy. |
| `has(fn)` | Whether any element satisfies `fn`. |
| `collect(fn, start=None)` | Folds: `collect((a, b) -> a + b)` sums. `start` can be a value or a function that returns one. |
| `iter()` | Iterator of `(index, value)`. |
| `==`, `!=` | Element-wise comparison. |

### `Tuple`

An immutable fixed-size sequence: `len()`, `t[i]`, `==`, `!=` and `iter()`.

### `Range`

Created with `start:end`, `start:end:step` or `range()`. The end is exclusive,
and the step may be negative.

* `start()`, `end()`, `inc()`: the bounds and step.
* `len()`: the number of values. `(0:10:3).len()` is `4`.
* `r[i]`: the `i`th value. Raises if `i` is out of range.
* `n in r`: membership.
* `iter()`: iterates `(index, value)`.

```zinnia
for (_, v) in 0:10:3 io.print(cat(v, ' '))   ; 0 3 6 9
```

### `Function` and `FunctionRef`

* `name()`, `module()`, `is_method()`, `parent_class()`.
* `annotations`: the annotation objects applied to the function.

A `FunctionRef` is a function bound to an object, such as a method taken from
an instance with `obj.method` or a closure. It has `obj()` and `func()`.

### `Class`

* `name()`, `module()`, `super()`, `is_subclass_of(cls)`.
* `fields()`: an array of field names.
* `methods()`: methods declared on this class. `all_methods()` includes
  inherited ones.
* `all_annotations()`: the annotation objects applied to the class.

### `Module`

* `name()`, `functions()`, `classes()`.

### `Iterator`, `IndexIterator`, `KVIterator`

`Iterator(has_next_fn, next_fn)` builds an iterator from two functions. Return
one from an `iter()` method to make a class work with `for ... in`.
`IndexIterator` iterates anything indexable. `KVIterator` iterates a map's keys
and values.

```zinnia
class Countdown {
  new(field n) {}
  method iter() {
    i = n
    return Iterator(() -> i > 0, () {
      i = i - 1
      return i
    })
  }
}
```
