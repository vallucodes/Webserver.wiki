## 1. Route Registration
`addRoute()` registers a route by inserting a Handler into a three-level nested `std::map (_routes)`, keyed by server name, path, and method.
```cpp
void Router::addRoute(std::string_view server_name, std::string_view method, std::string_view path, Handler handler) {
    _routes[std::string(server_name)][std::string(path)][std::string(method)] = std::move(handler);
}
```
