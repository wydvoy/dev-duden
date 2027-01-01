# Caching and CDNs

HTTP caching, validators, edge behaviour, invalidation, and cache abuse.

### HTTP cache
**Meaning:** Storage of responses keyed by URL and varying headers, in browsers and intermediary proxies. Freshness is governed by `Cache-Control`, expiry, and validators.
**Usage:** "The stale HTML came from the browser's HTTP cache, not the CDN."
**Related:** Cache-Control, ETag, shared cache
**Plain:** Saved copies of web responses, kept by the browser or servers in between, labeled by address and certain request details. Response settings decide how long a copy stays fresh.
**Simple:** Your browser keeps yesterday's site logo, so the page shows it instantly instead of downloading it again.

### Shared cache
**Meaning:** A cache serving many users, such as a CDN or corporate proxy, as opposed to a private browser cache. `private` directives keep personalised responses out of it.
**Usage:** "Mark the account page `private` so the shared cache never stores it."
**Related:** HTTP cache, private cache, CDN
**Plain:** A cache used by many people, such as a delivery network or an office proxy, unlike your browser's own. Personal pages are marked private so they stay out of it.
**Simple:** A library's shared newspaper rack is fine for news, but your personal bank letter must never go on it.

### Private cache (browser cache)
**Meaning:** The per-user cache in one browser, which may store responses a shared cache must not. `no-store` still forbids even this.
**Usage:** "The back-button shows the cached invoice from the private cache."
**Related:** shared cache, Cache-Control, no-store
**Plain:** A browser keeps its own copy of pages and files for one person. It may keep private things that shared copies elsewhere must not, unless the site says to keep nothing at all.
**Simple:** You press Back and your bank statement appears instantly, because your own browser kept a copy just for you.

### Cache-Control
**Meaning:** The response header family controlling storability and freshness: `max-age`, `s-maxage`, `public`, `private`, `no-cache`, `no-store`, `must-revalidate`, `immutable`. It is the caching contract.
**Usage:** "Hashed assets get `max-age=31536000, immutable`, HTML gets a short `s-maxage`."
**Related:** max-age, s-maxage, immutable
**Plain:** A set of instructions a website sends with each file, telling browsers and other stores whether they may keep a copy, for how long, and when they must check again.
**Simple:** A library book has a slip inside: keep two weeks, then return. Another says: read here only, never take home.

### max-age
**Meaning:** How many seconds a response is fresh in a cache, after which it must be revalidated. `max-age=0` forces revalidation on every use.
**Usage:** "Set `max-age` to zero on the deploy page so deploys show immediately."
**Related:** Cache-Control, freshness lifetime, revalidation
**Plain:** A number of seconds a stored copy counts as fresh. After that time runs out, the copy must be checked with the website before it is used again.
**Simple:** A carton of milk says good for three days. On day four you sniff it before pouring.

### s-maxage (shared max-age)
**Meaning:** `max-age` for shared caches only, overriding it there while browsers keep their own value. It lets a CDN hold longer than the browser.
**Usage:** "`s-maxage=86400` with browser `max-age=0` gives the CDN a day, users a fresh check."
**Related:** Cache-Control, shared cache, CDN
**Plain:** A freshness time that applies only to shared copies, such as those kept by a delivery network, while each person's browser keeps its own. It lets the network keep copies longer.
**Simple:** A warehouse keeps the same poster stock for a week, while each shop checks for new posters every morning.

### Freshness lifetime
**Meaning:** The window during which a stored response is used without contacting the origin, computed from `max-age`, `Expires`, or heuristic rules. After it, revalidation decides.
**Usage:** "Heuristic freshness gave the config file a lifetime nobody chose."
**Related:** max-age, Expires, stale response
**Plain:** The stretch of time a stored copy can be reused without asking the website. The time comes from the site's settings or from a guess; afterwards the copy must be checked.
**Simple:** Bread on the counter is fine to eat for a few days. After that, you check it before making toast.

### Expires header
**Meaning:** The legacy absolute-date freshness header, superseded by `max-age` but still read when `Cache-Control` is absent. Dates make relative policies awkward.
**Usage:** "Send `Cache-Control` alongside `Expires` or old proxies misread freshness."
**Related:** Cache-Control, max-age
**Plain:** An older way for a website to say a copy is fresh until a fixed date and time. Newer settings replace it, but browsers still read it when those are missing.
**Simple:** A coupon says valid until 31 March. It does not care when you got it, only the calendar date.

