# VM Internals

How the Zinnia VM is put together, for contributors. All paths are relative to
the repository root.

## Pipeline

```
.zn source ──lexer──▶ tokens ──parser──▶ syntax tree ──semantic analyzer──▶ bytecode ──optimizer──▶ bytecode
                                                                                          │
                                                          .zna (text) ◀── zinniac ──▶ .znb (binary)
```

| Stage | Location | Notes |
| --- | --- | --- |
| Lexer | `zinnia/lang/lexer/*.txt` | Keyword, symbol, comment and string definitions. The language-tools `lexer_builder` generates the C lexer from them at build time. |
| Parser | `zinnia/lang/parser/rules.txt` | The grammar. The language-tools `parser_builder` generates the C parser. |
| Semantic analyzer | `zinnia/lang/semantic_analyzer/` | Turns syntax trees into expression trees, one populator per grammar rule, then produces bytecode. |
| Bytecode | `zinnia/program/` | Instructions, the assembly (`.zna`) reader and writer, and the binary (`.znb`) serializer. |
| Optimizer | `zinnia/program/optimization/` | Peephole passes, such as folding `push x; push 1; add; set x` into `inc x`. |
| Packaging | `zinnia/package/`, `zinnia/bundle/` | `zinnia-package` embeds modules into generated C. `zinnia-bundle` writes `.znbundle` zip archives with libzip. |

Instructions use an accumulator (`acc`) and a value stack. For example,
`io.println(x)` compiles to:

```
push  io
res   x
call  println
```

## Runtime structure

```
VM
├── ModuleManager: every module loaded so far, shared by all isolates
├── blocking pool: a thread pool for blocking native calls
└── Isolates (one per thread; the first is the main isolate)
    ├── Heap: objects, plus the reference graph for GC
    ├── Frames (one per task or call chain)
    │   ├── acc and value stack
    │   └── Scopes (one per function call or block)
    └── message inbox
```

Key files are in `zinnia/vm/`:
* `vm.c` and `virtual_machine.c`: the interpreter loop and instruction
  implementations.
* `module_manager.c`: module loading.
* `isolate/`: isolates, frames and scopes.

### Isolates

An isolate is a thread with its own heap and a queue of frames to run.
Several things belong to exactly one isolate: objects, frames and scopes.
Isolates never read or write each other's heaps.

* **Copying.** `spawn_isolate`, actor calls and results deep-copy values
  between heaps, with the functions in `zinnia/heap/copy_fns.c`.
* **Messages.** When one isolate needs another to do something on its own
  heap, it posts an `IsolateMessage` to that isolate's inbox
  (`isolate_post_message`). The target isolate runs the handler on its own
  thread (`isolate_handle_messages`). Actor calls work this way, and so do
  module-initialization requests and the delivery of results.
* **Futures.** A `Future` records the frames waiting on it. Completing it moves
  them back to their isolates' run queues and wakes those isolates.
* **Keep-alive.** An isolate spawned with `keep_alive` stays in its run loop
  after its function returns, waiting for messages. Actors use this.

### Frames and scopes

A **frame** is a task: the call chain for one piece of work, such as the
module's top-level code, an async call or an actor message. It holds the `acc`
register, the value stack and a linked list of scopes. A frame can wait on
other frames or futures; waiting frames sit in the isolate's waiting set until
something wakes them.

A **scope** holds the variables of one function call or block. Each also
keeps:
* `self`, the module and the current instruction;
* the active `catch` target;
* the names of its `const` variables.

Name lookup (`scope_lookup`) checks, in order:
1. the current scope, then the enclosing scopes;
2. `self`'s members;
3. `self`'s class methods;
4. the module's members;
5. `builtin`.

Methods inherited from `Object` are only used as a last resort, so they never
shadow a builtin like `hash`.

### Module initialization

Modules and classes are shared by every isolate. A module's top-level code
runs exactly once, always on the **main isolate**:

* Each module has a state: `UNINITIALIZED`, `INITIALIZING`, `INITIALIZED` or
  `FAILED`.
* When a frame on another isolate imports a module that isn't initialized, it
  posts a request to the main isolate and waits.
* Concurrent importers wait on the same initialization.
* If initialization raises, every waiting frame gets the error and the module
  stays `FAILED`.

This keeps module setup race-free without locking every module access.

### Blocking calls

Native functions registered with `native_blocking_function` or
`native_blocking_method` run on the VM's blocking pool, which has 6 threads by
default. Examples are file reads, socket I/O and `async.sleep`:

* The calling frame waits.
* The isolate keeps running other frames meanwhile.
* The isolate is woken when the call completes.
* Objects the call creates are allocated through `native_blocking_new()` and
  pinned until the frame resumes, so the garbage collector can't free them
  first.

### Heap and garbage collection

Each isolate's heap allocates from an rzalloc arena. It tracks references
between objects in a graph (`MGraph`, in `zinnia/heap/heap.c`), whose roots are
the isolate, its frames and the module objects.

* **When it runs.** Collection runs between steps of the run loop, once the
  object count passes a threshold (`isolate_maybe_collect_garbage`). After a
  collection, the threshold moves halfway between the current count and the
  heap limit (`--zinnia/heap_object_limit`, default 32768).
* **Over the limit.** If a heap is still over the limit after collecting, the
  VM aborts.
* **On demand.** `memory.collect_garbage()` forces a collection. See
  [[module-memory]].

### Locking

The VM locks only where threads actually meet:

* An isolate's own heap is guarded by its `heap_access_lock`. No thread ever
  holds two isolates' heap locks at once.
* Frame queues are guarded by `frame_queue_lock`. Waiting and wakeups, and
  the message inbox, are guarded by `frame_waiting_cs` together with a
  condition variable. When both are needed, `frame_waiting_cs` is taken
  before `frame_queue_lock`.
* Cross-isolate work goes through messages instead of locks.

## Native code

C functions are attached to modules and classes with `native_function()`,
`native_method()` and `native_class()`, from `zinnia/value/native/native.h`.
The built-in native modules live in `zinnia/value/native/`. The public API for
extensions, `zinnia/native.h`, wraps this in `ModuleBuilder` and
`FunctionContext`. See [[Native Modules]].

## Values

A `Value` (`zinnia/value/value.h`) is one of:
* `NONE`;
* a `PRIMITIVE`: `Bool`, `Char`, `Int` (64-bit) or `Float` (double);
* an `OBJECT` reference.

Objects carry their class, their members, and an optional internal C object,
such as the buffer behind a `String`, a `Tuple`'s values or a data array.
Strings in `zinnia/value/string/` and tuples in `zinnia/value/tuple/` have
their own implementations.

Primitive arithmetic is implemented by the `MATH_OP`/`PRIMITIVE_OP` macros in
`virtual_machine.c`. Invalid operations, such as arithmetic on Bools or
integer division by zero, raise `Error`s.
