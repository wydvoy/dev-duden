# Backend and APIs

REST, GraphQL, RPC, webhooks, pagination, rate limiting, idempotency and versioning.

### REST (Representational State Transfer)
**Meaning:** An architectural style where resources are addressed by URI and manipulated with standard HTTP methods and status codes. State is transferred as representations, usually JSON.
**Usage:** "The REST endpoint returns 404 instead of an empty `200` so clients can branch on it."
**Related:** resource, HTTP method, status code
**Plain:** A common way of designing web services: each thing has its own web address, and standard actions like get, create, update and delete are used on it, usually exchanging JSON data.
**Simple:** In a library app, "/books/7" is one book. You ask to view it, change it or remove it using the same address.

### Resource (REST resource)
**Meaning:** A noun-like entity identified by a URI, such as `/orders/42`, that supports a set of operations. Collections and individual items are both resources.
**Usage:** "POST to the orders collection, do not invent a `/createOrder` verb."
**Related:** REST, collection, URI
**Plain:** A thing with its own web address, like a specific order, that supports certain actions. Both a whole list and a single item count.
**Simple:** "/pets" is the list of all pets in a shop app; "/pets/3" is one puppy. Both are things you can ask about.

### HTTP method (verb)
**Meaning:** The operation in the request line: GET, POST, PUT, PATCH, DELETE, HEAD, OPTIONS. Safe methods must not change state; idempotent methods can be repeated safely.
**Usage:** "DELETE is idempotent, retrying it after a timeout is safe."
**Related:** idempotency, safe method, REST
**Plain:** The action word at the start of a web request, such as GET, POST, PUT or DELETE. Some only read and change nothing; some can be repeated safely with the same result.
**Simple:** Asking a librarian to "show" a book versus "remove" a book: same book, very different request.

### Safe method
**Meaning:** A method defined to have no side effects, only GET, HEAD and OPTIONS. Caches and prefetchers may repeat them freely.
**Usage:** "A GET that charges a card is not safe, whatever the handler does."
**Related:** HTTP method, idempotency, caching
**Plain:** A request type defined to change nothing, only reading: GET, HEAD and OPTIONS. Browsers and caches may repeat them freely.
**Simple:** Looking at a shop's window display: you can look a hundred times and nothing in the shop changes.

### Idempotent method
**Meaning:** A method whose repeated execution leaves the same state as one execution, and whose multiple responses mean the same thing. PUT and DELETE are idempotent, POST is not.
**Usage:** "PUT the whole object so a retry after a dropped connection converges."
**Related:** idempotency key, safe method, retry
**Plain:** A request where doing it twice leaves things the same as doing it once. Replacing or deleting something qualifies; creating something new does not.
**Simple:** Pressing an elevator button five times still calls one elevator. Ordering five pizzas gets five pizzas.

### Status code
**Meaning:** The three-digit result in the status line. Clients branch on class first: 2xx success, 4xx client fault, 5xx server fault.
**Usage:** "A 409 means the resource conflicted, tell the user to refresh, not to retry blindly."
**Related:** HTTP method, error response, retry
**Plain:** A three-digit number in every web response telling the result. The first digit gives the group: 2 means success, 4 means the request was wrong, 5 means the server failed.
**Simple:** A delivery note says "Delivered", "Wrong address" or "Our van broke down". You know whose problem it is.

### Payload
**Meaning:** The request or response body, and loosely the data it carries. Large or deeply nested payloads are a common latency and abuse problem.
**Usage:** "Cap the payload size at the gateway before it reaches the service."
**Related:** request body, serialization, JSON
**Plain:** The main content of a web request or response, and loosely the data inside it. Very large or deeply layered content slows things down and can be abused.
**Simple:** The parcel inside the box, not the label. A huge, heavy parcel takes longer to carry.

### JSON (JavaScript Object Notation)
**Meaning:** The text data format of name/value pairs, arrays, strings, numbers, booleans and null, and the default interchange format for web APIs. It has no dates, comments, or binary types natively.
**Usage:** "The field arrives as a string even though we sent a number, check the coercion."
**Related:** serialization, schema, content negotiation
**Plain:** A common text format for data built from named values, lists, text, numbers, true or false, and empty; most web services use it. It has no built-in dates, comments or raw files.
**Simple:** A recipe card: "name: pancakes, eggs: 2, toppings: [syrup, berries]". Anyone can read it.

### Content negotiation
**Meaning:** Selecting a representation by request headers such as `Accept`, answered with `Content-Type` and possibly a `Vary` header. The same URI can serve JSON, HTML, or a problem document.
**Usage:** "Add the negotiated type to `Vary` or the cache serves HTML to API clients."
**Related:** payload, representation, Vary header
**Plain:** Picking which format to send back based on what the request says it accepts. The same web address can return JSON, a web page, or an error document.
**Simple:** A menu offered in print, large print or braille. You ask for braille, and that's the one you get.

### API versioning
**Meaning:** Keeping incompatible changes behind a new version identifier, in the path, header, or query. URI versioning is explicit; media-type versioning is invisible but precise.
**Usage:** "Version in the path, `/v2/orders`, so logs and gateways can see it."
**Related:** breaking change, deprecation, backward compatibility
**Plain:** Keeping changes that would break old apps behind a new version label, put in the web address, a header or the query. Older apps keep using the old version.
**Simple:** A game server runs version 1 and version 2 side by side, so old phones still connect to version 1.

### Breaking change
**Meaning:** A change that makes previously valid clients fail: removing a field, tightening validation, renaming an enum value. It belongs in a new major version.
**Usage:** "Dropping that field is a breaking change, ship it under the next version."
**Related:** API versioning, semver, backward compatibility
**Plain:** A change that makes previously working apps fail, like removing a field, making checks stricter, or renaming an option. It belongs in a new major version.
**Simple:** A shop renames "Large" to "L". Every old order form that says "Large" now gets rejected.

### Deprecated (deprecation)
**Meaning:** A feature still working but scheduled for removal, usually flagged in docs, headers, and a sunset date. Consumers get a migration window.
**Usage:** "The old endpoint returns a `Deprecation` header and a link to the replacement."
**Related:** API versioning, sunset header, migration
**Plain:** A feature that still works but is planned for removal, usually announced in docs, response headers and with an end date. Users get time to switch.
**Simple:** A sign in the old parking lot: "Closing in March. Please use the new garage." You can still park there for now.

### Backward compatibility
**Meaning:** New releases honouring the contract old clients were built against. Additive changes preserve it; removals and semantic changes break it.
**Usage:** "Adding an optional field is backward compatible, renaming the field is not."
**Related:** breaking change, API versioning, contract
**Plain:** New releases keep working with apps built for older versions. Adding things usually keeps it; removing things or changing their meaning breaks it.
**Simple:** A new phone charger still fits your old phone, while adding a faster plug for new phones.

### GraphQL
**Meaning:** A query language and runtime where the client declares the shape of data it wants in one request. The schema defines types, fields, and operations.
**Usage:** "GraphQL lets the dashboard ask for exactly the three fields it shows."
**Related:** query, mutation, schema, resolver
**Plain:** A query language where the app describes exactly which data it wants, in what shape, in one request. A schema defines the available types, fields and actions.
**Simple:** At a salad bar you list exactly what you want: lettuce, tomato, no onions. You get one bowl with only that.

### GraphQL query
**Meaning:** The read operation in GraphQL: it selects fields and arguments as a tree matching the response. Queries should be side-effect free.
**Usage:** "The query still runs only the read path, no resolver writes anything."
**Related:** GraphQL, mutation, query complexity
**Plain:** A request that asks a server for data and lists exactly which pieces it wants, nested like the answer will be. It should only read, never change anything.
**Simple:** You hand a librarian a list: the book's title, its author's name, and the author's birthday. You get back exactly those three things.

### Mutation
**Meaning:** The GraphQL operation for writes, returning the mutated object after the change. Or a write to data; the HTTP request is usually a POST.
**Usage:** "The mutation returns the updated invoice so the UI does not refetch."
**Related:** GraphQL, subscription, resolver
**Plain:** A request that changes stored data, such as creating or editing a record. The server sends back the changed item so the app can show it right away.
**Simple:** You fix a typo in your profile name and press Save. The app instantly shows the corrected name the server sent back.

### Subscription (GraphQL subscription)
**Meaning:** A long-lived GraphQL operation that streams events over WebSocket as data changes. It is a push channel, not repeated polling.
**Usage:** "Subscribe to orders so new ones arrive without a poll timer."
**Related:** GraphQL, WebSocket, webhook
**Plain:** A connection that stays open so the server can push news to the app the moment data changes, instead of the app asking again and again.
**Simple:** A delivery app shows your new order the second it arrives, without you pulling down to refresh.

### Resolver
**Meaning:** The function that produces the value for a GraphQL field, often one database call per field. Per-field resolvers are why the N+1 problem appears here.
**Usage:** "Batch the author resolver with a data loader or you get an N+1."
**Related:** GraphQL, schema, N+1 query
**Plain:** A small function that fetches the value for one field in a request, often with its own trip to the database. Many separate fetches can pile up into lots of slow lookups.
**Simple:** Each item on a menu has its own waiter who runs to the kitchen to check its price, one trip per item.

### Schema (GraphQL schema)
**Meaning:** The typed contract declaring every type, field, argument and directive a GraphQL service exposes. Tooling generates clients and docs from it.
**Usage:** "Regenerate the client types from the schema in CI, never hand-edit them."
**Related:** GraphQL, contract, OpenAPI
**Plain:** A typed list of every kind of data, field and option a service offers. Tools read it to build ready-made code and documentation automatically.
**Simple:** A restaurant menu lists every dish with its exact ingredients, so nobody can order something the kitchen doesn't make.

### Query complexity (cost analysis)
**Meaning:** An estimate of how expensive a GraphQL query is, computed from depth, breadth, and argument values before execution. Servers reject or throttle over-budget queries.
**Usage:** "The complexity limiter rejected a query nested twelve levels deep."
**Related:** GraphQL, rate limiting, depth limiting
**Plain:** Before running a request, the server estimates how much work it will cost from how deep, how wide and how large it is. Requests over budget are refused or slowed.
**Simple:** A shop clerk glances at your giant order, sees it would take all afternoon, and politely refuses it.

