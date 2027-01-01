# Delivery Optimisation

### CDN (content delivery network, video)
**Meaning:** A distributed cache network serving segments from edges near viewers to cut latency and origin load.
**Usage:** "The CDN absorbs premiere spikes that would flatten a single origin."
**Related:** edge cache, origin, PoP
**Plain:** A network of storage servers spread across many places keeps copies of video pieces near viewers. Viewers get pieces from a nearby copy, so videos start faster and the main server handles far fewer requests.
**Simple:** Millions open a new show at once. Each person gets the video from a nearby copy instead of everyone crowding one faraway computer.

### PoP (point of presence)
**Meaning:** One CDN cache location serving a geographic region.
**Usage:** "Each PoP caches popular segments independently."
**Related:** CDN, edge cache
**Plain:** One location in a delivery network where copies of content are stored to serve viewers in a particular region.
**Simple:** Viewers in Paris get the show from a storage spot in Paris, while viewers in Tokyo use one in Tokyo.

### edge cache
**Meaning:** Cached segments/copy of content stored at CDN locations closest to viewers.
**Usage:** "Edge cache hit ratio is the first delivery health number."
**Related:** CDN, cache hit ratio, origin shield
**Plain:** Copies of video pieces kept at the delivery locations closest to viewers, so most requests are answered nearby instead of from the original server.
**Simple:** Your neighbor already watched an episode, so a nearby store keeps a copy and hands it to you instantly.

### origin shield
**Meaning:** A mid-tier cache layer consolidating edge misses so the origin sees far fewer requests.
**Usage:** "Origin shield saved the origin during the finale spike."
**Related:** edge cache, midgress, CDN tier
**Plain:** A middle storage layer sits between the nearby delivery locations and the main server. When nearby locations lack a piece, they ask this layer first, so the main server gets far fewer requests.
**Simple:** Ten local shops run out of milk. Instead of all calling the farm, they ask one regional warehouse, which calls the farm once.

### midgress / CDN tiering
**Meaning:** Hierarchical caching between edges and origin, each tier absorbing more duplication.
**Usage:** "CDN tiering turns millions of edge misses into thousands of origin pulls."
**Related:** origin shield, pull
**Plain:** Copies are stored in several layers between viewers and the main server. Each layer answers repeated requests the layer below it couldn't, so fewer and fewer requests reach the main server.
**Simple:** Questions go to a classmate, then the teacher, then the principal. Each step answers most questions, so the principal hears very few.

### cache hit ratio (CHR)
**Meaning:** Fraction of requests served from cache without contacting upstream/origin.
**Usage:** "Cache hit ratio below ninety percent on VOD means warming failed."
**Related:** edge cache, origin load
**Plain:** The share of requests answered from a stored copy without asking the server further up the chain. A higher share means less work for that server.
**Simple:** Out of ten snack requests, eight are served from the kitchen shelf and only two need a trip to the store.

### cache miss / cache fill (pull)
**Meaning:** A request not in cache causing the edge to fetch from upstream (a fill/pull).
**Usage:** "Every cache miss is one origin pull; origin shields batch them."
**Related:** cache hit ratio, pull packaging
**Plain:** When a requested piece isn't stored at the nearby location, that location fetches it from the server further up and usually keeps a copy for next time.
**Simple:** You ask the corner shop for a cereal they don't stock. They order it from the warehouse, hand it over, and keep some on the shelf.

### cache eviction / TTL
**Meaning:** Removal of cached objects by age (TTL), size pressure, or policy.
**Usage:** "TTL on live playlists must be seconds; on VOD segments, months."
**Related:** edge cache, manifest caching
**Plain:** Stored copies get removed when they reach their allowed age (the time to live), when storage space runs short, or because of other rules.
**Simple:** A fridge note says milk stays one week. After a week it's thrown out, and the next request brings a fresh carton.

### cache key (segment URL design)
**Meaning:** The identifier determining cached object identity, usually the segment URL path.
**Usage:** "A query string in the cache key shatters your hit ratio."
**Related:** segment URL, tokenised URLs
**Plain:** The name a cache uses to decide whether two requests want the same stored item, usually the video piece's web address path. Different keys mean separately stored copies.
**Simple:** A library shelves books by title. If two requests spell the same title differently, the library keeps two copies instead of sharing one.

### cache warming / pre-warming
**Meaning:** Proactively fetching popular content into edges before demand peaks.
**Usage:** "Cache warming before a premiere is cheaper than origin collapse."
**Related:** edge cache, JIT packaging
**Plain:** Popular content is loaded into nearby delivery locations ahead of time, before a crowd arrives and asks for it.
**Simple:** Before the big premiere, every local theater gets the movie delivered the night before instead of waiting for the first ticket.

### just-in-time (JIT) delivery / packaging at edge
**Meaning:** Generating or packaging segments on first edge request and caching the result.
**Usage:** "JIT delivery keeps cold catalogue edges cheap."
**Related:** JIT packaging, edge cache
**Plain:** A nearby delivery location creates or prepares a video piece the first time someone asks for it, then keeps a copy for later viewers.
**Simple:** A bakery bakes a rare cake only when someone orders it, then keeps extra slices in the case for the next customer.

### segment prefetching (player)
**Meaning:** Player downloading upcoming segments/renditions ahead of the playhead.
**Usage:** "Segment prefetching is buffer building by another name."
**Related:** playback buffer, ABR heuristics
**Plain:** The video player downloads the next pieces of the video before the viewer reaches them, so they're ready when needed.
**Simple:** While you watch minute five, the app quietly downloads minutes six and seven so the show keeps playing smoothly.

### startup latency (delivery view)
**Meaning:** Time to first frame, dominated by DNS/TLS, manifest fetches and first segment size.
**Usage:** "Startup latency fell when we slimmed the first segment."
**Related:** TTFF, QoE, manifest
**Plain:** The wait before the first picture appears, mostly caused by looking up and securely connecting to the server, fetching the list of video pieces, and downloading the first piece.
**Simple:** You tap play and stare at a spinning circle while the app finds the server, grabs the episode list, and loads the opening seconds.

### connection reuse / keep-alive (delivery)
**Meaning:** Reusing HTTP connections to avoid repeated DNS/TLS handshakes per segment.
**Usage:** "Connection reuse matters more than raw throughput at start-up."
**Related:** HTTP/2, HTTP/3, TTFF
**Plain:** The player keeps the same web connection open for many video pieces instead of setting up a new one each time, which skips repeated lookup and security setup steps.
**Simple:** Instead of hanging up and redialing for each question, you stay on one phone call and ask everything.

### TLS handshake cost (streaming start-up)
**Meaning:** Certificate and key-exchange round trips adding fixed latency before media flows.
**Usage:** "TLS session resumption shaved hundreds of milliseconds off start-up."
**Related:** start-up latency, HTTP/3 0-RTT
**Plain:** Before video can flow, the player and server swap certificates and secret keys over several back-and-forth trips. These trips add a fixed delay at the start.
**Simple:** Before chatting, two people show ID cards and agree on a secret code word, which takes a few moments every time.

### 0-RTT / QUIC benefits for streaming
**Meaning:** HTTP/3 QUIC features resuming connections and recovering loss without head-of-line blocking.
**Usage:** "QUIC 0-RTT helps mobile start-up on flaky links."
**Related:** HTTP/3, TLS
**Plain:** A newer web connection method can resume a past connection without the usual setup trips and keeps other data flowing when one piece is lost, instead of everything waiting behind it.
**Simple:** One dropped package doesn't stop the whole delivery truck; the other boxes keep arriving while the lost one is resent.

