## POST Request Handler for File Uploads

### Overview
The `post` function handles HTTP POST requests for file uploads in a web server, processing multipart/form-data requests to extract and save uploaded files. It validates the request, extracts the file content, and saves it to the server, returning appropriate HTML responses for success or failure.

### Understanding Multipart/Form-Data

#### Overview
`multipart/form-data` is an HTTP content type used in POST requests to send complex data, such as text fields and binary files (e.g., images, documents), from a client to a server. It is commonly used in web forms for file uploads, allowing multiple fields and files to be sent in a single request.

#### Structure
A `multipart/form-data` request consists of:
- **Content-Type Header**: Specifies `multipart/form-data` and a unique `boundary` string (e.g., `multipart/form-data; boundary=----WebKitFormBoundaryXYZ`).
- **Request Body**: Divided into parts, each separated by the boundary string. Each part includes:
  - Headers (e.g., `Content-Disposition`, `Content-Type`) describing the data.
  - Content (e.g., text or file data), separated from headers by `\r\n\r\n`.
- The boundary is prefixed with `--` for each part and ends with `--` for the final part.


### Request example
```cpp
POST /upload HTTP/1.1
Content-Type: multipart/form-data; boundary=----WebKitFormBoundaryXYZ

------WebKitFormBoundaryXYZ
Content-Disposition: form-data; name="text_field"
Content-Type: text/plain

Some text data
------WebKitFormBoundaryXYZ
Content-Disposition: form-data; name="file"; filename="example.txt"
Content-Type: text/plain

[File content here]
------WebKitFormBoundaryXYZ--
```

### The function
```cpp
void post(const Request& req, Response& res) {
    try {
        std::string_view body = req.getBody();
        std::string contentType = std::string(req.getHeaders("Content-Type"));

        // Validate content type
        if (contentType.find("multipart/form-data") == std::string::npos) {
            setSuccessResponse(res, createErrorHtml("Invalid content type. Expected multipart/form-data."), CONTENT_TYPE_HTML);
            return;
        }

        // Extract boundary
        const size_t boundaryPos = contentType.find("boundary=");
        if (boundaryPos == std::string::npos) {
            setSuccessResponse(res, createErrorHtml("Invalid multipart boundary."), CONTENT_TYPE_HTML);
            return;
        }

        const std::string boundary = "--" + contentType.substr(boundaryPos + 9);
        const std::string bodyStr(body);

        // Find file boundaries
        const size_t fileStart = bodyStr.find(boundary);
        if (fileStart == std::string::npos) {
            setSuccessResponse(res, createErrorHtml("No file data found in request."), CONTENT_TYPE_HTML);
            return;
        }

        const size_t fileEnd = bodyStr.find(boundary, fileStart + boundary.length());
        const std::string filePart = bodyStr.substr(fileStart, fileEnd - fileStart);

        // Extract filename
        const size_t filenamePos = filePart.find("filename=\"");
        if (filenamePos == std::string::npos) {
            setSuccessResponse(res, createErrorHtml("No filename provided."), CONTENT_TYPE_HTML);
            return;
        }

        const size_t filenameEnd = filePart.find("\"", filenamePos + 10);
        if (filenameEnd == std::string::npos) {
            setSuccessResponse(res, createErrorHtml("Invalid filename format."), CONTENT_TYPE_HTML);
            return;
        }

        std::string filename = sanitizeFilename(filePart.substr(filenamePos + 10, filenameEnd - filenamePos - 10));
        if (filename.empty()) {
            setSuccessResponse(res, createErrorHtml("No filename provided."), CONTENT_TYPE_HTML);
            return;
        }

        // Extract file content
        const size_t contentStart = filePart.find("\r\n\r\n");
        if (contentStart == std::string::npos) {
            setSuccessResponse(res, createErrorHtml("Invalid file format."), CONTENT_TYPE_HTML);
            return;
        }

        std::string fileContent = filePart.substr(contentStart + 4);

        // Remove trailing \r\n if present
        if (fileContent.length() >= 2 && fileContent.substr(fileContent.length() - 2) == "\r\n") {
            fileContent = fileContent.substr(0, fileContent.length() - 2);
        }

        // Validate file size
        if (fileContent.length() > 1024 * 1024) {
            setSuccessResponse(res, createErrorHtml("File size exceeds 1MB limit."), CONTENT_TYPE_HTML);
            return;
        }

        // Save file
        const std::string filePath = "www/uploads/" + filename;
        std::ofstream outFile(filePath, std::ios::binary);
        if (!outFile) {
            setSuccessResponse(res, createErrorHtml("Failed to save file to server."), CONTENT_TYPE_HTML);
            return;
        }

        outFile.write(fileContent.c_str(), fileContent.length());
        outFile.close();

        // Success response
        const std::string fileSizeStr = std::to_string(fileContent.length() / 1024.0).substr(0, 4) + " KB";
        setSuccessResponse(res, createSuccessHtml(filename, fileSizeStr), CONTENT_TYPE_HTML);

    } catch (const std::exception&) {
        setSuccessResponse(res, createErrorHtml("An unexpected error occurred during upload."), CONTENT_TYPE_HTML);
    }
}
```

