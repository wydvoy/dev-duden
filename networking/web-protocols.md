### HTTP/1.1
**Meaning:** Version of the Hypertext Transfer Protocol using persistent connections, request/response model, and textual headers, standardized in RFC 7230-7235.
**Usage:** "Most legacy web services still run on HTTP/1.1 with keep-alive connections."
**Related:** HTTP/2, HTTP/3, persistent connection, pipelining

### HTTP/2
**Meaning:** Binary protocol multiplexing multiple request/response streams over a single connection, with header compression and server push.
**Usage:** "The CDN automatically negotiates HTTP/2 when the client supports it."
**Related:** HTTP/1.1, multiplexing, header compression, server push, streams

### HTTP/3
**Meaning:** HTTP protocol running over QUIC instead of TCP, providing lossless transport and improved connection establishment.
**Usage:** "Modern browsers default to HTTP/3: it avoids TCP head-of-line blocking."
**Related:** HTTP/2, QUIC, UDP, multiplexing, 0-RTT

### Method: GET
**Meaning:** Safe method that retrieves a representation of the resource at the specified URI without side effects.
**Usage:** "The API uses GET to fetch user data: idempotent and cacheable."
**Related:** Idempotent, safe, cacheable, request

### Method: POST
**Meaning:** Non-safe method that submits data to be processed to the specified resource, often creating a new subordinate resource.
**Usage:** "Submit the form via POST: the server creates a new resource."
**Related:** Non-idempotent, not safe, data submission, resource creation

### Method: PUT
**Meaning:** Non-safe, idempotent method that replaces all current representations of the target with the requested content.
**Usage:** "Upload the file with PUT: the state is completely replaced."
**Related:** Idempotent, overwrite, complete replacement

### Method: DELETE
**Meaning:** Non-safe method that requests the origin server to delete the resource identified by the Request-URI.
**Usage:** "The API endpoint DELETE /users/42 removes the account."
**Related:** Idempotent, resource removal, status code

### Status: 200 OK
**Meaning:** Standard success response indicating the request succeeded and the resource follows.
**Usage:** "The server returns 200 OK with the JSON payload."
**Related:** Success, response, body

### Status: 201 Created
**Meaning:** Response indicating the request succeeded and a new resource was created, typically in response to POST or PUT.
**Usage:** "The server returns 201 Created: the resource was just provisioned."
**Related:** Created, 2xx, response, location

### Status: 202 Accepted
**Meaning:** Response indicating the request has been accepted for processing, but the processing has not been completed.
**Usage:** "The request is accepted: the async task will process later."
**Related:** Accepted, 2xx, async, processing

### Status: 301 Moved Permanently
**Meaning:** Response indicating the resource has permanently moved to a new URI, and future requests should use the new URL.
**Usage:** "The 301 redirect sends the client to the new: canonical domain."
**Related:** Redirect, 3xx, permanent, location

### Status: 302 Found
**Meaning:** Response indicating the resource resides temporarily under a different URI.
**Usage:** "The 302 redirect is for temporary navigation: the original URI is still valid."
**Related:** Redirect, 3xx, temporary, location

### Status: 304 Not Modified
**Meaning:** Response indicating the resource has not been modified since the specified If-Modified-Since or If-None-Match, enabling conditional retrieval.
**Usage:** "The 304 response allows the client to use its cached copy: save bandwidth."
**Related:** Conditional, caching, ETag, not modified

### Status: 400 Bad Request
**Meaning:** Request syntax is invalid or cannot be fulfilled; malformed request.
**Usage:** "The 400 error means the payload is malformed: fix the request."
**Related:** Client error, 4xx, bad syntax

### Status: 401 Unauthorized
**Meaning:** Missing or invalid authentication credentials, so the server cannot verify the client's identity.
**Usage:** "The 401 response prompts the client to authenticate with credentials."
**Related:** Unauthenticated, 4xx, credentials, WWW-Authenticate

### Status: 403 Forbidden
**Meaning:** Server understands the request but refuses to authorize it, even if the identity is known.
**Usage:** "The 403 Forbidden means you don't have permission: access denied."
**Related:** Authorization, 4xx, permission, access denied

