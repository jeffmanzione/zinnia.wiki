# Language Guide

A tour of Zinnia's syntax and semantics. Every snippet here runs with the
current `zinnia` binary.

## Basics

### Comments

```zinnia
; A line comment runs from ';' to the end of the line.
/* An inline or
   multi-line comment. */
```

### Statements and blocks

Statements end at a newline. Blocks use braces. A block whose body is a single
statement can drop its braces:

```zinnia
if x > 3 io.println('big')
for k in 0:3 io.println(k)
```

### Variables

Variables are created when first assigned. There are no declarations.

A name is resolved in the current scope first, then in enclosing scopes
(which is how lambdas capture variables), then among the module's members,
then in `builtin`.

Plain assignments at the top level of a file are local to the module's
top-level code. Lambdas defined there capture them, but named functions and
classes do not see them. To make a value visible module-wide (and to other
modules), assign it as a member of the module with `self.`:

```zinnia
limit = 3            ; local to the top-level code
self.MAX = 10        ; module member: visible in functions, classes, and as mod.MAX

function check(n) n < MAX       ; OK
function broken(n) n < limit    ; wrong: `limit` is not visible here
f = n -> n < limit              ; OK: lambdas capture it
```

```zinnia
x = 5
(a, b) = (1, 2)        ; tuple destructuring
[c, d] = [10, 20]      ; array destructuring
```

### Constants

`const` declares a variable that can't be reassigned. Reassigning it raises an
`Error` at runtime, including from a closure:

```zinnia
const limit = 10
limit = 11               ; Error: Cannot reassign const 'limit'.
```

### Values and types

| Type | Literal or constructor | Notes |
| --- | --- | --- |
| `None` | `None` | The absent value. |
| `Bool` | `True`, `False`, `Bool(x)` | `Bool('false')` is `False`. |
| `Int` | `42`, `-7`, `Int('42')`, `Int(3.9)` | 64-bit. `Int(3.9)` is `3`. |
| `Float` | `3.5`, `Float('2.5')` | Double precision. |
| `String` | `'hello'` | Mutable. `extend()` appends in place. |
| `IString` | `i'hello'` | Immutable and interned. Cheap to compare and hash. Good for keys. |
| `Tuple` | `(1, 'a', 3.0)` | Immutable, fixed size. |
| `Array` | `[1, 2, 3]` | Growable. Assigning past the end pads with `None`. |
| `Map` | `{'a': 1, 'b': 2}` | A `struct.Map`. See [[module-struct]]. |
| `Range` | `0:10`, `0:10:2` | `start:end` or `start:end:step`. The end is exclusive. |
| `Function` | `function f() {}`, `x -> x + 1` | First class. |

`Int`, `Float` and `Bool` are primitives. Everything else is an object. `is`
tests an object's class, including superclasses, and only works on objects:

```zinnia
x = {}
io.println('a' is String, i'a' is IString, [1] is Array, x is struct.Map)
; (True, True, True, True)
```

A line that starts with `{` is a block, so write `x = {}` rather than starting
a statement with a map literal.

Use the builtin `is_string(x)` to accept either kind of string.

### Truthiness

Only `None` and `False` are falsy. `0`, `0.0`, `''` and `[]` are all truthy.

```zinnia
~None     ; True
~0        ; False
~~x       ; converts x to a Bool
```

### Operators

From lowest to highest precedence:

| Operators | Meaning |
| --- | --- |
| `if c then a else b` | Conditional expression (`then` is optional). |
| `or` | Logical or, short-circuiting. |
| `and` | Logical and, short-circuiting. |
| `==` `!=` | Equality. Overridable with `method ==` and `method !=`. |
| `<` `>` `<=` `>=` | Comparison. |
| `is` | Class membership: `x is Foo`. Binds like a comparison, so `a is Array or a is Tuple` works as expected. |
| `in` `notin` | Membership. Calls `__in__`. Works with `String`, `Map`, `Set`, `TreeSet`, `Range` and your own classes. |
| `+` `-` | Addition and subtraction. `+` also concatenates strings. |
| `*` `/` `%` | Multiplication, division and remainder. `/` is integer division on `Int`s. Dividing an `Int` by zero raises an `Error`. Arithmetic on `Bool`s raises an `Error`. |
| `\|` | Bitwise or on `Int`s. On objects or `None`, `a \| b` gives `a` unless `a` is `None`, so it doubles as a default operator: `args.port \| 8080`. |
| `^` | Bitwise xor. |
| `&` | Bitwise and. |
| `~` `!` `-` `await` | Not, not, negation, and await. |
| `a:b:c` | Range. |
| `x.y` `x[i]` `f(...)` `\|x\|` | Member access, indexing, calls and length. `\|x\|` is `x.len()`. |

