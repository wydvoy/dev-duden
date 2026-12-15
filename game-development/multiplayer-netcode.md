### client-server authority
**Meaning:** The designation of which client or the server has the authoritative control over a game entity or state; prevents desync and cheating.
**Usage:** "The server is the authority on player health; the client sends commands and the server applies damage."
**Related:** server authoritative, client prediction, state replication, desync

### rollback netcode
**Meaning:** A networking technique that simulates past inputs to locally predict gameplay; when new state arrives, the simulation is rolled back and re-run from a consistent snapshot.
**Usage:** "Rollback netcode reduces perceived latency; the player's actions feel responsive even on high ping."
**Related:** prediction, interpolation, rollback, latency compensation

### lag compensation
**Meaning:** A server-side technique that re-simulates player actions at the time they were fired, using the client's state at that moment; reduces hit registration complaints.
**Usage:** "Lag compensation rewinds the game state; the shot registers if it would have hit at the original time."
**Related:** time rewinding, hit registration, client snapshot, server authority

### prediction / reconciliation
**Meaning:** Client-side prediction of own actions (movement, shooting) to maintain responsiveness; reconciliation corrects the simulation when server state differs.
**Usage:** "Player movement is predicted locally; when the server corrects, the position snaps back smoothly."
**Related:** client-side prediction, correction, jitter, snap-back

### interpolation
**Meaning:** Smoothing incoming state updates between discrete ticks; prevents jerky movement for remote players.
**Usage:** "Interpolation between snapshot frames makes the enemy unit move smoothly across the screen."
**Related:** tick rate, snapshot, lerp, frame smoothing

### tick rate
**Meaning:** The frequency (Hz) at which the server processes game logic and updates state; higher tick = more responsive but more CPU.
**Usage:** "We increased the server tick rate to 64Hz; player movement feels more responsive."
**Related:** update loop, server load, frame pacing, simulation rate

### replication
**Meaning:** The automated synchronization of selected variables (health, position, ammo) from server to connected clients.
**Usage:** "Replication of health and ammo ensures all clients see the same resources; unreliable UDP is used for position."
**Related:** delta compression, channel, reliable/unreliable, state sync

### desync
**Meaning:** A divergence between the client's simulated state and the server's authoritative state; causes gameplay desynchronization.
**Usage:** "Desync occurs when the client's prediction diverges from the server; the player sees themselves warping."
**Related:** state divergence, correction, rollback, desync protection

### cheating / anti-cheat
**Meaning:** Techniques and systems to detect and prevent unauthorized modification of game data or behavior; server-side validation is key.
**Usage:** "Anti-cheat hooks the client's render loop and validates position updates against the server."
**Related:** server validation, memory protection, heuristic detection, ban waves

---
### authoritative server (server authority model)
**Meaning:** The server owns the true simulation state; clients send inputs and display results, never deciding outcomes themselves.
**Usage:** "Authoritative server model: the client asks to shoot, the server decides if it hit."
**Related:** client-server authority, server validation, trusted simulation, replication

### client prediction (local prediction)
**Meaning:** The client simulates its own inputs immediately for responsiveness, then reconciles when the server's authoritative state arrives.
**Usage:** "Client prediction makes movement instant; reconciliation fixes the disagreements."
**Related:** prediction/reconciliation, rollback, input delay, server correction

### server reconciliation (state correction)
**Meaning:** Comparing predicted state against the authoritative snapshot and smoothly correcting errors back on track.
**Usage:** "Reconciliation snaps us back 5 cm after the door collision; smooth it over 100 ms."
**Related:** prediction, desync, rubber-banding, snapshot correction

### input delay (input buffering for rollback)
**Meaning:** Deliberately delaying local inputs by a few frames so remote inputs can arrive in time, trading latency for smoothness in rollback netcode.
**Usage:** "Two frames of input delay hides most rollback jitter at 60 fps."
**Related:** rollback netcode, frame delay, prediction window, GGPO-style delay