### Depth limiting
**Meaning:** Rejecting GraphQL queries nested beyond a maximum depth, protecting resolvers from exponential expansion. It pairs with a complexity budget.
**Usage:** "Cap depth at ten and complexity separately, depth alone misses wide queries."
**Related:** query complexity, GraphQL, abuse prevention
**Plain:** The server refuses requests that are nested deeper than a set limit, so one request can't explode into huge amounts of work. Usually paired with an overall cost limit.
**Simple:** A toy store refuses a request for 'boxes inside boxes inside boxes' once the nesting goes past its fixed number of layers.

### RPC (Remote Procedure Call)
**Meaning:** Calling a function on a remote service as if it were local, with the framework marshalling arguments and results. The contract is the method signature, not a resource model.
**Usage:** "Keep RPC for the internal service mesh and REST at the edge."
**Related:** gRPC, JSON-RPC, request/response
**Plain:** One program runs a function on another computer as if it were nearby. A helper packs up the inputs, sends them, and brings back the result.
**Simple:** You tell a smart speaker to set a timer. A faraway computer runs it and sends back the answer, as if it ran inside.

### gRPC
**Meaning:** RPC over HTTP/2 with Protocol Buffers, streaming by default, with code-generated clients in many languages. It favours internal service-to-service traffic.
**Usage:** "The hot path is gRPC because the protobuf is half the size of the JSON."
**Related:** RPC, Protocol Buffers, streaming, HTTP/2
**Plain:** A fast way for services to call each other's functions, sending compact data over a modern web connection. Ready-made code lets programs in many languages talk to it.
**Simple:** Two kitchens in one restaurant pass orders through a quick hatch with short codes instead of writing long notes.

### Protocol Buffers (protobuf)
**Meaning:** Binary serialisation with a `.proto` schema defining messages and fields by number. It is compact and fast, and field numbers are a compatibility contract.
**Usage:** "Never reuse a protobuf field number, mark the old one reserved."
**Related:** gRPC, serialization, schema evolution
**Plain:** A way to pack data into small, fast binary messages, following a schema (a written layout) that numbers each field. Those numbers must never be reused for something else.
**Simple:** Lockers are numbered. Locker 7 always holds shoes; even after shoes are dropped, nobody puts lunch in locker 7.

### JSON-RPC
**Meaning:** A lightweight RPC protocol over JSON request/response envelopes with `method`, `params`, `id`, and `result` or `error`. Common for tooling and blockchain APIs.
**Usage:** "The JSON-RPC `id` lets the client match out-of-order replies."
**Related:** RPC, request/response, JSON
**Plain:** A simple way to call functions on a server using JSON messages that name the function, its inputs and an ID. The reply carries either a result or an error, plus that ID.
**Simple:** You send three numbered notes to a friend. Their replies come back mixed up, but the numbers tell you which answer goes with which note.

### Webhook
**Meaning:** An HTTP callback the provider sends to your endpoint when an event happens, signed and retried by the sender. The receiver must acknowledge quickly and verify the signature.
**Usage:** "Verify the webhook signature before you enqueue the job."
**Related:** event, signature verification, idempotency
**Plain:** When something happens, a service sends a web request to an address you chose, signing and retrying it. Your side must reply quickly and check the signature.
**Simple:** A pizza shop texts you 'out for delivery' the moment the driver leaves, instead of you calling every five minutes.

### Webhook signature
**Meaning:** An HMAC over the raw request body with a shared secret, proving the sender and that the body was not altered. Parsing the body first breaks verification. A signed timestamp with a short tolerance keeps old requests from being replayed.
**Usage:** "Compute the webhook signature over the raw bytes, not the parsed JSON."
**Related:** webhook, HMAC, raw body
**Plain:** A secret-key code computed over the exact incoming message, proving who sent it and that nothing was changed. A signed timestamp stops old messages from being sent again later.
**Simple:** A letter arrives with a wax seal only your friend's stamp can make. A broken or wrong seal means you throw it away.

### Event (async event)
**Meaning:** A fact that already happened, named in the past tense, delivered asynchronously to interested consumers. It differs from a command, which requests an action.
**Usage:** "Publish `OrderPaid`, not `PayOrder`, downstream only reacts to facts."
**Related:** webhook, message queue, command
**Plain:** A message announcing something that already happened, named in the past tense, sent to anyone interested. It differs from a command, which asks for something to be done.
**Simple:** A shop's bell rings 'Order paid!' and the packing team starts boxing, instead of someone shouting 'Go pay the order!'

### Pagination
**Meaning:** Splitting a large collection into pages a client can fetch in sequence. The server must return a stable order plus the next-page handle.
**Usage:** "Paginate with a cursor so new rows mid-scroll do not duplicate entries."
**Related:** offset pagination, cursor pagination, limit
**Plain:** Splitting a long list into pages that an app fetches one after another. The server keeps a steady order and says how to get the next page.
**Simple:** A photo app shows twenty pictures, then loads twenty more as you scroll down.

### Cursor pagination
**Meaning:** Paging by an opaque token encoding the last-seen item, rather than a page number. It stays correct when items are inserted or deleted between requests.
**Usage:** "Cursor pagination is stable while users create orders during the scroll."
**Related:** pagination, offset pagination, keyset pagination
**Plain:** Fetching the next page using a hidden bookmark that points to the last item you saw, instead of a page number. It stays correct when items are added or removed meanwhile.
**Simple:** You put a bookmark after the last comment you read. New comments appear above, but you still continue exactly where you stopped.

### Offset pagination
**Meaning:** Paging by skipping N rows (`LIMIT`/`OFFSET`, `page=3`). Simple, but inserts shift windows and deep offsets get slow.
**Usage:** "Offset pagination duplicates rows here because the list mutates between pages."
**Related:** pagination, cursor pagination
**Plain:** Fetching pages by skipping items: 'page 3' means skip the first two pages' worth. Simple, but new items shift what you see, and skipping very many gets slow.
**Simple:** You're reading page 2 of comments. Someone posts a new one, everything shifts down, and page 3 starts with a comment you already read.

### Keyset pagination
**Meaning:** Paging where the last key of the previous page is the filter for the next, using an index. It is cursor pagination with an explicit sort key.
**Usage:** "Keyset on `(created_at, id)` keeps deep pages fast."
**Related:** cursor pagination, index, offset pagination
**Plain:** Fetching the next page by asking for items after the last one you saw, by a sorted value such as its time. A lookup index keeps this fast even far into the list.
**Simple:** A diary sorted by date: to continue, you say 'show entries after March 5' instead of counting pages.

### Rate limiting
**Meaning:** Throttling how many requests a caller may make per window, answered with 429 and `Retry-After` or rate headers. It protects capacity and stops abuse.
**Usage:** "Rate limit per API key, not per IP, behind the NAT the office shares one address."
**Related:** throttling, quota, 429, Retry-After
**Plain:** A server limits how many requests each caller may send in a short time. Extra requests get a 'too many' reply saying when to try again.
**Simple:** A ticket machine lets each person print five tickets per minute; the sixth press shows 'wait a moment'.

### Throttling
**Meaning:** Deliberately slowing or shedding requests when a limit is exceeded, as opposed to a hard quota. Clients should back off with jitter.
**Usage:** "The gateway throttles at 100 rps per tenant and queues the rest."
**Related:** rate limiting, backpressure, load shedding
**Plain:** When callers go over a limit, the server deliberately slows down or drops extra requests rather than cutting them off completely. Callers should wait a bit longer before retrying.
**Simple:** A busy coffee shop lets in only a few customers at a time while the rest wait outside.

### Quota
**Meaning:** The total allowance over a longer period, distinct from the short-window rate. Exceeding it is a billing or plan event, not just a slowdown.
**Usage:** "The monthly quota is out, the key needs a plan upgrade."
**Related:** rate limiting, billing, usage metering
**Plain:** The total amount you may use over a long period, like a month, separate from short-term speed limits. Running out is a plan or billing matter, not just a slowdown.
**Simple:** Your phone plan includes 10 gigabytes a month. Once it's used up, you must buy more.

### Backoff (exponential backoff)
**Meaning:** Retrying with increasing delays, usually doubling plus random jitter, to let a struggling dependency recover. It beats hammering it on a fixed timer.
**Usage:** "Retry with exponential backoff and jitter, or every client retries in lockstep."
**Related:** retry, jitter, circuit breaker
**Plain:** After a failure, a program retries but waits longer each time, often doubling the wait plus a little randomness. This gives a struggling service time to recover.
**Simple:** Your call doesn't connect. You try after 1 minute, then 2, then 4, instead of redialing nonstop.

### Jitter
**Meaning:** Randomisation added to retry delays or cache lifetimes so many clients do not synchronise. Without it, retries form a thundering herd.
**Usage:** "Add jitter to the backoff so a thousand workers do not retry together."
**Related:** backoff, thundering herd, retry
**Plain:** A small random amount added to waiting times so many programs don't all act at the same instant. Without it, retries pile up together.
**Simple:** After a fire drill, each class waits a slightly different random time to go back inside, so the doors don't jam.

### Idempotency key
**Meaning:** A client-supplied unique value, usually a UUID in a header, that lets the server deduplicate a retried operation and return the original result. Standard for payment creation. Servers usually keep the key and result for at least 24 hours.
**Usage:** "Send an idempotency key so a retried checkout cannot double-charge."
**Related:** idempotency, deduplication, payment intent
**Plain:** The app attaches a unique ID to an action. If it sends the same request again, the server recognizes the ID and returns the first result instead of doing it twice.
**Simple:** You tap Pay, the screen freezes, you tap again. Because both taps carry the same receipt number, you're charged once.

### Deduplication
**Meaning:** Detecting that work already happened and returning the stored result instead of repeating it. It needs a durable record keyed by a stable identifier.
**Usage:** "Deduplicate webhook deliveries by their event id before processing."
**Related:** idempotency key, webhook, at-most-once delivery
**Plain:** Noticing that a piece of work was already done and returning the saved result instead of repeating it. It needs a lasting record keyed by a stable ID.
**Simple:** The mail room keeps a list of package numbers. A package that arrives twice is recognized and not delivered again.

