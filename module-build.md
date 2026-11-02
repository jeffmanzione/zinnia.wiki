# `module build`

Generates builder classes.

```zinnia
import build
```

## `@build.WithBuilder(name=None)`

Generates a builder class for the annotated class. The builder is named
`<Class>Builder` unless you pass a name. It has a `set_<field>(value)` method
for each field, and `build()` returns a new instance with those fields set.

The annotation also adds a `builder_of_<Class>()` function to the module.

```zinnia
import build
import io

@build.WithBuilder
class Dog {
  field age, weight, breed
  method to_s() cat('Dog(age=', age, ',weight=', weight, ',breed=', breed, ')')
}

io.println(
    DogBuilder()
        .set_age(5)
        .set_weight(15)
        .set_breed('Poodle')
        .build())
; Dog(age=5,weight=15,breed=Poodle)
```

See [[Annotations]] for how annotations like this are written.
