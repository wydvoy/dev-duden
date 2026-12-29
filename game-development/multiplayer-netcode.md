### client-server authority
**Meaning:** The designation of which client or the server has the authoritative control over a game entity or state; prevents desync and cheating.
**Usage:** "The server is the authority on player health; the client sends commands and the server applies damage."
**Related:** server authoritative, client prediction, state replication, desync
**Plain:** A rule deciding whether a player's device or the game server has the final say over a game object or value, such as health. This keeps everyone in sync and makes cheating harder.
**Simple:** Your phone says you have full health, the game server says you were hit. The server decides, and your health drops.

### rollback netcode
**Meaning:** A networking technique that simulates past inputs to locally predict gameplay; when new state arrives, the simulation is rolled back and re-run from a consistent snapshot.
**Usage:** "Rollback netcode reduces perceived latency; the player's actions feel responsive even on high ping."
**Related:** prediction, interpolation, rollback, latency compensation
**Plain:** A networking method where your game guesses what the other player did and keeps going. When their real moves arrive, it rewinds to a known good moment and replays with the correct moves.
**Simple:** In a fighting game, your screen guesses your friend stood still. Their punch arrives late, so the game quietly rewinds a moment and replays it.

### lag compensation
**Meaning:** A server-side technique that re-simulates player actions at the time they were fired, using the client's state at that moment; reduces hit registration complaints.
**Usage:** "Lag compensation rewinds the game state; the shot registers if it would have hit at the original time."
**Related:** time rewinding, hit registration, client snapshot, server authority
**Plain:** A server method that checks a player's action using what that player saw when they acted, rather than where things are now, so delayed connections cause fewer unfair misses.
**Simple:** You shoot an enemy right on your screen, but your connection is slow. The server looks back at that moment and counts the hit.

### prediction / reconciliation
**Meaning:** Client-side prediction of own actions (movement, shooting) to maintain responsiveness; reconciliation corrects the simulation when server state differs.
**Usage:** "Player movement is predicted locally; when the server corrects, the position snaps back smoothly."
**Related:** client-side prediction, correction, jitter, snap-back
**Plain:** Your game shows the result of your own actions immediately instead of waiting for the server. If the server's version turns out different, the game corrects yours to match it.
**Simple:** You press forward and your character moves at once. The server says a wall blocked you, so you slide back to the wall.

### interpolation
**Meaning:** Smoothing incoming state updates between discrete ticks; prevents jerky movement for remote players.
**Usage:** "Interpolation between snapshot frames makes the enemy unit move smoothly across the screen."
**Related:** tick rate, snapshot, lerp, frame smoothing
**Plain:** Filling in smooth movement between the separate updates that arrive from the server, so other players don't jump from spot to spot.
**Simple:** An enemy's position arrives only now and then, but your screen glides them smoothly between those points instead of jumping.

### tick rate
**Meaning:** The frequency (Hz) at which the server processes game logic and updates state; higher tick = more responsive but more CPU.
**Usage:** "We increased the server tick rate to 64Hz; player movement feels more responsive."
**Related:** update loop, server load, frame pacing, simulation rate
**Plain:** How many times per second the server runs the game's rules and updates everything. More often feels more responsive but takes more computer work.
**Simple:** A board game referee checks every move once a second versus several times a second. More checks feel snappier but tire the referee.

### replication
**Meaning:** The automated synchronization of selected variables (health, position, ammo) from server to connected clients.
**Usage:** "Replication of health and ammo ensures all clients see the same resources; unreliable UDP is used for position."
**Related:** delta compression, channel, reliable/unreliable, state sync
**Plain:** The server automatically copying chosen values, like health, position or ammo, to every connected player's game so they all match.
**Simple:** Your friend takes damage, and both your screens show their health bar drop by the same amount.

### desync
**Meaning:** A divergence between the client's simulated state and the server's authoritative state; causes gameplay desynchronization.
**Usage:** "Desync occurs when the client's prediction diverges from the server; the player sees themselves warping."
**Related:** state divergence, correction, rollback, desync protection
**Plain:** When a player's game and the server disagree about what is happening, so the player sees something different from the real game.
**Simple:** On your screen you're standing on a bridge, but the server thinks you fell. Suddenly you pop into the river.

### cheating / anti-cheat
**Meaning:** Techniques and systems to detect and prevent unauthorized modification of game data or behavior; server-side validation is key.
**Usage:** "Anti-cheat hooks the client's render loop and validates position updates against the server."
**Related:** server validation, memory protection, heuristic detection, ban waves
**Plain:** Methods and tools that spot and block unfair changes to a game's data or behavior. Having the server double-check what players claim is the core of it.
**Simple:** A player tries to give themselves infinite coins. The game server compares their claim with its own records and refuses it.

---
### authoritative server (server authority model)
**Meaning:** The server owns the true simulation state; clients send inputs and display results, never deciding outcomes themselves.
**Usage:** "Authoritative server model: the client asks to shoot, the server decides if it hit."
**Related:** client-server authority, server validation, trusted simulation, replication
**Plain:** A setup where the server runs the true version of the game. Players only send what they pressed and show the results; they never decide what happened.
**Simple:** You press the trigger, your game asks the server, and the server alone decides whether your shot hit the target.

### client prediction (local prediction)
**Meaning:** The client simulates its own inputs immediately for responsiveness, then reconciles when the server's authoritative state arrives.
**Usage:** "Client prediction makes movement instant; reconciliation fixes the disagreements."
**Related:** prediction/reconciliation, rollback, input delay, server correction
**Plain:** Your game acts on your own button presses at once so it feels instant, then adjusts when the server's official version arrives.
**Simple:** You press jump and your character leaps immediately. A moment later the server agrees, so nothing changes on screen.

### server reconciliation (state correction)
**Meaning:** Comparing predicted state against the authoritative snapshot and smoothly correcting errors back on track.
**Usage:** "Reconciliation snaps us back 5 cm after the door collision; smooth it over 100 ms."
**Related:** prediction, desync, rubber-banding, snapshot correction
**Plain:** The game compares where it guessed things were with the server's official record, then gently moves anything that was wrong back into place.
**Simple:** Your character walked slightly into a door on your screen. The game slides you back a step to where the server says you are.

### input delay (input buffering for rollback)
**Meaning:** Deliberately delaying local inputs by a few frames so remote inputs can arrive in time, trading latency for smoothness in rollback netcode.
**Usage:** "Two frames of input delay hides most rollback jitter at 60 fps."
**Related:** rollback netcode, frame delay, prediction window, GGPO-style delay
**Plain:** Holding your own button presses back by a few frames (single pictures on screen) so the other player's presses can arrive in time. Controls feel slightly slower, but fewer corrections happen.
**Simple:** Your punch appears a blink after you press the button, but your opponent's moves arrive in time and the fight looks steady.

