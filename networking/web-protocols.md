### HTTP/1.1
**Meaning:** Version of the Hypertext Transfer Protocol using persistent connections, request/response model, and textual headers, standardized in RFC 7230-7235.
**Usage:** "Most legacy web services still run on HTTP/1.1 with keep-alive connections."
**Related:** HTTP/2, HTTP/3, persistent connection, pipelining
**Plain:** An older version of the rules browsers and web servers use to talk. Messages are readable text, one request gets one reply, and a connection can be reused for several requests.
**Simple:** At a shop counter, you ask for one item, wait for it, then ask for the next, without leaving the line in between.

### HTTP/2
**Meaning:** Binary protocol multiplexing multiple request/response streams over a single connection, with header compression and server push.
**Usage:** "The CDN automatically negotiates HTTP/2 when the client supports it."
**Related:** HTTP/1.1, multiplexing, header compression, server push
**Plain:** A newer version of the web's request rules that sends compact computer-coded messages and lets many requests and replies share one connection at the same time, with shorter repeated headers.
**Simple:** One delivery truck carries many people's parcels at once, instead of each parcel needing its own separate trip.

### HTTP/3
**Meaning:** HTTP protocol running over QUIC instead of TCP, providing lossless transport and improved connection establishment.
**Usage:** "Modern browsers default to HTTP/3: it avoids TCP head-of-line blocking."
**Related:** HTTP/2, QUIC, UDP, multiplexing
**Plain:** A version of the web's request rules that runs on QUIC, a newer way to move data across the internet, instead of the older method. It sets up connections faster than earlier versions.
**Simple:** A courier who skips the long sign-in desk and starts delivering after a quick hello, so your page starts arriving sooner.

### Method: GET
**Meaning:** Safe method that retrieves a representation of the resource at the specified URI without side effects.
**Usage:** "The API uses GET to fetch user data: idempotent and cacheable."
**Related:** Idempotent, safe, cacheable, request
**Plain:** A request asking a server to send back a copy of something, like a page or data, without changing anything on the server.
**Simple:** You ask a librarian to show you a book. You read it, and nothing on the shelf changes.

### Method: POST
**Meaning:** Non-safe method that submits data to be processed to the specified resource, often creating a new subordinate resource.
**Usage:** "Submit the form via POST: the server creates a new resource."
**Related:** Non-idempotent, not safe, data submission, resource creation
**Plain:** A request that sends data to a server for it to handle, often creating something new, like a comment or account. Sending it twice can create two copies.
**Simple:** You drop a filled-in form into a box. The office files it as a new application; drop two and they file two.

### Method: PUT
**Meaning:** Non-safe, idempotent method that replaces all current representations of the target with the requested content.
**Usage:** "Upload the file with PUT: the state is completely replaced."
**Related:** Idempotent, overwrite, complete replacement
**Plain:** A request that sends a full new version of something to the server, completely replacing what was there. Repeating the same request leaves the same final result.
**Simple:** You swap a framed photo for a new one. Doing the swap again with the same photo still leaves that photo.

### Method: DELETE
**Meaning:** Non-safe method that requests the origin server to delete the resource identified by the Request-URI.
**Usage:** "The API endpoint DELETE /users/42 removes the account."
**Related:** Idempotent, resource removal, status code
**Plain:** A request asking a server to remove the thing at a given web address, such as an account or a file.
**Simple:** In a notes app, you tap the trash icon on one note, and the app tells the server to remove it.

### Status: 200 OK
**Meaning:** Standard success response indicating the request succeeded and the resource follows.
**Usage:** "The server returns 200 OK with the JSON payload."
**Related:** Success, response, body
**Plain:** The reply code a server sends when a request worked, with the requested content included in the reply.
**Simple:** You ask a vending machine for chips, a green light shows, and the chips drop out.

### Status: 201 Created
**Meaning:** Response indicating the request succeeded and a new resource was created, typically in response to POST or PUT.
**Usage:** "The server returns 201 Created: the resource was just provisioned."
**Related:** Created, 2xx, response, location
**Plain:** The reply code a server sends when a request worked and something new was made because of it, like a new account or a new post.
**Simple:** You sign up for a library card and the desk hands you a brand-new card with your name.

### Status: 202 Accepted
**Meaning:** Response indicating the request has been accepted for processing, but the processing has not been completed.
**Usage:** "The request is accepted: the async task will process later."
**Related:** Accepted, 2xx, async, processing
**Plain:** The reply code meaning the server has received the request and will handle it later, but the work is not done yet.
**Simple:** You drop film at a photo shop. The clerk says "got it" and you pick up prints later.

### Status: 301 Moved Permanently
**Meaning:** Response indicating the resource has permanently moved to a new URI, and future requests should use the new URL.
**Usage:** "The 301 redirect sends the client to the new: canonical domain."
**Related:** Redirect, 3xx, permanent, location
**Plain:** A website sends a 301 response to tell browsers a page has moved permanently. It gives the new address to use for this visit and future ones.
**Simple:** Your old bookmark opens the new help page. The 301 tells you the move is permanent, so you update the bookmark.

### Status: 302 Found
**Meaning:** Response indicating the resource resides temporarily under a different URI.
**Usage:** "The 302 redirect is for temporary navigation: the original URI is still valid."
**Related:** Redirect, 3xx, temporary, location
**Plain:** The reply code saying the thing you asked for is temporarily at a different address. The browser goes there, but the original address still counts as the real one.
**Simple:** A sign on the café door says "today we're serving next door." You walk over; tomorrow the café is back.

### Status: 304 Not Modified
**Meaning:** Response indicating the resource has not been modified since the specified If-Modified-Since or If-None-Match, enabling conditional retrieval.
**Usage:** "The 304 response allows the client to use its cached copy: save bandwidth."
**Related:** Conditional, caching, ETag, not modified
**Plain:** The reply code saying the thing has not changed since the copy you already have, so the server sends no content and you reuse your saved copy.
**Simple:** You ask a friend if there's news. They say "nothing new," so you keep reading yesterday's paper.

### Status: 400 Bad Request
**Meaning:** Request syntax is invalid or cannot be fulfilled; malformed request.
**Usage:** "The 400 error means the payload is malformed: fix the request."
**Related:** Client error, 4xx, bad syntax
**Plain:** The reply code meaning the server could not understand or accept the request because it was badly formed, for example missing parts or written in the wrong layout.
**Simple:** You hand a cashier a crumpled order with half the words smudged. They hand it back and ask you to fix it.

### Status: 401 Unauthorized
**Meaning:** Missing or invalid authentication credentials, so the server cannot verify the client's identity.
**Usage:** "The 401 response prompts the client to authenticate with credentials."
**Related:** Unauthenticated, 4xx, credentials, WWW-Authenticate
**Plain:** The reply code meaning the server does not know who you are, because login details are missing or wrong. Logging in correctly may let the request through.
**Simple:** A members-only gym asks for your card. You forgot it, so you can't enter until you show it.

### Status: 403 Forbidden
**Meaning:** Server understands the request but refuses to authorize it, even if the identity is known.
**Usage:** "The 403 Forbidden means you don't have permission: access denied."
**Related:** Authorization, 4xx, permission, access denied
**Plain:** The reply code meaning the server knows what you are asking, and may know who you are, but refuses because you are not allowed to do it.
**Simple:** Your hotel key works for your room, but swiping it on someone else's door shows a red light.

### Status: 404 Not Found
**Meaning:** Origin server did not find a current representation for the target resource or is not willing to disclose that one exists.
**Usage:** "The client hit 404: the route doesn't exist in the router."
**Related:** Client error, not found, 4xx, missing
**Plain:** The reply code meaning the server found nothing at that address, or does not want to reveal whether something exists there.
**Simple:** You go to apartment 9B but the building only has floors up to 8. There's nothing to knock on.

### Status: 405 Method Not Allowed
**Meaning:** Request method is known by the server but not supported by the target resource.
**Usage:** "The 405 error: POST is not allowed on this resource, only GET."
**Related:** Allowed, 4xx, header, Allow
**Plain:** The reply code meaning the server knows the kind of request you made, but that particular address does not allow that kind of request.
**Simple:** A museum lets you look at a painting but stops you when you try to take it home.

### Status: 409 Conflict
**Meaning:** Request could not be completed due to a conflict with the current state of the resource.
**Usage:** "The 409 Conflict: the resource version mismatch prevents the update."
**Related:** Conflict, 4xx, version, state
**Plain:** The reply code meaning the request clashes with the current state of the thing, so it cannot be completed as sent.
**Simple:** Two friends edit the same shared list at once. The second save is refused because the list changed first.

### Status: 415 Unsupported Media Type
**Meaning:** Server refuses the request because the payload format is not supported by the target resource.
**Usage:** "The 415 error: the Content-Type is not application/json."
**Related:** Media type, 4xx, unsupported, content-type
**Plain:** The reply code meaning the server refuses the request because the data was sent in a format that address does not accept.
**Simple:** You try to pay at a parking meter with a gift card. It only takes coins, so it spits the card out.

### Status: 500 Internal Server Error
**Meaning:** Server encountered an unexpected condition that prevented it from fulfilling the request.
**Usage:** "Check the logs: the 500 means an unhandled exception crashed the handler."
**Related:** Server error, 5xx, unexpected condition
**Plain:** The reply code meaning something unexpected went wrong inside the server itself while handling the request, so it could not finish.
**Simple:** You order a coffee and the machine breaks mid-brew. Your order was fine; the café's machine wasn't.

### Status: 502 Bad Gateway
**Meaning:** Server, while acting as a gateway or proxy, received an invalid response from the upstream server.
**Usage:** "The 502 Bad Gateway: the upstream app is down."
**Related:** Gateway, 5xx, upstream, proxy
**Plain:** The reply code from a middle server that passes requests along, meaning the server behind it sent back an invalid or broken reply.
**Simple:** A receptionist calls the kitchen for your order and hears only static, so they tell you something's wrong back there.

### Status: 503 Service Unavailable
**Meaning:** Server is temporarily unable to handle the request due to maintenance or overload.
**Usage:** "The 503 Service Unavailable: the site is down for deployment."
**Related:** Overload, maintenance, 5xx, temporary
**Plain:** The reply code meaning the server cannot handle requests right now, for example because of maintenance or too much traffic. The problem is expected to be temporary.
**Simple:** A shop has a "closed for restocking, back soon" sign on the door. The shop exists; it just can't serve you now.

### Status: 504 Gateway Timeout
**Meaning:** Gateway did not receive a timely response from the upstream server.
**Usage:** "The 504 Gateway Timeout: the upstream took too long to respond."
**Related:** Gateway, 5xx, timeout, upstream
**Plain:** The reply code from a middle server that passes requests along, meaning the server behind it did not answer in time.
**Simple:** A receptionist calls the kitchen about your order, but nobody picks up for ages, so they give up and tell you.

### Header: Host
**Meaning:** Host header specifying the original host and port of the request, required for virtual hosting in HTTP/1.1.
**Usage:** "The Host header must match the certificate's CN or SNI."
**Related:** Virtual hosting, port, SNI, request
**Plain:** A line in each web request naming which website and port the request is meant for. One server can host many sites, so it reads this to pick the right one.
**Simple:** Several shops share one front door. You tell the doorman "the bakery, please" and he sends you to the right counter.

