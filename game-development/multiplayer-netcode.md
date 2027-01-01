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
**Meaning:** A server technique that rewinds other players to where the shooter saw them, based on the shooter's latency and interpolation delay, and checks the hit against those past positions. A cap on the rewind limits how unfair it feels to the player who is hit.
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
**Meaning:** How many times per second the server runs the game simulation, given in hertz. It is separate from the send rate, which is how often updates go out to players. A higher tick rate feels more responsive but costs more CPU time.
**Usage:** "The tick rate is 60 but the send rate is 20, so extra ticks won't make other players look smoother."
**Related:** interpolation, server frame time, simulation step, fixed timestep
**Plain:** How many times per second the server runs the game's rules. How often it sends updates to players is a separate number.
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

### multiplayer (online multiplayer)
**Meaning:** Several people playing in one shared game over a network. It requires keeping their views in agreement despite delay and lost data, handling joins and drops, resisting cheating and designing play that still works with uneven skill.
**Usage:** "Decide on multiplayer now, bolting it onto a finished single-player game means rewriting half of it."
**Related:** netcode, client-server model, latency, matchmaking
**Plain:** Playing together with other people, often over the internet, in the same game.
**Simple:** A board game by phone: everyone has their own board, and all must be kept matching as moves arrive late.

### matchmaking
**Meaning:** The system that groups waiting players into matches based on skill rating, connection delay, region, party size and mode. It trades match quality against waiting time, often loosening limits the longer someone waits.
**Usage:** "Matchmaking widens the skill range after a minute, that's why that game felt unfair."
**Related:** skill rating, latency, lobby (pre-game lobby), party system (squad, pre-made group)
**Plain:** The game finds suitable people for you to play with or against.
**Simple:** Like a tennis club pairing you with someone near your level who is free now, not a champion across town.

### lobby (pre-game lobby)
**Meaning:** The waiting stage before a match where players gather, choose teams, characters, maps or settings and mark themselves ready. It must handle people leaving, a departing host and the handover to the match.
**Usage:** "If the host leaves the lobby, pass the role on instead of kicking everyone."
**Related:** matchmaking, ready check, host migration, party system (squad, pre-made group)
**Plain:** A virtual waiting room where players get set up before the game starts.
**Simple:** Standing around the table choosing game pieces until everyone says "ready".

### client (game client)
**Meaning:** The copy of the game running on a player's device that reads input, draws the world, plays sound and predicts results. In server-authoritative games it sends requests, and the server decides what really happened.
**Usage:** "Never trust the client for damage, it only reports that the player pressed fire."
**Related:** dedicated server, client-side prediction, server authority, netcode
**Plain:** The game program on your own computer or console, which talks to the game's server.
**Simple:** Like a customer ordering: the client says what it wants, and the server behind the counter decides what's served.

### packet (network packet)
**Meaning:** One small unit of data sent over the network, such as inputs or a state update. Packets can be lost, delayed, duplicated or arrive out of order, so netcode numbers them and keeps them small.
**Usage:** "Keep the snapshot under one packet, fragmented updates get lost much more."
**Related:** packet loss, UDP, snapshot interpolation, MTU
**Plain:** A small parcel of game information sent between your device and the server.
**Simple:** Numbered postcards: some arrive late or never, but the numbers show which is newest.

### UDP vs TCP (game transport protocol)
**Meaning:** TCP delivers everything in order and resends losses, which can stall newer data. UDP sends independent messages with no guarantees, so fast games use it and add reliability only for things like chat or purchases.
**Usage:** "Positions go over unreliable UDP, the match result goes on the reliable channel."
**Related:** reliable UDP, head-of-line blocking (TCP stall in games), packet loss, latency
**Plain:** Two ways of sending data: one makes sure everything arrives in order, the other is quicker and lets losses go.
**Simple:** In a live radio broadcast a missed word is just gone. Replaying it would put you behind everyone else.

### WebSocket multiplayer (browser game networking)
**Meaning:** Using a persistent two-way WebSocket connection between a browser game and a server. It is simple and widely supported, but runs over TCP, so lost packets delay later messages. It suits turn-based and moderately fast games.
**Usage:** "For the card game WebSocket multiplayer is plenty, no need for WebRTC."
**Related:** WebSocket, WebRTC data channel (peer connections in games), head-of-line blocking (TCP stall in games), HTML5
**Plain:** A connection that stays open so a game in your web browser can swap messages with a server at any time.
**Simple:** A phone call left on, where both sides can speak whenever they like, instead of redialing for every sentence.

### WebRTC data channel (peer connections in games)
**Meaning:** A browser channel for sending game data directly between peers or to a server, which can be set to unordered and without retransmission. It needs a signaling server to connect, and a relay when direct connection fails.
**Usage:** "Use an unreliable WebRTC data channel for positions, and keep WebSocket for signaling."
**Related:** WebRTC, peer-to-peer, NAT traversal, TURN server
**Plain:** A way for two web browsers to send game information straight to each other quickly.
**Simple:** A mutual friend gives you each other's numbers, then you talk directly without going through that friend.

### head-of-line blocking (TCP stall in games)
**Meaning:** When one lost packet on an ordered stream makes all later data wait until it is resent, even though newer positions would replace the old ones. Players see a freeze followed by a burst of catching up.
**Usage:** "That rubber band after a hiccup is head-of-line blocking on our TCP connection."
**Related:** UDP vs TCP (game transport protocol), packet loss, jitter, reliable UDP
**Plain:** One missing message holds up all the newer ones behind it, so the game stutters.
**Simple:** One stalled car in a single lane stops everyone behind, even those in more of a hurry.