### BFF (Backend for Frontend)
**Meaning:** A server written for one frontend's exact needs, aggregating internal services into the shapes and payloads that client wants. Each client gets its own BFF.
**Usage:** "The mobile BFF stitches three services into one screen-shaped response."
**Related:** API gateway, aggregation, microservices
**Plain:** A server built just for one app's screens. It gathers data from several internal services and packs it into exactly the shape that app wants.
**Simple:** A personal shopper visits three stores and hands you one bag holding exactly the outfit you asked for.

### API gateway
**Meaning:** The edge component that routes requests, enforces auth and rate limits, and terminates TLS for backend services. It is a policy point, not a business-logic home.
**Usage:** "Put auth and rate limiting in the API gateway so services stay simple."
**Related:** BFF, reverse proxy, edge
**Plain:** The front door for requests to backend services: it routes each request, checks logins, enforces limits and handles encryption. It applies rules, not business logic.
**Simple:** A hotel front desk checks your ID and sends you to the right room, but never cooks or cleans.

### OpenAPI (Swagger)
**Meaning:** The standard specification describing a REST API's paths, operations, schemas and security, from which docs and clients are generated. It is the contract artifact.
**Usage:** "Generate the client from the OpenAPI spec instead of hand-writing fetch calls."
**Related:** schema, contract, code generation
**Plain:** A standard written description of a web service's addresses, actions, data shapes and login rules. Tools turn it into documentation and ready-made code.
**Simple:** A detailed instruction booklet for a vending machine lists every button and what it returns, so anyone can build a matching remote.

### problem details (RFC 9457)
**Meaning:** A standard JSON format for HTTP API errors with the fields `type`, `title`, `status`, `detail` and `instance`, plus your own extensions. It is sent as `application/problem+json` and replaces home-made error formats. RFC 9457 superseded RFC 7807.
**Usage:** "Return problem details so every client parses errors the same way."
**Related:** error response, status code, REST, OpenAPI
**Plain:** A standard way to describe web errors as structured data, with fields like type, title, status and detail. It replaces each service inventing its own error format.
**Simple:** Every car's dashboard uses the same warning lights, so any driver knows what a red battery icon means.

### HATEOAS
**Meaning:** Representing state and available transitions as hypermedia controls in REST responses. It is widely admired and rarely implemented beyond links.
**Usage:** "Strict HATEOAS lost to a typed client, the links were unreadable in practice."
**Related:** REST, hypermedia, affordance
**Plain:** Web service responses include links showing which actions are possible next, so the app discovers what it can do from the reply itself. Much admired, rarely done beyond basic links.
**Simple:** An order page shows 'Cancel' and 'Track' buttons only while those actions are still possible.

### Request/response
**Meaning:** The synchronous exchange where a caller sends one request and awaits one response. It is the default for reads and commands over HTTP.
**Usage:** "The report job is too slow for request/response, make it async with a status endpoint."
**Related:** RPC, webhook, async job
**Plain:** A caller sends one request and waits for one reply before moving on. It is the usual way to read data or ask for something over the web.
**Simple:** You ask a shop clerk if a shoe comes in size 9 and wait at the counter until they answer.

### Async job (background job)
**Meaning:** Work deferred to a queue and executed later by a worker, with status tracked by the caller. The request returns a job reference, not the result.
**Usage:** "Return `202 Accepted` with the job id, the client polls for the export."
**Related:** queue, 202 Accepted, polling
**Plain:** Slow work is put in a queue and done later by a worker. The request gets back a job number right away, not the result, and the caller checks status later.
**Simple:** A dry cleaner hands you a ticket now; you come back tomorrow to pick up your shirt.

### Polling
**Meaning:** Repeatedly requesting status until a job or state reaches the desired point. Simple, and it wastes requests without backoff.
**Usage:** "Poll every two seconds with backoff, capped at a minute."
**Related:** webhook, subscription, async job
**Plain:** Asking again and again whether a job is finished or something changed. Simple, but it wastes requests unless the wait between asks grows.
**Simple:** A kid in the back seat asks 'Are we there yet?' every few minutes.

### Long polling
**Meaning:** A poll the server holds open until data is ready or a timeout expires, then the client immediately re-polls. An old technique for near-real-time updates.
**Usage:** "Long polling works until we adopted WebSockets for presence."
**Related:** polling, WebSocket, Server-Sent Events
**Plain:** The app asks the server for news, and the server holds the question open until something arrives or time runs out. Then the app immediately asks again.
**Simple:** You ask a friend to call you back only when dinner is ready. As soon as they call, you ask about dessert.

### Server-Sent Events (SSE)
**Meaning:** A one-way text/event-stream over HTTP where the server pushes events the browser receives via `EventSource`. It is simpler than WebSocket for server-to-client feeds.
**Usage:** "Stream the build logs over SSE, the browser reconnects automatically."
**Related:** WebSocket, streaming, EventSource
**Plain:** The browser keeps one web connection open and the server pushes a stream of text updates down it. One-way only, and simpler than a two-way connection.
**Simple:** A sports app shows live score updates arriving by themselves while you watch, without you tapping anything.

### WebSocket
**Meaning:** A full-duplex persistent connection upgraded from HTTP, carrying framed messages both ways. It suits chat, collaboration, and live feeds where the client also sends.
**Usage:** "WebSocket for the chat room, SSE is enough for the notifications feed."
**Related:** SSE, long polling, connection upgrade
**Plain:** A connection that stays open after starting as a normal web request, letting both browser and server send messages anytime. Good for chat and live collaboration.
**Simple:** In a group chat, your messages and your friends' replies flow both ways instantly, without anyone refreshing.

### Circuit breaker
**Meaning:** A guard that stops calling a failing dependency for a cooldown and lets a few trial requests through to test recovery. It prevents cascading failures.
**Usage:** "The circuit breaker opened after ten failures, the fallback served stale data."
**Related:** backoff, timeout, bulkhead
**Plain:** A circuit breaker stops an app from repeatedly trying to use a broken service. It waits a while, then lets a few test attempts go through to see if the service is fixed.
**Simple:** Your app tries to load a map, but the map server is down. The circuit breaker stops it from trying again for a while, then lets it try once to see if the server is back.

### Timeout (request timeout)
**Meaning:** The deadline after which a caller abandons a request and treats it as failed. Every hop needs one, or a slow dependency hangs the whole chain.
**Usage:** "No timeout on the downstream call was the whole incident."
**Related:** deadline propagation, circuit breaker, retry deadline
**Plain:** The longest a caller will wait for a reply before giving up and treating it as failed. Every step needs one, or one slow service can freeze everything behind it.
**Simple:** You wait on hold for ten minutes, then hang up and try another number instead of waiting forever.

### Bulkhead
**Meaning:** Isolating dependencies into separate resource pools so one slow service cannot consume all threads or connections. Named for ship compartments.
**Usage:** "Give the search pool its own bulkhead so reports cannot starve it."
**Related:** circuit breaker, thread pool, isolation
**Plain:** Each dependency gets its own separate set of resources, so one slow service can't use up everything. Named after walls dividing a ship into sealed sections.
**Simple:** A ship has sealed compartments. One floods, but the walls keep water out of the rest, so it stays afloat.

### N+1 query
**Meaning:** Issuing one query for a list, then one extra per row for related data, instead of a single join or batch. It appears in ORMs and GraphQL resolvers alike.
**Usage:** "That page is an N+1, eager-load the author or batch it."
**Related:** resolver, eager loading, data loader
**Plain:** Fetching a list with one database question, then asking again separately for each item's details, instead of one combined question. Pages slow down as the list grows.
**Simple:** A teacher gets the class list, then walks to the office once per student to fetch each report card.

### Data loader
**Meaning:** A per-request batching and caching helper that coalesces individual loads into one batched query and memoises results. It is the standard N+1 cure in GraphQL.
**Usage:** "Route the field through a data loader, it collapses a thousand loads into one."
**Related:** N+1 query, resolver, batching
**Plain:** A helper that gathers many separate data requests made during one page load into a single batched lookup, and remembers results. It fixes the many-small-lookups problem.
**Simple:** Instead of fetching each report card separately, the teacher hands the office one list and gets all the cards in one trip.

### Contract testing
**Meaning:** Tests that verify a provider still satisfies the API contract its consumers expect, run in the provider's pipeline. A failing contract blocks a breaking release.
**Usage:** "The contract test failed before the consumer's integration run did."
**Related:** OpenAPI, breaking change, consumer-driven contract
**Plain:** Tests run by a service's team to check it still matches what the apps using it expect. A failing test stops a breaking change from being released.
**Simple:** A plug factory tests every plug against the wall-socket shape before shipping, so no plug that won't fit leaves the building.

### DTO (Data Transfer Object)
**Meaning:** A plain shape for moving data across a boundary, separate from internal domain objects. Its fields are the public contract.
**Usage:** "Map the domain object to a DTO at the edge, do not serialise the entity."
**Related:** serialization, schema, API contract
**Plain:** A simple container for data sent between parts of a system, kept separate from the program's internal objects. Its fields are what outsiders are promised to receive.
**Simple:** A shop packs only the items you ordered into a neat box, not the whole messy storeroom shelf they came from.

### SDK (Software Development Kit)
**Meaning:** A packaged client library wrapping an API's calls, auth, retries and types for a language. It hides the wire protocol behind function calls.
**Usage:** "Use the payments SDK instead of hand-signing requests."
**Related:** client library, API contract, generated client
**Plain:** A ready-made code library for one programming language that wraps a service's requests, logins, retries and data types into simple function calls.
**Simple:** Instead of wiring a doorbell yourself, you buy a kit: press the button and it just rings.

### SDK generation (generated client)
**Meaning:** Producing a client library from an API specification such as OpenAPI or a GraphQL schema. Generated clients stay current when the spec is the source of truth.
**Usage:** "Regenerate the SDK on every spec change, hand edits drift."
**Related:** OpenAPI, SDK, code generation
**Plain:** Automatically building a code library from a service's written description. When that description is kept as the single source, the library stays up to date.
**Simple:** A furniture shop prints the assembly booklet straight from the design file, so the booklet always matches the latest model.

