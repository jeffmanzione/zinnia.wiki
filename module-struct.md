# module struct

## Classes

### `class Map`

* `new(sz)`: Creates a new Map with a hashtable of size `sz`.

* `m[k] = v`: Associates the given value `v` with the given key `k` for the give `Map`, `m`.

* `m[k]`: Returns the value associated with the key `k` for the give `Map`, `m`.

* `k in m`: Returns `True` if `k` is in the given `Map`, `m`, `False` otherwise.

* `remove(k)`: Removes the pair with key `k` and returns the associated value.

* `put_if_absent(k, v)`: Inserts the `k`-`v` pair if `k` is not already present in the map.

* `compute(k, remapping_fn)`: Repaces the existing value for `k` in the map with the result of `remapping_fn(k, existing_value)`.

* `compute_if_absent(k, mapping_fn)`: Inserts the result of `mapping_fn(k)` into the map if `k` is not in the map.

* `compute_if_present(k, remapping_fn)`: Inserts the result of `mapping_fn(k)` into the map if `k` is in the map.

* `iter()`: Returns an iterator of (key, value) pairs in the `Map`.

* `each(f)`: Calls `f(k, v)` for every `k`-`v` pair in the map.

Example

```jasper
import io
import struct

map = {
  'cat': 123,
  'in':  234,
  'the': 345,
  'hat': 456
}
map.each(io.println)
```

Output

```shell
(cat,123)
(in,234)
(the,345)
(hat,456)
```

### `class Cache`

* `new(sz)`

* `get(k, factory, default=None)`

* `clear(k)`

### `class LoadingCache`

* `new(field cache=Cache(255), field factory)`

* `get(k)`

* `clear(k)`

### `class Set`

* `new(sz)`

* `insert(k)`

* `remove(k)`

* `k in s`

### `class TreeSet`

* `insert(v)`

* `insert_all(l)`

* `remove(v)`

* `k in ts`

* `sorted()`

* `iter()`
