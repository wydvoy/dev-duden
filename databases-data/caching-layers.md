# Caching Layers

In-memory caches between clients and the database: patterns for loading, invalidating and surviving their failure modes.

---

### cache (in-memory cache)
**Meaning:** A fast ephemeral store of copied data placed in front of a slower source so repeated reads avoid the source.
**Usage:** "The cache absorbs the dashboard reads, the database only sees misses."
**Related:** cache-aside, TTL, cache hit rate
**Plain:** A fast, temporary store holding copies of data in front of a slower source. Repeated reads are answered from the copy instead of asking the source again.
**Simple:** You keep your favourite snacks on the desk instead of walking to the kitchen each time.

### cache hit
**Meaning:** A read served from the cache without touching the underlying store.
**Usage:** "The cache hit rate on product pages is ninety-eight percent."
**Related:** cache miss, cache hit rate, cache-aside
**Plain:** A request for data is answered from the fast temporary store without asking the slower source.
**Simple:** You reach for a pen and it's already on your desk.

### cache miss
**Meaning:** A read that found no usable cached entry and had to load from the source store.
**Usage:** "Every cold start is a wave of cache misses."
**Related:** cache hit, cache-aside, cache stampede
**Plain:** A request for data found no usable copy in the fast temporary store, so it had to be fetched from the slower source.
**Simple:** You reach for a pen, the desk is empty, so you walk to the drawer to get one.

### cache hit rate (hit ratio)
**Meaning:** The proportion of reads served from cache, the headline efficiency metric of any caching layer.
**Usage:** "Watch the cache hit rate after deploy, it dips while the cache warms."
**Related:** cache hit, eviction policy, cache stampede
**Plain:** The share of requests answered from the fast temporary store. It is the main number for judging how well that store is working.
**Simple:** Out of ten times you reach for a pen, nine times it's already on the desk.

### cache-aside (lazy loading)
**Meaning:** A pattern where the application checks the cache, and on a miss loads from the database and populates the cache.
**Usage:** "Cache-aside kept the user profile code simple: miss, load, store."
**Related:** read-through, write-through, TTL
**Plain:** The app first checks a fast memory store. If the data isn't there, it gets it from a slower main database and saves a copy in the fast store for next time.
**Simple:** You look in your snack drawer for cookies. If they're not there, you go to the kitchen, get some, and put them back in the drawer.

### read-through cache
**Meaning:** A pattern where the cache itself loads misses from the source, hiding the fallback from the application.
**Usage:** "As a read-through cache, Redis hides the database behind get()."
**Related:** cache-aside, cache loader, write-through
**Plain:** When the fast temporary store doesn't have the data, it fetches it from the source itself. The app only ever asks the store and never sees the fallback.
**Simple:** You ask your assistant for a file; if it isn't on their desk, they fetch it from storage without telling you.

### write-through cache
**Meaning:** A pattern where every write goes to the cache and synchronously to the database before acknowledging.
**Usage:** "Write-through keeps the cache fresh at the cost of write latency."
**Related:** write-back cache, cache-aside, consistency
**Plain:** Every change is written to the fast temporary store and to the database before the change is confirmed. The copy stays current, but saving takes longer.
**Simple:** A cashier writes each sale on the whiteboard and in the ledger before handing over the receipt.

### write-back cache (write-behind cache)
**Meaning:** A pattern where writes land only in the cache and are flushed to the database asynchronously in batches.
**Usage:** "A write-back cache makes bursts cheap and loses data if the node dies."
**Related:** write-through cache, durability, outbox pattern
**Plain:** Changes are saved only in the fast temporary store at first and passed to the database later, in batches. Saving is quick, but unsaved changes are lost if that machine fails.
**Simple:** A waiter jots orders on a notepad and enters them into the till later; losing the notepad loses the orders.

### cache invalidation
**Meaning:** Removing or expiring cached entries so stale copies stop being served after the source changes.
**Usage:** "Cache invalidation on price update is the hard part everyone underestimates."
**Related:** TTL, delete-on-write, stampede protection
**Plain:** Copies in the fast temporary store are removed or marked expired when the original data changes, so outdated copies stop being shown.
**Simple:** The price on a shelf changes, so the old price sticker is peeled off before anyone sees it.

### eviction policy (eviction algorithm)
**Meaning:** The rule deciding which entries leave when the cache is full: LRU, LFU, FIFO, random or TTL-based.
**Usage:** "Under LRU eviction the old campaign pages fell out first."
**Related:** LRU, LFU, cache size
**Plain:** When a cache (a quick-access copy of data) is full, the eviction policy is the rule that picks which saved item gets thrown out to make room for a new one.
**Simple:** Your phone's photo strip holds ten pictures. Snap an eleventh, and a fixed rule decides which old picture gets bumped off.

### LRU (least recently used)
**Meaning:** An eviction policy discarding the entry idle longest, favouring recency of access.
**Usage:** "LRU suits browsing traffic badly when one scan floods the cache."
**Related:** eviction policy, LFU, FIFO
**Plain:** A rule for a full cache: throw out the item nobody has asked for in the longest time. Items used recently stay, however rarely they were used before.
**Simple:** Your desk fits five books. To add a sixth, you shelve the one you haven't opened for the longest time.

### LFU (least frequently used)
**Meaning:** An eviction policy discarding the least often accessed entries, favouring frequency over recency.
**Usage:** "LFU protects the always-hot keys from one-off scans."
**Related:** LRU, eviction policy
**Plain:** A rule for a full cache: throw out the item asked for the fewest times. Popular items stay even if nobody touched them a moment ago.
**Simple:** A café's small counter shows five cakes. When a new cake arrives, the one ordered least often goes back to the kitchen.

