## 1. Route Registration
`addRoute()` registers a route by inserting a Handler into a three-level nested `std::map (_routes)`, keyed by server name, path, and method. 

It uses `std::string_view` for cheap parameter passing and `std::move` for efficient handler transfer. This builds the routing table used by the web server to dispatch requests, supporting virtual hosting and method-based handling.
```cpp
void Router::addRoute(std::string_view server_name, std::string_view method, std::string_view path, Handler handler) {
    _routes[std::string(server_name)][std::string(path)][std::string(method)] = std::move(handler);
}
```
## 2. Three level router structure
Level 1: Key = `server_name` (e.g., "example.com"), Value = map of paths.  
Level 2: Key = `path` (e.g., "/api"), Value = map of methods.  
Level 3: Key = `method` (e.g., "GET"), Value = Handler.  

## 3. Efficiency
`std::move(handler)` moves the handler into the map instead of copying it. This is efficient for expensive objects like lambdas or `std::function` (avoids deep copies). Since handler is passed by value, it's already a copy, but moving transfers ownership cheaply.  
**`O(log n)`** time per level (three levels, so **`~O(3 log n)`**), where n is the number of servers/paths/methods.

## 4. Result
This method is the "builder" for the routing table, called from setupRouter to populate _routes based on Server and Location configurations. For example:

* Call: addRoute("example.com", "GET", "/api", get_handler)
* Result: _routes["example.com"]["/api"]["GET"] = get_handler

