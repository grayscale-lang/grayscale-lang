---
title: "HTTP Clients and Servers"
sidebar:
  order: 19
---

## Making requests

`http` functions return an `HttpResponse` and an `Error`. Pass an empty map when you have no headers.

```gray
import @http

do main() {
    mut headers map[string:string] = {:}
    mut response, err = http.get("http://example.com", headers)
    if err != nil {
        println("request failed: ${err}")
        exit(1)
    }
    println(response.status)
}
```

A response that is cut short returns an `Error` with code `ParseFailure`, and one over 1 MB returns `OutOfRange`.

## Serving requests

A handler takes an `HttpRequest` and returns an `HttpResponse`. Path segments starting with `:` become entries in `req.params`.

```gray
import @server

do home(req HttpRequest) -> HttpResponse {
    return server.text(200, "Welcome!")
}

do get_user(req HttpRequest) -> HttpResponse {
    mut id = req.params["id"]
    return server.json(200, "{\"id\": \"${id}\"}")
}

do main() {
    mut router = server.add_router()
    server.add_route(router, "GET", "/", ()home)
    server.add_route(router, "GET", "/users/:id", ()get_user)
    server.listen(router, 8080)
}
```

A handler reads `req.method` and `req.path` the same way. A `Router` has read-only `route_count`, `middleware_count` and `cors_origin` members.

A request runs the first route that matches its method and path. `HEAD` falls back to the `GET` route and sends no body. Any other method on a known path gets `405 Method Not Allowed`, and an unknown path gets `404 Not Found`.

A panic in a handler or middleware, including a failed `assert`, ends only that request: the client receives `500 Internal Server Error` and the server keeps serving.

`server.cors(router, "*")` enables cross-origin requests, and answers `OPTIONS` on a known path with `204 No Content`. `server.html` and `server.redirect` build the other common responses.