### FIFO (first in, first out)
**Meaning:** An eviction policy discarding the oldest inserted entries regardless of use.
**Usage:** "FIFO is fine for session tokens, every entry ages out alike."
**Related:** eviction policy, LRU
**Plain:** A rule for a full cache: throw out whichever item was added first, no matter how often or recently it was used.
**Simple:** A coat rack holds six coats. A seventh arrives, so the coat hung up earliest comes off, even if its owner just touched it.

### hot key
**Meaning:** A single cache key receiving a disproportionate share of traffic, overwhelming one cache node or connection.
**Usage:** "One hot key for the viral post saturated a single Redis shard."
**Related:** hot shard, key skew, cache stampede
**Plain:** A hot key is one saved item that gets far more requests than any other. All that traffic lands on the single machine or connection holding it and overwhelms it.
**Simple:** Everyone at a party crowds around one bowl of chips. That table gets swamped while the other snack tables sit untouched.

### cache stampede (thundering herd)
**Meaning:** Many concurrent requests missing on the same expired key and all hitting the database at once.
**Usage:** "The cache stampede at midnight took the database down."
**Related:** cache miss, stampede protection, TTL jitter
**Plain:** A saved copy expires, and many requests miss it at the same moment. Every one of them goes to the database together, which can overload it.
**Simple:** The cafeteria whiteboard menu gets wiped. A hundred students all run to the kitchen at once to ask the chef what's for lunch.

### stampede protection (request coalescing, single-flight)
**Meaning:** Techniques letting only one request reload a missing key while others wait for its result.
**Usage:** "Single-flight stampede protection turned the herd into one database query."
**Related:** cache stampede, mutex, lock
**Plain:** When a saved item is missing, only one request fetches it from the source. The other requests wait and then share that one answer.
**Simple:** The menu board is blank. One student asks the chef and writes the answer up; everyone else waits and reads the board.

### TTL jitter
**Meaning:** Randomising TTLs by a small amount so many keys do not expire simultaneously and stampede together.
**Usage:** "Add TTL jitter of ten percent to the session entries."
**Related:** cache stampede, TTL in caching
**Plain:** Each saved item gets a slightly random lifetime (time to live, or TTL) instead of an identical one. Items then expire at scattered times, so they don't all need reloading together.
**Simple:** Instead of every kid's alarm ringing at exactly seven, each rings a minute or two apart, so the bathroom never gets a queue.

### cache warming (pre-warming)
**Meaning:** Pre-loading the cache with expected hot data after a restart or deploy, before traffic arrives.
**Usage:** "Cache warming runs the top-thousand product pages before launch."
**Related:** cache hit rate, cold start
**Plain:** After a restart or new release, the cache is loaded ahead of time with data that is expected to be popular, before visitors arrive and ask for it.
**Simple:** Before the doors open, the bakery fills the display case with its best-selling bread, so the first customers don't wait.

### cold cache (cold start)
**Meaning:** A freshly started or emptied cache where almost every read misses until it fills.
**Usage:** "Expect a cold cache slowdown for the first minutes after failover."
**Related:** cache warming, cache miss
**Plain:** A cache that was just started or emptied holds almost nothing, so nearly every request misses and goes to the slower source until the cache fills up again.
**Simple:** On your first day in a new kitchen, you open every cupboard to find the cups. After a week, you grab them without looking.

### negative caching
**Meaning:** Caching the fact that something does not exist, so repeated lookups of absent keys stop hitting the source.
**Usage:** "Negative caching stopped the deleted-account probes hammering the database."
**Related:** cache miss, TTL, cache stampede
**Plain:** The cache also remembers that something does not exist. Repeated lookups for that missing thing get a quick "not found" instead of asking the source each time.
**Simple:** A shop clerk tapes a note saying "no blue umbrellas" to the counter, so they stop checking the stockroom every time someone asks.

### cache penetration / cache attack traffic
**Meaning:** Requests for keys that will never exist, bypassing the cache and loading the source; mitigated by negative caching or bloom filters.
**Usage:** "Cache penetration with random ids bypassed every layer."
**Related:** negative caching, bloom filter
**Plain:** Requests for items that will never exist skip past the cache every time and land on the source. Remembering "not found" answers or using a quick membership check stops it.
**Simple:** Pranksters keep asking a librarian for books that don't exist. Each request sends the librarian searching the basement shelves again.

### CDN cache (edge cache)
**Meaning:** A cache operated at the network edge close to users, serving static or short-lived responses with a few milliseconds of latency.
**Usage:** "The CDN cache holds the images and the public pages."
**Related:** cache, TTL, cache invalidation
**Plain:** A CDN cache keeps copies of pictures and pages on servers placed near users around the world, so responses arrive quickly instead of travelling from one faraway server.
**Simple:** A pizza chain bakes in a shop on your street, not in one distant factory, so the pizza reaches you fast and hot.

### stale-while-revalidate
**Meaning:** A refresh strategy serving the stale entry immediately while revalidating it in the background for the next request.
**Usage:** "Stale-while-revalidate keeps latency flat while prices refresh."
**Related:** cache-aside, TTL, eventual consistency
**Plain:** When a saved copy is out of date, the cache hands it back right away anyway, then fetches a fresh copy in the background for the next request.
**Simple:** You grab the old menu from the fridge door at once, while someone prints a fresh one for the next person.

