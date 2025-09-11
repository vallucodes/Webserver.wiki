```bash
# Static file
curl -i http://127.0.0.1:PORT/index.html

# Directory listing ON (should render listing)
curl -i http://127.0.0.1:PORT/uploads/

# Directory listing OFF (should be 403 or similar)
curl -i http://127.0.0.1:PORT/private/

# Upload within body limit
curl -i -F "file=@README.md" http://127.0.0.1:PORT/upload

# Get it back
curl -i http://127.0.0.1:PORT/uploads/README.md

# Delete (allowed route)
curl -i -X DELETE http://127.0.0.1:PORT/uploads/README.md

# Method not allowed (route without DELETE)
curl -i -X DELETE http://127.0.0.1:PORT/index.html

# Hostname-based server selection
curl -i --resolve example.com:80:127.0.0.1 http://example.com/


```