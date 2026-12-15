# Caching Layers

In-memory caches between clients and the database: patterns for loading, invalidating and surviving their failure modes.

---

### cache (in-memory cache)
**Meaning:** A fast ephemeral store of copied data placed in front of a slower source so repeated reads avoid the source.
**Usage:** "The cache absorbs the dashboard reads, the database only sees misses."
**Related:** cache-aside, TTL, cache hit rate

### cache hit
**Meaning:** A read served from the cache without touching the underlying store.
**Usage:** "The cache hit rate on product pages is ninety-eight percent."
**Related:** cache miss, cache hit rate, cache-aside

### cache miss
**Meaning:** A read that found no usable cached entry and had to load from the source store.
**Usage:** "Every cold start is a wave of cache misses."
**Related:** cache hit, cache-aside, cache stampede

### cache hit rate (hit ratio)
**Meaning:** The proportion of reads served from cache, the headline efficiency metric of any caching layer.
**Usage:** "Watch the cache hit rate after deploy, it dips while the cache warms."
**Related:** cache hit, eviction policy, cache stampede

### cache-aside (lazy loading)
**Meaning:** A pattern where the application checks the cache, and on a miss loads from the database and populates the cache.
**Usage:** "Cache-aside kept the user profile code simple: miss, load, store."
**Related:** read-through, write-through, TTL

### read-through cache
**Meaning:** A pattern where the cache itself loads misses from the source, hiding the fallback from the application.
**Usage:** "As a read-through cache, Redis hides the database behind get()."
**Related:** cache-aside, cache loader, write-through

### write-through cache
**Meaning:** A pattern where every write goes to the cache and synchronously to the database before acknowledging.
**Usage:** "Write-through keeps the cache fresh at the cost of write latency."
**Related:** write-back cache, cache-aside, consistency

### write-back cache (write-behind cache)
**Meaning:** A pattern where writes land only in the cache and are flushed to the database asynchronously in batches.
**Usage:** "A write-back cache makes bursts cheap and loses data if the node dies."
**Related:** write-through cache, durability, outbox pattern

### cache invalidation
**Meaning:** Removing or expiring cached entries so stale copies stop being served after the source changes.
**Usage:** "Cache invalidation on price update is the hard part everyone underestimates."
**Related:** TTL, delete-on-write, stampede protection

### TTL (time to live) in caching
**Meaning:** A per-entry lifetime after which the cache drops the entry and the next read reloads it.
**Usage:** "Give the search results a TTL of sixty seconds."
**Related:** cache-aside, eviction policy, cache invalidation

### eviction policy (eviction algorithm)
**Meaning:** The rule deciding which entries leave when the cache is full: LRU, LFU, FIFO, random or TTL-based.
**Usage:** "Under LRU eviction the old campaign pages fell out first."
**Related:** LRU, LFU, cache size

### LRU (least recently used)
**Meaning:** An eviction policy discarding the entry idle longest, favouring recency of access.
**Usage:** "LRU suits browsing traffic badly when one scan floods the cache."
**Related:** eviction policy, LFU, FIFO

### LFU (least frequently used)
**Meaning:** An eviction policy discarding the least often accessed entries, favouring frequency over recency.
**Usage:** "LFU protects the always-hot keys from one-off scans."
**Related:** LRU, eviction policy

### FIFO (first in, first out)
**Meaning:** An eviction policy discarding the oldest inserted entries regardless of use.
**Usage:** "FIFO is fine for session tokens, every entry ages out alike."
**Related:** eviction policy, LRU

### hot key
**Meaning:** A single cache key receiving a disproportionate share of traffic, overwhelming one cache node or connection.
**Usage:** "One hot key for the viral post saturated a single Redis shard."
**Related:** hot shard, key skew, cache stampede

### cache stampede (thundering herd)
**Meaning:** Many concurrent requests missing on the same expired key and all hitting the database at once.
**Usage:** "The cache stampede at midnight took the database down."
**Related:** cache miss, stampede protection, TTL jitter

### stampede protection (request coalescing, single-flight)
**Meaning:** Techniques letting only one request reload a missing key while others wait for its result.
**Usage:** "Single-flight stampede protection turned the herd into one database query."
**Related:** cache stampede, mutex, lock