### Header: Content-Type
**Meaning:** MIME type of the request body or response, telling the receiver how to interpret the data.
**Usage:** "Set Content-Type: application/json for the API response."
**Related:** MIME type, charset, body format
**Plain:** A line in a request or reply that labels what kind of data the body holds, such as a web page or structured data, so the receiver knows how to read it.
**Simple:** A package label says "photos inside", so the receiver opens it with a photo viewer instead of a music player.

### Header: Content-Length
**Meaning:** Exact size of the request body in bytes, used by the server to determine when the body is complete.
**Usage:** "The Content-Length header tells the server the body is 2048 bytes."
**Related:** Body size, transfer, completeness
**Plain:** A line in a request or reply that gives the exact size of the body in bytes, so the receiver knows when it has received all of it.
**Simple:** A note says "this box holds 12 eggs." You keep unpacking until you count 12, then you know you're done.

### Header: Accept
**Meaning:** Indicates the media types the client is willing to accept in the response.
**Usage:** "The Accept header requests application/json: the server returns JSON."
**Related:** Media type, client preference, response format
**Plain:** A line in a request listing which data formats the client is willing to receive, so the server can reply in one of them.
**Simple:** At a restaurant you say "I'll take tea or juice." The waiter brings one of those, not coffee.

### Header: Accept-Encoding
**Meaning:** Compress algorithms the client can accept, enabling content negotiation for compression.
**Usage:** "The Accept-Encoding: gzip, deflate tells the server we support compression."
**Related:** Compression, content encoding, gzip, brotli
**Plain:** A line in a request listing which compression methods the client can unpack, so the server may send a squeezed-down reply that downloads faster.
**Simple:** You tell a friend "you can send me zipped files." They zip a big folder before sending it, and you unzip it.

### Header: Authorization
**Meaning:** Credentials to authenticate the client with the server, often a token or credentials.
**Usage:** "The Authorization: Bearer token includes the access token for the API."
**Related:** Auth, token, credentials, scheme
**Plain:** A line in a request that carries login proof, such as a token (a digital pass), so the server can check who is making the request.
**Simple:** At each ride, you flash your theme-park wristband, and staff let you on without asking your name again.

### Header: Cookie
**Meaning:** Small data fragment sent by the server and stored by the browser, returned in subsequent requests.
**Usage:** "The session cookie retains the auth token across page loads."
**Related:** Session state, same-site, secure, HttpOnly
**Plain:** A small piece of data a server asks the browser to save. The browser sends it back with later requests to that site, so the site can remember things like being logged in.
**Simple:** A coat check gives you a numbered ticket. Each time you return, you show it and they know which coat is yours.

### Header: ETag
**Meaning:** Identifier for a specific version of a resource, enabling conditional requests and caching.
**Usage:** "The ETag value allows the client to make a If-None-Match request."
**Related:** Version, caching, conditional, resource state
**Plain:** A tag a server attaches to one specific version of a file or page. A client can later send it back to ask whether that version has changed.
**Simple:** A poster has a version number in the corner. You ask the shop "still version 3?" before buying a new copy.

### Header: Last-Modified
**Meaning:** Timestamp indicating when the resource was last modified, used for conditional requests.
**Usage:** "The Last-Modified header supports the If-Modified-Since check."
**Related:** Timestamp, caching, conditional, resource
**Plain:** A line in a reply that gives the date and time the file or page was last changed, so a client can later ask whether anything changed since then.
**Simple:** A notice board shows "last updated Monday." On Thursday you ask if it changed since Monday before rereading it.

### Header: If-Modified-Since
**Meaning:** Request header that returns the resource only if it has been modified after the specified date.
**Usage:** "If-Modified-Since returns 304 Not Modified if the resource hasn't changed."
**Related:** Conditional, caching, date, 304
**Plain:** A line in a request that asks the server to send the content only if it changed after a given date. Otherwise the server replies that nothing changed.
**Simple:** You tell a newsagent "only give me the paper if there's a newer edition than Monday's." No newer edition, nothing handed over.

### Header: If-None-Match
**Meaning:** Request header that returns the resource only if the ETag does not match the specified value.
**Usage:** "If-None-Match with the ETag returns 304 if the resource is unchanged."
**Related:** Conditional, caching, ETag, 304
**Plain:** A line in a request carrying the version tag the client already has. The server sends content only if the current version tag is different.
**Simple:** You show a shop the version tag on your poster. They hand over a new copy only if their tag differs from yours.

### WebSocket
**Meaning:** Full-duplex communication channel over a single TCP connection, starting with an HTTP upgrade handshake.
**Usage:** "Use WebSocket for real-time updates: the connection stays open."
**Related:** HTTP upgrade, bi-directional, persistent, low-latency
**Plain:** A connection that starts as a normal web request, then switches into an always-open line where both the browser and server can send messages at any time.
**Simple:** In a chat app, a friend's message pops up instantly, without you refreshing, because the line between you stays open.

### gRPC
**Meaning:** High-performance RPC framework using HTTP/2 as the transport with Protocol Buffers for IDL.
**Usage:** "The inter-service communication uses gRPC: low latency, strong typing."
**Related:** HTTP/2, ProtoBuf, stub, bi-directional streaming
**Plain:** A tool that lets one program call a function in another program over the network, using the web's newer request rules to move data and a shared, strict description of every message's shape.
**Simple:** Two kitchens share one order form with fixed boxes. One kitchen fills it in, the other cooks exactly what the boxes say.

### Stream
**Meaning:** Independent bidirectional byte stream within an HTTP/2 connection, identified by a stream ID.
**Usage:** "Each visual element gets its own stream: they don't block each other."
**Related:** Multiplexing, stream ID, priority, half-closing
**Plain:** One separate back-and-forth flow of data inside a single HTTP/2 (newer web rules) connection, tagged with its own number so many flows can share the connection without mixing up.
**Simple:** One highway carries several numbered buses. Each bus has its own passengers and route, and a slow bus doesn't stop the others.

### Forward Proxy
**Meaning:** Client-side proxy that forwards requests from the client to the internet, often for caching or anonymity.
**Usage:** "Configure the browser to use the forward proxy at 10.0.0.1:8080."
**Related:** Client proxy, NAT, internet access, gateway
**Plain:** A middle server on the user's side that sends the user's requests out to the internet on their behalf, often to save copies of pages or hide who is asking.
**Simple:** A school library computer fetches websites for students. Sites see the library asking, not each student.

### Reverse Proxy
**Meaning:** Server-side proxy that accepts requests from clients and forwards them to backend servers, often for load balancing.
**Usage:** "NGINX acts as a reverse proxy to the application servers."
**Related:** Load balancer, backend, caching, TLS termination
**Plain:** A middle server on the website's side that receives visitors' requests and passes them to one of several servers behind it, often to spread the work.
**Simple:** A restaurant host greets every guest and seats them at different waiters' tables, so no single waiter gets swamped.

### CONNECT Tunneling
**Meaning:** HTTP CONNECT method used to establish a tunnel through a proxy, commonly for HTTPS or WebSocket traffic.
**Usage:** "The proxy's CONNECT tunnel upgrades to HTTPS for the secure session."
**Related:** Proxy tunnel, SSL, HTTPS via proxy, WebSocket upgrade
**Plain:** A request asking a middle server to open a straight-through line to another server. After that, the middle server just passes data along without reading it, as with locked web traffic.
**Simple:** You ask a doorman to open a private hallway to another building. He opens it and stays out of the conversation.

### Upgrade
**Meaning:** HTTP/1.1 mechanism signaling the client wants to switch protocols, commonly used for WebSocket upgrade.
**Usage:** "The client sends Upgrade: websocket and Connection: upgrade: the server switches protocols."
**Related:** Protocol switch, websocket, connection, handshake
**Plain:** A way for a client to ask the server, partway into a web connection, to switch to a different set of rules, most often to turn it into an always-open two-way line.
**Simple:** On a phone call, you ask "can we switch to video?" The other side agrees, and the same call continues as video.

### Pipelining
**Meaning:** Sending multiple HTTP requests on a single TCP connection without waiting for responses, improving throughput in HTTP/1.1.
**Usage:** "HTTP/1.1 pipelining reduces latency: multiple requests in flight."
**Related:** Connection, latency, overhead, HTTP/2 multiplexing
**Plain:** Sending several web requests one after another over one connection without waiting for each reply first. Replies still come back in the order the requests were sent.
**Simple:** At a deli, you hand over three order slips at once. The clerk fills them in order instead of waiting after each slip.

### Chunked Transfer Encoding
**Meaning:** HTTP/1.1 mechanism sending the response in a series of chunks, allowing dynamic content length without knowing size upfront.
**Usage:** "The server uses chunked encoding: the client reads until zero-length chunk."
**Related:** Transfer-Encoding, body, streaming, final zero chunk
**Plain:** A way for a server to send a reply in a series of pieces, each with its own size, so it can start before knowing the total size. An empty piece marks the end.
**Simple:** A friend reads you a story over the phone one page at a time, then says "the end" when finished.

### Media Type
**Meaning:** Standard label for the format of the request/response body (e.g., application/json, text/html).
**Usage:** "The API serves application/json: the client parses the JSON."
**Related:** Content-Type, Accept, format, mime-type
**Plain:** A standard label naming the format of data in a request or reply, such as a web page or structured data, so programs know how to read it.
**Simple:** A mail label says "photo", so your phone opens the attachment as a picture instead of showing it as text.

### Content Negotiation
**Meaning:** Mechanism where the server selects the best representation of a resource based on client preferences (Accept, Accept-Language).
**Usage:** "Content negotiation serves the French version: the Accept-Language header requests fr."
**Related:** Accept, representation, locale, variant
**Plain:** The server picking which version of a page to send, such as which language or format, based on preferences the client lists in its request.
**Simple:** Your phone is set to French, so a travel site shows its French page without you choosing it.

### API Versioning
**Meaning:** Versioning strategy for APIs, often via URL path, header, or query parameter, to maintain backward compatibility.
**Usage:** "The API uses URL versioning: /v1/users vs /v2/users."
**Related:** Version, backward compatibility, endpoint, strategy
**Plain:** Giving an API (a way for programs to ask a service for things) numbered versions, often in the address or a request line, so older apps keep working when it changes.
**Simple:** A game keeps a version 1 and a version 2 server, so players who haven't updated still connect to version 1 and nothing breaks.

### Rate Limiting
**Meaning:** Controlling the number of requests a client can make in a time window, preventing abuse.
**Usage:** "The API enforces rate limiting: 100 requests per minute per key."
**Related:** Throttling, requests per window, 429, abuse prevention
**Plain:** Limiting how many requests one client may send within a set period of time, so nobody can overload or abuse a service.
**Simple:** A sample stand lets each shopper take only one cookie every few minutes, so nobody grabs the whole tray.

### 429 Too Many Requests
**Meaning:** Response indicating the user has sent too many requests in a given time window, governed by rate limiting.
**Usage:** "The 429 response: back off and retry after the Retry-After header."
**Related:** Rate limit, throttle, 4xx, retry
**Plain:** The reply code meaning the client sent more requests in a period than the server allows. The client should wait before trying again.
**Simple:** You keep pressing a crosswalk button nonstop. It ignores you and the light just says "wait."

