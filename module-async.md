# `module async`

Futures, completers, isolates and actors. For a conceptual overview, see
[[Concurrency]].

```zinnia
import async
```

## Functions

### `sleep(duration_sec)`

Returns a future that completes after at least `duration_sec` seconds (an
`Int` or a `Float`). It doesn't block the isolate: other tasks keep running.

```zinnia
await async.sleep(0.5)
```

### `all(futures)`

Returns a future to an array of the results of `futures`, in the same order.
If any future raises, awaiting `all` raises.

```zinnia
results = await async.all([f1, f2, f3])
```

### `spawn_isolate({fn, args=None, keep_alive=False})`

Creates an isolate (a new thread with its own heap) that will run
`fn(args)`. `args` is deep-copied into the new isolate. Call `start()` on the
result to run it. `start()` returns a future to `fn`'s result, which is
copied back.

With `keep_alive: True` the isolate keeps running after `fn` returns, so it
can serve actor calls.

```zinnia
iso = async.spawn_isolate(fn: (a, b) -> a * b, args: (6, 7))
io.println(await iso.start())   ; 42
```

### `spawn_actor(cls, args=None)`

Creates an instance of `cls` (constructed with `args`) in a new isolate and
returns a `<cls.name()>Proxy` for it. `cls` must be annotated with
`@async.Actor`, or this raises. If the constructor raises, `spawn_actor`
raises the same error.

```zinnia
counter = async.spawn_actor(Counter, 10)
io.println(await counter.inc(5))
```

## Classes

### `class Future`

The result of an asynchronous computation. Calling an `async` function
returns one.

* `await f`: waits for the result, or raises the error it completed with.
* `then(fn)`: returns a future to `fn(result)`.
* `then_async(fn)`: returns a future to `await fn(result)`, for when `fn` is
  itself async.

```zinnia
say_hi = () async -> 'Hello, world!'
io.println(await say_hi().then(s -> s + '!!'))
```

### `class Completer`

A future that is completed by hand.

* `Completer()`: creates an uncompleted completer.
* `complete(v=None)`: completes the future with `v` and resumes everything
  awaiting it. Raises if the completer is already completed.
* `as_future()`: returns the future.
* `completed`: `True` once `complete()` has been called.

```zinnia
do_something = (c) async -> c.complete('Hello')
completer = async.Completer()
do_something(completer)
io.println(await completer.as_future())
```

### `class Actor` (annotation)

`@async.Actor` makes a class usable with `spawn_actor()`. It generates a class
`<Name>Proxy` in the class's module. For every method of the class other than
`new`, the proxy has a method with the same name that sends the call to the
actor and returns a future to the result. `proxy.target()` returns the
underlying `ActorRef`.

```zinnia
@async.Actor
class Counter {
  field count
  new(start) { count = start }
  method inc(n) {
    count = count + n
    return count
  }
}
```

The actor handles calls one at a time, in the order each caller sends them.
Arguments and results are deep-copied. An error raised by the method is
re-raised where the call's future is awaited. Calling a method the class
doesn't define raises at the call site.

## Deprecated names

| Deprecated | Use instead |
| --- | --- |
| `create_process({fn, args=None, is_remote=False})` | `spawn_isolate(fn:, args:, keep_alive:)` |
| `create_remote(cls, args=None)` | `spawn_actor(cls, args)` |
| `@async.RemoteClass` | `@async.Actor` |
| `Remote<Name>` (generated class) | `<Name>Proxy` |
| `proxy.remote()` | `proxy.target()` |

## Examples

[examples/async](https://github.com/jeffmanzione/zinnia/tree/master/examples/async):
`futures.zn`, `completers.zn`, `isolate.zn` and `actors.zn`.
