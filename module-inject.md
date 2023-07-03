# `module inject`

## Dependency injection

This module adds support for [dependency injection](https://en.wikipedia.org/wiki/Dependency_injection) achieved through annotations. Class, methods, and functions can all be annotated with DI-related annotations to achieve injector functionality. A simple example below:

```jasper
class MyClass1 {}

@inject.Inject(params: [MyClass1])
class MyClass2 {
  new(field myobj1) {}
}

injector = inject.Injector()
injector.get(MyClass2)
```

In the above example, MyClass2 is annotated with the `@inject.Inject` annotation which tells the injector how to construct the `myobj1` field.

See [examples/inject](https://github.com/jeffmanzione/jasper/tree/master/examples/inject) for examples.
