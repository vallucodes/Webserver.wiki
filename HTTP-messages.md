### HTTP messages
are the mechanism used to exchange data between a server and a client in the HTTP protocol. There are two types of messages: **requests** sent by the client to trigger an action on the server, and **responses**, the answer that the server sends in response to a request.

**Anatomy of messages**: Request & Response, [more here](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Messages)

![alt](https://mdn.github.io/shared-assets/images/diagrams/http/messages/http-message-anatomy.svg)

```bash
# HTTP POST request
POST /users HTTP/1.1
Host: example.com
Content-Type: application/x-www-form-urlencoded
Content-Length: 49

name=FirstName+LastName&email=bsmth%40example.com
```
```bash
# Response POST
HTTP/1.1 201 Created
Content-Type: application/json
Location: http://example.com/users/123

{
  "message": "New user created",
  "user": {
    "id": 123,
    "firstName": "Example",
    "lastName": "Person",
    "email": "bsmth@example.com"
  }
}
```

---

### Resourses:
#### curl 
- is used in command lines or scripts to transfer data. [curl tutorial](https://curl.se/docs/tutorial.html)