### cache consistency (cache coherence)
**Meaning:** How closely cached copies track the source: write-through is coherent, TTL-based caches are eventually coherent.
**Usage:** "Cache consistency drives the choice between write-through and TTL."
**Related:** write-through cache, TTL, eventual consistency
**Plain:** How closely saved copies match the original data. Some setups update copies whenever the original changes; others let copies expire on a timer and briefly show older values.
**Simple:** A shop's price tags versus its till. Retag at every price change and they always match; retag weekly and some tags are briefly wrong.

### Redis (usage pattern)
**Meaning:** An in-memory data-structure server used as cache, session store, queue or lock service, with optional persistence.
**Usage:** "Keep sessions in Redis so any API node can read them."
**Related:** Memcached, cache-aside, TTL
**Plain:** Redis is a program that keeps data in memory for very fast access. Apps use it as a cache, to store logins, to queue jobs or as a lock, optionally saving to disk.
**Simple:** A busy restaurant's whiteboard holds today's specials, the waiting list and who has which table, all readable at a glance by every waiter.

### Memcached (usage pattern)
**Meaning:** A simple distributed in-memory cache storing opaque values, with no persistence and slab-based eviction.
**Usage:** "Memcached fronts the rendered fragments, nothing durable lives there."
**Related:** Redis, cache-aside, eviction policy
**Plain:** Memcached is a simple program spread over several machines that keeps values in memory for quick reuse. It never saves to disk and discards items when space runs out.
**Simple:** A row of sticky notes on a fridge: quick to read, and when space runs out or the power fails, the notes are simply gone.

### cache partitioning / sharding (consistent hashing cache cluster)
**Meaning:** Spreading keys across cache nodes by hash so capacity and hot keys are shared.
**Usage:** "Consistent hashing on the cache cluster kept one node's death to one slice of keys."
**Related:** consistent hashing, hot key, shard
**Plain:** Items are spread across several cache machines by working out a number from each item's name (a hash). The load, including busy items, is shared, and losing one machine affects only its share.
**Simple:** A school sorts lockers by surname into five hallways. If one hallway closes, only students with those surnames are moved.

### cache node failure
**Meaning:** The sudden loss of a cache server, so that every key it held misses at once and the load falls on the database. Consistent hashing, replicas and request limits keep the damage small.
**Usage:** "A cache node failure became a database incident within seconds."
**Related:** cache stampede, cold cache, connection pool
**Plain:** A cache machine suddenly fails or is wiped. Every item it held misses at once, so all those requests pour onto the database together.
**Simple:** The cafeteria's only menu board falls and shatters. Suddenly every student queues at the kitchen window to ask the cook directly.

### second-level cache (L2 cache)
**Meaning:** A cache shared across application instances (distinct from a per-process first-level cache) in front of the database.
**Usage:** "The shared second-level cache is why any node can serve any session."
**Related:** cache-aside, read-through cache, first-level cache
**Plain:** A second-level cache is shared by all copies of an app running on different machines. It sits in front of the database, unlike each copy's private first-level cache.
**Simple:** Each cook has their own spice rack, but the whole kitchen also shares a big pantry that every cook can grab from.

### first-level cache (local cache)
**Meaning:** A per-process or per-request cache holding recently loaded objects, invisible to other processes.
**Usage:** "The first-level cache dedupes loads inside one request only."
**Related:** second-level cache, cache-aside
**Plain:** A first-level cache belongs to a single running program or a single request. It keeps recently loaded items handy, and no other program can see it.
**Simple:** Each student keeps their own pencil case on their desk; classmates can't use it, but it saves a walk to the supply cupboard.

### cache key design (key naming)
**Meaning:** The convention for building cache keys (namespace, entity, id, version) so invalidation and debugging stay predictable.
**Usage:** "Version the cache key with the schema version on every deploy."
**Related:** cache invalidation, namespacing
**Plain:** Rules for naming saved items, such as category, item, number and version. Clear names make it easy to find items and clear out the right ones when data changes.
**Simple:** Labelling freezer boxes "soup, chicken, batch 3" lets you instantly find the right one and toss old batches.

### penetration-resistant caching (bloom-filter fronting)
**Meaning:** Putting a bloom filter in front of the cache so provably absent keys never reach the database.
**Usage:** "Bloom-filter fronting killed the random-id penetration traffic."
**Related:** bloom filter, cache penetration, negative caching
**Plain:** A quick membership check (a bloom filter) sits in front of the cache. When it says an item definitely doesn't exist, the request is stopped before reaching the database.
**Simple:** A doorman holds the guest list. Anyone not on it is turned away at the door, so the host inside is never bothered.

### big key (large value)
**Meaning:** A cache or key-value entry whose value is unusually large, such as a multi-megabyte string or a huge list or hash. Reading, writing or deleting it blocks single-threaded servers, spikes latency and unbalances shards.
**Usage:** "That 40 MB hash is a big key; split it, or every HGETALL stalls the whole Redis node."
**Related:** hot key, Redis (usage pattern), cache partitioning / sharding (consistent hashing cache cluster)
**Plain:** A single stored item that is far too large, slowing down everything else in a fast storage system each time it is used.
**Simple:** One huge parcel at the post counter makes everyone behind it wait.

### distributed cache
**Meaning:** A cache spread across multiple nodes and shared by all application instances, such as a Redis or Memcached cluster. It keeps cached data consistent across servers and scales beyond one machine's memory.
**Usage:** "Move sessions from local memory to the distributed cache so any pod can serve any user."
**Related:** cache (in-memory cache), Redis (usage pattern), consistent hashing
**Plain:** A shared store of quick-access data that many servers use together, instead of each keeping its own copy.
**Simple:** One shared fridge for the whole office instead of a mini fridge under every desk.