### no-cache
**Meaning:** Storage is allowed, but every use must revalidate with the origin first. The name misleads: it means revalidate, not do-not-store.
**Usage:** "`no-cache` on the API response, store it but always revalidate."
**Related:** Cache-Control, no-store, revalidation
**Plain:** A setting that lets a copy be kept, but says it must be checked with the website before every use. Despite the name, it does not mean do not keep.
**Simple:** You keep the bus timetable on your fridge, but call the station each time to ask whether it changed.

### no-store
**Meaning:** The directive forbidding storage anywhere, in any cache, for sensitive responses. It also applies to the back/forward cache in modern browsers.
**Usage:** "`no-store` on the password-reset page, nothing may be kept."
**Related:** Cache-Control, no-cache, sensitive data
**Plain:** A setting that forbids keeping any copy anywhere, used for sensitive pages. Neither the browser nor anything in between may store it, even for the Back button.
**Simple:** After you read a secret note, you shred it. Nobody, not even you, keeps a copy to look at later.

### must-revalidate
**Meaning:** Once stale, the cache must not serve the response without successful revalidation; failures become errors instead of stale content. `proxy-revalidate` is the shared-cache form.
**Usage:** "`must-revalidate` means an origin outage is a visible error, not day-old prices."
**Related:** Cache-Control, stale-if-error, revalidation
**Plain:** Once a stored copy goes stale, it may not be used until the website confirms it. If the check fails, the visitor sees an error instead of old content.
**Simple:** The price board in a shop goes blank when the head office cannot be reached, rather than showing yesterday's prices.

### immutable
**Meaning:** A `Cache-Control` extension promising the response body never changes for its freshness lifetime, so browsers skip reload revalidation. It pairs with content-hashed URLs.
**Usage:** "`immutable` on the hashed bundle so a reload does not revalidate it."
**Related:** Cache-Control, content hash, cache busting
**Plain:** A promise from the website that a file will never change while it is fresh, so browsers skip checking it even when the page is reloaded.
**Simple:** A printed photo will never change. You glance at the album again without calling the photographer to ask.

### ETag (Entity Tag)
**Meaning:** An opaque version identifier for a representation, sent as `ETag` and echoed in `If-None-Match`, where a `304` means unchanged. Weak (`W/"..."`) etags compare loosely for range requests.
**Usage:** "The ETag matched, the server answered 304 and saved the body transfer."
**Related:** conditional request, 304 Not Modified, validator
**Plain:** A short label a website gives each version of a file. A browser sends the label back; if it still matches, the site answers "unchanged" without resending the file.
**Simple:** You ask a friend, "Is the playlist still version 7?" They say yes, so you keep your copy instead of downloading it again.

### Validator (cache validator)
**Meaning:** Metadata (`ETag`, `Last-Modified`) letting a cache confirm freshness cheaply with a conditional request. Validators turn would-be downloads into 304s.
**Usage:** "Give every response a strong validator or revalidation cannot save bytes."
**Related:** ETag, Last-Modified, conditional request
**Plain:** Extra information, like a version label or last-changed date, that lets a stored copy be checked cheaply. If nothing changed, the site says so instead of sending the whole file again.
**Simple:** The library stamps each book with an edition number. You read the number aloud and the librarian says, "Still current, keep it."

### Last-Modified
**Meaning:** The timestamp validator echoed as `If-Modified-Since`; changes within one second granularity are invisible to it. ETags are preferred where accuracy matters.
**Usage:** "`Last-Modified` missed same-second edits, we switched to ETags."
**Related:** validator, ETag, conditional request
**Plain:** A date and time saying when a file last changed. Browsers send it back to ask whether anything is newer, but it cannot see two changes within the same second.
**Simple:** Your notebook says "edited at 3:05." You fixed two typos within that same second, and the stamp only shows one change.

### Conditional request
**Meaning:** A revalidation carrying `If-None-Match` or `If-Modified-Since`, answered `304` if unchanged or `200` with a fresh body. It is how stale-but-stored responses refresh cheaply.
**Usage:** "The conditional request revalidated in 2 ms and reused the body."
**Related:** ETag, 304 Not Modified, revalidation
**Plain:** A request that asks the website to send a file only if it changed since a given version or date. If unchanged, the site replies briefly and the stored copy is reused.
**Simple:** You text the shop: "Send me the menu only if it changed since Monday." They reply: "Nope, same menu."

### 304 Not Modified
**Meaning:** The status meaning the conditional request's validator still matches and the stored body may be reused. It carries no body, only updated headers.
**Usage:** "A 304 still costs a round trip, keep `max-age` for the common case."
**Related:** conditional request, ETag
**Plain:** A reply from a website meaning the stored copy is still current and can be reused. It sends no file contents, only a few updated details.
**Simple:** You ask whether the club schedule changed. The organiser just says "No change" instead of handing over a new printout.

