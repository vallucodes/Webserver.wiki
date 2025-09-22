## 1. Overview
```cpp
void get(const Request& req, Response& res, const Location* location);
```
Serves static files (e.g., HTML, images) or directory listings for GET requests, using location->autoindex or index. 

**Returns** 200 on success, 404/500 on errors.