### path parameter (route parameter)
**Meaning:** A variable segment of a URL path, declared in a route pattern like /users/:id or /users/{id}, whose value the router extracts and passes to the handler. It identifies a specific resource, unlike query parameters, which filter or modify.
**Usage:** "Take the order ID as a path parameter and the page size as a query parameter."
**Related:** URL routing (web routing), query string, route handler (controller action), URL (Uniform Resource Locator)
**Plain:** A part of a web address that changes to point to a specific item, like the number in /users/42 that picks user 42.
**Simple:** Like the room number on a hotel key: same hotel, but it picks your exact room.

### percent-encoding (URL encoding)
**Meaning:** Encoding characters that are reserved or unsafe in a URL as a percent sign followed by two hex digits of their UTF-8 bytes, for example a space as %20. Encoding each component correctly prevents broken links and injection bugs.
**Usage:** "The search breaks on '&' because the query value isn't percent-encoded."
**Related:** URL (Uniform Resource Locator), query string, path parameter (route parameter)
**Plain:** A way to write special characters, like spaces or symbols, in a web address by replacing them with a percent sign and a code.
**Simple:** Like spelling out 'and' instead of writing '&' on a form that doesn't accept symbols.

### HTTP header (request header, response header)
**Meaning:** A name/value line of metadata sent before the body of an HTTP request or response, such as Content-Type, Authorization, Cache-Control or Set-Cookie. Headers control content negotiation, caching, authentication and security policies.
**Usage:** "Log the request headers, I think the proxy is stripping the auth header."
**Related:** Header: Content-Type, Header: Authorization, Payload, CORS
**Plain:** Extra information sent along with every web request and reply, describing things like what kind of data it is or who is asking.
**Simple:** Like the details written on the outside of a parcel: sender, contents, fragile, handle with care.

### route handler (controller action)
**Meaning:** The function or class method that runs for a matched route, reads the request (parameters, body, headers) and returns a response. In MVC frameworks these are grouped into controllers.
**Usage:** "Keep the route handler thin; move the pricing logic into a service."
**Related:** URL routing (web routing), middleware, path parameter (route parameter), MVC
**Plain:** The piece of code on a server that runs when someone visits a particular web address and decides what to send back.
**Simple:** Like the clerk at a specific counter who handles only passport requests.

### URL routing (web routing)
**Meaning:** Mapping an incoming URL path and HTTP method to the code that should handle it, on the server or in the browser. A router matches patterns, extracts parameters and dispatches to handlers or views.
**Usage:** "The router matches /users/new as an ID because that route is registered first."
**Related:** route handler (controller action), path parameter (route parameter), Client-side routing
**Plain:** The part of an app that looks at the web address someone asked for and decides which piece of code should answer.
**Simple:** A receptionist reading the room number on a visitor's slip and sending them to the right office.

### serverless function (FaaS function)
**Meaning:** A function deployed to a platform that runs it on demand in response to HTTP requests or events, scales it automatically and bills per invocation, with no servers for the developer to manage. Cold starts and execution time limits are the main trade-offs.
**Usage:** "Handle the webhook with a serverless function, it only fires a few times an hour."
**Related:** cold start, edge function, event-driven architecture
**Plain:** A small piece of code that a cloud provider runs only when needed, handling all the machines behind the scenes. You pay only when it runs.
**Simple:** Like calling a taxi instead of owning a car: it appears when needed and you pay per ride.

### template engine (server-side templating)
**Meaning:** A library that renders text, usually HTML, by filling a template's placeholders, loops and conditionals with data, such as Jinja, EJS, Handlebars or Twig. Good engines auto-escape output to prevent XSS.
**Usage:** "Render the email with the template engine, don't concatenate HTML strings."
**Related:** server-side rendering (SSR), XSS (cross-site scripting), insecure template rendering
**Plain:** A tool that builds web pages by filling blanks in a ready-made layout with real information, like names and prices.
**Simple:** Like a form letter: 'Dear ___' gets filled in with each person's name.

### web server
**Meaning:** Software that accepts HTTP connections and responds by serving static files, proxying to application servers or running app code, such as Nginx, Apache httpd or Caddy. It typically also handles TLS, compression and logging.
**Usage:** "Let the web server serve static assets and proxy only API calls to the app."
**Related:** reverse proxy, HTTP header (request header, response header), TLS
**Plain:** A program that waits for browsers to ask for web pages and sends back the right files or answers.
**Simple:** Like a waiter taking orders and bringing dishes back from the kitchen.

### API client (HTTP client tool)
**Meaning:** A tool for composing and sending HTTP requests by hand and inspecting the responses, such as curl on the command line or graphical apps like Postman, Insomnia or Bruno. Teams use them to explore, debug and share collections of API calls.
**Usage:** "Paste the curl from the browser's network tab into your API client and replay it."
**Related:** REST API, OpenAPI (Swagger), HTTP method (verb)
**Plain:** A program that lets developers send requests to a web service by hand and see exactly what comes back, to test or explore it.
**Simple:** Like a phone you can use to call a company's service line and hear the raw answer, without going through their app.

### API documentation (API docs)
**Meaning:** Documentation describing an API's endpoints, parameters, authentication, error codes and examples, often generated from an OpenAPI or similar spec and paired with guides. Accurate docs are a main driver of how quickly integrators succeed.
**Usage:** "The API documentation is generated from the OpenAPI file, so update the spec, not the page."
**Related:** OpenAPI (Swagger), API-first design, REST API
**Plain:** The instructions that explain how other programs can talk to a service: what to ask for, how to ask, and what answers come back.
**Simple:** Like a restaurant menu that lists every dish, how to order it and what arrives.

### application server (app server)
**Meaning:** The process that runs application code to handle requests, such as a Node.js process, Gunicorn, Puma or a Java servlet container, usually placed behind a web server or load balancer that handles TLS, static files and buffering.
**Usage:** "Nginx terminates TLS and forwards to four Gunicorn application server workers."
**Related:** web server, Reverse Proxy, WSGI / ASGI
**Plain:** The program on a server that actually runs a website's logic, like checking logins or saving orders, usually sitting behind a front-door server.
**Simple:** Like the kitchen of a restaurant, while the web server is the waiter who takes and delivers orders.

### URL-encoded form body (application/x-www-form-urlencoded)
**Meaning:** The default encoding for HTML form submissions, where fields are sent as key=value pairs joined by &, with special characters percent-encoded. It suits small text data; file uploads need multipart/form-data instead.
**Usage:** "The OAuth token endpoint expects a URL-encoded form body, not JSON."
**Related:** multipart/form-data, query string (query parameters), percent-encoding (URL encoding)
**Plain:** The simplest way a web form sends what you typed to the server: each field's name and value joined into one line of text.
**Simple:** Like a note reading name=Ana&city=Lisbon, with awkward characters swapped for codes.

### multipart/form-data
**Meaning:** An HTTP body encoding that splits a request into parts separated by a boundary string, each with its own headers. It is used for HTML forms that upload files, because binary data can be sent without text encoding.
**Usage:** "The avatar upload fails because the client sets the Content-Type without the multipart boundary."
**Related:** URL-encoded form body (application/x-www-form-urlencoded), Header: Content-Type, File upload handling
**Plain:** A way of sending a form to a server in separate labeled sections, which is how websites upload files such as photos.
**Simple:** Like a parcel with separate labeled envelopes inside: one for the letter, one for the photos.

### Nginx
**Meaning:** An open-source, event-driven web server widely used as a reverse proxy, load balancer, TLS terminator and static file server. Its asynchronous architecture handles many concurrent connections with little memory.
**Usage:** "Add a location block in Nginx to proxy /api to the backend and cache the static assets."
**Related:** web server, Reverse Proxy, load balancer
**Plain:** Popular software that sits at the front of many websites, sending visitors' requests to the right place and serving files quickly.
**Simple:** Like a busy building's front desk that directs every visitor to the right office.

### PATCH vs PUT (partial vs full update)
**Meaning:** Two HTTP methods for modifying resources: PUT replaces the whole resource with the sent representation and is idempotent, while PATCH applies a partial change, described in formats like JSON Merge Patch or JSON Patch, and is not guaranteed idempotent.
**Usage:** "Use PATCH for the email change; a PUT without the other fields would wipe them."
**Related:** HTTP method (verb), Idempotent method, REST API
**Plain:** Two ways to update data through a web service: one replaces the whole record, the other changes only the parts you send.
**Simple:** PUT is reprinting a whole form; PATCH is correcting one line on it with a pen.

### filtering and sorting (collection query parameters)
**Meaning:** Conventions for letting clients narrow and order a collection through query parameters, such as ?status=open&sort=-created_at. Good designs allowlist filterable and sortable fields, back them with indexes, and combine them with stable pagination.
**Usage:** "Only allow sorting on indexed fields, or ?sort=description will table-scan."
**Related:** Pagination, query string (query parameters), REST API
**Plain:** Ways to ask a web service for just the items you want, in the order you want, by adding options to the web address.
**Simple:** Like asking a shop assistant for only red shirts, size medium, cheapest first.

### web scraping (crawling)
**Meaning:** Programmatically fetching web pages and extracting data from their HTML or rendered DOM; crawling is following links to discover pages. Responsible scrapers respect robots.txt, terms and rate limits, and sites defend with bot detection.
**Usage:** "The scraper broke again because they renamed the price element's class."
**Related:** Puppeteer (headless Chrome automation), robots.txt, rate limiting, bot detection
**Plain:** Using a program to visit web pages automatically and copy out information, such as prices or headlines, instead of reading them by hand.
**Simple:** Like sending a helper to copy prices from every shop window on the street into a notebook.

### WSGI / ASGI
**Meaning:** Python standard interfaces between web servers and application frameworks. WSGI is synchronous, one request per call; ASGI is its asynchronous successor supporting WebSockets and long-lived connections. Gunicorn serves WSGI apps like Flask; Uvicorn serves ASGI apps like FastAPI.
**Usage:** "Switch to an ASGI server if you want WebSockets in Django."
**Related:** application server (app server), web server, async/await
**Plain:** Agreed ways for Python web programs to plug into the server software that receives visitors' requests. The newer one handles many waiting connections better.
**Simple:** Like a standard plug shape, so any Python appliance fits any server socket.

