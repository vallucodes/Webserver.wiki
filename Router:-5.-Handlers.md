## 1. Overview
`Server` uses four HTTP request `handlers` (`get`, `post`, `del`, `cgi`, `redirect`) to process `requests`, as set up in `Router::setupRouter` and executed via `RequestProcessor::processRequest`. 

Each `handler` processes specific types of `requests`, leveraging `Server` and `Location` configurations to generate `responses`. Below is a concise summary of each handler, including their purpose, behavior, and context within the web server.

## 2. get Handler
```cpp
void get(const Request& req, Response& res, const Location* location);
```
Serves static files (e.g., HTML, images) or directory listings for GET requests, using location->autoindex or index. 

**Returns** 200 on success, 404/500 on errors.

## 3. post Handler
```cpp
void post(const Request& req, Response& res, const Location* location = nullptr);
```
Handles POST file uploads to location->upload_path, parsing multipart/form-data, saving files, and redirecting to /upload.html.

**Returns** 200, 400, 403, 413, or 500.

## 4. del Handler
```cpp
void del(const Request& req, Response& res, const Location* location = nullptr);
```
Deletes files from location->upload_path for DELETE requests, redirecting to /upload.html on success. 

**Returns** 200, 400, 403, 404, or 500.

## 5. cgi Handler
```cpp
void cgi(const Request& req, Response& res, const Location* location = nullptr);
```
Executes CGI scripts (e.g., .py, .js) from location->cgi_path, using fork/execve and parsing output.

**Returns** 200 (or CGI status), 403, 404, or 500.

## 6. redirect Handler
```cpp
void redirect(const Request& req, Response& res, const Location* location = nullptr);
```
Issues HTTP redirects to location->return_url with 302 status and Location header.

**Returns** 302, 404, or 500.