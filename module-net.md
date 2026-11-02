# `module net`

A small HTTP server framework built on [[socket|module-socket]],
[[inject|module-inject]] and [[actors|Concurrency]]. Each application runs as
an actor in its own isolate. Requests are routed to controller classes, which
receive their dependencies by injection.

```zinnia
import net
```

## Hello, world

```zinnia
import inject
import io
import net

; Decides which requests HelloController handles.
@inject.Inject(keys: net.HttpRequest)
class HelloMatcher : net.RequestMatcher {
  new(field http_req) {}
  method matches() {
    return ~~http_req and http_req.path == '/hello'
  }
}

@net.HttpRequestController(HelloMatcher)
@inject.Inject(keys: [net.HttpRequest, net.HttpResponse])
class HelloController {
  new(field request, field response) {}

  @net.Get
  method get() {
    name = request.params['name'] | 'world'
    response
        .set_content_type('text/plain')
        .add_content(cat('Hello, ', name, '!'))
  }
}

class Providers : inject.ProviderSet {
  method init() {
    install(net.BaseHttpProviderSet())   ; provides HttpRequest/HttpResponse
  }
}

net.Server()
    .add_application(
        net.Application('127.0.0.1', 8080)
            .add_controller(HelloController)
            .add_provider_set(Providers))
    .run()
```

```shell
curl 'http://127.0.0.1:8080/hello?name=Ana'   # Hello, Ana!
```

## Routing

For each request, the application tries its controllers in the order they
were added. It uses the first one whose matcher accepts the request:

* `@net.HttpRequestController(matcher)` marks an HTTP controller. `matcher` is
  either a function of the raw request, or a `RequestMatcher` subclass whose
  `matches()` decides. The subclass is built by the injector, so it can take
  `HttpRequest` as a dependency. With no matcher, the controller matches
  everything, which makes it useful as a catch-all at the end.
* Inside the controller, the method annotated with the request's verb
  handles it: `@net.Get`, `@net.Post`, `@net.Put`, `@net.Delete`,
  `@net.Head`, `@net.Patch`, `@net.Options`, `@net.Connect` or `@net.Trace`.
* `@net.RequestController` with an `@net.Rpc` method handles raw,
  non-HTTP requests. The method's return value is sent back as the
  response. Inject `net.RawRequest` to get the request text.

The controller and its dependencies are built fresh for every request.

## Classes

### `class Server`

* `add_application(app)`: adds an application. Returns the server.
* `run()`: starts every application and waits on them.

### `class Application`

* `Application(host, port)`
* `add_controller(cls)`: adds a controller class. Returns the application.
* `add_provider_set(cls)`: adds a `ProviderSet` class. It is instantiated in
  the application's isolate. Returns the application.
* `start()`: spawns the application's `ApplicationRunner` actor.

### `class HttpRequest`

* Fields: `type` (such as `'GET'`), `path`, `params` (the query string as a
  `Map`; a key without a value maps to `'1'`), `protocol` and `version`.
* `get_header_value(name)`, `get_host()`, `get_user_agent()`,
  `get_connection()`, `get_cookie()`, and `get_accept()` (a list).

### `class HttpResponse`

Defaults to `HTTP/1.1 200 OK` with `Content-Type: text/html`. The setters
return the response, so they chain.

* `set_status_code(code)`, `set_status(text)`
* `set_content_type(type)`, `set_server(s)`, `set_date(s)`,
  `set_last_modified(s)`, `set_accept_ranges(s)`
* `add_content(text)`: appends to the body and updates `Content-Length`.
* `set_cookie(name, value)`

### `class Cookies`

Inject `inject.Provider(net.Cookies)` to read and write cookies:
`cookies['name']` reads one from the request, and `cookies['name'] = v` sets
it on the response.

### Functions

* `redirect(request, response, target)`: turns `response` into a 301 redirect
  to `target`, keeping the query string.
* `parse_request(text)`: parses a raw HTTP request into an `HttpRequest`, or
  returns `None` if it's malformed.

## Example

[examples/net/web.zn](https://github.com/jeffmanzione/zinnia/blob/master/examples/net/web.zn)
serves a page with a favicon, cookies, redirects and a JSON RPC endpoint on a
second port:

```shell
bazel run -c opt //examples/net:web -- --host=0.0.0.0
```