### rollback window (rollback horizon)
**Meaning:** How many past frames the simulation can rewind and resimulate when a late remote input arrives.
**Usage:** "Rollback window of 8 frames covers our matchmaking ping band; beyond that we resync."
**Related:** rollback netcode, input delay, resimulation, prediction horizon

### lag compensation (rewind hit detection)
**Meaning:** Rewinding other players to the shooter's perceived time position when validating hits, compensating for their latency.
**Usage:** "Lag compensation rewinds the target 120 ms; without it shots miss visibly moving players."
**Related:** server rewind, hit validation, latency, favor-the-shooter

### favor-the-shooter (lag comp bias)
**Meaning:** A lag compensation policy trusting the shooter's view, so hits register as seen by the attacker despite latency.
**Usage:** "Favor-the-shooter feels fair to the attacker but rage-inducing to the victim; tune the rewind cap."
**Related:** lag compensation, rewind limits, hit validation, fairness tuning

### interpolation delay (remote entity buffering)
**Meaning:** Rendering remote entities slightly in the past (one or two snapshots old) so their motion plays smoothly between updates.
**Usage:** "Interpolation delay of 100 ms smooths enemy movement at the cost of shooting at ghosts."
**Related:** interpolation, snapshot buffer, entity smoothing, extrapolation cutoff

### extrapolation (dead reckoning beyond snapshots)
**Meaning:** Predicting an entity's continued motion past its last snapshot when updates stop arriving, usually capped by time.
**Usage:** "Extrapolation beyond 250 ms looks drunk; freeze velocity instead and blend to idle."
**Related:** interpolation, dead reckoning, snapshot loss, velocity prediction

### snapshot (state snapshot, delta snapshot)
**Meaning:** A timestamped full or compressed copy of replicated state sent server-to-client each tick.
**Usage:** "Snapshots at 20 Hz with delta compression keep bandwidth sane for 64 players."
**Related:** replication, delta compression, baselines, tick rate

### delta compression (state delta encoding)
**Meaning:** Sending only what changed since a baseline snapshot, using acknowledgments to know what the client already has.
**Usage:** "Delta compression against the last acked baseline cut our bandwidth by 70 percent."
**Related:** snapshot baselines, bitpacking, ack-based deltas, replication cost

### tick rate (simulation rate vs send rate)
**Meaning:** How often the server simulates (tick) versus how often it sends updates (send rate); they need not match.
**Usage:** "Tick rate is 60 but send rate 20; higher ticks cost CPU without improving remote smoothness."
**Related:** interpolation, server frame time, simulation step, fixed timestep

### fixed timestep simulation (deterministic step)
**Meaning:** Advancing gameplay in identical fixed increments regardless of frame rate, required for prediction and rollback determinism.
**Usage:** "Fixed timestep at 60 Hz is why rollback resimulation matches the original frames."
**Related:** determinism, accumulator, frame-independent physics, rollback

### determinism (deterministic lockstep)
**Meaning:** Identical inputs producing identical results on every machine, the foundation of lockstep and rollback networking.
**Usage:** "Float nondeterminism desynced the lockstep match at minute twelve; switch to fixed-point."
**Related:** lockstep, fixed-point math, input-only networking, sync fingerprints

### lockstep netcode (input-delay lockstep)
**Meaning:** Networking that synchronizes only player inputs each step, letting every peer simulate identically; no rollbacks, just waiting.
**Usage:** "Lockstep suits the RTS: tiny bandwidth, but one laggy player stalls everyone."
**Related:** determinism, input delay, RTS networking, turn-based sync

### peer-to-peer (P2P) networking
**Meaning:** Clients connecting directly to each other (or a host player) without a dedicated server, with trust and NAT implications.
**Usage:** "P2P saves server bills but the host player gets host advantage and sees IPs."
**Related:** host migration, NAT traversal, listen server, trust model