### Revalidation
**Meaning:** Checking a stale stored response with the origin before reuse, via validators or a full refetch. `stale-while-revalidate` defers it behind instant stale serving.
**Usage:** "Revalidation on the HTML keeps deploys instant without long `max-age`."
**Related:** conditional request, stale-while-revalidate, freshness
**Plain:** Checking with the website whether a stored copy that has gone stale is still correct before using it, either by comparing a version label or by downloading the file again.
**Simple:** Before reusing last week's shopping list, you check the fridge to see if anything changed.

### Stale-while-revalidate (SWR)
**Meaning:** A `stale-while-revalidate=N` window during which a stale response is served instantly while revalidation happens in the background. The next request gets the fresh copy.
**Usage:** "SWR means the first reader after publish sees old content once, then it's fresh."
**Related:** Cache-Control, revalidation, ISR
**Plain:** A setting that lets an expired copy be shown immediately while a fresh one is fetched quietly in the background. The following visitor then gets the updated version.
**Simple:** The café hands you this morning's newspaper at once while someone runs out for the afternoon edition for the next customer.

### stale-if-error
**Meaning:** A directive allowing a stale response to be served when revalidation fails with an error, for a bounded window. It trades freshness for availability during outages.
**Usage:** "`stale-if-error=86400` kept the catalogue readable through the deploy outage."
**Related:** must-revalidate, availability, Cache-Control
**Plain:** A setting that allows an expired copy to be shown when checking with the website fails, for a limited time. Visitors see slightly old content instead of an error.
**Simple:** The weather app cannot connect, so it keeps showing this morning's forecast rather than a blank screen.

### Vary header
**Meaning:** Lists request headers (`Accept-Language`, `Accept-Encoding`, origin) whose values produce different stored variants. Missing `Vary` serves the wrong variant from cache.
**Usage:** "Add `Vary: Accept-Encoding` or the CDN serves gzip bytes to raw clients."
**Related:** content negotiation, cache key, variant
**Plain:** A list of request details, such as language or compression, that produce different versions of the same address. Without it, a store may hand out the wrong version.
**Simple:** A menu comes in English and French. Without asking which you speak, the waiter might hand you the wrong one.

### Cache key
**Meaning:** The inputs identifying a stored response: URL, method, and any `Vary` headers. Richer keys fragment the cache; poorer keys collide.
**Usage:** "The cache key ignored the language header, French users got English pages."
**Related:** Vary header, cache partitioning
**Plain:** The set of details used to file and find a stored copy: the address, the kind of request, and any listed request details. Too many splits the store, too few mixes versions up.
**Simple:** A coat check gives tickets by coat colour only. Two black coats share a ticket, and someone leaves with the wrong one.

### CDN (Content Delivery Network)
**Meaning:** A geographically distributed cache network serving static and cacheable dynamic content near users, absorbing origin load. Configuration errors there are global outages.
**Usage:** "The CDN serves the hashed assets, the origin only ships HTML and API."
**Related:** edge caching, PoP, origin
**Plain:** A network of computers spread around the world that keep copies of a website's files and hand them to visitors nearby, taking load off the main server.
**Simple:** A popular bakery opens small shops in every town, stocked from the main kitchen, so nobody drives across the country for bread.

### Edge caching
**Meaning:** Storing responses at edge locations close to users, governed by CDN rules and `s-maxage`. Dynamic personalised content stays at the origin.
**Usage:** "Edge caching the product pages cut origin traffic by 90%."
**Related:** CDN, s-maxage, origin shielding
**Plain:** Keeping copies of website responses on servers close to visitors, following the delivery network's rules. Pages tailored to one person are still made by the main server.
**Simple:** Local newsstands keep stacks of today's paper, but a personalised letter still comes straight from the sender.

### PoP (Point of Presence)
**Meaning:** One physical edge location of a CDN. Per-PoP caches mean the same URL can be fresh in one city and stale in another after a purge.
**Usage:** "The purge reached Frankfurt but not São Paulo, classic per-PoP lag."
**Related:** CDN, edge caching, cache purging
**Plain:** One physical location of a content delivery network. Each location keeps its own copies, so after clearing, one city can show the new version while another still shows the old.
**Simple:** A chain updates its menu. The Paris branch has new boards up, but the Rome branch still shows yesterday's prices.

### Origin (cache sense)
**Meaning:** The authoritative server behind a CDN or cache; the source of truth when caches miss or revalidate. Caches are optimisations, never the source.
**Usage:** "The origin is rate-limited, raise the CDN hit ratio instead."
**Related:** CDN, origin shielding, cache miss
**Plain:** The main server behind a cache or delivery network, holding the real, correct content. Stored copies are just shortcuts; when they are missing or doubtful, the origin is asked.
**Simple:** Branch shops sell copies of the recipe book, but when in doubt, everyone checks with the head chef's original.