---
(continues on next page)

### Header: Accept-Language / Content-Language
**Meaning:** HTTP headers for language negotiation: the client sends Accept-Language listing preferred languages with quality weights, and the server labels its response language with Content-Language. Caches should vary on Accept-Language when responses differ by language.
**Usage:** "The page came back in German because the browser's Accept-Language starts with de."
**Related:** content negotiation, Vary header, i18n, HTTP header
**Plain:** Labels a browser sends to say which languages the user prefers, and that the website sends back to say which language the page is in.
**Simple:** Telling a waiter "English please, French is fine too", and getting a menu marked "English".

### Header: Location
**Meaning:** An HTTP response header giving a URL: the redirect target for 3xx responses, or the address of a newly created resource for 201 Created.
**Usage:** "Return 201 with a Location header pointing to /orders/42."
**Related:** HTTP redirect, 201 Created, HTTP status code, URL
**Plain:** A note in a website's reply that says "go to this address instead" or "here is where your new item now lives".
**Simple:** A sign on a shop door: "We've moved to 22 High Street."

### Header: Set-Cookie
**Meaning:** An HTTP response header telling the browser to store a cookie, with attributes such as Expires or Max-Age, Domain, Path, Secure, HttpOnly and SameSite controlling its lifetime and when it is sent back.
**Usage:** "Set the session cookie with HttpOnly, Secure and SameSite=Lax."
**Related:** HTTP cookie, SameSite, Cookie scope (Domain/Path), session
**Plain:** The instruction a website sends asking your browser to remember a small piece of information, such as that you're logged in.
**Simple:** A cloakroom attendant handing you a numbered ticket to show next time.

### Header: User-Agent
**Meaning:** An HTTP request header in which the client identifies its software, version and often platform. It is used for analytics and compatibility, but it is easy to fake and browsers increasingly reduce its detail.
**Usage:** "Set a descriptive User-Agent on the scraper so site owners know what it is."
**Related:** HTTP header, client hints, bot detection, browser fingerprinting
**Plain:** A label a browser or app attaches to each web request saying what program it is. It can easily be faked.
**Simple:** Introducing yourself at the door with "I'm a delivery driver", which the doorman can't really check.

### Header: X-Forwarded-For (Forwarded)
**Meaning:** Headers that proxies and load balancers add to record the original client IP and the chain of proxies. Forwarded is the standardised form; values can be spoofed, so only trust entries added by your own proxies.
**Usage:** "Rate limits hit the load balancer's IP until we read the client from X-Forwarded-For."
**Related:** reverse proxy, load balancer, IP address, HTTP header
**Plain:** A note added by middlemen servers recording the real visitor's internet address, since the website otherwise only sees the middleman.
**Simple:** A receptionist forwarding a message and writing "originally from Ana at the front desk" on it.

### HTTP (Hypertext Transfer Protocol)
**Meaning:** The application-layer request/response protocol of the web: a client sends a method, path and headers, and the server returns a status code, headers and an optional body. Versions HTTP/1.1, HTTP/2 and HTTP/3 change the transport but keep these semantics.
**Usage:** "It's just HTTP underneath, so you can debug the API with curl."
**Related:** HTTPS, HTTP method (verb), HTTP status code, REST
**Plain:** The set of rules browsers and servers use to ask for and send web pages and data.
**Simple:** Ordering at a counter: you ask for something specific, and the clerk hands it over with a short note like "here you go" or "sold out".

### HTTPS (HTTP Secure)
**Meaning:** HTTP carried over a TLS-encrypted connection, normally on port 443. It protects confidentiality and integrity and authenticates the server via its certificate; browsers mark plain HTTP as not secure.
**Usage:** "Redirect everything to HTTPS and turn on HSTS."
**Related:** TLS, HTTP, HSTS, certificate authority
**Plain:** The secure version of the web's communication rules: data between your browser and the site is scrambled, and the site's identity is checked.
**Simple:** Having a conversation in a soundproof booth after checking the other person's ID.

### Method: HEAD
**Meaning:** An HTTP method that requests the same headers a GET would return, but without the response body. It is used to check existence, size or freshness of a resource cheaply.
**Usage:** "The uploader sends a HEAD first to compare the ETag and skip unchanged files."
**Related:** HTTP method (verb), GET, ETag, Content-Length
**Plain:** A web request that asks only for the details about a file, like its size and date, without downloading the file itself.
**Simple:** Reading the label on a box to see what's inside without opening it.

### Method: OPTIONS (CORS preflight)
**Meaning:** An HTTP method asking which methods and options a resource supports. Browsers send it automatically as a CORS preflight before cross-origin requests that aren't simple, expecting Access-Control-Allow-* headers in reply.
**Usage:** "The PUT fails in the browser because the API returns 404 on the OPTIONS preflight."
**Related:** CORS, HTTP method (verb), preflight request, HTTP header
**Plain:** A web request asking a server "what am I allowed to do here?". Browsers send it first, before certain requests to other sites.
**Simple:** Phoning a venue to ask "can I bring a guest?" before actually turning up with one.

### Method: PATCH
**Meaning:** An HTTP method that applies a partial update to a resource, sending only the changes, for example as JSON Merge Patch or JSON Patch. Unlike PUT, it does not replace the whole resource and is not guaranteed to be idempotent.
**Usage:** "Use PATCH for the email change so we don't overwrite the rest of the profile."
**Related:** PUT, HTTP method (verb), idempotency, REST
**Plain:** A web request that changes only part of a stored item, such as just your email address, without sending the whole record again.
**Simple:** Correcting one wrong word in a document with correction tape instead of retyping the whole page.

### query string (query parameters)
**Meaning:** The part of a URL after "?", made of key=value pairs separated by "&", used for filters, search terms, paging and tracking. Values must be percent-encoded, and query strings often appear in logs, so secrets don't belong there.
**Usage:** "Pass the page size as a query parameter: /items?limit=50&offset=100."
**Related:** URL, percent-encoding, HTTP parameter pollution, GET
**Plain:** The extra settings at the end of a web address, after the question mark, such as a search word or page number.
**Simple:** A coffee order with extras: "latte?size=large&milk=oat".

### Status: 204 No Content
**Meaning:** An HTTP success status meaning the request worked and there is deliberately no response body. It is common for DELETE, for updates that return nothing, and for CORS preflights.
**Usage:** "Return 204 on DELETE; the client doesn't need a body."
**Related:** HTTP status code, 200 OK, DELETE, OPTIONS method
**Plain:** A reply from a website meaning "done, and there's nothing to send back".
**Simple:** Asking someone to bin a letter and getting a nod instead of a written reply.

### Status: 422 Unprocessable Content (Unprocessable Entity)
**Meaning:** An HTTP client error status meaning the request is syntactically valid but semantically wrong, such as failing validation rules. Many APIs use it for field errors and 400 for malformed input.
**Usage:** "Return 422 with field errors when the end date is before the start date."
**Related:** 400 Bad Request, HTTP status code, input validation, REST
**Plain:** A reply from a website meaning "I understood your request, but the information in it doesn't make sense", like a form with an impossible date.
**Simple:** Handing in a neatly filled form where your birth date is next year.

### URL / URI (Uniform Resource Locator / Identifier)
**Meaning:** A URI is a string identifying a resource; a URL is a URI that also says how to reach it. Its parts are scheme, authority (host and port), path, query and fragment, as in https://example.com:443/a?b=1#c.
**Usage:** "The redirect URI has to match exactly, including the trailing slash."
**Related:** query string, percent-encoding, HTTP, DNS
**Plain:** A web address: the text that names something on the internet and says how to get to it.
**Simple:** A full postal address: country, city, street, house number, and "ring the second bell".

### AMQP (Advanced Message Queuing Protocol)
**Meaning:** An open wire protocol for message-oriented middleware that defines how clients publish to exchanges, how messages are routed to queues and how they are acknowledged. AMQP 0-9-1 is RabbitMQ's main protocol; AMQP 1.0 is a different, standardized version.
**Usage:** "The consumer speaks AMQP to RabbitMQ and acks each message only after the database write succeeds."
**Related:** message broker, message queue, MQTT (message queuing telemetry transport), publish-subscribe (pub/sub)
**Plain:** A standard set of rules for how programs send messages to a message-handling server and receive them later, so different systems can exchange work reliably.
**Simple:** A shared rulebook for a sorting office: how to drop letters off, which bin they go into and how to confirm pickup.

### curl (cURL, libcurl)
**Meaning:** A widely used command-line tool and library (libcurl) for transferring data with URLs over HTTP, HTTPS, FTP and many other protocols. Developers use it to test APIs, inspect headers and script downloads.
**Usage:** "Send me the curl command that reproduces the 401 so I can see exactly which headers you're sending."
**Related:** HTTP (Hypertext Transfer Protocol), Method: GET, Header: Authorization
**Plain:** A program you type commands into to fetch or send data to web addresses without a browser. Developers use it to test websites and online services.
**Simple:** Ordering from a restaurant by phone with a precise script instead of walking in and pointing at the menu.

### Header: Origin
**Meaning:** A request header that browsers send with cross-origin and POST requests, giving the scheme, host and port of the page that initiated it, without the path. Servers check it for CORS decisions and CSRF protection.
**Usage:** "The CORS check failed because the Origin header was the staging domain, which isn't on the allow list."
**Related:** CORS (Cross-Origin Resource Sharing), Access-Control-Allow-Origin (ACAO), Header: Referer
**Plain:** Information the browser attaches to a request saying which website the request is coming from, so the server can decide whether to allow it.
**Simple:** A visitor badge showing which company you come from, without saying which desk you sat at.

### Header: Referer
**Meaning:** A request header containing the URL of the page that led to the request, spelled with the historical misspelling. Browsers trim or omit it according to the Referrer-Policy, by default sending only the origin cross-site.
**Usage:** "Analytics shows no Referer for those visits because the partner site sets Referrer-Policy to no-referrer."
**Related:** Header: Origin, Referrer-Policy, HTTP (Hypertext Transfer Protocol)
**Plain:** Information a browser sends saying which web page you were on when you clicked a link or loaded something, so the site knows where you came from.
**Simple:** A shop asking "How did you hear about us?" and you naming the magazine that sent you.

### Header: Retry-After
**Meaning:** A response header telling the client how long to wait before retrying, as a number of seconds or an HTTP date. It is mostly sent with 429 Too Many Requests or 503 Service Unavailable so well-behaved clients back off for exactly that long.
**Usage:** "Honor Retry-After on 429s instead of retrying every 100 ms and getting the key throttled."
**Related:** 429 Too Many Requests, Status: 503 Service Unavailable, exponential backoff, Rate Limiting
**Plain:** A note from a busy server telling the program how long to wait before trying again.
**Simple:** A sign on a shop door saying "Back in 15 minutes."

### HPACK / QPACK (HTTP header compression)
**Meaning:** Header compression formats for HTTP/2 (HPACK) and HTTP/3 (QPACK) that replace repeated header fields with indexes into static and dynamic tables plus Huffman coding. QPACK adapts the scheme to QUIC's out-of-order streams.
**Usage:** "Big cookies hurt less over HTTP/2 because HPACK only sends them once per connection."
**Related:** HTTP/2, HTTP/3, QUIC
**Plain:** A way to shrink the labels attached to web requests by remembering ones already sent and referring to them by a short number.
**Simple:** Instead of rewriting your full address on every letter, you write "same as last time, number 3."