### maxmemory policy (Redis eviction policy)
**Meaning:** The Redis setting that decides what happens when memory reaches maxmemory: reject writes (noeviction) or evict keys by LRU, LFU, random choice or nearest TTL, across all keys or only those with an expiry.
**Usage:** "Set maxmemory-policy to allkeys-lru; with noeviction the cache started failing writes."
**Related:** eviction policy (eviction algorithm), Redis (usage pattern), TTL (time to live, expiration)
**Plain:** A setting that tells Redis, a fast in-memory store, what to throw away once it runs out of room.
**Simple:** When the fridge is full, you choose to toss the oldest leftovers or refuse to put anything new in.

### probabilistic early expiration (XFetch)
**Meaning:** A cache stampede defense where each reader may recompute an entry slightly before its TTL ends, with probability rising as expiry nears and scaled by recompute cost. One request refreshes it early instead of many at expiry.
**Usage:** "Use probabilistic early expiration on the leaderboard key so it never expires under full load."
**Related:** Cache stampede (thundering herd, cache), stampede protection (request coalescing, single-flight), TTL jitter
**Plain:** A trick where a cache entry is randomly refreshed a little before it expires, so many users do not all rebuild it at once.
**Simple:** Someone refills the coffee pot when it looks almost empty, so the whole office does not find it empty together.

### query result cache
**Meaning:** Caching the results of database queries, usually in the application layer or a shared cache keyed by query and parameters, to avoid repeating expensive reads. It needs an invalidation strategy when underlying rows change.
**Usage:** "Put the dashboard aggregates in the query result cache for five minutes; nobody needs them live."
**Related:** cache-aside (lazy loading), cache invalidation, Read replica
**Plain:** Saving answers to database questions so the same question can be answered instantly next time.
**Simple:** Writing the answer to a hard sum on a sticky note so you do not redo it every time someone asks.

### Redis Cluster / Redis Sentinel
**Meaning:** Two Redis high-availability modes: Sentinel monitors a primary and its replicas and promotes one on failure, while Cluster shards keys across primaries using 16384 hash slots and adds per-shard failover.
**Usage:** "We outgrew one node, so move from Sentinel to Redis Cluster and fix the multi-key commands."
**Related:** Redis (usage pattern), Failover, Sharding
**Plain:** Ways to run Redis on several machines: one watches for a failed main server and switches to a backup, the other splits data across servers.
**Simple:** A spare goalkeeper ready to step in, versus splitting the field so several keepers each guard a zone.

### Redis persistence (RDB, AOF)
**Meaning:** Redis durability options: RDB writes periodic point-in-time snapshots, while AOF (append-only file) logs every write and replays it on restart. They can be combined, trading durability against performance.
**Usage:** "Enable AOF with fsync every second; with RDB alone a crash loses up to five minutes of writes."
**Related:** Redis (usage pattern), Snapshots vs Backups, Write-ahead log (WAL)
**Plain:** Settings that save Redis's in-memory data to disk, either as regular snapshots or as a running log of every change, so it survives a restart.
**Simple:** Saving your game every ten minutes versus writing down every single move as you make it.

### Valkey
**Meaning:** An open-source, BSD-licensed in-memory key-value store forked from Redis in 2024 after Redis changed its license. It is protocol-compatible with Redis, so existing clients and commands work unchanged.
**Usage:** "The managed cache now runs Valkey; our Redis client library connects without changes."
**Related:** Redis (usage pattern), key-value store, distributed cache
**Plain:** A free, community-run copy of the popular Redis database that works the same way, created after Redis changed its license terms.
**Simple:** Like a community cookbook copied from a famous one when its rules changed: same recipes, still free to share.

### write-around cache
**Meaning:** A caching pattern where writes go directly to the database and bypass the cache, so the cache fills only on reads. It avoids caching data that is rarely read back, at the cost of a miss on the first read.
**Usage:** "Logs are written once and rarely read, so write-around keeps them from flushing hot data out of the cache."
**Related:** cache-aside (lazy loading), write-through cache, write-back cache
**Plain:** New data is saved straight to the main storage and only copied into the fast cache when someone actually reads it.
**Simple:** Filing new papers straight in the archive and only putting one on your desk once someone asks for it.

### distributed lock (Redis lock, Redlock)
**Meaning:** A lock shared by several processes or machines, often a Redis key with an expiry time. If the holder pauses longer than the expiry, two may work at once, so critical writes also need a fencing token or a database constraint.
**Usage:** "The distributed lock expired during a long pause and the job ran twice."
**Related:** fencing, advisory lock, TTL, leader election
**Plain:** A sign saying in use that several computers respect.
**Simple:** A toilet door sign that flips back to free after ten minutes, whether you are done or not.

### Redis pipelining and Lua scripts
**Meaning:** Two ways to run several Redis commands together. Pipelining sends many at once to save round trips, but others can run in between; a Lua script runs as one atomic step on the server and blocks others meanwhile.
**Usage:** "Use a Lua script for the rate limiter, with a pipeline another client can slip in between."
**Related:** atomicity, Redis, rate limiting
**Plain:** Sending many small jobs together, or as one block that nobody can interrupt.
**Simple:** Handing over the whole shopping list at once, or having the shop closed just for you.