### listen server (host-player server)
**Meaning:** A server run by one player's machine, combining client and authority roles, common in co-op.
**Usage:** "Listen server works for co-op nights; competitive needs the dedicated box."
**Related:** peer-to-peer, host migration, dedicated server, host advantage

### dedicated server (authoritative remote server)
**Meaning:** A server-only process with no rendering, simulating authoritatively for all connected clients.
**Usage:** "Dedicated servers at 128-tick removed host advantage entirely."
**Related:** authoritative server, listen server, server hosting, tick rate

---
### interest management (replication relevance)
**Meaning:** Sending each client only entities near or relevant to them, cutting bandwidth and CPU in large worlds.
**Usage:** "Interest management by grid cell means a player only replicates the market district."
**Related:** replication, relevancy radius, spatial partitioning, bandwidth

### replication graph / dormancy (sleeping replicated actors)
**Meaning:** Frequently static or far actors lowered to dormant replication, waking only when relevant state changes.
**Usage:** "Dormant props wake on damage; dormant replication slashed idle bandwidth."
**Related:** interest management, actor dormancy, relevancy, wake conditions

### actor / entity replication (property replication)
**Meaning:** Mirroring server-owned objects and their properties to clients, with change notification driving updates.
**Usage:** "Health replicates as a property; the HUD updates on change events, not polling."
**Related:** replication, property notify, state sync, replication conditions

### RPC (remote procedure call)
**Meaning:** Calling a function on a remote peer (server RPC for requests, client RPC for notifications) over the network transport.
**Usage:** "The fire RPC goes client-to-server; the server validates ammo before the client RPC confirms."
**Related:** server validation, reliable channels, gameplay events, replication

### reliable vs unreliable channels (ordered delivery)
**Meaning:** Reliable ordered messages are guaranteed and sequenced; unreliable ones may drop or arrive late, suited to frequent state.
**Usage:** "Hit confirmations ride the reliable channel; movement snapshots stay unreliable."
**Related:** RPC, UDP, packet loss, sequencing

### packet loss, jitter, and latency (connection quality)
**Meaning:** The three network impairments: dropped packets, variable delay, and propagation delay, each handled differently by netcode.
**Usage:** "Jitter spikes more than raw latency; our interpolation buffer needs to absorb it."
**Related:** interpolation delay, ping, packet ordering, loss concealment

### ping / RTT (round-trip time)
**Meaning:** Time for a packet to reach the server and its reply to return, the headline latency number players see.
**Usage:** "RTT at 180 ms pushes us past the rollback window; widen input delay or accept resyncs."
**Related:** latency, lag compensation, matchmaking ping thresholds

### bandwidth budget (network throughput per client)
**Meaning:** The bytes-per-second limit per connection, planned across entity count, update rate, and compression.
**Usage:** "Bandwidth budget of 64 kbps per client forced delta compression everywhere."
**Related:** delta compression, interest management, send rate, bitpacking

### bitpacking (packed replicated values)
**Meaning:** Encoding replicated values in minimal bits (quantized positions, flags as bits) to shrink packets.
**Usage:** "Bitpacking rotations to 10 bits saved more than the delta system did."
**Related:** quantization, delta compression, bandwidth budget

### quantization (network value compression)
**Meaning:** Rounding replicated floats to coarser steps (centimeters, degrees) that fit in fewer bits without visible error.
**Usage:** "Quantize positions to centimeters; millimeter precision is invisible and expensive."
**Related:** bitpacking, replication precision, error tolerance

### sequence numbers and packet ordering (snapshot acknowledgment)
**Meaning:** Monotonic packet IDs letting receivers order, drop stale packets, and ack baselines for delta compression.
**Usage:** "Sequence numbers flush out-of-order snapshots; stale ones were corrupting interpolation."
**Related:** delta compression baselines, packet loss, ordering guarantees