### HTTP/1.0
**Meaning:** The first widely deployed HTTP version with headers, status codes and methods beyond GET. By default it opens a new TCP connection for each request and has no required Host header, limits that HTTP/1.1 fixed.
**Usage:** "That old health checker still speaks HTTP/1.0, so it closes the connection after every probe."
**Related:** HTTP/1.1, Header: Host, Connection reuse / keep-alive
**Plain:** An early version of the rules web browsers and servers use to talk. It opened a fresh connection for every single item a page needed.
**Simple:** Hanging up and redialing the shop for every item on your shopping list.

### HTTP/2 multiplexing (stream multiplexing)
**Meaning:** HTTP/2 splits requests and responses into frames tagged with stream IDs and interleaves them on one TCP connection, so many requests run concurrently without opening extra connections or waiting in line. TCP-level packet loss can still stall all streams.
**Usage:** "With HTTP/2 multiplexing, the hundred small asset requests share one connection instead of six."
**Related:** HTTP/2, head-of-line blocking (HOL blocking), HTTP/3, Stream
**Plain:** Many web requests travel over the same single connection at once, chopped into pieces that are labeled and put back together at the other end.
**Simple:** Several conversations sharing one phone line, each sentence tagged with whose conversation it belongs to.

### HTTP/2 server push
**Meaning:** An HTTP/2 feature letting a server send resources the client has not requested yet, such as CSS for a page. It often wasted bandwidth on cached files and browsers have removed support; 103 Early Hints replaced it.
**Usage:** "Drop the server push config: Chrome ignores it now, so use 103 Early Hints for the critical CSS."
**Related:** HTTP/2, Early hints (103 Early Hints), HPACK / QPACK (HTTP header compression)
**Plain:** A feature that let a web server send files to the browser before it asked for them, guessing what it would need. Browsers stopped supporting it.
**Simple:** A waiter bringing bread before you order it, even when you already have some on the table.

### L4 vs L7 load balancing
**Meaning:** An L4 load balancer routes connections using transport-level information such as IP addresses and ports, without reading the content. An L7 load balancer understands the application protocol, such as HTTP, and can route by path, header or cookie.
**Usage:** "We need an L7 load balancer here so /api and /static can go to different backends."
**Related:** load balancing, Reverse Proxy, TLS termination (SSL offloading)
**Plain:** Some traffic distributors only look at where a connection is going, like an address. Others open it and read the request to decide where it should go.
**Simple:** A mail sorter routing by postcode only, versus one who reads each letter to pick the right department.

### Status: 100 Continue / 101 Switching Protocols
**Meaning:** Informational HTTP responses. 100 Continue tells a client that sent Expect: 100-continue to go ahead and send the request body; 101 Switching Protocols confirms an Upgrade, such as switching the connection to WebSocket.
**Usage:** "The handshake returns 101 Switching Protocols, so the WebSocket upgrade itself is fine."
**Related:** Upgrade, WebSocket, Status code
**Plain:** Short interim replies from a web server: one says "go ahead and send the rest," the other says "OK, we'll now talk in a different way."
**Simple:** Before you read out a long order, the waiter nods "go on"; or agrees to switch to your language.

### Status: 206 Partial Content
**Meaning:** HTTP success response returned when a server honors a Range request and sends only the requested bytes, described by a Content-Range header. It enables resumable downloads and media seeking.
**Usage:** "The CDN answers 206 Partial Content, so video seeking works without downloading the whole file."
**Related:** range requests (HTTP byte range), Status: 200 OK, resumable download
**Plain:** A web server reply meaning "here is just the part of the file you asked for," not the whole thing.
**Simple:** Asking a library to photocopy only chapter five and getting just those pages back.

### Status: 307 Temporary Redirect / 308 Permanent Redirect
**Meaning:** HTTP redirect responses that, unlike 302 and 301, require the client to repeat the request with the same method and body at the new URL. 307 is temporary; 308 is permanent and cacheable.
**Usage:** "Use 308 for the API move so POST requests aren't silently turned into GETs."
**Related:** Status: 301 Moved Permanently, Status: 302 Found, Header: Location
**Plain:** Web server replies saying "send this exact same request to another address instead," either just for now or from now on.
**Simple:** A clerk says "take this same form to the next window" rather than asking you to fill in a new one.

### Status: 410 Gone
**Meaning:** HTTP error response meaning the resource existed but has been intentionally and permanently removed, with no forwarding address. Unlike 404, it tells clients and search engines to stop asking.
**Usage:** "Return 410 Gone for the retired v1 endpoints so crawlers drop them from the index."
**Related:** Status: 404 Not Found, Status: 301 Moved Permanently, deprecation (API deprecation)
**Plain:** A web server reply saying the page used to exist but was deliberately removed for good and is not coming back.
**Simple:** A shop sign saying "Permanently closed," not just "We can't find that."

### Status: 431 Request Header Fields Too Large
**Meaning:** HTTP error response returned when the request's headers, often oversized cookies or tokens, exceed the server's limit, either in total or for a single field. The client must shrink the headers before retrying.
**Usage:** "Users hit 431 after the auth cookie grew past 8 KB, so we moved the claims server-side."
**Related:** Header: Cookie, Status: 400 Bad Request, JWT (JSON Web Token)
**Plain:** A web server reply saying the extra information attached to the request, such as saved login data, is too big to accept.
**Simple:** A post office refusing your envelope because the address label covers half the front.

### sticky sessions (session affinity)
**Meaning:** A load-balancer setting that sends all requests from one client to the same backend, usually via a cookie or source IP hash, so in-memory session state stays valid. It complicates scaling and failover.
**Usage:** "The cart breaks when sticky sessions are off, so move session state to Redis."
**Related:** load balancing, stateless vs stateful service, L4 vs L7 load balancing
**Plain:** A setting that makes sure a visitor keeps talking to the same server each time, because that server remembers things about them.
**Simple:** Always going to the same bank teller because only they have your paperwork on their desk.

### TLS termination (SSL offloading)
**Meaning:** Decrypting TLS traffic at a load balancer or reverse proxy instead of at each backend, which then receives plain or re-encrypted traffic. It centralizes certificates and lets the proxy inspect and route HTTP.
**Usage:** "TLS termination happens at the ingress, so the pods only ever see plain HTTP on port 8080."
**Related:** Reverse Proxy, TLS Handshake, L4 vs L7 load balancing
**Plain:** The secure, scrambled connection from a visitor is unlocked at the front door server, which then passes the request inside to the other servers.
**Simple:** A mailroom opens sealed envelopes on arrival and passes the letters to staff in internal folders.

### virtual host (vhost, name-based hosting)
**Meaning:** A web server configuration that serves several websites from one IP address by choosing the site from the request's Host header, or from SNI during the TLS handshake.
**Usage:** "Add a virtual host for the new subdomain; it shares the same IP as the main site."
**Related:** Header: Host, SNI (Server Name Indication), Reverse Proxy
**Plain:** One web server hosting many different websites at the same address, telling them apart by the website name the visitor asked for.
**Simple:** One building with many company names on the doorbell panel; the receptionist routes you by the name you give.

### Status: 303 See Other
**Meaning:** A redirect telling the client to fetch another URL with GET, whatever method it used before. It is the clean answer to a form submission, since reloading the result page does not send the form again.
**Usage:** "Return 303 after the POST so refreshing the confirmation page can't place a second order."
**Related:** Status: 302 Found, Method: POST, Status: 307 Temporary Redirect / 308 Permanent Redirect
**Plain:** After you submit something, the server sends you to a separate result page. Reloading that page does not submit again.
**Simple:** You drop your form in the box and are sent to another counter to collect the receipt.

### Status: 408 Request Timeout
**Meaning:** The server's response when the client took too long to send its complete request. The fault lies on the slow client side, whereas 504 means that a proxy waited too long for a backend.
**Usage:** "The 408s come from phones on poor connections that stall halfway through the upload."
**Related:** Status: 504 Gateway Timeout, Slow POST, timeout, Header: Connection
**Plain:** The server gave up waiting because your request did not arrive completely in time.
**Simple:** The clerk closes the window because you are still rummaging for your documents.

### Status: 412 Precondition Failed
**Meaning:** The response when a condition in the request headers, such as If-Match with an ETag, is not met. APIs use it for optimistic locking, so that a client cannot overwrite a version it has not seen.
**Usage:** "Send If-Match with the ETag, and treat a 412 as someone else edited the document first."
**Related:** Header: ETag, optimistic locking, Status: 409 Conflict, Header: If-None-Match
**Plain:** The change is rejected because the item was altered in the meantime.
**Simple:** "Repaint it only if it is still blue," but somebody has already painted it green.

### Status: 413 Content Too Large (Payload Too Large)
**Meaning:** The response when a request body exceeds the size a server accepts. The limit often sits in a proxy in front of the application, so the application log shows nothing.
**Usage:** "Uploads over a megabyte return 413 from nginx, raise the body limit there, not in the app."
**Related:** Reverse Proxy, Nginx, Header: Content-Length, multipart upload
**Plain:** The file or message you sent is bigger than the server allows.
**Simple:** The parcel does not fit through the letterbox, so it never reaches the person inside.

### Status: 421 Misdirected Request
**Meaning:** The response when a request arrives on a connection to a server that cannot answer for that host. It mostly appears when HTTP/2 clients reuse one connection for several hostnames covered by the same certificate.
**Usage:** "The wildcard certificate made the browser coalesce connections, so the second host answered with 421."
**Related:** HTTP/2, Header: Host, wildcard certificate, SNI
**Plain:** The request landed at a server that is not responsible for this site. The browser should try again over a new connection.
**Simple:** Asking at the right building but the wrong company's reception desk.

### Status: 451 Unavailable For Legal Reasons
**Meaning:** The response when a server withholds a resource because of a legal demand, such as a court order or a regional block. The number refers to the novel Fahrenheit 451.
**Usage:** "Return 451 for the blocked countries, a 404 would hide that this is a legal block."
**Related:** Status: 403 Forbidden, Status: 404 Not Found, GeoDNS
**Plain:** The page exists but may not be shown to you for legal reasons.
**Simple:** A library book still in the catalogue, with a note saying a judge had it removed.

### Status: 418 I'm a teapot
**Meaning:** A joke status code from an April Fools' specification for controlling coffee pots over HTTP. It has no real meaning, though some sites return it to bots and many libraries include it.
**Usage:** "The scraper gets a 418, so the site has clearly flagged us as a bot."
**Related:** HTTP, Status: 403 Forbidden, 429 Too Many Requests
**Plain:** A joke answer from the early web in which a server claims to be a teapot.
**Simple:** Asking a teapot for an espresso and being politely told what it is.

### Header: Content-Disposition
**Meaning:** A response header telling the browser whether to display content in the page or download it as an attachment, optionally with a suggested file name. In multipart forms it also names each field.
**Usage:** "Set Content-Disposition to attachment, otherwise user-uploaded HTML opens right on our domain."
**Related:** Header: Content-Type, Media Type, multipart upload, cross-site scripting
**Plain:** It tells the browser whether to open a file or save it, and under which name.
**Simple:** The note on a dish saying "eat here" or "wrap to take away".