### Redis pub/sub vs Streams
**Meaning:** Two messaging options in Redis. Pub/sub delivers only to clients connected at that moment and stores nothing; Streams keep messages, support consumer groups and let clients catch up after a disconnect.
**Usage:** "Notifications got lost during the deploy because we use pub/sub, switch to Streams."
**Related:** consumer group, message queue, event streaming, at-least-once delivery
**Plain:** One is a live announcement, the other keeps messages until they are read.
**Simple:** A station announcement compared with a letter in your letterbox.

### request-scoped cache (DataLoader, per-request memoization)
**Meaning:** A cache that lives only for one request. A loader such as DataLoader also collects single lookups and fetches them in one batch, which removes N+1 queries. As it is discarded afterwards, data rarely gets stale and does not leak between users.
**Usage:** "Create the loader per request, a global one would show user A's data to user B."
**Related:** N+1 query problem, memoization, first-level cache, eager loading
**Plain:** The program remembers answers only while handling one request and asks for several at once.
**Simple:** A waiter collects the whole table's order in one trip, then tears off the note.

### cache size (cache capacity)
**Meaning:** The memory or entry limit of a cache, which decides how much data stays ready to serve. Too small and useful entries are pushed out constantly, too large and it wastes memory or crowds out other processes.
**Usage:** "The hit rate jumped once we doubled the cache size."
**Related:** eviction policy, hit ratio, working set, cache churn (thrashing)
**Plain:** How much room the fast temporary storage has. A cache keeps copies close by to avoid slow lookups.
**Simple:** A small desk holds only a few files, so you keep walking to the cabinet. A bigger desk saves trips.

### stale data (staleness)
**Meaning:** Data in a cache, replica or copy that no longer matches the source because the source changed afterwards. Applications decide how much staleness is acceptable and limit it with expiry times, invalidation or reading from the primary.
**Usage:** "A few seconds of stale data is fine on the product list, not on the account balance."
**Related:** cache invalidation, TTL, replication lag, eventual consistency
**Plain:** An out-of-date copy: the original has changed, but you are still being shown the old version.
**Simple:** A printed bus timetable at the stop after the times have changed.

### cache busting (versioned key)
**Meaning:** Changing a cache key, for example by adding a version number, so the application stops reading old entries and builds new ones. The old entries aren't deleted directly and leave through expiry or eviction.
**Usage:** "Bump the key version to v3 instead of trying to delete millions of entries."
**Related:** cache invalidation, namespacing (key prefix), cache schema change (incompatible cached object), TTL
**Plain:** Giving stored copies a new name, so outdated ones are simply never asked for again.
**Simple:** A restaurant prints "Menu 2" and hands out only that one. The old menus can be recycled whenever.

### namespacing (key prefix)
**Meaning:** Starting cache keys with a structured prefix, such as application, tenant, type and version. It avoids collisions between services sharing one store and makes it clear who owns which entries.
**Usage:** "Prefix the keys with the tenant ID, or two customers could read each other's settings."
**Related:** cache busting (versioned key), multitenancy, hash slot (CROSSSLOT error, hash tag), key-value store
**Plain:** Labeling stored items by who they belong to, so different programs or customers don't mix up their entries.
**Simple:** Name stickers on lunch boxes in a shared fridge, so nobody grabs someone else's soup.

### tag-based invalidation (cache tags)
**Meaning:** Attaching labels to cache entries so that all entries sharing a label can be cleared together, for example everything built from one product. It needs support from the cache library or extra bookkeeping of which keys carry each tag.
**Usage:** "Tag every page fragment with the product ID and purge the tag when the price changes."
**Related:** cache invalidation, event-based invalidation, namespacing (key prefix), fragment caching
**Plain:** Stored copies get labels, so you can throw out all copies about one thing in one step.
**Simple:** Put a red dot on every flyer mentioning the old price, then collect all red-dotted flyers at once.

### event-based invalidation
**Meaning:** Removing or refreshing cache entries when a change event arrives, such as a message from the application or a change data capture stream. It reacts faster than waiting for expiry, but events can be delayed or lost, so a TTL usually remains as a backstop.
**Usage:** "The user service publishes a profile updated event and we drop the key when we receive it."
**Related:** cache invalidation, change data capture (CDC), TTL, message queue
**Plain:** The cache is told when something changes, and throws away its old copy right then.
**Simple:** The office texts you that the meeting room changed, so you cross out your old note immediately.

### delete vs update on write
**Meaning:** The choice after changing data between removing the cached entry and writing the new value into it. Deleting is simpler and lets the next read rebuild it, while updating avoids a miss but concurrent writers can leave an older value behind.
**Usage:** "Just delete the key after the commit, updating it from two workers can go out of order."
**Related:** cache invalidation, write-through, race condition, delayed double delete
**Plain:** When the real data changes, you can either throw the old copy away or try to correct it. Throwing it away is usually safer.
**Simple:** Rather than correcting a sticky note by hand, bin it and write a fresh one the next time someone asks.

### delayed double delete
**Meaning:** Deleting a cache entry when data is written and again a short while later, to remove a stale value that a concurrent read may have put back in between. It narrows the race window without guaranteeing consistency.
**Usage:** "We delete the key, commit, then delete it again after a second in case a slow reader refilled it."
**Related:** cache invalidation, race condition, delete vs update on write, replication lag
**Plain:** Throwing away an old copy twice, the second time a moment later, in case someone brought the old version back.
**Simple:** You wipe the whiteboard, then check again shortly after in case a latecomer wrote yesterday's number back.

