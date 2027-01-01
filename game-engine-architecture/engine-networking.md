# Engine networking

How engines connect players and keep games in sync.

### netcode (network code)
**Meaning:** The part of a game or engine that keeps players in different places seeing a consistent match despite delay and lost data. It covers what is sent, who decides the truth, prediction, interpolation and correction.
**Usage:** "The netcode is fine on LAN, it falls apart once you add a hundred milliseconds of delay."
**Related:** client-server architecture (dedicated server), client-side prediction, rollback netcode (GGPO), replication (state replication)
**Plain:** The code that makes online play work, so everyone sees roughly the same thing even when their connections are slow.
**Simple:** Coordinating a board game by phone: you must agree on whose move counts and what happens when the line crackles.

### client-server architecture (dedicated server)
**Meaning:** A multiplayer design where one server runs the authoritative simulation and each player's client sends inputs and displays results. With a dedicated server no player hosts, which gives fairness and stability at the cost of running server machines.
**Usage:** "Ranked matches go on dedicated servers so nobody gets host advantage."
**Related:** server authority (authoritative server), listen server (player host), headless server (dedicated server build), matchmaking backend
**Plain:** All players connect to one central computer that runs the real game, and their own devices show what it says.
**Simple:** A referee with the only official scoreboard: players act, the referee decides, and everyone reads the score from there.

### listen server (player host)
**Meaning:** A setup where one player's game process is both a client and the server for everyone else. It needs no rented machines, but the host has no network delay, must be trusted and ends the session on leaving unless migration exists.
**Usage:** "For co-op a listen server is enough, we don't need to pay for hosting."
**Related:** client-server architecture (dedicated server), host migration, NAT traversal and relay
**Plain:** One of the players' computers also acts as the central computer for the match.
**Simple:** At a game night, one player is also the banker. It works, but if they go home the game stops.

### headless server (dedicated server build)
**Meaning:** A build of the game that runs the simulation without rendering, audio output or UI, made to host matches on server machines. Stripping visual assets and systems lets one machine run more instances.
**Usage:** "The headless build crashes on start, something in gameplay code assumes there's a camera."
**Related:** client-server architecture (dedicated server), build variants (platform variants), headless build, network tick rate (server tick)
**Plain:** A version of the game with no picture or sound that just keeps the rules and the match running.
**Simple:** A referee who tracks every move in a notebook without needing to watch it on a big screen.

### peer-to-peer networking (P2P)
**Meaning:** A design where players' machines send data directly to each other without a central game server, used with lockstep or rollback in games such as fighting games. Relays or connection helpers may still be needed, and cheating is harder to prevent.
**Usage:** "It's peer-to-peer, so the match is only as smooth as the weakest connection."
**Related:** rollback netcode (GGPO), deterministic lockstep, NAT traversal and relay, listen server (player host)
**Plain:** Players' computers talk straight to each other instead of going through a central game computer. P2P means peer-to-peer.
**Simple:** Friends passing notes directly across the table rather than handing every note to a teacher first.

### server authority (authoritative server)
**Meaning:** The rule that the server's simulation is the truth: clients send inputs or requests, and the server validates them and reports the result. It limits cheating, and clients need prediction so controls don't feel delayed.
**Usage:** "Never let the client tell us how much damage it did, that's the server's call."
**Related:** client-side prediction, server reconciliation, network ownership (authority, network role), anti-cheat integration
**Plain:** Only the central computer decides what really happens. Your device can ask, but not declare.
**Simple:** At a store checkout you can say what you'd like to pay, but the price in the register is what counts.

### replication (state replication)
**Meaning:** The engine mechanism that copies changes to networked objects from the authoritative machine to the others, including spawning, destroying and property updates. Developers mark what replicates and to whom, because every field costs bandwidth.
**Usage:** "The door opens for the host only, its open state isn't replicated."
**Related:** replicated variable (network variable, synced property), remote procedure call (RPC), interest management (relevancy, area of interest)
**Plain:** The game automatically keeps each player's copy of the world updated with what changed on the main computer.
**Simple:** A live sports ticker: when the score changes at the stadium, every phone following the match gets the new score.