### Header: Alt-Svc (alternative service)
**Meaning:** A response header with which a server announces that the same site is also reachable by another protocol, host or port. Browsers use it to discover HTTP/3, so the very first visit may still run over HTTP/2.
**Usage:** "HTTP/3 only kicks in on the second load because the browser has to see Alt-Svc first."
**Related:** HTTP/3, QUIC, HTTPS and SVCB records, ALPN
**Plain:** The server mentions that it can also be reached by a faster route, which the browser then uses next time.
**Simple:** A shop assistant mentioning the side entrance, so you skip the queue on your next visit.

### hop-by-hop header (end-to-end header)
**Meaning:** An HTTP/1.1 header meant only for the next connection, such as Connection or Transfer-Encoding, which proxies must not forward. Disagreement between proxy and backend over these headers is a known source of request smuggling.
**Usage:** "Our proxy forwarded the Upgrade header blindly, although it is a hop-by-hop header."
**Related:** Reverse Proxy, Upgrade, Chunked Transfer Encoding, request smuggling
**Plain:** Some instructions are only for the next station on the way and must be removed there.
**Simple:** A sticky note for the courier that should come off before the parcel reaches the customer.

### PROXY protocol
**Meaning:** A small header that a load balancer puts at the start of a TCP connection to tell the backend the original client address. Both sides must enable it, since a backend that does not expect it sees garbage, and one that trusts anyone can be fed false addresses.
**Usage:** "The backend logs only showed the balancer's IP until we turned on PROXY protocol."
**Related:** L4 vs L7 load balancing, Header: X-Forwarded-For, HAProxy, Reverse Proxy
**Plain:** The distributor in front tells the server who is really calling. Otherwise every visitor seems to come from the distributor.
**Simple:** The secretary says "it's your sister on line two" before putting the call through.

### load balancing algorithm (round robin, least connections)
**Meaning:** The rule by which a load balancer picks a backend for each request or connection, such as round robin, least connections, hashing or picking the better of two random choices. Round robin suits uniform work, and least connections copes better with requests of uneven length.
**Usage:** "Switch to least connections, because round robin keeps feeding the node stuck on a slow report."
**Related:** L4 vs L7 load balancing, sticky sessions, consistent hashing, target group
**Plain:** The method for deciding which server gets the next request.
**Simple:** Joining the shortest queue at the supermarket versus being sent to the tills strictly in turn.

### direct server return (DSR)
**Meaning:** A load balancing setup in which requests pass through the balancer but servers answer clients directly. The balancer handles only the small inbound part, which suits downloads and video, at the price of trickier network configuration and no response inspection.
**Usage:** "With direct server return the balancer pushes one gigabit in while the servers send forty out."
**Related:** L4 vs L7 load balancing, asymmetric routing, Anycast, loopback
**Plain:** Requests go through a distributor, but the servers send their large replies straight to the visitor.
**Simple:** You order at the counter, and the kitchen brings the food directly to your table.

### HAProxy, Traefik and Caddy (reverse proxies)
**Meaning:** Popular open-source alternatives to nginx for routing and balancing web traffic. HAProxy is known for high-performance balancing, Traefik discovers services from containers automatically, and Caddy obtains TLS certificates by default.
**Usage:** "For three containers on one box I'd take Caddy, the certificates just take care of themselves."
**Related:** Reverse Proxy, Nginx, Ingress controller, Let's Encrypt / ACME
**Plain:** Programs that receive visitors for one or more websites and pass them to the right server.
**Simple:** Different doormen: one is fast with crowds, one learns new tenants himself, one brings his own ID checks.

### MASQUE (CONNECT-UDP, HTTP/3 proxying)
**Meaning:** A set of IETF standards for tunnelling UDP and IP traffic through an HTTP proxy, usually over HTTP/3. Privacy relays and VPN products use it because the tunnel resembles ordinary web traffic.
**Usage:** "The new client uses MASQUE, so it gets through hotel Wi-Fi that blocks our old VPN port."
**Related:** CONNECT Tunneling, HTTP/3, QUIC, VPN
**Plain:** A way to carry any kind of internet traffic inside a normal-looking web connection.
**Simple:** Sending your mail inside the supermarket's own delivery van, which every gate already lets through.

### SMTP (Simple Mail Transfer Protocol)
**Meaning:** The protocol for sending email between servers and from clients to their provider. Port 25 is used between servers and 465 or 587 for authenticated submission. Many clouds block outbound port 25 to limit spam.
**Usage:** "Mail times out from the new VM because the cloud blocks outbound SMTP on port 25."
**Related:** IMAP and POP3, SPF / DKIM / DMARC, MX Record, MTA-STS
**Plain:** The language mail servers use to pass emails on to one another.
**Simple:** The network of vans between post offices, while the mailbox at your door is another matter.

### IMAP and POP3 (mail retrieval protocols)
**Meaning:** Protocols for reading mail from a server. IMAP keeps messages on the server and syncs folders and read state across devices, while POP3 traditionally downloads messages to one device and deletes them from the server.
**Usage:** "Her phone shows an empty inbox because the old desktop still pulls everything over POP3."
**Related:** SMTP, email client, MX Record, TLS
**Plain:** Two ways to fetch your emails. One keeps everything in sync on all devices, the other moves mail to a single device.
**Simple:** IMAP is reading at the library, POP3 is taking the only copy home.

### FTP and SFTP (file transfer protocols, FTPS)
**Meaning:** FTP is an old file transfer protocol that sends passwords and data unencrypted over separate control and data connections, and FTPS adds TLS to it. SFTP is a different protocol that runs over SSH on a single connection.
**Usage:** "The partner says FTP but gave us port 22 and a key, so they mean SFTP."
**Related:** SSH, rsync, TLS, Telnet
**Plain:** Ways to copy files to and from a server. The old one is unprotected, the newer one runs through a secure connection.
**Simple:** FTP is a postcard anyone can read along the way, SFTP is a locked briefcase.

### Telnet
**Meaning:** An old protocol for remote text terminals that sends everything, including passwords, unencrypted on port 23. SSH replaced it for logins, but the client is still handy for checking whether a TCP port answers.
**Usage:** "Just telnet to port 5432 to see whether the firewall lets us through at all."
**Related:** SSH, netcat, TCP, well-known ports
**Plain:** An early way to control another computer by text, without any protection against listening in.
**Simple:** Shouting instructions across a crowded square instead of speaking on a private line.

### RDP (Remote Desktop Protocol)
**Meaning:** Microsoft's protocol for viewing and controlling a Windows desktop over the network, by default on port 3389. Exposing that port to the internet is a common way in for ransomware, so it belongs behind a VPN or gateway.
**Usage:** "Close RDP to the internet today and put it behind the VPN, the login log is full of guesses."
**Related:** VPN, VDI, Bastion host, brute-force attack
**Plain:** It shows you the screen of a distant Windows computer and lets you use it as if you sat there.
**Simple:** Operating a crane from a cabin on the other side of the harbour.

### LDAP (Lightweight Directory Access Protocol, Active Directory)
**Meaning:** A protocol for querying and changing directory services that hold users, groups and devices in a tree. Microsoft's Active Directory is the best-known server. Plain LDAP on port 389 is unencrypted unless TLS is started, and LDAPS uses 636.
**Usage:** "Sync the group membership from LDAP nightly instead of maintaining a second user list."
**Related:** single sign-on, Kerberos, RADIUS and TACACS+, LDAP injection
**Plain:** The way programs look up people and groups in a company's central directory.
**Simple:** A staff phone book organised by site, department and team that every door system can consult.

### HTTP request
**Meaning:** A message from a client to a server made of a method such as GET or POST, a target path, headers and an optional body. In HTTP/1.1 it is readable text, while HTTP/2 and HTTP/3 send it as binary frames.
**Usage:** "Capture the HTTP request and see which Host header the proxy actually forwards."
**Related:** HTTP response, HTTP header, request body, HTTP method
**Plain:** The message your browser or app sends to ask a server for something.
**Simple:** An order slip: what you want done, which item, and some notes for the kitchen.

### HTTP response
**Meaning:** The server's answer to a request, consisting of a status code, headers and usually a body such as HTML, JSON or a file. Proxies in between may add headers or produce the response themselves.
**Usage:** "That response didn't come from our app, the server header says it's the load balancer."
**Related:** HTTP request, HTTP status code, HTTP header, caching proxy
**Plain:** What the server sends back: whether it worked, some details, and the content.
**Simple:** A parcel returned with a slip saying "done" or "not found", plus the item if there is one.

### request body
**Meaning:** The part of an HTTP message after the headers that carries data to the server, such as form fields, JSON or a file. Its length or framing must be declared, and servers and proxies often limit its size.
**Usage:** "The upload gets a 413 because the proxy caps the request body size."
**Related:** HTTP request, Content-Type, Content-Length, Transfer-Encoding
**Plain:** The actual content you send to a server, such as what you typed into a form or the photo you upload.
**Simple:** The contents of a package, while the label outside only says where it goes and what is inside.

### HTTP header
**Meaning:** A name and value field in a request or response that carries information about it, such as host, content type, caching rules or credentials. Names ignore letter case, and proxies can add, change or remove headers.
**Usage:** "Check whether the CDN strips that HTTP header before it reaches the origin."
**Related:** HTTP request, HTTP response, Cache-Control, reverse proxy
**Plain:** Extra notes attached to a web message, saying things like what kind of content it is.
**Simple:** The stickers on a parcel: "fragile", "from this sender", "keep cool".

### HTTP status code
**Meaning:** A three-digit number in every HTTP response that states the result, grouped by its first digit. It tells clients, proxies and monitoring whether to use the content, follow elsewhere, fix the request or treat the server as failing.
**Usage:** "Return a proper status code, a 200 with an error message inside fools our health checks."
**Related:** HTTP response, 404 Not Found, 502 Bad Gateway, redirect
**Plain:** A number the server sends to say how your request went.
**Simple:** The light at a checkout: green for paid, red for a problem, with the number telling which problem.

### 1xx, 2xx, 3xx, 4xx and 5xx (status code classes)
**Meaning:** The five groups of HTTP status codes: 1xx interim information, 2xx success, 3xx further action such as a redirect, 4xx a problem with the request, and 5xx a failure on the server side.
**Usage:** "Alert on the share of 5xx, not 4xx, most of those are clients sending junk."
**Related:** HTTP status code, redirect, error rate, monitoring
**Plain:** The first digit of a web result number tells the kind of outcome before you look up the details.
**Simple:** Folders for answered mail: "still working", "done", "go elsewhere", "you made a mistake" and "we made a mistake".

### safe and idempotent methods
**Meaning:** Safe HTTP methods such as GET and HEAD should not change anything on the server. Idempotent ones, which include safe methods, PUT and DELETE, have the same intended effect when repeated. Proxies and clients use this to decide what may be retried.
**Usage:** "The proxy won't retry that POST on another backend, POST isn't idempotent."
**Related:** HTTP method, retry, idempotency key, caching proxy
**Plain:** Some requests only look, and some can be sent twice without doing the thing twice.
**Simple:** Reading a notice changes nothing. Pressing an elevator button twice still calls one elevator, but ordering a pizza twice brings two.

