# HTTP

The protocol of the web: requests, responses and headers.

### HTTP (Hypertext Transfer Protocol)
**Meaning:** The request and response protocol between browsers and web servers. A request has a method, path, headers and optional body, and the response has a status code, headers and body. Web APIs are built on it.
**Usage:** "Look at the HTTP response, the server is sending HTML where we expect JSON."
**Related:** HTTP over TLS (HTTPS), status code, request headers, client-server model
**Plain:** HTTP, short for Hypertext Transfer Protocol, is the agreed way a browser asks for things and a website answers.
**Simple:** Like ordering at a counter: you say what you want, and you get it or a reason why not.

### HTTP over TLS (HTTPS)
**Meaning:** HTTP sent through a TLS connection, which encrypts traffic, detects tampering and checks the server's identity with a certificate. Browsers require it for service workers, geolocation, camera access and many other features.
**Usage:** "The camera only works over HTTPS, so test on the staging domain, not on the plain IP."
**Related:** TLS handshake, certificate, secure context, HSTS
**Plain:** HTTPS is the locked version of the web's language, so others on the way can't read or change what you send.
**Simple:** A sealed, tamper-proof envelope with a verified return address instead of an open postcard.

### backend server (server)
**Meaning:** A program, and the machine it runs on, that listens for requests and answers with pages or data. It runs business logic, checks permissions and talks to the database.
**Usage:** "The frontend only shows the total, the backend server calculates it."
**Related:** client (web client), API, database, client-server model
**Plain:** A server is a computer or program that waits for requests and sends back what was asked for.
**Simple:** A ticket office: you state what you need at the window, and the work happens behind it.

### client (web client)
**Meaning:** The program that starts the conversation by sending requests to a server, usually a browser, but also a mobile app, script or another service. The server should treat whatever it sends as untrusted.
**Usage:** "The old mobile client still calls version one of the API, we can't remove it yet."
**Related:** backend server (server), browser, User-Agent header, client-server model
**Plain:** The client is whatever is asking, most often your web browser.
**Simple:** The customer in a shop, who asks for things while the shop decides what to hand over.

### client-server model
**Meaning:** The web's basic arrangement: clients send requests and servers answer them. Data and rules stay central on the server while many different clients present it. Plain HTTP servers only respond, so live updates need polling, server-sent events or WebSockets.
**Usage:** "In the client-server model the server can't just push, so we added WebSockets for live prices."
**Related:** backend server (server), client (web client), HTTP (Hypertext Transfer Protocol), WebSocket
**Plain:** One side asks and the other side answers. The answering side keeps the important information.
**Simple:** A bank: many customers with their own cards, one central set of account books.

### GET request
**Meaning:** The HTTP method for reading a resource. It should not change anything on the server, can usually be cached, bookmarked and repeated safely, and carries its parameters in the URL, where they may end up in logs.
**Usage:** "Don't delete things with a GET request, a crawler will follow the link and wipe them."
**Related:** POST request, query string (query parameters), idempotent, HTTP caching
**Plain:** The request a browser makes when you just want to look at something.
**Simple:** Reading a notice board: you can look as often as you like and nothing changes.

### POST request
**Meaning:** The HTTP method for sending data in a request body to be processed, such as creating a record, logging in or starting a job. Repeating it may repeat the effect, and responses are normally not cached.
**Usage:** "Send the signup form as a POST request so the password doesn't end up in the URL."
**Related:** GET request, request body, double submit, idempotency key
**Plain:** The request used to hand something in, such as a filled-in form.
**Simple:** Dropping an order form into a box: put in two copies and you may get two deliveries.

### PUT request
**Meaning:** The HTTP method that creates or fully replaces the resource at a URL with the sent representation. It is idempotent, so sending the same PUT again leaves the same result. Partial changes usually use PATCH.
**Usage:** "With a PUT request you must send the whole profile, or the missing fields may be wiped."
**Related:** PATCH request, POST request, idempotent, REST
**Plain:** A request that says "store exactly this here", replacing what was there.
**Simple:** Swapping the whole poster in a frame for a new one, not drawing on the old one.

### DELETE request
**Meaning:** The HTTP method asking the server to remove the resource at a URL. Repeating it leaves the resource gone, though the second response may be 404. The server still has to check who is allowed to delete.
**Usage:** "The DELETE request returns 204, but check that it verifies the comment belongs to that user."
**Related:** idempotent, authorization, 204 No Content, soft delete
**Plain:** A request that asks the website to throw something away.
**Simple:** Asking a clerk to shred a file: asking twice doesn't make it more gone.

