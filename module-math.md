# `module math`

## Members

* `math.EPSILON`: A very small double number. Hardcoded as 0.000001.

* `math.PI`: The ratio of the circumference of a circle to its diameter. Hardcoded as 3.141592653589793.

* `math.E`: Euler's number. Equivalent to `exp(1)`.

## Functions

* `min(sequence)`: Returns the smallest element in [sequence].

* `max(sequence)`: Returns the largest element in [sequence].

* `pow(num, power)`: Returns [num]^[pow].

* `abs(x)`: Returns the absolute value of [x]; if [x] < 0, -[x], otherwise [x].

* `ceil(x)`: Returns [x] rounded up to the nearest integer value.

* `floor(x)`: Returns [x] rounded down to the nearest integer value.

* `log(x, base=math.E)`: Returns the logarithm with base [base] of [x]. [base] is defaulted to math.E.

* `ln(x)`: Returns log base e of [x].

* `log10(x)`: Returns log base 10 of [x].

* `sqrt(x)`: Returns the square root of [x]. Equivalent to pow(x, 0.5).

* `mod(x, y)`: Returns the remainder of the division of [x] by [y].

* `div(x, y)`: Returns the result of dividing [x] by [y] and the remainder of [x] divided by [y] in a tuple.