### rebuffering (stalling)
**Meaning:** Playback pausing because the buffer drained faster than segments arrived.
**Usage:** "Rebuffering ratio is the QoE metric viewers forgive least."
**Related:** playback buffer, QoE, stall
**Plain:** Playback pauses because the saved-ahead video ran out faster than new pieces arrived.
**Simple:** The show freezes with a spinning circle because the app played everything it had saved and the next part hasn't arrived yet.

### stall (player stall event)
**Meaning:** A moment where playback has no frames to show despite intending to play.
**Usage:** "Log every stall with buffer level; aggregates hide causes."
**Related:** rebuffering, buffer health
**Plain:** A moment when the player wants to keep playing but has no frames to show.
**Simple:** Mid-match, the stream freezes on one frame while the player waits for more video to show.

### buffer health (seconds buffered)
**Meaning:** How far ahead of the playhead media is buffered, signaling stall risk.
**Usage:** "Buffer health under four seconds is the ABR panic zone."
**Related:** playback buffer, ABR heuristics
**Plain:** How many seconds of video the player has saved ahead of what's currently showing. Less saved video means a higher chance that playback will pause.
**Simple:** Your phone has thirty seconds of the show saved ahead. If that drops to two seconds, a freeze is close.

### buffer-based ABR
**Meaning:** Adaptation choosing bitrate primarily from buffer occupancy rather than throughput estimates.
**Usage:** "Buffer-based ABR is steadier than throughput-chasing players."
**Related:** ABR heuristics, BBA, throughput-based ABR
**Plain:** The player picks video quality mainly from how much video it has saved ahead, rather than from guesses about the current download speed.
**Simple:** With lots of video saved, the app shows the sharp version. When the saved amount shrinks, it switches to a lighter version.

### BBA (buffer-based adaptation) concepts
**Meaning:** The classic approach mapping buffer fill levels directly to rendition selection.
**Usage:** "BBA's reservoir and cushion ideas still shape modern players."
**Related:** buffer-based ABR, reservoir
**Plain:** A classic method where each amount of video saved ahead maps directly to one quality version. More saved video means higher quality; less means lower.
**Simple:** A phone with lots of video saved ahead shows a sharp picture. As the saved video runs low, the picture turns blurrier.

### reservoir / cushion (buffer ABR terms)
**Meaning:** Buffer zones: reservoir keeps a safe minimum, cushion allows upgrades above it.
**Usage:** "The cushion is where quality steps up; below reservoir you step down fast."
**Related:** BBA, buffer health
**Plain:** Two zones of video saved ahead: below the reservoir (a safe minimum) the player quickly drops quality. In the cushion above it, the player may raise quality.
**Simple:** Your phone has a little video saved ahead. Near empty, the picture turns blurry fast. With plenty saved, it sharpens.

### throughput-based ABR
**Meaning:** Adaptation estimating segment download throughput and picking a rendition below it.
**Usage:** "Throughput-based ABR oscillates on variable mobile links."
**Related:** ABR heuristics, throughput estimation
**Plain:** The player measures how fast recent video pieces downloaded and picks a quality version that needs less speed than that.
**Simple:** The last pieces downloaded quickly, so the app picks a sharper version that still fits within that speed.

### ABR heuristics (generic)
**Meaning:** The rules balancing throughput estimates, buffer health, quality preference and switch penalties.
**Usage:** "ABR heuristics decide quality; tune them on real device fleets."
**Related:** buffer-based ABR, throughput estimation
**Plain:** The general rules a player follows to pick video quality, weighing download speed guesses, saved-ahead video, preference for sharper pictures, and the cost of switching too often.
**Simple:** The app checks how fast pieces arrive and how much is saved, then decides whether to show the sharp or blurry version.

### switch penalty / oscillation damping
**Meaning:** Penalties or hysteresis discouraging frequent up/down rendition switches that annoy viewers.
**Usage:** "Oscillation damping cost us a rung of average quality and saved complaints."
**Related:** ABR heuristics, rendition switching
**Plain:** Extra rules make the player resist switching quality up and down repeatedly, because constant changes annoy viewers.
**Simple:** Instead of the picture flipping sharp, blurry, sharp every few seconds, the app waits a while before changing again.

### rendition switching (upswitch/downswitch)
**Meaning:** Changing the served rendition mid-playback when conditions or heuristics dictate.
**Usage:** "Downswitch fast, upswitch slow is the golden ABR rule."
**Related:** ABR heuristics, segment alignment
**Plain:** During playback, the player changes to a higher or lower quality version when conditions or its rules call for it.
**Simple:** Your signal weakens and the show turns slightly blurry; when the signal improves, it sharpens again.

### downswitch (early / fast downswitch)
**Meaning:** Prompt drop to a lower rendition when buffer or throughput predicts a stall.
**Usage:** "Fast downswitch saved the buffer during the train-tunnel drop."
**Related:** rendition switching, buffer health
**Plain:** The player quickly drops to a lower quality version when the saved-ahead video or download speed suggests playback is about to pause.
**Simple:** Entering a tunnel, the video turns blurry right away instead of freezing, because the app switched early.

### upswitch (gradual quality recovery)
**Meaning:** Cautious climb back to higher renditions after conditions recover.
**Usage:** "Gradual upswitch avoids the yo-yo users notice immediately."
**Related:** rendition switching, switch penalty
**Plain:** After conditions improve, the player climbs back to higher quality versions carefully, one step at a time.
**Simple:** After a weak signal, the picture sharpens a little, then a bit more, instead of jumping straight to the best quality.

### quality of experience (QoE)
**Meaning:** Viewer-perceived quality combining start-up, stalls, resolution, switches and audio.
**Usage:** "Optimise QoE, not average bitrate; viewers feel stalls first."
**Related:** rebuffering, TTFF, VMAF
**Plain:** How good streaming feels to viewers, combining start time, pauses, picture sharpness, quality changes and audio.
**Simple:** Two apps show the same movie; one starts fast and never freezes, so viewers say it feels better.

### QoE metrics (operational set)
**Meaning:** The measured fleet indicators: startup time, rebuffer ratio, average bitrate, switch rate, failure rate.
**Usage:** "QoE metrics dashboards beat anecdotes in every tuning debate."
**Related:** QoE, telemetry
**Plain:** The set of measurements tracked across all viewers: start time, share of time spent paused, average quality, how often quality switches, and how often playback fails.
**Simple:** A dashboard shows how long shows take to start, how often they freeze, and how often they fail, across all viewers.

### rebuffer ratio (rebuffering ratio)
**Meaning:** Stalled time divided by total playback time, a headline QoE KPI.
**Usage:** "Rebuffer ratio above one percent is prime-time complaints territory."
**Related:** rebuffering, QoE
**Plain:** Time spent paused waiting for video, divided by total watching time. A lower value means fewer interruptions.
**Simple:** You watched for an hour and spent one minute frozen; that frozen minute out of sixty is the score.

### startup failure rate
**Meaning:** Share of sessions failing to reach first frame despite attempts.
**Usage:** "Startup failure rate spiked on one device family; isolate by platform."
**Related:** TTFF, error codes
**Plain:** The share of viewing attempts that never manage to show the first picture.
**Simple:** Out of every hundred people pressing play, three just see an error and never see the video start.

### playback failure rate
**Meaning:** Share of sessions ending in errors (network, DRM, decode) before completion.
**Usage:** "Playback failure rate by error code is the triage queue."
**Related:** QoE metrics, DRM errors
**Plain:** The share of viewing sessions that end in an error, such as network, copy protection or video reading problems, before the viewer finishes.
**Simple:** Halfway through a movie, some viewers get an error screen and can't continue; the app counts how often that happens.