### Origin shielding
**Meaning:** A mid-tier cache layer between edge PoPs and origin, collapsing many edge misses into few origin fetches. It protects small origins from thundering herds.
**Usage:** "Origin shielding turned a 10k-request herd into one fetch per minute."
**Related:** CDN, thundering herd, cache stampede
**Plain:** A middle layer of storage between many local copy stations and the main server. Many requests for the same missing file become a few requests to the main server.
**Simple:** Instead of every corner shop phoning the factory, they all ask one regional warehouse, which places a single order.

### Cache miss / cache hit
**Meaning:** A miss fetches from origin (or the next tier); a hit serves stored bytes. Hit ratio is the headline CDN health metric.
**Usage:** "Hit ratio dropped to 40% after the URL scheme changed."
**Related:** origin, CDN, cache stampede
**Plain:** A hit means a stored copy answered the request; a miss means it had to be fetched from the main server or the next layer. The share of hits shows how well storage works.
**Simple:** You look for milk in your fridge: there it is, a hit. Empty shelf means a trip to the shop, a miss.

### Cache stampede (thundering herd, cache)
**Meaning:** Many requests finding an expired entry at once and all fetching the origin, overwhelming it with duplicate work. Request coalescing and SWR prevent it.
**Usage:** "Expiry alignment caused a cache stampede, add jitter to the TTLs."
**Related:** origin shielding, stale-while-revalidate, jitter
**Plain:** Many requests find the same stored copy has just expired and all ask the main server at once, overloading it with the same work. Merging requests or serving the old copy prevents it.
**Simple:** The cookie jar empties, and every child runs to bake a new batch at the same time, jamming the kitchen.

### Request coalescing (cache lock)
**Meaning:** Collapsing concurrent misses for the same key into one origin fetch whose result all waiters share. Most CDNs do this automatically.
**Usage:** "Request coalescing at the edge is why the stampede never reached origin."
**Related:** cache stampede, origin shielding
**Plain:** When many requests miss the same stored file at once, only one goes to the main server, and everyone waiting shares that single answer.
**Simple:** Ten friends want pizza. One person phones in the order, and everyone eats from that delivery.

### Cache invalidation
**Meaning:** Marking stored responses stale deliberately: by URL purge, surrogate keys, short TTLs, or versioned URLs. Correct invalidation is the hard half of caching.
**Usage:** "Tag-based invalidation purged every page containing that product."
**Related:** cache purging, surrogate key, versioned URL
**Plain:** Deliberately marking stored copies as out of date, for example by clearing them by address or label, using short lifetimes, or changing addresses. Doing this correctly is the hard part of caching.
**Simple:** You change the shop's prices, so you take down every old price tag that shows the old number.

### Cache purging (purge)
**Meaning:** Explicitly evicting URLs or tags from a CDN, propagating per PoP. Purges are eventually consistent across regions.
**Usage:** "Purge the HTML by tag, the assets are hashed and need nothing."
**Related:** cache invalidation, surrogate key, PoP
**Plain:** Telling a delivery network to throw away stored copies of certain addresses or labels. The order spreads location by location, so different regions update at slightly different times.
**Simple:** Head office tells every branch to bin the old flyers. Some branches do it today, others tomorrow.

### Surrogate key (cache tag)
**Meaning:** A label attached to cached responses for group purging: purge the tag, evict every response carrying it. CDNs differ in the mechanism and name.
**Usage:** "Tag product pages with `product-42`, publish purges that one tag."
**Related:** cache purging, cache invalidation
**Plain:** A label attached to stored copies so a whole group can be cleared at once: clear the label and every copy carrying it goes. Each delivery network names and handles this differently.
**Simple:** Every jar of strawberry jam has a red sticker. When the recipe changes, you pull all red-sticker jars off the shelf.

### Versioned URL (cache busting)
**Meaning:** Embedding a version or content hash in the URL so a new deploy is a new URL and old caches are harmless. The HTML that references it stays short-lived.
**Usage:** "Cache busting by content hash means purge only ever touches HTML."
**Related:** content hash, cache invalidation, immutable
**Plain:** Putting a version number or fingerprint of the content into a file's address, so each new release has a new address and old stored copies simply go unused.
**Simple:** The poster is renamed "summer-v2." Old copies of "summer-v1" on walls do not matter, since everyone looks for v2.

