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
