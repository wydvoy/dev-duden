# Backend and APIs

REST, GraphQL, RPC, webhooks, pagination, rate limiting, idempotency and versioning.

### REST (Representational State Transfer)
**Meaning:** An architectural style where resources are addressed by URI and manipulated with standard HTTP methods and status codes. State is transferred as representations, usually JSON.
**Usage:** "The REST endpoint returns 404 instead of an empty `200` so clients can branch on it."
**Related:** resource, HTTP method, status code

### Resource (REST resource)
**Meaning:** A noun-like entity identified by a URI, such as `/orders/42`, that supports a set of operations. Collections and individual items are both resources.
**Usage:** "POST to the orders collection, do not invent a `/createOrder` verb."
**Related:** REST, collection, URI

### HTTP method (verb)
**Meaning:** The operation in the request line: GET, POST, PUT, PATCH, DELETE, HEAD, OPTIONS. Safe methods must not change state; idempotent methods can be repeated safely.
**Usage:** "DELETE is idempotent, retrying it after a timeout is safe."
**Related:** idempotency, safe method, REST

### Safe method
**Meaning:** A method defined to have no side effects, only GET, HEAD and OPTIONS. Caches and prefetchers may repeat them freely.
**Usage:** "A GET that charges a card is not safe, whatever the handler does."
**Related:** HTTP method, idempotency, caching

### Idempotent method
**Meaning:** A method whose repeated execution leaves the same state as one execution, and whose multiple responses mean the same thing. PUT and DELETE are idempotent, POST is not.
**Usage:** "PUT the whole object so a retry after a dropped connection converges."
**Related:** idempotency key, safe method, retry

### Status code
**Meaning:** The three-digit result in the status line. Clients branch on class first: 2xx success, 4xx client fault, 5xx server fault.
**Usage:** "A 409 means the resource conflicted, tell the user to refresh, not to retry blindly."
**Related:** HTTP method, error response, retry

### Payload
**Meaning:** The request or response body, and loosely the data it carries. Large or deeply nested payloads are a common latency and abuse problem.
**Usage:** "Cap the payload size at the gateway before it reaches the service."
**Related:** request body, serialization, JSON

### JSON (JavaScript Object Notation)
**Meaning:** The text data format of name/value pairs, arrays, strings, numbers, booleans and null, and the default interchange format for web APIs. It has no dates, comments, or binary types natively.
**Usage:** "The field arrives as a string even though we sent a number, check the coercion."
**Related:** serialization, schema, content negotiation

### Content negotiation
**Meaning:** Selecting a representation by request headers such as `Accept`, answered with `Content-Type` and possibly a `Vary` header. The same URI can serve JSON, HTML, or a problem document.
**Usage:** "Add the negotiated type to `Vary` or the cache serves HTML to API clients."
**Related:** payload, representation, Vary header

### API versioning
**Meaning:** Keeping incompatible changes behind a new version identifier, in the path, header, or query. URI versioning is explicit; media-type versioning is invisible but precise.
**Usage:** "Version in the path, `/v2/orders`, so logs and gateways can see it."
**Related:** breaking change, deprecation, backward compatibility

### Breaking change
**Meaning:** A change that makes previously valid clients fail: removing a field, tightening validation, renaming an enum value. It belongs in a new major version.
**Usage:** "Dropping that field is a breaking change, ship it under the next version."
**Related:** API versioning, semver, backward compatibility

### Deprecated (deprecation)
**Meaning:** A feature still working but scheduled for removal, usually flagged in docs, headers, and a sunset date. Consumers get a migration window.
**Usage:** "The old endpoint returns a `Deprecation` header and a link to the replacement."
**Related:** API versioning, sunset header, migration

### Backward compatibility
**Meaning:** New releases honouring the contract old clients were built against. Additive changes preserve it; removals and semantic changes break it.
**Usage:** "Adding an optional field is backward compatible, renaming the field is not."
**Related:** breaking change, API versioning, contract

### GraphQL
**Meaning:** A query language and runtime where the client declares the shape of data it wants in one request. The schema defines types, fields, and operations.
**Usage:** "GraphQL lets the dashboard ask for exactly the three fields it shows."
**Related:** query, mutation, schema, resolver