### Cache busting
**Meaning:** Any technique forcing clients to fetch a fresh copy: hashed filenames, version query params, or short TTLs. Query-param busting fragments shared caches.
**Usage:** "The `?v=` cache busting defeated the CDN key, use hashed paths."
**Related:** versioned URL, cache key
**Plain:** Any trick that makes browsers fetch a fresh copy, such as changing file names, adding a version to the address, or setting short lifetimes. Adding versions to the address can split shared stores.
**Simple:** You rename your homework file "essay-final-2," so your teacher opens the new one instead of the old one they saved.

### Cache poisoning
**Meaning:** Storing an attacker-influenced response under a shared key so victims receive it, usually via unkeyed headers reflected into the body. Keying on every reflected input is the defence.
**Usage:** "Cache poisoning via the forwarded-host header served the attacker's domain to everyone."
**Related:** cache key, Vary header, web cache deception
**Plain:** An attacker gets a harmful response stored under a shared label, so everyone who asks for that page gets the bad version. Filing copies by every input that affects the page prevents it.
**Simple:** Someone swaps the shop's sample menu with a fake one, and every customer who asks for a menu receives the fake.

### Web cache deception
**Meaning:** Tricking a cache into storing a private page under a public-looking key, often by adding a fake extension or path suffix. Authenticated routes must be `private`/`no-store`.
**Usage:** "Cache deception stored the account page as `.css`, audit the delimiter handling."
**Related:** cache poisoning, private cache, no-store
**Plain:** An attacker tricks a shared store into keeping someone's private page as if it were a public file, often by adding a fake file ending to the address. Private pages must forbid storing.
**Simple:** Your private diary is filed under "public brochures" because of a misleading label, so anyone can pick up a copy.

### Cache partitioning (double-keyed cache)
**Meaning:** Browsers keying HTTP cache entries by the top-level site as well as the resource, so cross-site embeds cannot probe or share entries. It blunts XS-Leak probing.
**Usage:** "Cache partitioning stopped the cross-site timing probe from hitting."
**Related:** XS-Leak, cache key, privacy
**Plain:** Browsers file stored copies by both the file and the website you are visiting, so one site cannot peek at or reuse what another site stored.
**Simple:** Each guest at a hotel gets a separate fridge, so nobody can check what snacks another guest bought.

### Service worker cache (Cache Storage)
**Meaning:** The per-origin store a service worker manages explicitly, keyed by request URL with `Cache.put/match`. Versioning and cleanup on `activate` are the app's job.
**Usage:** "Bump the Cache Storage version per deploy or the worker serves the old shell."
**Related:** service worker, offline-first, versioned URL
**Plain:** A storage area that a website's background script controls directly, saving and finding responses by address. The app itself must label versions and delete old ones.
**Simple:** You keep a recipe box yourself. When recipes change, you must remove the old cards, or you keep cooking the old dish.

### Offline-first
**Meaning:** Designing the app to work fully from local caches and sync when connectivity returns, for example a service worker plus IndexedDB queue. It raises invalidation stakes.
**Usage:** "Offline-first means the mutation queue replays when the network returns."
**Related:** service worker, Cache Storage, IndexedDB
**Plain:** Designing an app to work fully from what is stored on the device, then catching up with the server when the connection returns. Keeping stored data correct matters even more.
**Simple:** You add to your shopping list on a plane. When you land, the list quietly syncs with your partner's phone.

### SSR / edge-rendered responses caching
**Meaning:** Caching server-rendered HTML at the edge with short TTLs and tags, rather than per-request rendering. Personalised fragments must be excluded or vary-keyed.
**Usage:** "Cache the SSR HTML 60 seconds by tag, the personalised nav is private."
**Related:** SSR, surrogate key, edge caching
**Plain:** Storing pages that the server built, on servers near visitors, for short times and with labels, instead of building each page per visit. Parts for one person must be left out or stored separately.
**Simple:** A café keeps ready-made sandwiches for a short while, but writes each customer's name on the cup fresh.

### ESI / edge-side includes
**Meaning:** Assembling cached page fragments at the edge, inserting fresh includes into a cached shell. A precursor to component-level edge composition.
**Usage:** "ESI put the live cart count into the otherwise cached header."
**Related:** edge caching, fragment caching, cache invalidation
**Plain:** Building a page at a nearby server from stored pieces, slotting fresh pieces into an otherwise stored outline. It was an early way to mix stored and live parts.
**Simple:** A printed shop sign has a blank spot where today's special is chalked in each morning.