### redirect (HTTP redirect)
**Meaning:** A 3xx response with a Location header telling the client to request another URL. 301 and 308 mark a permanent move, 302 and 307 a temporary one, and 307 and 308 keep the original method.
**Usage:** "The load balancer redirects port 80 to HTTPS with a 301."
**Related:** Location header, 301 Moved Permanently, redirect loop, HSTS
**Plain:** The server says "not here, go to this address instead", and the browser goes there automatically.
**Simple:** A sign on a shop door: "We moved two doors down."

### redirect loop (ERR_TOO_MANY_REDIRECTS)
**Meaning:** A chain of redirects that leads back to where it started, so the browser gives up. A common cause is a proxy that talks plain HTTP to a server which redirects every HTTP request to HTTPS.
**Usage:** "ERR_TOO_MANY_REDIRECTS since we added the CDN, the origin doesn't know the client already uses HTTPS."
**Related:** redirect, X-Forwarded-Proto, TLS termination, CDN
**Plain:** The pages keep sending you to each other, so none of them ever opens.
**Simple:** One office counter sends you to another, which sends you straight back.

### URL path and fragment
**Meaning:** The path is the part of a URL after the host that the server uses to select a resource. The fragment, after the # sign, stays in the browser and is not sent in the HTTP request.
**Usage:** "The server log never shows the fragment, so route that page on the path instead."
**Related:** URL, query string, client-side routing, HTTP request
**Plain:** In a web address, one part tells the server what you want, and the part after # only tells your browser where to look.
**Simple:** You ask the librarian for a book by title. Which page you then flip to is your own business.

### percent-encoding (URL encoding)
**Meaning:** Writing characters that are reserved or not allowed in a URL as a percent sign followed by two hexadecimal digits per byte, so a space becomes %20. Encoding twice or decoding inconsistently between proxy and server causes bugs.
**Usage:** "The slash in the file name has to be percent-encoded or the proxy treats it as a path."
**Related:** URL, query string, UTF-8, form encoding
**Plain:** Special characters in web addresses are written as codes so they are not misread.
**Simple:** Spelling out "dot" and "dash" when reading an address over the phone so nobody confuses them.

### Header: Cache-Control
**Meaning:** The HTTP header that says who may store a response and for how long. Common directives are max-age, s-maxage for shared caches, no-store to forbid storing, and no-cache to require checking with the server before reuse.
**Usage:** "Set Cache-Control to private on anything personal so the CDN doesn't share it."
**Related:** ETag, CDN, caching proxy, Vary header
**Plain:** A note on a web answer saying whether copies may be kept and for how long.
**Simple:** The label on food: eat within a day, keep for a week, or do not store at all.

### Header: Vary
**Meaning:** A response header listing request headers that influenced the content, such as Accept-Encoding. A cache must keep separate copies for different values of them. Listing something highly variable like User-Agent ruins the hit rate.
**Usage:** "Add Vary: Origin, otherwise the cache hands one site's CORS answer to another."
**Related:** Cache-Control, CDN, cache key, content negotiation
**Plain:** It tells middle servers that the answer differs depending on what the visitor asked for.
**Simple:** A baker labels cakes by allergy version, so nobody gets another customer's variant from the shelf.

### Header: Connection
**Meaning:** An HTTP/1.1 header controlling the current hop's connection, for example close to end it after the response, or upgrade to switch protocols. It is not forwarded end to end, and HTTP/2 and HTTP/3 do not allow it.
**Usage:** "The backend sends Connection: close, so the proxy opens a new TCP connection every time."
**Related:** HTTP keep-alive, Upgrade header, hop-by-hop header, persistent connection
**Plain:** A note saying whether to hang up after this answer or stay on the line.
**Simple:** Ending a phone call with "that's all" or "stay on, I have another question".

### Header: Expires and Age
**Meaning:** Expires gives the date after which a cached response counts as stale, and is overridden by Cache-Control max-age. Age is added by caches and shows how many seconds the response has spent since the origin produced or validated it.
**Usage:** "The Age header says 3000, so this came from the CDN and not from our server."
**Related:** Cache-Control, CDN, caching proxy, cache revalidation
**Plain:** One note says until when a copy is good, the other how long it has already been sitting around.
**Simple:** A best-before date on a carton, and a sticker saying how many days it has been on the shelf.

### Header: Content-Encoding
**Meaning:** The header naming the compression applied to a body, such as gzip, br or zstd, which the recipient must undo to get the content. The client announces what it accepts with Accept-Encoding.
**Usage:** "The response has no Content-Encoding, the proxy isn't compressing JSON."
**Related:** Accept-Encoding, gzip, Brotli, Content-Type
**Plain:** It says how the content was squeezed to make it smaller, so the receiver can unpack it.
**Simple:** A label on a vacuum-packed blanket telling you to open the valve before use.

### Header: Transfer-Encoding
**Meaning:** An HTTP/1.1 header describing how the body is framed for this hop, almost always chunked, which sends it in sized pieces when the total length is unknown. HTTP/2 and HTTP/3 use their own framing instead.
**Usage:** "The server streams the report with Transfer-Encoding: chunked, so there's no Content-Length."
**Related:** chunked transfer, Content-Length, Content-Encoding, request smuggling
**Plain:** It says the content arrives in portions, because the sender doesn't know the full size yet.
**Simple:** A kitchen brings dishes out one by one and announces when the meal is over.

### Header: Range
**Meaning:** A request header asking for only certain bytes of a resource. A server that supports it answers with 206 Partial Content. It enables resumed downloads, video seeking and parallel fetching.
**Usage:** "The player sends a Range header to jump ahead, make sure the proxy passes it through."
**Related:** 206 Partial Content, Accept-Ranges, resumable download, CDN
**Plain:** The browser asks for just one slice of a file instead of all of it.
**Simple:** Asking a library for a copy of pages 40 to 60 only.

### Header: Server and Via
**Meaning:** Server names the software that produced a response. Via lists the proxies or gateways a message passed through. Both help with debugging, and detailed version numbers in Server are often hidden to reveal less to attackers.
**Usage:** "The Via header shows two proxies, I only expected one."
**Related:** reverse proxy, HTTP response, banner grabbing, CDN
**Plain:** One says which program answered, the other which middlemen handled the message.
**Simple:** A parcel showing the sender's name and the stamps of each depot it passed.

### Header: X-Real-IP
**Meaning:** A non-standard request header in which a reverse proxy, often Nginx, passes the single client address to the backend. The backend should trust it only when it comes from its own proxy, because clients can send any value.
**Usage:** "All our logs show the proxy's address, set X-Real-IP and read it in the app."
**Related:** X-Forwarded-For, reverse proxy, PROXY protocol, rate limiting
**Plain:** A note from the middle server saying who the visitor really was.
**Simple:** A receptionist writes the caller's name on the message, since the call reaches you from the front desk's line.

### Header: Content-Security-Policy
**Meaning:** A response header that tells the browser which sources may load scripts, styles, images, frames and connections for a page. It limits the damage of injected code. A report-only variant logs violations without blocking.
**Usage:** "The new analytics script is blocked by Content-Security-Policy, add its domain."
**Related:** cross-site scripting, nonce, HTTP response, security headers
**Plain:** A website's list of places your browser is allowed to fetch things from for that page.
**Simple:** A venue's list of approved suppliers: deliveries from anyone else are turned away at the door.

### Header: Access-Control-Allow-Origin
**Meaning:** A response header naming which other origin may read the response from browser scripts. It takes one origin or *, and the wildcard is not allowed for requests with credentials. It does not protect the server from other clients.
**Usage:** "Add Access-Control-Allow-Origin for the front-end's domain, not a blanket star."
**Related:** CORS, same-origin policy, preflight request, Vary header
**Plain:** The server's permission slip saying which other website may read its answer in your browser.
**Simple:** A file carries a note saying which neighbor may read it, and the messenger checks that note before handing it over.

### Header: WWW-Authenticate
**Meaning:** A response header, sent with 401 Unauthorized, that tells the client which authentication scheme to use, such as Basic or Bearer, and may include details such as a realm or an error reason.
**Usage:** "Look at WWW-Authenticate, it says the token is expired."
**Related:** 401 Unauthorized, Authorization header, Bearer token, Basic authentication
**Plain:** The server's hint about how you are expected to log in.
**Simple:** A sign at a locked door: "Show your member card here."

### Header: X-Request-ID (traceparent)
**Meaning:** An identifier carried with a request and written to logs at every hop, so one call can be followed across proxies and services. X-Request-ID is a common convention, while traceparent is the W3C Trace Context standard.
**Usage:** "Send me the X-Request-ID from the error and I'll find it in all the logs."
**Related:** distributed tracing, correlation ID, W3C Trace Context, reverse proxy
**Plain:** A tracking number for one web request as it passes through many computers.
**Simple:** A parcel's tracking code, scanned at every station so you can see where it got stuck.

### Method: TRACE
**Meaning:** An HTTP method that asks the server to echo back the request it received, useful for seeing what proxies changed. It is usually disabled, because echoed headers can expose sensitive data.
**Usage:** "The scan flags TRACE as enabled, turn it off in the web server."
**Related:** HTTP method, Max-Forwards, reverse proxy, security hardening
**Plain:** A test request that makes the server repeat what it heard. It is normally switched off for safety.
**Simple:** Asking someone to read your message back so you can check what arrived.

### Basic authentication (HTTP Basic Auth)
**Meaning:** An HTTP login scheme where the client sends the user name and password, Base64-encoded, in the Authorization header on each request. Base64 is not encryption, so it is only acceptable over HTTPS.
**Usage:** "The staging site is behind Basic Auth just to keep crawlers out."
**Related:** Authorization header, WWW-Authenticate, HTTPS, Bearer token
**Plain:** The simplest web login: your name and password travel along with every request.
**Simple:** Saying your name and password at the counter every single time you order.

### Bearer token
**Meaning:** A credential sent in the Authorization header that grants access to whoever holds it, with no further proof of identity. It must travel over TLS, stay out of logs and URLs, and usually expires after a while.
**Usage:** "Don't paste the Bearer token into the ticket, anyone can use it until it expires."
**Related:** Authorization header, OAuth, JWT, token expiry
**Plain:** A digital pass: whoever carries it gets in, so it must be guarded.
**Simple:** A cinema ticket. The usher lets in whoever holds it and doesn't ask who bought it.

### API key
**Meaning:** A long fixed secret that a program sends, often in a header, so a gateway or service can identify the caller and apply access rules and rate limits. It stays valid until revoked, so rotate it and keep it out of URLs.
**Usage:** "The gateway counts requests per API key, so give each integration its own."
**Related:** API gateway, rate limiting, Bearer token, key rotation
**Plain:** A secret code that tells a service which program is calling. API means application programming interface.
**Simple:** A key fob for a shared garage: the system knows which fob entered and can switch it off.

### CORS (cross-origin resource sharing)
**Meaning:** The browser mechanism that lets a page read responses from another origin only if that server permits it with response headers. For some requests the browser first sends an OPTIONS preflight. Tools such as curl are not restricted by it.
**Usage:** "It works in curl but not in the browser, so it's CORS, check the preflight response."
**Related:** same-origin policy, preflight request, Access-Control-Allow-Origin, OPTIONS
**Plain:** Browser rules about when one website's page may read data from a different website.
**Simple:** A school only lets another school's student into the library if the library has that school on its list.