### Status: 404 Not Found
**Meaning:** Origin server did not find a current representation for the target resource or is not willing to disclose that one exists.
**Usage:** "The client hit 404: the route doesn't exist in the router."
**Related:** Client error, not found, 4xx, missing

### Status: 405 Method Not Allowed
**Meaning:** Request method is known by the server but not supported by the target resource.
**Usage:** "The 405 error: POST is not allowed on this resource, only GET."
**Related:** Allowed, 4xx, header, Allow

### Status: 409 Conflict
**Meaning:** Request could not be completed due to a conflict with the current state of the resource.
**Usage:** "The 409 Conflict: the resource version mismatch prevents the update."
**Related:** Conflict, 4xx, version, state

### Status: 415 Unsupported Media Type
**Meaning:** Server refuses the request because the payload format is not supported by the target resource.
**Usage:** "The 415 error: the Content-Type is not application/json."
**Related:** Media type, 4xx, unsupported, content-type

### Status: 500 Internal Server Error
**Meaning:** Server encountered an unexpected condition that prevented it from fulfilling the request.
**Usage:** "Check the logs: the 500 means an unhandled exception crashed the handler."
**Related:** Server error, 5xx, unexpected condition

### Status: 502 Bad Gateway
**Meaning:** Server, while acting as a gateway or proxy, received an invalid response from the upstream server.
**Usage:** "The 502 Bad Gateway: the upstream app is down."
**Related:** Gateway, 5xx, upstream, proxy

### Status: 503 Service Unavailable
**Meaning:** Server is temporarily unable to handle the request due to maintenance or overload.
**Usage:** "The 503 Service Unavailable: the site is down for deployment."
**Related:** Overload, maintenance, 5xx, temporary

### Status: 504 Gateway Timeout
**Meaning:** Gateway did not receive a timely response from the upstream server.
**Usage:** "The 504 Gateway Timeout: the upstream took too long to respond."
**Related:** Gateway, 5xx, timeout, upstream

### Header: Host
**Meaning:** Host header specifying the original host and port of the request, required for virtual hosting in HTTP/1.1.
**Usage:** "The Host header must match the certificate's CN or SNI."
**Related:** Virtual hosting, port, SNI, request

### Header: Content-Type
**Meaning:** MIME type of the request body or response, telling the receiver how to interpret the data.
**Usage:** "Set Content-Type: application/json for the API response."
**Related:** MIME type, charset, body format

### Header: Content-Length
**Meaning:** Exact size of the request body in bytes, used by the server to determine when the body is complete.
**Usage:** "The Content-Length header tells the server the body is 2048 bytes."
**Related:** Body size, transfer, completeness

### Header: Accept
**Meaning:** Indicates the media types the client is willing to accept in the response.
**Usage:** "The Accept header requests application/json: the server returns JSON."
**Related:** Media type, client preference, response format

### Header: Accept-Encoding
**Meaning:** Compress algorithms the client can accept, enabling content negotiation for compression.
**Usage:** "The Accept-Encoding: gzip, deflate tells the server we support compression."
**Related:** Compression, content encoding, gzip, brotli

### Header: Authorization
**Meaning:** Credentials to authenticate the client with the server, often a token or credentials.
**Usage:** "The Authorization: Bearer token includes the access token for the API."
**Related:** Auth, token, credentials, scheme

### Header: Cookie
**Meaning:** Small data fragment sent by the server and stored by the browser, returned in subsequent requests.
**Usage:** "The session cookie retains the auth token across page loads."
**Related:** Session state, same-site, secure, HttpOnly

### Header: ETag
**Meaning:** Identifier for a specific version of a resource, enabling conditional requests and caching.
**Usage:** "The ETag value allows the client to make a If-None-Match request."
**Related:** Version, caching, conditional, resource state

### Header: Last-Modified
**Meaning:** Timestamp indicating when the resource was last modified, used for conditional requests.
**Usage:** "The Last-Modified header supports the If-Modified-Since check."
**Related:** Timestamp, caching, conditional, resource

### Header: If-Modified-Since
**Meaning:** Request header that returns the resource only if it has been modified after the specified date.
**Usage:** "If-Modified-Since returns 304 Not Modified if the resource hasn't changed."
**Related:** Conditional, caching, date, 304