### rollback window (rollback horizon)
**Meaning:** How many past frames the simulation can rewind and resimulate when a late remote input arrives.
**Usage:** "Rollback window of 8 frames covers our matchmaking ping band; beyond that we resync."
**Related:** rollback netcode, input delay, resimulation, prediction horizon
**Plain:** How many recent frames (single pictures on screen) the game can rewind and replay when another player's late button press finally arrives.
**Simple:** A fighting game can rewind a few moments. A friend's slightly late punch gets fixed in; one that arrives much later is too old.

### lag compensation (rewind hit detection)
**Meaning:** Rewinding other players to the shooter's perceived time position when validating hits, compensating for their latency.
**Usage:** "Lag compensation rewinds the target 120 ms; without it shots miss visibly moving players."
**Related:** server rewind, hit validation, latency, favor-the-shooter
**Plain:** When checking a shot, the server moves other players back to where the shooter saw them at that moment, making up for the shooter's connection delay.
**Simple:** You aim at a running player on a slow connection. The server pulls them back to where you saw them and confirms the hit.

### favor-the-shooter (lag comp bias)
**Meaning:** A lag compensation policy trusting the shooter's view, so hits register as seen by the attacker despite latency.
**Usage:** "Favor-the-shooter feels fair to the attacker but rage-inducing to the victim; tune the rewind cap."
**Related:** lag compensation, rewind limits, hit validation, fairness tuning
**Plain:** A rule for delayed connections that trusts what the shooter saw, so a hit counts if it looked like a hit on the attacker's screen.
**Simple:** You duck behind a wall, then still get hit, because on the attacker's slower screen you were still standing in the open.

### interpolation delay (remote entity buffering)
**Meaning:** Rendering remote entities slightly in the past (one or two snapshots old) so their motion plays smoothly between updates.
**Usage:** "Interpolation delay of 100 ms smooths enemy movement at the cost of shooting at ghosts."
**Related:** interpolation, snapshot buffer, entity smoothing, extrapolation cutoff
**Plain:** Showing other players slightly in the past, one or two updates behind, so their movement can play smoothly between updates.
**Simple:** Your screen shows a racing car where it was a split second ago, so it moves smoothly instead of jumping ahead.

### extrapolation (dead reckoning beyond snapshots)
**Meaning:** Predicting an entity's continued motion past its last snapshot when updates stop arriving, usually capped by time.
**Usage:** "Extrapolation beyond 250 ms looks drunk; freeze velocity instead and blend to idle."
**Related:** interpolation, dead reckoning, snapshot loss, velocity prediction
**Plain:** When updates about an object stop arriving, the game keeps moving it along its last known path for a short, limited time.
**Simple:** Your friend's connection drops while they run. Their character keeps running straight for a moment, then stops.

### snapshot (state snapshot, delta snapshot)
**Meaning:** A timestamped full or compressed copy of replicated state sent server-to-client each tick.
**Usage:** "Snapshots at 20 Hz with delta compression keep bandwidth sane for 64 players."
**Related:** replication, delta compression, baselines, tick rate
**Plain:** A timestamped copy of the shared game state that the server sends to players each update, either complete or squeezed down in size.
**Simple:** Every moment, the server sends a photo-like record: where each player stands, their health and what time it was taken.

### delta compression (state delta encoding)
**Meaning:** Sending only what changed since a baseline snapshot, using acknowledgments to know what the client already has.
**Usage:** "Delta compression against the last acked baseline cut our bandwidth by 70 percent."
**Related:** snapshot baselines, bitpacking, ack-based deltas, replication cost
**Plain:** The server sends only what changed since an earlier update it knows the player received, instead of resending everything.
**Simple:** Instead of re-sending a whole class list, the teacher only says, Tom moved seats and Ana joined today.

### tick rate (simulation rate vs send rate)
**Meaning:** How often the server simulates (tick) versus how often it sends updates (send rate); they need not match.
**Usage:** "Tick rate is 60 but send rate 20; higher ticks cost CPU without improving remote smoothness."
**Related:** interpolation, server frame time, simulation step, fixed timestep
**Plain:** How often the server runs the game rules is separate from how often it sends updates to players; the two numbers can differ.
**Simple:** A chef tastes the soup every minute but only reports to the waiter every few minutes. Both happen at different paces.

### fixed timestep simulation (deterministic step)
**Meaning:** Advancing gameplay in identical fixed increments regardless of frame rate, required for prediction and rollback determinism.
**Usage:** "Fixed timestep at 60 Hz is why rollback resimulation matches the original frames."
**Related:** determinism, accumulator, frame-independent physics, rollback
**Plain:** The game moves forward in equal, fixed-size steps no matter how fast the screen draws, so replaying the same steps gives exactly the same result.
**Simple:** A board game moves one square per turn whether players think fast or slow, so replaying the moves always ends the same.

### determinism (deterministic lockstep)
**Meaning:** Identical inputs producing identical results on every machine, the foundation of lockstep and rollback networking.
**Usage:** "Float nondeterminism desynced the lockstep match at minute twelve; switch to fixed-point."
**Related:** lockstep, fixed-point math, input-only networking, sync fingerprints
**Plain:** The same inputs always produce exactly the same results on every machine. Networking methods that share only button presses, or rewind and replay, depend on this.
**Simple:** Two friends follow the same recipe card with the same ingredients, and both cakes come out exactly the same.

### lockstep netcode (input-delay lockstep)
**Meaning:** Networking that synchronizes only player inputs each step, letting every peer simulate identically; no rollbacks, just waiting.
**Usage:** "Lockstep suits the RTS: tiny bandwidth, but one laggy player stalls everyone."
**Related:** determinism, input delay, RTS networking, turn-based sync
**Plain:** A networking method where players share only their button presses each step, and every machine runs the game identically. Nothing is rewound; everyone waits for all inputs.
**Simple:** Players in a strategy game send only their orders. Everyone's game plays them the same way, but one slow player makes everyone pause.

### peer-to-peer (P2P) networking
**Meaning:** Clients connecting directly to each other (or a host player) without a dedicated server, with trust and NAT implications.
**Usage:** "P2P saves server bills but the host player gets host advantage and sees IPs."
**Related:** host migration, NAT traversal, listen server, trust model
**Plain:** Players' machines connect straight to each other, or to one player acting as host, instead of to a separate game server. This affects trust and how home routers allow connections.
**Simple:** Four friends link their consoles directly in a match, with one friend's console acting as the meeting point instead of a company server.

### listen server (host-player server)
**Meaning:** A server run by one player's machine, combining client and authority roles, common in co-op.
**Usage:** "Listen server works for co-op nights; competitive needs the dedicated box."
**Related:** peer-to-peer, host migration, dedicated server, host advantage
**Plain:** One player's machine runs the game server while that player also plays, so it acts as both a player and the referee. Common in co-op games.
**Simple:** Mia starts a co-op game on her console, and her friends join her. Her console keeps score while she plays too.

