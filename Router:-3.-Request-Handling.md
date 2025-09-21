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
```

## 4. Find the matching location configuration
```cpp
```