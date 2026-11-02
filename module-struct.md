# `module struct`

Collections. Map literals (`{'a': 1}`) create a `struct.Map`.

```zinnia
import struct
```

## `class Map`

A hash map. Keys use `hash()` and `==`, so any value works as a key,
including objects that define `hash()` and `==`.

| Member | Description |
| --- | --- |
| `Map(sz=31)` | An empty map with `sz` hash buckets. |
| `m[k] = v` | Associates `v` with `k`. Returns the previous value, if any. |
| `m[k]` | The value for `k`, or `None`. |
| `k in m` | Whether `m` has an entry for `k`, even one whose value is falsy. |
| `remove(k)` | Removes the entry for `k` and returns its value. |
| `get_or_default(k, d)` | The value for `k`, or `d` if there's no entry. |
| `get_or_else(k, fn)` | The value for `k`, or `fn(k)` if there's no entry. |
| `put_if_absent(k, v)` | Inserts `v` if there's no entry for `k`. |
| `compute(k, fn)` | Sets `k` to `fn(k, old_value)`. Removes the entry if the result is falsy. |
| `compute_if_absent(k, fn)` | If there's no entry for `k`, sets it to `fn(k)` and returns that. |
| `compute_if_present(k, fn)` | If there's an entry for `k`, sets it to `fn(k, value)` and returns that. |
| `keys` | The keys, in insertion order. |
| `iter()` | Iterates `(key, value)` pairs in insertion order. |
| `each(fn)` | Calls `fn(k, v)` for each entry. |

```zinnia
ages = {'Ana': 31, 'Bo': 27}
ages['Cy'] = 40
for (name, age) in ages {
  io.println(cat(name, ' is ', age))
}
io.println('Bo' in ages, ages.get_or_default('Dee', 0))   ; (True, 0)
```

## `class Set`

| Member | Description |
| --- | --- |
| `Set(sz=255)` | An empty set. |
| `insert(k)` | Adds `k`. |
| `remove(k)` | Removes `k`. |
| `k in s` | Whether `k` is in the set. |

## `class TreeSet`

A sorted set implemented as an AVL tree. Elements must be comparable with `<`
and `cmp()`.

| Member | Description | Cost |
| --- | --- | --- |
| `insert(v)` | Adds `v`. | O(log N) |
| `insert_all(values)` | Adds each value. | O(N log N) |
| `remove(v)` | Removes `v`. | O(log N) |
| `v in t` | Membership. | O(log N) |
| `sorted()` | An `Array` of the elements in order. | O(N) |
| `iter()` | Iterates the elements in order. | O(N) |

```zinnia
tree = struct.TreeSet()
tree.insert_all(5, 1, 7, 2)
io.println(tree.sorted())   ; [1, 2, 5, 7]
```

## `class Cache`

| Member | Description |
| --- | --- |
| `Cache(sz=31)` | An empty cache. |
| `get(k, factory, default=None)` | The cached value for `k`. On a miss, stores and returns `factory(k)`, or `default` if the factory raises. |
| `clear(k=None)` | Removes `k`, or everything when `k` is omitted. |

## `class LoadingCache`

A `Cache` with a fixed factory.

```zinnia
squares = struct.LoadingCache(factory: n -> n * n)
squares.get(12)     ; 144, computed once
squares.clear(12)   ; forget one entry
squares.clear()     ; forget everything
```