### dedicated server (authoritative remote server)
**Meaning:** A server-only process with no rendering, simulating authoritatively for all connected clients.
**Usage:** "Dedicated servers at 128-tick removed host advantage entirely."
**Related:** authoritative server, listen server, server hosting, tick rate
**Plain:** A separate machine that only runs the game server, drawing no graphics, and decides the true game state for every connected player.
**Simple:** Ten players join a match hosted on a computer in a far-off building that nobody plays on; it only keeps the official score.

---
### interest management (replication relevance)
**Meaning:** Sending each client only entities near or relevant to them, cutting bandwidth and CPU in large worlds.
**Usage:** "Interest management by grid cell means a player only replicates the market district."
**Related:** replication, relevancy radius, spatial partitioning, bandwidth
**Plain:** The server sends each player only the objects near them or that matter to them, saving network traffic and computer work in big worlds.
**Simple:** In a huge city game, your phone only hears about people on your street, not the crowds across town.

### replication graph / dormancy (sleeping replicated actors)
**Meaning:** Frequently static or far actors lowered to dormant replication, waking only when relevant state changes.
**Usage:** "Dormant props wake on damage; dormant replication slashed idle bandwidth."
**Related:** interest management, actor dormancy, relevancy, wake conditions
**Plain:** Objects that rarely change or are far away are put to sleep and stop sending updates, waking only when something about them changes.
**Simple:** A crate in the corner stays quiet with no updates until someone shoots it. Then it wakes up and starts sending changes.

### actor / entity replication (property replication)
**Meaning:** Mirroring server-owned objects and their properties to clients, with change notification driving updates.
**Usage:** "Health replicates as a property; the HUD updates on change events, not polling."
**Related:** replication, property notify, state sync, replication conditions
**Plain:** The server mirrors the objects it owns, and their values, to players' games. When a value changes, that change triggers the update.
**Simple:** A treasure chest opens on the server, and every player's screen shows its lid lift at the same time.

### RPC (remote procedure call)
**Meaning:** Calling a function on a remote peer (server RPC for requests, client RPC for notifications) over the network transport.
**Usage:** "The fire RPC goes client-to-server; the server validates ammo before the client RPC confirms."
**Related:** server validation, reliable channels, gameplay events, replication
**Plain:** Asking another machine over the network to run one of its functions: players ask the server to do things, and the server sends notices back to players.
**Simple:** You press fire, your game asks the server to shoot. The server checks your ammo, then tells your game the shot happened.

### reliable vs unreliable channels (ordered delivery)
**Meaning:** Reliable ordered messages are guaranteed and sequenced; unreliable ones may drop or arrive late, suited to frequent state.
**Usage:** "Hit confirmations ride the reliable channel; movement snapshots stay unreliable."
**Related:** RPC, UDP, packet loss, sequencing
**Plain:** Reliable messages are always delivered and arrive in order. Unreliable messages may be lost or arrive late, which is fine for frequent updates that are quickly replaced.
**Simple:** A registered letter always arrives in order, while postcards sometimes get lost, but you send new postcards every minute anyway.

### packet loss, jitter, and latency (connection quality)
**Meaning:** The three network impairments: dropped packets, variable delay, and propagation delay, each handled differently by netcode.
**Usage:** "Jitter spikes more than raw latency; our interpolation buffer needs to absorb it."
**Related:** interpolation delay, ping, packet ordering, loss concealment
**Plain:** Three network problems: lost packets (data pieces that never arrive), jitter (delay that keeps changing), and latency (the basic travel delay). Game networking handles each one differently.
**Simple:** Mailed letters: some never arrive, some arrive on uneven days, and all take a few days to travel.

### ping / RTT (round-trip time)
**Meaning:** Time for a packet to reach the server and its reply to return, the headline latency number players see.
**Usage:** "RTT at 180 ms pushes us past the rollback window; widen input delay or accept resyncs."
**Related:** latency, lag compensation, matchmaking ping thresholds
**Plain:** The time for a message to travel from your device to the server and for the reply to come back. It is the delay number players usually see.
**Simple:** You shout across a canyon and time how long until you hear the echo come back.

### bandwidth budget (network throughput per client)
**Meaning:** The bytes-per-second limit per connection, planned across entity count, update rate, and compression.
**Usage:** "Bandwidth budget of 64 kbps per client forced delta compression everywhere."
**Related:** delta compression, interest management, send rate, bitpacking
**Plain:** The planned limit on how much data per second can go to each player, divided among the number of objects, how often they update, and how much they are shrunk.
**Simple:** Each player's phone gets a small data allowance each second, so the game must decide which updates fit and squeeze them small.

### bitpacking (packed replicated values)
**Meaning:** Encoding replicated values in minimal bits (quantized positions, flags as bits) to shrink packets.
**Usage:** "Bitpacking rotations to 10 bits saved more than the delta system did."
**Related:** quantization, delta compression, bandwidth budget
**Plain:** Storing shared game values in as few bits (the tiny on/off units of data) as possible, such as rounded positions or yes/no flags, so each network message is smaller.
**Simple:** Instead of writing yes or no in full on a form, you tick one tiny box, fitting many answers onto a single small card.

### quantization (network value compression)
**Meaning:** Rounding replicated floats to coarser steps (centimeters, degrees) that fit in fewer bits without visible error.
**Usage:** "Quantize positions to centimeters; millimeter precision is invisible and expensive."
**Related:** bitpacking, replication precision, error tolerance
**Plain:** Rounding precise game numbers to coarser steps, like whole centimeters or degrees, so they take less space to send, without any difference players can see.
**Simple:** Instead of saying a runner is at 12.3487 meters, you say about 12.35. Nobody watching can tell the difference.

### sequence numbers and packet ordering (snapshot acknowledgment)
**Meaning:** Monotonic packet IDs letting receivers order, drop stale packets, and ack baselines for delta compression.
**Usage:** "Sequence numbers flush out-of-order snapshots; stale ones were corrupting interpolation."
**Related:** delta compression baselines, packet loss, ordering guarantees
**Plain:** Each network message gets a number that always goes up. The receiver uses it to put messages in order, throw away old ones, and confirm which earlier update it already has.
**Simple:** Pages of a letter are numbered. If page seven arrives after page nine, you know it's old and set it aside.

### rubber-banding (catch-up correction)
**Meaning:** Visible snapping or speeding of a predicted entity when server state corrects it, named for stretchy-toy motion.
**Usage:** "Rubber-banding on stair edges; reconcile over 150 ms instead of instant snap."
**Related:** reconciliation, interpolation, correction smoothing, desync
**Plain:** Visible snapping or speeding of a character when the server corrects where the game had guessed it was. The name comes from the stretchy motion of a rubber band.
**Simple:** You run forward on a laggy connection, then get yanked backward to where you were a moment ago, like a rubber band snapping.

