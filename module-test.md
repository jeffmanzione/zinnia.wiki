# `module test`

## Testing

Basic functionality for writing tests using annotations is provided from the `test` module. See the simple example below:

```jasper
@test.TestClass
class MyTest {
  @test.Test
  method test_cat() {
    expect(cat('a', 'b'), 'ab')
  }
}
```
