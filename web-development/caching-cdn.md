# Caching and CDNs

HTTP caching, validators, edge behaviour, invalidation, and cache abuse.

### HTTP cache
**Meaning:** Storage of responses keyed by URL and varying headers, in browsers and intermediary proxies. Freshness is governed by `Cache-Control`, expiry, and validators.
**Usage:** "The stale HTML came from the browser's HTTP cache, not the CDN."
**Related:** Cache-Control, ETag, shared cache

### Shared cache
**Meaning:** A cache serving many users, such as a CDN or corporate proxy, as opposed to a private browser cache. `private` directives keep personalised responses out of it.
**Usage:** "Mark the account page `private` so the shared cache never stores it."
**Related:** HTTP cache, private cache, CDN

### Private cache (browser cache)
**Meaning:** The per-user cache in one browser, which may store responses a shared cache must not. `no-store` still forbids even this.
**Usage:** "The back-button shows the cached invoice from the private cache."
**Related:** shared cache, Cache-Control, no-store

### Cache-Control
**Meaning:** The response header family controlling storability and freshness: `max-age`, `s-maxage`, `public`, `private`, `no-cache`, `no-store`, `must-revalidate`, `immutable`. It is the caching contract.
**Usage:** "Hashed assets get `max-age=31536000, immutable`, HTML gets a short `s-maxage`."
**Related:** max-age, s-maxage, immutable

### max-age
**Meaning:** How many seconds a response is fresh in a cache, after which it must be revalidated. `max-age=0` forces revalidation on every use.
**Usage:** "Set `max-age` to zero on the deploy page so deploys show immediately."
**Related:** Cache-Control, freshness lifetime, revalidation

### s-maxage (shared max-age)
**Meaning:** `max-age` for shared caches only, overriding it there while browsers keep their own value. It lets a CDN hold longer than the browser.
**Usage:** "`s-maxage=86400` with browser `max-age=0` gives the CDN a day, users a fresh check."
**Related:** Cache-Control, shared cache, CDN

### Freshness lifetime
**Meaning:** The window during which a stored response is used without contacting the origin, computed from `max-age`, `Expires`, or heuristic rules. After it, revalidation decides.
**Usage:** "Heuristic freshness gave the config file a lifetime nobody chose."
**Related:** max-age, Expires, stale response

### Expires header
**Meaning:** The legacy absolute-date freshness header, superseded by `max-age` but still read when `Cache-Control` is absent. Dates make relative policies awkward.
**Usage:** "Send `Cache-Control` alongside `Expires` or old proxies misread freshness."
**Related:** Cache-Control, max-age

### no-cache
**Meaning:** Storage is allowed, but every use must revalidate with the origin first. The name misleads: it means revalidate, not do-not-store.
**Usage:** "`no-cache` on the API response, store it but always revalidate."
**Related:** Cache-Control, no-store, revalidation

### no-store
**Meaning:** The directive forbidding storage anywhere, in any cache, for sensitive responses. It also applies to the back/forward cache in modern browsers.
**Usage:** "`no-store` on the password-reset page, nothing may be kept."
**Related:** Cache-Control, no-cache, sensitive data

### must-revalidate
**Meaning:** Once stale, the cache must not serve the response without successful revalidation; failures become errors instead of stale content. `proxy-revalidate` is the shared-cache form.
**Usage:** "`must-revalidate` means an origin outage is a visible error, not day-old prices."
**Related:** Cache-Control, stale-if-error, revalidation

### immutable
**Meaning:** A `Cache-Control` extension promising the response body never changes for its freshness lifetime, so browsers skip reload revalidation. It pairs with content-hashed URLs.
**Usage:** "`immutable` on the hashed bundle so a reload does not revalidate it."
**Related:** Cache-Control, content hash, cache busting

### ETag (Entity Tag)
**Meaning:** An opaque version identifier for a representation, sent as `ETag` and echoed in `If-None-Match`, where a `304` means unchanged. Weak (`W/"..."`) etags compare loosely for range requests.
**Usage:** "The ETag matched, the server answered 304 and saved the body transfer."
**Related:** conditional request, 304 Not Modified, validator

### Validator (cache validator)
**Meaning:** Metadata (`ETag`, `Last-Modified`) letting a cache confirm freshness cheaply with a conditional request. Validators turn would-be downloads into 304s.
**Usage:** "Give every response a strong validator or revalidation cannot save bytes."
**Related:** ETag, Last-Modified, conditional request

### Last-Modified
**Meaning:** The timestamp validator echoed as `If-Modified-Since`; changes within one second granularity are invisible to it. ETags are preferred where accuracy matters.
**Usage:** "`Last-Modified` missed same-second edits, we switched to ETags."
**Related:** validator, ETag, conditional request

