# `module memory`

Garbage-collector control.

```zinnia
import memory
```

## `collect_garbage()`

An async function that runs a garbage collection on the current isolate. It
returns a `GCStatus` with:

* `objects_collected`
* `remaining_object_count`
* `object_counts`: `(class, count)` pairs for the live objects

Its `to_s()` lists the classes with the most live objects first.

```zinnia
import io
import memory

io.println(await memory.collect_garbage())
; Objects collected: 571
; Remaining objects: 892
;   413 x Array
;   324 x Function
;   ...
```

The VM also collects automatically. See [[VM Internals]].