### average bitrate (delivered)
**Meaning:** Mean delivered rendition bitrate across sessions, a cost and quality proxy.
**Usage:** "Average bitrate fell after ladder pruning; QoE held steady."
**Related:** encoding ladder, QoE
**Plain:** The average data rate of the quality versions actually sent across viewing sessions. It roughly reflects both delivery cost and picture quality.
**Simple:** If most viewers watch the medium-sharp version, the average lands in the middle, showing roughly what it costs and looks like.

### delivered resolution mix
**Meaning:** Percentage of viewing minutes at each resolution, showing ladder effectiveness.
**Usage:** "Delivered resolution mix reveals dead rungs nobody watches."
**Related:** encoding ladder, rendition pruning
**Plain:** The share of viewing time spent at each picture size, showing which quality options in the offered set actually get used.
**Simple:** A report shows most people watch in HD, few in 4K, and almost nobody in the tiniest size.

### ladder pruning (rendition pruning)
**Meaning:** Removing rungs shown to be unused or on the convex-hull interior.
**Usage:** "Ladder pruning cut storage by a fifth with zero QoE change."
**Related:** convex hull, encoding ladder
**Plain:** Removing quality options from the offered set that viewers rarely use or that give no real benefit over neighboring options.
**Simple:** A café drops the medium cup because nearly everyone orders small or large, and nobody misses it.

### per-device ladder / device capability matrix
**Meaning:** Renditions conditioned on each device class's decode, DRM and display capabilities.
**Usage:** "The device capability matrix stops us shipping 4K AV1 to 2016 TVs."
**Related:** decoder capability, profile
**Plain:** Different sets of quality versions are offered to each type of device, based on what it can decode, which copy protection it supports, and what its screen can show.
**Simple:** An old TV only gets versions it can play, while a new phone gets extra sharp ones too.

### device fingerprinting for delivery (capability detection)
**Meaning:** Probing player/device support (codecs, DRM, HDR, MSE) to build the right manifest.
**Usage:** "Device fingerprinting for delivery must run before the master playlist."
**Related:** capability matrix, manifest personalisation
**Plain:** The service checks what a player and device support, such as video formats, copy protection, bright-color screens and browser playback, so it can build the right list of versions.
**Simple:** Before serving the show, the app asks your phone which video types it can play, then only offers those.

### manifest personalisation (per-session manifests)
**Meaning:** Generating a manifest tailored to a device/session's codecs, DRM and entitlements.
**Usage:** "Manifest personalisation hides rungs the device cannot play."
**Related:** device fingerprinting, master playlist
**Plain:** For each device or viewing session, the service builds a custom list of available video versions matching its supported formats, copy protection and what the viewer may watch.
**Simple:** Your old laptop sees only versions it can play, while your friend's new TV sees an extra sharp option.

### session-based URL / tokenised segment URLs
**Meaning:** Signed, expiring segment URLs controlling access per viewer/session.
**Usage:** "Tokenised segment URLs stop casual hotlinking of the catalogue."
**Related:** cache key, signed cookies/URLs
**Plain:** Web addresses for video pieces carry a signature and expiry time tied to one viewer or session, which controls who can fetch them.
**Simple:** Your movie ticket has your seat and today's date, so it won't work for someone else tomorrow.

### signed cookies (CDN authorisation)
**Meaning:** Cookie-based CDN access tokens validated at the edge per session.
**Usage:** "Signed cookies authorise HLS segments without rewriting every URL."
**Related:** tokenised URLs, CDN auth
**Plain:** A cookie (a small saved note in the browser) carries a signed pass that the nearby delivery server checks for each session before handing out video.
**Simple:** A wristband at a festival lets you enter every stage without showing a new ticket at each one.

### geo-IP routing (delivery)
**Meaning:** Directing viewers to regional origins/CDNs and enforcing territory catalogues by IP location.
**Usage:** "Geo-IP routing mistakes put oceans between viewers and bits."
**Related:** PoP, territory rights
**Plain:** Viewers are sent to regional servers based on the location their internet address suggests, which also decides which shows they're allowed to see in that territory.
**Simple:** A viewer in Spain gets the Spanish server and the Spanish catalog, while a viewer in Canada sees different shows.

### anycast delivery
**Meaning:** Routing users to the nearest CDN edge via shared-IP anycast announcements.
**Usage:** "Anycast makes the nearest PoP the default path."
**Related:** PoP, geo-IP routing
**Plain:** Many delivery locations share one internet address, and network routing sends each user to the nearest location announcing it.
**Simple:** Every pizza shop in the chain uses one phone number, and your call rings the shop closest to you.

### latency-based routing (measured)
**Meaning:** Selecting edges/origins by measured RTT and throughput rather than geography alone.
**Usage:** "Latency-based routing beat pure geo routing on satellite-heavy regions."
**Related:** RTT, edge selection
**Plain:** The player or service picks delivery servers by measuring how long replies take and how fast data arrives, not just by how close they are on a map.
**Simple:** The app tests two servers and picks the one answering faster, even though the other one is closer on the map.

### multi-CDN steering (CDN selector)
**Meaning:** Choosing among CDNs per session/request by cost, health and capacity.
**Usage:** "Multi-CDN steering shifts load off a failing provider in minutes."
**Related:** CDN, failover
**Plain:** For each viewer or request, the service picks among several delivery networks based on cost, how well each is working, and how much spare room each has.
**Simple:** When one delivery company slows down, the app sends new viewers to another company's servers instead.

### CDN failover
**Meaning:** Automatic movement of traffic to alternate CDNs/origins when primary delivery degrades.
**Usage:** "CDN failover drills found the stale DNS nobody owned."
**Related:** multi-CDN steering, health checks
**Plain:** When the main delivery network or source server starts working badly, traffic is automatically moved to a backup one.
**Simple:** Your usual road is blocked, so the map app quietly sends you down another route without you asking.

### health checking (delivery endpoints)
**Meaning:** Probing manifests/segments/origins to detect and route around failures.
**Usage:** "Health checking on real segment URLs catches what ping cannot."
**Related:** origin, CDN failover
**Plain:** Regularly testing video lists, video pieces and source servers to spot failures and send traffic around broken ones.
**Simple:** A helper tries opening a sample episode every minute; when it fails, viewers get sent to a working server.

### origin capacity / origin shielding cost trade-off
**Meaning:** Balancing shield cache size/CPU against origin egress during spikes.
**Usage:** "Origin capacity planning is premiere insurance, priced in advance."
**Related:** origin shield, cache hit ratio
**Plain:** Deciding how much to spend on the middle storage layer's size and processing power versus how much data the main server must send out during sudden crowds.
**Simple:** Do you pay for a bigger warehouse near town, or pay more for the factory to ship directly when everyone orders at once?

### egress cost (delivery economics)
**Meaning:** Data-transfer fees paid to emit video bytes to viewers, the dominant streaming cost.
**Usage:** "Egress cost is why per-title encoding pays for itself."
**Related:** bitrate, encoding ladder
**Plain:** Fees paid for sending video data out to viewers, usually the biggest cost of running a streaming service.
**Simple:** Every hour someone watches, the streaming company pays a delivery fee for all the video it sent.

### bitrate cost per viewing hour
**Meaning:** Delivery cost attributed to a title/session from average bitrate and viewing time.
**Usage:** "Bitrate cost per viewing hour focuses ladder debates nicely."
**Related:** egress cost, average bitrate
**Plain:** The delivery cost assigned to a show or session, calculated from its average data rate and how long people watched it.
**Simple:** A sharp nature documentary costs more per hour to send than a simple cartoon, because it uses more data.

