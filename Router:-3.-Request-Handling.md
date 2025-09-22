## 1. HTTP Requests Processes
The `while (requestComplete(client_state))` loop in `Cluster::processReceivedData` processes complete HTTP requests from `client_state`, extracted from the buffer. The line `_router.handleRequest(conf, req, res)` dispatches each request to the Router’s `handleRequest` method, which uses the` _routes map` (populated by `setupRouter` and `addRoute`) to find and execute the appropriate handler (e.g., `get`, `post`) based on the server name, path, and method. The handler populates the res object with the response, enabling the server to respond to client requests.

```cpp
void	Cluster::processReceivedData(size_t& i, const char* buffer, int bytes) {
    // ...
    while (requestComplete(client_state)) {
        // ...

        // Handle the request using the router
        _router.handleRequest(conf, req, res);

        // ...
    }
}    
```
## 2. Request Handling in General
**`handleRequest()`** method is the entry point for processing an HTTP request in the `Router` class, called from `Cluster::processReceivedData` when a complete request is ready.
```cpp
void Router::handleRequest(const Server& server, const Request& req, Response& res) const {
    // Extract method and path from the request
    std::string_view method_view = req.getMethod();
    std::string_view path_view = req.getPath();

    std::string method(method_view);
    std::string path(path_view);

    // Find the appropriate handler for this request
    const Handler* handler = findHandler(server.getName(), method, path);

    // Find the matching location configuration for this request
    const Location* location = findLocation(server, path);

    // Delegate to RequestProcessor for execution and fallback handling
    _requestProcessor.processRequest(server, req, handler, res, location);
}
```
This design separates concerns:

* **`Router`** handles routing logic (finding handlers and locations).
* **`RequestProcessor`** handles execution and fallback, likely including file serving, CGI, redirects, etc.

## 3. Find the appropriate handler
```cpp
const Router::Handler* Router::findHandler(const std::string& server_name, const std::string& method, const std::string& path);
```

This const method searches the nested `_routes` map for a` Handler*` matching the given `server_name`, `method`, and `path`. It prioritizes matches as follows:
* **Exact Path Match** (highest priority): 
 * Checks `_routes[server_name][path][method]` directly; returns the handler pointer if found.
* **Advanced Matching** (if no exact match):
  * Iterates over all paths for the server.
  * Skips paths without the requested method.
  * Extension Match (e.g., route "`.py`" matches `/script.py`): Checks if path ends with the route path (e.g., `.py`); prioritizes longer extensions.
  * Prefix Match (e.g., route "`/uploads`" matches `/uploads/file.txt`): Checks if path starts with the route path, with trailing `/` handling; prioritizes longer prefixes.
  * Tracks the "best" match by length; extension matches outrank prefixes.

**Returns** the handler pointer (address of the map's value) or `nullptr` if no match.  
Used in `handleRequest` for routing decisions, supporting flexible patterns like CGI extensions (.php) or directories (/api/).  
**Efficiency:** `O(log n)` for exact lookup + `O(m log k)` for iteration (m = paths, k = methods), suitable for small route sets.


## 4. Find the matching location configuration
```cpp
const Location* Router::findLocation(const Server& server, const std::string& path) const;
```
This const method finds the best-matching `Location` from a Server’s locations vector for a given path. It prioritizes matches as follows:

* **Exact Match** (highest priority):
  * Checks if `location.location == path` directly; returns the * Location pointer immediately if found.
* **Prefix Match** (if no exact match):
  * Iterates over all `Location` structs in `server.getLocations()`.
  * Checks if `path` starts with `location.location`, ensuring proper / boundaries (e.g., `location_path` ends with `/` or `path` continues with `/`).
  * Tracks the longest matching prefix for specificity.

**Returns** the Location pointer or nullptr if no match.
Used in `handleRequest` to provide configuration (e.g., `return_url`, `cgi_path`) for request processing.  
**Efficiency**: `O(n)` for iteration (n = locations), suitable for small location sets.

## 5. Request Procession
```cpp
_requestProcessor.processRequest(server, req, handler, res, location);
```
`RequestProcessor` mechanism was delegated by `Router` for execution and fallback handling.
