# Networking and online play

Online play, matchmaking and network terms on consoles.

### netcode
**Meaning:** The code that keeps an online match consistent: what is sent, who decides the outcome and how delay and loss are hidden. Console netcode must also handle suspend, platform sessions and players on different hardware.
**Usage:** "The netcode holds up on wired kits, but on home Wi-Fi hits stop registering."
**Related:** client-side prediction, rollback netcode, server authoritative, tick rate (server tick rate)
**Plain:** Netcode is the part of a game that lets people far apart see the same match.
**Simple:** Playing chess by phone needs agreed rules for announcing moves and for what happens if the line crackles.

### online multiplayer
**Meaning:** Players on separate consoles sharing a game over the internet. On consoles it depends on platform accounts, sessions and invitations, online privacy settings, sometimes a paid subscription, and certification rules for disconnects.
**Usage:** "Online multiplayer adds a whole set of cert cases around invites and restricted accounts."
**Related:** matchmaking (online matchmaking), session (online session, game session), online multiplayer subscription gate (online play entitlement), cross-platform play (cross-play)
**Plain:** People in different homes play the same game together over the internet.
**Simple:** A board game played across town, with everyone moving pieces on their own copy of the board.

### dedicated server
**Meaning:** A server program without a player or screen that runs the match, hosted by the publisher or a cloud service. All consoles connect to it, which avoids host advantage and supports fairer cross-play.
**Usage:** "Ranked matches go on dedicated servers, private lobbies can stay player hosted."
**Related:** listen server (player host), server authoritative, peer-to-peer (P2P multiplayer), server capacity planning (launch load)
**Plain:** It is a separate computer on the internet whose only job is to run the match for everyone.
**Simple:** A neutral referee who doesn't play for either team.

### peer-to-peer (P2P multiplayer)
**Meaning:** Consoles exchanging game data directly instead of through a game server. It saves hosting cost but needs NAT traversal or relays, exposes weak connections and makes cheating harder to stop.
**Usage:** "Two players can't connect in P2P, both are on strict NAT, so route them through a relay."
**Related:** NAT traversal (hole punching), relay (server relay), host migration, dedicated server
**Plain:** The players' consoles talk to each other directly rather than going through a central computer.
**Simple:** Friends passing notes hand to hand instead of using a mail carrier.

### listen server (player host)
**Meaning:** A setup where one player's console runs the authoritative game while that player also plays. It needs no rented servers, but the host has less delay and the match depends on their connection.
**Usage:** "The host suspended their console and the whole listen server froze for everyone."
**Related:** dedicated server, host migration, peer-to-peer (P2P multiplayer), server authoritative
**Plain:** One player's console is in charge of the match, and the others connect to it.
**Simple:** One child in the playground game keeps the score while also playing, and gets to see everything first.

### host migration
**Meaning:** Moving the host role to another console when the current host quits or loses connection, so the match continues. The new host needs an up-to-date copy of the game state, which makes it tricky to get right.
**Usage:** "Host migration works in the lobby but loses the score if it happens mid-round."
**Related:** listen server (player host), peer-to-peer (P2P multiplayer), dropped connection grace period (reconnect), session (online session, game session)
**Plain:** If the player running the match leaves, another player's console takes over and the game goes on.
**Simple:** The person keeping the score goes home, and someone else picks up the scoresheet.

### client (game client)
**Meaning:** The copy of the game running on a player's console that sends input, receives state and draws the result. In a server-based design it is not trusted to decide things like damage or purchases.
**Usage:** "The client only asks to open the chest, the server decides what's inside."
**Related:** server authoritative, dedicated server, client-side prediction, backend (game backend)
**Plain:** The client is the game on your own console, which talks to a central computer.
**Simple:** A diner at a table orders and eats, while the kitchen decides what can actually be served.