### replicated variable (network variable, synced property)
**Meaning:** A field marked so the engine sends its new value from the authority to other machines when it changes. It delivers current state, possibly skipping intermediate values, and often offers a callback that runs on the receiver.
**Usage:** "Make health a replicated variable and update the health bar in its change callback."
**Related:** replication (state replication), remote procedure call (RPC), delta compression (delta snapshot), network ownership (authority, network role)
**Plain:** A value in the game that is automatically kept the same for all players.
**Simple:** A shared scoreboard: whoever looks sees the latest number, though they may have missed the ones in between.

### remote procedure call (RPC)
**Meaning:** In game networking, a function invoked on one machine that runs on the server or on clients, such as a request to fire or an explosion effect. It suits one-off events, while lasting state belongs in replicated variables so late joiners see it.
**Usage:** "The open door was sent as an RPC, so anyone who joins later sees it closed."
**Related:** replicated variable (network variable, synced property), reliable and unreliable messages (channels), late join (join in progress)
**Plain:** One player's game tells another computer to run a specific action. RPC stands for remote procedure call.
**Simple:** Ringing the neighbor's doorbell: you press here, and something happens over there, right at that moment.

### network ownership (authority, network role)
**Meaning:** The assignment of which machine may control an object or change its state, such as the server for enemies and a client for sending its own input. Engines check this role to decide which code runs and which RPCs are accepted.
**Usage:** "The RPC is dropped because the client doesn't own that chest."
**Related:** server authority (authoritative server), remote procedure call (RPC), client-side prediction, host migration
**Plain:** Every thing in an online game has someone who is allowed to control it, and others can only watch or ask.
**Simple:** On a shared bus, only the driver steers. Passengers can press the stop button to ask.

### network object ID (net GUID)
**Meaning:** An identifier assigned to a networked object so that server and clients can refer to the same thing in messages, since memory addresses differ between machines. Messages may arrive before the object exists locally, which the engine must handle.
**Usage:** "Send the target's network ID, not the pointer, the pointer means nothing on the other side."
**Related:** entity remapping (entity reference remapping), replication (state replication), GUID (globally unique identifier)
**Plain:** A shared number tag, so every player's game knows which object is being talked about.
**Simple:** A runner's bib number: officials at different checkpoints know they mean the same person.

### client-side prediction
**Meaning:** The client applies the player's own input immediately, such as moving or jumping, without waiting for the server. It keeps controls responsive despite delay, and the server's answer later confirms the guess or forces a correction.
**Usage:** "Predict the dash locally, otherwise it feels like wading at high ping."
**Related:** server reconciliation, server authority (authoritative server), rollback netcode (GGPO), ping (round-trip time, RTT)
**Plain:** Your game assumes your move will be accepted and shows it at once, then fixes things if the server disagrees.
**Simple:** Your messaging app shows your text immediately, and only marks it if it turns out it wasn't delivered.

### server reconciliation
**Meaning:** When an authoritative update arrives, the client resets its predicted object to the server's state for that tick and replays the inputs sent since then. Done well it is invisible, and large differences are often smoothed rather than snapped.
**Usage:** "The player rubber-bands because reconciliation replays inputs with a different delta than the server."
**Related:** client-side prediction, server authority (authoritative server), determinism, network tick rate (server tick)
**Plain:** The game compares its own guess with the official result, corrects itself and then reapplies what you did in the meantime.
**Simple:** Your bank balance shows an outdated total, so you take the official figure and subtract the purchases it doesn't include yet.

