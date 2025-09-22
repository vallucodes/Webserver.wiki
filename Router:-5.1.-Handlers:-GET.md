## 1. Overview
Serves static files (e.g., HTML, images) or directory listings for GET requests, using location->autoindex or index. 

**Returns** 200 on success, 404/500 on errors.

```cpp
void get(const Request& req, Response& res, const Location* location) {
  try {
    // Extract and validate file path
    std::string_view filePathView = req.getPath();
    if (filePathView.empty()) {
      router::utils::HttpResponseBuilder::setErrorResponse(res, http::NOT_FOUND_404);
      return;
    }

    std::string requestPath = std::string(filePathView);
    std::string filePath = determineFilePath(requestPath, location);

    // Handle directory requests
    if (std::filesystem::is_directory(filePath)) {
      if (handleDirectoryRequest(filePath, requestPath, location, res)) {
        return;
      }
      // No index file found and autoindex disabled
      router::utils::HttpResponseBuilder::setErrorResponse(res, http::NOT_FOUND_404);
      return;
    }

    // Serve static file
    if (serveStaticFile(filePath, res)) {
      return;
    }

    // File not found
    router::utils::HttpResponseBuilder::setErrorResponse(res, http::NOT_FOUND_404);

  } catch (const std::runtime_error&) {
    router::utils::HttpResponseBuilder::setErrorResponse(res, http::NOT_FOUND_404);
  } catch (const std::exception&) {
    router::utils::HttpResponseBuilder::setErrorResponse(res, http::INTERNAL_SERVER_ERROR_500);
  }
}
```
### The `get handler` processes `GET` requests by:

* Extracting and validating the request path.
* Resolving the file path using `determineFilePath`.
* Handling directories via `handleDirectoryRequest` (index file or autoindex listing).
* Serving static files via `serveStaticFile` (status 200, content type, file content).
* Returning `404` for invalid/missing files or `500` for errors.

**Efficiency:** O(1) for checks, plus I/O costs for file reading.

## 2. Helpers
### 2.1. determineFilePath()
```cpp
std::string determineFilePath(const std::string& requestPath);
```
The revised `determineFilePath` function resolves the filesystem path for a request:

* Returns `page::INDEX_HTML` for "`/`" or "`/index.html`".  
* Appends requestPath to `page::WWW` for other paths.  
* Used by the get handler for static file serving.  

**Efficiency:** O(n) for string operations, where n is the path length.

### 2.2. handleDirectoryRequest()
```cpp
bool handleDirectoryRequest(const std::string& dirPath, const std::string& requestPath,
                           const Location* location, Response& res)
```
The `handleDirectoryRequest` function processes directory requests for GET:

* Autoindex: If location->autoindex, serves an HTML directory listing.
* Index Files: Tries location->index in dirPath, then globally, then default file (index.html).
* Success: Sets res with status 200, Content-Type, and content; returns `true`.
* Failure: Returns `false` if no content is served.

**Efficiency:** O(n) for file checks and I/O, where n is the number of default files or directory entries.

### 2.3. serveStaticFile()
```cpp
bool serveStaticFile(const std::string& filePath, Response& res);
```
The `serveStaticFile` function serves a static file:

* Reads filePath content using `FileUtils::readFileToString`.
* Determines MIME type with `getContentType`.
* Sets res with status 200, content type, and file content via `HttpResponseBuilder`.
* Returns `true` on success, `false` on errors (e.g., file not found).

**Efficiency:** O(n) for file reading, where n is file size.

### 2.4. getContentType()
```cpp
std::string FileUtils::getContentType(const std::string& filePath);
```
The `getContentType` function determines the MIME type for a file:

* Extracts the file extension from `filePath` using `std::filesystem::path`.
* Converts it to lowercase for case-insensitive matching.
* Maps extensions to MIME types (e.g., `.html` → `text/html`, `.jpg` → `image/jpeg`).
* Returns `application/octet-stream` for unknown extensions.

**Efficiency:** O(n) for string operations, where n is the extension length.