### HEAD request
**Meaning:** An HTTP method that behaves like GET but returns only the status and headers, without the body. It is used to check whether something exists, its size or when it changed.
**Usage:** "Do a HEAD request first to get the file size before downloading."
**Related:** GET request, Content-Length and chunked transfer, response headers, health check
**Plain:** A request that asks about something without fetching the thing itself.
**Simple:** Reading the label on a parcel to learn its weight without opening it.

### OPTIONS request
**Meaning:** An HTTP method asking which methods and settings a resource allows. Browsers send it automatically as the CORS preflight before certain cross-origin requests, and the server must answer with the right headers.
**Usage:** "The OPTIONS request gets a 401, so the browser never sends the real one."
**Related:** CORS, preflight request, Origin and Referer headers, Access-Control-Allow-Origin
**Plain:** A question sent ahead to ask "am I allowed to do this?" before doing it.
**Simple:** Phoning a venue to ask whether dogs are allowed before turning up with yours.

### request body
**Meaning:** The data sent after a request's headers, such as JSON, form fields or a file. The Content-Type header says how to read it, and servers should limit its size and validate it.
**Usage:** "The request body is empty on the server because the JSON parser middleware is missing."
**Related:** POST request, Content-Type header (MIME type), JSON, multipart form data
**Plain:** The actual content you send along with a request, such as the text of your message.
**Simple:** The contents of a parcel, as opposed to the address label on the outside.

### query string (query parameters)
**Meaning:** The part of a URL after the question mark, made of name and value pairs joined by ampersands, used for searches, filters and tracking. It appears in history and logs, so it shouldn't carry secrets.
**Usage:** "Add page as a query parameter so the link opens the right results."
**Related:** URL, URL encoding, URL state (state in query parameters), GET request
**Plain:** The extra bits after the "?" in a web address that give the page details, such as what you searched for.
**Simple:** Adding "table for two, by the window" to a restaurant's name when noting a booking.

### 200 OK
**Meaning:** The standard success status: the request worked and the response carries the result. APIs that return 200 with an error message inside confuse clients and monitoring.
**Usage:** "It says 200 OK but the body contains an error, fix the status code."
**Related:** status code, 201 Created, 204 No Content, error handling
**Plain:** The website's way of saying "all good, here is what you asked for".
**Simple:** A waiter bringing exactly the dish you ordered.

### 201 Created
**Meaning:** A success status meaning the request created a new resource. The response typically gives its address in the Location header and may include the new object.
**Usage:** "Return 201 Created with the new order's URL, not a plain 200."
**Related:** POST request, Location header, 200 OK, REST
**Plain:** The server confirms that something new has been made, such as a new account.
**Simple:** A receipt saying your new library card exists and giving its number.

### 202 Accepted
**Meaning:** A status meaning the server has accepted a request for processing that isn't finished yet, and may still fail. The response often points to a place where the progress can be checked.
**Usage:** "The export takes minutes, so answer 202 with a job ID and let the client poll."
**Related:** job queue, asynchronous processing, polling, webhook
**Plain:** The server says "got it, I'll work on it", but the job isn't done.
**Simple:** A dry cleaner takes your coat and gives you a ticket to check back later.

### 204 No Content
**Meaning:** A success status with no response body. It is common after deletes or saves where the client needs no data back, and calling response.json() on it fails.
**Usage:** "The save returns 204 No Content, so stop trying to parse JSON from it."
**Related:** 200 OK, DELETE request, Fetch API, status code
**Plain:** It means "done", with nothing more to say.
**Simple:** A silent thumbs up: your request was handled and nothing more needs saying.

### 206 Partial Content (Range request)
**Meaning:** The status for answering a request that used the Range header to ask for only some bytes of a file. It enables video seeking and resuming interrupted downloads.
**Usage:** "Seeking is broken because the server ignores Range and sends 200 instead of 206."
**Related:** Range header, video and audio tags, Content-Length and chunked transfer, CDN
**Plain:** The server sends just the piece of a file you asked for, not the whole thing.
**Simple:** Asking for chapter five photocopied instead of the entire book.

