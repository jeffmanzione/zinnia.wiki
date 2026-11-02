# `module error`

Errors and stack traces.

```zinnia
import error
```

## `class Error`

A runtime error that can be raised with `raise` and caught with
`try { } catch e { }`.

* `Error(message)`: creates an error.
* `message`: the message.
* `stacktrace`: an array of `StackLine`s, innermost first.
* `to_s()`: the message, the offending source line with the failing token
  highlighted, and the stack trace, in color.

The VM raises `Error`s for runtime faults too, such as a missing method, a
bad index, an operator applied to the wrong types, or reassigning a `const`.

```zinnia
try {
  raise error.Error('Very important x is unexpectedly None.')
} catch e {
  io.errorln(e)            ; formatted message and stack trace
  io.println(e.message)
}
```

`raise` only accepts an `Error` or a subclass:

```zinnia
class NotFound : error.Error {
  new(what) {
    super(error.Error)(cat(what, ' not found'))
  }
}

try {
  raise NotFound('user')
} catch e {
  if e is NotFound io.println('missing')
}
```

Errors propagate across `await`. One raised inside an async function, an
isolate or an actor is re-raised where its future is awaited. An uncaught
error ends the program with exit code `1`.

## `class StackLine`

One frame of a stack trace.

* `module()`: the module.
* `function()`: the function, if any.
* `token()`: the source token, as a `Token(text, line, col)` with 0-based
  line and column.
* `has_source_map()`, `source_token()`, `source_linetext()`: positions in the
  original `.zn` source when running from compiled code.
* `to_s()`: `module.Class.function(file:line)`.