### server authoritative
**Meaning:** A design where the server holds the true game state and validates every action. A modified console can only send requests, so impossible movement or invented items are rejected.
**Usage:** "Make currency server authoritative, never accept a balance sent by the console."
**Related:** anti-cheat, client-side prediction, dedicated server, receipt validation (purchase receipt)
**Plain:** The central computer has the last word on what happened, not the player's machine.
**Simple:** The bank's records count, not the balance you wrote in your own notebook.

### ping (round-trip time)
**Meaning:** The time a message takes to travel from a console to a server or peer and back, in milliseconds. Games measure it to pick hosts and regions and show it as a connection quality indicator.
**Usage:** "Don't put players with high ping into ranked if a closer region has space."
**Related:** latency (network latency), jitter, region selection (server region), lag compensation
**Plain:** Ping is how long it takes for your console to get an answer from across the internet.
**Simple:** Shouting across a valley and timing how long until the echo comes back.

### packet loss
**Meaning:** Some network messages never arriving. Console games on home Wi-Fi meet it often, so netcode resends what must arrive, such as purchases or round results, and lets newer data replace lost position updates.
**Usage:** "With five percent packet loss injected on the kit, the door stays closed for one player."
**Related:** jitter, netcode, ping (round-trip time), wired connection (Ethernet deployment)
**Plain:** Bits of information get lost on the way over the internet, which can cause jumps or missed actions.
**Simple:** Some postcards from a trip never arrive; you only care if the lost one had important news.

### jitter
**Meaning:** Variation in how long network messages take, so they arrive unevenly even when the average delay is fine. Games absorb it with a short buffer before using remote data.
**Usage:** "Ping looks good, but jitter is making other players stutter."
**Related:** ping (round-trip time), interpolation (network interpolation), packet loss, input buffering
**Plain:** Messages arrive at irregular moments, some quickly and some late.
**Simple:** Buses scheduled every ten minutes that arrive after two, then eighteen, then ten.

### tick rate (server tick rate)
**Meaning:** How many times per second the server advances the simulation and processes input. A higher rate reacts more precisely but costs more server CPU and bandwidth; it is separate from the console's frame rate.
**Usage:** "We render at 60 but the server ticks at 30, so interpolate between updates."
**Related:** netcode, interpolation (network interpolation), dedicated server, server capacity planning (launch load)
**Plain:** It is how often the central computer updates the match.
**Simple:** A referee who looks up thirty times a second catches more than one who looks up ten times.

### client-side prediction
**Meaning:** The console showing the result of its own player's input immediately, before the server confirms it. When the server's answer differs, the game corrects the position, ideally smoothly.
**Usage:** "Without client-side prediction, every jump feels a quarter of a second late."
**Related:** server authoritative, lag compensation, interpolation (network interpolation), rollback netcode
**Plain:** Your console guesses that your move will be accepted and shows it right away, fixing it if not.
**Simple:** You start walking when the light is about to turn green, and step back if it doesn't.

### rollback netcode
**Meaning:** A technique that predicts remote input, and when the real input arrives late and differs, restores an earlier state and re-simulates the frames since. It is common in fighting games and needs deterministic, quickly re-runnable logic.
**Usage:** "Rollback has to re-run eight frames inside one, so the combat simulation must be cheap."
**Related:** lockstep (deterministic lockstep), client-side prediction, desync (desynchronization), input buffering
**Plain:** The game guesses what the other player will do, and if the guess was wrong it quickly rewinds and replays.
**Simple:** You sketch your partner's next chess move in pencil, and erase and redo it when you hear the real one.

### lockstep (deterministic lockstep)
**Meaning:** Every console simulates the game from the same inputs and advances only when it has them all. Little data is sent, but the slowest connection sets the pace and any difference in calculation breaks sync.
**Usage:** "In lockstep one player's bad Wi-Fi stalls all four consoles."
**Related:** rollback netcode, desync (desynchronization), deterministic performance (predictable performance), peer-to-peer (P2P multiplayer)
**Plain:** All consoles wait for everyone's button presses and then take the same next step together.
**Simple:** Rowers in a boat who pull only when all are ready, so one slow rower slows everyone.

