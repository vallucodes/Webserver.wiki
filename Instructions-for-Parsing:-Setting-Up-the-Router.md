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
The configuration file is expected to contain lines in the format location <path> <method> (e.g., location / GET).
```cpp
location / {
    root /www;
    methods GET;
    autoindex off;
    index index.html;
}
```
Use the following template for adding routes:
```cpp
// Create handler based on parsing
// The function is not completed yet
Handler handler = createHandler(method, path, ****);
// Use addRoute() method
router.addRoute(method, path, handler);
```
#### Details:

* Parameters:

  * `method`: A std::string_view representing the HTTP method (e.g., GET, POST, DELETE) extracted from the config file.
  * `path`: A std::string_view representing the request path (e.g., /api, /static) extracted from the config file.
  * `handler `: The function serves a particular method.

* Integration: Call Handler handler = createHandler() and addRoute() within a loop that parses the configuration file.
