# Bazel Rules

`@zinnia//zinnia:zinnia.bzl` provides rules for compiling, packaging, bundling
and testing Zinnia code.

```python
load(
    "@zinnia//zinnia:zinnia.bzl",
    "zinnia_binary",
    "zinnia_bundle",
    "zinnia_cc_library",
    "zinnia_library",
    "zinnia_test",
)
```

Inside the zinnia repository itself, load from `//zinnia:zinnia.bzl` instead.

## `zinnia_library`

Compiles `.zn` sources to `.zna` and/or `.znb`.

```python
zinnia_library(
    name = "greeter_lib",
    srcs = ["greeter.zn"],
    deps = [],          # other zinnia_library targets
    bin = True,         # emit .znb
    assembly = True,    # emit .zna
    minimize = False,   # minimize the assembly
    data = [],          # runtime data files
)
```

## `zinnia_binary`

Packages a program and its dependencies into a native executable. Under the
hood it compiles everything, embeds the modules into generated C with
`zinnia-package`, and links them with the runtime via `cc_binary`.

```python
zinnia_binary(
    name = "web",
    main = "web.zn",
    srcs = [],      # extra .zn sources (compiled into a zinnia_library)
    deps = [],      # zinnia_library / zinnia_bundle targets
    cc_deps = [],   # extra cc_library targets
    modules = [],   # zinnia_cc_library targets
    data = [],
)
```

```shell
bazel run -c opt //examples/net:web -- --host=0.0.0.0
```

Arguments after `--` reach the program as `args` (see [[Getting Started]]).

## `zinnia_cc_library`

Statically links a C library into a binary as a Zinnia module. `src_module` is
the module's `.zn` source, which can call the native functions that
`cc_init_fn` registers. See [[Native Modules]].

```python
cc_library(
    name = "pid_cc_lib",
    srcs = ["pid.c"],
    hdrs = ["pid.h"],
    deps = ["@zinnia//zinnia:native"],
)

zinnia_cc_library(
    name = "pid",
    src_module = "pid.zn",
    cc_deps = [":pid_cc_lib"],
    cc_init_fn = "init_pid",
    deps = [],    # zinnia_library deps of pid.zn
    data = [],
)

zinnia_binary(
    name = "pid_test",
    main = "pid_test.zn",
    modules = [":pid"],
)
```

## `zinnia_bundle`

Bundles `zinnia_library` and `zinnia_cc_library` targets into a single
`.znbundle` archive, which can then be a dependency of a binary. `zinnia_seed`
is a deprecated alias.

```python
zinnia_bundle(
    name = "hello",
    deps = [":greeter_lib", ":hello_lib"],
)

zinnia_binary(
    name = "run_hello",
    main = "run_hello.zn",
    deps = [":hello"],
)
```

## `zinnia_test`

Runs a program with `zinnia`. The test passes only if the program exits with
code `0`, so a test fails on an uncaught error, a nonzero `exit`, or a failing
`test.Tester().test(self)` (see [[module-test]]).

```python
zinnia_test(
    name = "builtin_test",
    main = "builtin_test.zn",
    srcs = [],
    deps = [],
    modules = [],
    data = [],
)
```

```shell
bazel test //...
```

## Using Zinnia from another Bazel module

Zinnia itself is not published to a registry, so depend on it through a
`git_override`. Several of its C dependencies come from
[jeffmanzione/bazel-registry](https://github.com/jeffmanzione/bazel-registry),
so add that registry next to the Bazel Central Registry in your `.bazelrc`:

```
common --registry=https://bcr.bazel.build
common --registry=https://raw.githubusercontent.com/jeffmanzione/bazel-registry/refs/heads/main/
```

`MODULE.bazel`:

```python
bazel_dep(name = "zinnia", version = "0.0.0")
git_override(
    module_name = "zinnia",
    remote = "https://github.com/jeffmanzione/zinnia.git",
    commit = "<commit sha>",
)
```

Zinnia's own dependencies, as of this writing:

| Module | Version | Source |
| --- | --- | --- |
| `jeffmanzione_c_data_structures` | 1.0.12 | jeffmanzione/bazel-registry |
| `jeffmanzione_file_utils` | 1.0.1 | jeffmanzione/bazel-registry |
| `jeffmanzione_language_tools` | 1.0.3 | jeffmanzione/bazel-registry |
| `jeffmanzione_memory_wrapper` | 1.0.2 | jeffmanzione/bazel-registry |
| `jeffmanzione_intern` | 1.0.2 | Bazel Central Registry |
| `jeffmanzione_rzalloc` | 1.0.1 | Bazel Central Registry |
| `libzip` | 1.11.4.bcr.1 | Bazel Central Registry |

See [[Development]] for how new versions are released to the registry.