### 301 Moved Permanently
**Meaning:** A redirect saying a resource has a new address for good, given in the Location header. Browsers may cache it and search engines move their index to the new URL. Some clients turn a POST into a GET.
**Usage:** "Use a 301 for the old blog URLs so we keep the search ranking."
**Related:** 302 Found, 307 and 308 redirects, Location header, SEO
**Plain:** The page has moved for good, and the browser is sent to the new address.
**Simple:** A shop's sign saying "we've moved to Main Street", so regulars stop coming to the old door.

### 302 Found
**Meaning:** A temporary redirect: the client should go to the address in the Location header now but keep using the original URL in future. Many clients change a POST into a GET when following it.
**Usage:** "Send a 302 to the login page, not a 301, or browsers will remember it."
**Related:** 301 Moved Permanently, 307 and 308 redirects, Location header, redirect loop (ERR_TOO_MANY_REDIRECTS)
**Plain:** The server says "for now, go over there instead".
**Simple:** A "use the side entrance today" sign while the front door is being painted.

### 303 See Other (POST/Redirect/GET)
**Meaning:** A redirect telling the client to fetch another address with GET. After handling a form POST, answering with 303 means reloading shows the result page instead of submitting the form again.
**Usage:** "Use POST, redirect, GET with a 303 and the resubmit warning disappears."
**Related:** POST request, GET request, double submit, Location header
**Plain:** After you send a form, the site moves you to a normal page, so refreshing doesn't send it twice.
**Simple:** After paying you're walked to the waiting area, so you can't accidentally stand at the till and pay again.

### 307 and 308 redirects
**Meaning:** Redirects that require the client to repeat the same method and body at the new address. 307 is temporary and 308 is permanent, unlike 302 and 301, which may turn a POST into a GET.
**Usage:** "The webhook loses its body on the 301, switch it to a 308."
**Related:** 301 Moved Permanently, 302 Found, Location header, HSTS
**Plain:** The request is forwarded to a new address exactly as it was, either for now or for good.
**Simple:** Mail forwarding that sends your whole parcel on unopened, not just a postcard saying it arrived.

### redirect loop (ERR_TOO_MANY_REDIRECTS)
**Meaning:** Redirects that send the browser back to an address it already came from, until it gives up. Common causes are a proxy ending HTTPS while the app forces HTTPS again, or conflicting www and login rules.
**Usage:** "ERR_TOO_MANY_REDIRECTS again: the app thinks it's on HTTP behind the load balancer."
**Related:** 302 Found, reverse proxy, X-Forwarded-Proto, cookie
**Plain:** Two pages keep sending you to each other, so nothing ever loads.
**Simple:** One office sends you to room B, and room B sends you right back.

### 400 Bad Request
**Meaning:** A status meaning the server won't process the request because it looks malformed, such as broken JSON, a missing field or oversized headers. Sending it again unchanged will fail again.
**Usage:** "We get 400 Bad Request because the body has a trailing comma."
**Related:** 422 Unprocessable Content, request body, input validation, status code
**Plain:** The server couldn't make sense of what was sent.
**Simple:** A form so smudged that the clerk hands it back without reading further.

### 401 Unauthorized
**Meaning:** Despite its name, this status means the request lacks valid authentication: not logged in, or the token is missing, wrong or expired. The response names an accepted method in the WWW-Authenticate header.
**Usage:** "You're getting 401 because the access token expired, refresh it and retry."
**Related:** 403 Forbidden, Authorization header, authentication, refresh token
**Plain:** The website doesn't know who you are yet, so you need to log in.
**Simple:** A bouncer asking for ID you haven't shown, or one that has expired.

### 403 Forbidden
**Meaning:** A status meaning the server understood the request but refuses it, typically because this user or client lacks permission. Logging in again with the same account won't help. Firewalls and CSRF checks also answer this way.
**Usage:** "She's logged in but gets a 403, her role doesn't include billing."
**Related:** 401 Unauthorized, authorization, access control, CSRF token
**Plain:** The website knows who's asking but won't allow it.
**Simple:** Your staff badge works at the front door but not at the server room.

### 404 Not Found
**Meaning:** A status meaning the server has nothing at the requested address. Causes include typos, removed pages, wrong API routes and single-page apps whose server doesn't fall back to index.html on deep links.
**Usage:** "Refreshing on a subpage gives 404, the host needs the SPA fallback rule."
**Related:** 410 Gone, client-side routing, broken link, custom error page
**Plain:** The address you asked for doesn't lead to anything.
**Simple:** Ringing a doorbell for a flat number that doesn't exist in the building.

