# Delivery Optimisation

### CDN (content delivery network, video)
**Meaning:** A distributed cache network serving segments from edges near viewers to cut latency and origin load.
**Usage:** "The CDN absorbs premiere spikes that would flatten a single origin."
**Related:** edge cache, origin, PoP

### PoP (point of presence)
**Meaning:** One CDN cache location serving a geographic region.
**Usage:** "Each PoP caches popular segments independently."
**Related:** CDN, edge cache

### edge cache
**Meaning:** Cached segments/copy of content stored at CDN locations closest to viewers.
**Usage:** "Edge cache hit ratio is the first delivery health number."
**Related:** CDN, cache hit ratio, origin shield

### origin shield
**Meaning:** A mid-tier cache layer consolidating edge misses so the origin sees far fewer requests.
**Usage:** "Origin shield saved the origin during the finale spike."
**Related:** edge cache, midgress, CDN tier

### midgress / CDN tiering
**Meaning:** Hierarchical caching between edges and origin, each tier absorbing more duplication.
**Usage:** "CDN tiering turns millions of edge misses into thousands of origin pulls."
**Related:** origin shield, pull

### cache hit ratio (CHR)
**Meaning:** Fraction of requests served from cache without contacting upstream/origin.
**Usage:** "Cache hit ratio below ninety percent on VOD means warming failed."
**Related:** edge cache, origin load

### cache miss / cache fill (pull)
**Meaning:** A request not in cache causing the edge to fetch from upstream (a fill/pull).
**Usage:** "Every cache miss is one origin pull; origin shields batch them."
**Related:** cache hit ratio, pull packaging

### cache eviction / TTL
**Meaning:** Removal of cached objects by age (TTL), size pressure, or policy.
**Usage:** "TTL on live playlists must be seconds; on VOD segments, months."
**Related:** edge cache, manifest caching

### cache key (segment URL design)
**Meaning:** The identifier determining cached object identity, usually the segment URL path.
**Usage:** "A query string in the cache key shatters your hit ratio."
**Related:** segment URL, tokenised URLs

### cache warming / pre-warming
**Meaning:** Proactively fetching popular content into edges before demand peaks.
**Usage:** "Cache warming before a premiere is cheaper than origin collapse."
**Related:** edge cache, JIT packaging

### just-in-time (JIT) delivery / packaging at edge
**Meaning:** Generating or packaging segments on first edge request and caching the result.
**Usage:** "JIT delivery keeps cold catalogue edges cheap."
**Related:** JIT packaging, edge cache

### segment prefetching (player)
**Meaning:** Player downloading upcoming segments/renditions ahead of the playhead.
**Usage:** "Segment prefetching is buffer building by another name."
**Related:** playback buffer, ABR heuristics

### startup latency (delivery view)
**Meaning:** Time to first frame, dominated by DNS/TLS, manifest fetches and first segment size.
**Usage:** "Startup latency fell when we slimmed the first segment."
**Related:** TTFF, QoE, manifest

### connection reuse / keep-alive (delivery)
**Meaning:** Reusing HTTP connections to avoid repeated DNS/TLS handshakes per segment.
**Usage:** "Connection reuse matters more than raw throughput at start-up."
**Related:** HTTP/2, HTTP/3, TTFF

### TLS handshake cost (streaming start-up)
**Meaning:** Certificate and key-exchange round trips adding fixed latency before media flows.
**Usage:** "TLS session resumption shaved hundreds of milliseconds off start-up."
**Related:** start-up latency, HTTP/3 0-RTT

### 0-RTT / QUIC benefits for streaming
**Meaning:** HTTP/3 QUIC features resuming connections and recovering loss without head-of-line blocking.
**Usage:** "QUIC 0-RTT helps mobile start-up on flaky links."
**Related:** HTTP/3, TLS

### rebuffering (stalling)
**Meaning:** Playback pausing because the buffer drained faster than segments arrived.
**Usage:** "Rebuffering ratio is the QoE metric viewers forgive least."
**Related:** playback buffer, QoE, stall

### stall (player stall event)
**Meaning:** A moment where playback has no frames to show despite intending to play.
**Usage:** "Log every stall with buffer level; aggregates hide causes."
**Related:** rebuffering, buffer health

### buffer health (seconds buffered)
**Meaning:** How far ahead of the playhead media is buffered, signaling stall risk.
**Usage:** "Buffer health under four seconds is the ABR panic zone."
**Related:** playback buffer, ABR heuristics