### refresh-ahead (background refresh)
**Meaning:** Reloading popular cache entries in the background shortly before they expire, so readers keep getting a hit and don't wait for the source. It wastes work if entries are refreshed that nobody reads again.
**Usage:** "Refresh-ahead keeps the homepage data warm, users never pay for the rebuild."
**Related:** TTL, cache stampede, cache warming, stale-while-revalidate
**Plain:** Fetching a new copy of much-used data before the old one runs out, so nobody has to wait.
**Simple:** Brewing a new pot of coffee while there is still a cup left in the old one.

### cache avalanche
**Meaning:** A sudden flood of requests to the database because many cache entries expire at the same moment or the cache itself fails. Adding random variation to expiry times, keeping the cache redundant and limiting load on the source reduce the risk.
**Usage:** "Everything was loaded at midnight with the same TTL, and an hour later we got a cache avalanche."
**Related:** cache stampede, TTL, jitter, circuit breaker
**Plain:** Lots of stored copies disappear at once, and the slower database is suddenly hit by everyone together.
**Simple:** If every shop in town closes its doors together, all shoppers crowd into the one that's still open.

### cache pollution
**Meaning:** Filling a cache with entries that are rarely read again, which pushes out useful ones and lowers the hit ratio. A one-off scan over a large table or caching every search variation are typical causes.
**Usage:** "The nightly export walks every record and pollutes the cache, let it bypass caching."
**Related:** eviction policy, cache bypass (force refresh), ARC and W-TinyLFU (admission policy), hit ratio
**Plain:** Precious fast storage gets clogged with things nobody will ask for again.
**Simple:** Filling your small bookshelf with leaflets you'll never reread, so your favorite books end up in the basement.

### cache churn (thrashing)
**Meaning:** Entries being evicted and reloaded so quickly that they are seldom reused. It happens when the actively used data is much larger than the cache, and the system spends effort on filling it with little benefit.
**Usage:** "Evictions per second are as high as writes, the cache is just churning."
**Related:** cache size (cache capacity), working set, eviction policy, hit ratio
**Plain:** The temporary storage is so small that things get thrown out before they can be used a second time.
**Simple:** Juggling work for five projects on a desk with room for one, you spend the day swapping papers.

### local cache vs shared cache (near cache)
**Meaning:** A local cache lives in one application process and is very fast, but every instance has its own, possibly different copy. A shared cache is a network service all instances see. A near cache is a local layer in front of a shared one.
**Usage:** "Each pod has its own local cache, so users see different values depending on which one answers."
**Related:** second-level cache, stale data (staleness), Caffeine and Ehcache, cache invalidation
**Plain:** Each program copy can keep its own notes, or all can use one common notice board. Own notes are quicker but may disagree.
**Simple:** A shopping list in your own pocket is handy, but the one on the family fridge is what everyone sees.

### memoization
**Meaning:** Storing the result of a function for given inputs and returning it on the next identical call. In data access it avoids repeating the same lookup within a request, but it is only safe while the underlying data is allowed to stay unchanged.
**Usage:** "Memoize the permission lookup for the request, we query it twelve times per page."
**Related:** request-scoped cache, cache invalidation, identity map (persistence context), function
**Plain:** Remembering an answer you already worked out, so the same question isn't computed or looked up again.
**Simple:** You ask for the Wi-Fi password once and keep it in mind instead of asking before every message.

### ARC and W-TinyLFU (admission policy)
**Meaning:** Two cache algorithms that balance recently and frequently used items. ARC adapts the share given to each as the workload changes. W-TinyLFU uses compact frequency estimates to decide whether a newcomer deserves to replace an existing entry.
**Usage:** "Caffeine uses W-TinyLFU, so a one-time scan doesn't flush our hot keys."
**Related:** eviction policy, LRU, LFU, cache pollution
**Plain:** Smart rules for deciding what is worth keeping in limited fast storage, looking at both how recently and how often it was used.
**Simple:** A club with limited seats lets a newcomer take a place only if they seem likely to visit more than the member leaving.

### OOM command not allowed
**Meaning:** The Redis error returned for commands that would use more memory once the maxmemory limit is reached and nothing can be evicted, typically under the noeviction policy. Fixes include freeing data, setting expiry times, changing the policy or adding memory.
**Usage:** "All writes return OOM command not allowed, the queue stopped draining and Redis is full."
**Related:** maxmemory policy, eviction policy, cache size (cache capacity), Redis expiry (EXPIRE, SETEX)
**Plain:** Redis has no room left and refuses to store more. OOM means out of memory.
**Simple:** A full parking garage with a closed barrier: cars can leave, but no new ones get in.

### Redis expiry (EXPIRE, SETEX)
**Meaning:** Giving a Redis key a lifetime after which it no longer exists, with EXPIRE on an existing key or SET with EX, and the older SETEX, when writing. Overwriting a key with a plain SET removes its expiry.
**Usage:** "Someone rewrote the key with a plain SET, so now it never expires."
**Related:** TTL, lazy expiration (active expiration), eviction policy, session store
**Plain:** You tell the store to forget an item automatically after a set time.
**Simple:** A parking ticket valid for two hours. After that it counts for nothing, without anyone tearing it up.

### lazy expiration (active expiration)
**Meaning:** The two ways a store such as Redis removes expired keys. Lazy expiration deletes a key when someone tries to access it, and active expiration periodically samples keys with a lifetime and removes expired ones, so memory isn't freed exactly on time.
**Usage:** "Memory stays high because many dead keys haven't been sampled or touched yet."
**Related:** TTL, Redis expiry (EXPIRE, SETEX), eviction policy, memory usage
**Plain:** Old entries are cleared either when someone asks for them or by occasional spot checks, not the very second they run out.
**Simple:** You notice expired yogurt when you reach for it, or during a quick random look through the fridge.