### GraphQL query
**Meaning:** The read operation in GraphQL: it selects fields and arguments as a tree matching the response. Queries should be side-effect free.
**Usage:** "The query still runs only the read path, no resolver writes anything."
**Related:** GraphQL, mutation, query complexity

### Mutation
**Meaning:** The GraphQL operation for writes, returning the mutated object after the change. Or a write to data; the HTTP request is usually a POST.
**Usage:** "The mutation returns the updated invoice so the UI does not refetch."
**Related:** GraphQL, subscription, resolver

### Subscription (GraphQL subscription)
**Meaning:** A long-lived GraphQL operation that streams events over WebSocket as data changes. It is a push channel, not repeated polling.
**Usage:** "Subscribe to orders so new ones arrive without a poll timer."
**Related:** GraphQL, WebSocket, webhook

### Resolver
**Meaning:** The function that produces the value for a GraphQL field, often one database call per field. Per-field resolvers are why the N+1 problem appears here.
**Usage:** "Batch the author resolver with a data loader or you get an N+1."
**Related:** GraphQL, schema, N+1 query

### Schema (GraphQL schema)
**Meaning:** The typed contract declaring every type, field, argument and directive a GraphQL service exposes. Tooling generates clients and docs from it.
**Usage:** "Regenerate the client types from the schema in CI, never hand-edit them."
**Related:** GraphQL, contract, OpenAPI

### Query complexity (cost analysis)
**Meaning:** An estimate of how expensive a GraphQL query is, computed from depth, breadth, and argument values before execution. Servers reject or throttle over-budget queries.
**Usage:** "The complexity limiter rejected a query nested twelve levels deep."
**Related:** GraphQL, rate limiting, depth limiting

### Depth limiting
**Meaning:** Rejecting GraphQL queries nested beyond a maximum depth, protecting resolvers from exponential expansion. It pairs with a complexity budget.
**Usage:** "Cap depth at ten and complexity separately, depth alone misses wide queries."
**Related:** query complexity, GraphQL, abuse prevention

### RPC (Remote Procedure Call)
**Meaning:** Calling a function on a remote service as if it were local, with the framework marshalling arguments and results. The contract is the method signature, not a resource model.
**Usage:** "Keep RPC for the internal service mesh and REST at the edge."
**Related:** gRPC, JSON-RPC, request/response

### gRPC
**Meaning:** RPC over HTTP/2 with Protocol Buffers, streaming by default, with code-generated clients in many languages. It favours internal service-to-service traffic.
**Usage:** "The hot path is gRPC because the protobuf is half the size of the JSON."
**Related:** RPC, Protocol Buffers, streaming, HTTP/2

### Protocol Buffers (protobuf)
**Meaning:** Binary serialisation with a `.proto` schema defining messages and fields by number. It is compact and fast, and field numbers are a compatibility contract.
**Usage:** "Never reuse a protobuf field number, mark the old one reserved."
**Related:** gRPC, serialization, schema evolution

### JSON-RPC
**Meaning:** A lightweight RPC protocol over JSON request/response envelopes with `method`, `params`, `id`, and `result` or `error`. Common for tooling and blockchain APIs.
**Usage:** "The JSON-RPC `id` lets the client match out-of-order replies."
**Related:** RPC, request/response, JSON

### Webhook
**Meaning:** An HTTP callback the provider sends to your endpoint when an event happens, signed and retried by the sender. The receiver must acknowledge quickly and verify the signature.
**Usage:** "Verify the webhook signature before you enqueue the job."
**Related:** event, signature verification, idempotency

### Webhook signature
**Meaning:** An HMAC over the raw request body with a shared secret, proving the sender and that the body was not altered. Parsing the body first breaks verification. A signed timestamp with a short tolerance keeps old requests from being replayed.
**Usage:** "Compute the webhook signature over the raw bytes, not the parsed JSON."
**Related:** webhook, HMAC, raw body

### Event (async event)
**Meaning:** A fact that already happened, named in the past tense, delivered asynchronously to interested consumers. It differs from a command, which requests an action.
**Usage:** "Publish `OrderPaid`, not `PayOrder`, downstream only reacts to facts."
**Related:** webhook, message queue, command

### Pagination
**Meaning:** Splitting a large collection into pages a client can fetch in sequence. The server must return a stable order plus the next-page handle.
**Usage:** "Paginate with a cursor so new rows mid-scroll do not duplicate entries."
**Related:** offset pagination, cursor pagination, limit