### entity interpolation (snapshot interpolation)
**Meaning:** Drawing remote objects slightly in the past and blending between two received states, so they move smoothly despite updates arriving at intervals. The added delay is a fixed cushion against jitter and loss.
**Usage:** "Other players stutter, raise the interpolation delay to cover a dropped snapshot."
**Related:** extrapolation (dead reckoning), snapshot (network snapshot), lag compensation (server rewind), linear interpolation (lerp)
**Plain:** Your screen shows other players a split second late, which lets the game fill in smooth movement between updates.
**Simple:** A flipbook drawn from two known poses: waiting until you have both lets you draw every step between them.

### extrapolation (dead reckoning)
**Meaning:** Estimating where a remote object is now from its last known position and velocity when no newer data has arrived. It hides short gaps, but sudden turns cause overshooting and a visible correction.
**Usage:** "Dead reckoning works for ships, not for players who change direction every few frames."
**Related:** entity interpolation (snapshot interpolation), client-side prediction, packet loss handling
**Plain:** When news is late, the game guesses that things kept moving the way they were, and corrects itself afterwards.
**Simple:** A friend's car enters a tunnel. You assume it keeps driving and expect it at the other end.

### lag compensation (server rewind)
**Meaning:** The server keeps a short history of positions and, when a shot arrives, moves targets back to where the shooter saw them before testing the hit. It favors accurate aim but can mean being hit just after reaching cover.
**Usage:** "Cap the rewind window, or high-ping players shoot people far behind walls."
**Related:** entity interpolation (snapshot interpolation), server authority (authoritative server), ping (round-trip time, RTT)
**Plain:** The server looks back a fraction of a second to judge your shot by what was on your screen when you fired.
**Simple:** A referee checks the replay at the moment of the kick, not where the players are now.

### rollback netcode (GGPO)
**Meaning:** Each peer runs the game immediately with its own input and a guess of the other's. When the real input differs, the game restores an earlier saved state and resimulates up to the present, which requires determinism and cheap save and load.
**Usage:** "Rollback means we can resimulate several frames in one, so the simulation has to get cheaper."
**Related:** deterministic lockstep, determinism, client-side prediction, peer-to-peer networking (P2P)
**Plain:** The game guesses what the other player is doing, and if wrong, quickly rewinds and replays. GGPO is a well-known library for this.
**Simple:** Filling in a crossword in pencil: you write your best guess, then erase and redo the few squares that turn out wrong.

### deterministic lockstep
**Meaning:** A model where machines exchange only player inputs and each runs the same simulation tick by tick, waiting until all inputs for a tick are known. Bandwidth stays small even with thousands of units, but any nondeterminism causes divergence.
**Usage:** "The strategy game syncs only commands, so one unordered map in the simulation breaks everything."
**Related:** rollback netcode (GGPO), fixed-point math, desync (desynchronization), determinism
**Plain:** Every computer plays the identical game by itself and only shares which buttons were pressed.
**Simple:** Two people playing chess by mail send only their moves, and each keeps an identical board at home.

### desync (desynchronization)
**Meaning:** The state where machines that should agree on the game no longer do, common in lockstep and rollback when floats, random numbers, iteration order or uninitialized data differ. Small differences grow until players see completely different matches.
**Usage:** "We desync after ten minutes, only between Windows and console builds."
**Related:** desync checksum (state hash), deterministic lockstep, determinism, iteration order dependence
**Plain:** Players' games drift apart, so one sees a unit alive that the other saw die.
**Simple:** Two people follow the same recipe, but one misread a spoon as a cup, and from then on the dishes differ.

### desync checksum (state hash)
**Meaning:** A hash of important simulation state that each machine computes at given ticks and compares with the others. The first mismatching tick, and hashes per subsystem, narrow down where divergence started.
**Usage:** "Log a state hash per system so we can see whether physics or AI diverges first."
**Related:** desync (desynchronization), hash function (fast non-cryptographic hash, xxHash, FNV), replay system (demo recording)
**Plain:** Each computer sums up its game world as a short number. If the numbers differ, something went out of step.
**Simple:** Two cashiers count their matching cash registers every hour. The first hour the totals differ shows where to look.