### lag compensation
**Meaning:** The server rewinding its record of positions to what a player saw when they acted, then judging the hit from that moment. It makes aiming feel fair with delay, at the cost of occasional hits after cover.
**Usage:** "The lag compensation window is too long, players get hit well after ducking behind the wall."
**Related:** client-side prediction, server authoritative, ping (round-trip time), interpolation (network interpolation)
**Plain:** The central computer takes your delay into account, so a shot that looked good on your screen still counts.
**Simple:** A judge reviewing a replay to see where everyone stood at the moment you threw the ball.

### interpolation (network interpolation)
**Meaning:** Drawing other players moving smoothly between position updates received from the network, usually by showing them slightly in the past. It hides low update rates and jitter.
**Usage:** "Remote players teleport because interpolation is off on the platform build."
**Related:** tick rate (server tick rate), jitter, client-side prediction, lag compensation
**Plain:** The game fills in the movement between the reports it gets, so others glide instead of jumping.
**Simple:** Given where a friend was at noon and at one o'clock, you draw the path walked in between.

### desync (desynchronization)
**Meaning:** Two or more consoles ending up with different game states, such as an enemy alive on one and dead on another. It is found by comparing state checksums and often comes from non-deterministic code or lost data.
**Usage:** "Cross-play desyncs show up after ten minutes, log a checksum every second to find the first one."
**Related:** lockstep (deterministic lockstep), rollback netcode, server authoritative, cross-platform play (cross-play)
**Plain:** The players' machines no longer agree about what is happening in the game.
**Simple:** Two clocks set together that slowly drift apart until they show different times.

### NAT type (open, moderate, strict)
**Meaning:** A console's label for how its router handles incoming connections, which decides who it can reach directly. Names vary by platform; strict types often need a relay or can't join some player-hosted matches.
**Usage:** "The tester with strict NAT never finds a lobby, check that the relay fallback kicks in."
**Related:** NAT traversal (hole punching), relay (server relay), peer-to-peer (P2P multiplayer), network error handling (offline behaviour)
**Plain:** NAT (network address translation) is what your home router does, and this label says how easily other players can reach you through it.
**Simple:** A building doorman: one lets any guest in, another only those you went out to invite.

### cross-play matchmaking pool
**Meaning:** The set of players who can be matched together, defined by platforms, input types, game version and player choice. Splitting pools improves fairness but lengthens waiting times.
**Usage:** "Keep console pads in their own pool by default and let players opt into the PC one."
**Related:** cross-platform play (cross-play), cross-play opt-out (crossplay toggle), skill-based matchmaking (SBMM), aim assist
**Plain:** It is the group of people the game can pair you with, across different machines.
**Simple:** A sports club deciding whether juniors and adults train together: a bigger group, or a more even one.

### dropped connection grace period (reconnect)
**Meaning:** A time window in which a disconnected player's slot and character are held so they can return, for example after a network blip or a short suspend. After it expires the game removes or replaces them.
**Usage:** "Give a minute of grace, quick resume brings people back right after we've kicked them."
**Related:** connection loss (network disconnect), suspend/resume semantics, host migration, session expiry (token expiry)
**Plain:** If your connection drops, the game saves your seat for a short while so you can come back.
**Simple:** A restaurant holds your table for fifteen minutes before giving it away.

### region selection (server region)
**Meaning:** Choosing which group of servers a player uses, usually by measured delay, sometimes by hand. It affects responsiveness and how many opponents are available, especially for small platforms.
**Usage:** "Default to the lowest-ping region, but let friends pick one they can all reach."
**Related:** ping (round-trip time), dedicated server, cross-play matchmaking pool, matchmaking (online matchmaking)
**Plain:** The game picks servers close to you so it reacts faster.
**Simple:** Shopping at the branch nearest home, unless you agreed to meet friends at one in the middle.