### last-mile network variability
**Meaning:** Viewer-side bandwidth fluctuation (Wi-Fi, mobile) ABR and buffers must absorb.
**Usage:** "Last-mile variability, not the CDN, causes most stalls."
**Related:** ABR heuristics, buffer health
**Plain:** Viewers' own home or mobile connections speed up and slow down, and the player's quality choices and saved-ahead video must cope with it.
**Simple:** Someone microwaves popcorn, your home internet weakens, and the show briefly turns blurry instead of freezing.

### mid-roll / pre-roll delivery (ads in stream)
**Meaning:** Ad segments inserted into playback requiring manifest signalling and seamless switching.
**Usage:** "Mid-roll delivery quality mismatches announce themselves instantly."
**Related:** SSAI, ad insertion
**Plain:** Ads placed before or during a show need markers in the video list and smooth handoffs between the show and the ad.
**Simple:** Halfway through an episode, the show smoothly cuts to an ad, then returns to the exact same moment.

### server-side ad insertion (SSAI) delivery
**Meaning:** Ads stitched server-side into the stream/manifests for consistent measurement and ad blocking resistance.
**Usage:** "Server-side ad insertion made mid-rolls frame-accurate everywhere."
**Related:** SCTE-35, manifest, ad markers
**Plain:** The server stitches ads directly into the video stream or its list of pieces, so every device gets ads the same way, they're measured consistently, and ad blockers struggle to remove them.
**Simple:** The ad arrives already glued into the episode, so it plays like part of the show on every device.

### client-side ad insertion (CSAI)
**Meaning:** Player-side ad stitching where the app fetches and plays ads itself.
**Usage:** "Client-side ad insertion is flexible but ad-blockable and chattery."
**Related:** SSAI, VAST/VMAP concepts
**Plain:** The viewer's app fetches and plays ads itself, switching between the show and separate ad videos.
**Simple:** The show pauses, the app loads a separate ad video, plays it, then goes back to the show.

### ad decisioning integration points
**Meaning:** SSP/ ad-server calls timing, targeting and creative delivery around content playback.
**Usage:** "Ad decisioning latency eats directly into startup budgets."
**Related:** SSAI, pre-roll
**Plain:** The points where the player calls ad services to decide which ad to show, who to target, and when to deliver it around the show.
**Simple:** Before the episode starts, the app quickly asks an ad service which ad to play, and the answer delays play slightly.

### live event scaling (delivery surge planning)
**Meaning:** Preparing CDN, origin and licence capacity for concentrated concurrent audiences.
**Usage:** "Live event scaling starts weeks before kick-off, not at kick-off."
**Related:** CDN, origin shield, cache warming
**Plain:** Getting delivery networks, servers and viewing licences ready ahead of time for huge crowds watching the same live event at once.
**Simple:** Weeks before the final match, the streaming team books extra servers so millions can watch at kick-off.

### concurrent viewers (peak capacity)
**Meaning:** Simultaneous sessions the delivery system is engineered and licensed to sustain.
**Usage:** "Peak concurrent viewers set every capacity number in the budget."
**Related:** live event scaling, egress cost
**Plain:** The number of simultaneous viewing sessions the delivery setup is built and licensed to handle.
**Simple:** The service is prepared for two million people watching the finale at the exact same moment.

### viewer drop-off / abandonment (QoE link)
**Meaning:** Viewers quitting during long startups or stalls, quantified by exit timing.
**Usage:** "Viewer abandonment curves justify the startup-latency budget line."
**Related:** QoE, startup latency
**Plain:** Viewers giving up during long waits to start or frequent pauses, measured by when they leave.
**Simple:** The video takes too long to start, so you close the app and open a different one.

### telemetry (playback telemetry/beacons)
**Meaning:** Player events (startup, stalls, switches, errors) beaconed to analytics for QoE measurement.
**Usage:** "Playback telemetry turns 'it feels slow' into a ranked bug list."
**Related:** QoE metrics, getStats
**Plain:** The player sends reports of events like start time, pauses, quality changes and errors to an analytics service for measuring viewing quality.
**Simple:** Every freeze on your phone sends a tiny note to the company, so they can see where problems happen most.

### heartbeat beacons (player)
**Meaning:** Periodic player pings reporting state during long playback sessions.
**Usage:** "Heartbeat beacons separate network death from player crash."
**Related:** telemetry, QoE
**Plain:** The player sends regular check-in messages reporting its state during long viewing sessions.
**Simple:** During a long movie, the app quietly says “still playing fine” every minute, so silence means something broke.

### CDN logging / edge logs
**Meaning:** Per-request edge logs analysed for hit ratios, errors, latency and abuse.
**Usage:** "Edge logs found the one bad PoP poisoning a region."
**Related:** CDN, cache hit ratio
**Plain:** Nearby delivery servers record every request they handle, and these records are studied for how often copies were found, errors, delays and misuse.
**Simple:** A store's receipts show one branch gives wrong items far more often than the others, pointing to a problem.

### request collapsing (origin request coalescing)
**Meaning:** Merging concurrent cache misses for the same object into one upstream fetch.
**Usage:** "Request collapsing protects origins at cold-start stampedes."
**Related:** origin shield, cache miss
**Plain:** When many requests for the same missing piece arrive at once, they're combined into one fetch from the server above.
**Simple:** Ten kids ask for the same book at once; the librarian fetches one copy from storage and shares it.

### thundering herd (cache stampede)
**Meaning:** Many edges/users requesting the same uncached object simultaneously, overwhelming origin.
**Usage:** "The thundering herd at a season drop taught us about request collapsing."
**Related:** request collapsing, cache warming
**Plain:** Many delivery locations or users request the same not-yet-stored item at the same moment, flooding the main server.
**Simple:** A new episode drops and thousands of people hit play at once, all asking the main server for the same opening seconds.

### stale-while-revalidate (manifests/segments)
**Meaning:** Serving cached copies immediately while refreshing asynchronously where freshness allows.
**Usage:** "Stale-while-revalidate suits catalogues; never live playlists."
**Related:** TTL, manifest caching
**Plain:** A stored copy is served immediately, even if slightly outdated, while a fresh copy is fetched in the background, but only where some staleness is acceptable.
**Simple:** The menu board shows yesterday's specials while staff quietly write today's, and customers still order right away.

### manifest caching rules
**Meaning:** Short TTLs/validators for live manifests; longer for VOD, always per delivery intent.
**Usage:** "Manifest caching of thirty seconds added thirty seconds of live delay."
**Related:** TTL, media playlist
**Plain:** Rules for how long video lists are stored: very briefly for live streams because they change constantly, longer for recorded shows, always matched to how the content is delivered.
**Simple:** A live score sheet gets rechecked every few seconds, while a finished movie's chapter list can stay unchanged for months.

### segment caching rules
**Meaning:** Long/immutable caching for VOD segments; URL-versioned or windowed caching for live.
**Usage:** "Segment caching immutability is an asset-versioning discipline."
**Related:** TTL, live window
**Plain:** Rules for storing video pieces: recorded shows can be stored very long since they never change, while live pieces use new web addresses or limited time windows.
**Simple:** Movie scenes stay on the shelf for ages, while a live match's newest clips get fresh labels as they arrive.

### immutable segments / versioned URLs
**Meaning:** Segments never changed at an URL, allowing indefinite edge caching with new URLs for new versions.
**Usage:** "Immutable segments make CDNs boring in the best way."
**Related:** segment caching, cache key
**Plain:** Once a video piece is published at a web address, it never changes, so copies can be stored forever. A new version gets a new address instead.
**Simple:** A printed book edition never changes; a corrected version comes out as a new edition with a new number.

