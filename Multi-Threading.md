# Multi-Threading

## Process Model

The VM uses the process model where processes represent independent threads that communicate to each other through messaging. There are 2 ways to do multi-threading: via default processes or remotes. Both are created through the [async library](/jasper.wiki/module-async.md).

### Processes

Processes each have their own object heap and task management. Communication between processes requires copying objects from the source process to the target process since it is unsafe for processes to access the same object heap at the same time. This requires locking for both processes while copying.

Example:

```jasper
import async
import io

def print_count(r) {
  for (_, i) in r {
    io.println(i)
  }
}

; Range object is copied from current process to the newly-created process.
process = async.create_process(
    fn: print_count,
    args: (0:10))
; Calling .start() returns a future to when the process is complete.
await process.start()
```

### Remotes

Processes can also be created in remote mode. This allows for classes to proxy messaging between parent and child processes.

Example:

```jasper
import io
import async

@async.RemoteClass
class Test {
  field count
  new() {
    count = 0
  }
  method inc_count() {
    count = count + 1
    return count
  }
}

; create_remote() returns a RemoteTest object.
remote_test = async.create_remote(Test)

; Call inc_count() multiple times and await their results.
io.println(await async.all([
    remote_test.inc_count(),
    remote_test.inc_count(),
    remote_test.inc_count(),
    remote_test.inc_count(),
    remote_test.inc_count(),
    remote_test.inc_count(),
    remote_test.inc_count()]))
```