### backend (game backend)
**Meaning:** The online services behind a console game that store accounts, progress, inventories, events and matchmaking data. It links platform identities to game players and must respect each platform's data and purchase rules.
**Usage:** "The backend has to accept sign-ins from three consoles and map them to one player."
**Related:** title server (publisher server), platform token exchange, account linking (cross-platform linking), PlayFab
**Plain:** The backend is the part of the game that runs on the company's computers and remembers your things.
**Simple:** The records room of a club: members play in the hall, while their files are kept in the back.

### REST API (web API for games)
**Meaning:** A web interface used over HTTPS with requests on resources, often carrying JSON. Console games and their servers use such APIs for platform and game services such as ownership checks or leaderboards, within rate limits.
**Usage:** "Cache the leaderboard, calling that REST API every frame will get us throttled."
**Related:** rate limiting (service rate limits), retry policy (service retry), title server (publisher server), WebSocket connection (persistent connection)
**Plain:** REST is a common style for programs to ask each other for data over the web. API means the list of things you can ask.
**Simple:** Ordering from a catalog: you send a request for one item and get one reply back.

### WebSocket connection (persistent connection)
**Meaning:** A single long-lived connection over which server and game can both send messages at any time. Live service features such as chat, invites or store updates use it; after suspend the game must reconnect.
**Usage:** "The WebSocket is dead after resume, but we still think we're subscribed."
**Related:** REST API (web API for games), suspend/resume semantics, service callbacks (service event callbacks), push notifications (remote notifications)
**Plain:** It is a line to a server that stays open, so news can arrive without the game having to keep asking.
**Simple:** Staying on a phone call instead of hanging up and redialing for every new question.

### authentication ticket (server-side token verification)
**Meaning:** A signed proof the console obtains from the platform for the signed-in user. The game sends it to its server, which verifies it before trusting who the player is.
**Usage:** "Validate the ticket on the server, don't just take the account ID the console sends."
**Related:** platform token exchange, session token (service session), sign-in (authentication, platform sign-in), server authoritative
**Plain:** It is a stamped pass from the console maker that shows the game's server you really are you.
**Simple:** A concert wristband: the door staff check that it is genuine instead of believing what you say.

### title server (publisher server)
**Meaning:** A server run by the publisher or developer for a specific game that talks to platform web services with its own credentials, for tasks such as verifying players, granting items or posting results.
**Usage:** "Only the title server may grant the reward, the console never gets that permission."
**Related:** backend (game backend), authentication ticket (server-side token verification), entitlement check, dedicated server
**Plain:** It is the game company's own computer that deals with the console maker's services on the game's behalf.
**Simple:** A shop's office manager who alone holds the company card for dealing with suppliers.

### NEX and NPLN (Nintendo online libraries)
**Meaning:** Nintendo's online service technologies for games, offering features such as matchmaking, sessions and data storage. NEX is the older system, NPLN a newer one; details are available to licensed developers.
**Usage:** "Check which online library the existing Switch code uses before we plan the server changes."
**Related:** Nintendo Switch Online, matchmaking (online matchmaking), platform services, Nintendo Developer Portal
**Plain:** These are Nintendo's ready-made building blocks that let games connect players online.
**Simple:** A community hall that already provides tables and a sign-up list, so each club doesn't build its own.

### PlayFab
**Meaning:** Microsoft's backend platform for games, covering player accounts, data, economy, matchmaking, multiplayer servers and live operations. It works with consoles, PC and mobile, not only Xbox.
**Usage:** "We use PlayFab for inventory, and link each console login to the same player."
**Related:** backend (game backend), live service, platform token exchange, MPSD (Multiplayer Session Directory)
**Plain:** PlayFab is a rented set of online services that a game can use instead of building its own.
**Simple:** Renting a furnished office with reception and filing already set up.

