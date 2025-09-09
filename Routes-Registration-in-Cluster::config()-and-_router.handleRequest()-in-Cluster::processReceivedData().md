## Add _router.get() method to Cluster::config()

```cpp
void	Cluster::config() {

	_max_clients = getMaxClients(); // shouldn allow to run a server if number is way too small
	std::cout << "Max clients: " << _max_clients << std::endl;
	srand(time(0));

	std::string addr1 = "127.0.0.1";
	std::string addr2 = "127.0.0.1";
	int port1 = 1024 + rand() % (10000 - 1024 + 1);
	int port2 = 1024 + rand() % (10000 - 1024 + 1);

	_addresses.push_back({inet_addr(addr1.c_str()), port1});
	_addresses.push_back({inet_addr(addr2.c_str()), port2});

	// ADD THE PART BELOW
	try {
		std::string html_content = readFileToString("www/index.html");

		_router.get("/", [html_content](const Request& req, Response& res) {
			(void)req; // Suppress unused parameter warning
			res.setStatus("200 OK");
			res.setBody(html_content);
		});
	} catch (const std::runtime_error& e) {
		std::cerr << "Error: Could not load www/index.html: " << e.what() << std::endl;
		std::cerr << "Server cannot start without content to serve." << std::endl;
		throw; // Re-throw to terminate the program
	}
}
```

## Add Router _router to Cluster class

```cpp
#include "Router.hpp"

class Cluster {

	private:
		Router				_router;
...
```
## Add _router.handleRequest() method to Cluster::processReceivedData()
```cpp
// 
// someParserFunction(...);

// Create Request and Response objects
Request req;
req.setMethod(method);
req.setPath(path);
// and so on
Response res; // empty response

// Route the parsed request through the Router
_router.handleRequest(req, res);

// Use processed response 
```