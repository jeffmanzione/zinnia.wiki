# `module classes`

Creates classes at runtime from builders that generate Zinnia source. It is
mostly used by annotations: [[async|module-async]]'s `@Actor` and
[[build|module-build]]'s `@WithBuilder` both use it.

```zinnia
import classes
```

## `classes.factory.create_class(name, module)`

Returns a class builder. The class is defined in `module`, so that module's
imports and names are visible to its code.

### Class builder

| Method | Description |
| --- | --- |
| `with_field(name)` | Declares a field. |
| `get_constructor()` | The constructor builder. |
| `add_method(name)` | Adds a method and returns its builder. |
| `build()` | Compiles and returns the `Class`. It is also added to the module. |
| `to_s()` | The generated source. |

### Constructor builder

* `with_parameter(name, is_field=False, default_value=None)`. Pass
  `default_value` as source text, such as `'1 + 2'`.
* `with_statement(source)`.

### Method builder

* `with_parameter(name, default_value=None)`.
* `with_statement(source)`.
* `as_async()`: makes the method `async`.

All builder methods return the builder, so calls chain.

## Example

```zinnia
import classes
import io

builder = classes.factory.create_class('Test1', self)
builder.get_constructor().with_parameter('test', True, '1 + 2')
builder.add_method('to_s').with_statement('str(test)')

io.println(builder)        ; the generated source
Test1Class = builder.build()
io.println(Test1Class())   ; 3
```