### RNG synchronization (shared random seed)
**Meaning:** Giving all machines the same seed for their random number generator (RNG) so they produce identical results without sending each one. Every machine must draw numbers in the same order, and secret outcomes should stay on the server.
**Usage:** "We desynced because a particle effect pulled from the gameplay RNG on one client."
**Related:** random seed, deterministic lockstep, desync, procedural generation
**Plain:** All players' games start their "dice" the same way, so they all roll the same numbers.
**Simple:** Two people with identical shuffled decks draw the same cards, as long as neither takes an extra one.

### friends list
**Meaning:** A player's saved contacts in a game or platform, showing who is online and what they're doing, with options to invite or join. It needs consent to add, blocking, privacy settings and often platform account integration.
**Usage:** "Show which friends are in a joinable match right at the top of the friends list."
**Related:** game invite (join request), party system (squad, pre-made group), presence status, cross-play
**Plain:** A list of people you know in a game, showing who is online so you can play together.
**Simple:** Like phone contacts with a little light showing who is free right now.

### party system (squad, pre-made group)
**Meaning:** Grouping players so they stay together through menus, matchmaking and matches. A leader usually picks the mode, and the code must handle invites, disconnects, size limits and placing the group on one team.
**Usage:** "The party system splits us up if one member loads too slowly."
**Related:** matchmaking, lobby (pre-game lobby), game invite (join request), voice chat
**Plain:** A way for friends to team up and stay together from one game to the next.
**Simple:** A group booking at a restaurant: everyone gets seated at the same table, not scattered around.

### game invite (join request)
**Meaning:** A message or link that brings another player into a specific session, or a request to join a friend's. It must work when the game is closed and check that the session still exists, has room and matches versions.
**Usage:** "Accepting a game invite from a cold start drops you in the main menu instead of the lobby."
**Related:** friends list, party system (squad, pre-made group), deep link, session
**Plain:** A message asking you to join a friend's game, which takes you straight there.
**Simple:** A party invitation with the address built in: tap it and you're at the right door, if there's still room.

### crossplay (cross-platform play)
**Meaning:** Letting players on different platforms, such as PC, consoles and phones, join the same matches and parties. The game needs a shared account or lobby service, compatible builds across platforms and rules for mixing different input devices.
**Usage:** "Crossplay is on, so console players can't join until their patch passes certification and versions match again."
**Related:** cross-progression, input-based matchmaking, account linking, matchmaking
**Plain:** Crossplay means friends can play together even if one uses a computer and another uses a game console.
**Simple:** Like a phone call between two different phone brands. It doesn't matter which device each person holds, they still talk to each other.

### cross-progression (cross-save)
**Meaning:** Keeping a player's progress, unlocks and purchases in one account on the game's servers, so they carry over between platforms. Teams must decide how to merge old separate saves, and platform rules can limit where paid currency may be spent.
**Usage:** "Before we ship cross-progression, decide what happens when someone links two accounts that both have level 50 characters."
**Related:** account linking, cloud save, crossplay, entitlement
**Plain:** Your progress follows you. You can play on your console in the evening and continue on your phone the next day.
**Simple:** A gym membership that works at every branch. Your record is stored centrally, so it doesn't matter which door you walk in through.

### input-based matchmaking (controller and mouse pools)
**Meaning:** Grouping players into matches by the input device they use, so that mouse and keyboard players and controller players mostly face their own kind. It is common in shooters with crossplay. Parties with mixed devices are usually placed in the more competitive pool.
**Usage:** "With input-based matchmaking, a controller player who plugs in a mouse gets moved into the mouse pool."
**Related:** crossplay, aim assist, skill-based matchmaking, matchmaking queue
**Plain:** The game puts people who play with the same kind of controls together, so nobody has an unfair advantage just from their device.
**Simple:** In a drawing contest, people with pencils compete against pencils and people with finger paint against finger paint.

### ready check
**Meaning:** A prompt that asks every player to confirm they are present before a match or raid starts, usually with a short countdown. If someone declines or stays silent, the start is canceled and the others often go back to the queue.
**Usage:** "The ready check timed out, so put the other nine players back at the front of the queue."
**Related:** lobby, matchmaking queue, AFK, party
**Plain:** Before the game starts, everyone has to press a button to show they are really there and ready.
**Simple:** A driver asking "everyone buckled in?" and waiting for each passenger to say yes before pulling away.

### private match (custom game, room code)
**Meaning:** A match that only invited players can join, often through a short room code or an invite link, where the host picks the map, rules and team sizes. It usually doesn't count toward rank or rewards, to stop people from farming them.
**Usage:** "Make a private match and paste the room code in chat, so QA can all join the same session."
**Related:** lobby, party, game mode, self-hosted server
**Plain:** A private match is a game just for you and your friends, with your own rules. Strangers can't get in.
**Simple:** Renting a sports court for your group. You decide who comes and whether the usual rules apply.

### quick play (quick match)
**Meaning:** A menu option that puts the player into any suitable match with one press, without choosing a server, map or settings. The matchmaker trades some preference for a short wait and may fill a match that is already running.
**Usage:** "Most new players hit quick play, so don't let it drop them into a match that's almost over."
**Related:** matchmaking queue, backfill, server browser, private match
**Plain:** One button that gets you playing right away. The game picks the match for you.
**Simple:** Asking a taxi driver for any good place to eat nearby instead of reading through every menu in town.

