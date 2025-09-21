### 1. Router Setup
Cluster object using config() method and configuration file as argument setups Router

```cpp
// main.cpp
Cluster cluster;
	try {
		cluster.config(av[1]); // setup Router
		cluster.create();
		cluster.run();

	} catch (std::exception& e) {
		std::cout << e.what() << std::endl;
	}
```

The same function in action
```cpp
// av[1] => _configs
_router.setupRouter(_configs);
```

### 2. Cofigs Structure
_configs is a vector of Server structure
```cpp
std::vector<Server> _configs;
```

#### Server class:
```cpp
class Server {
private:
    uint32_t _address;                        // IP address to bind (e.g., 127.0.0.1)
    int _port;                                // Port to listen on (e.g., 80, 443)
    std::string _name;                        // Server name (e.g., "example.com")
    std::string _root;                        // Root directory for serving files
    std::string _index;                       // Default index file for the server
    std::map<int, std::string> _error_pages;  // Error code to error page mapping
    size_t _client_max_body_size = MAX_BODY_SIZE; // Max size for client request body
    std::vector<Location> _locations;         // List of location blocks

public:
...
};
```
#### Location structure: > _locations;
```cpp
struct Location
{
    std::string location;                     // The URL path (e.g., "/", "/api")
    std::vector<std::string> allowed_methods; // HTTP methods allowed (e.g., "GET", "POST")
    std::string index;                       // Default file to serve (e.g., "index.html")
    bool autoindex;                          // Enable/disable directory listing
    std::string cgi_path;                    // Path to CGI executable for dynamic content
    std::vector<std::string> cgi_ext;        // File extensions for CGI scripts (e.g., ".php", ".py")
    std::string upload_path;                 // Directory for file uploads
    std::string return_url;                  // URL for redirection
};
```


