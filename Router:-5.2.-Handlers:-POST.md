## 1. Overview
The `post` handler processes HTTP POST requests for file uploads in a web server, handling `multipart/form-data` requests to save files to a configured directory. It validates the request, extracts the uploaded file, saves it, and redirects the client with a success message.

```cpp
void post(const Request& req, Response& res, const Location* location) {
    try {
        // Validate location configuration
        if (!location || location->upload_path.empty()) {
            router::utils::HttpResponseBuilder::setErrorResponse(res, http::FORBIDDEN_403);
            return;
        }

        std::string_view body = req.getBody();
        const auto& contentTypeKey = req.getHeaders("content-type");

        if (contentTypeKey.empty()) {
            router::utils::HttpResponseBuilder::setErrorResponse(res, http::BAD_REQUEST_400);
            return;
        }

        std::string contentType = contentTypeKey.front();

        // Validate content type
        if (contentType.find("multipart/form-data") == std::string::npos) {
            router::utils::HttpResponseBuilder::setErrorResponse(res, http::BAD_REQUEST_400);
            return;
        }

        // Extract boundary
        const size_t boundaryPos = contentType.find("boundary=");
        if (boundaryPos == std::string::npos) {
            router::utils::HttpResponseBuilder::setErrorResponse(res, http::BAD_REQUEST_400);
            return;
        }

        const std::string boundary = "--" + contentType.substr(boundaryPos + 9);
        const std::string bodyStr(body);

        // Find file boundaries
        const size_t fileStart = bodyStr.find(boundary);
        if (fileStart == std::string::npos) {
            router::utils::HttpResponseBuilder::setErrorResponse(res, http::BAD_REQUEST_400);
            return;
        }

        const size_t fileEnd = bodyStr.find(boundary, fileStart + boundary.length());
        const std::string filePart = bodyStr.substr(fileStart, fileEnd - fileStart);

        // Extract filename
        const size_t filenamePos = filePart.find("filename=\"");
        if (filenamePos == std::string::npos) {
            router::utils::HttpResponseBuilder::setErrorResponse(res, http::BAD_REQUEST_400);
            return;
        }

        const size_t filenameEnd = filePart.find("\"", filenamePos + 10);
        if (filenameEnd == std::string::npos) {
            router::utils::HttpResponseBuilder::setErrorResponse(res, http::BAD_REQUEST_400);
            return;
        }

        std::string filename = filePart.substr(filenamePos + 10, filenameEnd - filenamePos - 10);
        if (filename.empty()) {
            router::utils::HttpResponseBuilder::setErrorResponse(res, http::BAD_REQUEST_400);
            return;
        }

        // Extract file content
        const size_t contentStart = filePart.find("\r\n\r\n");
        if (contentStart == std::string::npos) {
            router::utils::HttpResponseBuilder::setErrorResponse(res, http::BAD_REQUEST_400);
            return;
        }

        std::string fileContent = filePart.substr(contentStart + 4);

        // Remove trailing \r\n if present
        if (fileContent.length() >= 2 && fileContent.substr(fileContent.length() - 2) == "\r\n") {
            fileContent = fileContent.substr(0, fileContent.length() - 2);
        }

        // Validate file size
        if (fileContent.length() > 1024 * 1024) {
            router::utils::HttpResponseBuilder::setErrorResponse(res, http::PAYLOAD_TOO_LARGE_413);
            return;
        }

        // Use location-configured upload path
        const std::string filePath = location->upload_path + "/" + filename;

        // Ensure upload directory exists
        std::filesystem::create_directories(location->upload_path);

        std::ofstream outFile(filePath, std::ios::binary);
        if (!outFile) {
            router::utils::HttpResponseBuilder::setErrorResponse(res, http::INTERNAL_SERVER_ERROR_500);
            return;
        }

        outFile.write(fileContent.c_str(), fileContent.length());
        outFile.close();

        // Success response - redirect to upload page
        res.setHeaders("Location", "/upload.html");
        router::utils::HttpResponseBuilder::setSuccessResponse(res, createSuccessMessage(filename, "uploaded"), http::CONTENT_TYPE_TEXT);

    } catch (const std::exception&) {
        router::utils::HttpResponseBuilder::setErrorResponse(res, http::INTERNAL_SERVER_ERROR_500);
    }
}
```
### The `post` handler processes POST file uploads:

* Validates `location->upload_path` and` multipart/form-data` content type, returning `403/400` if invalid.
* Extracts `filename` and `content` from the multipart body, ensuring size ≤ 1MB (`413` if too large).
* Saves the file to `location->upload_path/filename`, creating directories if needed.
* Sets res with status 200, redirect to `/upload.html`, and a success message; returns `500` on errors.

**Efficiency:** O(n) for parsing and file I/O, where n is the body/file size.

## 2. Notes
**`std::ios::binary`:** A mode flag passed to the `std::ofstream` constructor, specifying that the file should be opened in binary mode (as opposed to text mode).

**Binary Mode:** Ensures data is written exactly as provided, without transformations (e.g., no conversion of line endings like \n to \r\n on Windows). This is crucial for non-text files (e.g., images, PDFs) to prevent corruption.
```cpp
std::ofstream outFile(filePath, std::ios::binary);
if (!outFile) {
    router::utils::HttpResponseBuilder::setErrorResponse(res, http::INTERNAL_SERVER_ERROR_500);
    return;
}
outFile.write(fileContent.c_str(), fileContent.length());
outFile.close();
```
* Opens the file in binary mode.
* Checks if the file was opened successfully (`if (!outFile)`).
* Writes `fileContent` to the file and closes it.

**Example:** For filePath = "`/var/www/uploads/image.jpg`", it creates/opens the file and writes the uploaded image data, ensuring binary fidelity.