### 405 Method Not Allowed
**Meaning:** A status meaning the address exists but doesn't accept the HTTP method used, such as POST on a read-only route. The response lists permitted methods in the Allow header.
**Usage:** "405 on save: the route only defines GET."
**Related:** HTTP (Hypertext Transfer Protocol), OPTIONS request, routing, 404 Not Found
**Plain:** The page is there, but you tried to do something with it that it doesn't offer.
**Simple:** A display window you may look into but not post letters through.

### 406 Not Acceptable and 415 Unsupported Media Type
**Meaning:** Two format mismatches. 406 means the server can't produce a response in any format the Accept headers allow. 415 means it refuses the format of the request body, often because Content-Type is missing or wrong.
**Usage:** "The API answers 415 because you're posting JSON without the Content-Type header."
**Related:** Content-Type header (MIME type), Accept header, content negotiation, request body
**Plain:** One side speaks a data format the other can't handle.
**Simple:** Asking for a menu in a language they don't have, or handing in a letter they can't read.

### 408 Request Timeout
**Meaning:** A status meaning the server stopped waiting because the client didn't send a complete request in time, often on slow uploads or idle connections. The client may try again.
**Usage:** "Large uploads on mobile end in 408, raise the proxy's body timeout."
**Related:** timeout, 502, 503 and 504 errors (gateway errors), keep-alive, retry
**Plain:** You took too long to finish asking, so the server hung up.
**Simple:** A cashier closing your order because you stopped halfway through reading it out.

### 409 Conflict
**Meaning:** A status meaning the request clashes with the resource's current state, such as a duplicate username or an edit based on an outdated version. The client should resolve the difference and retry.
**Usage:** "Return 409 if the email is already registered, so the form can say so."
**Related:** If-Match (optimistic concurrency with ETag), 422 Unprocessable Content, unique constraint, idempotency key
**Plain:** What you want to do collides with what is already there.
**Simple:** Trying to book a seat that someone else already holds.

### 410 Gone
**Meaning:** A status saying a resource existed but was removed on purpose and is not expected to return. It tells clients and search engines more clearly than 404 to forget the address.
**Usage:** "Send 410 for the discontinued products so they drop out of search sooner."
**Related:** 404 Not Found, 301 Moved Permanently, SEO, deprecation
**Plain:** The thing was here once but has been taken away for good.
**Simple:** A sign reading "this shop has closed down", instead of just an empty lot.

### 413 Content Too Large
**Meaning:** A status meaning the request body exceeds what the server or a proxy in front of it accepts, most often on file uploads. The limit is configurable, and large files are often uploaded in parts or straight to object storage.
**Usage:** "The 413 comes from the reverse proxy, not the app, raise its body size limit."
**Related:** request body, multipart upload, reverse proxy, presigned URL
**Plain:** What you tried to send is too big for the website to accept.
**Simple:** A parcel that won't fit through the mail slot.

### 418 I'm a teapot
**Meaning:** A joke status from an April Fools' specification for a coffee pot control protocol, where a teapot refuses to brew coffee. It isn't meant for real use, though some services return it playfully.
**Usage:** "Someone left a 418 I'm a teapot in the test endpoint, funny but change it before release."
**Related:** status code, RFC, easter egg, HTTP (Hypertext Transfer Protocol)
**Plain:** A prank error message that programmers know, which says the server is a teapot and can't make coffee.
**Simple:** A silly sign in an office kitchen that everyone knows is a joke.

### 422 Unprocessable Content
**Meaning:** A status meaning the server understands the content type and syntax but can't process the instructions, typically because values fail validation, such as an end date before the start date.
**Usage:** "Send back 422 with a list of the fields that failed validation."
**Related:** 400 Bad Request, input validation, 409 Conflict, request body
**Plain:** The message was readable, but something in it doesn't make sense.
**Simple:** A neatly written form saying you were born next year.

### 429 Too Many Requests
**Meaning:** A status meaning the client sent more requests than allowed in a time window. The response may include Retry-After, and well-behaved clients wait and back off instead of retrying immediately.
**Usage:** "We're hitting 429 from the maps API, cache the results and add backoff."
**Related:** rate limiting, Retry-After header, exponential backoff, API key
**Plain:** You're asking too often, so the website tells you to slow down.
**Simple:** A deli counter saying "one order per person for now, come back in a minute".