### SETNX (set if not exists)
**Meaning:** A Redis operation that writes a key only if it doesn't exist yet, atomically, so only the first caller succeeds. It is used for simple locks, today usually as SET with the NX and expiry options so a crashed holder can't keep the lock forever.
**Usage:** "Use SET NX with a timeout, plain SETNX leaves a stuck lock if the worker dies."
**Related:** distributed lock, fencing token, Redis expiry (EXPIRE, SETEX), atomicity
**Plain:** "Write this only if nobody has written it yet." The first program to do so wins.
**Simple:** The first person to write their name on the empty sign-up slot gets it. Everyone else sees it's taken.

### fencing token
**Meaning:** A number that increases each time a lock is granted and is sent with every write. The storage system rejects writes carrying an older number, so a paused client whose lock expired can't overwrite the newer holder's work.
**Usage:** "A lock with a TTL isn't enough here, we need a fencing token checked on write."
**Related:** distributed lock, SETNX (set if not exists), race condition, optimistic locking
**Plain:** Each new lock holder gets a higher ticket number, and anyone showing an old number is turned away.
**Simple:** A hotel recodes the door for each new guest, so yesterday's key card no longer opens the room.

### Redis transactions (MULTI, EXEC, WATCH)
**Meaning:** MULTI queues commands and EXEC runs them together without other clients in between. There is no rollback if one command fails while running. WATCH cancels the EXEC if a watched key changed, giving optimistic locking.
**Usage:** "WATCH the counter, and if EXEC returns nil, read again and retry."
**Related:** atomicity, optimistic locking, Lua scripting, Redis single-threaded model
**Plain:** Several commands are lined up and run in one go, but a mistake in one doesn't undo the others.
**Simple:** You hand over a stack of letters to be mailed together. If one has a bad address, the others still go.

### Redis single-threaded model
**Meaning:** Redis executes commands one at a time on a main thread, even though newer versions can use extra threads for network and background work. Each command is therefore atomic, and one slow command such as KEYS on a large dataset delays everyone.
**Usage:** "Never run KEYS in production, Redis is single-threaded and everything waits."
**Related:** Redis slow log, atomicity, SCAN, latency
**Plain:** Redis handles one request after another. A long request makes all the others queue behind it.
**Simple:** One cashier serves a single line very fast, until someone arrives with three full carts.

### Redis slow log
**Meaning:** An in-memory list of commands whose execution time exceeded a configured threshold, read with SLOWLOG GET. It measures only execution on the server, not network time or waiting in the queue.
**Usage:** "The slow log shows a huge HGETALL running every minute."
**Related:** Redis single-threaded model, latency, slow query log, monitoring
**Plain:** A list where Redis notes which requests took too long to carry out.
**Simple:** A referee writing down only the laps that took longer than the limit, not the walk to the starting line.

### hash slot (CROSSSLOT error, hash tag)
**Meaning:** Redis Cluster maps each key to one of 16384 hash slots spread across nodes. Multi-key commands fail with a CROSSSLOT error when keys fall into different slots, and a hash tag in braces makes related keys hash to the same one.
**Usage:** "Put the user ID in braces so both keys land in the same slot."
**Related:** Redis Cluster, sharding, hash function, Redis transactions (MULTI, EXEC, WATCH)
**Plain:** Data is divided into numbered compartments on different servers. Items used together must be in the same compartment.
**Simple:** Mail sorted by postcode into different vans. One courier can combine two parcels only if both are in the same van.

### append-only file rewrite (AOF rewrite)
**Meaning:** Redis's compaction of its append-only file, which logs write commands for persistence. It writes a new, shorter file that reproduces the current data, running in the background either on request with BGREWRITEAOF or automatically as the file grows.
**Usage:** "Latency spikes line up with the AOF rewrite, check disk I/O and memory."
**Related:** persistence, snapshot, fork, write-ahead log (WAL)
**Plain:** Redis keeps a diary of every change. Now and then it rewrites the diary to just what is needed for the current state.
**Simple:** Replacing a page of "add milk, remove milk, add bread" with a clean shopping list that only says bread.

### session store
**Meaning:** A shared place, often Redis or a database table, that keeps the state of logged-in users under a session ID so any application server can handle their requests. Entries expire after inactivity, and losing the store usually logs people out.
**Usage:** "Move sessions out of server memory into the session store so we can add a second instance."
**Related:** TTL, key-value store, sticky session, Redis expiry (EXPIRE, SETEX)
**Plain:** The place where a website remembers who is logged in, shared by all its servers.
**Simple:** A wristband at a festival points to your entry record, which every gate can check.

### rate limiting
**Meaning:** Counting requests per user or key in a fast shared store and rejecting or delaying those over a limit. Atomic increments with expiry, or a small script, keep the count correct across many application servers, which protects the database behind.
**Usage:** "Keep the rate limit counters in Redis so all instances share one count."
**Related:** Redis expiry (EXPIRE, SETEX), token bucket, atomicity, throttling
**Plain:** Limiting how often someone may ask for something in a given time, with all servers sharing the tally.
**Simple:** A single doorkeeper's clicker counts entries from every door and stops at one hundred per hour.

### serialization cost (cached object format)
**Meaning:** The processor time and space spent converting objects into bytes for a cache and back. The chosen format, such as JSON or a binary one, also affects whether other languages and newer code versions can read the entries.
**Usage:** "We cache the whole object graph and spend more time deserializing than we'd spend querying."
**Related:** serialization, cache schema change (incompatible cached object), compression, JSON
**Plain:** Data must be packed before it is stored in the cache and unpacked afterwards, and that takes work.
**Simple:** Flat-packing a table to store it and reassembling it each time you want to eat can outweigh the saved space.