### rubber-banding (catch-up correction)
**Meaning:** Visible snapping or speeding of a predicted entity when server state corrects it, named for stretchy-toy motion.
**Usage:** "Rubber-banding on stair edges; reconcile over 150 ms instead of instant snap."
**Related:** reconciliation, interpolation, correction smoothing, desync

### teleporting / warping (correction snap)
**Meaning:** Instant position correction when error exceeds the smoothing tolerance, trading a pop for correct placement.
**Usage:** "Warping only beyond 2 meters of error; smaller errors blend out invisibly."
**Related:** reconciliation smoothing, rubber-banding, error thresholds

### spawn protection / spawn state sync (initial replication)
**Meaning:** The initial full-state transfer when a client joins or spawns, including baselines later deltas build on.
**Usage:** "Spawn state sync sends the whole district; late joiners watch a loading bar for it."
**Related:** snapshot baselines, initial replication, late join, seamless travel

### late join / join in progress (mid-match joining)
**Meaning:** Joining a running session and receiving a synthesized current state rather than replaying from the start.
**Usage:** "Late join rebuilds inventory from the server snapshot; replaying events took forever."
**Related:** spawn state sync, session migration, state reconstruction

### host migration (server handoff)
**Meaning:** Promoting another peer to authority when the host leaves, transferring simulation state mid-session.
**Usage:** "Host migration paused the co-op for three seconds; state transfer was the whole cost."
**Related:** listen server, peer-to-peer, session continuity, authority transfer

### NAT traversal (NAT punching, relay fallback)
**Meaning:** Techniques (hole punching, relays, UPnP) letting peers connect through home-router NAT, or falling back to servers/relays.
**Usage:** "NAT traversal fails for symmetric NAT; relay fallback is the safety net."
**Related:** peer-to-peer, relay servers, connection setup, STUN/TURN-style relays

### relay server (connection relay)
**Meaning:** An intermediary forwarding traffic between peers that cannot connect directly, adding latency for connectivity.
**Usage:** "Relay servers fixed the dorm-room connections; ping cost us 20 ms."
**Related:** NAT traversal, dedicated server, latency trade-off, TURN relays

---
### server validation (input validation)
**Meaning:** The server re-checking every client claim (position, fire rate, damage) against rules and plausibility before accepting it.
**Usage:** "Server validation caps fire rate at the weapon spec; speedhackers just argue with physics now."
**Related:** anti-cheat, authoritative server, plausibility checks, movement validation

### movement validation / speed checks (anti-speedhack)
**Meaning:** Server-side checks that traveled distance matches permitted velocity over time, rejecting teleport-cheat claims.
**Usage:** "Movement validation uses swept volumes per tick; the fly hack dies at the first wall."
**Related:** server validation, plausibility, physics authority, kick thresholds

### hit validation (server-side hit confirmation)
**Meaning:** The server confirming hits with its own simulation and name/identity checks, rather than trusting client hit reports.
**Usage:** "Hit validation traces from the server's rewound positions; wallhack shots through geometry fail."
**Related:** lag compensation, server authority, shot validation, anti-cheat

### anti-cheat telemetry (behavioral detection signals)
**Meaning:** Client and server signals (aim patterns, input timing, memory integrity) fed to heuristic or ML detection systems.
**Usage:** "Anti-cheat telemetry flagged the snap-aim pattern; humans reviewed before any ban."
**Related:** server validation, ban waves, heuristic detection, integrity checks

### integrity checks (client tamper detection)
**Meaning:** Verifying game binaries, loaded modules, and memory haven't been modified to gain advantage.
**Usage:** "Integrity checks caught the injected overlay modifying the render loop."
**Related:** anti-cheat telemetry, memory protection, kernel anti-cheat debates, bans

### ban waves (periodic enforcement sweeps)
**Meaning:** Batch bans executed periodically to delay cheat-developer feedback and catch accounts in bulk.
**Usage:** "Ban waves land quarterly; instant bans just teach cheat makers what tripped them."
**Related:** anti-cheat telemetry, enforcement policy, detection delay

