# Native Modules

You can write parts of a module in C. The C side registers native functions
through a `ModuleBuilder`, and the module's `.zn` source wraps them.

There are two ways to load one:

| | Linked statically | Loaded dynamically |
| --- | --- | --- |
| How | The `zinnia_cc_library` Bazel rule | `dynamic.import_c_library()` at runtime |
| Output | Part of a `zinnia_binary` executable | A `.so` or `.dll` loaded from disk |
| Example | [examples/static](https://github.com/jeffmanzione/zinnia/tree/master/examples/static) | [examples/dynamic](https://github.com/jeffmanzione/zinnia/tree/master/examples/dynamic) |

## Writing the C side

Include `zinnia/native.h` (Bazel target `@zinnia//zinnia:native`). Then write
an init function that registers your functions:

```c
// pid.h
#include "zinnia/native.h"

NATIVE_FN void init_pid(ModuleBuilder *builder);
```

```c
// pid.c
#include "examples/static/pid.h"

#include <unistd.h>

static void current_process_id_(FunctionContext *fn_ctx) {
  *FunctionContext_mutable_retval(fn_ctx) = value_int(getpid());
}

void init_pid(ModuleBuilder *builder) {
  ModuleBuilder_verify_signature(builder, init_pid);
  ModuleBuilder_add_function(builder, "__current_process_id",
                             current_process_id_);
}
```

`NATIVE_FN` exports the function on Windows.

### `FunctionContext`

A native function receives one `FunctionContext *`:

| Function | Purpose |
| --- | --- |
| `FunctionContext_args(ctx)` | The argument. Several arguments arrive as one tuple. |
| `FunctionContext_mutable_retval(ctx)` | Where to write the return value. |
| `FunctionContext_set_retval(ctx, value)`, `FunctionContext_set_retval_obj(ctx, obj)` | Set the return value. |
| `FunctionContext_raise_error(ctx, fmt, ...)` | Raise a Zinnia `Error`. Return right after calling it. |
| `FunctionContext_create_string(ctx, src, len)` | Allocate a string on the caller's heap. |
| `FunctionContext_create_tuple(ctx, size, ...)` | Allocate a tuple. |

Values are built with `value_int()`, `value_float()` and `value_object()`, and
read with `int_of()`, `float_of()` and `IS_TUPLE()`. `native.h` has helper
macros for unpacking arguments, such as `EXTRACT_TUPLE_ARGS2` and
`EXTRACT_INT_AT_INDEX_OR_THROW2`:

```c
void add_impl(FunctionContext *fn_ctx) {
  EXTRACT_TUPLE_ARGS2(args, fn_ctx, 2);
  int64_t a, b;
  EXTRACT_INT_AT_INDEX_OR_THROW2(a, fn_ctx, args, 0);
  EXTRACT_INT_AT_INDEX_OR_THROW2(b, fn_ctx, args, 1);
  *FunctionContext_mutable_retval(fn_ctx) = value_int(a + b);
}
```

## Writing the Zinnia side

The module's `.zn` file can call the registered functions directly. By
convention, native names start with `__` and are wrapped by public functions:

```zinnia
; pid.zn
function current_process_id() {
  __current_process_id()
}
```

## Linking statically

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
)

zinnia_binary(
    name = "pid_test",
    main = "pid_test.zn",
    modules = [":pid"],
)
```

```zinnia
; pid_test.zn
import io
import 'examples/static/pid'

io.println('current_process_id = ' + str(pid.current_process_id()))
```

A `zinnia_cc_library` can also go into a `zinnia_bundle`, which takes its C
code along. See [[Bazel Rules]].

## Loading dynamically

Build the C code as a shared library, then load it with
[[dynamic|module-dynamic]]:

```zinnia
import dynamic

self._custom = dynamic.import_c_library(
  file_name: './examples/dynamic/_custom.dll',
  module_name: '_custom',
  init_fn_name: 'init_custom')

function sin(x) {
  self._custom.sin(x)
}
```

## Built-in native modules

The standard library uses the same approach internally. Its native parts live
in `zinnia/value/native/` (`builtin.c`, `async.c`, `io.c`, `math.c`,
`socket.c`, `time.c`, `data.c` and others). Those use the lower-level
`native_function()` and `native_method()` APIs, and `native_blocking_*` for
calls that run on the blocking pool. See [[VM Internals]].