### teleporting / warping (correction snap)
**Meaning:** Instant position correction when error exceeds the smoothing tolerance, trading a pop for correct placement.
**Usage:** "Warping only beyond 2 meters of error; smaller errors blend out invisibly."
**Related:** reconciliation smoothing, rubber-banding, error thresholds
**Plain:** When a guessed position is too far off to fix smoothly, the game jumps the object straight to the correct spot. It looks jarring, but ends up in the right place.
**Simple:** Your character is way off from where the server says, so the game instantly pops you to the right place instead of sliding.

### spawn protection / spawn state sync (initial replication)
**Meaning:** The initial full-state transfer when a client joins or spawns, including baselines later deltas build on.
**Usage:** "Spawn state sync sends the whole district; late joiners watch a loading bar for it."
**Related:** snapshot baselines, initial replication, late join, seamless travel
**Plain:** When a player joins or appears in a game, they first get the complete current state. Later updates then only describe changes from that starting point.
**Simple:** Joining a board game halfway, a friend first shows you the whole board. After that, they just tell you each new move.

### late join / join in progress (mid-match joining)
**Meaning:** Joining a running session and receiving a synthesized current state rather than replaying from the start.
**Usage:** "Late join rebuilds inventory from the server snapshot; replaying events took forever."
**Related:** spawn state sync, session migration, state reconstruction
**Plain:** Joining a game already in progress and getting a ready-made picture of the current state, instead of replaying everything since the start.
**Simple:** You join a soccer match at halftime and are simply told the score and where everyone stands, not every earlier kick.

### host migration (server handoff)
**Meaning:** Promoting another peer to authority when the host leaves, transferring simulation state mid-session.
**Usage:** "Host migration paused the co-op for three seconds; state transfer was the whole cost."
**Related:** listen server, peer-to-peer, session continuity, authority transfer
**Plain:** When the player hosting the game leaves, another player's machine is promoted to take over and receives the game's current state, so the match continues.
**Simple:** The friend running the game leaves mid-match. Another friend's console takes over and everyone keeps playing without starting over.

### NAT traversal (NAT punching, relay fallback)
**Meaning:** Techniques (hole punching, relays, UPnP) letting peers connect through home-router NAT, or falling back to servers/relays.
**Usage:** "NAT traversal fails for symmetric NAT; relay fallback is the safety net."
**Related:** peer-to-peer, relay servers, connection setup, STUN/TURN-style relays
**Plain:** Ways to let players' machines connect directly even though home routers usually block unexpected incoming connections. If that fails, traffic goes through a server instead.
**Simple:** Two friends' home internet boxes block direct calls, so the game tries tricks to connect them, and if those fail, uses a go-between.

### relay server (connection relay)
**Meaning:** An intermediary forwarding traffic between peers that cannot connect directly, adding latency for connectivity.
**Usage:** "Relay servers fixed the dorm-room connections; ping cost us 20 ms."
**Related:** NAT traversal, dedicated server, latency trade-off, TURN relays
**Plain:** A machine in the middle that passes traffic between players who can't connect directly. It makes the connection possible but adds delay.
**Simple:** Two people who can't talk directly pass notes through a friend in the middle. It works, but takes a bit longer.

---
### server validation (input validation)
**Meaning:** The server re-checking every client claim (position, fire rate, damage) against rules and plausibility before accepting it.
**Usage:** "Server validation caps fire rate at the weapon spec; speedhackers just argue with physics now."
**Related:** anti-cheat, authoritative server, plausibility checks, movement validation
**Plain:** The server re-checks every claim a player's game makes, such as position, firing speed or damage, against the rules and common sense before accepting it.
**Simple:** A player's game says they fired a hundred shots in one second. The server knows that's impossible and ignores the claim.

### movement validation / speed checks (anti-speedhack)
**Meaning:** Server-side checks that traveled distance matches permitted velocity over time, rejecting teleport-cheat claims.
**Usage:** "Movement validation uses swept volumes per tick; the fly hack dies at the first wall."
**Related:** server validation, plausibility, physics authority, kick thresholds
**Plain:** The server checks that the distance a player moved matches how fast they are allowed to move over that time, and rejects claims of impossible jumps.
**Simple:** A player's game claims they crossed the whole map in one second. The server knows walking takes much longer and rejects it.

### hit validation (server-side hit confirmation)
**Meaning:** The server confirming hits with its own simulation and name/identity checks, rather than trusting client hit reports.
**Usage:** "Hit validation traces from the server's rewound positions; wallhack shots through geometry fail."
**Related:** lag compensation, server authority, shot validation, anti-cheat
**Plain:** The server confirms hits by running its own version of the game and checking who was involved, instead of trusting a player's report that they hit someone.
**Simple:** A player's game says, I hit Sam. The server replays the moment itself and only counts the hit if the shot really reached Sam.

### anti-cheat telemetry (behavioral detection signals)
**Meaning:** Client and server signals (aim patterns, input timing, memory integrity) fed to heuristic or ML detection systems.
**Usage:** "Anti-cheat telemetry flagged the snap-aim pattern; humans reviewed before any ban."
**Related:** server validation, ban waves, heuristic detection, integrity checks
**Plain:** Signals from players' games and from the server, such as aiming patterns, button timing and whether the game's memory has been altered, fed into rules or trained models that spot cheaters.
**Simple:** The game notices one player's aim snaps perfectly onto heads every time, far faster than any person, and marks them for review.

### integrity checks (client tamper detection)
**Meaning:** Verifying game binaries, loaded modules, and memory haven't been modified to gain advantage.
**Usage:** "Integrity checks caught the injected overlay modifying the render loop."
**Related:** anti-cheat telemetry, memory protection, kernel anti-cheat debates, bans
**Plain:** Checking that a game's program files, the extra pieces it loads, and its memory haven't been changed to give someone an unfair advantage.
**Simple:** Before a match, the game compares its files with a known good copy, like checking a seal on a jar hasn't been broken.

### ban waves (periodic enforcement sweeps)
**Meaning:** Batch bans executed periodically to delay cheat-developer feedback and catch accounts in bulk.
**Usage:** "Ban waves land quarterly; instant bans just teach cheat makers what tripped them."
**Related:** anti-cheat telemetry, enforcement policy, detection delay
**Plain:** Banning many cheaters at once at set times, instead of right away, so cheat makers can't quickly tell what was detected, and many accounts are caught together.
**Simple:** A game quietly notes cheaters for weeks, then bans hundreds of them on one day, so nobody knows which trick gave them away.

### shadow ban / silent flagging (covert enforcement)
**Meaning:** Restricting flagged cheaters' matches or accounts without telling them, gathering more evidence and ruining their queues quietly.
**Usage:** "Shadow ban puts flagged accounts in cheater-only lobbies; they never learn why."
**Related:** ban waves, telemetry, enforcement, false-positive risk
**Plain:** Quietly limiting suspected cheaters' accounts or matches without telling them. This lets the team collect more evidence while the cheaters' games quietly get worse.
**Simple:** A suspected cheater keeps playing, unaware, but only gets matched against other suspected cheaters.