### snapshot (network snapshot)
**Meaning:** The server's description of relevant world state at one tick, sent to a client as the basis for interpolation and correction. It is usually encoded as the difference from a snapshot the client has already acknowledged.
**Usage:** "Snapshots are too big, we're sending every prop even though none of them moved."
**Related:** delta compression (delta snapshot), entity interpolation (snapshot interpolation), network tick rate (server tick), interest management (relevancy, area of interest)
**Plain:** A quick picture of how the game world looks at one moment, sent over to the players.
**Simple:** A photo of the chessboard after a turn, sent to someone who isn't in the room.

### delta compression (delta snapshot)
**Meaning:** Sending only the values that differ from a baseline the receiver has confirmed, instead of the full state. Unchanged objects cost almost nothing, and the sender must remember past states and fall back to a full update when the baseline is gone.
**Usage:** "After a long packet loss the baseline expires and the server sends a full snapshot."
**Related:** snapshot (network snapshot), bit packing (quantized network data), bandwidth budget per player
**Plain:** The game only sends what changed since last time, which saves a lot of data.
**Simple:** Telling a friend "the sofa moved to the window" instead of describing the whole living room again.

### bit packing (quantized network data)
**Meaning:** Writing values into a network message with just the bits they need, after reducing precision to what gameplay requires, such as a health value in seven bits or a compressed rotation. Sender and receiver must use the same layout.
**Usage:** "Quantize positions to centimeters and bit pack them, the packet shrinks a lot."
**Related:** delta compression (delta snapshot), bandwidth budget per player, mesh compression (quantization)
**Plain:** Squeezing game data into as little space as possible by rounding off detail nobody would notice.
**Simple:** A suitcase packed with rolled clothes and no empty boxes fits far more than one with everything folded loosely.

### interest management (relevancy, area of interest)
**Meaning:** Choosing which objects each client receives updates about, based on distance, visibility, team or gameplay rules. It cuts bandwidth in large games and keeps hidden information away from cheats.
**Usage:** "Don't replicate enemies behind the whole mountain, that's a free wallhack and wasted bandwidth."
**Related:** network priority (net priority accumulator), spatial query (radius query, nearest neighbor), bandwidth budget per player
**Plain:** Each player is only told about things that matter to them, such as what is nearby.
**Simple:** A local newspaper reports your town's roadworks, not every pothole in the country.

### network priority (net priority accumulator)
**Meaning:** A scheme for deciding which object updates fit into a limited packet. Each object gathers priority over time, weighted by importance and distance, the highest are sent first and their score resets, so less important ones still get through eventually.
**Usage:** "Debris never updates because players always outrank it, let the accumulator grow faster."
**Related:** interest management (relevancy, area of interest), bandwidth budget per player, send rate (net update frequency)
**Plain:** When not everything fits in one message, the game sends the most urgent things first without forgetting the rest forever.
**Simple:** A waiting room where urgent cases go first, but someone who has waited long enough eventually moves to the front.

### network tick rate (server tick)
**Meaning:** The number of simulation steps or network updates a server processes each second. A higher rate lowers delay and improves hit precision but costs more CPU and bandwidth, and the simulation rate and send rate may differ.
**Usage:** "Doubling the tick rate halves the time budget the server has per tick."
**Related:** send rate (net update frequency), fixed timestep, bandwidth budget per player, headless server (dedicated server build)
**Plain:** How often per second the central computer updates the match.
**Simple:** A clerk who checks the inbox twice as often answers sooner, but has half as long for each round.

### send rate (net update frequency)
**Meaning:** How many times per second updates are sent, per connection or per object, independent of how often the simulation runs. Important objects can be sent often and slow-changing ones rarely to save bandwidth.
**Usage:** "Drop the update frequency on the scenery actors, they change once a minute."
**Related:** network tick rate (server tick), network priority (net priority accumulator), entity interpolation (snapshot interpolation)
**Plain:** How often news about an object goes out to players, which can differ from how often the game calculates it.
**Simple:** A gardener checks a fast-growing vine daily and an old oak once a season.