### Fragment caching
**Meaning:** Caching rendered pieces (nav, sidebar, partials) independently with their own keys and TTLs. It is the application-level version of edge assembly.
**Usage:** "Fragment caching the sidebar removed it from the per-request render."
**Related:** ESI, cache invalidation, SSR
**Plain:** Storing ready-made pieces of a page, like a menu bar or sidebar, separately, each with its own label and lifetime, so they need not be rebuilt every time.
**Simple:** You bake the cake base once and keep it, then only add fresh frosting for each order.

### TTL (time to live)
**Meaning:** The configured lifetime of a cache entry or other resource, in seconds or minutes. Jittered TTLs avoid synchronised expiry stampedes.
**Usage:** "Add jitter to the TTL so a thousand entries do not expire together."
**Related:** max-age, freshness lifetime, jitter
**Plain:** How long a stored item stays valid before it expires, set in seconds or minutes. Adding a little randomness to each time stops many items from expiring together.
**Simple:** A sticky note says "good for 10 minutes." After that, you throw it away and write a new one.

### Locking / stampede protection (application cache)
**Meaning:** A per-key lock or probabilistic early refresh in app caches (Redis, Memcached) so one worker recomputes while others serve stale. It mirrors CDN coalescing.
**Usage:** "Stampede protection with a soft early-refresh kept the one key hot."
**Related:** cache stampede, stale-while-revalidate, Redis
**Plain:** Inside an app's own memory store, a lock or early refresh lets one worker rebuild an expired item while others keep using the old one, so they do not all rebuild it at once.
**Simple:** When the coffee pot empties, one person brews a new pot while everyone else finishes the last cups.

### Negative caching
**Meaning:** Caching a not-found or error result briefly so repeated misses do not hammer the origin or upstream. Duration must be short or genuine recovery lags.
**Usage:** "Negative caching the 404s for 10 seconds absorbed the scanner."
**Related:** HTTP cache, Cache-Control, denial of service
**Plain:** Briefly remembering that something was not found or failed, so repeated requests for it do not keep hitting the server. The memory must be short, or real fixes appear late.
**Simple:** A shop says "sold out" on a sign for an hour, so customers stop asking at the counter every minute.

### Browser cache vs CDN cache (split TTL)
**Meaning:** Encoding different lifetimes for browser (`max-age`) and shared caches (`s-maxage`) in one response. It is the standard static-asset recipe.
**Usage:** "Split TTLs: browsers revalidate, the CDN holds a week."
**Related:** s-maxage, max-age, CDN
**Plain:** One response that gives browsers one lifetime and shared delivery networks another, letting the network keep files longer while browsers check sooner. This is the usual setup for fixed files.
**Simple:** The warehouse keeps stock for a week, but each shop checks the warehouse every morning.

### edge function (edge runtime)
**Meaning:** Server code deployed to a CDN or platform's many edge locations and run close to the user, usually in a lightweight isolate runtime with Web-standard APIs, fast cold starts and limits on CPU time and Node.js APIs. Used for routing, auth checks and personalization.
**Usage:** "Do the geo redirect in an edge function so it never reaches the origin."
**Related:** CDN (Content Delivery Network), serverless (FaaS, function as a service), CDN cache (edge cache)
**Plain:** Small pieces of website code that run on servers spread around the world, near each visitor, so responses come back faster.
**Simple:** Like a chain shop handling simple returns at every local branch instead of sending them all to headquarters.

### static asset hosting (object storage plus CDN)
**Meaning:** Serving built frontend files such as HTML, JavaScript, CSS and images from object storage, like an S3-compatible bucket, behind a CDN, with no application server. Fingerprinted filenames allow long cache lifetimes.
**Usage:** "The marketing site is just static asset hosting: a bucket, a CDN and a deploy script."
**Related:** CDN (Content Delivery Network), SSG (Static Site Generation), Cache-Control
**Plain:** Putting a website's ready-made files in online storage and delivering them through a worldwide network of servers, without any program running for each visit.
**Simple:** Like printing leaflets once and stacking them in shops everywhere, rather than writing each one on request.

### Age header
**Meaning:** An HTTP response header giving the number of seconds since a cached response was generated or validated at the origin. Clients and caches use it with max-age to judge freshness; a nonzero value shows a cache served the response.
**Usage:** "Age: 3540 with max-age 3600 means that object goes stale in a minute."
**Related:** Cache-Control, CDN cache (edge cache), Cache-Status header
**Plain:** A label on a web response saying how many seconds ago it was fetched from the original server, showing how old the stored copy is.
**Simple:** Like a 'baked 2 hours ago' tag on bread at the bakery counter.

