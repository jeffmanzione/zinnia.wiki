# `module test`

A small unit-testing framework built on annotations.

```zinnia
import test

self.expect = test.expect

test.Tester().test(self)

@test.TestClass
class MathTest {
  field values

  @test.SetUp
  method set_up() {
    values = [3, 1, 2]
  }

  @test.Test
  method test_sort() {
    expect(sort(values), [1, 2, 3])
  }

  @test.Test
  method test_raises() {
    test.expect_raises(() -> values[10].foo(), error.Error)
  }
}
```

`test.Tester().test(self)` can appear before the classes it tests. It only
runs after the module has loaded.

## Annotations

| Annotation | Applies to | Meaning |
| --- | --- | --- |
| `@test.TestClass` | class | Contains tests. |
| `@test.Test` | method | A test. |
| `@test.SetUp` | method | Runs before each test. |
| `@test.TearDown` | method | Runs after each test. |

Every test runs on a fresh instance of its class.

## Assertions

Each raises a `test.ExpectError` (a subclass of `error.Error`) on failure.

| Function | Passes when |
| --- | --- |
| `expect(actual, expected)` | `actual == expected` |
| `expect_not(actual, not_expected)` | `actual != not_expected` |
| `expect_is(actual, cls)` | `actual is cls` |
| `expect_raises(fn, error_class=None)` | `fn()` raises, and the error is an `error_class` if one is given |

## `class Tester`

`Tester().test(module)` runs every test in the module's `@test.TestClass`
classes. It prints each failure with its error and stack trace, then a
summary like `Tests [8/9] passed.` It raises an error if any test failed or no
tests were found, so the program exits nonzero.

## Running tests with Bazel

```python
load("@zinnia//zinnia:zinnia.bzl", "zinnia_test")

zinnia_test(
    name = "math_test",
    main = "math_test.zn",
)
```

```shell
bazel test //...
```

See [[Bazel Rules]].
