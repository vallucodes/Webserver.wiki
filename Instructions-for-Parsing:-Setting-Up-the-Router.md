_Modified: 07/09/2025 10:27_

This document provides step-by-step instructions to integrate the Router setup into the project, using the provided headers and the addRoute() method.

## Prerequisites
### Ensure the following header files are included
```cpp
#include "Router.hpp"
#include "Response.hpp"
#include "Request.hpp"
```

## Steps to Set Up the Router

### Construct a New Router in `main.cpp`
This object will store all the route handlers.
This step should be performed before parsing the configuration file to ensure the Router is ready to accept route definitions.
```cpp
Router router;
```

## Parse the Configuration File to Set Up the Router
The configuration file is expected to contain lines in the format location <path> <method> (e.g., location /api GET).
Use the following template for adding routes:
```cpp
//Retrieve path and method form config file and send them as argument to addRouter()
std::string path, method;

// Use addRoute() method
router.addRoute(method, path, [path, method](const Request& req, Response& res) {
    (void)req; (void)path; (void)method; // Silence compiler warnings for unused variables

    res.setStatus("200 OK");

    // Primarily a placeholder to confirm that the Router is set up correctly
    res.setBody("Handler for " + method + " on " + std::string(path));
});
```
#### Details:

* Parameters:

  * `method`: A std::string_view representing the HTTP method (e.g., GET, POST, DELETE) extracted from the config file.
  * `path`: A std::string_view representing the request path (e.g., /api, /static) extracted from the config file.
  * `[path, method](const Request& req, Response& res)`: The lambda function defines the handler, which takes a const Request& req and a Response& res as arguments.


* Handler Logic:

  * `(void)req; (void)path; (void)method;`: Suppresses compiler warnings for unused variables. This is a placeholder; req is not used yet, and path and method are only used in the body string.
  * `res.setStatus("200 OK");`: Sets the HTTP status to indicate a successful request.
  * `res.setBody("Handler for " + method + " on " + std::string(path));`: Sets a diagnostic body to verify the route setup. This is a temporary placeholder and can be modified later to serve actual content.


* Integration: Call addRoute() within a loop that parses each line of the configuration file.