### API-first design
**Meaning:** Designing and agreeing an API's contract, usually as an OpenAPI or similar spec, before writing the implementation. Frontend, backend and partners can then build in parallel against mocks, and the spec drives docs, SDKs and validation.
**Usage:** "We're API-first: the OpenAPI spec gets reviewed before anyone writes a handler."
**Related:** OpenAPI (Swagger), API documentation (API docs), contract-first development (interface first)
**Plain:** Planning exactly how a service will be talked to before building it, so different teams can work at the same time using that plan.
**Simple:** Like agreeing the plug and socket shape before two factories start making lamps and outlets.

### BaaS (Backend as a Service)
**Meaning:** A hosted platform that provides ready-made backend features, such as authentication, database, file storage, realtime updates and functions, used directly from client SDKs. Firebase and Supabase are examples; it trades backend code for vendor lock-in.
**Usage:** "For the prototype we'll use a BaaS for auth and storage instead of writing an API."
**Related:** serverless (FaaS, function as a service), Edge function (edge runtime), vendor lock-in
**Plain:** A ready-made online service that gives an app logins, data storage and file storage, so the team doesn't have to build its own server.
**Simple:** Like renting a fully equipped kitchen instead of building one before opening a food stall.

### batch endpoint (bulk API)
**Meaning:** An API endpoint that accepts many operations or records in one request, reducing round trips and rate-limit cost. It must define size limits and whether it is all-or-nothing or reports per-item results with individual errors.
**Usage:** "Use the bulk endpoint for the import; ten thousand single POSTs will hit the rate limit."
**Related:** rate limiting, Idempotency key, REST API
**Plain:** A way to send a service many items or instructions in one go, instead of one request per item.
**Simple:** Like mailing one box of fifty letters instead of fifty separate envelopes.

### CGI (Common Gateway Interface)
**Meaning:** An early standard in which a web server starts a new external program for each request, passing request data in environment variables and stdin and reading the response from stdout. Process-per-request overhead led to FastCGI and in-process modules.
**Usage:** "That legacy form still posts to a Perl script in cgi-bin."
**Related:** FastCGI, web server, application server (app server)
**Plain:** An old method where a web server runs a separate small program every time someone visits a page, and sends back whatever it prints.
**Simple:** Like hiring and training a new cook for every single order, then letting them go.

### FastCGI
**Meaning:** A protocol that improves on CGI by keeping application processes running and sending them many requests over a socket. Nginx commonly talks FastCGI to PHP-FPM, a process manager pool of PHP workers.
**Usage:** "Bump pm.max_children in PHP-FPM; Nginx is returning 502s when the FastCGI pool is exhausted."
**Related:** CGI (Common Gateway Interface), Nginx, application server (app server)
**Plain:** A faster way for web servers to run programs: the programs stay running and handle visitor after visitor, instead of restarting each time.
**Simple:** Like keeping a team of cooks on shift rather than hiring a new one per order.

### tRPC
**Meaning:** A TypeScript library for building APIs as typed procedures called from the client, with types inferred directly from the server code rather than generated from a schema. It suits full-stack TypeScript monorepos where client and server ship together.
**Usage:** "Rename the field in the tRPC router and the frontend fails to compile immediately."
**Related:** RPC (Remote Procedure Call), TypeScript (TS), GraphQL
**Plain:** A tool for TypeScript apps that lets the website call server functions directly, with the code editor catching mismatches before anything runs.
**Simple:** Like a phone that won't even dial if you ask for an extension that doesn't exist.

### QUERY method (HTTP QUERY)
**Meaning:** An HTTP method, defined in RFC 10008, for sending a query in the request body while remaining safe and idempotent. It fills the gap between GET, which has URL length and logging issues, and POST, which caches and proxies cannot treat as a read.
**Usage:** "The search filter no longer fits in a URL, offer QUERY and keep POST for older clients."
**Related:** HTTP method, safe method, idempotent method, HTTP cache
**Plain:** A web request for looking things up that can carry a long, detailed question.
**Simple:** Handing the librarian a full page of search wishes instead of shouting a title.

### AsyncAPI
**Meaning:** A specification for describing event-driven and message-based APIs, including channels, messages and protocols such as Kafka, MQTT or WebSocket. It does for events what OpenAPI does for request and response APIs.
**Usage:** "Document the order events in AsyncAPI so consumers can generate their types."
**Related:** OpenAPI, event, message broker, contract testing
**Plain:** A standard way to describe the messages that programs send each other.
**Simple:** A printed radio schedule: which channel, when, and what kind of programme.

### GraphQL federation (supergraph)
**Meaning:** Composing several independently owned GraphQL services into one schema behind a router, which plans and splits each query. Teams work separately, at the price of a composition step and harder debugging.
**Usage:** "With GraphQL federation, the reviews team adds its field to Product without touching our service."
**Related:** GraphQL, schema, API gateway, microservices
**Plain:** Joining the data services of several teams so they look like a single one.
**Simple:** One hotel reception that quietly asks housekeeping, kitchen and spa for you.

### persisted queries (trusted documents)
**Meaning:** GraphQL queries registered on the server ahead of time, so clients send only an identifier. Requests get smaller and cacheable, and a server that accepts only registered queries blocks arbitrary expensive ones.
**Usage:** "Switch production to persisted queries and reject everything else."
**Related:** GraphQL query, query complexity, allowlist, HTTP cache
**Plain:** Agreeing on the questions beforehand so that only a short number is sent.
**Simple:** Ordering number 23 at a takeaway that cooks nothing off the menu.

### over-fetching and under-fetching
**Meaning:** Two API design problems: responses carrying more data than the client needs, or too little, which forces extra requests. GraphQL, sparse fieldsets and a BFF are common answers.
**Usage:** "The list view downloads full order histories, that's plain over-fetching."
**Related:** GraphQL, BFF, N+1 query, DTO
**Plain:** Getting far more information than needed, or so little that you must ask again.
**Simple:** Buying the whole menu for one coffee, or going back to the counter for each spoon.

### RSS feed (Atom feed, web feed)
**Meaning:** An XML file listing a site's latest entries so that readers and other programs can follow it without an account. Podcasts are still distributed this way.
**Usage:** "Generate an RSS feed for the changelog, people asked for it again."
**Related:** XML, polling, sitemap
**Plain:** A file that lets programs tell you when a website has something new.
**Simple:** A magazine subscription where you keep the list of titles, not the publisher.

### API (web API, endpoint collection)
**Meaning:** In web development, the set of URLs a server offers so that frontends, mobile apps and other services can read and change data, usually over HTTP with JSON. It defines which requests are allowed, what to send and what comes back.
**Usage:** "The frontend is done, we're just waiting for the orders API."
**Related:** endpoint, REST, GraphQL, JSON
**Plain:** An API (application programming interface) is the agreed way for one program to ask another for information or actions over the internet.
**Simple:** A drive-through window: a fixed menu, you order in the expected way and get your food without entering the kitchen.

### endpoint
**Meaning:** One callable address of a web API together with its HTTP method, such as GET /users/42 or POST /orders. Each endpoint has its own inputs, responses and permission rules, and is handled by a particular piece of server code.
**Usage:** "Add a POST endpoint for invites and reuse the existing auth middleware."
**Related:** API, route handler, HTTP method, REST
**Plain:** A specific web address on a server that does one job, such as listing your orders or creating a new one.
**Simple:** One button on a vending machine: pressing it gets one particular thing.

### REST API design (resource naming)
**Meaning:** Shaping an API around resources: plural nouns in paths such as /users/42/orders, HTTP methods for the action and fitting status codes for the result. Consistent naming, filtering and pagination let developers guess how new parts work.
**Usage:** "Rename /getAllUsers to GET /users, the method already says it's a read."
**Related:** REST, HTTP methods, status codes, pagination
**Plain:** Choosing clear, consistent web addresses for a server's data, named after things and not after commands.
**Simple:** A well-labeled filing cabinet: drawers named customers and invoices, and you open, add or remove in the same way everywhere.

### CRUD
**Meaning:** Create, read, update and delete, the four basic operations most web apps perform on records. In an HTTP API they usually map to POST, GET, PUT or PATCH and DELETE, and frameworks can generate much of this code.
**Usage:** "It's a plain CRUD admin panel, we don't need anything fancy."
**Related:** REST, HTTP methods, ORM, admin panel
**Plain:** The four everyday things you do with stored information: add it, look at it, change it and remove it.
**Simple:** Your phone contacts: you add a person, look them up, edit their number or delete them.

### public and private API
**Meaning:** A public API is offered to outside developers, with documentation, keys, limits and a promise not to break it. A private API serves only your own apps and can change freely, but it is still reachable on the internet and needs the same security.
**Usage:** "It's only a private API for our dashboard, so we can rename that field today."
**Related:** API key, API versioning, rate limiting, documentation
**Plain:** Some server interfaces are meant for anyone who signs up, others only for the company's own apps. Both must be protected.
**Simple:** A restaurant's printed menu for guests versus the staff meal, which can change any day but still needs a locked kitchen.

### third-party API (API integration)
**Meaning:** Calling another company's service from your app, for payments, maps or email. Keys stay on the server, and the code has to cope with rate limits, outages, changes and costs that are outside your control.
**Usage:** "Wrap the payment provider in one module so a change on their side hits one place."
**Related:** API key, webhook, rate limiting, SDK
**Plain:** Your website uses another company's service to do part of the job. If that service has a problem, your site has to handle it.
**Simple:** A café that buys bread from a bakery: it saves effort, but a late delivery is still the café's problem.

### API contract
**Meaning:** The agreed description of an API's requests, responses, types and errors that frontend and backend teams rely on. It is often written as an OpenAPI or GraphQL schema, which can generate types and be checked automatically.
**Usage:** "Let's agree the contract first, then you mock it and I build the endpoint."
**Related:** OpenAPI, schema, contract testing, API mocking
**Plain:** A written promise between the people building the two sides of an app about exactly what will be sent and what will come back.
**Simple:** A plug and socket standard: both makers can work separately because the shape is agreed in advance.

### error response format
**Meaning:** One consistent JSON shape for all API failures, with the right status code, a stable machine-readable code, a readable message and often a request ID. Problem Details (RFC 9457) is a standard for this. Internal stack traces stay out.
**Usage:** "Every endpoint returns errors differently, the client has three parsers just for that."
**Related:** HTTP status codes, Problem Details, request ID, error handling
**Plain:** When something goes wrong, the server always explains it in the same layout, so apps can react properly.
**Simple:** A standard rejection slip with the same boxes every time: reason code, explanation and reference number.

