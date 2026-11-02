# `module inject`

[Dependency injection](https://en.wikipedia.org/wiki/Dependency_injection)
driven by annotations. An `Injector` builds objects by resolving their
declared dependencies, recursively.

```zinnia
import inject
```

## Example

```zinnia
import inject
import io

class Config {
  new() {
    self.greeting = 'Hello'
  }
}

@inject.Inject(keys: [Config])
class Greeter {
  new(field config) {}
  method greet(name) cat(config.greeting, ', ', name, '!')
}

class Database {
  new(field url) {}
}

class AppProviders : inject.ProviderSet {
  @inject.Provides(key: Database, singleton: True)
  method database() {
    return Database('db://localhost')
  }
}

injector = inject.Injector().install(AppProviders())
io.println(injector.get(Greeter).greet('world'))   ; Hello, world!
io.println(injector.get(Database).url)
```

## How dependencies are resolved

`injector.get(key)` looks up how to build `key`, which may be a class or a
`Key`:

1. If a provider is installed for the key, it is used. A provider is a
   `@Provides` method, a function, or a class.
2. Otherwise the class is constructed directly. If it has `@Inject(keys: ...)`,
   each key is resolved first and passed to the constructor in order.

Within one `get()` call, each key is built at most once, so shared
dependencies are shared. Singletons are kept for the life of the injector.

`injector.get(inject.Injector)` returns the injector itself.

## API

### `class Injector`

* `install(provider_set)`: installs every `@Provides` method of a
  `ProviderSet`, its `bind()`s and nested sets. Calls its `init()` first.
* `install(key, provider=key)`: binds `key` to a class or function.
* `get(key)`: builds the value for `key`.

Both forms of `install` return the injector, so calls can be chained.

### Annotations

| Annotation | On | Meaning |
| --- | --- | --- |
| `@inject.Inject(keys: [...], singleton=False)` | class | The constructor takes these dependencies, in order. |
| `@inject.Provides(key: K, params: [...], singleton=False)` | method | This method provides `K`. `params` are resolved and passed in. |
| `@inject.Singleton` | class or method | Build once per injector. |

### Other classes

* `ProviderSet`: subclass it to group providers. It also has
  `bind(from, to=from)` and `install(other_set)`, and you can override
  `init()`.
* `Key(cls, annot=None)`: a key, for when the same class needs to be bound
  more than once under different names.
* `Provider(key)`: inject a zero-argument function that builds the value
  lazily, instead of the value itself:

  ```zinnia
  @inject.Inject(keys: [inject.Provider(Database)])
  class Lazy {
    new(field db_provider) {}
    method query() db_provider().url
  }
  ```

The [[net|module-net]] framework is built on this module. See
[examples/inject](https://github.com/jeffmanzione/zinnia/tree/master/examples/inject).