### matchmaking queue (queue time)
**Meaning:** The waiting pool of players looking for a match, and the time they spend in it. The matchmaker usually widens the allowed skill gap or ping the longer someone waits. More modes, regions and filters split the players into smaller pools and make waits longer.
**Usage:** "Queue times at night are over five minutes, so maybe we merge the two smaller playlists."
**Related:** skill-based matchmaking, ready check, quick play, region lock
**Plain:** It is the waiting line for an online game. The game waits until it has found enough suitable players.
**Simple:** Waiting at a tennis club for a partner. The longer nobody of your level shows up, the less picky you get.

### Elo rating
**Meaning:** A number for each player that goes up after a win and down after a loss, by more when the result was unexpected. It comes from chess. Games use it for one-on-one ladders and often adapt or replace it for team modes.
**Usage:** "Beating a much stronger opponent gives them plenty of Elo, but farming beginners barely moves it."
**Related:** Glicko, TrueSkill, skill-based matchmaking, K-factor
**Plain:** A score that shows how good you are at a game. Beating strong players raises it more than beating weak ones.
**Simple:** If the local champion loses to a newcomer, people change their opinion a lot. If the champion wins, nobody is surprised.

### Glicko (Glicko-2, rating deviation)
**Meaning:** A rating system that stores a rating deviation next to each rating, saying how unsure the system is. New or long-absent players have a high deviation, so their rating moves quickly. Glicko-2 adds volatility, which measures how erratic a player's results are.
**Usage:** "With Glicko-2, someone returning after a long break gets bigger rating swings until the deviation shrinks again."
**Related:** Elo rating, TrueSkill, placement matches, skill-based matchmaking
**Plain:** It rates players and also remembers how sure it is about each rating. Unsure ratings change faster.
**Simple:** You judge a new colleague's cooking after one dish only loosely, and change your mind easily. After fifty dinners, one bad soup changes little.

### TrueSkill
**Meaning:** A Bayesian rating system developed at Microsoft for online games. It models each player's skill as an estimate with an uncertainty and can update ratings from team matches and free-for-all results, not only from one-on-one games.
**Usage:** "Elo falls apart in our four-team mode, so the prototype uses a TrueSkill-style model instead."
**Related:** Elo rating, Glicko, skill-based matchmaking, team balancing
**Plain:** A method for guessing how skilled each player is, even when people play in teams. The guess gets more certain with every match.
**Simple:** After watching someone in many different football teams, you can tell whether teams tend to do better when that person plays.

### region lock
**Meaning:** A restriction that keeps players on servers or in matchmaking for their own geographic area, or blocks a game or feature in some countries. In online play it protects ping and limits some abuse, but it can stop friends abroad from playing together.
**Usage:** "Don't hard region lock the parties, just warn them that the ping will be high."
**Related:** server region, ping, matchmaking queue, geoblocking
**Plain:** The game only lets you play with people from your part of the world, or is not offered in certain countries.
**Simple:** A local amateur league that only accepts teams from nearby towns, so nobody has to travel for hours to a match.

### server capacity (max players per server)
**Meaning:** How many players one game server process can handle while still finishing each tick on time. It depends on simulation cost, how much state must be sent to each client and the host's CPU and bandwidth. Load tests with bots show the real limit.
**Usage:** "At 80 players the tick starts running long, so we cap the server at 64."
**Related:** tick rate, interest management, load test, dedicated server
**Plain:** The highest number of people one game computer on the internet can serve before the game starts to lag.
**Simple:** One bus driver can take sixty passengers. Squeeze in more and every stop takes so long that the bus falls behind schedule.

### login queue (server queue)
**Meaning:** A waiting line that admits players gradually when a game's servers are full or its login services are overloaded, typically at launch or after a big update. It protects the backend from crashing and should show the player's position or an estimated wait.
**Usage:** "Turn on the login queue before the launch hour, or the auth service will fall over."
**Related:** server capacity, matchmaking queue, load test, rate limiting
**Plain:** When too many people want to play at once, the game makes you wait in line before you can enter.
**Simple:** A popular museum lets new visitors in only as others leave, so the rooms never get dangerously crowded.

### server maintenance (scheduled downtime)
**Meaning:** A planned period when a game's online services are taken offline to deploy patches, migrate databases or repair hardware. Good practice is to announce it early, stop new matches before it starts and let running ones finish.
**Usage:** "Stop matchmaking thirty minutes before maintenance so nobody gets cut off mid-match."
**Related:** backend outage, patch, live service game, database migration
**Plain:** The game's online part is switched off for a while, on purpose and announced in advance, so the team can update or fix it.
**Simple:** A swimming pool closes for a day each season for cleaning, and puts up a sign the week before.

### netgraph (network stats overlay)
**Meaning:** An on-screen readout or graph of live connection data, such as ping, jitter, packet loss, bandwidth and server tick timing. Players and developers use it to tell a network problem apart from a low frame rate.
**Usage:** "Send me a clip with the netgraph on, I want to see whether that rubber banding was packet loss."
**Related:** ping, packet loss, jitter buffer, tick rate
**Plain:** A small display during the game that shows how good your internet connection to the server is right now.
**Simple:** A car dashboard for your connection. When something feels wrong, the gauges tell you which part is struggling.

### full mesh topology (peer mesh)
**Meaning:** A network layout in which every player's machine connects directly to every other one, with no central server. It avoids server costs, but connections and upload traffic grow quickly with player count, every peer learns the others' IP addresses and cheating is harder to control.
**Usage:** "A full mesh is fine for our four-player fighting game, but it won't scale to sixteen."
**Related:** peer-to-peer, listen server, dedicated server, lockstep
**Plain:** Every player's computer talks straight to all the others, without a central computer in the middle.
**Simple:** Four friends each calling the other three. With four people that works, with twenty everyone would be holding nineteen phones.