### Cursor pagination
**Meaning:** Paging by an opaque token encoding the last-seen item, rather than a page number. It stays correct when items are inserted or deleted between requests.
**Usage:** "Cursor pagination is stable while users create orders during the scroll."
**Related:** pagination, offset pagination, keyset pagination

### Offset pagination
**Meaning:** Paging by skipping N rows (`LIMIT`/`OFFSET`, `page=3`). Simple, but inserts shift windows and deep offsets get slow.
**Usage:** "Offset pagination duplicates rows here because the list mutates between pages."
**Related:** pagination, cursor pagination

### Keyset pagination
**Meaning:** Paging where the last key of the previous page is the filter for the next, using an index. It is cursor pagination with an explicit sort key.
**Usage:** "Keyset on `(created_at, id)` keeps deep pages fast."
**Related:** cursor pagination, index, offset pagination

### Rate limiting
**Meaning:** Throttling how many requests a caller may make per window, answered with 429 and `Retry-After` or rate headers. It protects capacity and stops abuse.
**Usage:** "Rate limit per API key, not per IP, behind the NAT the office shares one address."
**Related:** throttling, quota, 429, Retry-After

### Throttling
**Meaning:** Deliberately slowing or shedding requests when a limit is exceeded, as opposed to a hard quota. Clients should back off with jitter.
**Usage:** "The gateway throttles at 100 rps per tenant and queues the rest."
**Related:** rate limiting, backpressure, load shedding

### Quota
**Meaning:** The total allowance over a longer period, distinct from the short-window rate. Exceeding it is a billing or plan event, not just a slowdown.
**Usage:** "The monthly quota is out, the key needs a plan upgrade."
**Related:** rate limiting, billing, usage metering

### Backoff (exponential backoff)
**Meaning:** Retrying with increasing delays, usually doubling plus random jitter, to let a struggling dependency recover. It beats hammering it on a fixed timer.
**Usage:** "Retry with exponential backoff and jitter, or every client retries in lockstep."
**Related:** retry, jitter, circuit breaker

### Jitter
**Meaning:** Randomisation added to retry delays or cache lifetimes so many clients do not synchronise. Without it, retries form a thundering herd.
**Usage:** "Add jitter to the backoff so a thousand workers do not retry together."
**Related:** backoff, thundering herd, retry

### Idempotency key
**Meaning:** A client-supplied unique value, usually a UUID in a header, that lets the server deduplicate a retried operation and return the original result. Standard for payment creation. Servers usually keep the key and result for at least 24 hours.
**Usage:** "Send an idempotency key so a retried checkout cannot double-charge."
**Related:** idempotency, deduplication, payment intent

### Deduplication
**Meaning:** Detecting that work already happened and returning the stored result instead of repeating it. It needs a durable record keyed by a stable identifier.
**Usage:** "Deduplicate webhook deliveries by their event id before processing."
**Related:** idempotency key, webhook, at-most-once delivery

### BFF (Backend for Frontend)
**Meaning:** A server written for one frontend's exact needs, aggregating internal services into the shapes and payloads that client wants. Each client gets its own BFF.
**Usage:** "The mobile BFF stitches three services into one screen-shaped response."
**Related:** API gateway, aggregation, microservices

### API gateway
**Meaning:** The edge component that routes requests, enforces auth and rate limits, and terminates TLS for backend services. It is a policy point, not a business-logic home.
**Usage:** "Put auth and rate limiting in the API gateway so services stay simple."
**Related:** BFF, reverse proxy, edge

### OpenAPI (Swagger)
**Meaning:** The standard specification describing a REST API's paths, operations, schemas and security, from which docs and clients are generated. It is the contract artifact.
**Usage:** "Generate the client from the OpenAPI spec instead of hand-writing fetch calls."
**Related:** schema, contract, code generation

### Hydra / HAL / problem details (RFC 9457)
**Meaning:** A standard JSON shape for HTTP errors: `type`, `title`, `status`, `detail`, `instance`, plus extensions. It replaces ad-hoc `{"error": "..."}` payloads.
**Usage:** "Return problem details so every client parses errors the same way."
**Related:** error response, status code, RFC 9457

### HATEOAS
**Meaning:** Representing state and available transitions as hypermedia controls in REST responses. It is widely admired and rarely implemented beyond links.
**Usage:** "Strict HATEOAS lost to a typed client, the links were unreadable in practice."
**Related:** REST, hypermedia, affordance