### 500 Internal Server Error
**Meaning:** A catch-all status meaning the server failed while handling the request, usually from an unhandled exception or bad configuration. The details belong in server logs, not in the page shown to users.
**Usage:** "The checkout throws a 500, check the logs for the stack trace."
**Related:** exception handling, server logs, 502, 503 and 504 errors (gateway errors), stack trace
**Plain:** Something broke on the website's side. It usually isn't your fault.
**Simple:** The kitchen drops your dish: you ordered correctly, but something went wrong back there.

### 501 and 505 (unsupported server features)
**Meaning:** 501 Not Implemented means the server doesn't support the functionality needed, such as an unknown method. 505 HTTP Version Not Supported means it refuses the protocol version used in the request.
**Usage:** "The old device server answers 501 to PATCH, so use PUT there."
**Related:** 405 Method Not Allowed, HTTP/1.1, status code, 500 Internal Server Error
**Plain:** The server simply doesn't know how to do that kind of thing or speak that version.
**Simple:** Asking an old cash machine for a feature it was never built with.

### 502, 503 and 504 errors (gateway errors)
**Meaning:** Server errors common behind proxies. 502 Bad Gateway means the proxy got an invalid reply from the app, 503 Service Unavailable means it can't serve now, for example overload or maintenance, and 504 Gateway Timeout means the reply took too long.
**Usage:** "A 502 right after deploy usually means the app didn't start or listens on the wrong port."
**Related:** reverse proxy, load balancer, health check, Retry-After header
**Plain:** The front door of the website works, but what is behind it is broken, busy or too slow.
**Simple:** A receptionist who gets gibberish from the back office, is told it's closed, or waits forever for an answer.

### Retry-After header
**Meaning:** A response header telling the client how long to wait before trying again, given as seconds or a date. It is used mainly with 429 and 503 responses.
**Usage:** "Respect the Retry-After header instead of hammering the API in a loop."
**Related:** 429 Too Many Requests, 502, 503 and 504 errors (gateway errors), exponential backoff, rate limiting
**Plain:** The website says how long you should wait before asking again.
**Simple:** A shop door note reading "back in 10 minutes".

### Location header
**Meaning:** A response header giving a URL: the target of a redirect, or the address of a newly created resource in a 201 response.
**Usage:** "The redirect goes nowhere because the Location header is empty."
**Related:** 301 Moved Permanently, 302 Found, 201 Created, response headers
**Plain:** It is the "go here" address that a server sends back.
**Simple:** A note on an old door with the new address written on it.

### Content-Type header (MIME type)
**Meaning:** A header naming the format of the body, such as text/html or application/json, optionally with a charset. Browsers and servers use it to decide how to read the data, and a wrong value breaks scripts, styles or parsing.
**Usage:** "The browser blocks the script because the server sends it with Content-Type text/plain."
**Related:** MIME type, Accept header, character encoding (meta charset UTF-8), MIME sniffing
**Plain:** A label saying what kind of thing is being sent, such as a web page or a picture. MIME is the naming system for these kinds.
**Simple:** A box marked "fragile glass" or "books", so the receiver knows how to unpack it.

### Accept header
**Meaning:** A request header listing the media types the client can handle, optionally ranked with quality values. The server may use it to choose a format, such as JSON or HTML, or a newer image format.
**Usage:** "Send Accept application/json, otherwise the API returns the HTML error page."
**Related:** content negotiation, Content-Type header (MIME type), 406 Not Acceptable and 415 Unsupported Media Type, request headers
**Plain:** The browser tells the server which kinds of answer it would like.
**Simple:** Telling a friend "send it as a photo or a PDF, whichever you have, photo preferred".

### Accept-Language header
**Meaning:** A request header with the user's preferred languages in order, taken from browser or system settings. Sites can use it to pick a default language but should still let users switch.
**Usage:** "Default to the Accept-Language header, but remember the choice if they pick another."
**Related:** content negotiation, localization, i18n, Accept header
**Plain:** Your browser quietly tells websites which languages you prefer.
**Simple:** A hotel guest card noting "speaks German, then English".

### Authorization header
**Meaning:** A request header that carries credentials, commonly written as Bearer followed by a token, or Basic with an encoded username and password. Basic is not encryption, so it needs HTTPS, and the header shouldn't be logged.
**Usage:** "The call fails because the Authorization header is missing the word Bearer."
**Related:** bearer token, Basic authentication, 401 Unauthorized, API key
**Plain:** The part of a request that shows your pass, so the server knows you may be there.
**Simple:** Showing a wristband at each ride instead of buying a ticket again.