### matchmaking based on ping (latency-aware matchmaking)
**Meaning:** Preferring low-ping opponents and servers so netcode assumptions (rollback windows, lag comp) hold.
**Usage:** "Ping-based matchmaking caps most matches under 80 ms; rollback stays smooth."
**Related:** RTT, rollback window, server region selection, skill-based matchmaking
**Plain:** Matching players with opponents and servers that have low delay, so the game's networking tricks for handling lag keep working as intended.
**Simple:** The game pairs you with players in your own country instead of across the world, so every punch lands when it should.

### region / datacenter selection (server region routing)
**Meaning:** Choosing the physically nearest datacenter (or letting players pick) to minimize baseline latency.
**Usage:** "Region routing puts EU players on Frankfurt; auto-ping picks wrong on VPNs."
**Related:** matchmaking ping, latency, datacenter placement, relay servers
**Plain:** Picking the game server closest to the player, or letting players choose a region, to keep the basic connection delay as low as possible.
**Simple:** A player in Spain is sent to a game server in Europe rather than one in Australia, so their moves arrive faster.

### input-to-photon latency (click-to-display delay)
**Meaning:** Total delay from input to the resulting frame appearing, summing simulation, render queue, and display lag.
**Usage:** "Input-to-photon hit 50 ms with frame generation; measured with a high-speed camera."
**Related:** frame generation latency, render queue depth, vsync lag, display lag
**Plain:** The total time from pressing a button until the result shows on screen. It adds up the game's processing, the drawing queue, and the screen's own delay.
**Simple:** You click to jump, the game works out the jump, draws it, and the screen finally shows it. All those small waits add up.

### client-side prediction error (prediction divergence)
**Meaning:** The gap between predicted and authoritative state, monitored to tune correction smoothing and detect problems.
**Usage:** "Prediction error spiked on slopes; the ground-normal handling disagreed with the server."
**Related:** reconciliation, desync, correction thresholds, deterministic simulation
**Plain:** How far the game's guess about the current state is from the server's official state. Teams watch it to tune how gently corrections happen and to spot problems.
**Simple:** Your screen guessed your car was at the corner, but the server says it's a bit before it. The size of that gap matters.

### state synchronization strategies (state sync vs input sync)
**Meaning:** The two families: send inputs and simulate everywhere (lockstep), or send authoritative state and correct (state sync).
**Usage:** "State sync scales to spectating; input sync is unbeatable for bandwidth."
**Related:** lockstep, authoritative replication, rollback, hybrid models
**Plain:** The two main approaches: send only button presses and let every machine run the game, or send the server's official state and correct players' games to match.
**Simple:** Friends playing chess by mail send just their moves, or a referee sends photos of the whole board after each turn.

### spectating replication (observer sync)
**Meaning:** Replicating a match to observers, often from server snapshots or a delayed broadcast feed, without affecting simulation.
**Usage:** "Spectating replication reuses snapshots with a 30-second delay for tournament fairness."
**Related:** snapshots, delayed broadcast, observer clients, replay
**Plain:** Sending a match to people watching it, often from the server's updates or a slightly delayed broadcast, without changing the game being played.
**Simple:** Fans watch a live online match on a short delay. They see every move, but nothing they do changes the game.

### replay networking (recorded input streams)
**Meaning:** Recording inputs and seeds so matches can be re-simulated deterministically for replays, killcams, and anti-cheat review.
**Usage:** "Replay networking stores inputs only; the killcam resimulates on demand."
**Related:** determinism, input recording, killcam, anti-cheat review
**Plain:** Recording players' button presses and the random starting values so a match can be replayed exactly the same way for replays, death replays and cheat reviews.
**Simple:** Saving every button press from a race lets the game replay it later exactly as it happened, turn by turn.

### killcam (death replay reconstruction)
**Meaning:** A short reconstruction of the killer's view around your death, resimulated or replayed from recorded data.
**Usage:** "Killcam shows the rewound server view; lag comp makes it look fairer than it felt."
**Related:** replay, lag compensation, death cam, anti-cheat evidence
**Plain:** A short replay showing what the player who defeated you saw around the moment you were knocked out, rebuilt from recorded game data.
**Simple:** Right after you're knocked out, the screen shows a few seconds from your opponent's eyes, revealing where they were hiding.

### network profiling (packet capture analysis)
**Meaning:** Inspecting traces (packet sizes, rates, loss) to find bandwidth hogs and replication mistakes.
**Usage:** "Network profiling showed one prop replicating transforms 60 times a second."
**Related:** bandwidth budget, replication audits, packet captures, Wireshark-style analysis
**Plain:** Looking at records of network traffic, such as message sizes, how often they're sent and how many are lost, to find what uses too much data or is shared wrongly.
**Simple:** Like checking a phone bill line by line to find which app secretly uses most of the data.

### connection quality indicators (ping / loss display)
**Meaning:** Player-facing signals of latency, jitter, and packet loss driving netcode adaptation and support diagnosis.
**Usage:** "Connection quality icons switched to red at 8 percent loss; support tickets halved."
**Related:** packet loss, jitter, adaptive quality, diagnostics
**Plain:** Signals shown to players about delay, uneven delay and lost data. The game uses the same information to adjust its networking, and support staff use it to diagnose problems.
**Simple:** A little red bar appears in the corner of your game screen when your connection gets shaky.

### adaptive netcode quality (bandwidth-aware adaptation)
**Meaning:** Automatically lowering send rates, update frequency, or interpolation as connection quality drops.
**Usage:** "Adaptive quality drops far-entity updates first; the gunplay stays 20 Hz."
**Related:** bandwidth budget, interest management, connection quality, graceful degradation
**Plain:** The game automatically sends updates less often, or changes how it smooths motion, when a player's connection gets worse.
**Simple:** When your home internet slows down, the game sends fewer updates so the match keeps running instead of freezing.

### hit detection (hit registration, hitreg)
**Meaning:** The logic that decides whether an attack or shot actually hit, via raycasts or overlap tests against hitboxes, and in multiplayer how the server validates it against latency. Players call it bad hitreg when hits they saw don't count.
**Usage:** "Players blame hitreg, but the clip shows the server rejected the shot because of rewind limits."
**Related:** hitscan, hitbox and hurtbox, lag compensation (rewind hit detection), netcode
**Plain:** How a game decides whether a shot or punch really hit its target, especially in online games where players see slightly different things.
**Simple:** Like a referee deciding whether a ball crossed the line when the players argue about what they saw.