### Cache-Status header
**Meaning:** A standardized HTTP response header (RFC 9211) in which each cache in the path reports how it handled the request, such as hit, forward reason, TTL and whether it stored the response. It standardizes what vendor-specific X-Cache headers did.
**Usage:** "Cache-Status says fwd=uri-miss at the edge, so the purge worked."
**Related:** Age header, CDN cache (edge cache), Cache-Control
**Plain:** A label on a web response that tells you whether a stored copy was used along the way, and if not, why not.
**Simple:** Like a receipt note saying 'from shelf stock' or 'ordered from the warehouse because the shelf was empty'.

### full-page cache
**Meaning:** Caching an entire rendered HTML response so later requests skip application code and the database. It gives large speedups for anonymous traffic but must bypass or vary on cookies, sessions and personalized content.
**Usage:** "Logged-in users bypass the full-page cache because of the cart cookie."
**Related:** CDN cache (edge cache), Varnish (HTTP accelerator), cache invalidation (staleness)
**Plain:** Saving a whole finished web page so the next visitor gets the copy instantly, without the server building it again.
**Simple:** Like photocopying a finished newsletter for everyone instead of hand-writing each copy.

### image CDN (on-the-fly image transformation)
**Meaning:** A CDN service that resizes, crops, compresses and converts images to formats like WebP or AVIF per request, based on URL parameters or the browser's Accept header, and caches each variant at the edge.
**Usage:** "Request ?w=640&format=auto from the image CDN instead of storing five sizes."
**Related:** Image optimisation, Responsive images (`srcset`/`sizes`), CDN (Content Delivery Network)
**Plain:** A service that automatically makes the right size and type of each picture for every visitor's screen, then keeps those versions ready nearby.
**Simple:** Like a photo shop printing any size you ask for from one original, and keeping copies of popular sizes.

### microcaching
**Meaning:** Caching dynamic responses for a very short time, typically one to ten seconds, at a reverse proxy. Under heavy traffic it collapses many identical requests into one backend hit per interval while content stays almost live.
**Usage:** "A one-second microcache on the homepage took the backend from 2,000 to 5 requests per second."
**Related:** Reverse Proxy, Nginx, stale-while-revalidate
**Plain:** Keeping a copy of a busy page for just a second or so, so that a crowd of visitors at once only makes the server build it once.
**Simple:** Like a café writing today's specials on a board each minute instead of answering every customer individually.

### session store
**Meaning:** A shared server-side store, often Redis or a database table, that holds session data keyed by a session ID in a cookie. It lets any app instance serve any user and makes sessions revocable.
**Usage:** "Move sessions to the shared session store so we can drop sticky sessions on the load balancer."
**Related:** Redis (usage pattern), cookie-based authentication (session authentication), sticky sessions
**Plain:** A central place where a website keeps who's logged in and their temporary data, so any of its servers can recognize a returning visitor.
**Simple:** Like a cloakroom where any attendant can find your coat from the ticket number.

### Varnish (HTTP accelerator)
**Meaning:** An open-source caching reverse proxy that sits in front of web servers and serves cached HTTP responses from memory. Its behavior, including what to cache, key and purge, is programmed in its own configuration language, VCL.
**Usage:** "Strip the tracking query params in VCL so Varnish doesn't cache a copy per campaign."
**Related:** Reverse Proxy, full-page cache, surrogate key
**Plain:** Software placed in front of a website that remembers pages and hands out copies very quickly, so the main server does less work.
**Simple:** Like a receptionist who memorizes common answers so the expert upstairs isn't disturbed.

### clear cache (stale files after deploy)
**Meaning:** Removing cached copies so new versions load, through a hard reload, cleared browser data or a CDN purge. If users must do it after every release, fix caching headers and use content hashes in file names.
**Usage:** "They still see the old button, either purge the CDN or check why index.html is cached."
**Related:** cache busting, CDN purge, content hash, service worker
**Plain:** Throwing away saved copies of a website so you get the newest version.
**Simple:** Your printed bus schedule is out of date, so you throw it away and pick up the current one.

### Redis for web apps
**Meaning:** An in-memory data store web backends use for sessions, cached query results, rate limit counters, queues and pub/sub. It is very fast and supports expiry times; treat it as losable unless persistence is configured.
**Usage:** "Keep the rate limit counters in Redis so all instances share them."
**Related:** caching, session store, job queue, TTL
**Plain:** A very fast storage service that websites use to remember short-term things, like who is logged in.
**Simple:** Sticky notes on your monitor: quicker than the filing cabinet, and many are thrown away after a while.

### cache hit ratio
**Meaning:** The share of requests answered from a cache instead of the origin. A higher ratio means faster responses and less server load. Query strings, cookies and Vary headers that split entries can pull it down.
**Usage:** "Hit ratio collapsed after marketing added tracking parameters to every link."
**Related:** CDN, cache key, origin server, Vary header
**Plain:** How often a saved copy could be used instead of fetching the page fresh.
**Simple:** Of ten times you look for a pen, how often it's already on your desk instead of in the storeroom.