### Conditional request
**Meaning:** A revalidation carrying `If-None-Match` or `If-Modified-Since`, answered `304` if unchanged or `200` with a fresh body. It is how stale-but-stored responses refresh cheaply.
**Usage:** "The conditional request revalidated in 2 ms and reused the body."
**Related:** ETag, 304 Not Modified, revalidation

### 304 Not Modified
**Meaning:** The status meaning the conditional request's validator still matches and the stored body may be reused. It carries no body, only updated headers.
**Usage:** "A 304 still costs a round trip, keep `max-age` for the common case."
**Related:** conditional request, ETag

### Revalidation
**Meaning:** Checking a stale stored response with the origin before reuse, via validators or a full refetch. `stale-while-revalidate` defers it behind instant stale serving.
**Usage:** "Revalidation on the HTML keeps deploys instant without long `max-age`."
**Related:** conditional request, stale-while-revalidate, freshness

### Stale-while-revalidate (SWR)
**Meaning:** A `stale-while-revalidate=N` window during which a stale response is served instantly while revalidation happens in the background. The next request gets the fresh copy.
**Usage:** "SWR means the first reader after publish sees old content once, then it's fresh."
**Related:** Cache-Control, revalidation, ISR

### stale-if-error
**Meaning:** A directive allowing a stale response to be served when revalidation fails with an error, for a bounded window. It trades freshness for availability during outages.
**Usage:** "`stale-if-error=86400` kept the catalogue readable through the deploy outage."
**Related:** must-revalidate, availability, Cache-Control

### Vary header
**Meaning:** Lists request headers (`Accept-Language`, `Accept-Encoding`, origin) whose values produce different stored variants. Missing `Vary` serves the wrong variant from cache.
**Usage:** "Add `Vary: Accept-Encoding` or the CDN serves gzip bytes to raw clients."
**Related:** content negotiation, cache key, variant

### Cache key
**Meaning:** The inputs identifying a stored response: URL, method, and any `Vary` headers. Richer keys fragment the cache; poorer keys collide.
**Usage:** "The cache key ignored the language header, French users got English pages."
**Related:** Vary header, cache partitioning

### CDN (Content Delivery Network)
**Meaning:** A geographically distributed cache network serving static and cacheable dynamic content near users, absorbing origin load. Configuration errors there are global outages.
**Usage:** "The CDN serves the hashed assets, the origin only ships HTML and API."
**Related:** edge caching, PoP, origin

### Edge caching
**Meaning:** Storing responses at edge locations close to users, governed by CDN rules and `s-maxage`. Dynamic personalised content stays at the origin.
**Usage:** "Edge caching the product pages cut origin traffic by 90%."
**Related:** CDN, s-maxage, origin shielding

### PoP (Point of Presence)
**Meaning:** One physical edge location of a CDN. Per-PoP caches mean the same URL can be fresh in one city and stale in another after a purge.
**Usage:** "The purge reached Frankfurt but not São Paulo, classic per-PoP lag."
**Related:** CDN, edge caching, cache purging

### Origin (cache sense)
**Meaning:** The authoritative server behind a CDN or cache; the source of truth when caches miss or revalidate. Caches are optimisations, never the source.
**Usage:** "The origin is rate-limited, raise the CDN hit ratio instead."
**Related:** CDN, origin shielding, cache miss

### Origin shielding
**Meaning:** A mid-tier cache layer between edge PoPs and origin, collapsing many edge misses into few origin fetches. It protects small origins from thundering herds.
**Usage:** "Origin shielding turned a 10k-request herd into one fetch per minute."
**Related:** CDN, thundering herd, cache stampede

### Cache miss / cache hit
**Meaning:** A miss fetches from origin (or the next tier); a hit serves stored bytes. Hit ratio is the headline CDN health metric.
**Usage:** "Hit ratio dropped to 40% after the URL scheme changed."
**Related:** origin, CDN, cache stampede

### Cache stampede (thundering herd, cache)
**Meaning:** Many requests finding an expired entry at once and all fetching the origin, overwhelming it with duplicate work. Request coalescing and SWR prevent it.
**Usage:** "Expiry alignment caused a cache stampede, add jitter to the TTLs."
**Related:** origin shielding, stale-while-revalidate, jitter

### Request coalescing (cache lock)
**Meaning:** Collapsing concurrent misses for the same key into one origin fetch whose result all waiters share. Most CDNs do this automatically.
**Usage:** "Request coalescing at the edge is why the stampede never reached origin."
**Related:** cache stampede, origin shielding

### Cache invalidation
**Meaning:** Marking stored responses stale deliberately: by URL purge, surrogate keys, short TTLs, or versioned URLs. Correct invalidation is the hard half of caching.
**Usage:** "Tag-based invalidation purged every page containing that product."
**Related:** cache purging, surrogate key, versioned URL