### netcode
**Meaning:** Informal umbrella term for a game's networking and synchronization code: replication, prediction, reconciliation, lag compensation and how state is sent between clients and servers. Players use it to describe how responsive online play feels.
**Usage:** "The gunplay's fine offline; the netcode is why it feels bad at 120 ms."
**Related:** rollback netcode, client-side prediction, lag compensation (rewind hit detection), tick rate
**Plain:** The part of a game that keeps all online players' views of the game in sync over the internet, and how smooth that feels.
**Simple:** Like two friends playing chess by phone: the moves must pass quickly and both boards must stay the same.

### skill-based matchmaking (SBMM, MMR, matchmaking rating)
**Meaning:** Matchmaking that pairs players of similar ability using a hidden skill rating (MMR), often based on Elo, Glicko or TrueSkill-style systems, traded off against queue time and connection quality.
**Usage:** "Loosen SBMM after 90 seconds in queue so high-MMR players still find a match."
**Related:** matchmaking, Elo rating, netcode, player retention
**Plain:** Online games secretly score how good each player is and try to put players of similar skill in the same match.
**Simple:** Like a tennis club arranging games between people of similar level so matches stay close.

### aimbot and wallhack
**Meaning:** Two of the most common client-side cheats in shooters: an aimbot aims automatically, usually by reading enemy positions from game memory or the screen, and a wallhack reveals enemies through walls. Server-side relevance culling and anti-cheat detection are the main defenses.
**Usage:** "Stop replicating enemies behind walls; the wallhack only works because the client knows where they are."
**Related:** cheating / anti-cheat, interest management (replication relevance), kernel-level anti-cheat (EAC, BattlEye, Vanguard)
**Plain:** Cheating programs for shooting games. One aims your gun at enemies for you; the other lets you see enemies through walls.
**Simple:** Like a darts player with a magnet guiding every dart, or one with X-ray glasses in hide-and-seek.

### network ownership (authority transfer)
**Meaning:** The assignment of which machine simulates and has final say over a networked object, and the handoff of that authority between server and clients. Passing ownership to the interacting player makes physics objects feel responsive but trusts that client.
**Usage:** "Transfer network ownership of the ball to whoever kicks it so their client simulates it without lag."
**Related:** client-server authority, client-authoritative (client trust model), host migration (server handoff)
**Plain:** Deciding which player's computer is in charge of an object in an online game, and handing that control to another computer when needed.
**Simple:** Like passing a talking stick: whoever holds it decides what happens until they pass it on.

### Photon (PUN, Fusion)
**Meaning:** A family of hosted multiplayer networking SDKs and cloud relay services, widely used with Unity. PUN is the older room-based library, while Fusion adds tick-based state sync, prediction and server or host modes.
**Usage:** "We prototyped on Photon Fusion so we didn't have to run our own relay servers."
**Related:** relay server (connection relay), Netcode for GameObjects (NGO), Mirror (Unity networking library)
**Plain:** A ready-made online service and toolkit that lets developers add multiplayer to their games without running their own servers.
**Simple:** Like renting a meeting room with phones already installed instead of building your own office.

### GGPO (rollback netcode library)
**Meaning:** An open-source rollback networking library for peer-to-peer games, originally built for fighting games. It predicts remote inputs, simulates ahead, then rolls back and resimulates when real inputs arrive, hiding latency with little or no input delay.
**Usage:** "Our emulator core is deterministic, so we can drop in GGPO for online play."
**Related:** rollback netcode, determinism (deterministic lockstep), input delay (input buffering for rollback)
**Plain:** A free toolkit for online fighting games that guesses what the other player will press and quickly fixes the screen if it guessed wrong.
**Simple:** Like finishing a friend's sentence on a bad phone line, then correcting yourself if they said something else.

### kernel-level anti-cheat (EAC, BattlEye, Vanguard)
**Meaning:** Anti-cheat software that runs as an operating-system kernel driver so it can detect memory tampering and cheat drivers that user-mode protection cannot see. It is effective but controversial for its deep system access and stability risk.
**Usage:** "Cheaters moved to kernel drivers, so user-mode scanning alone can't catch them anymore."
**Related:** cheating / anti-cheat, integrity checks (client tamper detection), aimbot and wallhack
**Plain:** Cheat-detection software that runs at the deepest level of the computer, where it can spot cheating programs that hide from normal tools.
**Simple:** Like a security guard with keys to every room in a building, not just the lobby.

### drop-in/drop-out multiplayer
**Meaning:** A design where players can join or leave a running session at any time without restarting the level or match. The game must spawn, scale and remove players and their state on the fly.
**Usage:** "Co-op is drop-in/drop-out, so a friend can join mid-mission and the enemies scale up."
**Related:** late join / join in progress (mid-match joining), host migration (server handoff), split-screen
**Plain:** A way of playing together where friends can join or leave the game at any moment without starting over.
**Simple:** Like a pickup football game in the park where people join and leave as they please.

### bots (AI players, bot backfill)
**Meaning:** AI-controlled players that fill empty match slots, replace players who disconnect or give new players easier early matches. They shorten queue times but should be clearly disclosed or carefully tuned.
**Usage:** "Backfill with bots if the queue takes more than 60 seconds in low-population regions."
**Related:** match backfill, skill-based matchmaking (SBMM, MMR, matchmaking rating), behavior tree
**Plain:** Computer-controlled players that join an online match when there aren't enough real people.
**Simple:** Like a board game where an extra pretend player follows simple rules when one friend is missing.

### network role (Authority, Autonomous Proxy, Simulated Proxy)
**Meaning:** Unreal Engine's per-machine label for a replicated actor: Authority on the server, Autonomous Proxy on the owning client that sends input and predicts, and Simulated Proxy on other clients that only display it. Code branches on the role.
**Usage:** "Only run the reload prediction when the pawn is an Autonomous Proxy, not on simulated proxies."
**Related:** actor / entity replication (property replication), client prediction (local prediction), network ownership (authority transfer)
**Plain:** A label that tells each computer in an online game how it relates to a character: in charge of it, controlling it, or just watching it.
**Simple:** In a puppet show, the director decides, the puppeteer moves the puppet, and the audience just watches.

### RepNotify (OnRep functions)
**Meaning:** An Unreal Engine mechanism that calls a function on a client whenever a replicated property's value arrives or changes. It is used to update visuals or effects in response to server state, such as playing an effect when health drops.
**Usage:** "Play the door animation in OnRep_IsOpen so late joiners also see it open."
**Related:** actor / entity replication (property replication), network variable (SyncVar, NetworkVariable), RPC (remote procedure call)
**Plain:** A small piece of code that runs on a player's computer every time it learns a shared value changed, so it can react.
**Simple:** Like a doorbell that rings whenever the postman updates your mailbox.