### purging / invalidation (CDN)
**Meaning:** Removing or refreshing cached objects after corrections, re-encodes or rights changes.
**Usage:** "Invalidation queues are part of the takedown runbook, not an afterthought."
**Related:** edge cache, origin
**Plain:** Removing or refreshing stored copies at delivery locations after fixes, re-made versions, or changes in who may show the content.
**Simple:** A cereal box gets recalled, so every store pulls the old boxes from its shelves.

### purge latency / propagation
**Meaning:** Time for an invalidation to reach all edges, during which stale content may still serve.
**Usage:** "Purge latency decides how fast a wrong thumbnail disappears globally."
**Related:** invalidation, CDN
**Plain:** The time for a removal request to reach every delivery location, during which some places may still serve the old copy.
**Simple:** A store chain recalls a toy, but some shops still sell it for a while before the message reaches them.

### offline delivery optimisation (downloads)
**Meaning:** Segment/rendition selection, resume and licence rules making offline viewing reliable.
**Usage:** "Offline delivery optimisation is mostly resumable ranges and honest expiry."
**Related:** persistent licence, range requests
**Plain:** Choosing which video pieces and qualities to download, letting broken downloads continue, and following licence (permission) rules so watching without internet works reliably.
**Simple:** Before a flight you download a show. Wi-Fi drops halfway, the download continues later, and the app tells you the day it expires.

### resumable downloads (media)
**Meaning:** Restarting interrupted segment/file transfers from byte offsets instead of scratch.
**Usage:** "Resumable downloads salvage downloads on ferry Wi-Fi."
**Related:** range requests, offline playback
**Plain:** An interrupted transfer of a video file or piece continues from where it stopped instead of starting over from the beginning.
**Simple:** Your download stops at seventy percent when the ferry Wi‑Fi drops, then continues from there once you reconnect.

### adaptive bitrate for audio-only sessions
**Meaning:** Audio ladder selection for background/screen-off playback with its own QoE expectations.
**Usage:** "Audio-only sessions need their own ladder start points."
**Related:** audio ladder, ABR heuristics
**Plain:** When only sound plays, such as with the screen off or app in the background, the player picks among audio quality options with its own expectations for smooth listening.
**Simple:** You lock your phone during a podcast video; the app keeps only the sound and picks a quality that won't cut out.

### background playback delivery
**Meaning:** Continuing audio (or video) when the app/screen leaves foreground, within platform rules.
**Usage:** "Background playback delivery lives under DRM and OS policy constraints."
**Related:** offline playback, audio-only
**Plain:** Audio, or sometimes video, keeps playing after the app leaves the screen or the screen turns off, as allowed by the device's rules.
**Simple:** You switch to texting, and the music video's sound keeps playing in the background.

### picture-in-picture delivery considerations
**Meaning:** Playback continuing in a floating window, influencing buffer and bitrate choices.
**Usage:** "PiP sessions still count in every QoE metric."
**Related:** playback buffer, telemetry
**Plain:** Video keeps playing in a small floating window over other apps, which affects how much is saved ahead and which quality the player picks.
**Simple:** You open your messages, and the match keeps playing in a small box in the corner.

### casting delivery (to TV devices)
**Meaning:** Handing playback (and DRM/session state) from phone to TV receivers with their own constraints.
**Usage:** "Casting delivery renegotiates everything: codec, DRM, HDR."
**Related:** HDCP, DRM, device capability
**Plain:** Playback is handed from a phone to a TV device along with the copy protection and session details. The TV device has its own limits on what it can play.
**Simple:** You tap cast on your phone, and the movie continues on the TV from the same moment.

### DRM licence prefetching (delivery optimisation)
**Meaning:** Fetching licences during buffering/startup so key waits do not stall first frames.
**Usage:** "DRM licence prefetching hid a 400 ms exchange beautifully."
**Related:** licence acquisition latency, startup
**Plain:** While the video loads, the player already asks for the licence (permission to play protected video), so waiting for it does not delay the first picture.
**Simple:** Your concert ticket is checked while you queue, so you walk straight in without stopping at the door.

### first-segment sizing (fast start)
**Meaning:** Making the first playable segment/fragment small enough for quick first frames.
**Usage:** "First-segment sizing is the cheapest startup-latency win available."
**Related:** TTFF, CMAF chunk
**Plain:** The first playable piece of video is kept small so the first picture appears quickly.
**Simple:** The app loads a tiny first bite of the episode, so the picture appears almost instantly when you tap play.

### thumbnail / poster preloading
**Meaning:** Loading preview imagery instantly so perceived startup precedes video bytes.
**Usage:** "Poster preloading makes startup feel instant even on slow links."
**Related:** TTFF, storyboard
**Plain:** Preview images load right away, so viewers see something before any video data arrives and starting feels faster.
**Simple:** You tap a show and its cover picture appears instantly while the actual video loads behind it.

### QoE A/B testing (player tuning)
**Meaning:** Experimenting with ABR/buffer/startup parameters against control cohorts measured on QoE.
**Usage:** "QoE A/B testing stopped three years of tuning-by-opinion."
**Related:** ABR heuristics, QoE metrics
**Plain:** Testing different player settings for quality choice, saved-ahead video or startup on some viewers, then comparing their viewing quality against a group using the usual settings.
**Simple:** Half the viewers get a new setting, half keep the old one, and the team checks which group sees fewer freezes.

### metrics cardinality (telemetry hygiene)
**Meaning:** Controlling dimension explosion in playback telemetry so aggregates stay meaningfully analysable.
**Usage:** "Metrics cardinality discipline saved the QoE dashboard from itself."
**Related:** telemetry, QoE metrics
**Plain:** Keeping the number of different labels in viewing reports under control, so summary numbers stay meaningful and easy to study.
**Simple:** Sorting by country works, but sorting by every viewer's exact device and time creates millions of tiny useless piles.

### regional QoE variation
**Meaning:** Performance differences by geography/network that global averages conceal.
**Usage:** "Regional QoE variation pointed at one transit provider."
**Related:** QoE metrics, geo routing
**Plain:** Viewing quality differs between regions or networks, and a single worldwide average hides these differences.
**Simple:** Overall, streaming looks fine, but viewers in one country freeze far more than everyone else.

### device-fleet QoE variation
**Meaning:** Quality differences across device models/OS versions hiding platform-specific defects.
**Usage:** "Device-fleet QoE variation isolated the faulty hardware decoder."
**Related:** QoE metrics, capability matrix
**Plain:** Viewing quality differs between device models or system versions, which can reveal problems specific to certain devices.
**Simple:** Only one TV model keeps freezing during shows, which points to a fault in that TV.

### bitrate efficiency (delivery sense)
**Meaning:** Visual quality delivered per egress bit, optimised via codecs and ladders.
**Usage:** "Bitrate efficiency gains fund the whole premium tier."
**Related:** VMAF, per-title encoding
**Plain:** How much picture quality viewers get for each bit of data sent, improved by better video formats and better sets of quality versions.
**Simple:** A smarter way of packing video lets the same sharp picture use less data, like fitting more in a suitcase.

### carbon / cost per stream (efficiency framing)
**Meaning:** Energy and monetary cost per viewing session used to justify efficiency work.
**Usage:** "Cost per stream framed the AV1 migration better than any quality chart."
**Related:** egress cost, bitrate efficiency
**Plain:** The energy use and money spent per viewing session, used to make the case for efficiency improvements.
**Simple:** The team shows that a new packing method saves money and electricity on every show watched.