### API timeout and retry (client side)
**Meaning:** Limiting how long a client waits for a response and repeating failed calls carefully, with growing random delays and a maximum number of tries. Retries are safe for reads, while actions such as payments need an idempotency key.
**Usage:** "Add a timeout with AbortController and retry twice with backoff, but never the charge call."
**Related:** exponential backoff, jitter, idempotency key, AbortController
**Plain:** The app doesn't wait forever for an answer and tries again a few times, being careful not to do the same thing twice.
**Simple:** If a friend doesn't pick up, you hang up and call again later, not every second, and you don't order the gift twice.

### HMAC request signing
**Meaning:** The sender computes a keyed hash over the request, often including a timestamp, with a secret both sides know. The server recomputes and compares it in constant time, showing the request came from a key holder and wasn't changed.
**Usage:** "Sign the raw body plus the timestamp and reject anything older than five minutes."
**Related:** HMAC, webhook signature, replay attack, API key
**Plain:** The sender adds a fingerprint made with a shared secret. The receiver can tell whether anything was altered on the way.
**Simple:** A sealed envelope with a stamp only you and the recipient own: a broken or wrong seal means don't trust the letter.

### session affinity for WebSockets
**Meaning:** Load balancer routing that keeps sending one client to the same server. It matters when a live connection has setup steps over several HTTP requests, as with Socket.IO's polling fallback, or when connection state lives in one server's memory.
**Usage:** "Enable sticky sessions, the handshake keeps landing on a different instance."
**Related:** load balancer, sticky sessions, Socket.IO, pub/sub
**Plain:** When a website runs on several servers, each visitor keeps being sent to the one that already knows their live connection.
**Simple:** Going back to the same hairdresser who remembers what you were in the middle of discussing.

### Socket.IO
**Meaning:** A JavaScript library for live two-way messaging between browser and server. It uses WebSocket when it can, falls back to HTTP long polling and adds reconnection, named events and rooms. It has its own protocol, so a plain WebSocket client can't talk to it.
**Usage:** "Emit the new message to the room, everyone in that chat gets it."
**Related:** WebSocket, long polling, rooms, real-time
**Plain:** A code package that lets a website send updates back and forth instantly, as in a chat, and reconnects by itself.
**Simple:** A walkie-talkie set with channels: talk on one channel and everyone tuned to it hears you right away.

### WebSocket heartbeat (ping/pong)
**Meaning:** Small messages sent at intervals over a WebSocket to check that the other side is still there. If no pong returns in time, the connection is closed and reopened. It also keeps proxies from dropping idle connections.
**Usage:** "The load balancer cuts idle sockets, so send a heartbeat well before its timeout."
**Related:** WebSocket, WebSocket reconnect, idle timeout, keepalive
**Plain:** The two sides regularly ask each other "still there?" to notice when a connection has silently died.
**Simple:** On a long phone call you say "hello?" after a silence, and redial if nobody answers.

### WebSocket reconnect
**Meaning:** Client code that opens a new WebSocket after the old one drops, since browsers don't do it automatically. It waits with increasing random delays, signs in again, resubscribes and fetches the messages missed while offline.
**Usage:** "After reconnect, ask for everything since the last message ID or the chat has gaps."
**Related:** WebSocket heartbeat, exponential backoff, Socket.IO, offline handling
**Plain:** When a live connection breaks, for example in a tunnel, the app connects again and catches up on what it missed.
**Simple:** After a dropped call you ring back and ask "what was the last thing you heard?"

### presence (online status)
**Meaning:** Showing who is currently connected or viewing something in a web app, such as green dots or avatars on a document. The server tracks open connections and heartbeats, with a short grace period so a page reload doesn't flicker.
**Usage:** "Store presence in Redis with a short expiry and refresh it on each heartbeat."
**Related:** WebSocket, heartbeat, pub/sub, typing indicator
**Plain:** The little signs that show who is online or looking at the same page right now.
**Simple:** A sign-in board at an office entrance that flips your name to "in" and back to "out" when you leave.

### pub/sub for web apps
**Meaning:** A messaging pattern where server processes publish events to named channels and subscribers receive them. With several web servers, it lets a message arriving on one reach users connected to the others, often through Redis or a managed service.
**Usage:** "Chat only works for people on the same instance, put Redis pub/sub between them."
**Related:** Redis, WebSocket, message broker, horizontal scaling
**Plain:** One part announces news on a topic, and everyone who signed up for that topic hears it, without knowing each other.
**Simple:** A radio station broadcasts once, and every radio tuned to that frequency plays it.

### realtime collaboration (CRDT, operational transform)
**Meaning:** Letting several people edit the same content at once and end up with identical results. Operational transform adjusts incoming edits against concurrent ones, usually through a server. CRDTs are data structures designed to merge in any order. Yjs is a common CRDT library.
**Usage:** "Don't send the whole document on save, use a CRDT so two editors don't overwrite each other."
**Related:** CRDT, operational transform, Yjs, WebSocket
**Plain:** Several people type in the same document at the same time and nobody's changes get lost.
**Simple:** Friends adding sticky notes to one wall at once: every note stays, and everyone ends up seeing the same wall.

### WebRTC
**Meaning:** Browser APIs for sending audio, video and data directly between peers, used for video calls and screen sharing. Apps supply their own signaling to exchange connection details, plus STUN and TURN servers for getting through routers and firewalls.
**Usage:** "Calls fail on the office network, we need a TURN server as a relay."
**Related:** signaling server, STUN, TURN, peer-to-peer
**Plain:** Technology built into browsers that lets two people talk or video chat, often sending the picture straight from one device to the other.
**Simple:** A matchmaker swaps two people's phone numbers, then they talk directly. If that's impossible, a relay passes the words along.

### WebTransport
**Meaning:** A browser API for low-delay communication with a server over HTTP/3. It offers several independent streams and unreliable datagrams, so a lost packet in one stream doesn't stall the others, unlike a single WebSocket.
**Usage:** "Send cursor positions as WebTransport datagrams, old ones aren't worth resending."
**Related:** HTTP/3, QUIC, WebSocket, datagram
**Plain:** A newer way for a web page and server to exchange data quickly, where some messages may be dropped instead of causing delays.
**Simple:** Several conveyor belts instead of one: a jammed parcel on one belt doesn't stop the others.

### MVC (model-view-controller)
**Meaning:** A way to organize web backends: models hold data and rules, views build the HTML or response, and controllers receive requests and connect the two. Frameworks such as Ruby on Rails and Laravel are built around it.
**Usage:** "That price calculation belongs in the model, not in the controller or the template."
**Related:** controller, template engine, routing, ORM
**Plain:** Splitting a website's code into three parts: the information, what the visitor sees and the part that handles what they ask for.
**Simple:** In a restaurant, the waiter takes the order, the kitchen prepares the food and the plate presents it.

### controller, service and repository layers
**Meaning:** A layered backend structure. Controllers translate HTTP requests and responses, services hold business rules and repositories run database queries. Each layer can be tested and changed with less effect on the others.
**Usage:** "Move the discount logic into the service, the cron job needs it too."
**Related:** MVC, separation of concerns, dependency injection, ORM
**Plain:** Server code is sorted into one part that receives requests, one that makes decisions and one that reads and writes stored data.
**Simple:** At a pharmacy, one person takes your prescription, the pharmacist checks it and another fetches the box from storage.

### ORM (Prisma, Drizzle, TypeORM)
**Meaning:** An object-relational mapper lets web code read and write database rows as typed objects instead of writing SQL strings. It saves repetitive work and escapes values, but can produce slow queries, such as one query per item in a list.
**Usage:** "Check what Prisma actually sends, this page fires a query for every comment."
**Related:** N+1 query problem, SQL, database migration, query builder
**Plain:** A tool that lets programmers work with stored data in their normal programming language, and translates it into database commands.
**Simple:** An interpreter between you and a clerk who speaks another language: convenient, though sometimes it takes many trips to the counter.

### database migration (migration file)
**Meaning:** A versioned script that changes the database schema, such as adding a column, kept in the repository with the app code. Deployments apply pending migrations in order, so every environment ends up with the same structure.
**Usage:** "Don't edit the old migration, it already ran in production. Write a new one."
**Related:** schema, ORM, rollback, seed data
**Plain:** A written, numbered step that changes how data is organized, so every copy of the app gets the same change.
**Simple:** Numbered renovation instructions for identical apartments: follow them in order and every one ends up the same.

### seed data
**Meaning:** Sample or required records inserted by a script into a fresh database, such as test users, categories and roles. It lets developers and preview deployments work with realistic content right away without copying real customer data.
**Usage:** "Run the seed script after the reset, you'll get an admin user and some demo products."
**Related:** database migration, test fixtures, local development, preview deployment
**Plain:** Starter content put into an empty database so there's something to look at while building the app.
**Simple:** A furniture showroom puts books on the shelves so you can see how it looks in use.

### database connection in serverless functions
**Meaning:** Serverless platforms run many function instances that each open their own database connections, which can exhaust the database's limit during traffic spikes. Common fixes are a connection pooler, reusing the client between invocations or an HTTP-based database driver.
**Usage:** "Too many connections again, point the functions at the pooler URL."
**Related:** connection pooling, serverless, cold start, PgBouncer
**Plain:** Many short-lived pieces of server code all try to talk to the database at once, and it can only handle so many.
**Simple:** A hundred people each installing their own phone line to one helpdesk, instead of sharing a few lines in turn.

### transaction (database transaction in a request)
**Meaning:** A group of database changes made while handling a request that either all take effect or none do, such as creating an order and reducing stock. Keep external calls like payment APIs outside it, since they can't be rolled back.
**Usage:** "Wrap the order and stock update in a transaction so a crash can't leave half of it."
**Related:** ACID, rollback, isolation level, idempotency
**Plain:** Several changes that belong together are saved as one. If any step fails, everything goes back to how it was.
**Simple:** Swapping trading cards: both cards change hands, or neither does.