### cache-aside (lazy caching)
**Meaning:** The app first looks in the cache; on a miss it reads the database, stores the result with an expiry and returns it. On updates it deletes or refreshes the entry, otherwise readers get stale data.
**Usage:** "We cache-aside the product lookup and delete the key when a product is edited."
**Related:** Redis, TTL, cache invalidation, cache stampede
**Plain:** The program checks its quick storage first, and only goes to the main database if the answer isn't there, then keeps a copy.
**Simple:** You check your notes for a phone number, look it up if missing and write it down for next time.

### cache warming
**Meaning:** Requesting or precomputing popular content after a deploy or purge, before visitors do, so the first users don't hit slow uncached paths. A crawler or script often walks the most visited URLs.
**Usage:** "Warm the cache for the top product pages before the sale opens."
**Related:** CDN, cache miss, cache stampede, prerendering
**Plain:** Preparing saved copies of popular pages in advance, so the first visitors don't have to wait.
**Simple:** A bakery bakes the popular rolls before opening, so the first customer isn't waiting for the oven.

### hit, miss and bypass (CF-Cache-Status)
**Meaning:** Values CDNs report to show how a request was served: HIT from cache, MISS fetched from the origin and perhaps stored, BYPASS deliberately not cached. Cloudflare uses the CF-Cache-Status header and also has values such as DYNAMIC and EXPIRED.
**Usage:** "Every request says BYPASS, the origin is setting a cookie on that route."
**Related:** CDN, Cache-Control, origin server, cache hit ratio
**Plain:** A label on each response saying whether it came from a saved copy, had to be fetched or was never meant to be saved.
**Simple:** A warehouse note: "from the shelf", "ordered from the factory" or "always made to order".

### memory cache and disk cache
**Meaning:** Two places a browser can serve a resource from without the network, shown in the DevTools Network panel. Memory cache is held in RAM for quick reuse and is short-lived; disk cache persists between visits according to caching headers.
**Usage:** "It says from disk cache, tick Disable cache in DevTools before testing."
**Related:** HTTP cache, DevTools, Cache-Control, service worker
**Plain:** The browser keeps some files in fast temporary memory and others saved on the drive for later visits.
**Simple:** What you're holding in your hand versus what you put away in a drawer for tomorrow.

### heuristic caching
**Meaning:** A browser or proxy deciding by itself how long to reuse a response that has no explicit expiry, often a fraction of the time since its Last-Modified date. Set Cache-Control explicitly to avoid surprise stale files.
**Usage:** "No Cache-Control header, so the browser is guessing and keeping the old JSON."
**Related:** Cache-Control, Last-Modified, revalidation, stale content
**Plain:** When a website doesn't say how long a file stays fresh, the browser makes its own guess.
**Simple:** Food without a date label: you guess it's still fine because it hasn't changed in ages.

### Next.js data cache (revalidate, cacheTag)
**Meaning:** Next.js features that keep fetched or computed data across requests. You set how often it refreshes with revalidation times, and tag entries, for example with cacheTag, so they can be invalidated on demand. Defaults differ between versions.
**Usage:** "After saving the post, revalidate its tag so the page shows the new text."
**Related:** Next.js, incremental static regeneration, revalidateTag, cache invalidation
**Plain:** The website framework remembers data it already fetched and refreshes it on a schedule or when told to.
**Simple:** A notice board copy of the menu that's replaced every hour, or at once when the chef says it changed.

### personalized content caching
**Meaning:** The risk that a response made for one user, such as an account page, gets stored in a shared cache and served to others. Mark it Cache-Control private or no-store, and make sure cache keys cover anything that changes the output.
**Usage:** "Someone saw another customer's name, the CDN cached the profile page."
**Related:** Cache-Control private, cache key, CDN, web cache deception
**Plain:** A page meant only for you must not be saved somewhere and shown to the next visitor.
**Simple:** A barista hands the next customer the cup with your name and your special order.

### precache (app shell)
**Meaning:** A service worker downloading and storing an app's core HTML, CSS and scripts during installation, so the basic interface opens instantly and offline. The list needs versioning so updates replace old files.
**Usage:** "Precache the shell with Workbox, fetch the actual data at runtime."
**Related:** service worker, progressive web app, Cache Storage, Workbox
**Plain:** The website saves its basic frame on your device ahead of time, so it opens even with no internet.
**Simple:** Packing the tent frame before the trip, so you only need to add supplies when you arrive.
