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
