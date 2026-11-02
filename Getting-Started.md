# Getting Started

## Building Zinnia

Zinnia builds with [Bazel](https://bazel.build/install) 8 or later. The
repository pins the version in `.bazelversion`, so
[Bazelisk](https://github.com/bazelbuild/bazelisk) picks it up automatically.
Dependencies come from the Bazel Central Registry and from
[jeffmanzione/bazel-registry](https://github.com/jeffmanzione/bazel-registry),
both configured in `.bazelrc`.

```shell
git clone https://github.com/jeffmanzione/zinnia.git && cd zinnia
bazel build -c opt //zinnia //zinnia:zinniac //zinnia:zinnia-package //zinnia:zinnia-bundle
```

This produces four tools under `bazel-bin/zinnia/`:

| Tool | Target | Purpose |
| --- | --- | --- |
| `zinnia` | `//zinnia` | Runs a program from source, assembly, bytecode or a bundle. |
| `zinniac` | `//zinnia:zinniac` | Compiles `.zn` source to `.zna` and/or `.znb`. |
| `zinnia-package` | `//zinnia:zinnia-package` | Packages compiled modules into C source for a native executable. Bazel's `zinnia_binary` uses it. Formerly `zinniap`. |
| `zinnia-bundle` | `//zinnia:zinnia-bundle` | Bundles modules into a `.znbundle` archive. Bazel's `zinnia_bundle` uses it. Formerly `zinnias`. |

A development Docker image is also available:

```shell
docker build -t zinnia-dev zinnia/docker
```

## File formats

| Extension | Contents |
| --- | --- |
| `.zn` | Zinnia source code. |
| `.zna` | Human-readable assembly. Each instruction is annotated with its source line and column. |
| `.znb` | Compact bytecode, the fastest format to load. |
| `.znbundle` | A zip archive holding several compiled modules, loadable as one unit. |
| `.znmodule` | Bazel-internal metadata describing a native (C) module. |

## Compiling

```shell
zinniac -a -b my_program.zn
```

| Flag | Default | Meaning |
| --- | --- | --- |
| `-a`, `--assembly` | `false` | Write assembly (`.zna`). |
| `-b`, `--bytecode` | `false` | Write bytecode (`.znb`). |
| `-m`, `--minimize` | `false` | Minimize the assembly output. |
| `-o`, `--optimize` | `true` | Run the bytecode optimizer. |
| `--assembly_out_dir=DIR` | `./` | Where to write `.zna` files. |
| `--binary_out_dir=DIR` | `./` | Where to write `.znb` files. |

## Running

`zinnia` accepts any of the formats above:

```shell
zinnia my_program.zn
zinnia my_program.zna
zinnia my_program.znb
```

### Program arguments

Arguments after `--` go to the program. They are available as the global
`args` object:

* `--name=value` sets `args.name` to the string `'value'`.
* `--flag` sets `args.flag` to `'true'`.
* `--noflag` sets `args.flag` to `'false'`.
* An argument that was not passed reads as `None`.

`Bool()` converts `'true'` and `'false'`, and `Int()` and `Float()` parse
numbers.

```shell
zinnia examples/simple/arguments.zn -- --alpha --nobeta --gamma=yoyoyo
```

```zinnia
import io

alpha = Bool(args.alpha)           ; True
gamma = args.gamma                 ; 'yoyoyo'
port = Int(args.port | 8080)       ; `x | default` falls back when x is None
io.println(cat('alpha=', alpha, ' gamma=', gamma, ' port=', port))
```

### Runtime flags

Flags for `zinnia` itself go before the program file:

| Flag | Default | Meaning |
| --- | --- | --- |
| `--zinnia/heap_object_limit=N` | `32768` | The most live objects one isolate's heap may hold. The garbage collector runs as the heap approaches this limit. |
| `--zinnia/lib_location=DIR` | `$JV_LIB_PATH` | Where to find the standard library sources, when not using the built-in copy. |
| `--noasync` | async on | Turns off the asynchronous runtime. |

```shell
zinnia --zinnia/heap_object_limit=200000 big_program.zn -- --input=data.txt
```

### Exit codes

`zinnia` exits with the code passed to `exit` in the main module (for example
`exit 2`). It exits with `0` when the program finishes normally, and with `1`
when the program raises an uncaught error. The uncaught error and its stack
trace are printed to stderr.

### Main module

The global `__main` is `True` only in the module that `zinnia` was asked to
run, like Python's `if __name__ == '__main__'`:

```zinnia
if __main {
  io.println('Run directly')
}
```

## Next steps

* Learn the syntax in the [[Language Guide]].
* Build and package programs with the [[Bazel Rules]].
* Browse the [examples](https://github.com/jeffmanzione/zinnia/tree/master/examples).
  Each directory has a `BUILD` file, so you can run an example with, say,
  `bazel run //examples/async:actors`.