### peak shaving (live delivery)
**Meaning:** Techniques (pre-warming, multi-CDN, shields, lower live start rungs) flattening origin/edge spikes.
**Usage:** "Peak shaving for the final turned a capacity crisis into a non-event."
**Related:** live event scaling, origin shield
**Plain:** Several methods flatten sudden traffic spikes: loading content early, using several delivery networks, adding middle storage layers, and starting live viewers at lower quality.
**Simple:** Before the final, copies are spread out early and viewers start in lower quality, so millions pressing play at once doesn't flood the main server.

### start-rung selection (first rendition)
**Meaning:** The initial rendition a player starts at, balancing instant playback against immediate quality.
**Usage:** "Start-rung selection too high caused the startup stalls we blamed on CDNs."
**Related:** TTFF, ABR heuristics
**Plain:** The quality version a player starts with, balancing how quickly playback begins against how good the picture looks right away.
**Simple:** Starting the show in medium quality plays instantly; starting in top quality might make you wait.

### fast start (player optimisation)
**Meaning:** Conservative initial rendition and small first fragments to reach frames quickly, then ramp up.
**Usage:** "Fast start then ramp is how broadcasters fake instant 4K."
**Related:** start-rung selection, upswitch
**Plain:** The player starts with a cautious quality choice and small first pieces so pictures appear quickly, then raises quality afterward.
**Simple:** The show starts a bit blurry right away, then sharpens within seconds as more arrives.

### ramp-up (quality ramp after start)
**Meaning:** Gradual rendition increases after playback stabilises under ABR control.
**Usage:** "Quality ramp-up over twenty seconds is invisible; instant 4K starts are not."
**Related:** upswitch, ABR heuristics
**Plain:** After playback settles, the player gradually increases quality step by step under its automatic quality rules.
**Simple:** The movie starts slightly soft, then gets sharper and sharper over the next moments without you noticing.

### seek latency (delivery)
**Meaning:** Delay after a seek request until frames at the new position present.
**Usage:** "Seek latency is segment alignment plus first-chunk size."
**Related:** GOP alignment, segment
**Plain:** The delay between jumping to a new spot in a video and seeing pictures from that new spot.
**Simple:** You drag the slider to the last minute, and there's a short pause before that scene appears.

### trick-play delivery
**Meaning:** Serving thumbnails/keyframe streams for scrubbing without downloading full renditions.
**Usage:** "Trick-play delivery over storyboard tiles feels free."
**Related:** storyboard, I-frame trick mode
**Plain:** Serving small preview images or key still frames for scrubbing through a video, so the player doesn't download the full video while you scroll.
**Simple:** Dragging the slider shows tiny preview pictures of each scene before you let go.

### catch-up TV delivery concepts
**Meaning:** Delivering recent broadcast windows via sliding/DVR manifests with rights expiry.
**Usage:** "Catch-up TV delivery is a licensing window rendered as a playlist."
**Related:** DVR window, sliding window
**Plain:** Recently aired broadcasts stay available through a rolling list of video pieces that drops older parts as viewing rights expire.
**Simple:** You missed last night's show, so you watch it today, until it disappears from the app after a week.

### restart TV / start-over delivery
**Meaning:** Letting viewers restart a live programme from its beginning via windowed segments.
**Usage:** "Restart TV delivery needs the full event playlist retained."
**Related:** event playlist, DVR window
**Plain:** Viewers can jump back to the beginning of a live programme because its earlier pieces are kept available.
**Simple:** You join a live match twenty minutes late and press restart to watch from kick-off.

### OTT (over-the-top streaming)
**Meaning:** Delivering video and audio to viewers over the public internet, directly to apps, browsers and smart TVs, bypassing traditional cable, satellite or broadcast operators. It relies on adaptive streaming, CDNs and DRM.
**Usage:** "Our OTT apps get the same live channel through HLS that cable viewers get via satellite."
**Related:** adaptive streaming, CDN, DRM, video on demand
**Plain:** OTT (over-the-top) means watching TV shows and films delivered through the internet to an app, instead of through a cable or satellite company.
**Simple:** Watching a series on a streaming app on your smart TV instead of through the cable box.

### VAST and VMAP (video ad serving templates)
**Meaning:** IAB XML standards for video advertising: VAST describes a single ad's media files, tracking URLs and click-throughs, while VMAP describes where ad breaks go in a piece of content. Players and server-side ad insertion systems consume both.
**Usage:** "The VAST response has no MP4 media file, so SSAI can't stitch that ad."
**Related:** SCTE-35 (ad cue markers), server-side ad insertion, video player, ad marker insertion (live pipeline)
**Plain:** Standard file formats that tell a video player which ads to show, where to get them, when to play them, and how to report views.
**Simple:** A TV schedule note: "at minute 12, play this 30-second ad, and tick here once it's shown."

### ad beacons (impression tracking pings)
**Meaning:** HTTP requests a player or ad server fires at ad playback milestones, such as start, quartiles and completion, so ad systems can count impressions and bill advertisers. They are defined in VAST tracking events.
**Usage:** "Beacons fire from the server in SSAI, so the client must report actual playback or we'll overcount."
**Related:** VAST (Video Ad Serving Template), server-side ad insertion (SSAI), ad pod (ad break)
**Plain:** Small signals sent while an ad plays, to report it was shown and how much of it was watched, so advertisers can be billed.
**Simple:** Like a delivery driver texting 'left the depot', 'halfway', 'delivered', so the customer knows the parcel arrived.

### ad pod (ad break)
**Meaning:** A group of ads played back to back in one break, defined by total duration and slot rules such as maximum ad count. Ad servers fill pods, avoiding competing brands in the same pod.
**Usage:** "The midroll pod is 90 seconds; if we only sell 60, fill the rest with promos."
**Related:** ad beacons (impression tracking pings), server-guided ad insertion (SGAI, HLS interstitials), VAST (Video Ad Serving Template)
**Plain:** A set of ads shown together in one commercial break.
**Simple:** Like the block of commercials in the middle of a TV show: several ads in a row, then the show resumes.

### CMCD (Common Media Client Data)
**Meaning:** A CTA standard for media players to attach playback state, such as buffer length, bitrate, session ID and content ID, to each segment request as headers or query parameters, so the CDN can log and optimise delivery.
**Usage:** "With CMCD in the CDN logs we can finally see the buffer was empty when the 503s hit."
**Related:** CMSD (Common Media Server Data), quality of experience (QoE), CDN (content delivery network)
**Plain:** A standard way for a video player to tell the delivery network how playback is going each time it asks for the next piece of video.
**Simple:** Like a customer telling the waiter 'I'm almost out of food' with each order, so the kitchen prioritises them.

### EPG (electronic program guide)
**Meaning:** Schedule data and on-screen guide showing what airs on each channel and when, with titles, descriptions and times. Streaming and IPTV services build it from schedule feeds and use it for recording and catch-up.
**Usage:** "The cloud DVR recorded the wrong show because the EPG feed didn't pick up the late-night schedule change."
**Related:** linear channel (24/7 stream, playout channel), cloud DVR (nDVR, network DVR), time-shift (pause live TV)
**Plain:** The on-screen TV schedule that shows what is on every channel and when.
**Simple:** Like the TV listings page in a newspaper, but built into the TV and updated automatically.

### dropped frames and duplicated frames
**Meaning:** Frames that an encoder, network path or renderer skips or repeats because it cannot keep up or because frame rates do not match, producing visible stutter or judder. Players and encoders report counts of both as health metrics.
**Usage:** "Dropped frames spike only on the 60 fps rendition, so the device decoder can't keep up."
**Related:** jank (UI frame drops), frame rate, rebuffering
**Plain:** When a video skips pictures or shows the same one twice because something can't keep up, making motion look jerky.
**Simple:** Like a flip book with some pages torn out or stuck together: the movement jumps.

