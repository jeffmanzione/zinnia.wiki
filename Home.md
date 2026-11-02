# Zinnia

Zinnia is a dynamically typed, object-oriented programming language with its own
compiler and process virtual machine, written in C. Programs compile to a
readable assembly format (`.zna`) or compact bytecode (`.znb`). You can run them
directly, bundle them, or package them into native executables with Bazel.

Influenced by: _Java_, _JavaScript_, _Python_ and _Dart_.

Highlights:

* Classes with fields, methods, static members, inheritance and operator
  overloading.
* First-class functions, lambdas and named or default parameters.
* `async`/`await` with futures and completers.
* Isolates and actors for parallelism without shared mutable state. See
  [[Concurrency]].
* Annotations that can generate code at load time. See [[Annotations]].
* Dependency injection, a small HTTP framework, JSON, sockets, time and data
  arrays in the standard library.
* Native C modules, linked statically with Bazel or loaded dynamically. See
  [[Native Modules]].
* A garbage-collected heap per isolate.

## Hello, world

`hello.zn`:

```zinnia
import io

io.print('Enter your name: ')
io.println('Hi, ' + io.IN.getline().rtrim() + '! Say hello to the world!')
```

```shell
zinnia hello.zn
```

The same program compiled to assembly (`zinniac -a hello.zn`) looks like this:

```
module hello
source 'hello.zn'
    lmdl  io       #0 7
    push  io       #2 0
    res   'Enter your name: ' #2 27
    call  print    #2 3
    ...
    exit  0
```

## Documentation

**Getting started**

* [[Getting Started]]: build Zinnia, then compile, run and package programs.
* [[Bazel Rules]]: `zinnia_library`, `zinnia_binary`, `zinnia_cc_library`,
  `zinnia_bundle` and `zinnia_test`, and using Zinnia from another Bazel
  module.

**The language**

* [[Language Guide]]: syntax, types, control flow, functions, classes, modules
  and errors.
* [[Annotations]]
* [[Concurrency]]: futures, completers, isolates and actors.
* [[Native Modules]]: extend Zinnia with C.

**Standard library**

| Module | Description |
| --- | --- |
| [[builtin\|module-builtin]] | Core types and functions, available everywhere |
| [[async\|module-async]] | Futures, completers, isolates and actors |
| [[build\|module-build]] | `@WithBuilder` builder generation |
| [[classes\|module-classes]] | Create classes at runtime |
| [[data\|module-data]] | Typed numeric arrays and matrices |
| [[dynamic\|module-dynamic]] | Load C shared libraries at runtime |
| [[error\|module-error]] | `Error` and stack traces |
| [[inject\|module-inject]] | Dependency injection |
| [[io\|module-io]] | Console and file I/O |
| [[json\|module-json]] | JSON serialization |
| [[math\|module-math]] | Math functions and constants |
| [[memory\|module-memory]] | Garbage collector control |
| [[net\|module-net]] | HTTP server framework |
| [[socket\|module-socket]] | TCP sockets |
| [[struct\|module-struct]] | Map, Set, TreeSet and caches |
| [[test\|module-test]] | Unit testing |
| [[time\|module-time]] | Clocks, timestamps, dates and timers |

**Internals and contributing**

* [[VM Internals]]: isolates, frames, the heap and garbage collector, module
  loading and threading.
* [[Development]]: building, testing, CI, dependencies and releases.

## Links

* Repository: <https://github.com/jeffmanzione/zinnia>
* Examples: <https://github.com/jeffmanzione/zinnia/tree/master/examples>
* Bazel registry: <https://github.com/jeffmanzione/bazel-registry>