### network variable (SyncVar, NetworkVariable)
**Meaning:** A field that a netcode library automatically keeps synchronized from the authoritative server to clients, sending updates when the value changes. Mirror calls it SyncVar and Unity Netcode for GameObjects calls it NetworkVariable.
**Usage:** "Make health a NetworkVariable with an OnValueChanged hook instead of sending an RPC every hit."
**Related:** replication, RepNotify (OnRep functions), Netcode for GameObjects (NGO)
**Plain:** A value in an online game, like health or score, that is automatically kept the same on every player's computer.
**Simple:** Like a shared scoreboard: when the referee changes it, every fan's screen updates.

### client-authoritative (client trust model)
**Meaning:** A netcode model where clients decide outcomes such as their own position or hits and the server accepts them. It is simple and feels responsive but makes cheating easy, so it suits co-op or casual games more than competitive ones.
**Usage:** "Movement is client-authoritative for now; add server validation before the ranked mode ships."
**Related:** authoritative server (server authority model), server validation (input validation), network ownership (authority transfer)
**Plain:** An online game setup where each player's computer decides what happened to them, and the server simply believes it.
**Simple:** Like a game where each player reports their own score with no referee checking.

### game server orchestration (fleet management, Agones, GameLift)
**Meaning:** Automatically scaling, allocating and recycling dedicated game server instances so each match gets a server on demand. Tools such as Agones on Kubernetes and Amazon GameLift manage fleets across regions.
**Usage:** "The orchestrator keeps a buffer of warm servers per region so matches start instantly."
**Related:** dedicated server (authoritative remote server), region / datacenter selection (server region routing), concurrent users (CCU, peak concurrents)
**Plain:** Software that starts, assigns and shuts down game servers automatically so every online match has a server ready.
**Simple:** Like a taxi dispatcher sending cars where riders are and parking them when demand drops.

### server browser (server list)
**Meaning:** An in-game list of available official or community servers showing name, map, players and ping, from which players choose where to join. It is the alternative to automatic matchmaking.
**Usage:** "Sort the server browser by ping and hide full servers by default."
**Related:** dedicated server (authoritative remote server), ping / RTT (round-trip time), skill-based matchmaking (SBMM, MMR, matchmaking rating)
**Plain:** A list inside a game showing online game rooms you can join, with details like how full and how fast each one is.
**Simple:** Like a list of open tables in a card club, where you pick one to sit at.

### shards and realms (MMO world copies)
**Meaning:** Separate parallel copies of an MMO's world, each hosting its own population, characters and economy. Splitting players across shards keeps each world's load manageable, at the cost of separating friends.
**Usage:** "She's on a different realm, so you'll need a character transfer to play together."
**Related:** server meshing, phasing (per-player world state), instance
**Plain:** Several identical copies of an online game world, each with its own group of players who can't meet players in other copies.
**Simple:** Like a theme park with three identical branches; friends at different branches never bump into each other.

### network condition simulation (lag and packet loss emulation)
**Meaning:** Deliberately adding latency, jitter, packet loss or bandwidth limits during development to test how netcode behaves on bad connections. Engines and OS tools provide these settings so bugs appear before players hit them.
**Usage:** "Test with 150 ms and 3 percent loss in the network emulator; the reload desyncs only then."
**Related:** packet loss, jitter, and latency (connection quality), network profiling (packet capture analysis), rubber-banding (catch-up correction)
**Plain:** Making a test connection slow and unreliable on purpose to see how an online game copes with bad internet.
**Simple:** Like testing an umbrella under a garden hose before taking it out in a real storm.

### game backend services (BaaS, PlayFab, Nakama)
**Meaning:** Hosted or self-hosted backend platforms that provide player accounts, inventories, virtual economy, leaderboards, cloud saves and matchmaking through an SDK. BaaS stands for backend as a service; examples include PlayFab and the open-source Nakama.
**Usage:** "Use the backend service for inventories and leaderboards instead of building our own database layer."
**Related:** entitlement (owned-item access record), skill-based matchmaking (SBMM, MMR, matchmaking rating), cloud save
**Plain:** Ready-made online services that handle a game's player accounts, saved items, rankings and similar features, so the developer doesn't build them from scratch.
**Simple:** Like a hotel's front desk handling bookings and keys, so the band playing there can just play.

### peeker's advantage
**Meaning:** The latency effect where a player moving around a corner sees and shoots an opponent before that opponent's client shows them. It comes from round-trip delay plus interpolation and is reduced by higher tick rates and lower latency.
**Usage:** "Higher tick rate cuts peeker's advantage, but it never goes to zero."
**Related:** lag compensation, interpolation delay (remote entity buffering), tick rate
**Plain:** In online shooters, the player who steps out from a corner sees the other player a moment before being seen, because of internet delay.
**Simple:** Like peeking around a door while the other person's view of you is a split second behind.

### simulation tick number (frame number)
**Meaning:** The sequential index of each fixed simulation step, used to label inputs, snapshots and events so peers or server and clients can align them exactly. Rollback, prediction and lag compensation all depend on it.
**Usage:** "Stamp every input with its tick number so the server applies it on the same step the client predicted."
**Related:** tick rate, fixed timestep simulation (deterministic step), snapshot (state snapshot, delta snapshot)
**Plain:** A counter for each small step of an online game's simulation, so every computer knows exactly which moment a button press belongs to.
**Simple:** Like page numbers in a shared book, so everyone reads the same line at the same time.

### Netcode for GameObjects (NGO)
**Meaning:** Unity's official high-level networking library for GameObject-based games, built around NetworkObjects, NetworkBehaviours, RPCs and NetworkVariables. It suits small to mid-scale co-op and session games on top of Unity Transport.
**Usage:** "We moved off the deprecated networking and onto Netcode for GameObjects with Unity Relay."
**Related:** network variable (SyncVar, NetworkVariable), Mirror (Unity networking library), Photon (PUN, Fusion)
**Plain:** Unity's own toolkit for adding online multiplayer to games, handling how objects and data are shared between players.
**Simple:** Like a built-in walkie-talkie set that comes with a toy kit, so the pieces can talk to each other.

### Mirror (Unity networking library)
**Meaning:** An open-source high-level networking library for Unity, descended from the deprecated UNet. It offers server-authoritative NetworkBehaviours, SyncVars, commands and client RPCs, with swappable transports such as KCP.
**Usage:** "The project still uses Mirror, so SyncVars and Commands work the old UNet way."
**Related:** Netcode for GameObjects (NGO), network variable (SyncVar, NetworkVariable), reliable UDP libraries (ENet, KCP)
**Plain:** A free, community-made toolkit for adding online multiplayer to games built with Unity.
**Simple:** Like a free community recipe book that replaced a cookbook its publisher stopped printing.

### local player controller assignment (device pairing)
**Meaning:** Mapping physical input devices to local players in couch co-op and split-screen, including join prompts, reassignment after disconnect and profile sign-in on consoles. Bad pairing logic causes the wrong player to move or lose control.
**Usage:** "When pad two reconnects, pair it back to player two instead of spawning a new player."
**Related:** drop-in/drop-out multiplayer, split-screen, input mapping
**Plain:** Deciding which game controller belongs to which player when several people play on the same screen.
**Simple:** Like handing out coloured remote controls so each kid knows which toy car is theirs.