### Cache purging (purge)
**Meaning:** Explicitly evicting URLs or tags from a CDN, propagating per PoP. Purges are eventually consistent across regions.
**Usage:** "Purge the HTML by tag, the assets are hashed and need nothing."
**Related:** cache invalidation, surrogate key, PoP

### Surrogate key (cache tag)
**Meaning:** A label attached to cached responses for group purging: purge the tag, evict every response carrying it. CDNs differ in the mechanism and name.
**Usage:** "Tag product pages with `product-42`, publish purges that one tag."
**Related:** cache purging, cache invalidation

### Versioned URL (cache busting)
**Meaning:** Embedding a version or content hash in the URL so a new deploy is a new URL and old caches are harmless. The HTML that references it stays short-lived.
**Usage:** "Cache busting by content hash means purge only ever touches HTML."
**Related:** content hash, cache invalidation, immutable

### Cache busting
**Meaning:** Any technique forcing clients to fetch a fresh copy: hashed filenames, version query params, or short TTLs. Query-param busting fragments shared caches.
**Usage:** "The `?v=` cache busting defeated the CDN key, use hashed paths."
**Related:** versioned URL, cache key

### Cache poisoning
**Meaning:** Storing an attacker-influenced response under a shared key so victims receive it, usually via unkeyed headers reflected into the body. Keying on every reflected input is the defence.
**Usage:** "Cache poisoning via the forwarded-host header served the attacker's domain to everyone."
**Related:** cache key, Vary header, web cache deception

### Web cache deception
**Meaning:** Tricking a cache into storing a private page under a public-looking key, often by adding a fake extension or path suffix. Authenticated routes must be `private`/`no-store`.
**Usage:** "Cache deception stored the account page as `.css`, audit the delimiter handling."
**Related:** cache poisoning, private cache, no-store

### Cache partitioning (double-keyed cache)
**Meaning:** Browsers keying HTTP cache entries by the top-level site as well as the resource, so cross-site embeds cannot probe or share entries. It blunts XS-Leak probing.
**Usage:** "Cache partitioning stopped the cross-site timing probe from hitting."
**Related:** XS-Leak, cache key, privacy

### Service worker cache (Cache Storage)
**Meaning:** The per-origin store a service worker manages explicitly, keyed by request URL with `Cache.put/match`. Versioning and cleanup on `activate` are the app's job.
**Usage:** "Bump the Cache Storage version per deploy or the worker serves the old shell."
**Related:** service worker, offline-first, versioned URL

### Offline-first
**Meaning:** Designing the app to work fully from local caches and sync when connectivity returns, for example a service worker plus IndexedDB queue. It raises invalidation stakes.
**Usage:** "Offline-first means the mutation queue replays when the network returns."
**Related:** service worker, Cache Storage, IndexedDB

### SSR / edge-rendered responses caching
**Meaning:** Caching server-rendered HTML at the edge with short TTLs and tags, rather than per-request rendering. Personalised fragments must be excluded or vary-keyed.
**Usage:** "Cache the SSR HTML 60 seconds by tag, the personalised nav is private."
**Related:** SSR, surrogate key, edge caching

### ESI / edge-side includes
**Meaning:** Assembling cached page fragments at the edge, inserting fresh includes into a cached shell. A precursor to component-level edge composition.
**Usage:** "ESI put the live cart count into the otherwise cached header."
**Related:** edge caching, fragment caching, cache invalidation

### Fragment caching
**Meaning:** Caching rendered pieces (nav, sidebar, partials) independently with their own keys and TTLs. It is the application-level version of edge assembly.
**Usage:** "Fragment caching the sidebar removed it from the per-request render."
**Related:** ESI, cache invalidation, SSR

### TTL (time to live)
**Meaning:** The configured lifetime of a cache entry or other resource, in seconds or minutes. Jittered TTLs avoid synchronised expiry stampedes.
**Usage:** "Add jitter to the TTL so a thousand entries do not expire together."
**Related:** max-age, freshness lifetime, jitter

### Locking / stampede protection (application cache)
**Meaning:** A per-key lock or probabilistic early refresh in app caches (Redis, Memcached) so one worker recomputes while others serve stale. It mirrors CDN coalescing.
**Usage:** "Stampede protection with a soft early-refresh kept the one key hot."
**Related:** cache stampede, stale-while-revalidate, Redis

### Negative caching
**Meaning:** Caching a not-found or error result briefly so repeated misses do not hammer the origin or upstream. Duration must be short or genuine recovery lags.
**Usage:** "Negative caching the 404s for 10 seconds absorbed the scanner."
**Related:** HTTP cache, Cache-Control, denial of service

### Browser cache vs CDN cache (split TTL)
**Meaning:** Encoding different lifetimes for browser (`max-age`) and shared caches (`s-maxage`) in one response. It is the standard static-asset recipe.
**Usage:** "Split TTLs: browsers revalidate, the CDN holds a week."
**Related:** s-maxage, max-age, CDN