### NAT type (open, moderate, strict NAT)
**Meaning:** A label that games and consoles show for how easily a player's router lets other players connect directly. An open type can connect to almost anyone, while two strict players often can't reach each other and need a relay server or can't join.
**Usage:** "The player's NAT type is strict, so the direct connection fails and we should fall back to the relay."
**Related:** NAT traversal, STUN and TURN servers, port forwarding, peer-to-peer
**Plain:** NAT is how your home router shares one internet address among your devices. The type says how hard it is for other players to reach you through it.
**Simple:** Some apartment doors open for any visitor who rings, others only for people the resident already called. Two of the second kind never meet.

### port forwarding (hosting a home server)
**Meaning:** A router setting that passes incoming traffic on a chosen port to one computer in the home network, so players outside can reach a game server running there. The port and protocol, often UDP, must match the server's settings, and the firewall must allow it.
**Usage:** "Your friends can't join because you forwarded TCP, but the game server listens on UDP."
**Related:** self-hosted server, NAT type, UDP, firewall
**Plain:** You tell your home router that visitors looking for the game should be sent to the computer that is running it.
**Simple:** Telling the front desk of a building that every parcel marked "game night" goes straight to apartment three.

### STUN and TURN servers
**Meaning:** Helper servers for peer connections through home routers. A STUN server tells a client which public address and port it appears as, so peers can try to connect directly. A TURN server relays all traffic when a direct connection fails, which costs bandwidth.
**Usage:** "The web build connects fine at home but not on office Wi-Fi, we probably need a TURN server."
**Related:** NAT traversal, NAT type, WebRTC, relay server
**Plain:** STUN helps two players' computers find each other. TURN passes the messages along when they can't connect directly.
**Simple:** STUN is asking a friend what your address looks like from outside. TURN is handing your letters to that friend to deliver.

### LAN party (local network play)
**Meaning:** Players bringing or gathering computers in one place and playing over a local area network. Ping is very low, and games find each other through network discovery or a typed IP address. Supporting it means the game can't depend entirely on online services.
**Usage:** "The LAN mode should still start a match when the venue has no internet."
**Related:** listen server, LAN discovery, self-hosted server, offline mode
**Plain:** People meet in one room, connect their computers to each other and play together. LAN means local area network.
**Simple:** Playing with walkie-talkies in one house instead of calling through a phone company. Everything stays close and answers instantly.

### hotseat (pass and play)
**Meaning:** Local multiplayer for turn-based games where players share one device and take turns. The game hides private information between turns, often with a handover screen, and needs no networking at all.
**Usage:** "Add a blank handover screen in hotseat mode, or the next player sees everyone's cards."
**Related:** turn-based game, local multiplayer, play by mail, fog of war
**Plain:** Several people play on the same computer or phone, one after the other.
**Simple:** Passing one tablet around the table: you make your move, hand it on and look away.

### play by mail (asynchronous turns)
**Meaning:** Turn-based play where each player moves when they have time, hours or days apart. The name comes from games played by post. Today a server or an emailed save file holds the game state and notifies the next player.
**Usage:** "For play by mail, validate each submitted turn on the server so nobody edits the save file."
**Related:** asynchronous multiplayer, turn-based game, hotseat, push notification
**Plain:** You take your turn whenever it suits you, and the other player answers later. Nobody has to be online at the same time.
**Simple:** A chess game on the office fridge: each person moves a piece when passing by, and it can last a week.

### asynchronous multiplayer (async PvP)
**Meaning:** Competing or cooperating through data other players left behind, such as a ghost lap, a saved defense layout or a recorded team, while they are offline. It needs no low-latency connection, but the server should check submitted data against cheating.
**Usage:** "Make the arena async PvP, so players attack a snapshot of another team and nobody waits in a queue."
**Related:** play by mail, ghost data, leaderboard, server authority
**Plain:** You play against what another person built or did earlier. They don't need to be online while you play.
**Simple:** Trying to beat the high jump mark someone chalked on the wall yesterday. You compete with them, but they've gone home.

### self-hosted server (community server)
**Meaning:** A game server that players or communities run on their own hardware or rented hosting, using server software or tools the studio provides. Owners set rules, mods and who may join, and the game can live on after official servers close.
**Usage:** "If we ship the dedicated server binary, people can run self-hosted servers with their own rules."
**Related:** dedicated server, server admin, server browser, port forwarding
**Plain:** A game server run by players instead of the company that made the game. The owner decides the house rules.
**Simple:** A neighborhood football pitch that a club looks after itself, with its own opening hours and its own rules.

### server admin (game server moderator)
**Meaning:** A person with extra rights on a game server who enforces its rules, mutes, kicks or bans players and changes settings such as map rotation. Games support this with role permissions, admin commands and a log of actions.
**Usage:** "Give server admins a kick command but keep map and config changes for the owner role."
**Related:** self-hosted server, vote kick, content moderation, permissions
**Plain:** Someone in charge of a game server who can remove troublemakers and change how the server is set up.
**Simple:** A referee who can also redraw the lines of the pitch and send a rude spectator home.

