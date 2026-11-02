# Concurrency

Zinnia has two levels of concurrency:

1. **Asynchronous code within an isolate.** `async` functions, futures and
   completers let one thread interleave many tasks. A task that awaits gives
   up the thread until its future completes.
2. **Parallelism across isolates.** An isolate is an independent VM thread
   with its own heap. Isolates share no mutable objects: data passed between
   them is deep-copied, and actors give a message-passing interface to an
   object that lives in another isolate.

Everything here comes from the [[async|module-async]] module.

## Futures and `await`

Calling an `async` function returns a `Future` right away. `await` suspends
the current task until the future completes, then gives its value, or raises
its error.

```zinnia
import async
import io

work = () async {
  await async.sleep(2)      ; non-blocking sleep
  io.println('Hard work done!')
  return 42
}

f = work()                  ; starts running; returns a Future
io.println('Waiting...')
io.println(await f)         ; 42
```

* `await` is allowed in `async` functions and at the top level of a module.
* `async.all(futures)` returns a future to an array of all the results, in
  order.
* `future.then(fn)` returns a future to `fn(result)`.
* Blocking native work, such as file I/O, sockets and `async.sleep`, runs on
  a shared blocking pool. The isolate's thread is free to run other tasks
  while it waits.

## Completers

A `Completer` is a future you complete by hand. It is handy for bridging
callbacks to `await`.

```zinnia
completer = async.Completer()

() async {
  await async.sleep(2)
  completer.complete('finished')
}()

io.println(await completer.as_future())   ; 'finished'
```

Calling `complete()` twice raises an error. `completer.completed` reports
whether it has been completed.

## Isolates

`async.spawn_isolate()` runs a function on a new thread with its own heap.
`start()` returns a future to the function's result.

```zinnia
iso = async.spawn_isolate(fn: (a, b) -> a + b, args: (2, 3))
io.println(await iso.start())    ; 5
```

* `args` is **deep-copied** into the new isolate, and the result is copied
  back. Changes on one side are never visible on the other:

  ```zinnia
  arr = [1, 2]
  iso = async.spawn_isolate(
      fn: (a) {
        a.append(3)
        return a
      },
      args: arr)
  io.println(await iso.start(), arr)   ; ([1, 2, 3], [1, 2])
  ```

* An error raised in the isolate is re-raised where `start()`'s future is
  awaited.
* `keep_alive: True` keeps the isolate running after `fn` returns so it can
  serve actor calls. `spawn_actor()` uses this.

## Actors

An actor is an object that lives in its own isolate. You talk to it through a
proxy: each method call becomes a message to the actor's isolate and returns a
future to the result.

```zinnia
import async
import error
import io

@async.Actor
class Counter {
  field count
  new(start) { count = start }
  method inc(n) {
    count = count + n
    return count
  }
  method fail() { raise error.Error('nope') }
}

c = async.spawn_actor(Counter, 10)   ; c is a CounterProxy
io.println(await c.inc(5))           ; 15

try {
  await c.fail()
} catch e {
  io.println(e.message)              ; 'nope'
}
```

How it works:

* `@async.Actor` generates a proxy class named `<Name>Proxy` in the same
  module. It has one method for each method of the class (other than `new`),
  plus `target()`, which returns the underlying `ActorRef`.
* `async.spawn_actor(cls, args)` spawns a keep-alive isolate, constructs
  `cls(args)` there, and returns a proxy wrapping a reference to it. It raises
  if `cls` is not annotated with `@async.Actor`.
* Each proxy call posts a message to the actor isolate's inbox. The actor
  handles messages one at a time, in the order each caller sent them, so its
  state needs no locks.
* Arguments and return values are deep-copied between isolates.

Error semantics:

| Situation | Result |
| --- | --- |
| An actor method raises | The error is re-raised where the call's future is awaited. |
| The actor's constructor raises | `spawn_actor` raises that error. |
| Calling a method the actor class doesn't define | Raises `Failed to find method '...'` at the call site. |

Calls dispatch only to methods defined on the actor's class, not to arbitrary
members of the instance.

Remember that argument lists evaluate right to left (see
[[Language Guide|Language-Guide#evaluation-order]]). In
`async.all([c.inc(1), c.inc(1)])` the second call is *sent* first, though the
results still come back in list order.

### A web server is an actor

`net.Application.start()` spawns an `ApplicationRunner` actor per application,
and `net.Server.run()` awaits all of them. See [[module-net]].

## Modules and isolates

Classes and module members are **shared** between isolates, not copied. Every
isolate sees the same module objects.

* Module initialization (running a module's top-level code) always happens
  **once, on the main isolate**. If an isolate imports a module that hasn't
  been initialized yet, it sends a request to the main isolate and waits for
  the result. Concurrent imports of the same module wait for that single
  initialization.
* If initialization fails, the error is delivered to every isolate waiting on
  the module, and the module stays failed.
* Because module members are shared, treat them as read-only after
  initialization. Keep mutable state inside actors or local objects.

## Migrating from the old API

The process/remote API was renamed. The old names still work but are
deprecated:

| Old | New |
| --- | --- |
| `async.create_process(fn:, args:, is_remote:)` | `async.spawn_isolate(fn:, args:, keep_alive:)` |
| `async.create_remote(cls, args)` | `async.spawn_actor(cls, args)` |
| `@async.RemoteClass` | `@async.Actor` |
| Generated `Remote<Name>` class | `<Name>Proxy` |
| `proxy.remote()` | `proxy.target()` |
| `class Process` / `class Remote` | `Isolate` / `ActorRef` |

## Further reading

* [[module-async]]: API reference.
* [[VM Internals]]: how isolates, frames and messages are implemented.
* Examples:
  [examples/async](https://github.com/jeffmanzione/zinnia/tree/master/examples/async).