### Strings

```zinnia
s = 'Hello'
s.extend(', world')            ; mutates s
t = s + '!'                    ; new String
'it\'s\n'                      ; escapes: \' \n \t \\ ...
cat('a', 1, ' ', 2.5)          ; 'a1 2.5'. Calls str() on each argument.
strfmt('%v is %d', 'x', 3)     ; 'x is 3'
', '.join([1, 2, 3])           ; '1, 2, 3'
'  hi  '.trim()                ; 'hi'
'a,b'.split(',')               ; ['a', 'b']
'abcabc'.find('c')             ; 2
'abc'.substr(1)                ; 'bc'
'abc'[1]                       ; 'b'
```

See [[module-builtin]] for the full string API.

## Control flow

```zinnia
if x > 0 {
  io.println('positive')
} else if x < 0 {
  io.println('negative')
} else {
  io.println('zero')
}

while i < 10 {
  i = i + 1
  if i == 3 continue
  if i == 8 break
}

; C-style for: init, condition, step. Parentheses are optional.
for i = 0, i < 10, i = i + 1 {
  io.println(i)
}

; For-each. Iterating an Array, Tuple, String or Range yields (index, value).
; Iterating a Map yields (key, value).
for (i, v) in ['a', 'b'] io.println(cat(i, v))
for (k, v) in {'x': 1} io.println(cat(k, '=', v))
for (_, n) in 0:5 io.println(n)
```

Any object with an `iter()` method that returns an iterator (an object with
`has_next()` and `next()`) can be used in a for-each. See `Iterator` in
[[module-builtin]].

### Conditional expression

```zinnia
label = if n == 1 then 'item' else 'items'
```

### Exit

`exit` stops the program. `exit 2` sets the process exit code.

## Functions

```zinnia
function add(a, b) {
  return a + b
}

; A single-expression body needs no braces or return.
function square(x) x * x

; Default values.
function greet(name, greeting='Hello') cat(greeting, ', ', name)

; Named parameters: wrap the list in braces and pass name: value.
function connect({host, port=80}) cat(host, ':', port)
connect(host: 'localhost')
connect(port: 8080, host: 'example.com')
```

`def` is an older synonym for `function`.

The value of the last expression in a function body is returned if there is no
explicit `return`.

### Lambdas and closures

```zinnia
double = x -> x * 2
add = (a, b) -> a + b
log = (msg) {
  io.println(msg)
}
counter = () {
  count = 0
  return () {
    count = count + 1
    return count
  }
}()
```

Lambdas capture variables from their enclosing scope.

### Calling with tuples

A function that takes several parameters receives them as one tuple. So
`f(1, 2)` and `f((1, 2))` are equivalent, and a function with a single
parameter called with several arguments receives them as a tuple:

```zinnia
function first(args) args[0]
first(1, 2, 3)   ; 1
```

Builtins such as `cat` and `strfmt` use this to take any number of arguments.

### Evaluation order

The elements of a tuple, array literal or argument list are evaluated **right
to left**:

```zinnia
f = (x) {
  io.println(x)
  return x
}
a = [f(1), f(2), f(3)]   ; prints 3, 2, 1. a is still [1, 2, 3].
```

This matters when the elements have side effects, such as sending several
actor calls in one array literal.

### Async functions

Mark a function `async` to make calling it return a `Future`. Inside it, and
at the top level of a module, `await` waits for a future without blocking the
thread. See [[Concurrency]].

```zinnia
function fetch() async {
  await async.sleep(1)
  return 42
}
io.println(await fetch())

later = () async -> 'done'
```