### IPTV (Internet Protocol television, managed-network TV)
**Meaning:** Television delivered over an operator's managed IP network to set-top boxes, often using multicast for live channels and unicast for on-demand, with controlled quality unlike public internet streaming.
**Usage:** "On IPTV channel change is a multicast join, so zapping is fast without hitting the CDN."
**Related:** multicast streaming (IP multicast), multicast ABR (mABR), OTT (over-the-top)
**Plain:** TV sent over a phone or internet provider's own private network to your set-top box, instead of over the open internet.
**Simple:** Like getting water through a dedicated pipe from your supplier rather than collecting it from public taps.

### streaming business models (SVOD, AVOD, TVOD, FAST)
**Meaning:** Common ways streaming services earn money: subscription video on demand, ad-supported video on demand, transactional rentals or purchases, and free ad-supported streaming TV made of linear channels.
**Usage:** "The FAST channels reuse the AVOD library, packaged as 24/7 linear streams with SSAI."
**Related:** video on demand (VOD), linear channel (24/7 stream, playout channel), server-side ad insertion (SSAI)
**Plain:** Different ways streaming services make money: a monthly subscription, free with ads, pay per film, or free TV-style channels with ads.
**Simple:** Like a gym membership, a free gym with posters everywhere, a day pass, or a free radio station.

### cloud DVR (nDVR, network DVR)
**Meaning:** A service that records live TV in the operator's or provider's cloud storage instead of on a local box, letting viewers play recordings on any device. Implementations may keep per-user copies or a shared copy depending on rules.
**Usage:** "Cloud DVR recordings are just live-to-VOD assets with per-user entitlements on top."
**Related:** live-to-VOD (live archive), DVR window, EPG (electronic program guide)
**Plain:** Recording TV shows on the provider's computers instead of a box at home, so you can watch them later on any screen.
**Simple:** Like saving photos to an online album instead of your phone, so they're there on any device.

### CMSD (Common Media Server Data)
**Meaning:** A CTA standard for servers and CDNs to send delivery information back to players and other CDN nodes in response headers, such as estimated throughput or a suggested maximum bitrate, helping playback decisions.
**Usage:** "The edge sends CMSD hints when it's overloaded so the player can step down before stalling."
**Related:** CMCD (Common Media Client Data), content steering (HLS / DASH CDN steering), adaptive bitrate streaming (ABR)
**Plain:** A standard way for the video delivery servers to send helpful hints back to the player, like 'I'm busy' or 'this is fast'.
**Simple:** Like a shop putting up a sign saying 'long queue here, try the next counter'.

### content steering (HLS / DASH CDN steering)
**Meaning:** A standard in HLS and DASH where a steering server tells players, through a periodically refreshed manifest, which CDN pathway to prefer, so traffic can shift between CDNs during a session without restarting playback.
**Usage:** "Content steering moved half the viewers off the degraded CDN mid-match without a single restart."
**Related:** multi-CDN steering (CDN selector), CDN (content delivery network), CMSD (Common Media Server Data)
**Plain:** A way for a streaming service to tell video players, while they play, which delivery network to fetch from, so problems are avoided without interruption.
**Simple:** Like a sat-nav rerouting you around a traffic jam while you keep driving.

### multicast ABR (mABR)
**Meaning:** Delivering adaptive bitrate streaming segments over multicast inside an operator network, then converting them back to normal unicast HTTP near the viewer, so popular live channels use much less core bandwidth.
**Usage:** "mABR lets the World Cup final go out once per rendition instead of once per viewer."
**Related:** multicast streaming (IP multicast), IPTV (Internet Protocol television, managed-network TV), adaptive bitrate streaming (ABR)
**Plain:** Sending one copy of a popular live stream through the provider's network to many homes at once, then handing it to each device normally.
**Simple:** Like delivering one big newspaper bundle to each neighbourhood, then dropping single copies at each door.

### P2P CDN (peer-assisted delivery)
**Meaning:** A delivery approach where viewers' players share video segments with each other, typically over WebRTC, to reduce traffic from the CDN, while falling back to the CDN when peers cannot supply segments in time.
**Usage:** "Peer-assisted delivery cut CDN egress by 40% at peak, but only on long live sessions."
**Related:** peer-to-peer (P2P) networking, CDN (content delivery network), WebRTC
**Plain:** Viewers' devices pass pieces of the video to each other, so the main servers have less work to do.
**Simple:** Like neighbours lending each other chapters of a book so the library doesn't need as many copies.

### server-guided ad insertion (SGAI, HLS interstitials)
**Meaning:** A hybrid ad model where the server marks ad breaks in the manifest, for example with HLS interstitials or DASH equivalents, and the player fetches and plays ads as separate assets. It combines server control with client-side tracking and personalisation.
**Usage:** "With interstitials the main content stays cacheable and the player handles the ad pod itself."
**Related:** server-side ad insertion (SSAI), ad pod (ad break), ad beacons (impression tracking pings)
**Plain:** A way to show ads in streams where the server marks where breaks go and the player loads and plays the ads itself.
**Simple:** Like a book with 'insert flyer here' marks; the reader picks up the right flyer at each mark.

### time-shift (pause live TV)
**Meaning:** A feature that lets viewers pause, rewind and resume a live stream within an available window behind the live edge, by serving earlier segments still kept on the server or device.
**Usage:** "Time-shift is limited to two hours, so start-over for the whole match needs live-to-VOD."
**Related:** DVR window, cloud DVR (nDVR, network DVR), live-to-VOD (live archive)
**Plain:** Being able to pause or rewind a live TV programme and keep watching from where you were.
**Simple:** Like pausing a live football match to grab a snack, then watching from that point a few minutes behind.

### CORS for video (cross-origin segments)
**Meaning:** The response headers a media server or CDN must send when the player page is on another domain. Players that fetch playlists and segments with JavaScript are blocked without Access-Control-Allow-Origin, and DRM license requests with custom headers also need a passing preflight.
**Usage:** "The stream plays in Safari but not Chrome, looks like CORS is missing on the segments."
**Related:** HLS support in browsers (native HLS), MIME type for streaming (application/vnd.apple.mpegurl), 403 on segments (expired token)
**Plain:** CORS means cross-origin resource sharing. The video server has to say that a website at another address is allowed to fetch its files.
**Simple:** A warehouse that hands parcels to another company's courier only when a note on file says that courier is allowed.

### 403 on segments (expired token)
**Meaning:** A player error where the CDN refuses media requests with HTTP 403 because the signed URL or token has expired or doesn't match the request. It often appears partway through long sessions or after a pause, and is fixed by refreshing tokens or extending their lifetime.
**Usage:** "Playback dies after exactly an hour with 403 on segments, the token lifetime is too short."
**Related:** token (playback token), 404 on live segments, CORS for video (cross-origin segments)
**Plain:** The video stops because your temporary permission to fetch the next pieces has run out, and the server says no.
**Simple:** A day pass at a pool: it worked all morning, but after closing time the gate won't open for the same card.

### 404 on live segments
**Meaning:** A player asks for a live segment that isn't there. It may not be published yet, because clocks or the packager run behind, or it may already have dropped out of the live window because the viewer fell too far back.
**Usage:** "We see 404s on live segments right at the edge, the players are requesting them a second early."
**Related:** live latency drift, stale playlist (playlist not updating), 403 on segments (expired token), clock drift (media clock drift)
**Plain:** "Not found" for a piece of a live broadcast: you asked too early, or so late that it has been thrown away.
**Simple:** A conveyor belt of sushi: reach before the plate arrives, or after it was cleared, and your hand finds nothing.