### Set-Cookie header
**Meaning:** A response header that asks the browser to store a cookie and send it back on later requests. Attributes such as HttpOnly, Secure, SameSite, Path and Max-Age control who can read it, when it is sent and how long it lasts.
**Usage:** "The login works but the Set-Cookie header lacks Secure, so the browser drops the SameSite None cookie."
**Related:** cookie, HttpOnly, SameSite, session
**Plain:** The website asks your browser to keep a small note and show it again next time.
**Simple:** A coat check handing you a numbered tag that you present when you return.

### Host header
**Meaning:** A request header naming the domain, and possibly port, the client wants. It lets one server and IP address serve many sites, which is called virtual hosting. Apps should not blindly trust it when building links.
**Usage:** "The proxy doesn't forward the Host header, so the app thinks every request is for localhost."
**Related:** virtual host, reverse proxy, HTTP/1.1, X-Forwarded-Host
**Plain:** The request says which website it wants, because one computer can run many.
**Simple:** Writing the company name on a letter to an office building shared by many firms.

### Origin and Referer headers
**Meaning:** Request headers about where a request came from. Origin gives only scheme, host and port and is central to CORS and CSRF checks. Referer, spelled that way by historical mistake, can include the path, limited by the Referrer-Policy.
**Usage:** "Check the Origin header against an allow list instead of reflecting whatever comes in."
**Related:** CORS, CSRF, Referrer-Policy, same-origin policy
**Plain:** These tell the server which website or page sent you or the request.
**Simple:** A visitor mentioning which office sent them; one version names the office, the other the exact desk.

### User-Agent header
**Meaning:** A request header with a string describing the browser, engine and operating system. It is easy to fake and full of historical quirks, so use it for statistics or rare workarounds and prefer feature detection.
**Usage:** "Don't sniff the User-Agent for touch support, check the feature."
**Related:** feature detection, client hints (Sec-CH-UA), request headers, bot detection
**Plain:** A short text in which the browser introduces itself. It doesn't always tell the truth.
**Simple:** A name tag anyone can write on themselves.

### Content-Disposition (attachment download)
**Meaning:** A response header that says whether content is shown in the browser (inline) or saved as a file (attachment), and can suggest a filename.
**Usage:** "Set Content-Disposition to attachment so the CSV downloads instead of opening as text."
**Related:** Content-Type header (MIME type), download attribute, response headers, Blob
**Plain:** The website tells your browser to save a file with a certain name rather than just show it.
**Simple:** A note on a delivery saying "file this in a folder called invoice" instead of "read it now".

### Content-Length and chunked transfer
**Meaning:** Two ways HTTP/1.1 marks where a body ends. Content-Length states the size in bytes up front. Chunked transfer encoding sends pieces, each with its size, for content whose total isn't known yet.
**Usage:** "The progress bar can't show a percentage because the response is chunked, no Content-Length."
**Related:** response streaming (chunked response), HTTP/1.1, keep-alive, Content-Encoding
**Plain:** Either the server says how big the whole answer is, or it sends it in labeled pieces until done.
**Simple:** A parcel with its weight on the label, versus pages fed one by one from a fax.

### Content-Encoding
**Meaning:** A response header naming the compression applied to the body, such as gzip, br (Brotli) or zstd. The browser offers what it supports in Accept-Encoding and decompresses automatically.
**Usage:** "The bundle is served without Content-Encoding, turn on Brotli at the CDN."
**Related:** gzip, Brotli, Accept-Encoding, minification
**Plain:** The server squeezes the data to send it faster and says how, so the browser can unpack it.
**Simple:** A vacuum-packed duvet with a note saying how to let the air back in.

### custom header (X- header)
**Meaning:** A header an application defines itself to pass extra information, such as a request ID. The X- prefix is an old habit that is no longer recommended for new names. Cross-origin code needs CORS permission to send or read most of them.
**Usage:** "Add a custom header with the request ID so we can match frontend errors to server logs."
**Related:** request headers, CORS, correlation ID, X-Forwarded-For
**Plain:** An extra label a website invents for its own use on the messages it sends.
**Simple:** A shop writing its own order number on the parcel, next to the official address.

