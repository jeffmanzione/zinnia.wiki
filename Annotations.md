# Annotations

Classes, methods and functions can be decorated with annotations, written
`@Name` or `@Name(args)`. As in Java the syntax is declarative, but in Zinnia
an annotation is ordinary code that runs when the annotated item is defined.
That makes annotations a tool for code generation.

## Using annotations

```zinnia
import build

@build.WithBuilder
class Dog {
  field age, weight, breed
}

dog = DogBuilder().set_age(5).set_weight(15).set_breed('Poodle').build()
```

Annotations can take positional or named arguments, and several can be
stacked:

```zinnia
@net.HttpRequestController(IndexMatcher)
@inject.Inject(keys: [IndexHtml, net.HttpResponse])
class IndexController {
  new(field index_html, field http_response) {}

  @net.Get
  method get() {
    http_response.add_content(index_html)
  }
}
```

## Annotations in the standard library

| Annotation | Module | Purpose |
| --- | --- | --- |
| `@async.Actor` | [[async\|module-async]] | Makes a class usable with `spawn_actor()`. Generates `<Name>Proxy`. |
| `@build.WithBuilder` | [[build\|module-build]] | Generates `<Name>Builder`. |
| `@inject.Inject`, `@inject.Provides`, `@inject.Singleton` | [[inject\|module-inject]] | Dependency injection. |
| `@net.HttpRequestController`, `@net.RequestController`, `@net.Get` and the other verbs, `@net.Rpc` | [[net\|module-net]] | HTTP routing. |
| `@test.TestClass`, `@test.Test`, `@test.SetUp`, `@test.TearDown` | [[test\|module-test]] | Unit tests. |

## Writing an annotation

An annotation is any class with an `annotate()` method. When the annotated
class, method or function is defined, Zinnia:

1. Constructs the annotation with the given arguments, as in
   `MyAnnotation(args)`.
2. Records the instance on the target, where `cls.all_annotations()` or
   `fn.annotations` can find it.
3. Calls `annotation.annotate(target)`.

A marker annotation needs no logic:

```zinnia
class Experimental {
  method annotate(_) {}
}

@Experimental
class NewThing {}

io.println(NewThing.all_annotations().has(a -> a is Experimental))   ; True
```

An annotation that generates code can use [[classes|module-classes]]. For
example, a simplified `@WithBuilder`:

```zinnia
import classes

class WithBuilder {
  method annotate(cls) {
    builder = classes.factory.create_class(cat(cls.name(), 'Builder'), cls.module())
    build_method = builder.add_method('build')
        .with_statement(cat('o = ', cls.name(), '()'))
    cls.fields().each((f) {
      builder.add_method(cat('set_', f))
          .with_parameter(f)
          .with_statement(cat('self._', f, ' = ', f))
          .with_statement('return self')
      build_method.with_statement(cat('o.', f, ' = self._', f))
    })
    build_method.with_statement('return o')
    builder.build()   ; defines DogBuilder (etc.) in the annotated class's module
  }
}
```

An annotation with parameters declares them in its constructor:

```zinnia
class Route {
  new(field path) {}
  method annotate(fn) {}
}

class Controller {
  @Route('/users')
  method users() {}
}
```

Read annotations back with `fn.annotations` and `cls.all_annotations()`, as
the `test` and `net` modules do.