### Request/response
**Meaning:** The synchronous exchange where a caller sends one request and awaits one response. It is the default for reads and commands over HTTP.
**Usage:** "The report job is too slow for request/response, make it async with a status endpoint."
**Related:** RPC, webhook, async job

### Async job (background job)
**Meaning:** Work deferred to a queue and executed later by a worker, with status tracked by the caller. The request returns a job reference, not the result.
**Usage:** "Return `202 Accepted` with the job id, the client polls for the export."
**Related:** queue, 202 Accepted, polling

### Polling
**Meaning:** Repeatedly requesting status until a job or state reaches the desired point. Simple, and it wastes requests without backoff.
**Usage:** "Poll every two seconds with backoff, capped at a minute."
**Related:** webhook, subscription, async job

### Long polling
**Meaning:** A poll the server holds open until data is ready or a timeout expires, then the client immediately re-polls. An old technique for near-real-time updates.
**Usage:** "Long polling works until we adopted WebSockets for presence."
**Related:** polling, WebSocket, Server-Sent Events

### Server-Sent Events (SSE)
**Meaning:** A one-way text/event-stream over HTTP where the server pushes events the browser receives via `EventSource`. It is simpler than WebSocket for server-to-client feeds.
**Usage:** "Stream the build logs over SSE, the browser reconnects automatically."
**Related:** WebSocket, streaming, EventSource

### WebSocket
**Meaning:** A full-duplex persistent connection upgraded from HTTP, carrying framed messages both ways. It suits chat, collaboration, and live feeds where the client also sends.
**Usage:** "WebSocket for the chat room, SSE is enough for the notifications feed."
**Related:** SSE, long polling, connection upgrade

### Circuit breaker
**Meaning:** A guard that stops calling a failing dependency for a cooldown and lets a few trial requests through to test recovery. It prevents cascading failures.
**Usage:** "The circuit breaker opened after ten failures, the fallback served stale data."
**Related:** backoff, timeout, bulkhead

### Timeout (request timeout)
**Meaning:** The deadline after which a caller abandons a request and treats it as failed. Every hop needs one, or a slow dependency hangs the whole chain.
**Usage:** "No timeout on the downstream call was the whole incident."
**Related:** deadline propagation, circuit breaker, retry deadline

### Bulkhead
**Meaning:** Isolating dependencies into separate resource pools so one slow service cannot consume all threads or connections. Named for ship compartments.
**Usage:** "Give the search pool its own bulkhead so reports cannot starve it."
**Related:** circuit breaker, thread pool, isolation

### N+1 query
**Meaning:** Issuing one query for a list, then one extra per row for related data, instead of a single join or batch. It appears in ORMs and GraphQL resolvers alike.
**Usage:** "That page is an N+1, eager-load the author or batch it."
**Related:** resolver, eager loading, data loader

### Data loader
**Meaning:** A per-request batching and caching helper that coalesces individual loads into one batched query and memoises results. It is the standard N+1 cure in GraphQL.
**Usage:** "Route the field through a data loader, it collapses a thousand loads into one."
**Related:** N+1 query, resolver, batching

### Contract testing
**Meaning:** Tests that verify a provider still satisfies the API contract its consumers expect, run in the provider's pipeline. A failing contract blocks a breaking release.
**Usage:** "The contract test failed before the consumer's integration run did."
**Related:** OpenAPI, breaking change, consumer-driven contract

### DTO (Data Transfer Object)
**Meaning:** A plain shape for moving data across a boundary, separate from internal domain objects. Its fields are the public contract.
**Usage:** "Map the domain object to a DTO at the edge, do not serialise the entity."
**Related:** serialization, schema, API contract

### SDK (Software Development Kit)
**Meaning:** A packaged client library wrapping an API's calls, auth, retries and types for a language. It hides the wire protocol behind function calls.
**Usage:** "Use the payments SDK instead of hand-signing requests."
**Related:** client library, API contract, generated client

### SDK generation (generated client)
**Meaning:** Producing a client library from an API specification such as OpenAPI or a GraphQL schema. Generated clients stay current when the spec is the source of truth.
**Usage:** "Regenerate the SDK on every spec change, hand edits drift."
**Related:** OpenAPI, SDK, code generation