### buffer-based ABR
**Meaning:** Adaptation choosing bitrate primarily from buffer occupancy rather than throughput estimates.
**Usage:** "Buffer-based ABR is steadier than throughput-chasing players."
**Related:** ABR heuristics, BBA, throughput-based ABR

### BBA (buffer-based adaptation) concepts
**Meaning:** The classic approach mapping buffer fill levels directly to rendition selection.
**Usage:** "BBA's reservoir and cushion ideas still shape modern players."
**Related:** buffer-based ABR, reservoir

### reservoir / cushion (buffer ABR terms)
**Meaning:** Buffer zones: reservoir keeps a safe minimum, cushion allows upgrades above it.
**Usage:** "The cushion is where quality steps up; below reservoir you step down fast."
**Related:** BBA, buffer health

### throughput-based ABR
**Meaning:** Adaptation estimating segment download throughput and picking a rendition below it.
**Usage:** "Throughput-based ABR oscillates on variable mobile links."
**Related:** ABR heuristics, throughput estimation

### ABR heuristics (generic)
**Meaning:** The rules balancing throughput estimates, buffer health, quality preference and switch penalties.
**Usage:** "ABR heuristics decide quality; tune them on real device fleets."
**Related:** buffer-based ABR, throughput estimation

### switch penalty / oscillation damping
**Meaning:** Penalties or hysteresis discouraging frequent up/down rendition switches that annoy viewers.
**Usage:** "Oscillation damping cost us a rung of average quality and saved complaints."
**Related:** ABR heuristics, rendition switching

### rendition switching (upswitch/downswitch)
**Meaning:** Changing the served rendition mid-playback when conditions or heuristics dictate.
**Usage:** "Downswitch fast, upswitch slow is the golden ABR rule."
**Related:** ABR heuristics, segment alignment

### downswitch (early / fast downswitch)
**Meaning:** Prompt drop to a lower rendition when buffer or throughput predicts a stall.
**Usage:** "Fast downswitch saved the buffer during the train-tunnel drop."
**Related:** rendition switching, buffer health

### upswitch (gradual quality recovery)
**Meaning:** Cautious climb back to higher renditions after conditions recover.
**Usage:** "Gradual upswitch avoids the yo-yo users notice immediately."
**Related:** rendition switching, switch penalty

### quality of experience (QoE)
**Meaning:** Viewer-perceived quality combining start-up, stalls, resolution, switches and audio.
**Usage:** "Optimise QoE, not average bitrate; viewers feel stalls first."
**Related:** rebuffering, TTFF, VMAF

### QoE metrics (operational set)
**Meaning:** The measured fleet indicators: startup time, rebuffer ratio, average bitrate, switch rate, failure rate.
**Usage:** "QoE metrics dashboards beat anecdotes in every tuning debate."
**Related:** QoE, telemetry

### rebuffer ratio (rebuffering ratio)
**Meaning:** Stalled time divided by total playback time, a headline QoE KPI.
**Usage:** "Rebuffer ratio above one percent is prime-time complaints territory."
**Related:** rebuffering, QoE

### startup failure rate
**Meaning:** Share of sessions failing to reach first frame despite attempts.
**Usage:** "Startup failure rate spiked on one device family; isolate by platform."
**Related:** TTFF, error codes

### playback failure rate
**Meaning:** Share of sessions ending in errors (network, DRM, decode) before completion.
**Usage:** "Playback failure rate by error code is the triage queue."
**Related:** QoE metrics, DRM errors

### average bitrate (delivered)
**Meaning:** Mean delivered rendition bitrate across sessions, a cost and quality proxy.
**Usage:** "Average bitrate fell after ladder pruning; QoE held steady."
**Related:** encoding ladder, QoE

### delivered resolution mix
**Meaning:** Percentage of viewing minutes at each resolution, showing ladder effectiveness.
**Usage:** "Delivered resolution mix reveals dead rungs nobody watches."
**Related:** encoding ladder, rendition pruning

### ladder pruning (rendition pruning)
**Meaning:** Removing rungs shown to be unused or on the convex-hull interior.
**Usage:** "Ladder pruning cut storage by a fifth with zero QoE change."
**Related:** convex hull, encoding ladder

### per-device ladder / device capability matrix
**Meaning:** Renditions conditioned on each device class's decode, DRM and display capabilities.
**Usage:** "The device capability matrix stops us shipping 4K AV1 to 2016 TVs."
**Related:** decoder capability, profile