### soft delete
**Meaning:** Marking a record as deleted, often with a deleted_at timestamp, instead of removing the row. The app can offer undo and keep history, but every query must filter these rows out, and privacy rules may still require real deletion.
**Usage:** "Deleted projects still show in search, that query ignores the soft delete flag."
**Related:** trash bin, audit log, data retention, GDPR
**Plain:** Something you delete is only hidden at first, so it can be brought back.
**Simple:** The recycle bin on your computer: the file is out of sight but still there until you empty it.

### slug and ID in URLs (UUID)
**Meaning:** A slug is a readable address part made from a title, such as /blog/my-first-post. An ID identifies a record reliably; random UUIDs are hard to guess, unlike counting numbers. Neither replaces a permission check, and changed slugs need redirects.
**Usage:** "Use the ID plus slug in the path, then renaming the article won't break old links."
**Related:** URL, UUID, redirect, IDOR
**Plain:** Web addresses point to a particular item either with readable words or with a long unique code (UUID, a universally unique identifier).
**Simple:** A friend can be found by nickname or passport number: one is easy to read, the other never gets mixed up.

### job queue (BullMQ, Celery, Sidekiq)
**Meaning:** A list of background tasks that the web server adds to and separate worker processes carry out, so slow work such as sending mail or resizing images doesn't delay the response. Libraries add retries and scheduling. Common choices are BullMQ, Celery and Sidekiq.
**Usage:** "Don't generate the PDF inside the request, push it onto the queue."
**Related:** background job, worker, Redis, retry
**Plain:** The website writes down slow chores to be done later and answers you right away, while other programs work through the list.
**Simple:** A dry cleaner takes your coat, hands you a ticket at once and cleans it while you're gone.

### cron job (scheduled task)
**Meaning:** Code that runs automatically at set times, described by a cron expression, such as a nightly cleanup or daily report. Web hosts often trigger it by calling a protected endpoint. With several servers, make sure it runs only once.
**Usage:** "The digest went out three times, every instance runs its own cron."
**Related:** cron expression, job queue, background job, idempotency
**Plain:** A task the server does by itself on a timetable, like every night at two.
**Simple:** A sprinkler timer: you set it once, and it waters the garden at the same hour without anyone there.

### email sending service (SMTP, Resend, SendGrid)
**Meaning:** A provider that delivers an app's email through an HTTP API or SMTP, such as Resend or SendGrid. It handles sending reputation, bounces and delivery logs, which is hard to do well from your own server.
**Usage:** "Switch from our own mail server to a sending service, half the resets were never arriving."
**Related:** SMTP, transactional email, email deliverability, SPF
**Plain:** A company that sends your website's emails for you and tells you which ones arrived. SMTP is the standard way mail is sent.
**Simple:** Using a parcel company with tracking instead of driving every package across town yourself.

### transactional email
**Meaning:** Automatic messages triggered by one user's action, such as a receipt, password reset or verification link. They must arrive quickly and reliably, so they are often sent separately from marketing mail to protect deliverability.
**Usage:** "Send the reset mail from its own subdomain so newsletters can't hurt it."
**Related:** email verification, password reset, email sending service, magic link
**Plain:** The emails a website sends because you did something, like buying or asking for a new password.
**Simple:** The receipt a shop prints for your purchase, as opposed to the flyer it hands to everyone passing by.

### SPF, DKIM and DMARC
**Meaning:** DNS records that let receivers check email from your domain. SPF lists allowed sending servers, DKIM adds a signature verified with a published key and DMARC says what to do when checks fail or don't match the From domain, and requests reports.
**Usage:** "Add the DKIM records from the mail provider, Gmail is rejecting our receipts."
**Related:** DNS, email deliverability, email spoofing, transactional email
**Plain:** Settings for a web domain that help mail services tell your real emails from fakes pretending to be you.
**Simple:** A company lists its official couriers, seals each letter and tells recipients what to do with letters that fail the check.

### email deliverability (spam folder)
**Meaning:** Whether an app's mail reaches the inbox instead of being filtered or rejected. It depends on domain authentication, sender reputation, bounce and complaint rates and content. Removing dead addresses and offering easy unsubscribe help.
**Usage:** "Sign-ups dropped because verification mails land in spam, check our DMARC and bounces."
**Related:** SPF, DKIM, bounce rate, sender reputation
**Plain:** It's about whether your website's emails actually show up where people look, not in the junk folder.
**Simple:** A neighbor who keeps stuffing mailboxes with junk soon finds all their letters thrown away unread.

### HTML email
**Meaning:** Email formatted with HTML. Mail clients support far less CSS than browsers and differ widely, so layouts often use tables and inline styles, images may be blocked and a plain text version is sent too. Scripts don't run.
**Usage:** "Flexbox breaks in Outlook, build the template with tables or use MJML."
**Related:** MJML, inline styles, transactional email, dark mode
**Plain:** An email with design and pictures. Building one is fussier than a web page because every mail app shows it a bit differently.
**Simple:** Printing one flyer on very old and very new printers: you keep the layout simple so all of them get it right.

### file upload to object storage (presigned upload)
**Meaning:** The server creates a short-lived signed URL, and the browser sends the file straight to a storage bucket with it. Large files skip your app server. Limit type and size, and check the file after upload.
**Usage:** "The function times out on big videos, hand the browser a presigned URL instead."
**Related:** object storage, presigned URL, CORS, multipart upload
**Plain:** Your website gives the browser a temporary pass to put a file directly into online storage.
**Simple:** A warehouse gives a driver a one-time gate code to drop off at dock 3, without carrying the boxes through the office.

### chunked upload (resumable upload)
**Meaning:** Splitting a large file into parts that are sent separately and assembled on the server or storage service. After a dropped connection only missing parts are resent. The tus protocol and S3 multipart upload support this.
**Usage:** "Use resumable uploads, nobody wants to restart a large video at 90 percent."
**Related:** multipart upload, tus, Blob.slice, progress bar
**Plain:** A big file is sent in small pieces, so if the internet drops, the upload continues where it stopped.
**Simple:** Moving house box by box: if the van breaks down, the boxes already delivered don't need moving again.

### JSON:API and OData
**Meaning:** Published conventions for REST-style APIs. JSON:API defines how resources, relationships, errors and pagination look in JSON. OData, common in enterprise and Microsoft systems, also standardizes query options such as filtering and sorting in the URL.
**Usage:** "The ERP exposes OData, so we can just add a filter parameter to the request."
**Related:** REST, OpenAPI, pagination, JSON
**Plain:** Agreed rulebooks for how a server lays out its answers, so tools can handle them without guessing. JSON is a common text format for data.
**Simple:** Standard paper forms: once you know where each box is, you can read one from any office that uses them.

### JSON Schema
**Meaning:** A standard for describing what valid JSON looks like: types, required fields, formats and limits. Web projects use it to validate requests and configuration, generate forms and types, and document APIs in OpenAPI.
**Usage:** "Define the body as JSON Schema once and get validation and docs from it."
**Related:** OpenAPI, request validation, Ajv, TypeScript
**Plain:** A description of what a piece of data must contain, so a program can check it automatically. JSON is a text format for data.
**Simple:** A packing list that says which items must be in the box, how many, and of what kind.

### GraphQL introspection
**Meaning:** A built-in query that asks a GraphQL server for its types, fields and operations. Editors and code generators rely on it. Public production APIs often switch it off to avoid handing out a full map, though access checks are still required.
**Usage:** "Codegen fails against prod because introspection is disabled there, point it at staging."
**Related:** GraphQL, schema, GraphiQL, code generation
**Plain:** You can ask this kind of server to list everything it offers. That helps developers, and also curious strangers.
**Simple:** Asking a waiter for the whole menu, including every ingredient you're allowed to choose.

### GraphQL fragment
**Meaning:** A named, reusable selection of fields on a GraphQL type that queries can include with the spread syntax. In frontends, components often declare a fragment for exactly the data they display, and the page query combines them.
**Usage:** "Add avatarUrl to the UserCard fragment and every query using it picks it up."
**Related:** GraphQL, query, colocation, Apollo Client
**Plain:** A saved list of details you want, which you can reuse in many requests instead of writing it again.
**Simple:** A saved "my usual" coffee order that you add to any larger group order.

### Apollo and urql (GraphQL clients)
**Meaning:** JavaScript libraries that send GraphQL queries and mutations from the frontend and manage loading states, errors and caching. Apollo Client has a normalized cache and many features; urql is smaller and extended through plugins called exchanges.
**Usage:** "The list didn't update after the mutation, Apollo's cache still holds the old items."
**Related:** GraphQL, mutation, normalized cache, TanStack Query
**Plain:** Code packages that help a website fetch data from a GraphQL server and remember it so it isn't requested again and again.
**Simple:** A personal assistant who fetches documents for you and keeps copies on your desk for next time.

### LLM API streaming (token streaming)
**Meaning:** Delivering a language model's answer piece by piece while it is still being generated, usually as server-sent events or a readable stream. The backend forwards chunks to the browser, which appends them, so users see text almost immediately.
**Usage:** "Stream the response, people think the chat is frozen while it waits for the whole answer."
**Related:** server-sent events, ReadableStream, large language model, token
**Plain:** An AI chat shows its answer word by word as it is written. LLM means large language model, the kind of AI behind chatbots.
**Simple:** Listening to someone speak instead of waiting for them to hand you a finished letter.

### CORS proxy
**Meaning:** A server that fetches from another site on the browser's behalf and returns the response with headers your page may read. It works because CORS only binds browsers. Public proxies can see your traffic, so run your own and restrict the targets.
**Usage:** "That feed sends no CORS header, route it through our own API instead of a public proxy."
**Related:** CORS, same-origin policy, reverse proxy, dev server proxy
**Plain:** A middle server that collects information from another website for your page, because the browser won't let the page take it directly.
**Simple:** You aren't allowed into the archive, so a clerk who is allowed brings you the copy.

### API mocking (mock server)
**Meaning:** Returning fake but realistic responses in place of a real backend, through a mock server or request interception such as Mock Service Worker. Frontend work and tests can then proceed, including error cases that are hard to trigger for real.
**Usage:** "Mock the endpoint to return a 500 so we can check the error state."
**Related:** Mock Service Worker, API contract, test fixtures, integration test
**Plain:** A stand-in that answers like the real server would, so developers can build and test before the real one is ready.
**Simple:** Actors rehearse with a cardboard phone that "rings" whenever the director says.