## Classes

```zinnia
class Point {
  static ORIGIN = Point(0, 0)

  ; `field` on a constructor parameter declares a field of that name and
  ; assigns the argument to it.
  new(field x, field y) {}

  method norm2() x * x + y * y    ; fields and methods resolve without self.

  method to_s() cat('Point(', x, ', ', y, ')')
}

p = Point(3, 4)
io.println(p.norm2())     ; 25
io.println(p)             ; Point(3, 4). io.println calls to_s().
io.println(Point.ORIGIN)
```

* Construct an instance by calling the class: `Point(1, 2)`. Use `new(...)`
  to declare the constructor. It is optional.
* Declare other fields with `field a, b`. A field may be declared only once,
  so don't repeat a name that is already a `field` constructor parameter.
* Inside methods, `self` is the instance. Fields and methods can be used
  unqualified.
* Constructors can take named parameters: `new({field host, field port=80})`.
* Fields that are never assigned read as `None`.
* Reflection: `obj.class()`, `cls.name()`, `cls.module()`, `cls.super()`,
  `cls.methods()`, `cls.all_methods()`, `cls.fields()`,
  `cls.is_subclass_of(other)`, `obj.$get('name')` and
  `obj.$set('name', value)`.

### Inheritance

```zinnia
class Animal {
  new(field name) {}
  method speak() cat(name, ' makes a sound')
}

class Dog : Animal {
  new(name) {
    super(Animal)(name)     ; call the parent constructor
  }
  method speak() cat(name, ' barks')
}

Dog('Rex') is Animal        ; True
```

A class has at most one parent (multiple inheritance is not supported). A
parent in another module is written `module.Class`, as in
`class MyError : error.Error`.

### Operator overloading and protocols

| Method | Used by |
| --- | --- |
| `to_s()` | `str(x)`, `cat()`, `io.println` |
| `method ==(other)`, `method !=(other)` | `==`, `!=` |
| `method [](i)` | `x[i]` |
| `method []=(i, v)` | `x[i] = v` |
| `__in__(v)` | `v in x`, `v notin x` |
| `__cmp__(other)` | `cmp()`, `sort()` |
| `hash()` | `hash()`, keys of `Map` and `Set` |
| `iter()` | `for ... in x` |

```zinnia
class Bag {
  field items
  new() { items = [] }
  method [](i) items[i]
  method []=(i, v) { items[i] = v }
  method __in__(v) items.has(e -> e == v)
}
```

### Annotations

Classes, methods and functions can be annotated with `@Name` or
`@Name(args)`. An annotation is any class with an `annotate()` method, which
runs when the annotated item is defined. See [[Annotations]].

## Modules

Each `.zn` file is a module, named after the file. Top-level code runs once,
the first time the module is imported.

```zinnia
import io                          ; standard library module
import math as m                   ; alias
import 'examples/module/one/one'   ; by path (relative to the working directory), bound as `one`
```

* At module level, `self` is the module: `self.x = 1` defines a module member
  (see [Variables](#variables)), and `self.name()` returns its name. Functions
  and classes are members automatically.
* `__main` is `True` only in the module that was run directly.
* `args` holds the program's command-line arguments (see
  [[Getting Started]]).
* `builtin` is imported implicitly into every module.
* Module members are shared by every isolate. Module initialization always
  runs once, on the main isolate. See [[Concurrency]].

## Errors

```zinnia
import error

try {
  raise error.Error('Something went wrong')
} catch e {
  io.errorln(e)            ; the message plus a colored stack trace
  io.println(e.message)
}
```

* `raise` takes an `error.Error` (or a subclass). Raising anything else is
  itself an error.
* Runtime faults (calling a missing method, a bad index and so on) raise
  `Error`s that can be caught the same way.
* Errors propagate through `await`: an error raised inside an async function,
  an isolate or an actor method is re-raised where its future is awaited.
* An uncaught error ends the program with exit code `1`.

Define your own errors by subclassing:

```zinnia
class NotFound : error.Error {
  new(what) {
    super(error.Error)(cat(what, ' not found'))
  }
}
```

See [[module-error]].