### vote kick
**Meaning:** A feature that lets players vote to remove someone from the current match, for example for griefing or being idle. To prevent abuse, games require a minimum share of votes, add cooldowns and limit votes from premade groups.
**Usage:** "A party of three can vote kick anyone on a five-player team, so we need a higher threshold."
**Related:** griefing, player reporting, server admin, AFK
**Plain:** The players decide together whether someone who is spoiling the game should be removed.
**Simple:** A board game group voting that the person who keeps flipping the table has to leave for the evening.

### text chat (in-game chat)
**Meaning:** Typed messages between players during or around a match, split into channels such as team, party, global and private whisper. It needs server-side delivery, rate limits against spam, filtering, mute options and care that markup typed by players is not interpreted.
**Usage:** "Team chat is leaking to the enemy because the client picks the recipients, move that to the server."
**Related:** chat filter, mute and block, voice chat, content moderation
**Plain:** Players type short messages to each other inside the game, either to everyone or only to their team.
**Simple:** Passing notes in class: some are for your whole table, some for one friend, and someone makes sure nobody floods the room.

### voice chat
**Meaning:** Spoken communication between players. The game or a voice service captures the microphone, suppresses noise and echo, compresses the audio, often with Opus, and plays it back per channel or by distance in the game world. Players need mute and volume controls.
**Usage:** "Proximity voice chat should fade with distance and go muffled when there's a wall in between."
**Related:** push-to-talk, mute and block, proximity chat, Opus codec
**Plain:** Players talk to each other with microphones while they play, like a phone call built into the game.
**Simple:** A walkie-talkie for your team. In some games your voice only carries to whoever stands near your character.

### chat filter (profanity filter)
**Meaning:** A system that blocks, masks or flags offensive words in chat, player names and other typed text. Simple word lists are easy to dodge with odd spellings and can wrongly catch harmless words, so games add normalization, context checks, per-language lists and player reports.
**Usage:** "The chat filter is starring out half of a normal town name, add it to the allow list."
**Related:** text chat, content moderation, player reporting, display name
**Plain:** The game automatically hides rude or hurtful words so other players don't have to read them.
**Simple:** A friend who covers the swear words in a magazine with tape before handing it to the kids, and sometimes covers too much.

### push-to-talk (PTT)
**Meaning:** A voice chat mode where the microphone transmits only while a key or button is held. It keeps keyboard noise and background conversations out, at the cost of one input that could be used for something else.
**Usage:** "Make push-to-talk the default on PC so open mics don't fill the lobby with fan noise."
**Related:** voice chat, voice activity detection, key binding, mute and block
**Plain:** Others only hear you while you hold down a button.
**Simple:** A walkie-talkie: press the button, speak, let go. Your sneeze between messages stays private.

### mute and block
**Meaning:** Tools that let a player protect themselves from another. Muting hides that person's voice or text for the listener. Blocking goes further and usually stops invites, private messages and, where matchmaking allows, future matches together.
**Usage:** "Mute and block have to carry over between sessions, not reset when the match ends."
**Related:** player reporting, voice chat, text chat, friends list
**Plain:** Mute means you stop hearing or reading someone. Block means they also can't contact you anymore.
**Simple:** Mute is putting in earplugs at a party. Block is not inviting that person again and not answering when they call.

### player reporting (report button)
**Meaning:** A feature for flagging another player's cheating, abuse or offensive content, ideally with a category and automatic evidence such as chat logs or a match ID. Reports are prioritized for automated checks or human review, and the count alone shouldn't ban anyone.
**Usage:** "Attach the match ID and the last chat lines to every player report, otherwise moderators can't verify anything."
**Related:** content moderation, ban appeal, mute and block, anti-cheat
**Plain:** A button to tell the game's staff that someone is cheating or behaving badly, so they can check.
**Simple:** Telling a lifeguard that someone is pushing people into the pool. The lifeguard looks into it before throwing anyone out.

### content moderation (games trust and safety)
**Meaning:** The people, tools and rules that check what players say, name themselves and create, such as custom maps or logos, and act on violations. It combines automated filters, player reports and human review, with graded penalties and a way to appeal.
**Usage:** "Before we open the level editor to sharing, content moderation needs a review queue for uploads."
**Related:** player reporting, chat filter, ban appeal, user-generated content
**Plain:** Checking that what players write and make follows the game's rules, and stepping in when it doesn't.
**Simple:** The staff of a public art wall who remove offensive drawings and talk to whoever keeps painting them.

### account linking
**Meaning:** Connecting a player's platform accounts, such as a console or store account, to one account on the game's backend. It enables crossplay, friends and cross-progression, and needs verified sign-in plus clear rules for unlinking and for conflicting progress.
**Usage:** "If account linking finds two profiles with progress, ask the player which one to keep before merging anything."
**Related:** cross-progression, crossplay, guest account, OAuth
**Plain:** You tell the game that your account on one device and your account on another belong to the same person.
**Simple:** Registering your old and new loyalty cards under one name, so the points from both shops end up in one place.

### guest account (anonymous login)
**Meaning:** An account created automatically so someone can play without registering, usually tied to an ID stored on the device. It lowers the entry barrier, but progress is lost with the device or a reinstall unless the player later upgrades to a real account.
**Usage:** "Start everyone on a guest account and offer to save their progress after the first win."
**Related:** account linking, cloud save, device ID, onboarding
**Plain:** You can start playing right away without signing up. Your progress stays only on that device until you create a real account.
**Simple:** A visitor badge gets you into the building at once, but lose it and nobody knows you were ever there.