## Function Signature
```cpp
void post(const Request& req, Response& res)
```
- **Parameters**:
  - `req`: A `Request` object containing the incoming HTTP request data, including headers and body.
  - `res`: A `Response` object to be populated with the server's response (status, headers, and body).

## Data Structures
- **Request**: A custom class or struct encapsulating the HTTP request. It provides methods like `getBody()` to access the request body as a `std::string_view` and `getHeaders()` to retrieve header values.
- **Response**: A custom class or struct for constructing the HTTP response. It is modified by functions like `setSuccessResponse` to set the status code, headers, and response body.
- **std::string_view**: Used to efficiently reference the request body without copying. It provides a read-only view of a string, reducing memory overhead.
- **std::string**: Used for storing extracted data like the content type, boundary, and file content, as these may need to be manipulated or persisted.
- **std::ofstream**: A file output stream for writing the uploaded file to the server's filesystem in binary mode.

## Workflow
1. **Retrieve Request Body**:
   - The function calls `req.getBody()` to obtain the request body as a `std::string_view`, which contains the multipart/form-data payload.

2. **Validate Content Type**:
   - Extracts the `Content-Type` header using `req.getHeaders("Content-Type")`.
   - Checks if the content type contains "multipart/form-data" using `std::string::find`. If absent, returns an error response with HTML content indicating an invalid content type.

3. **Extract Boundary**:
   - Locates the boundary string in the `Content-Type` header (e.g., `boundary=----WebKitFormBoundaryXYZ`).
   - Constructs the boundary delimiter by prepending `--` to the extracted boundary value.
   - If the boundary is missing, returns an error response.

4. **Parse File Data**:
   - Converts the body to a `std::string` for easier manipulation.
   - Finds the start and end positions of the file data using the boundary string.
   - Extracts the file part (the portion of the body between the boundary markers).

5. **Extract Filename**:
   - Searches for `filename="..."` in the file part to extract the uploaded file's name.
   - Sanitizes the filename using `sanitizeFilename` to prevent security issues (e.g., path traversal).
   - If the filename is missing or invalid, returns an error response.

6. **Extract File Content**:
   - Locates the start of the file content by finding `\r\n\r\n` (the separator between headers and content in multipart data).
   - Extracts the file content starting after this separator.
   - Removes trailing `\r\n` if present to clean the content.

7. **Validate File Size**:
   - Checks if the file content exceeds 1MB (1024 * 1024 bytes).
   - If exceeded, returns an error response.

8. **Save File**:
   - Constructs the file path as `www/uploads/<filename>`.
   - Opens a `std::ofstream` in binary mode to write the file content to the server.
   - If the file cannot be saved, returns an error response.

9. **Generate Success Response**:
   - Calculates the file size in KB and formats it as a string.
   - Calls `setSuccessResponse` with a success HTML message containing the filename and size.

10. **Error Handling**:
    - Wraps the entire function in a try-catch block to handle unexpected exceptions.
    - Returns an error response for any unhandled exceptions.

## Key Functions Used
- **setSuccessResponse**: Sets the response object with a success status (e.g., 200 OK), the provided HTML content, and the content type (e.g., `text/html`).
- **createErrorHtml**: Generates an HTML string for error messages.
- **createSuccessHtml**: Generates an HTML string for successful uploads, including the filename and file size.
- **sanitizeFilename**: Cleans the filename to prevent security vulnerabilities (e.g., removing invalid characters or path traversal attempts).

## Error Handling
- The function validates:
  - Content type (must be multipart/form-data).
  - Presence of a boundary string.
  - Presence of file data and filename.
  - File format and size.
  - File saving operation.
- Each validation failure triggers an error response with a descriptive message.
- A catch-all exception handler ensures robustness by returning a generic error response for unexpected issues.

## Example Usage
When a client sends a POST request with a file in multipart/form-data format, the function:
1. Validates the request format.
2. Extracts the file name and content.
3. Saves the file to `www/uploads/`.
4. Responds with an HTML page indicating success or failure.

## Notes
- The function assumes a directory `www/uploads/` exists with write permissions.
- The 1MB file size limit is hardcoded but could be made configurable.
- The `sanitizeFilename` function is critical for security but is not shown in the code; its implementation must handle edge cases like null characters or directory traversal attempts.