### cache schema change (incompatible cached object)
**Meaning:** A deployment changes the shape of cached objects, so new code reads entries written by old code and fails or misinterprets them. Versioned keys, tolerant formats or treating decode errors as misses prevent this, including while old and new versions run together.
**Usage:** "Errors started right after the deploy because old cached users don't have the new field."
**Related:** cache busting (versioned key), serialization cost (cached object format), backward compatibility, rolling deployment
**Plain:** An update changes how data is laid out, but older copies in temporary storage still have the old layout.
**Simple:** The office switches to a new form, yet old filled-in forms still sit in the tray and lack a box.

### write coalescing
**Meaning:** Collecting several updates to the same item for a short time and saving only the combined result once. It reduces write load for things like view counters, at the risk of losing buffered changes if the process crashes.
**Usage:** "Coalesce the view counts and flush them every few seconds instead of updating the row on each hit."
**Related:** write-behind, batch insert, hot row, durability
**Plain:** Instead of saving every tiny change right away, the program gathers them and saves the total once.
**Simple:** A bartender notes each drink on a pad and enters the evening's total into the till once.

### cache bypass (force refresh)
**Meaning:** Deliberately skipping the cache and reading from the source, often also storing the fresh value afterwards. It is used after a user's own changes, for debugging or for operations that must not act on old data.
**Usage:** "Add a force refresh flag so support can see what's really in the database."
**Related:** stale data (staleness), cache invalidation, cache-aside, read-your-writes consistency
**Plain:** Asking for the original on purpose instead of the saved copy, to be sure it is current.
**Simple:** Phoning the shop to ask if it's open rather than trusting the hours you wrote down last year.

### cache-control header (HTTP caching)
**Meaning:** An HTTP response header telling browsers and intermediate caches whether and how long they may store a response, with directives such as max-age, private and no-store. It controls copies of query results once they have left your servers.
**Usage:** "The account endpoint needs private, no-store, otherwise a proxy might keep someone's data."
**Related:** HTTP caching, TTL, Varnish and nginx caching (reverse proxy cache), ETag
**Plain:** A note a website attaches to its answers saying how long they may be kept and reused. HTTP is the web's request protocol.
**Simple:** A label on food: "keep for one day", "only for the person who ordered it" or "do not store".

### Varnish and nginx caching (reverse proxy cache)
**Meaning:** Servers placed in front of an application that store whole HTTP responses and serve repeats without calling the application or database. Varnish is a dedicated HTTP cache, and nginx has caching as one of its proxy features.
**Usage:** "The product pages come from Varnish now, database load dropped to almost nothing."
**Related:** reverse proxy, cache-control header (HTTP caching), cache invalidation, content delivery network (CDN)
**Plain:** A helper server at the front keeps finished web pages and hands them out again without asking the main program.
**Simple:** A stack of printed handouts at the door, so the speaker doesn't repeat the agenda to every arrival.

### ElastiCache and MemoryDB (managed Redis)
**Meaning:** AWS managed in-memory services that are compatible with Redis OSS and Valkey. ElastiCache is mainly used as a cache, also offers Memcached and has optional durability for newer Valkey clusters. MemoryDB always keeps writes in a durable log across zones, so it can serve as a primary database.
**Usage:** "ElastiCache is fine for the cache layer, but turn on durability or use MemoryDB where losing writes isn't acceptable."
**Related:** managed database (DBaaS), Redis, Memcached, durability
**Plain:** Rented fast data stores in Amazon's cloud, which Amazon runs for you. AWS means Amazon Web Services.
**Simple:** One is a whiteboard for quick notes, the other a whiteboard that also photographs every change so nothing gets lost.

### Dragonfly and KeyDB
**Meaning:** In-memory data stores that work with Redis clients and use multiple threads to get more throughput from one machine. KeyDB is a fork of Redis, while Dragonfly was written from scratch, and command support and behavior can differ from Redis.
**Usage:** "Test our Lua scripts on Dragonfly before assuming it's a drop-in swap."
**Related:** Redis, Redis single-threaded model, throughput, key-value store
**Plain:** Alternatives to Redis that use several processor cores at once and speak the same language to programs.
**Simple:** The same shop counter and the same way of ordering, but with several cashiers working behind it.

### Hazelcast and Ignite (in-memory data grid)
**Meaning:** Platforms that spread data across the memory of a cluster of machines and can run computation next to it. Apache Ignite and Hazelcast offer distributed maps, caching and queries, and can be embedded in Java applications or run as separate servers.
**Usage:** "The pricing engine runs its calculations on the Hazelcast nodes where the data lives."
**Related:** distributed cache, sharding, data locality, replication
**Plain:** Many computers pool their memory into one large fast store and can work on the data where it sits.
**Simple:** Each colleague keeps some of the files at their own desk and processes them there instead of passing them around.

### Caffeine and Ehcache
**Meaning:** Popular Java libraries for caching inside the application process. Caffeine is a fast in-memory cache with size, time and refresh policies. Ehcache can also keep entries off the Java heap or on disk and is often used as a Hibernate cache.
**Usage:** "A small Caffeine cache in front of the config lookup is enough, no need for Redis."
**Related:** local cache vs shared cache (near cache), eviction policy, ARC and W-TinyLFU (admission policy), Spring Data JPA
**Plain:** Ready-made building blocks that let a Java program keep often used data in its own memory.
**Simple:** Keeping the salt next to the stove instead of fetching it from the cellar every time.