### match backfill
**Meaning:** The matchmaker filling open slots in a match already in progress, usually after players leave, with new players or bots. It keeps teams even but must avoid dropping newcomers into lost games.
**Usage:** "Only backfill during the first half; nobody wants to join a match that's 0 to 12."
**Related:** late join / join in progress (mid-match joining), bots (AI players, bot backfill), skill-based matchmaking (SBMM, MMR, matchmaking rating)
**Plain:** When someone leaves an online match, the game finds a new player to take their place while the match continues.
**Simple:** Like a substitute stepping into a football game when a player gets injured.

### server meshing
**Meaning:** An architecture that splits one seamless game world across many servers, each simulating part of it, and hands entities between servers as they move. It aims to support far more players in one shared space than a single server can.
**Usage:** "With server meshing the station and the planet below can run on different servers without a loading screen."
**Related:** shards and realms (MMO world copies), interest management (replication relevance), dedicated server (authoritative remote server)
**Plain:** Running one big online world on many servers that work together, passing players between them without them noticing.
**Simple:** Like relay runners handing off a baton so smoothly the race never stops.

### phasing (per-player world state)
**Meaning:** Showing different versions of the same area to different players based on their quest progress or choices, while they share the same server. Players in different phases may not see each other.
**Usage:** "After the quest the village is burned for you, but your friend is still in the old phase."
**Related:** shards and realms (MMO world copies), instance, interest management (replication relevance)
**Plain:** In an online game, two players can stand in the same place but see it differently, depending on how far each has got in the story.
**Simple:** Like two people reading the same comic, one on page 5 and one on page 50.

### sync test (desync checksum)
**Meaning:** A test that runs a deterministic simulation and compares checksums of game state across rollback resimulation or between peers, failing on the first mismatch. It catches nondeterminism early in lockstep and rollback games.
**Usage:** "The sync test caught a mismatch at frame 812; someone iterated a hash map in the physics step."
**Related:** desync, determinism (deterministic lockstep), rollback netcode
**Plain:** An automatic check that every computer in an online game calculates exactly the same thing, using a short fingerprint of the game state.
**Simple:** Like two accountants adding the same receipts and comparing totals to spot a mistake.

### reliable UDP libraries (ENet, KCP)
**Meaning:** Networking libraries that add optional reliability, ordering and fragmentation on top of UDP, letting games mix guaranteed messages with fast unreliable ones on one connection. ENet and KCP are widely used examples.
**Usage:** "Swap the transport to KCP; we need reliable RPCs without TCP's head-of-line blocking on everything."
**Related:** reliable vs unreliable channels (ordered delivery), UDP (User Datagram Protocol), Mirror (Unity networking library)
**Plain:** Tools that make a fast but unreliable way of sending internet data more dependable, letting a game choose which messages must arrive.
**Simple:** Like posting most letters normally but sending the important ones by tracked mail.

### network clock synchronization (server time sync)
**Meaning:** Estimating the server's clock on each client from round-trip times, and gently adjusting it, so that both refer to the same tick. Prediction, interpolation and timed events depend on it, and sudden jumps show up as stutter.
**Usage:** "Slew the clock by a few percent instead of snapping it, or everyone sees a hitch."
**Related:** simulation tick number, ping / RTT, client prediction, interpolation delay
**Plain:** Making sure a player's device and the server agree on what time it is in the game.
**Simple:** Like two friends on the phone counting down to midnight, allowing for the delay on the line.

### predicted projectile (client-predicted projectile)
**Meaning:** A projectile shown immediately on the shooter's client while the server spawns the real one, with the two matched or merged later. Without it, slow shots feel delayed by a full round trip, but wrong predictions make shots vanish.
**Usage:** "Predict the rocket locally and fast-forward the server's copy by half the ping."
**Related:** client prediction, projectile physics, favor-the-shooter, server reconciliation
**Plain:** The game shows your shot at once and checks with the server afterwards.
**Simple:** Like a waiter who puts your drink down right away and enters the order into the till later.

### latency masking (latency hiding, wind-up masking)
**Meaning:** Covering network delay with animations, sounds or effects that start instantly while the client waits for the server's answer. A short wind-up can absorb the round trip so that players never notice it.
**Usage:** "Give the spell a 150 millisecond wind-up; that hides most of the latency for free."
**Related:** input-to-photon latency, VFX anatomy, client prediction, telegraphing
**Plain:** Playing a small animation while the game waits for the server, so nobody notices the wait.
**Simple:** Like a lift with mirrors in the lobby: the wait is the same, but you're busy fixing your hair.

### lag switch (artificial lag)
**Meaning:** A device or program used to interrupt one's own connection on purpose, so that opponents freeze or cannot react while the cheater keeps acting. Authoritative servers limit it by not accepting late or bunched inputs without checks.
**Usage:** "His inputs arrive in bursts right before every fight; that looks like a lag switch."
**Related:** packet loss, jitter, and latency, server validation, favor-the-shooter, cheating / anti-cheat
**Plain:** Deliberately breaking your own connection to gain an unfair advantage.
**Simple:** Like shouting pause in a snowball fight only when you're about to be hit.

### maphack (information cheat, hidden data exposure)
**Meaning:** A cheat class that reveals data the client already has but should not show, such as enemies behind walls or under the fog of war. The lasting remedy is not sending such data at all until it is needed.
**Usage:** "If the client never gets hidden positions, a maphack has nothing to show."
**Related:** interest management, fog of war, aimbot and wallhack, client-authoritative
**Plain:** Cheating by showing hidden information that your device already received.
**Simple:** Like a card dealer who sends every hand to every player and just asks them not to look.

### reconnect handling (rejoin match, grace period)
**Meaning:** Letting a player who lost connection return to the running match within a time limit, with their state kept and the world sent again. In the meantime a bot may take over, or the character stands idle.
**Usage:** "Hold the slot for three minutes on disconnect, and only then count it as leaving."
**Related:** late join / join in progress, leaver penalty, session, bots
**Plain:** The game keeps your place for a while if your internet drops, so that you can come back.
**Simple:** Like a friend who guards your cinema seat with a jacket while you get popcorn.

### priority accumulator (network update prioritization)
**Meaning:** A netcode scheme for deciding which objects are sent when a packet cannot hold all updates: each object gains priority the longer it waits, weighted by importance and distance. Without that growth, unimportant objects would never be updated.
**Usage:** "Far crates never update under load; use a priority accumulator so they get a turn."
**Related:** bandwidth budget, interest management, replication graph / dormancy, delta compression
**Plain:** A fair way to choose which updates go first when not everything fits.
**Simple:** Like an emergency room: urgent cases first, but waiting long enough also moves you up.