### device fingerprinting for delivery (capability detection)
**Meaning:** Probing player/device support (codecs, DRM, HDR, MSE) to build the right manifest.
**Usage:** "Device fingerprinting for delivery must run before the master playlist."
**Related:** capability matrix, manifest personalisation

### manifest personalisation (per-session manifests)
**Meaning:** Generating a manifest tailored to a device/session's codecs, DRM and entitlements.
**Usage:** "Manifest personalisation hides rungs the device cannot play."
**Related:** device fingerprinting, master playlist

### session-based URL / tokenised segment URLs
**Meaning:** Signed, expiring segment URLs controlling access per viewer/session.
**Usage:** "Tokenised segment URLs stop casual hotlinking of the catalogue."
**Related:** cache key, signed cookies/URLs

### signed cookies (CDN authorisation)
**Meaning:** Cookie-based CDN access tokens validated at the edge per session.
**Usage:** "Signed cookies authorise HLS segments without rewriting every URL."
**Related:** tokenised URLs, CDN auth

### geo-IP routing (delivery)
**Meaning:** Directing viewers to regional origins/CDNs and enforcing territory catalogues by IP location.
**Usage:** "Geo-IP routing mistakes put oceans between viewers and bits."
**Related:** PoP, territory rights

### anycast delivery
**Meaning:** Routing users to the nearest CDN edge via shared-IP anycast announcements.
**Usage:** "Anycast makes the nearest PoP the default path."
**Related:** PoP, geo-IP routing

### latency-based routing (measured)
**Meaning:** Selecting edges/origins by measured RTT and throughput rather than geography alone.
**Usage:** "Latency-based routing beat pure geo routing on satellite-heavy regions."
**Related:** RTT, edge selection

### multi-CDN steering (CDN selector)
**Meaning:** Choosing among CDNs per session/request by cost, health and capacity.
**Usage:** "Multi-CDN steering shifts load off a failing provider in minutes."
**Related:** CDN, failover

### CDN failover
**Meaning:** Automatic movement of traffic to alternate CDNs/origins when primary delivery degrades.
**Usage:** "CDN failover drills found the stale DNS nobody owned."
**Related:** multi-CDN steering, health checks

### health checking (delivery endpoints)
**Meaning:** Probing manifests/segments/origins to detect and route around failures.
**Usage:** "Health checking on real segment URLs catches what ping cannot."
**Related:** origin, CDN failover

### origin capacity / origin shielding cost trade-off
**Meaning:** Balancing shield cache size/CPU against origin egress during spikes.
**Usage:** "Origin capacity planning is premiere insurance, priced in advance."
**Related:** origin shield, cache hit ratio

### egress cost (delivery economics)
**Meaning:** Data-transfer fees paid to emit video bytes to viewers, the dominant streaming cost.
**Usage:** "Egress cost is why per-title encoding pays for itself."
**Related:** bitrate, encoding ladder

### bitrate cost per viewing hour
**Meaning:** Delivery cost attributed to a title/session from average bitrate and viewing time.
**Usage:** "Bitrate cost per viewing hour focuses ladder debates nicely."
**Related:** egress cost, average bitrate

### last-mile network variability
**Meaning:** Viewer-side bandwidth fluctuation (Wi-Fi, mobile) ABR and buffers must absorb.
**Usage:** "Last-mile variability, not the CDN, causes most stalls."
**Related:** ABR heuristics, buffer health

### mid-roll / pre-roll delivery (ads in stream)
**Meaning:** Ad segments inserted into playback requiring manifest signalling and seamless switching.
**Usage:** "Mid-roll delivery quality mismatches announce themselves instantly."
**Related:** SSAI, ad insertion

### server-side ad insertion (SSAI) delivery
**Meaning:** Ads stitched server-side into the stream/manifests for consistent measurement and ad blocking resistance.
**Usage:** "Server-side ad insertion made mid-rolls frame-accurate everywhere."
**Related:** SCTE-35, manifest, ad markers

### client-side ad insertion (CSAI)
**Meaning:** Player-side ad stitching where the app fetches and plays ads itself.
**Usage:** "Client-side ad insertion is flexible but ad-blockable and chattery."
**Related:** SSAI, VAST/VMAP concepts

### ad decisioning integration points
**Meaning:** SSP/ ad-server calls timing, targeting and creative delivery around content playback.
**Usage:** "Ad decisioning latency eats directly into startup budgets."
**Related:** SSAI, pre-roll