### shadow ban / silent flagging (covert enforcement)
**Meaning:** Restricting flagged cheaters' matches or accounts without telling them, gathering more evidence and ruining their queues quietly.
**Usage:** "Shadow ban puts flagged accounts in cheater-only lobbies; they never learn why."
**Related:** ban waves, telemetry, enforcement, false-positive risk

### matchmaking based on ping (latency-aware matchmaking)
**Meaning:** Preferring low-ping opponents and servers so netcode assumptions (rollback windows, lag comp) hold.
**Usage:** "Ping-based matchmaking caps most matches under 80 ms; rollback stays smooth."
**Related:** RTT, rollback window, server region selection, skill-based matchmaking

### region / datacenter selection (server region routing)
**Meaning:** Choosing the physically nearest datacenter (or letting players pick) to minimize baseline latency.
**Usage:** "Region routing puts EU players on Frankfurt; auto-ping picks wrong on VPNs."
**Related:** matchmaking ping, latency, datacenter placement, relay servers

### input-to-photon latency (click-to-display delay)
**Meaning:** Total delay from input to the resulting frame appearing, summing simulation, render queue, and display lag.
**Usage:** "Input-to-photon hit 50 ms with frame generation; measured with a high-speed camera."
**Related:** frame generation latency, render queue depth, vsync lag, display lag

### client-side prediction error (prediction divergence)
**Meaning:** The gap between predicted and authoritative state, monitored to tune correction smoothing and detect problems.
**Usage:** "Prediction error spiked on slopes; the ground-normal handling disagreed with the server."
**Related:** reconciliation, desync, correction thresholds, deterministic simulation

### state synchronization strategies (state sync vs input sync)
**Meaning:** The two families: send inputs and simulate everywhere (lockstep), or send authoritative state and correct (state sync).
**Usage:** "State sync scales to spectating; input sync is unbeatable for bandwidth."
**Related:** lockstep, authoritative replication, rollback, hybrid models

### spectating replication (observer sync)
**Meaning:** Replicating a match to observers, often from server snapshots or a delayed broadcast feed, without affecting simulation.
**Usage:** "Spectating replication reuses snapshots with a 30-second delay for tournament fairness."
**Related:** snapshots, delayed broadcast, observer clients, replay

### replay networking (recorded input streams)
**Meaning:** Recording inputs and seeds so matches can be re-simulated deterministically for replays, killcams, and anti-cheat review.
**Usage:** "Replay networking stores inputs only; the killcam resimulates on demand."
**Related:** determinism, input recording, killcam, anti-cheat review

### killcam (death replay reconstruction)
**Meaning:** A short reconstruction of the killer's view around your death, resimulated or replayed from recorded data.
**Usage:** "Killcam shows the rewound server view; lag comp makes it look fairer than it felt."
**Related:** replay, lag compensation, death cam, anti-cheat evidence

### network profiling (packet capture analysis)
**Meaning:** Inspecting traces (packet sizes, rates, loss) to find bandwidth hogs and replication mistakes.
**Usage:** "Network profiling showed one prop replicating transforms 60 times a second."
**Related:** bandwidth budget, replication audits, packet captures, Wireshark-style analysis

### connection quality indicators (ping / loss display)
**Meaning:** Player-facing signals of latency, jitter, and packet loss driving netcode adaptation and support diagnosis.
**Usage:** "Connection quality icons switched to red at 8 percent loss; support tickets halved."
**Related:** packet loss, jitter, adaptive quality, diagnostics

### adaptive netcode quality (bandwidth-aware adaptation)
**Meaning:** Automatically lowering send rates, update frequency, or interpolation as connection quality drops.
**Usage:** "Adaptive quality drops far-entity updates first; the gunplay stays 20 Hz."
**Related:** bandwidth budget, interest management, connection quality, graceful degradation
