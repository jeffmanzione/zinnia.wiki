# `module data`

Typed, compact numeric arrays and matrices, backed by C arrays.

```zinnia
import data
```

## Classes

| Arrays | Matrices | Element type |
| --- | --- | --- |
| `Int8Array` | `Int8Matrix` | 8-bit integer |
| `Int32Array` | `Int32Matrix` | 32-bit integer |
| `Int64Array` | `Int64Matrix` | 64-bit integer |
| `Float32Array` | `Float32Matrix` | 32-bit float |
| `Float64Array` | `Float64Matrix` | 64-bit float |

### Arrays

```zinnia
a = data.Int64Array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9])
data.Int64Array(5)          ; five zeros
a[3]                        ; 3
a[2:7:2]                    ; Int64Array([2, 4, 6])
a[7:2:(-1)]                 ; Int64Array([7, 6, 5, 4, 3])
a[2:9:2] = data.Int64Array([1, 2, 3, 4])
```

* `len()`
* `to_arr()`: a regular `Array`.
* `copy()`
* `reversed()`, `sorted()`: new arrays.
* `a[i]`, `a[range]` and `a[(i, j, ...)]`. Indexing with a range or a tuple
  returns a new array.
* `a[i] = v` and `a[range] = other_array`.

### Matrices

```zinnia
m = data.Int64Matrix([
  [0, 1, 2],
  [3, 4, 5]
])
m.shape()          ; (2, 3)
m[1, 2]            ; 5
m[1]               ; Int64Array([3, 4, 5]), a copy of the row
m[(0, 1), 0:2]     ; a 2x2 sub-matrix
m[1, 2] = 42       ; set one element
m[(0, 1), (0:2)] = data.Int64Matrix([[9, 9], [9, 9]])
```

* `shape()`
* `m[i]`: a copy of row `i`. To change an element, use `m[i, j] = v`, since
  assigning into the copy doesn't affect the matrix.
* `m[rows, cols]`: each of `rows` and `cols` can be an `Int`, a `Range` or a
  tuple of indices.

## Functions

* `zeros(type, n)`: an array of `n` zeros. `type` is `Int`, `Float`, `Char`
  or a data array class.
* `zeros2(type, rows, cols)`: a matrix of zeros.