### live event scaling (delivery surge planning)
**Meaning:** Preparing CDN, origin and licence capacity for concentrated concurrent audiences.
**Usage:** "Live event scaling starts weeks before kick-off, not at kick-off."
**Related:** CDN, origin shield, cache warming

### concurrent viewers (peak capacity)
**Meaning:** Simultaneous sessions the delivery system is engineered and licensed to sustain.
**Usage:** "Peak concurrent viewers set every capacity number in the budget."
**Related:** live event scaling, egress cost

### viewer drop-off / abandonment (QoE link)
**Meaning:** Viewers quitting during long startups or stalls, quantified by exit timing.
**Usage:** "Viewer abandonment curves justify the startup-latency budget line."
**Related:** QoE, startup latency

### telemetry (playback telemetry/beacons)
**Meaning:** Player events (startup, stalls, switches, errors) beaconed to analytics for QoE measurement.
**Usage:** "Playback telemetry turns 'it feels slow' into a ranked bug list."
**Related:** QoE metrics, getStats

### heartbeat beacons (player)
**Meaning:** Periodic player pings reporting state during long playback sessions.
**Usage:** "Heartbeat beacons separate network death from player crash."
**Related:** telemetry, QoE

### CDN logging / edge logs
**Meaning:** Per-request edge logs analysed for hit ratios, errors, latency and abuse.
**Usage:** "Edge logs found the one bad PoP poisoning a region."
**Related:** CDN, cache hit ratio

### request collapsing (origin request coalescing)
**Meaning:** Merging concurrent cache misses for the same object into one upstream fetch.
**Usage:** "Request collapsing protects origins at cold-start stampedes."
**Related:** origin shield, cache miss

### thundering herd (cache stampede)
**Meaning:** Many edges/users requesting the same uncached object simultaneously, overwhelming origin.
**Usage:** "The thundering herd at a season drop taught us about request collapsing."
**Related:** request collapsing, cache warming

### stale-while-revalidate (manifests/segments)
**Meaning:** Serving cached copies immediately while refreshing asynchronously where freshness allows.
**Usage:** "Stale-while-revalidate suits catalogues; never live playlists."
**Related:** TTL, manifest caching

### manifest caching rules
**Meaning:** Short TTLs/validators for live manifests; longer for VOD, always per delivery intent.
**Usage:** "Manifest caching of thirty seconds added thirty seconds of live delay."
**Related:** TTL, media playlist

### segment caching rules
**Meaning:** Long/immutable caching for VOD segments; URL-versioned or windowed caching for live.
**Usage:** "Segment caching immutability is an asset-versioning discipline."
**Related:** TTL, live window

### immutable segments / versioned URLs
**Meaning:** Segments never changed at an URL, allowing indefinite edge caching with new URLs for new versions.
**Usage:** "Immutable segments make CDNs boring in the best way."
**Related:** segment caching, cache key

### purging / invalidation (CDN)
**Meaning:** Removing or refreshing cached objects after corrections, re-encodes or rights changes.
**Usage:** "Invalidation queues are part of the takedown runbook, not an afterthought."
**Related:** edge cache, origin

### purge latency / propagation
**Meaning:** Time for an invalidation to reach all edges, during which stale content may still serve.
**Usage:** "Purge latency decides how fast a wrong thumbnail disappears globally."
**Related:** invalidation, CDN

### offline delivery optimisation (downloads)
**Meaning:** Segment/rendition selection, resume and licence rules making offline viewing reliable.
**Usage:** "Offline delivery optimisation is mostly resumable ranges and honest expiry."
**Related:** persistent licence, range requests

### resumable downloads (media)
**Meaning:** Restarting interrupted segment/file transfers from byte offsets instead of scratch.
**Usage:** "Resumable downloads salvage downloads on ferry Wi-Fi."
**Related:** range requests, offline playback

### adaptive bitrate for audio-only sessions
**Meaning:** Audio ladder selection for background/screen-off playback with its own QoE expectations.
**Usage:** "Audio-only sessions need their own ladder start points."
**Related:** audio ladder, ABR heuristics

### background playback delivery
**Meaning:** Continuing audio (or video) when the app/screen leaves foreground, within platform rules.
**Usage:** "Background playback delivery lives under DRM and OS policy constraints."
**Related:** offline playback, audio-only

### picture-in-picture delivery considerations
**Meaning:** Playback continuing in a floating window, influencing buffer and bitrate choices.
**Usage:** "PiP sessions still count in every QoE metric."
**Related:** playback buffer, telemetry

