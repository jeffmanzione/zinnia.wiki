# Multi-Threading

This page has moved to **[[Concurrency]]**, which covers isolates, actors,
futures and completers.

The old process/remote API (`async.create_process`, `async.create_remote` and
`@async.RemoteClass`) has been removed. Use `async.spawn_isolate`,
`async.spawn_actor` and `@async.Actor` instead. See
[[Concurrency|Concurrency#upgrading-from-the-old-api]].