### client hints (Sec-CH-UA)
**Meaning:** HTTP headers that give browser or device details in separate fields, such as Sec-CH-UA for brand and version. Servers must ask for the more detailed ones, which limits passive tracking. Mainly Chromium-based browsers support them.
**Usage:** "We need the platform version, so request that client hint rather than parsing the User-Agent."
**Related:** User-Agent header, feature detection, browser fingerprinting, Accept-CH
**Plain:** The browser shares small facts about itself one by one, and the more detailed ones only when asked.
**Simple:** Telling a shop your shoe size only when they ask, instead of handing over your whole profile.

### If-Match (optimistic concurrency with ETag)
**Meaning:** A request header that makes a change conditional on the resource still having a given ETag. If someone else changed it meanwhile, the server answers 412 Precondition Failed and doesn't overwrite.
**Usage:** "Send If-Match with the PUT request so two editors can't silently overwrite each other."
**Related:** ETag, optimistic locking, 409 Conflict, PUT request
**Plain:** "Save my change only if nobody else has edited this since I opened it."
**Simple:** Checking that the version number on a shared document is still the one you printed before replacing it.

### HTTP/1.1
**Meaning:** The long-standing text-based version of HTTP. It reuses connections with keep-alive, but each connection effectively handles one request at a time, so browsers open several per host. HTTP/2 and HTTP/3 multiplex many requests over one.
**Usage:** "On HTTP/1.1 those forty icons queue up, which is why sprites used to matter."
**Related:** HTTP/2, HTTP/3, keep-alive, head-of-line blocking
**Plain:** An older but still common version of the web's language, which handles requests one after another on each line.
**Simple:** A checkout lane serving one customer at a time, so the shop opens a few lanes side by side.

### stateless protocol
**Meaning:** HTTP treats each request on its own and the server isn't required to remember earlier ones. Logins and carts work through data sent each time, such as cookies or tokens, which also makes it easier to add servers.
**Usage:** "HTTP is stateless, so keep the session in a shared store, not in one server's memory."
**Related:** cookie, session, token, horizontal scaling
**Plain:** The web forgets you between clicks unless you show something that says who you are.
**Simple:** A clerk with no memory who needs your customer card every single time.

### TLS handshake
**Meaning:** The opening exchange of an HTTPS connection, where browser and server agree on protocol version and cipher, the server proves its identity with a certificate and both derive session keys. It adds latency, less with TLS 1.3 and reused sessions.
**Usage:** "The handshake fails because the server isn't sending the intermediate certificate."
**Related:** HTTP over TLS (HTTPS), certificate, cipher suite, SNI
**Plain:** Before sending anything private, browser and website check identity and set up a secret code. TLS stands for Transport Layer Security.
**Simple:** Two people checking ID and agreeing on a secret language before discussing business.

### net::ERR_CONNECTION_REFUSED
**Meaning:** A Chromium browser error meaning the connection attempt was actively rejected, usually because nothing is listening on that host and port. In development the server has often crashed or runs on another port.
**Usage:** "ERR_CONNECTION_REFUSED on port 3000, is the dev server even running?"
**Related:** port, localhost, dev server, firewall
**Plain:** The browser reached the computer at that address but was turned away at once, usually because the program that should answer isn't running.
**Simple:** Dialing an office extension that has no phone plugged in.

### net::ERR_BLOCKED_BY_CLIENT
**Meaning:** A Chromium error meaning something on the user's side stopped the request, typically an ad blocker or privacy extension matching its URL. The server never receives it.
**Usage:** "The analytics call shows ERR_BLOCKED_BY_CLIENT, that's just someone's ad blocker."
**Related:** browser extension, ad blocker, incognito mode (private browsing), network tab (DevTools network panel)
**Plain:** An add-on in your own browser refused to let the request go out.
**Simple:** Your own doorman throwing away a letter you wanted mailed, so the other side never knows it existed.

### ERR_CERT_AUTHORITY_INVALID (privacy error page)
**Meaning:** A Chromium error meaning the site's certificate doesn't chain to an authority the browser trusts, for example self-signed certificates, a missing intermediate or traffic interception. Users shouldn't click through it on sites they care about.
**Usage:** "Staging shows a privacy error because it uses a self-signed certificate."
**Related:** certificate authority, TLS handshake, self-signed certificate, HTTP over TLS (HTTPS)
**Plain:** The browser can't confirm the website is who it claims to be, so it warns you.
**Simple:** An ID card stamped by an office nobody has heard of.