### casting delivery (to TV devices)
**Meaning:** Handing playback (and DRM/session state) from phone to TV receivers with their own constraints.
**Usage:** "Casting delivery renegotiates everything: codec, DRM, HDR."
**Related:** HDCP, DRM, device capability

### DRM licence prefetching (delivery optimisation)
**Meaning:** Fetching licences during buffering/startup so key waits do not stall first frames.
**Usage:** "DRM licence prefetching hid a 400 ms exchange beautifully."
**Related:** licence acquisition latency, startup

### first-segment sizing (fast start)
**Meaning:** Making the first playable segment/fragment small enough for quick first frames.
**Usage:** "First-segment sizing is the cheapest startup-latency win available."
**Related:** TTFF, CMAF chunk

### thumbnail / poster preloading
**Meaning:** Loading preview imagery instantly so perceived startup precedes video bytes.
**Usage:** "Poster preloading makes startup feel instant even on slow links."
**Related:** TTFF, storyboard

### QoE A/B testing (player tuning)
**Meaning:** Experimenting with ABR/buffer/startup parameters against control cohorts measured on QoE.
**Usage:** "QoE A/B testing stopped three years of tuning-by-opinion."
**Related:** ABR heuristics, QoE metrics

### metrics cardinality (telemetry hygiene)
**Meaning:** Controlling dimension explosion in playback telemetry so aggregates stay meaningfully analysable.
**Usage:** "Metrics cardinality discipline saved the QoE dashboard from itself."
**Related:** telemetry, QoE metrics

### regional QoE variation
**Meaning:** Performance differences by geography/network that global averages conceal.
**Usage:** "Regional QoE variation pointed at one transit provider."
**Related:** QoE metrics, geo routing

### device-fleet QoE variation
**Meaning:** Quality differences across device models/OS versions hiding platform-specific defects.
**Usage:** "Device-fleet QoE variation isolated the faulty hardware decoder."
**Related:** QoE metrics, capability matrix

### bitrate efficiency (delivery sense)
**Meaning:** Visual quality delivered per egress bit, optimised via codecs and ladders.
**Usage:** "Bitrate efficiency gains fund the whole premium tier."
**Related:** VMAF, per-title encoding

### carbon / cost per stream (efficiency framing)
**Meaning:** Energy and monetary cost per viewing session used to justify efficiency work.
**Usage:** "Cost per stream framed the AV1 migration better than any quality chart."
**Related:** egress cost, bitrate efficiency

### peak shaving (live delivery)
**Meaning:** Techniques (pre-warming, multi-CDN, shields, lower live start rungs) flattening origin/edge spikes.
**Usage:** "Peak shaving for the final turned a capacity crisis into a non-event."
**Related:** live event scaling, origin shield

### start-rung selection (first rendition)
**Meaning:** The initial rendition a player starts at, balancing instant playback against immediate quality.
**Usage:** "Start-rung selection too high caused the startup stalls we blamed on CDNs."
**Related:** TTFF, ABR heuristics

### fast start (player optimisation)
**Meaning:** Conservative initial rendition and small first fragments to reach frames quickly, then ramp up.
**Usage:** "Fast start then ramp is how broadcasters fake instant 4K."
**Related:** start-rung selection, upswitch

### ramp-up (quality ramp after start)
**Meaning:** Gradual rendition increases after playback stabilises under ABR control.
**Usage:** "Quality ramp-up over twenty seconds is invisible; instant 4K starts are not."
**Related:** upswitch, ABR heuristics

### seek latency (delivery)
**Meaning:** Delay after a seek request until frames at the new position present.
**Usage:** "Seek latency is segment alignment plus first-chunk size."
**Related:** GOP alignment, segment

### trick-play delivery
**Meaning:** Serving thumbnails/keyframe streams for scrubbing without downloading full renditions.
**Usage:** "Trick-play delivery over storyboard tiles feels free."
**Related:** storyboard, I-frame trick mode

### catch-up TV delivery concepts
**Meaning:** Delivering recent broadcast windows via sliding/DVR manifests with rights expiry.
**Usage:** "Catch-up TV delivery is a licensing window rendered as a playlist."
**Related:** DVR window, sliding window

### restart TV / start-over delivery
**Meaning:** Letting viewers restart a live programme from its beginning via windowed segments.
**Usage:** "Restart TV delivery needs the full event playlist retained."
**Related:** event playlist, DVR window

