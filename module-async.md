# `module async`

## Functions

* `future.value(x)`: Creates a future with the result [x]. This future always returns immediately.

## Classes

### `class Future`

Holds the future result of an asynchronous piece of work.

* `await`: Waits for the result of the future. E.g., `x = await some_future`.

* `then(fn)`: Returns a future to the result of passing the result of this future to [fn].

#### Example

    say_hi = () async -> io.println('Hello, world!')
    await say_hi()

### `class Completer`

A future which can be programmatically completed with a value.

* `Completer()`: Creates a `Completer`.

* `complete(x)`: Completes the completer with the value [x].

* `as_future()`: Returns a future to the completed value of the `Completer`.

#### Example

    do_something = (c) async -> c.complete('Hello')
    completer = async.Completer()
    do_something(completer)
    io.pri`ntln(await completer.as_future())