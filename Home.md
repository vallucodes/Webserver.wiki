Welcome to the webserver wiki!


## Person 1 – Server Core & I/O (Socket + Multiplexing)

Responsibilities:

Open and manage listening sockets (multiple ports).

Implement poll/epoll/select for non-blocking I/O.

Accept new clients and keep track of client states (reading, writing, parsing).

Enforce non-blocking behavior and prevent hangs.

Handle timeouts and client disconnections.

Why smart:

All I/O logic is in one place; no one else touches raw sockets.

Makes debugging easier when testing with multiple clients.

## Person 2 – HTTP Request & Config Parser

Responsibilities:

Parse HTTP requests (request line, headers, body).

Handle chunked requests and POST/DELETE methods.

Map requests to routes based on configuration file.

Parse the configuration file:

Ports, hosts, server_names

Route rules (allowed methods, redirection, directory/file mapping, CGI mapping, directory listing, index files)

Error pages, body size limits

Keep request objects that other modules can use.

Why smart:

All request understanding is centralized.

Configuration parsing is separate from I/O and response generation.

## Person 3 – Response Builder, Static & CGI Handling

Responsibilities:

Build HTTP responses: status line, headers, body.

Serve static files.

Handle error pages (default + custom).

Implement CGI execution: run scripts, pass data, collect output.

Handle file uploads and saving to correct locations.

Support redirection and directory listing.

Why smart:

All outgoing data logic is in one place; response formatting is unified.

CGI and uploads are contained, so parsing and I/O remain clean.



## Week 1 – MVP / Core Setup

Person 1: Socket setup, non-blocking I/O, poll loop.

Person 2: Basic request parsing (request line, headers).

Person 3: Basic response builder (hardcoded responses, simple static file).

Goal: Browser/curl can GET a static page.

Week 2 – Routing & HTTP Compliance

Person 2: Config file parser, route mapping, allowed methods.

Person 3: Static file serving, error pages, directory listing.

Person 1: Refining multi-client support.

Goal: GET requests work for multiple routes and ports; proper HTTP codes.

## Week 3 – CGI, POST, DELETE, Uploads

Person 3: Implement CGI, file uploads, POST handling, DELETE method.

Person 2: Ensure parser handles POST bodies and chunked requests.

Person 1: Ensure server remains non-blocking under load.

Goal: Dynamic content works, uploads handled, multi-client stable.

## Week 4 – Testing & Bonus Features

Add cookies/session management (Person 2 + 3).

Handle multiple CGI (Person 3).

Integration testing, edge cases, stress tests.

Goal: Fully functional server with optional bonuses, ready for evaluation.