### trailing slash
**Meaning:** The slash at the end of a URL path. /docs and /docs/ can count as different addresses, affecting how relative links resolve, routing and duplicate content in search, so sites pick one form and redirect the other.
**Usage:** "The images break because the URL has no trailing slash and the relative path resolves one level up."
**Related:** relative and absolute URL, 301 Moved Permanently, canonical URL, routing
**Plain:** That last "/" in a web address can matter: with and without it may be treated as two places.
**Simple:** "Inside the Smith folder" versus "the item called Smith": one stroke changes where you start looking.

### data URL (data: URI)
**Meaning:** A URL that contains the file itself, as data: followed by the media type and the content, often Base64 encoded. It saves a request for tiny assets but is larger and can't be cached separately.
**Usage:** "Don't inline that photo as a data URL, it bloats the CSS."
**Related:** Base64, Blob, inline SVG and SVG sprite, HTTP caching
**Plain:** Instead of pointing to a file, the address itself holds the whole small file.
**Simple:** Writing a short poem on the envelope rather than putting a sheet inside.

### relative and absolute URL
**Meaning:** An absolute URL gives scheme and host and works from anywhere. A relative one is resolved against the current document or its base, and starting with a slash means from the site's root.
**Usage:** "Use root-relative URLs for assets so nested routes don't break them."
**Related:** base URL, trailing slash, base element, routing
**Plain:** One kind of address is complete; the other only says how to get there from where you are.
**Simple:** A full postal address versus "two doors down on the left".

### base URL
**Meaning:** The common starting address that paths are added to, such as an API's root or the subfolder an app is deployed under. It is usually set per environment in configuration, not hard-coded.
**Usage:** "Production is calling localhost, the API base URL wasn't set in the build."
**Related:** environment variable, relative and absolute URL, trailing slash, endpoint
**Plain:** The first part of a web address that stays the same, with the rest added after it.
**Simple:** A phone number's area code that you set once and put in front of every local number.

### Streams API (ReadableStream)
**Meaning:** A web standard for handling data in chunks as it arrives instead of waiting for all of it. fetch response bodies are ReadableStreams, which can be read, transformed and piped, with backpressure slowing a fast source.
**Usage:** "Read the response body as a stream and render the rows as they come in."
**Related:** Fetch API, response streaming (chunked response), backpressure, Blob
**Plain:** The page can start working on a download while the rest is still coming.
**Simple:** Eating dishes as they leave the kitchen instead of waiting until the whole banquet is ready.

### response streaming (chunked response)
**Meaning:** A server sending a response in pieces while still producing it, through chunked encoding in HTTP/1.1 or data frames in newer versions. It shows content sooner, as in streamed HTML or chat replies, but buffering proxies can undo the effect.
**Usage:** "The answer arrives all at once in production because the proxy buffers the streamed response."
**Related:** Streams API (ReadableStream), server-sent events, Content-Length and chunked transfer, time to first byte
**Plain:** The website sends the answer bit by bit as it is made, so you see something early.
**Simple:** Subtitles appearing line by line rather than the whole script at the end.

### Postman and Insomnia
**Meaning:** Desktop apps for composing and sending API requests, viewing responses, saving collections and switching environments, with scripting and tests. Check how they sync data before storing real secrets in them.
**Usage:** "I saved the request in Postman, try it there before blaming the frontend."
**Related:** curl for web requests, API, OpenAPI, environment variable
**Plain:** These programs let you send requests to a web service by hand and look at the answers.
**Simple:** A test phone for calling a service directly, without building the whole app first.

### curl for web requests
**Meaning:** A command-line tool for sending HTTP and other requests. Options set the method, headers and body, -i shows response headers and -v the whole exchange. It is handy for reproducing API problems without a browser.
**Usage:** "Copy the request as curl from DevTools and run it, that takes CORS out of the picture."
**Related:** Postman and Insomnia, network tab (DevTools network panel), HTTP (Hypertext Transfer Protocol), API
**Plain:** curl is a typed command that fetches or sends things on the web without a browser.
**Simple:** Calling a shop directly by phone instead of browsing through it, and hearing exactly what they say.

### network tab (DevTools network panel)
**Meaning:** The developer tools panel listing every request a page makes, with status, headers, payload, response, size and timing. It can filter by type, disable the cache and simulate slow connections.
**Usage:** "Open the network tab and check whether the request even leaves the browser."
**Related:** DevTools, waterfall chart, HAR file, browser cache
**Plain:** A list inside the browser showing everything a page asks for and what comes back.
**Simple:** An itemized delivery log: what was ordered, whether it arrived and how long it took.