### display name (gamertag, player ID)
**Meaning:** The name other players see. It is separate from the internal player ID that the database uses and that never changes. Games decide whether names must be unique, often add a number suffix, limit renames and filter offensive or impersonating names.
**Usage:** "Key the save data on the player ID, not the display name, people rename themselves."
**Related:** player profile, chat filter, account linking, unique identifier
**Plain:** Your public nickname in the game. Behind it, the game keeps a hidden number that stays the same even if you rename yourself.
**Simple:** Friends call you by a nickname you can change, while your passport number stays the same.

### player profile (profile page)
**Meaning:** A page that shows a player's identity and record, such as avatar, level, badges, statistics and recent matches. Its data comes from the game's backend, and privacy settings should let players choose what others can see.
**Usage:** "The player profile loads slowly because we recalculate every stat on each visit instead of caching totals."
**Related:** match history, display name, achievement, leaderboard
**Plain:** A page about you inside the game, showing your picture, your level and what you've achieved.
**Simple:** A trading card of yourself, with your picture on the front and your numbers underneath.

### match history
**Meaning:** A stored list of a player's past matches with date, mode, result and key statistics. Players use it to review performance, and support teams use it to check reports. Storage grows quickly, so games often keep full detail only for recent matches.
**Usage:** "Pull up their match history, I want to see whether the reported game really ended in thirty seconds."
**Related:** player profile, replay, leaderboard, player reporting
**Plain:** A list of the games you have played, showing who won and how you did.
**Simple:** A notebook where a darts club writes down every evening's scores, so disputes can be settled later.

### leaderboard (online ranking)
**Meaning:** A server-side ranking of players by score, time or rating, shown globally, by region or among friends. Submitted values need validation because faked scores quickly fill the top places, and views usually show the entries around the player's own rank.
**Usage:** "Send the replay with the lap time so the server can verify it before it goes on the leaderboard."
**Related:** rating, leaderboard reset, server authority, match history
**Plain:** A list that shows who is best, with the highest scores or fastest times at the top.
**Simple:** The chalkboard at a pub with the best quiz scores, where you look first for your own team and the one just above.

### leaderboard reset (seasonal reset)
**Meaning:** Clearing or archiving a ranking at fixed intervals, often with each season, so newcomers can compete and old records or exploits don't dominate forever. Ratings are often only pulled toward the middle instead of wiped, and rewards are granted before the reset.
**Usage:** "Snapshot the standings and hand out rewards before the leaderboard reset job runs."
**Related:** leaderboard, ranked season, battle pass, cron job
**Plain:** The ranking list starts over every so often, so everyone gets a new chance at the top.
**Simple:** A sports league starts each year with every team at zero points, while last year's champion keeps the trophy photo.

### packet sniffing (reading game traffic)
**Meaning:** Capturing and inspecting the data a game sends over the network. Developers use it to debug protocols and bandwidth, while cheaters look for hidden information or messages to forge. Encrypting traffic, checking messages on the server and not sending secrets limit the damage.
**Usage:** "Anyone sniffing packets can read opponents' hands, so the server should only send each player their own cards."
**Related:** server authority, encryption, Wireshark, visibility culling
**Plain:** Looking at the messages a game sends over the internet. Scrambling them and never sending secrets makes this much less useful to cheaters.
**Simple:** Holding postcards to read them on their way. A sealed envelope helps, and not writing the secret down at all helps more.

### memory editing (trainer, cheat table)
**Meaning:** Cheating by changing values such as health or money in the memory of the running game, often through a ready-made trainer. It works on anything the client alone decides, so online games keep important values on the server and watch for tampering.
**Usage:** "Gold is stored only on the client, so memory editing gets anyone a million coins."
**Related:** server authority, anti-cheat, obfuscation, speedhack
**Plain:** A cheat that reaches into the running game and rewrites numbers, for example to give endless lives.
**Simple:** Secretly changing the score on a scoreboard. It fails if the referee keeps the official count in their own notebook.

### macro cheating (scripted input)
**Meaning:** Using software or programmable hardware to send input sequences that give an unfair edge, such as perfect rapid fire or recoil control. Servers can detect some of it through timing that is too regular or too fast for a human, and by enforcing action rate limits.
**Usage:** "This player clicks exactly every 50 milliseconds for ten minutes straight, that looks like a macro."
**Related:** anti-cheat, cooldown, aimbot, rate limiting
**Plain:** A program or special mouse presses buttons for the player, faster and more precisely than a person could.
**Simple:** Someone drumming with a machine in a band contest. The beats are so perfectly even that judges get suspicious.

### hardware ban (HWID ban)
**Meaning:** A ban tied to identifiers of a player's computer or console instead of only the account, so that making a new account doesn't get around it. PC identifiers can be faked, and second-hand or shared machines can be hit unfairly, so appeals matter.
**Usage:** "Repeat cheaters get a hardware ban, because account bans just send them to a fresh free account."
**Related:** anti-cheat, ban appeal, trust factor, ban wave
**Plain:** The game blocks the cheater's device itself, not just their login name. HWID means hardware ID.
**Simple:** A shop that refuses entry to a person, however many different names they give at the door.

### ban appeal
**Meaning:** A process that lets a banned player ask for a review, usually through a web form tied to the account. A person checks the evidence and logs, lifts or shortens the ban if it was wrong and records the outcome to improve detection.
**Usage:** "The ban appeal shows they were flagged by a broken driver check, so unban them and fix the rule."
**Related:** hardware ban, anti-cheat, player reporting, content moderation
**Plain:** A way to say "I was banned by mistake" and have someone look at it again.
**Simple:** Contesting a parking ticket: you explain your side, someone checks the photos, and the fine stays or goes.