### MPSD (Multiplayer Session Directory)
**Meaning:** The Xbox service that stores multiplayer session documents: members, their status and game-specific settings. Invitations, joining and matchmaking work against it, and games update it and react to changes.
**Usage:** "The invite opens the game but nobody joins, check the session document in MPSD."
**Related:** session (online session, game session), Xbox network (Xbox Live), invitations (game invitations), lobby (pre-game session)
**Plain:** It is Microsoft's online list of which players are in which match.
**Simple:** The guest list at a party door, updated each time someone arrives or leaves.

### secure sockets (TLS requirement)
**Meaning:** Encrypted network connections using TLS, which platforms expect for service traffic carrying accounts, tokens or purchases. Games use the SDK's networking libraries and keep certificate checking on.
**Usage:** "The test server has a self-signed certificate, fix that instead of turning off verification."
**Related:** privacy requirements (user data requirements), authentication ticket (server-side token verification), network services (platform networking), security (package security)
**Plain:** TLS (Transport Layer Security) scrambles data on its way so others can't read or change it.
**Simple:** Sending a letter in a sealed envelope after checking you have the right address, not on an open postcard.

### anti-cheat
**Meaning:** Measures that prevent or detect unfair play, such as server validation, checks on impossible statistics, player reports and bans. Locked-down consoles limit tampering, but cross-play exposes console players to cheating on more open platforms.
**Usage:** "The anti-cheat flags headshot rates no human reaches, then a person reviews the account."
**Related:** server authoritative, console ban (device ban, hardware ban), cross-play matchmaking pool, reporting (content reporting)
**Plain:** These are the defenses that stop players from cheating in online games.
**Simple:** Referees and cameras at a race, watching for anyone who takes a shortcut.

### skill-based matchmaking (SBMM)
**Meaning:** Matching players of similar estimated ability, based on a rating from past results. On consoles it competes with platform split, input type and region for a limited player pool, so rules usually widen as waiting grows.
**Usage:** "After thirty seconds, loosen the SBMM range or console players in quiet regions never get a game."
**Related:** matchmaking (online matchmaking), cross-play matchmaking pool, region selection (server region), leaderboards (online rankings)
**Plain:** SBMM (skill-based matchmaking) tries to put you in matches with players about as good as you.
**Simple:** A judo class pairing partners of similar level, and accepting a bigger gap when few people show up.

### server capacity planning (launch load)
**Meaning:** Estimating and preparing the servers, databases and platform service quotas needed for peak players, especially at release. Teams load test, plan scaling and decide how the game degrades if demand exceeds supply.
**Usage:** "Load test the sign-in path, at launch everyone hits it in the same ten minutes."
**Related:** login queue, stress testing (load testing), degraded mode (partial service availability), rate limiting (service rate limits)
**Plain:** The team works out how many players will show up at once and makes sure the online computers can cope.
**Simple:** A shop hiring extra staff and opening more checkouts before the big sale.

### login queue
**Meaning:** A waiting line that admits players gradually when backend services are at capacity. A console game must show clear status, allow canceling and survive suspend while the player waits.
**Usage:** "Keep the queue position across a short suspend, people rest their console while waiting."
**Related:** server capacity planning (launch load), suspend/resume semantics, service status (service health), rate limiting (service rate limits)
**Plain:** When too many people try to get in at once, you wait your turn before you can play online.
**Simple:** Taking a numbered ticket at a busy counter instead of everyone pushing at once.

### LAN play (local wireless play)
**Meaning:** Consoles near each other connecting over a local network or direct wireless, without internet servers. Support and rules differ per platform, and it is useful for events and handhelds away from home.
**Usage:** "Local wireless matches must work with no account server reachable at all."
**Related:** local multiplayer (multiple local users), offline mode (local play without services), peer-to-peer (P2P multiplayer), wireless deployment
**Plain:** LAN (local area network) play lets consoles in the same room play together without the internet.
**Simple:** Walkie-talkies work between friends nearby even where there is no phone signal.