### API playground (Swagger UI, GraphiQL)
**Meaning:** An interactive web page for exploring an API and sending real requests from the browser. Swagger UI builds one from an OpenAPI description, and GraphiQL does it for GraphQL with autocomplete. Decide carefully whether to expose it in production.
**Usage:** "Try the call in Swagger UI first, then you'll know if it's your code or the API."
**Related:** OpenAPI, GraphQL introspection, API documentation, Postman
**Plain:** A page where you can try out a server's functions by filling in fields and clicking, without writing a program.
**Simple:** A demo keyboard in a music shop: press the keys and hear what it does before taking it home.

### sandbox API (sandbox environment)
**Meaning:** A separate test version of a service with its own keys and fake data, where payments, messages or shipments have no real effect. Developers build and test integrations there before switching to live credentials.
**Usage:** "You're using the live key, switch to the sandbox before you test refunds."
**Related:** API key, test mode, staging environment, third-party API
**Plain:** A practice copy of a service where you can try everything and nothing real happens.
**Simple:** Play money in a training cash register: the new cashier can practice without losing a cent.

### API sunset (Sunset header)
**Meaning:** The planned date when an API version or endpoint stops working. Servers can announce it with the Sunset HTTP response header, alongside notices and migration guides, so clients know to move before requests start failing.
**Usage:** "Their responses carry a Sunset header for v1, put the migration in this sprint."
**Related:** deprecation, API versioning, breaking change, changelog
**Plain:** The announced day an old way of connecting to a service gets switched off.
**Simple:** A sign at a bridge saying it closes in June: you still cross today, but you plan another route.

### search API (full-text search, Algolia, Meilisearch)
**Meaning:** A service that indexes a site's content and returns ranked matches through an API, handling typos, partial words and filters. Algolia is hosted; Meilisearch can be self-hosted. The index has to be updated when content changes.
**Usage:** "The new article doesn't show up, the indexing job didn't run."
**Related:** full-text search, search index, typo tolerance, autocomplete
**Plain:** A ready-made search engine for your own website that finds things fast, even with spelling mistakes.
**Simple:** The index at the back of a book, updated whenever pages are added, and forgiving if you misspell the word.

### geocoding and maps API
**Meaning:** Services that turn addresses into coordinates (geocoding), coordinates into addresses (reverse geocoding) and provide map tiles, routes or places. Web apps should check usage terms, restrict browser keys and cache only as the provider allows.
**Usage:** "Restrict the maps key to our domain, anyone can read it in the page source."
**Related:** latitude and longitude, map tiles, API key, Geolocation API
**Plain:** A service that finds where an address is on the map, or which address belongs to a spot.
**Simple:** Telling a taxi driver a street name, and the driver knowing the exact point on the map to head for.

### webhook retry
**Meaning:** A webhook sender repeats a delivery, usually with growing delays, when your endpoint doesn't answer with success in time. Events can therefore arrive more than once or out of order, so handlers should record event IDs and skip repeats.
**Usage:** "The customer got two welcome mails because the handler was slow and the event was retried."
**Related:** webhook, idempotency, exponential backoff, event ID
**Plain:** If your server doesn't confirm it got a notification, the sender tries again later. Your code must not act twice on the same news.
**Simple:** A courier rings again if nobody signed, so you check whether you already received that parcel number.

### webhook tunnel (local webhook testing)
**Meaning:** A temporary public URL that forwards incoming requests to a server on your own computer, so outside services can reach code you're still developing. Tools such as ngrok or a provider's CLI do this. Close it when finished.
**Usage:** "Start a tunnel and paste its URL into the payment dashboard to test the events."
**Related:** webhook, ngrok, localhost, webhook handler
**Plain:** It lets a service on the internet send messages to the program running on your laptop while you build it.
**Simple:** A temporary forwarding number, so calls to it ring the phone in your own pocket.

### webhook handler (raw body)
**Meaning:** The endpoint that receives events from another service. It verifies the signature over the exact raw request bytes, before any JSON parsing changes them, stores the event, answers quickly and leaves slow work to a background job.
**Usage:** "Signature check fails because the body parser runs first, give that route the raw body."
**Related:** webhook signature, HMAC request signing, job queue, idempotency
**Plain:** The part of your server that receives notices from other services, checks they're genuine and acts on them.
**Simple:** A receptionist checks a delivery's unbroken seal before opening it, signs quickly and passes the work on.

### server logs (access log, error log)
**Meaning:** Timestamped records written by a web server and application. Access logs list each request with path, status and timing; error logs capture failures and stack traces. Keep passwords, tokens and unnecessary personal data out of them.
**Usage:** "The page just says 500, check the error log for the stack trace."
**Related:** log levels, request ID, stack trace, monitoring
**Plain:** A diary the server keeps of who asked for what and what went wrong, which developers read to find problems.
**Simple:** A building's visitor book and incident book: one lists who came, the other what broke.

### request ID (correlation ID)
**Meaning:** A unique value attached to each incoming request, passed to other services and written into every related log line. It is often returned in a response header or error body, so a user's report can be traced through the whole system.
**Usage:** "Send me the request ID from the error page and I'll find it in the logs."
**Related:** server logs, distributed tracing, error response format, observability
**Plain:** A unique number for each visit to the server, so everything that happened because of it can be found together.
**Simple:** A parcel tracking number: every depot that handles the package notes it down.

### monolithic web app
**Meaning:** A web application whose user interface, business logic and data access live in one codebase and are deployed as one unit. It is simple to build, test and run, and can still be well structured and scaled by running copies.
**Usage:** "Keep it a monolith for now, three people don't need ten services."
**Related:** microservices, modular monolith, MVC, horizontal scaling
**Plain:** The whole website is one program that is updated all at once.
**Simple:** A single food truck does ordering, cooking and payment. Easy to manage, and for more customers you park a second truck.

### microservices for web apps
**Meaning:** Splitting a backend into small services that are deployed separately and talk over APIs or messages, such as users, payments and search. Teams can work and scale independently, at the price of network failures, harder debugging and more operations work.
**Usage:** "One slow inventory service is stalling checkout, add a timeout and a fallback."
**Related:** monolithic web app, API gateway, message queue, distributed tracing
**Plain:** The server side of a website is built as several small programs, each with its own job, that work together.
**Simple:** A food court instead of one kitchen: each stall runs itself, but a combined order needs coordination.

### multi-tenant web app (SaaS tenant)
**Meaning:** One deployed application serving many customer organizations, called tenants, whose data and settings are kept apart. The app identifies the tenant by subdomain, path or login, and separates data by a tenant ID, schema or database.
**Usage:** "Resolve the tenant from the subdomain and never trust a tenant ID from the request body."
**Related:** tenant isolation check, SaaS, row-level security, subdomain
**Plain:** Many companies use the same online software, each seeing only its own space. SaaS means software as a service, rented over the internet.
**Simple:** An apartment building: one structure and one set of pipes, but every household has its own locked door.

### LAMP stack
**Meaning:** A classic combination for running dynamic websites: Linux as operating system, Apache as web server, MySQL or MariaDB as database and PHP (sometimes Python or Perl) for the application. It is widely supported by inexpensive hosting.
**Usage:** "The old site runs on a LAMP stack on a shared host, no containers anywhere."
**Related:** Apache HTTP Server, PHP, MySQL, shared hosting
**Plain:** A well-known set of four free tools that together run many websites: Linux, Apache, MySQL and PHP.
**Simple:** A standard starter kit of stove, pan, pantry and cook, which together can run a small café.

### MERN stack (MEAN stack)
**Meaning:** A JavaScript-based combination: MongoDB for data, Express for the server, React for the interface and Node.js as runtime. MEAN swaps React for Angular. One language is used from browser to server.
**Usage:** "It's a MERN app, so you can work on both ends with just JavaScript."
**Related:** Node.js, React, MongoDB, Express
**Plain:** A popular set of four tools for building web apps that all work with the same programming language, JavaScript.
**Simple:** A matching furniture set: the pieces are different, but they're designed around one style and fit together.

### tech stack
**Meaning:** The set of languages, frameworks, databases and services a web application is built and run with, from frontend to hosting. It shapes hiring, costs and what's easy to change later.
**Usage:** "Our stack is Next.js, Postgres and a few serverless functions."
**Related:** framework, frontend, backend, hosting
**Plain:** The list of main tools and technologies used to make and run a website or app.
**Simple:** The materials list of a house: wood or brick, which heating, which roof.

### Apache HTTP Server (.htaccess)
**Meaning:** A long-established open-source web server. Besides its main configuration, it can read .htaccess files in individual folders to set redirects, rewrites or access rules without a restart, which shared hosts rely on, at some performance cost.
**Usage:** "Add the rewrite rule to .htaccess or the routes 404 on refresh."
**Related:** web server, nginx, URL rewriting, shared hosting
**Plain:** A widely used program that delivers websites. Small settings files in folders can change how each part of a site behaves.
**Simple:** A building manager with general rules, plus a note on certain doors that adds rules for just that room.

### PHP
**Meaning:** A server-side scripting language designed for the web. The server runs PHP code for each request and sends the resulting HTML or JSON to the browser. It powers WordPress and frameworks such as Laravel and Symfony.
**Usage:** "The contact form posts to a PHP script that sends the mail."
**Related:** WordPress, Laravel, Composer, web server
**Plain:** A programming language that runs on the website's server and builds pages before they reach you.
**Simple:** A cook who assembles your sandwich in the back and hands you the finished thing, never the recipe.

### session ID (PHPSESSID, connect.sid)
**Meaning:** A random value in a cookie that points to data the server keeps about a visitor, such as who is logged in. Default names include PHPSESSID in PHP and connect.sid in Express. Anyone holding it can act as that user, so protect it.
**Usage:** "Regenerate the session ID after login to block session fixation."
**Related:** session cookie, HttpOnly, session store, session hijacking
**Plain:** A hard-to-guess ticket number your browser shows on each visit, so the server remembers you. Your details stay on the server.
**Simple:** A cloakroom ticket: it's just a number, but whoever hands it over gets your coat.