### gzip, Brotli and Zstandard (HTTP compression)
**Meaning:** Compression formats used to shrink HTTP bodies. gzip works almost everywhere, Brotli usually packs web text smaller, and Zstandard offers fast compression with good ratios. Client and server agree through Accept-Encoding. Already compressed files gain little.
**Usage:** "Serve Brotli for the static assets and keep gzip as the fallback."
**Related:** Content-Encoding, Accept-Encoding, CDN, page weight
**Plain:** Ways of squeezing web content so it downloads faster.
**Simple:** Three ways of folding clothes into a suitcase. Each saves space, some tighter and some quicker.

### TTFB (time to first byte)
**Meaning:** The time from starting a request, or navigating to a page, until the first byte of the response arrives. Depending on the tool it includes redirects, DNS, TCP and TLS setup as well as server processing.
**Usage:** "TTFB is high only from far away, so it's the round trips, not the database."
**Related:** round-trip time, waterfall, CDN, latency
**Plain:** How long you wait before the server starts answering.
**Simple:** The wait between ordering and the first plate reaching your table, however long the whole meal takes.

### waterfall (network waterfall)
**Meaning:** A chart that draws each request of a page as a bar on a timeline, split into phases such as DNS, connecting, waiting and downloading. It shows which requests block others and where time goes.
**Usage:** "The waterfall shows the fonts only start after the CSS arrives."
**Related:** TTFB, Network tab, HAR file, critical request chain
**Plain:** A picture of what loaded when, so you can see what slowed a page down.
**Simple:** A building schedule with one bar per job, showing who had to wait for whom.

### Network tab (browser DevTools)
**Meaning:** The developer tools panel that lists every request a page makes, with status, headers, size, protocol and timing. It helps find failing calls, CORS errors, caching behavior and slow connections as the browser sees them.
**Usage:** "Open the Network tab, disable cache, reload and tell me which call is red."
**Related:** waterfall, HAR file, HTTP status code, DevTools
**Plain:** A built-in browser window showing everything a page asks the internet for.
**Simple:** An itemized phone bill for one web page: every call, who answered and how long it took.

### HAR file
**Meaning:** HTTP Archive, a JSON file recording a browser session's requests, responses, headers and timings for later analysis. It can contain cookies, tokens and personal data, so sanitize it before sharing.
**Usage:** "Send support a HAR file, but strip the session cookies first."
**Related:** Network tab, waterfall, session cookie, Bearer token
**Plain:** A saved diary of what your browser sent and received, which may include secrets.
**Simple:** A recording of all your calls that may also capture the PIN you read out.

### persistent connection (HTTP keep-alive)
**Meaning:** Reusing one TCP connection for several HTTP requests instead of opening a new one each time. It saves handshakes and lets the congestion window grow. It is the default in HTTP/1.1, with idle timeouts on both sides.
**Usage:** "The occasional 502 comes from the backend closing idle connections before the proxy does."
**Related:** connection pooling, HTTP/2, idle timeout, TCP handshake
**Plain:** The line stays open after one answer, so the next question is faster.
**Simple:** Asking several questions in one phone call instead of redialing for each.

### connection limit per host
**Meaning:** The cap browsers put on parallel HTTP/1.1 connections to one host, commonly six. Further requests queue until a connection is free. HTTP/2 and HTTP/3 multiplex many requests over one connection, so the cap matters much less.
**Usage:** "The requests sit in queue because long polling is eating the connection limit per host."
**Related:** HTTP/2, domain sharding, persistent connection, head-of-line blocking
**Plain:** A browser talks to one website through only a few lines at once, so other requests wait.
**Simple:** A shop with six tills: the seventh customer waits until one is free.

### domain sharding
**Meaning:** An HTTP/1.1 era technique of serving files from several host names so the browser opens more parallel connections. With HTTP/2 and HTTP/3 it usually hurts, because it adds DNS lookups and handshakes and splits multiplexing.
**Usage:** "Remove the domain sharding, on HTTP/2 it only costs us extra TLS handshakes."
**Related:** connection limit per host, HTTP/2, multiplexing, CDN
**Plain:** An old trick of spreading a website's files over several addresses to download more at once.
**Simple:** Joining three queues by sending friends to each, which made sense only when each till served one item.

### h2c (HTTP/2 cleartext)
**Meaning:** HTTP/2 over plain TCP without TLS. Browsers do not support it, so it is used mainly between proxies and backends or between services on trusted networks, for example for gRPC.
**Usage:** "The load balancer terminates TLS and speaks h2c to the gRPC service."
**Related:** HTTP/2, gRPC, TLS termination, ALPN
**Plain:** The newer web protocol used without encryption, mostly inside a company's own server room.
**Simple:** Colleagues pass open folders across a locked office that would go in sealed envelopes outside.

### HTTP/2 GOAWAY
**Meaning:** An HTTP/2 frame announcing that a connection is shutting down. It names the last stream the sender may process, so the client can safely retry later requests on a new connection. It carries an error code.
**Usage:** "During the deploy, each server sends GOAWAY and drains instead of cutting clients off."
**Related:** RST_STREAM, graceful shutdown, connection draining, HTTP/2 multiplexing
**Plain:** A polite notice: "I'm closing soon, send new requests over a fresh connection."
**Simple:** "Last orders" at a café: those already served finish, new orders go elsewhere.

### RST_STREAM
**Meaning:** An HTTP/2 frame that ends a single stream at once, for example when the client cancels a download or a server rejects a request. The connection and its other streams continue.
**Usage:** "The browser sends RST_STREAM when the user navigates away, so stop the backend work."
**Related:** HTTP/2 multiplexing, HTTP/2 GOAWAY, TCP reset, request cancellation
**Plain:** It cancels one request while everything else on the connection carries on.
**Simple:** Crossing one dish off your order while the rest of the meal still comes.

### 103 Early Hints
**Meaning:** An interim HTTP response sent before the final one, listing resources such as stylesheets in Link headers so the browser can preload or connect early while the server is still building the page.
**Usage:** "Send 103 Early Hints for the main CSS, the page takes a while to render on the server."
**Related:** preload, preconnect, TTFB, HTTP status code
**Plain:** The server says "start fetching these already" while it is still preparing the page.
**Simple:** A friend texts the shopping list of basics while still deciding on the recipe, so you can start shopping.

### Status: 402 Payment Required
**Meaning:** An HTTP status code reserved for future use with no standard behavior. Some APIs and gateways use it to say that payment, credit or a subscription is needed before the request is served.
**Usage:** "The provider answers 402 when the account runs out of credit."
**Related:** HTTP status code, 429 Too Many Requests, quota, API key
**Plain:** A number some paid services send to say "you need to pay first".
**Simple:** A turnstile that stays locked because the card has no money on it.

### Status: 406 Not Acceptable
**Meaning:** The server cannot produce a response matching what the request's Accept headers allow, such as the media type or language, and chooses not to send another format.
**Usage:** "We get 406 because the client only accepts XML and the API only returns JSON."
**Related:** Accept header, content negotiation, 415 Unsupported Media Type, Content-Type
**Plain:** The server has the thing but not in any form you said you could use.
**Simple:** You will only read large print and the library has just the small print edition.

### Status: 414 URI Too Long
**Meaning:** The server or a proxy refuses a request because the target address is longer than it accepts. Large query strings, or a redirect loop that keeps appending parameters, are typical causes.
**Usage:** "The filter puts hundreds of IDs in the URL and hits 414, send them in a POST body."
**Related:** query string, request body, HTTP status code, 413 Content Too Large
**Plain:** The web address is too long for the server to handle.
**Simple:** An address so long that it does not fit on the envelope, so the post office sends it back.

### Status: 501 Not Implemented
**Meaning:** The server does not support the functionality needed for the request, typically because it does not recognize the method at all. A known method that a resource refuses gets 405 instead.
**Usage:** "The old appliance returns 501 for PATCH."
**Related:** 405 Method Not Allowed, HTTP method, 500 Internal Server Error, HTTP status code
**Plain:** The server says it simply does not know how to do that kind of request.
**Simple:** Asking a vending machine to give change for a note when it has no such function.

### Status: 505 HTTP Version Not Supported
**Meaning:** The server refuses to handle the major HTTP version used in the request. In practice it is rare and often points to a malformed request line or a confused client or proxy.
**Usage:** "A 505 from that endpoint means the request line is broken, probably an unencoded space."
**Related:** HTTP request, HTTP/1.1, ALPN, percent-encoding
**Plain:** The server says it does not speak the edition of the web's rules you used.
**Simple:** Sending a fax to an office that only accepts a different form of message.

### Status: 520 to 526 (Cloudflare errors)
**Meaning:** Non-standard codes Cloudflare returns when it cannot get a proper answer from the origin server. They cover unknown responses, refused or timed-out connections, unreachable hosts, slow replies, and TLS handshake or certificate failures.
**Usage:** "It's a 522, Cloudflare can't even open a TCP connection to our origin."
**Related:** origin server, CDN, 502 Bad Gateway, upstream timed out
**Plain:** These numbers mean the protection service in front of a website could not reach the website itself.
**Simple:** A receptionist tells you the office upstairs doesn't answer, answers nonsense or shows an expired pass.

### Status: 499 Client Closed Request
**Meaning:** A non-standard code Nginx writes to its log when the client closes the connection before a response is sent. It usually means users or upstream callers gave up, often because the backend was too slow.
**Usage:** "Lots of 499s with long request times, the mobile app times out before we answer."
**Related:** Nginx, client timeout, upstream timed out, latency
**Plain:** A log note saying the visitor hung up before getting an answer.
**Simple:** A customer walks out of the queue before their coffee is ready.

### upstream (upstream server)
**Meaning:** In proxy and load balancer configuration, the server or group of servers behind it that receives forwarded requests and produces the real answers. Nginx names such groups with an upstream block.
**Usage:** "The proxy is fine, both upstreams are failing their health checks."
**Related:** reverse proxy, backend, load balancer, health check
**Plain:** The machine behind the middleman that actually does the work.
**Simple:** The waiter takes your order, and the kitchen behind them is the one that cooks it.

### upstream timed out
**Meaning:** A proxy error, typically in Nginx logs, meaning the backend did not connect, accept the request or answer within the configured time. The client usually receives 504 Gateway Timeout.
**Usage:** "The log says upstream timed out while reading the response header, that endpoint is too slow."
**Related:** upstream server, 504 Gateway Timeout, proxy timeout, Nginx
**Plain:** The middle server gave up waiting for the machine behind it.
**Simple:** The waiter waits too long at the kitchen hatch and comes back to apologize.

### Nginx
**Meaning:** An open-source web server widely used as a reverse proxy, load balancer, TLS terminator and static file server. It handles many connections with a few event-driven worker processes and is configured through server and location blocks.
**Usage:** "Put Nginx in front to handle TLS and forward the API paths to the app."
**Related:** reverse proxy, Apache HTTP Server, upstream server, TLS termination
**Plain:** A very common program that receives web visitors and hands them files or passes them on to other programs.
**Simple:** A front desk that hands out brochures itself and sends harder questions to the right office.