### Header: If-None-Match
**Meaning:** Request header that returns the resource only if the ETag does not match the specified value.
**Usage:** "If-None-Match with the ETag returns 304 if the resource is unchanged."
**Related:** Conditional, caching, ETag, 304

### WebSocket
**Meaning:** Full-duplex communication channel over a single TCP connection, starting with an HTTP upgrade handshake.
**Usage:** "Use WebSocket for real-time updates: the connection stays open."
**Related:** HTTP upgrade, bi-directional, persistent, low-latency

### gRPC
**Meaning:** High-performance RPC framework using HTTP/2 as the transport with Protocol Buffers for IDL.
**Usage:** "The inter-service communication uses gRPC: low latency, strong typing."
**Related:** HTTP/2, ProtoBuf, stub, bi-directional streaming

### Stream
**Meaning:** Independent bidirectional byte stream within an HTTP/2 connection, identified by a stream ID.
**Usage:** "Each visual element gets its own stream: they don't block each other."
**Related:** Multiplexing, stream ID, priority, half-closing

### Forward Proxy
**Meaning:** Client-side proxy that forwards requests from the client to the internet, often for caching or anonymity.
**Usage:** "Configure the browser to use the forward proxy at 10.0.0.1:8080."
**Related:** Client proxy, NAT, internet access, gateway

### Reverse Proxy
**Meaning:** Server-side proxy that accepts requests from clients and forwards them to backend servers, often for load balancing.
**Usage:** "NGINX acts as a reverse proxy to the application servers."
**Related:** Load balancer, backend, caching, TLS termination

### CONNECT Tunneling
**Meaning:** HTTP CONNECT method used to establish a tunnel through a proxy, commonly for HTTPS or WebSocket traffic.
**Usage:** "The proxy's CONNECT tunnel upgrades to HTTPS for the secure session."
**Related:** Proxy tunnel, SSL, HTTPS via proxy, WebSocket upgrade

### Upgrade
**Meaning:** HTTP/1.1 mechanism signaling the client wants to switch protocols, commonly used for WebSocket upgrade.
**Usage:** "The client sends Upgrade: websocket and Connection: upgrade: the server switches protocols."
**Related:** Protocol switch, websocket, connection, handshake

### Pipelining
**Meaning:** Sending multiple HTTP requests on a single TCP connection without waiting for responses, improving throughput in HTTP/1.1.
**Usage:** "HTTP/1.1 pipelining reduces latency: multiple requests in flight."
**Related:** Connection, latency, overhead, HTTP/2 multiplexing

### Chunked Transfer Encoding
**Meaning:** HTTP/1.1 mechanism sending the response in a series of chunks, allowing dynamic content length without knowing size upfront.
**Usage:** "The server uses chunked encoding: the client reads until zero-length chunk."
**Related:** Transfer-Encoding, body, streaming, final zero chunk

### Media Type
**Meaning:** Standard label for the format of the request/response body (e.g., application/json, text/html).
**Usage:** "The API serves application/json: the client parses the JSON."
**Related:** Content-Type, Accept, format, mime-type

### Content Negotiation
**Meaning:** Mechanism where the server selects the best representation of a resource based on client preferences (Accept, Accept-Language).
**Usage:** "Content negotiation serves the French version: the Accept-Language header requests fr."
**Related:** Accept, representation, locale, variant

### API Versioning
**Meaning:** Versioning strategy for APIs, often via URL path, header, or query parameter, to maintain backward compatibility.
**Usage:** "The API uses URL versioning: /v1/users vs /v2/users."
**Related:** Version, backward compatibility, endpoint, strategy

### Rate Limiting
**Meaning:** Controlling the number of requests a client can make in a time window, preventing abuse.
**Usage:** "The API enforces rate limiting: 100 requests per minute per key."
**Related:** Throttling, requests per window, 429, abuse prevention

### 429 Too Many Requests
**Meaning:** Response indicating the user has sent too many requests in a given time window, governed by rate limiting.
**Usage:** "The 429 response: back off and retry after the Retry-After header."
**Related:** Rate limit, throttle, 4xx, retry

---
(continues on next page)