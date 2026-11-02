# `module socket`

TCP sockets. Calls that wait, such as `accept()`, `connect()`, `send()` and
`receive()`, run on the blocking pool and return futures, so other tasks keep
running.

```zinnia
import socket
```

## Functions

| Function | Description |
| --- | --- |
| `create_server_socket(host, port)` | A listening `Socket`. |
| `create_client_socket(host, port)` | A `Socket` for connecting to a server. |
| `lookup_local_address()` | This machine's address. |
| `cleanup()` | Releases socket resources at the end of a program. |

## `class Socket`

* `await s.accept()`: waits for a client and returns a `SocketHandle`. Server
  sockets only.
* `await s.connect()`: connects and returns a `SocketHandle`. Client sockets
  only.
* `host()`, `port()`, `close()`.

## `class SocketHandle`

* `await h.send(text)`: sends a string.
* `await h.receive()`: receives a string, or `None` when the other side
  closes the connection.
* `close()`.

## Example

```zinnia
import io
import socket

host = socket.lookup_local_address()
port = 1453

server = () async {
  server_socket = socket.create_server_socket(host, port)
  handle = await server_socket.accept()
  await handle.send('Hello, world!')
  handle.close()
  server_socket.close()
}()

client = () async {
  client = socket.create_client_socket(host, port)
  handle = await client.connect()
  io.println(await handle.receive())
  handle.close()
  client.close()
}()

await server
await client
socket.cleanup()
```

For HTTP, use [[net|module-net]].