### TTL jitter
**Meaning:** Randomising TTLs by a small amount so many keys do not expire simultaneously and stampede together.
**Usage:** "Add TTL jitter of ten percent to the session entries."
**Related:** cache stampede, TTL in caching

### cache warming (pre-warming)
**Meaning:** Pre-loading the cache with expected hot data after a restart or deploy, before traffic arrives.
**Usage:** "Cache warming runs the top-thousand product pages before launch."
**Related:** cache hit rate, cold start

### cold cache (cold start)
**Meaning:** A freshly started or emptied cache where almost every read misses until it fills.
**Usage:** "Expect a cold cache slowdown for the first minutes after failover."
**Related:** cache warming, cache miss

### negative caching
**Meaning:** Caching the fact that something does not exist, so repeated lookups of absent keys stop hitting the source.
**Usage:** "Negative caching stopped the deleted-account probes hammering the database."
**Related:** cache miss, TTL, cache stampede

### cache penetration / cache attack traffic
**Meaning:** Requests for keys that will never exist, bypassing the cache and loading the source; mitigated by negative caching or bloom filters.
**Usage:** "Cache penetration with random ids bypassed every layer."
**Related:** negative caching, bloom filter

### CDN cache (edge cache)
**Meaning:** A cache operated at the network edge close to users, serving static or short-lived responses with a few milliseconds of latency.
**Usage:** "The CDN cache holds the images and the public pages."
**Related:** cache, TTL, cache invalidation

### stale-while-revalidate
**Meaning:** A refresh strategy serving the stale entry immediately while revalidating it in the background for the next request.
**Usage:** "Stale-while-revalidate keeps latency flat while prices refresh."
**Related:** cache-aside, TTL, eventual consistency

### cache consistency (cache coherence)
**Meaning:** How closely cached copies track the source: write-through is coherent, TTL-based caches are eventually coherent.
**Usage:** "Cache consistency drives the choice between write-through and TTL."
**Related:** write-through cache, TTL, eventual consistency

### Redis (usage pattern)
**Meaning:** An in-memory data-structure server used as cache, session store, queue or lock service, with optional persistence.
**Usage:** "Keep sessions in Redis so any API node can read them."
**Related:** Memcached, cache-aside, TTL

### Memcached (usage pattern)
**Meaning:** A simple distributed in-memory cache storing opaque values, with no persistence and slab-based eviction.
**Usage:** "Memcached fronts the rendered fragments, nothing durable lives there."
**Related:** Redis, cache-aside, eviction policy

### cache partitioning / sharding (consistent hashing cache cluster)
**Meaning:** Spreading keys across cache nodes by hash so capacity and hot keys are shared.
**Usage:** "Consistent hashing on the cache cluster kept one node's death to one slice of keys."
**Related:** consistent hashing, hot key, shard

### cache node failure / cache eviction storm omitted in practice
**Meaning:** A sudden loss or flush of a cache node whose keys all miss at once in front of the database.
**Usage:** "A cache node failure became a database incident within seconds."
**Related:** cache stampede, cold cache, connection pool

### second-level cache (L2 cache)
**Meaning:** A cache shared across application instances (distinct from a per-process first-level cache) in front of the database.
**Usage:** "The shared second-level cache is why any node can serve any session."
**Related:** cache-aside, read-through cache, first-level cache

### first-level cache (local cache)
**Meaning:** A per-process or per-request cache holding recently loaded objects, invisible to other processes.
**Usage:** "The first-level cache dedupes loads inside one request only."
**Related:** second-level cache, cache-aside

### cache key design (key naming)
**Meaning:** The convention for building cache keys (namespace, entity, id, version) so invalidation and debugging stay predictable.
**Usage:** "Version the cache key with the schema version on every deploy."
**Related:** cache invalidation, namespacing

### penetration-resistant caching (bloom-filter fronting)
**Meaning:** Putting a bloom filter in front of the cache so provably absent keys never reach the database.
**Usage:** "Bloom-filter fronting killed the random-id penetration traffic."
**Related:** bloom filter, cache penetration, negative caching