### jitter buffer (input buffer)
**Meaning:** A short queue that holds incoming inputs or state updates for a moment so they can be consumed at a steady rate despite uneven arrival. A larger buffer absorbs more jitter and adds more delay.
**Usage:** "The server's input buffer runs dry on Wi-Fi players, grow it by a tick when that happens."
**Related:** network tick rate (server tick), packet loss handling, entity interpolation (snapshot interpolation), ping (round-trip time, RTT)
**Plain:** The game waits a tiny bit and lines messages up, so irregular arrival doesn't cause stuttering.
**Simple:** A water tank on the roof: the supply arrives in spurts, but the tap downstairs flows evenly.

### ping (round-trip time, RTT)
**Meaning:** The time a message takes to reach the server or peer and come back, in milliseconds. Netcode uses it to size prediction, buffering and rewind, and players see it as the delay indicator in menus.
**Usage:** "Test with 150 ping before you call the grapple hook finished."
**Related:** jitter buffer (input buffer), network simulator (simulated lag), lag compensation (server rewind), client-side prediction
**Plain:** How long it takes your action to travel to the server and for the answer to get back. Lower is better.
**Simple:** Shouting across a valley and timing how long until the echo returns.

### packet loss handling
**Meaning:** The engine's rules for data that never arrives: resend important messages, skip outdated state because newer values follow, and repeat recent inputs in later packets. Interpolation buffers hide short gaps.
**Usage:** "Send the last few inputs in every packet so one lost packet doesn't drop a jump."
**Related:** reliable and unreliable messages (channels), UDP in games (game transport), jitter buffer (input buffer), extrapolation (dead reckoning)
**Plain:** Some messages get lost on the internet. The game decides which to send again and which no longer matter.
**Simple:** If you miss an old weather report you wait for the next one, but a missed party invitation gets sent again.

### reliable and unreliable messages (channels)
**Meaning:** Two delivery choices in game networking: reliable messages are resent until acknowledged, often in order, while unreliable ones may be lost. Channels keep ordered streams apart so a stalled chat message doesn't hold back gameplay data.
**Usage:** "Movement goes unreliable, the match result goes reliable."
**Related:** reliable UDP library (ENet, KCP), packet loss handling, remote procedure call (RPC), UDP in games (game transport)
**Plain:** Some information must arrive for sure, while other information is replaced so quickly that losing a bit doesn't matter.
**Simple:** A registered letter is tracked until it arrives, whereas a flyer is dropped off once and forgotten.

### UDP in games (game transport)
**Meaning:** Real-time games commonly send state over UDP, which delivers separate packets with no retransmission or ordering. This avoids TCP's stall while a lost segment is resent, and the game adds only the guarantees it needs.
**Usage:** "TCP freezes the match on every lost packet, that's why the gameplay channel is UDP."
**Related:** reliable UDP library (ENet, KCP), packet loss handling, reliable and unreliable messages (channels), WebRTC and WebSocket transport
**Plain:** UDP, short for User Datagram Protocol, is a fast way to send data that doesn't stop to recover lost pieces. Fresh news matters more than old.
**Simple:** A live commentator keeps talking if you miss a word, rather than rewinding and making you fall behind.

### reliable UDP library (ENet, KCP)
**Meaning:** A library that adds acknowledgment, resending, ordering and often channels on top of UDP, so a game can choose per message what must arrive. ENet offers reliable and unreliable channels, while KCP is a protocol focused on fast retransmission.
**Usage:** "Don't write your own acks, ENet already handles that."
**Related:** UDP in games (game transport), reliable and unreliable messages (channels), packet loss handling
**Plain:** Ready-made code that makes a fast but careless way of sending data dependable where the game needs it.
**Simple:** Adding delivery tracking to a quick courier service, only for the parcels that are important.