### DDoS on game servers
**Meaning:** A distributed denial of service attack floods a game server or its network with traffic so that players lag or disconnect, sometimes to sabotage a match. Hosts counter it with upstream traffic filtering, relay networks that hide server IPs and monitoring that spots sudden traffic spikes.
**Usage:** "Route matches through relays so players never see the server IP, that makes DDoS much harder."
**Related:** relay server, Steam Datagram Relay, rate limiting, backend outage
**Plain:** DDoS means many computers sending junk to a server at once, so real players can't get through.
**Simple:** Hundreds of prank callers keeping a shop's phone busy so that actual customers never reach anyone.

### visibility culling for cheats (server-side fog of war)
**Meaning:** The server only sends a client data about enemies and objects that the player could see or soon see. A wallhack or map hack then has little to reveal. The checks cost server time and need a safety margin so enemies don't pop in late.
**Usage:** "Add server-side fog of war, right now every client gets the positions of all enemies on the map."
**Related:** interest management, wallhack, server authority, fog of war
**Plain:** Your device is never told where hidden opponents are, so a cheat has nothing to show.
**Simple:** A game host who only hands you the cards you may see. Peeking at your own hand can't reveal anyone else's.

### packet batching (message aggregation)
**Meaning:** Collecting many small game messages over a tick and sending them together in one network packet. This avoids paying header overhead for each message and lowers the number of packets, as long as the batch stays under the size limit and urgent data isn't delayed.
**Usage:** "We send one packet per bullet right now, batch everything per tick and the overhead drops a lot."
**Related:** MTU, bandwidth, send rate, snapshot
**Plain:** Instead of sending lots of tiny messages one by one, the game bundles them and sends them together.
**Simple:** Carrying all the dirty plates to the sink on one tray instead of walking back and forth for each spoon.

### MTU (maximum packet size in games)
**Meaning:** The largest packet a network link can carry in one piece, often about 1500 bytes on home internet and sometimes less. Game networking keeps UDP packets below a safe size, because fragmented packets are lost more easily: losing one fragment loses the whole packet.
**Usage:** "The join snapshot is way over the MTU, split it into our own chunks and resend the missing ones."
**Related:** packet batching, UDP, packet loss, fragmentation
**Plain:** MTU means maximum transmission unit, the biggest parcel of data the network can carry at once. Games keep their parcels small enough.
**Simple:** A sofa too big for the elevator gets taken apart, and if one part goes missing you have no sofa.

### acks (acknowledgements)
**Meaning:** Small confirmations that tell the sender which packets arrived. Game protocols built on UDP often put a sequence number on every packet and send back the latest number received plus a bit field for earlier ones, then resend only the important data that is missing.
**Usage:** "We haven't had an ack for that spawn message, send it again with the next packet."
**Related:** UDP, reliable ordered messages, packet loss, sequence number
**Plain:** The receiver answers "got it" so the sender knows what arrived and what needs to be sent again.
**Simple:** Reading a phone number to someone who repeats the parts they heard, so you only say the missing digits again.

### heartbeat (keep-alive message)
**Meaning:** A small message sent at regular intervals when there may be nothing else to say, so both sides know the connection is alive. It also keeps router mappings open. A server can likewise report to the backend by heartbeat that it can still take matches.
**Usage:** "The lobby drops people who sit still because we stopped sending the heartbeat from the menu."
**Related:** connection timeout, NAT traversal, ping, health check
**Plain:** A tiny "I'm still here" signal sent again and again, so the other side notices when someone disappears.
**Simple:** On a long phone call you say "mm-hm" now and then. If the other person hears nothing for a while, they ask whether you're there.

### connection timeout (timed out, lost connection)
**Meaning:** Ending a connection after no packets have arrived for a set time. Too short a limit drops players over brief hiccups or long level loads, too long leaves frozen characters in the match. Games often show a warning first and allow reconnecting.
**Usage:** "Players time out while the map loads because the main thread stops answering for too long."
**Related:** heartbeat, reconnection, packet loss, loading screen
**Plain:** If the game hears nothing from you for a while, it decides you are gone and removes you.
**Simple:** Waiting for a friend at a café: after a certain while you give up the second chair.

### jitter buffer (network jitter smoothing)
**Meaning:** A short holding area where received updates or voice packets wait a moment before use, so that uneven arrival times become a steady stream. A bigger buffer hides more jitter but adds delay, and many games adjust its size to the connection.
**Usage:** "Remote players stutter on Wi-Fi, grow the jitter buffer by a tick or two when arrivals get uneven."
**Related:** interpolation, jitter, packet loss, input delay
**Plain:** The game waits a tiny bit and lines up incoming messages, so things move smoothly even when the messages arrive unevenly.
**Simple:** A water tank on a roof: rain arrives in bursts, but the tap below runs evenly.

### send rate (update rate)
**Meaning:** How many times per second a server or client sends state updates or input over the network. It can be lower than the simulation tick rate to save bandwidth, and distant or less important objects are often updated less often than nearby ones.
**Usage:** "Simulate at 60 ticks but keep the send rate at 30, and interpolate on the client."
**Related:** tick rate, interpolation, bandwidth, relevancy
**Plain:** How often the game sends news about what is happening to the other players.
**Simple:** A sports reporter watches every second of the match but sends a text update only once a minute.