### Apache HTTP Server
**Meaning:** A long-established open-source web server whose features are added through modules. It serves files, runs or proxies applications, hosts many sites by name and allows per-directory settings in .htaccess files.
**Usage:** "That rewrite rule lives in .htaccess because the site runs on Apache."
**Related:** Nginx, virtual host, .htaccess, mod_rewrite
**Plain:** A veteran program that delivers websites, extendable with add-ons.
**Simple:** A toolbox with swappable attachments: you fit the ones the job needs.

### transparent proxy
**Meaning:** A proxy that intercepts traffic redirected to it by the network, without any setting on the client. It is used for caching, filtering or monitoring. It can read plain HTTP, but reading HTTPS requires devices to trust its certificate.
**Usage:** "Something is caching our HTTP responses, the provider runs a transparent proxy."
**Related:** middlebox, forward proxy, TLS inspection, caching proxy
**Plain:** A middle server that handles your traffic without you setting it up or noticing it.
**Simple:** Mail rerouted through a sorting office you never chose and don't see.

### PAC file (proxy auto-config)
**Meaning:** A JavaScript file with a FindProxyForURL function that tells a browser or system, for each URL, whether to connect directly or through which proxy. It is distributed by URL, by policy or by auto-discovery.
**Usage:** "The internal site goes through the proxy because the PAC file doesn't list it as direct."
**Related:** forward proxy, WPAD, HTTP_PROXY and NO_PROXY, browser policy
**Plain:** A small rule file telling your browser which websites to reach through a middle server.
**Simple:** A route card for a driver: local stops drive straight there, distant ones go via the depot.

### HTTP_PROXY and NO_PROXY
**Meaning:** Environment variables that many command-line tools and libraries read to send traffic through a proxy. HTTPS_PROXY covers HTTPS, and NO_PROXY lists hosts to reach directly. Case and matching rules differ between programs.
**Usage:** "Add the internal registry to NO_PROXY or the build tries to reach it through the proxy."
**Related:** forward proxy, environment variable, PAC file, HTTP CONNECT
**Plain:** Settings that tell programs to use a middle server, plus a list of exceptions.
**Simple:** A note on the office wall: "Send all post via the mailroom, except letters to the room next door."

### caching proxy (Squid, Varnish)
**Meaning:** A server that stores responses and serves repeat requests from its copy, following caching rules. Squid is often used in front of clients, while Varnish is typically placed in front of web servers to take load off them.
**Usage:** "Varnish answers most product pages, so the app only sees the cache misses."
**Related:** Cache-Control, cache hit ratio, CDN, reverse proxy
**Plain:** A middle server that keeps copies of popular answers so they can be handed out quickly.
**Simple:** A teacher photocopies a popular worksheet once and keeps a stack, instead of writing it out for each student.

### API gateway
**Meaning:** A server that is the single entry point for a set of APIs. It routes requests to the right service and handles shared tasks such as authentication, rate limiting, TLS and logging.
**Usage:** "The rate limit is enforced at the API gateway, the services never see the excess."
**Related:** reverse proxy, rate limiting, API key, load balancer
**Plain:** One front door that checks visitors and sends each request to the right program behind it.
**Simple:** A building's security desk: it checks your pass, notes your visit and points you to the right floor.

### request smuggling
**Meaning:** An attack that exploits a front-end proxy and a back-end server disagreeing about where one request ends, so hidden data is treated as the next request. Prevent it by rejecting ambiguous length headers, patching, and using HTTP/2 to the backend.
**Usage:** "Reject requests with both Content-Length and Transfer-Encoding, that closes a classic smuggling gap."
**Related:** Transfer-Encoding, Content-Length, reverse proxy, web application firewall
**Plain:** Two servers read the same message differently, which lets someone hide a second request inside it.
**Simple:** Two clerks count pages differently, so a slipped-in sheet gets filed as part of the next customer's form.

### WebSocket handshake (101 upgrade)
**Meaning:** The HTTP exchange that opens a WebSocket. In HTTP/1.1 the client sends Upgrade: websocket with a key, and the server replies 101 Switching Protocols, after which the same connection carries two-way messages.
**Usage:** "Nginx must forward the Upgrade and Connection headers, or the handshake never gets its 101."
**Related:** WebSocket, Upgrade header, reverse proxy, persistent connection
**Plain:** A normal web request that asks to keep the line open so both sides can talk at any time.
**Simple:** Starting by post and then agreeing to switch to a phone call on the same matter.

### WebSocket close codes (1006 abnormal closure)
**Meaning:** Numbers that explain why a WebSocket ended, such as 1000 for normal closure or 1001 for going away. 1006 is never sent over the network: the client reports it when the connection dropped without a close message.
**Usage:** "We see 1006 after exactly a minute of silence, a proxy idle timeout, so add pings."
**Related:** WebSocket, idle timeout, ping and pong frames, reverse proxy
**Plain:** Codes saying how a live connection ended. The 1006 one means it just broke off without a goodbye.
**Simple:** A call can end with "bye", or the line can simply go dead with no reason given.

### SMTP ports (25, 465, 587)
**Meaning:** Port 25 carries mail between servers and is often blocked for end users. Port 587 is for authenticated submission, normally with STARTTLS. Port 465 is for submission over TLS from the first byte.
**Usage:** "Send from the app on 587 or 465, our host blocks outbound 25."
**Related:** SMTP, STARTTLS, mail submission, SMTP relay
**Plain:** Email uses different numbered doors: one for mail servers talking to each other, others for you to hand in your mail.
**Simple:** A post depot has a loading dock for other depots and a front counter for customers.

### SMTP relay (smarthost)
**Meaning:** A mail server that accepts messages from systems and forwards them toward recipients. A smarthost is the relay a server or device sends all outgoing mail to. An open relay that accepts anyone is abused for spam.
**Usage:** "Point the printer at our smarthost instead of letting it deliver mail directly."
**Related:** SMTP, open relay, SPF, mail submission
**Plain:** A middle mail server that takes your email and passes it on.
**Simple:** Instead of delivering letters yourself, you drop them all at one mailroom that knows how to send them.

### email bounce (NDR)
**Meaning:** A non-delivery report sent back when a message cannot be delivered, including a status code and reason. A hard bounce such as an unknown address is permanent, while a soft one such as a full mailbox may succeed later.
**Usage:** "Stop sending to addresses with hard bounces, it hurts our reputation."
**Related:** SMTP, mail queue, email deliverability, greylisting
**Plain:** An automatic message telling you your email did not arrive and why.
**Simple:** A letter returned with "no such person at this address" stamped on it.

### email deliverability (mail IP reputation)
**Meaning:** The ability of mail to reach inboxes rather than spam folders or rejection. Receivers judge the sending IP and domain by history, complaints and bounces, and check SPF, DKIM, DMARC and reverse DNS.
**Usage:** "The new server's IP has no reputation yet, warm it up slowly or the mail lands in spam."
**Related:** SPF, DKIM, DMARC, reverse DNS
**Plain:** Whether your emails actually show up where people will see them. Mail services remember which senders behaved badly.
**Simple:** A caller whose number has been reported often gets marked as spam before anyone answers.

### greylisting
**Meaning:** An anti-spam method where a mail server temporarily rejects a message from an unfamiliar sender, sender address and recipient combination. Proper servers retry later and are accepted, while much spam software never does. It delays first contact.
**Usage:** "The confirmation mail took ten minutes because the recipient uses greylisting."
**Related:** SMTP, temporary failure, spam filtering, mail queue
**Plain:** A mail server tells new senders "try again later" to see whether they are serious.
**Simple:** A shop asks an unknown salesperson to come back tomorrow. The genuine ones do.

### WebDAV
**Meaning:** An extension of HTTP for managing files on a server, with methods to list, upload, move, copy and lock them. It works over HTTPS and is used by some file shares, sync clients, calendars and contacts tools.
**Usage:** "Mount the storage over WebDAV, port 443 gets through the customer's firewall."
**Related:** HTTP method, SMB, SFTP, CalDAV
**Plain:** A way to work with files on a server using the same channel as websites.
**Simple:** A shared filing cabinet you can open, rearrange and lock through the web's front door.

### SMB (network file share)
**Meaning:** Server Message Block, the protocol behind Windows shared folders and printers, also offered by Samba and many storage devices. It normally uses TCP port 445. It should not be exposed to the internet, and old SMB1 disabled.
**Usage:** "The share won't mount, check whether port 445 is reachable across the VPN."
**Related:** Samba, NFS, file share, SMB signing
**Plain:** The way computers in an office open folders and printers on other computers.
**Simple:** A shared cupboard down the hall that appears as if it stood beside your own desk.

### NFS (Network File System)
**Meaning:** A protocol, common on Unix and Linux, that lets a machine mount a directory from a server and use it like a local one. NFSv4 uses TCP port 2049. Latency and server outages show up as slow or hanging file operations.
**Usage:** "The process is stuck because the NFS server went away, the mount is hanging."
**Related:** mount, SMB, network-attached storage, root squash
**Plain:** A folder that lives on another computer but looks and behaves like one of your own.
**Simple:** A bookshelf in the neighbor's house that you reach through a hatch. If their house is locked, your hand waits.

### VNC (remote screen control)
**Meaning:** Virtual Network Computing, a system using the RFB protocol to show a remote computer's screen and send it keyboard and mouse input, usually on TCP port 5900. Basic setups encrypt little, so tunnel it through SSH or a VPN.
**Usage:** "Forward the VNC port over SSH, don't open it to the internet."
**Related:** RDP, port forwarding, SSH, remote desktop
**Plain:** Seeing and using another computer's screen from where you sit.
**Simple:** Holding a remote control and watching a camera feed of the machine you are steering.

### TFTP
**Meaning:** Trivial File Transfer Protocol, a very simple file transfer over UDP, starting on port 69, with no login or encryption. It is used for network booting and for loading firmware and configuration on network devices.
**Usage:** "Put the switch image on a TFTP server on the management network."
**Related:** PXE boot, UDP, firmware upgrade, FTP
**Plain:** A bare-bones way to send a file, used mainly when a device is too simple for anything more.
**Simple:** A basket on a rope between windows: no lock, no paperwork, just up and down.

### IRC and XMPP
**Meaning:** Two open chat protocols. IRC is a simple text protocol built around channels on server networks. XMPP is an XML-based system with federation between servers, used for messaging and presence.
**Usage:** "The old alert bot still posts to IRC."
**Related:** federation, TCP, presence, chat server
**Plain:** Two long-standing ways of chatting over the internet that anyone can run their own server for.
**Simple:** Public party lines and a postal network of friendly mailrooms, both older than today's chat apps.

### BitTorrent
**Meaning:** A peer-to-peer protocol that splits files into pieces, which downloaders fetch from and upload to each other at once. Hashes verify each piece, and trackers or a distributed hash table help peers find one another.
**Usage:** "The Linux image is faster over BitTorrent, every downloader also helps serve it."
**Related:** peer-to-peer, distributed hash table, NAT traversal, seeding
**Plain:** A way of sharing files where everyone receiving it also passes parts on to others.
**Simple:** A class copying notes: each student gets some pages and swaps them until all have the full set.