### late join (join in progress)
**Meaning:** Letting a player enter a running match by sending the current state of the world, including everything changed since the start, before normal updates begin. Anything that existed only as a past one-off event is missed.
**Usage:** "Joiners see destroyed bridges intact, destruction has to be state, not just an RPC."
**Related:** replication (state replication), remote procedure call (RPC), snapshot (network snapshot), host migration
**Plain:** Joining a game that has already started, and getting everything set up as it currently is.
**Simple:** Arriving halfway through a board game, you need to see the current board, not hear only the next move.

### host migration
**Meaning:** Moving the server role to another player's machine when the host leaves or drops, so the session continues. The new host needs enough state and authority, and clients must reconnect, which causes a pause and is hard to add late.
**Usage:** "If the host quits, everyone is kicked, we never built host migration."
**Related:** listen server (player host), network ownership (authority, network role), late join (join in progress)
**Plain:** When the player running the match leaves, another player's computer takes over so the game can go on.
**Simple:** The person keeping score goes home, so someone else takes the sheet and carries on from the last entry.

### network session (online session, lobby)
**Meaning:** The group of players connected or about to connect to one match, with settings such as map, mode and slots. The engine wraps platform services to create, find, join and leave sessions, and a lobby is the waiting stage before play.
**Usage:** "The invite joins the lobby but the session already says it's full."
**Related:** matchmaking backend, host migration, platform services, Epic Online Services (EOS)
**Plain:** The online room where players gather for a particular match.
**Simple:** A table reserved at a restaurant: it has a set number of seats, friends arrive, and then the meal begins.

### NAT traversal and relay
**Meaning:** Techniques for connecting players behind home routers that hide their addresses. Hole punching tries to open a direct path with a helper server's assistance, and when that fails a relay server forwards all traffic.
**Usage:** "Direct connect fails for some players, fall back to the relay instead of showing an error."
**Related:** peer-to-peer networking (P2P), listen server (player host), Steamworks SDK (Steam networking), Epic Online Services (EOS)
**Plain:** Home internet boxes block incoming connections, so games need tricks or a go-between to connect players. NAT means network address translation.
**Simple:** Two people in buildings with locked front doors either agree to open them at once, or leave parcels with a shared courier.

### network clock synchronization (server time estimate)
**Meaning:** The client's estimate of the server's current tick, worked out from timestamps and round-trip measurements and adjusted gradually. Prediction, interpolation and input timing all depend on it being stable.
**Usage:** "The client clock drifts ahead, so its inputs sit in the server buffer longer and longer."
**Related:** ping (round-trip time, RTT), network tick rate (server tick), jitter buffer (input buffer), simulation clock
**Plain:** Your game works out what time the server thinks it is, so both can talk about the same moments.
**Simple:** Setting your watch by a radio time signal, allowing for the moment the sound takes to reach you.

### network simulator (simulated lag)
**Meaning:** A built-in or external tool that adds artificial delay, jitter, packet loss and reordering to game traffic. It lets developers see netcode problems on one desk that would otherwise appear only with real players.
**Usage:** "Turn on five percent loss in the simulator and try the reload again."
**Related:** ping (round-trip time, RTT), packet loss handling, play in editor (PIE, play mode)
**Plain:** A switch that fakes a bad internet connection, so problems can be found and fixed before release.
**Simple:** Testing a raincoat under a shower instead of waiting for the next storm.

### bandwidth budget per player
**Meaning:** The amount of data per second the netcode allows to and from each client. It drives update rates, quantization and relevancy, and on the server the total grows with player count, which affects hosting cost.
**Usage:** "Vehicles blew the per-player budget, cut their update rate at long range."
**Related:** delta compression (delta snapshot), bit packing (quantized network data), network priority (net priority accumulator), interest management (relevancy, area of interest)
**Plain:** A limit on how much data the game may send to each player, so slower connections can keep up.
**Simple:** A carry-on weight limit: you decide what really needs to come along and what stays home.