### streaming analytics
**Meaning:** Measurements from players, servers and CDN logs turned into dashboards on plays, watch time, startup time, rebuffering, errors and delivered quality. Teams slice them by device, region, CDN and version to find where viewers are having a bad time.
**Usage:** "Streaming analytics show the errors are all on one TV model after yesterday's release."
**Related:** time to first frame (TTFF), exit before video start (EBVS), audience retention, watch time
**Plain:** Numbers collected while people watch, showing how many watch, how long, and whether the video stutters or fails.
**Simple:** The dashboard in a car: speed, fuel and warning lights tell you something is wrong before you're stranded.

### exit before video start (EBVS)
**Meaning:** A playback attempt that the viewer abandons before the first frame appears, without an error being reported. It is tracked as a rate and read next to video start time, since long loading is the usual cause, although accidental clicks count too.
**Usage:** "EBVS is high on mobile networks, try a lower starting bitrate."
**Related:** time to first frame (TTFF), streaming analytics, session (playback session)
**Plain:** Someone pressed play, got tired of waiting or changed their mind, and left before anything showed.
**Simple:** A customer who joins the queue and walks off before reaching the counter.

### 95th percentile bandwidth billing
**Meaning:** A traffic billing method that samples bandwidth at short intervals over a month, discards the highest five percent of samples and charges for the next highest rate. Short spikes are forgiven, but peaks that recur every evening set the bill.
**Usage:** "One launch night is fine under 95th percentile billing, a nightly peak is what costs us."
**Related:** peak traffic (prime time peak), bandwidth, storage cost (media storage tiers)
**Plain:** You pay for your nearly busiest moments, not for the total amount sent. The very highest few peaks are ignored.
**Simple:** Rent a parking lot sized to how full it usually gets on busy days, ignoring the handful of freak ones.

### video hosting
**Meaning:** Keeping videos on a service that stores them, creates playable versions, delivers them through a CDN and supplies a player, so a team doesn't run that itself. A plain web server with one large MP4 offers no adaptive quality and struggles under load.
**Usage:** "Don't drop the file into the repo, put it on video hosting and embed the player."
**Related:** embed (embedded player), Mux and Cloudflare Stream (video platforms), video processing (platform processing)
**Plain:** Paying or using a service that keeps your videos and sends them to viewers, so your own website doesn't have to.
**Simple:** Renting space in a storage company with its own delivery vans instead of piling crates in your hallway and carrying them yourself.

### storage cost (media storage tiers)
**Meaning:** The cost of keeping masters and renditions, managed by placing files in tiers. Often watched files stay on fast storage, rarely watched ones move to cheaper tiers with retrieval fees or delays, and some renditions are deleted and made again on demand.
**Usage:** "Move masters older than a year to the archive tier, storage cost is creeping up."
**Related:** long-tail content, mezzanine file, master file (video master), cache (media cache)
**Plain:** Keeping videos takes paid disk space. Popular ones are kept close at hand and old ones in a slower, cheaper place.
**Simple:** Everyday shoes by the door, winter boots in the basement: fetching the boots takes longer, but the hallway stays free.

### long-tail content
**Meaning:** The large mass of videos that each get few views but together make up much of a catalog. Their requests often miss edge caches and travel to the origin, and storing a full ladder for each may cost more than its views justify.
**Usage:** "For long-tail content, encode only a short ladder and add renditions if a video takes off."
**Related:** cache (media cache), storage cost (media storage tiers), content-aware encoding (CAE)
**Plain:** All the videos that hardly anyone watches. Each is small, but there are enormous numbers of them.
**Simple:** A shoe shop's rare sizes: each pair sells seldom, yet together they fill most of the shelves.

### peak traffic (prime time peak)
**Meaning:** The highest simultaneous load on a video service, typically in the evening or during a big live event. Origin, CDN contracts, encoders and license servers are sized for it, and load tests aim at it because averages hide it.
**Usage:** "The license server is fine all day and falls over at prime time peak."
**Related:** 95th percentile bandwidth billing, concurrent viewers (peak capacity), event (live event), redundancy (stream redundancy)
**Plain:** The busiest moment, when the most people watch at once. The system has to be big enough for that.
**Simple:** A road built for the rush hour, even though it sits nearly empty at three in the morning.

### data saver mode
**Meaning:** A player or system setting that limits video quality and preloading to use less mobile data. The player caps the renditions it will pick and may stop autoplay. Web code can read a browser's data saving hint where the browser offers one.
**Usage:** "The user has data saver mode on, don't preload the next episode."
**Related:** bitrate cap (quality cap), preload attribute (none, metadata, auto), zero-rating
**Plain:** A switch that makes video slightly less sharp so it eats less of your phone plan.
**Simple:** Taking a short shower when hot water is limited: you still get clean, you just use less.

### bitrate cap (quality cap)
**Meaning:** An upper limit on which renditions a player may choose, set by subscription plan, network type, user setting or the size of the video on screen. Adaptive logic still moves freely below the cap but never above it.
**Usage:** "There's a bitrate cap for small players, no point sending 4K into a thumbnail-sized window."
**Related:** data saver mode, quality selector (quality menu), transcoding options (quality options)
**Plain:** A ceiling on video quality. Even with fast internet, you won't get more than the limit allows.
**Simple:** A speed limiter on a rental scooter: slower is up to you, faster is blocked.

### zero-rating
**Meaning:** A mobile carrier's practice of not counting traffic from chosen services, such as certain video apps, against a customer's data allowance, sometimes at reduced quality. Net neutrality rules restrict it in some places, including the European Union.
**Usage:** "With zero-rating the carrier caps our stream to standard definition, that explains the complaints."
**Related:** data saver mode, bitrate cap (quality cap), Open Connect (ISP-embedded caches)
**Plain:** Your phone company lets certain apps stream without using up your monthly data.
**Simple:** A phone plan where calls to one friend are free and don't count against your minutes.

### Open Connect (ISP-embedded caches)
**Meaning:** Netflix's own content delivery network, which places cache servers inside internet providers' networks or at exchange points. Popular titles are copied onto them during quiet hours, so evening viewing travels a short path and crosses fewer busy links.
**Usage:** "Netflix traffic barely touches our transit link, the Open Connect boxes serve it locally."
**Related:** cache (media cache), peak traffic (prime time peak), long-tail content
**Plain:** Netflix puts its own storage machines inside internet companies' buildings, so films don't have to travel far to reach you. ISP means internet service provider.
**Simple:** A bakery stocking its bread in your corner shop overnight so nobody has to drive to the factory in the morning.

### FAST channel (free ad-supported streaming TV)
**Meaning:** A linear, scheduled channel delivered over the internet at no charge and paid for by ads, often built from a back catalog. A playout system assembles the schedule, and ad breaks are marked so ads can be inserted per viewer.
**Usage:** "We're turning the old cooking shows into a FAST channel with server-side ad insertion."
**Related:** long-tail content, event (live event), streaming analytics
**Plain:** An online TV channel that runs on a timetable, costs nothing to watch and shows ads.
**Simple:** Old-style television again: you don't choose the episode, you just tune in, and ads pay the bill.

### geo-blocked error (not available in your country)
**Meaning:** The message shown when licensing rights don't cover the viewer's location. The service or CDN estimates the country from the IP address and refuses playback, so errors can also hit travelers, VPN users and addresses the location database has wrong.
**Usage:** "Support says it's a geo-blocked error, but the user is at home, check the IP database."
**Related:** token (playback token), 403 on segments (expired token), format not supported (unsupported codec)
**Plain:** The video refuses to play because the company isn't allowed to show it where you are.
**Simple:** A concert ticket valid only in one city: show it at the venue across the border and you're turned away.
