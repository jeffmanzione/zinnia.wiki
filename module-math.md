# `module math`

Math functions and constants. The functions accept `Int`s or `Float`s.

```zinnia
import math
```

## Constants

| Constant | Value |
| --- | --- |
| `math.PI` | 3.141592653589793 |
| `math.E` | Euler's number, `exp(1)` |
| `math.EPSILON` | 0.000001, for approximate comparisons |

## Functions

| Function | Description |
| --- | --- |
| `abs(x)` | Absolute value. Returns an `Int` for an `Int`. |
| `ceil(x)`, `floor(x)` | Round up or down, as a `Float`. |
| `pow(x, y)` | `x` to the power `y`, as a `Float`. |
| `sqrt(x)` | Square root. |
| `exp(x)` | `e` to the power `x`. |
| `log(x, base=math.E)` | Logarithm. |
| `ln(x)`, `log10(x)` | Natural and base-10 logarithms. |
| `mod(n, d)` | Remainder. An `Int` for `Int` inputs; uses `fmod` otherwise. Raises on an `Int` `d` of `0`. |
| `div(n, d)` | `(n / d, mod(n, d))`. |
| `safe_divide(n, d)` | `n / d`, or `None` if `d` is `0`. |
| `min(seq)`, `max(seq)` | Smallest or largest element of an array. |
| `sin`, `cos`, `tan`, `asin`, `acos`, `atan` | Trigonometry, in radians. |

```zinnia
io.println(math.sqrt(16), math.pow(2, 10), math.mod(7, 3))   ; (4, 1024, 1)
io.println(math.log(8, 2), math.max([3, 9, 4]))              ; (3, 9)
```

Floats print in their shortest form, so `4.0` prints as `4`.

The `%` operator also works on `Float`s. Dividing an `Int` by zero with `/` or `%` raises an `Error`.
