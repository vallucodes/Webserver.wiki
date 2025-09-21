### Router setup in main.cpp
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

#### Inside
```cpp
// av[1] => _configs
_router.setupRouter(_configs);
```

#### _configs is a vector of Server structure
std::vector<Server>				_configs;


