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