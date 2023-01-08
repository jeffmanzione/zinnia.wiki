# `module async`

## Functions

* `async.value(x)`: Creates a future with the result [x]. This future always returns immediately.

## Classes

### `class Future`

Holds the future result of an asynchronous piece of work.

* `await`: Waits for the result of the future. E.g., `x = await some_future`.

* `then(fn)`: Returns a future to the result of passing the result of this future to [fn].

Example:

```jasper
say_hi = () async -> io.println('Hello, world!')
await say_hi()
```

### `class Completer`

A future which can be programmatically completed with a value.

* `Completer()`: Creates a `Completer`.

* `complete(x)`: Completes the completer with the value [x].

* `as_future()`: Returns a future to the completed value of the `Completer`.

Example:

```jasper
do_something = (c) async -> c.complete('Hello')
completer = async.Completer()
do_something(completer)
io.println(await completer.as_future())
```

### `class Process`

Represents work that is executing in a separate thread.

* `start()`: Executes the process in a new thread.

Example:

```jasper
def print_count(r) {
  for (_, i) in r {
    io.println(i)
  }
}
process = async.create_process(fn: print_count, args: (0:10))
await process.start()
```

### `class Remote`

Represents an object that exists in the heap of another process. This is returned when a remote process is created.

```jasper
@async.RemoteClass
class Test {
  field count
  new() { count = 0 }
  method inc_count() { count = count + 1 }
}

; create_remote() returns a RemoteTest object.
remote_test = async.create_remote(Test)

; Call inc_count() multiple times and await their results.
io.println(await async.all([
    remote_test.inc_count(),
    remote_test.inc_count(),
    remote_test.inc_count()]))
```
