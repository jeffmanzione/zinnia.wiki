# module io

## Classes

### `class Map`

* `new(sz)`: Creates a new Map with a hashtable of size `sz`.

* `m[k] = v`: Associates the given value `v` with the given key `k` for the give `Map`, `m`.

* `m[k]`: Returns the value associated with the key `k` for the give `Map`, `m`.

* `k in m`: Returns `True` if `k` is in the given `Map`, `m`, `False` otherwise.

* `iter()`: Returns an iterator of (key, value) pairs in the `Map`.

### Example

#### Program

    import io
    import struct
    
    map = {
      'cat': 123,
      'in':  234,
      'the': 345,
      'hat': 456
    }
    map.each(io.println)

#### Output

    (cat,123)
    (in,234)
    (the,345)
    (hat,456)