### trust factor (behavior score)
**Meaning:** A hidden or visible score built from signals such as reports, abandoned matches and account history. Matchmaking tends to group players with similar scores, which keeps likely cheaters and abusive players together. Studios usually keep the exact formula secret so it is harder to game.
**Usage:** "Leavers get a lower behavior score, so they mostly queue with other leavers."
**Related:** matchmaking, player reporting, hardware ban, shadow ban
**Plain:** The game keeps a private note on how well you behave and prefers to pair well-behaved players with each other.
**Simple:** A host who quietly seats the loud guests at one table, so everyone else can eat in peace.

### team balancing (auto-balance)
**Meaning:** Distributing players so both teams have similar size and skill, either when the match is formed or by moving someone during it. Parties should stay together, and a forced switch mid-match often annoys people, so games usually pick recent joiners or dead players.
**Usage:** "Auto-balance shouldn't move someone who just spent ten minutes building up their character."
**Related:** skill-based matchmaking, TrueSkill, backfill, party
**Plain:** The game mixes players so one side doesn't crush the other.
**Simple:** Picking teams for a park football game, then sending one player across when three people suddenly go home.

### backend outage (server down status)
**Meaning:** A failure of online services such as login, matchmaking or the store that the game depends on. The client should detect it, show a clear message and a status source, retry with growing delays and keep offline parts usable instead of hanging on a spinner.
**Usage:** "During the backend outage every client retried instantly and kept the login service from coming back up."
**Related:** exponential backoff, server maintenance, offline mode, login queue
**Plain:** The computers behind the online game have broken down. A good game tells you so instead of just loading forever.
**Simple:** A closed road with a clear sign and a detour is annoying. The same road with no sign has drivers circling for an hour.

### offline mode (single-player fallback)
**Meaning:** A way to keep playing without a connection, usually solo or against bots, with progress saved locally. Online features such as leaderboards, shops and events are disabled, and anything earned offline needs rules before it may sync into online accounts.
**Usage:** "Progress from offline mode stays in a separate save, otherwise people edit it and upload it."
**Related:** always-online requirement, cloud save, bot, save file
**Plain:** The game still works without internet, though some features that need other players are switched off.
**Simple:** A music app playing your downloaded songs on a plane: the basics work, but nothing new arrives until you land.

### always-online requirement (online-only)
**Meaning:** A design in which the game won't run, even solo, without a live connection to the publisher's servers. It helps enforce server-side saves and limit cheating or piracy, but players lose access during outages, on bad connections and once the servers shut down.
**Usage:** "If the campaign is online-only, plan now what happens to it when the servers are retired."
**Related:** offline mode, DRM, live service game, backend outage
**Plain:** You can't play at all without internet, even when you are playing by yourself.
**Simple:** A vending machine that only sells a drink after phoning head office. No signal, no drink.

### Steam Networking Sockets (Steam Datagram Relay)
**Meaning:** Valve's networking library for games, with message-based connections that can be reliable or unreliable, fragmentation and encryption. On Steam it can route traffic through Valve's relay network, Steam Datagram Relay, which hides player IP addresses. An open-source version of the library also exists.
**Usage:** "Use Steam Networking Sockets with relays, then we don't have to do our own NAT punching."
**Related:** relay server, UDP, NAT traversal, Steamworks
**Plain:** A ready-made toolkit from the company behind the Steam game store for sending game data safely between computers.
**Simple:** A private courier network: you hand over the parcel, and it travels through the courier's own depots without revealing your home address.

### Epic Online Services (EOS)
**Meaning:** A free set of online services from Epic Games that works with different engines and platforms. It offers accounts, friends, lobbies, matchmaking, peer-to-peer relay, voice, leaderboards, achievements and anti-cheat, so a small team doesn't have to build that backend itself.
**Usage:** "We use EOS lobbies for crossplay, so friends on different stores can still join each other."
**Related:** crossplay, lobby, matchmaking, account linking
**Plain:** A bundle of ready-made online features, such as friend lists and matchmaking, that game makers can plug into their own game.
**Simple:** Renting an office with reception, phones and security already in place instead of setting all of it up yourself.

### FishNet (Fish-Networking)
**Meaning:** A free networking library for Unity with server authority, remote procedure calls, synchronized variables, interest management and built-in client-side prediction. It supports swappable transports, so the same game code can run over different connection services.
**Usage:** "We prototyped with FishNet because prediction comes built in and we didn't want to write it ourselves."
**Related:** Unity, Netcode for GameObjects, Mirror, client-side prediction
**Plain:** An add-on that gives games made with Unity the parts needed to play together over the internet.
**Simple:** A plumbing kit for a house: the pipes and valves are ready, and you decide where the water goes.

### Playroom Kit
**Meaning:** A library that adds room-based multiplayer to web and other games with little backend work. It handles room codes or links, joining, player profiles and shared state, which suits party games where phones act as controllers.
**Usage:** "For the jam we used Playroom Kit and had phones joining our browser game by room code the same day."
**Related:** room code, lobby, WebSocket, web game
**Plain:** A ready-made helper that lets friends join your game with a link or a code, without you running servers yourself.
**Simple:** A party organizer who handles the invitations and the guest list, so you only have to plan the games.

### Edgegap
**Meaning:** A hosting service that runs containerized game servers on demand at locations close to the players in a match. A matchmaker or backend asks it for a server through an API, and the instance can be shut down when the match ends.
**Usage:** "Package the headless server as a Docker image and let Edgegap start one near the players."
**Related:** dedicated server, edge computing, Docker, server region
**Plain:** A service that starts a game computer near the players only when a match needs one.
**Simple:** A pop-up stall that appears on whichever street the customers are on and packs up when they leave.