### Steamworks SDK (Steam networking)
**Meaning:** Valve's kit for connecting a game to Steam, covering achievements, lobbies, matchmaking and networking. Its networking can route player traffic through Valve's relay network, which also hides players' IP addresses from each other.
**Usage:** "Use the Steam relay and we don't have to solve NAT punching ourselves."
**Related:** Epic Online Services (EOS), NAT traversal and relay, achievement and trophy interface, platform services
**Plain:** A software kit for game makers to use Steam's online features. SDK means software development kit.
**Simple:** A shopping center offering stores ready-made security, parking and deliveries instead of each arranging their own.

### Epic Online Services (EOS)
**Meaning:** A free set of online services from Epic for games on various engines and platforms, including accounts, lobbies, matchmaking, peer connections, achievements and voice chat. Engines integrate it through its SDK behind their platform layer.
**Usage:** "We use EOS lobbies so PC and console players can find each other."
**Related:** Steamworks SDK (Steam networking), network session (online session, lobby), matchmaking backend, platform services
**Plain:** A free toolbox of online features, such as friend lists and match finding, that game makers can plug in.
**Simple:** Renting a ready-made call center instead of building your own phone system before opening a business.

### packet (network packet)
**Meaning:** One unit of data sent between machines, which in a game carries inputs, snapshot pieces, events and acknowledgments. Engines keep it under the network's size limit, since oversized ones are fragmented and losing any fragment loses the whole.
**Usage:** "That RPC pushes us past one packet, split it or trim the data."
**Related:** UDP in games (game transport), snapshot (network snapshot), packet loss handling, bit packing (quantized network data)
**Plain:** A small parcel of information sent over the internet. Online games send many of them every second.
**Simple:** Postcards instead of one giant letter: each is small, travels on its own and may arrive late or not at all.

### anti-cheat integration
**Meaning:** Hooking a protection system into the engine and build so it can check game files, memory and the running environment and report tampering. It complements server-side validation and affects modding, debugging and platform support.
**Usage:** "The new overlay gets flagged, check the anti-cheat integration before shipping it."
**Related:** server authority (authoritative server), Epic Online Services (EOS), pak file mounting (archive mounting)
**Plain:** Adding a watchdog to the game that looks for signs that someone has tampered with it to gain an unfair advantage.
**Simple:** Exam supervisors watch for crib notes, while the marking is still done fairly by someone else.

### client (game client)
**Meaning:** The copy of the game running on a player's device, which gathers input, sends it to the server or peers, predicts some results and renders the match. In server-authoritative games it is never trusted to decide outcomes.
**Usage:** "It's only broken on clients, the host has the data locally so you never notice."
**Related:** client-server architecture (dedicated server), client-side prediction, listen server (player host), server authority (authoritative server)
**Plain:** The game on your own device, which shows the match and passes your actions on.
**Simple:** A TV remote and screen: you press buttons and watch, while the broadcast is produced elsewhere.

### matchmaking backend
**Meaning:** The online service that queues players, groups them by skill, region and ping, picks or starts a game server and hands each client the connection details. It runs separately from the game's simulation.
**Usage:** "Players sit in queue forever because the backend won't widen the skill range."
**Related:** network session (online session, lobby), client-server architecture (dedicated server), ping (round-trip time, RTT), Epic Online Services (EOS)
**Plain:** The service behind the "find match" button that puts suitable players together and gives them a place to play.
**Simple:** A host at a busy restaurant seats people who fit together at free tables.

### WebRTC and WebSocket transport
**Meaning:** The two usual ways browser games exchange data in real time. WebSocket is a reliable, ordered connection to a server over TCP, while WebRTC data channels can be unreliable and unordered and can connect peers directly.
**Usage:** "WebSocket is fine for the card game, the shooter needs WebRTC data channels."
**Related:** UDP in games (game transport), reliable and unreliable messages (channels), peer-to-peer networking (P2P), NAT traversal and relay
**Plain:** Two methods that let games in a web browser send information back and forth live: one is very dependable, the other can favor speed.
**Simple:** A conveyor belt delivers everything in order but stops for a jam, while tossed balls keep coming even if one drops.
