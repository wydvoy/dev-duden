### WPA2 (Wi-Fi Protected Access 2)
**Meaning:** Wi-Fi security standard using AES-CCMP encryption and 802.1X authentication, replacing WPA and WEP.
**Usage:** "The corporate WPA2-Enterprise network uses RADIUS for per-user credentials."
**Related:** AES, 802.1X, CCMP, PSK
**Plain:** A Wi-Fi security standard that scrambles traffic with strong encryption (AES) and supports per-person logins, replacing the older, weaker WPA and WEP.
**Simple:** Home Wi-Fi asks for a password once. After that, neighbors can see your network but can't read what you send over it.

### WPA3 (Wi-Fi Protected Access 3)
**Meaning:** Successor to WPA2 using SAE key exchange for stronger password protection and individualized data encryption.
**Usage:** "WPA3-Personal replaces PSK with SAE: dictionary attacks are infeasible."
**Related:** SAE, Dragonfly, forward secrecy, PMF
**Plain:** The successor to WPA2 that uses a newer handshake when joining a network. It makes password guessing much harder and scrambles each device's data separately.
**Simple:** In a café, everyone uses the same Wi-Fi password, yet your laptop's traffic stays unreadable to the person at the next table.

### 802.11 Concepts
**Meaning:** IEEE standards for wireless local area networks, defining the PHY and MAC over unlicensed radio spectrum.
**Usage:** "802.11be delivers multi-link operation across 2.4, 5, and 6 GHz bands."
**Related:** 802.11a/b/g/n/ac/ax, Wi-Fi, beacon frame, data frame
**Plain:** The family of standards that defines how Wi-Fi works: how devices send radio signals and take turns using the shared airwaves on free-to-use frequencies.
**Simple:** Your phone, laptop and smart TV all join the same router because they follow the same Wi-Fi rulebook.

### ESS (Extended Service Set)
**Meaning:** Multiple access points providing seamless roaming under a single SSID, using coordinated channel and timing.
**Usage:** "The enterprise WLAN uses an ESS: roaming between APs is transparent."
**Related:** BSS, SSID, roaming, mobility domain
**Plain:** A group of Wi-Fi access points sharing one network name, set up so devices can move between them without dropping the connection.
**Simple:** You walk through a large office on a video call, and your laptop quietly switches to nearer routers without the call cutting out.

### BSS (Basic Service Set)
**Meaning:** Fundamental wireless cell consisting of one AP and its associated clients, identified by BSSID.
**Usage:** "Each BSS has a unique BSSID: the AP's MAC address."
**Related:** ESS, AP, MAC, cell
**Plain:** The basic Wi-Fi cell: one access point and the devices connected to it, identified by that access point's unique hardware address.
**Simple:** One router in a living room, with a phone, tablet and TV connected to it, forms one small group.

### SSID (Service Set Identifier)
**Meaning:** String identifying a wireless network, broadcast in beacon frames to announce its presence.
**Usage:** "The SSID 'corporate-guest' is open; 'corporate-employee' requires 802.1X."
**Related:** ESS, BSSID, beacon, profile
**Plain:** The name of a Wi-Fi network, which access points broadcast regularly so nearby devices can see and list it.
**Simple:** You open Wi-Fi settings and see "CoffeeShop_Guest" in the list. That name is what you tap to join.

### BSSID (Basic Service Set Identifier)
**Meaning:** MAC address of the access point, uniquely identifying a BSS within an ESS.
**Usage:** "Connect to the BSSID 00:11:22:33:44:55 for the 5 GHz band."
**Related:** AP, MAC, SSID, cell
**Plain:** The unique hardware address of one specific access point. Several access points can share one network name, but each has its own address.
**Simple:** Three routers in a house all show the same Wi-Fi name, but each one has its own serial number.

### 4G Core Concepts
**Meaning:** Long-Term Evolution (LTE) core network architecture using EPC ( Evolved Packet Core) with MME, S-GW, P-GW, and HSS for subscriber management.
**Usage:** "The 4G core routes S1 and Sgi interfaces: the SGW forwards data, the PGW handles policy."
**Related:** EPC, LTE, MME, S-GW
**Plain:** The design of the central part of a 4G mobile network, where separate parts handle tracking phones, forwarding data to the internet, and storing subscriber records.
**Simple:** When your phone loads a video on 4G, one part checks your account, one tracks where you are, another forwards the video.

### 5G Core Concepts
**Meaning:** Next-generation network architecture (5GC/AMF, SMF, UPF, NRF) built on cloud-native principles and Service-Based Architecture.
**Usage:** "The 5G core uses Network Slicing: each slice gets dedicated AMF and SMF instances."
**Related:** Service-Based Architecture, AMF, SMF, UPF
**Plain:** The design of the central part of a 5G mobile network, built from many small software services that talk to each other and can run in the cloud.
**Simple:** In a 5G network, separate small services handle login, sessions and data delivery, like a team where each person does one job.

### Bluetooth / BLE
**Meaning:** Short-range wireless technology for personal area networks, with BLE offering low-energy periodic advertising and connectionless data broadcasting.
**Usage:** "BLE beacons transmit advertisement packets: phones pick up the UUID for proximity triggers."
**Related:** Classic Bluetooth, Gatt, advertising, connection
**Plain:** Short-range wireless for linking nearby devices. Its low-energy version, BLE, can also send small repeating broadcasts that any nearby device can pick up without pairing.
**Simple:** A museum beacon keeps whispering "room 4." Your phone, passing by, hears it and shows that room's guide.

### RF (Radio Frequency)
**Meaning:** Oscillating electromagnetic frequency range from approximately 3 kHz to 300 GHz, used for wireless transmission.
**Usage:** "The 2.4 GHz ISM band is crowded: consider 5 GHz or 6 GHz for less interference."
**Related:** ISM band, EIRP, path loss, noise floor
**Plain:** The range of fast-wobbling invisible waves, roughly from 3 kilohertz (thousand wobbles per second) to 300 gigahertz (billion wobbles per second), used to send signals through the air.
**Simple:** Your car radio, phone and Wi-Fi all catch invisible waves from the air, each tuned to its own speed of wobble.

### ISM Band (Industrial, Scientific, and Medical Band)
**Meaning:** Portion of the radio spectrum reserved for ISM use, including Wi-Fi, Bluetooth, and other ISM devices.
**Usage:** "The 2.4 GHz and 5 GHz ISM bands are shared by Wi-Fi and Bluetooth: coexistence is essential."
**Related:** Wi-Fi, Bluetooth, spectrum, shared
**Plain:** Stretches of radio frequencies set aside for industrial, scientific and medical uses that many everyday devices, including Wi-Fi and Bluetooth, may also use without a license.
**Simple:** Your microwave, wireless earbuds and Wi-Fi share the same open radio space, which is why a running microwave can glitch your Wi-Fi.

### Channel Width
**Meaning:** Bandwidth of the radio channel in MHz, determining data rate and interference susceptibility.
**Usage:** "The 20 MHz channel is narrow but clean: the 80 MHz channel has higher throughput."
**Related:** Data rate, interference, 20/40/80/160 MHz, throughput
**Plain:** How wide a slice of radio frequencies one Wi-Fi channel uses. A wider channel can carry more data but is more likely to overlap with neighbors.
**Simple:** A wide highway moves more cars but runs into neighboring roads; a narrow lane carries less but stays clear.

### Channel Plan
**Meaning:** Organized set of non-overlapping channel frequencies for a given band, used to avoid co-channel interference.
**Usage:** "The 2.4 GHz channel plan uses 1, 6, and 11 as non-overlapping channels."
**Related:** Frequencies, non-overlapping, co-channel interference, selection
**Plain:** A chosen set of radio channels that do not overlap, assigned to access points so nearby ones don't talk over each other on the same frequency.
**Simple:** Three nearby cafés each pick a different radio station for their music, so no café's music mixes with another's.

### Co-Channel Interference
**Meaning:** Interference occurring when two or more BSSs use the same channel, degrading performance.
**Usage:** "Co-channel interference between the APs reduces the throughput: channel reuse is needed."
**Related:** Interference, same channel, performance, degradation
**Plain:** Slowdown that happens when two or more nearby Wi-Fi access points use the same channel, so they must take turns and get in each other's way.
**Simple:** Two groups share one walkie-talkie channel. Each has to wait while the other speaks, so both talk less.

### Adjacent Channel Interference
**Meaning:** Interference occurring when BSSs use channels adjacent to each other, causing spectral overlap.
**Usage:** "Adjacent channel interference from the neighbor's 5 GHz AP bleeds into our channel."
**Related:** Spectral overlap, neighbor, bleed, performance
**Plain:** Slowdown that happens when nearby Wi-Fi access points use channels right next to each other whose edges overlap, so each one's signal leaks into the other as noise.
**Simple:** Two radio stations sit so close on the dial that you hear the other station faintly under your song.

### Transmit Power
**Meaning:** Power level at which the AP transmits, affecting cell size and coverage area.
**Usage:** "Reduce the transmit power: the cell size shrinks and co-channel interference decreases."
**Related:** Cell size, coverage, power level, reduction
**Plain:** How strongly an access point sends its radio signal. Turning it up makes its coverage area bigger; turning it down shrinks it.
**Simple:** Turning up a speaker's volume lets people farther away hear it; turning it down keeps the sound in one room.

### Cell Size
**Meaning:** Physical area covered by an AP's signal, determined by transmit power, frequency, and environment.
**Usage:** "The office cell size is 30 meters: the AP is mounted on the ceiling."
**Related:** Transmit power, frequency, environment, area
**Plain:** The physical area an access point's signal reaches, shaped by how strongly it transmits, which frequency it uses, and walls or objects around it.
**Simple:** A router's signal fills the living room and kitchen but fades in the garden behind a thick brick wall.

### Path Loss
**Meaning:** Signal attenuation over distance, following the Free-Space Path Loss model or cluttered indoor models.
**Usage:** "The path loss at 100 meters is 70 dB: the signal is too weak for reliable reception."
**Related:** Distance, attenuation, signal strength, reception
**Plain:** How much a radio signal weakens as it travels farther, and through clutter like walls and furniture indoors.
**Simple:** A friend's voice gets quieter as you walk away, and fainter still once a closed door is between you.

### Noise Floor
**Meaning:** The background level of radio noise in the environment, typically expressed in dBm.
**Usage:** "The noise floor is -100 dBm: the minimum signal level for connectivity."
**Related:** Background, dBm, sensitivity, reception
**Plain:** The level of background radio noise in a place. A wanted signal must be clearly stronger than this level to be picked up well.
**Simple:** In a quiet library a whisper carries; at a loud concert the same whisper vanishes into the background hum.

### SNR (Signal-to-Noise Ratio)
**Meaning:** Difference between the received signal strength and the noise floor, indicating link quality.
**Usage:** "The SNR of 25 dB is adequate for 802.11n: higher is better for throughput."
**Related:** Received signal, noise floor, link quality, throughput
**Plain:** How much stronger the received signal is than the background noise. A bigger gap means a cleaner, more reliable connection.
**Simple:** Talking to a friend at a party: the louder your voice compared to the crowd, the easier they understand you.

### RSSI (Received Signal Strength Indicator)
**Meaning:** Measurement of the power present in a received radio signal, often used for signal strength reporting.
**Usage:** "The RSSI of -65 dBm indicates a good signal: the client stays connected."
**Related:** Signal power, dBm, connection quality, reporting
**Plain:** A reading of how strong a received radio signal is, which devices often show as signal strength.
**Simple:** The Wi-Fi bars on your phone fill up near the router and drop to one as you walk away.

### Roaming
**Meaning:** Seamless transition of a client device from one AP to another within the same ESS, maintaining connectivity.
**Usage:** "The client roams from AP1 to AP2: the handoff is transparent to the user."
**Related:** ESS, BSS, handoff, seamless
**Plain:** When a phone or laptop moves around a building, it switches from one wireless access point (a box that sends out Wi-Fi) to another on the same network without dropping its connection.
**Simple:** You walk from the kitchen to the bedroom on a video call. Your phone quietly switches to the closer Wi-Fi box and the call keeps going.

### PMKID (Pairwise Master Key Identifier)
**Meaning:** Identifier used in WPA3-SAE and WPA2-PSK handshakes to speed up the 4-way handshake.
**Usage:** "The PMKID allows the 4-way handshake to skip the: expensive exponentiation step."
**Related:** WPA3, WPA2, handshake, exponentiation
**Plain:** A short code that names a secret key already shared between a device and a Wi-Fi access point. Using it can shorten the steps the two take to agree on encryption when connecting.
**Simple:** Your phone shows a café a stamped loyalty card instead of filling in the whole sign-up form again, so it gets on the Wi-Fi sooner.

### FT (Fast BSS Transition)
**Meaning:** 802.11r feature enabling faster roaming by completing the handshake while still associated with the current AP.
**Usage:** "FT reduces roaming latency: the handshake starts before the client leaves the AP."
**Related:** 802.11r, roaming, latency, handoff
**Plain:** A Wi-Fi feature that lets a device start the security handshake with the next access point while still connected to the current one, so switching between them is faster.
**Simple:** Before stepping off one train, you already buy the ticket for the next, so you hop straight on without queuing.

### 802.11w (PMF)
**Meaning:** Protected Management Frames, securing management frames from spoofing and disassociation attacks.
**Usage:** "802.11w protects the disassociation frame: the attacker cannot force the client off the network."
**Related:** Management frames, spoofing, disassociation, security
**Plain:** A Wi-Fi security feature that protects the control messages devices and access points send each other, so a faked message cannot trick a device into disconnecting.
**Simple:** A stranger shouts "The café is closing, everyone leave!" but only staff with real badges can make that call, so nobody leaves.

### 802.11k (Radio Resource Management)
**Meaning:** Standard enabling the AP to provide radio resource measurements, assisting roaming and client steering.
**Usage:** "802.11k measurements assist the client: the AP reports neighbor AP capabilities."
**Related:** Client steering, roaming, neighbor report, capabilities
**Plain:** A Wi-Fi standard that lets an access point measure radio conditions and share them, such as which nearby access points exist, helping devices choose where to move.
**Simple:** Your phone asks the Wi-Fi box, "Who else is nearby?" and gets a list of other boxes, ready for when you walk away.

### 802.11v (BSS Transition Management)
**Meaning:** Standard enabling the AP to request or require that a client transition to a different BSS.
**Usage:** "802.11v BSS transition management: the AP requests the client to move."
**Related:** Client steering, BSS transition, request, relocation
**Plain:** A Wi-Fi standard that lets an access point ask, or require, a connected device to move over to a different access point on the network.
**Simple:** A crowded Wi-Fi box tells your laptop, "Please use the box in the next room," and the laptop switches over.

### 802.11ac (Wi-Fi 5)
**Meaning:** Wireless standard operating in the 5 GHz band, delivering throughput up to 6.936 Gbps with MU-MIMO.
**Usage:** "802.11ac Wave 2 delivers MU-MIMO: multiple users receive data simultaneously."
**Related:** 5 GHz, MU-MIMO, throughput, Wave 2
**Plain:** A Wi-Fi standard, also called Wi-Fi 5, that works on the 5 GHz radio band. It can send data to several devices at the same moment, giving much higher speeds than older Wi-Fi.
**Simple:** At home, the router streams a movie to the TV and a game to the console at the same moment, both smoothly.

### 802.11ax (Wi-Fi 6)
**Meaning:** Wireless standard operating in 2.4 GHz and 5 GHz bands, improving efficiency with OFDMA and Target Wake Time.
**Usage:** "802.11ax in the office improves capacity: OFDMA serves multiple clients per AP."
**Related:** OFDMA, Target Wake Time, efficiency, Wi-Fi 6
**Plain:** A Wi-Fi standard, also called Wi-Fi 6, using the 2.4 and 5 GHz bands. It serves many devices more efficiently by sharing each channel among them and letting devices sleep until a planned time.
**Simple:** In a packed stadium, hundreds of phones share the Wi-Fi, and each gets its turn without everyone shouting at once.

### 802.11be (Wi-Fi 7)
**Meaning:** The Wi-Fi generation marketed as Wi-Fi 7, with devices certified since 2024 and the standard published in 2025. It uses the 2.4, 5 and 6 GHz bands, channels up to 320 MHz and multi-link operation, which uses several bands at once.
**Usage:** "802.11be delivers multi-link operation: the device can transmit on multiple bands simultaneously."
**Related:** Preamble Puncturing, multi-link, Wi-Fi 7, throughput
**Plain:** A Wi-Fi standard, also called Wi-Fi 7, using the 2.4, 5 and 6 GHz bands for very high speeds. It can still send data on a channel even when part of that channel is busy.
**Simple:** Your laptop downloads a huge game over several Wi-Fi lanes at once, skipping the one lane a neighbor's router is using.

### OFDMA (Orthogonal Frequency-Division Multiple Access)
**Meaning:** Resource unit allocation technique in Wi-Fi 6/7, allowing multiple clients to transmit simultaneously on the same channel.
**Usage:** "OFDMA divides the channel into RUs: several clients transmit in one PUSO."
**Related:** Wi-Fi 6, resource units, simultaneous, efficiency
**Plain:** A Wi-Fi 6 and 7 method that splits one channel into small slices so several devices can send data at the same time, instead of taking turns with the whole channel.
**Simple:** A delivery van carries parcels for five houses on one trip instead of making five separate trips.

### Target Wake Time
**Meaning:** 802.11ax feature allowing devices to negotiate when to wake up and transmit, reducing power consumption.
**Usage:** "TWT allows the device to sleep: the AP schedules the wake time."
**Related:** 802.11ax, power saving, sleep, schedule
**Plain:** A Wi-Fi 6 feature where a device and the access point agree on when the device should wake up to send or receive, so it can sleep in between and save battery.
**Simple:** Your smartwatch naps and wakes only at its booked time to grab messages, so its battery lasts longer.

### MU-MIMO (Multi-User MIMO)
**Meaning:** Wireless technology serving multiple clients simultaneously using multiple spatial streams.
**Usage:** "MU-MIMO in 802.11ac serves multiple users: spatial streams improve throughput."
**Related:** MIMO, spatial streams, simultaneous, 802.11ac
**Plain:** A Wi-Fi technique where the access point uses several antennas to send separate streams to several devices at the same time, instead of serving one device after another.
**Simple:** A waiter with four arms serves four tables at once rather than walking back and forth one plate at a time.

### Beamforming
**Meaning:** Transmission technique directing the signal toward a specific client, improving signal strength and SNR.
**Usage:** "Beamforming focuses the signal: the client receives a stronger SNR and higher throughput."
**Related:** Signal direction, SNR, client, focused
**Plain:** A way of sending Wi-Fi signals aimed toward a particular device instead of equally in all directions, so the signal arrives stronger and clearer.
**Simple:** Instead of shouting to the whole room, you cup your hands and call toward your friend, who hears you clearly.

### Preamble Puncturing
**Meaning:** 802.11be technique removing corrupted portions of the Preamble, allowing transmission on partially occupied channels.
**Usage:** "Preamble Puncturing enables operation on a channel with narrowband interference."
**Related:** 802.11be, interference, channel, transmission
**Plain:** A Wi-Fi 7 technique that leaves out the busy or noisy slice of a wide channel and keeps sending on the rest, instead of giving up the whole channel.
**Simple:** One lane of a highway is closed for repairs, so cars keep driving in the other lanes instead of the whole road shutting.

### 802.11ay (60 GHz Wi-Fi)
**Meaning:** Extremely high-throughput wireless standard operating at 60 GHz, with multi-gigabit rates.
**Usage:** "802.11ay in the dock delivers 10 Gbps: the 60 GHz link is directional."
**Related:** 60 GHz, multi-gigabit, directional, very high throughput
**Plain:** A Wi-Fi standard using the 60 GHz radio band for very fast links over short distances. The signal travels in a narrow beam, so devices need a clear path.
**Simple:** A laptop on its desk stand sends a huge video to a nearby screen almost instantly, as long as nothing blocks the gap.

### 802.11az (Location Tracking)
**Meaning:** Standard improving RTT-based ranging and location services, enhancing indoor positioning accuracy.
**Usage:** "802.11az improves the RTT accuracy: the location estimate is more precise."
**Related:** RTT, location, indoor positioning, accuracy
**Plain:** A Wi-Fi standard that improves measuring how long signals take to travel between devices, so a device's position indoors can be worked out more accurately.
**Simple:** In a big shopping mall, your phone's map shows you standing at the right shop, not two stores away.

### EIRP (Effective Isotropic Radiated Power)
**Meaning:** Total power radiated by an antenna, combining transmitter power and antenna gain in the main lobe.
**Usage:** "The EIRP must not exceed 36 dBm: the regulatory limit for the 5 GHz band."
**Related:** Transmitter power, antenna gain, regulatory, limit
**Plain:** The total strength of a radio signal in its strongest direction, combining the transmitter's power with how much the antenna focuses it. Rules often set a maximum.
**Simple:** A flashlight with a focusing reflector looks much brighter straight ahead than its bulb alone, and the rules limit that brightness.

### duty cycle limit (airtime limit)
**Meaning:** A regulatory rule on how much of the time a radio may transmit in a band. In parts of the European 868 MHz band the limit is 1 percent, or 36 seconds per hour, which shapes how often LoRa devices may send.
**Usage:** "At this data rate each message takes two seconds, so the 1 percent duty cycle limit allows 18 an hour."
**Related:** LoRa / LoRaWAN, ISM band, airtime fairness, regulatory domain
**Plain:** A rule that says a radio may only send for a small share of the time, so that many devices can share the same frequencies.
**Simple:** In a crowded meeting everyone may speak for only half a minute per hour.

### Spectral Mask
**Meaning:** Regulatory limit on out-of-band emissions, ensuring the signal does not spill into adjacent channels.
**Usage:** "The spectral mask limits the out-of-band emissions: the filter meets the mask."
**Related:** emissions, filter, mask, compliance
**Plain:** A rule limiting how much of a radio signal leaks outside its own channel, so it does not spill over and disturb neighboring channels.
**Simple:** Each radio station must stay on its own dial number, so tuning to the next station never picks up its music.

### DFS (Dynamic Frequency Selection)
**Meaning:** Mechanism detecting radar signals on DFS channels, temporarily switching to avoid interference.
**Usage:** "DFS detects the radar: the AP switches to a non-DFS channel immediately."
**Related:** Radar, channel switching, avoidance, compliance
**Plain:** A Wi-Fi mechanism that watches for radar on certain shared channels. When radar is detected, the access point moves to another channel so it does not interfere.
**Simple:** A Wi-Fi box hears weather radar on its channel and hops to a quiet channel, giving the radar its space back.

### TPC (Transmit Power Control)
**Meaning:** Mechanism adjusting the AP's transmit power based on signal quality and regulatory limits.
**Usage:** "TPC reduces the AP power: the cell size shrinks and interference decreases."
**Related:** Power control, cell size, interference, adjustment
**Plain:** A mechanism that turns an access point's transmit power up or down based on signal quality and legal limits, which can shrink its coverage and reduce interference.
**Simple:** Two Wi-Fi boxes in neighboring rooms turn their volume down so they stop talking over each other.

### HT (High Throughput)
**Meaning:** 802.11n feature enabling wider channels, MIMO, and higher data rates beyond 802.11a/g.
**Usage:** "The AP announces HT capabilities: the client negotiates the highest supported mode."
**Related:** 802.11n, MIMO, wider channels, data rates
**Plain:** A set of Wi-Fi features from the 802.11n standard that allowed wider channels, multiple antennas and faster speeds than older Wi-Fi standards.
**Simple:** A road gets extra lanes and more cars, so traffic moves faster than on the old single-lane road.

### VHT (Very High Throughput)
**Meaning:** 802.11ac feature enabling even higher data rates, wider channels (up to 160 MHz), and multi-user MIMO.
**Usage:** "The AP announces VHT capabilities: the client selects the best mode."
**Related:** 802.11ac, data rates, wider channels, multi-user
**Plain:** A set of Wi-Fi features from the 802.11ac standard allowing even faster speeds, channels up to 160 MHz wide, and sending to several devices at once.
**Simple:** A wider highway lets a delivery truck drop parcels at several houses in one pass, faster than before.

### EHT (Extremely High Throughput)
**Meaning:** 802.11be/7 feature enabling extreme data rates through Preamble Puncturing, multi-link operation, and 320 MHz channels.
**Usage:** "The AP announces EHT capabilities: the client selects the extreme mode."
**Related:** 802.11be/7, extreme data rates, multi-link, 320 MHz
**Plain:** A set of Wi-Fi 7 features allowing extremely fast speeds through very wide channels, using several radio bands at once, and working around busy parts of a channel.
**Simple:** Your laptop downloads a movie over three Wi-Fi lanes at once and dodges the one lane a neighbor is using.

---
(continues on next page)

### 2.4 GHz / 5 GHz / 6 GHz Wi-Fi bands
**Meaning:** The radio frequency bands Wi-Fi uses. 2.4 GHz reaches farther through walls but is crowded and slow; 5 GHz is faster with more channels; 6 GHz, used by Wi-Fi 6E and 7, offers wide, clean channels at shorter range.
**Usage:** "The IoT sensors only speak 2.4 GHz, so keep that band enabled on the access points."
**Related:** access point, Wi-Fi channel, Wi-Fi 6E, interference
**Plain:** The different radio frequencies Wi-Fi uses. Lower ones travel further through walls; higher ones are faster but shorter range.
**Simple:** A deep bass sound carries through walls; a high voice is clearer up close but fades in the next room.

### access point (AP, wireless access point)
**Meaning:** A device that provides a Wi-Fi network and bridges wireless clients onto the wired LAN. Larger deployments use many APs managed centrally so devices can roam between them.
**Usage:** "Users drop calls in the east wing because they're stuck on a distant access point."
**Related:** 2.4 GHz / 5 GHz / 6 GHz Wi-Fi bands, switch, SSID, roaming
**Plain:** The device that creates a Wi-Fi network and connects wireless gadgets to the wired network.
**Simple:** A wireless phone base station: handsets talk to it by radio, and it plugs into the wall line.

### 802.11n (Wi-Fi 4)
**Meaning:** The 2009 Wi-Fi standard that introduced MIMO with multiple spatial streams, 40 MHz channels and frame aggregation, reaching up to 600 Mbit/s in theory. It works in both the 2.4 GHz and 5 GHz bands.
**Usage:** "Those old scanners are 802.11n only, so keep the 2.4 GHz network up for them."
**Related:** MIMO (multiple-input multiple-output, spatial streams), 802.11ac (Wi-Fi 5), HT (High Throughput)
**Plain:** An older Wi-Fi version, from 2009, that first used several antennas at once to make wireless connections much faster.
**Simple:** Widening a single-lane road into several lanes so more cars travel side by side.

### band steering
**Meaning:** A Wi-Fi access point feature that nudges dual-band clients onto the less crowded 5 GHz or 6 GHz band, typically by delaying or ignoring their 2.4 GHz probe responses.
**Usage:** "Laptops kept sticking to 2.4 GHz until we enabled band steering on the APs."
**Related:** 2.4 GHz / 5 GHz / 6 GHz Wi-Fi bands, access point (AP, wireless access point), Roaming
**Plain:** A Wi-Fi router feature that gently pushes devices onto the faster, less busy radio channel instead of the slower crowded one.
**Simple:** A host guiding guests to the quieter dining room when the main one is packed.

### beacon frame
**Meaning:** A management frame an 802.11 access point broadcasts periodically, about ten times a second by default, announcing its SSID, supported rates, security settings and timing so clients can discover and join the network.
**Usage:** "Too many SSIDs on each AP means beacon frames eat a real share of airtime."
**Related:** SSID (Service Set Identifier), access point (AP, wireless access point), hidden SSID (non-broadcast SSID)
**Plain:** A short message a Wi-Fi router repeats several times a second saying "I'm here, this is my name and how to join."
**Simple:** A lighthouse flashing its signal regularly so passing ships know it's there.

### CSMA/CA (carrier-sense multiple access with collision avoidance)
**Meaning:** The listen-before-talk access method used by Wi-Fi: a station senses whether the channel is busy, waits a random backoff, then transmits, relying on acknowledgments because it cannot detect collisions while sending.
**Usage:** "Airtime drops fast with more clients because CSMA/CA makes everyone wait their turn on the channel."
**Related:** hidden node problem, 802.11 Concepts, Co-Channel Interference
**Plain:** Wi-Fi devices listen first and only talk when the air is quiet, waiting a random moment so they don't all start at once.
**Simple:** People in a meeting waiting for silence, then pausing a random second before speaking, so two don't start together.

### eSIM (embedded SIM)
**Meaning:** A SIM built into a device as a chip whose mobile carrier profiles are downloaded and switched remotely, replacing the removable SIM card. It allows several profiles on one device and activation without a physical card.
**Usage:** "The tracker uses an eSIM, so we can switch carriers in the field without opening the case."
**Related:** LTE (4G), 5G Core Concepts
**Plain:** A built-in phone chip that lets you set up a mobile plan by downloading it, instead of inserting a small plastic card.
**Simple:** Getting your house key as a code for a smart lock instead of a metal key in the post.

### hidden node problem
**Meaning:** A wireless problem where two clients can both reach an access point but cannot hear each other, so carrier sensing fails and their transmissions collide at the AP. RTS/CTS handshakes are a common mitigation.
**Usage:** "Retries spike at the far end of the warehouse: classic hidden node problem between the two scanner clusters."
**Related:** CSMA/CA (carrier-sense multiple access with collision avoidance), access point (AP, wireless access point), Co-Channel Interference
**Plain:** Two devices can each reach the Wi-Fi router but can't hear each other, so they talk at the same time and garble each other's messages.
**Simple:** Two people on opposite sides of a pillar both shouting to the same person, unaware the other is talking.

### hidden SSID (non-broadcast SSID)
**Meaning:** A Wi-Fi network configured not to include its name in beacon frames, so clients must already know it. It offers no real security because the name still appears in probe and association frames.
**Usage:** "Hiding the SSID isn't security; anyone with a sniffer sees it as soon as a client connects."
**Related:** SSID (Service Set Identifier), beacon frame, WPA3 (Wi-Fi Protected Access 3)
**Plain:** A Wi-Fi network that does not announce its name, so you must type it in to connect. It doesn't really keep anyone out.
**Simple:** Taking your name off the doorbell: friends still find you, and anyone watching visitors learns it anyway.

### LTE (4G)
**Meaning:** Long Term Evolution, the fourth-generation cellular standard using OFDMA and an all-IP core network, offering mobile broadband with tens to hundreds of Mbit/s. Its LTE-M and NB-IoT variants serve low-power devices.
**Usage:** "The kiosks fall back to LTE when the store's broadband goes down."
**Related:** 4G Core Concepts, 5G Core Concepts, OFDMA (Orthogonal Frequency-Division Multiple Access)
**Plain:** The common fourth-generation mobile network technology (LTE means Long Term Evolution) that gives phones fast internet over the cellular network.
**Simple:** The mobile data that lets you stream a video on your phone on the bus.

### mesh Wi-Fi (Wi-Fi mesh system)
**Meaning:** A wireless network built from several cooperating nodes that relay traffic between each other, wirelessly or over a wired backhaul, and present one network name with coordinated roaming.
**Usage:** "Put a mesh Wi-Fi node in the back office; the single router can't reach through those walls."
**Related:** access point (AP, wireless access point), Roaming, band steering
**Plain:** Several Wi-Fi boxes around a home or office that work together as one network, passing data between them to cover every corner.
**Simple:** Relay runners spread across a big field, passing messages along so the whole area is covered.

### MIMO (multiple-input multiple-output, spatial streams)
**Meaning:** A radio technique using multiple antennas on both ends to send several independent data streams on the same channel at once, exploiting signal paths that bounce differently. Each stream is a spatial stream, multiplying throughput.
**Usage:** "The laptop only has two antennas, so it tops out at two spatial streams even on a 4x4 AP."
**Related:** MU-MIMO (Multi-User MIMO), Beamforming, 802.11n (Wi-Fi 4)
**Plain:** Using several antennas on both devices to send multiple streams of data at the same time on the same channel, which makes the connection faster.
**Simple:** Several people carrying boxes through different doors at once instead of one person through one door.

### monitor mode (RFMON)
**Meaning:** A wireless network card mode that captures all 802.11 frames on a channel, including management frames and other networks' traffic, without associating to an access point. It is used for packet analysis and wireless security testing.
**Usage:** "Put the adapter in monitor mode and capture on channel 36 to see the deauth frames."
**Related:** packet capture (pcap), Wireshark, beacon frame, promiscuous mode
**Plain:** A special setting for a Wi-Fi card that lets it listen to all wireless traffic nearby, not just traffic meant for it.
**Simple:** A radio scanner listening to every conversation on a channel, not just calls to your own number.

### SAE (Simultaneous Authentication of Equals, Dragonfly)
**Meaning:** The password-based key exchange used by WPA3-Personal, replacing WPA2's PSK handshake. It resists offline dictionary attacks on captured handshakes and gives forward secrecy, because each session derives a fresh key.
**Usage:** "With SAE, capturing the handshake no longer lets an attacker brute-force the Wi-Fi password offline."
**Related:** WPA3 (Wi-Fi Protected Access 3), WPA personal (PSK, 4-way handshake), Pre-Shared Key (PSK)
**Plain:** The modern way Wi-Fi checks a shared password, done so that someone recording the exchange cannot later guess the password from it.
**Simple:** Two people proving they know the same secret by solving puzzles together, without ever saying the secret aloud.

### site survey (Wi-Fi heatmap)
**Meaning:** Measuring radio signal strength, noise and interference across a building, often visualized as a heatmap, to plan or validate access point placement, channels and power levels. It can be predictive, passive or active.
**Usage:** "Do a site survey before mounting the APs; that concrete wall will kill coverage in the lab."
**Related:** RSSI (Received Signal Strength Indicator), Channel Plan, access point (AP, wireless access point)
**Plain:** Walking around a building measuring Wi-Fi strength everywhere, often shown as a colored map, to decide where to put the Wi-Fi boxes.
**Simple:** Testing water pressure in every room before deciding where to add pipes.

### WEP / WPA (legacy Wi-Fi security)
**Meaning:** The first Wi-Fi security protocols. WEP used RC4 with short IVs and can be cracked in minutes; WPA added TKIP as an interim fix but is also deprecated. Both should be replaced by WPA2 or WPA3.
**Usage:** "The old barcode guns only support WEP, so they live on an isolated VLAN until we replace them."
**Related:** WPA2 (Wi-Fi Protected Access 2), WPA3 (Wi-Fi Protected Access 3), WPA personal (PSK, 4-way handshake)
**Plain:** Old ways of protecting Wi-Fi with a password that are now easy to break, so they should no longer be used.
**Simple:** A cheap padlock that opens with any hairpin: it looks locked but stops nobody.

### Wi-Fi 6E
**Meaning:** Wi-Fi 6 (802.11ax) extended into the 6 GHz band, adding many wide, uncongested channels. Devices on 6 GHz must use WPA3 and protected management frames, and the higher frequency has shorter range.
**Usage:** "Put the conference rooms on Wi-Fi 6E; the 6 GHz band is empty and 160 MHz channels actually fit."
**Related:** 802.11ax (Wi-Fi 6), 2.4 GHz / 5 GHz / 6 GHz Wi-Fi bands, 802.11be (Wi-Fi 7)
**Plain:** A version of Wi-Fi 6 that can also use a newer radio band with lots of free space, so connections are faster and less crowded, though they reach less far.
**Simple:** A new express highway opening beside a busy road: fewer cars, faster trips, but fewer exits.

### wireless LAN controller (WLC)
**Meaning:** A central appliance or cloud service that configures and manages many access points, coordinating channels, power, roaming, authentication and policy. APs often tunnel client traffic or control messages to it.
**Usage:** "Push the new SSID from the wireless controller instead of touching forty APs one by one."
**Related:** access point (AP, wireless access point), Roaming, Channel Plan
**Plain:** A central box or online service that manages all of a building's Wi-Fi access points together, so settings and roaming stay consistent.
**Simple:** An air traffic control tower coordinating many runways instead of each pilot deciding alone.

### WPA personal (PSK, 4-way handshake)
**Meaning:** The Wi-Fi mode where all users share one passphrase from which a pre-shared key is derived. The 4-way handshake proves both sides know it and derives fresh session keys; captured handshakes allow offline password guessing in WPA2.
**Usage:** "Guest Wi-Fi uses WPA personal, so rotate the passphrase whenever it's printed on a new sign."
**Related:** Pre-Shared Key (PSK), WPA2 (Wi-Fi Protected Access 2), SAE (Simultaneous Authentication of Equals, Dragonfly)
**Plain:** The home-style Wi-Fi setup where everyone uses the same password. When you join, your device and the router exchange four messages to agree on secret keys.
**Simple:** Everyone in a club knows the same door code, and each visit gets a fresh one-time stamp.

### WPA-Enterprise (802.1X, RADIUS)
**Meaning:** Wi-Fi security mode where each user or device authenticates individually through 802.1X and EAP against a RADIUS server, often with certificates. Each session gets unique keys and access can be revoked per user.
**Usage:** "Move the corporate SSID to WPA-Enterprise so leavers lose Wi-Fi access the moment their account is disabled."
**Related:** 802.1X, EAP-TLS, WPA personal (PSK, 4-way handshake)
**Plain:** Office Wi-Fi where everyone logs in with their own account instead of a shared password, checked by a central login server.
**Simple:** Each employee swipes their own badge to enter, instead of everyone sharing one door code.

### WPS (Wi-Fi Protected Setup)
**Meaning:** A Wi-Fi pairing method using a push button or 8-digit PIN to connect devices without typing the passphrase. The PIN method is checked in two halves and can be brute-forced, so it should be disabled.
**Usage:** "Turn off WPS on the branch routers; the PIN can be cracked in hours."
**Related:** WPA2 (Wi-Fi Protected Access 2), Brute force (password guessing), Pre-Shared Key (PSK)
**Plain:** A shortcut for joining Wi-Fi by pressing a button on the router or typing a short number. The number version is easy for attackers to guess.
**Simple:** A door with a 4-digit code where the lock tells you if the first half is right.

### Zigbee / Thread / Matter
**Meaning:** Smart-home networking standards. Zigbee and Thread are low-power wireless mesh protocols on IEEE 802.15.4, with Thread being IPv6-based; Matter is an application-layer standard running over Thread, Wi-Fi or Ethernet so devices from different brands interoperate.
**Usage:** "The new sensors are Matter over Thread, so they need a border router on the network."
**Related:** Bluetooth / BLE, IPv6 (Internet Protocol version 6), mesh Wi-Fi (Wi-Fi mesh system)
**Plain:** Common languages that smart-home gadgets like lights, plugs and sensors use to talk to each other using little power, so devices from different brands work together.
**Simple:** A shared language at an international party so guests from different countries can chat.

### Wi-Fi 8 (802.11bn, Ultra High Reliability)
**Meaning:** The Wi-Fi generation after Wi-Fi 7, aimed at reliability instead of higher peak speed: fewer losses while roaming, lower worst-case latency and coordination between access points. The IEEE standard is still in draft, with approval targeted for 2028.
**Usage:** "Don't wait for Wi-Fi 8 with the office refresh, the standard isn't even final."
**Related:** 802.11be, Roaming, access point, Latency
**Plain:** The next version of Wi-Fi. It is meant to make connections steadier, not mainly faster.
**Simple:** A new train that runs no faster but finally arrives on time.

### MLO (Multi-Link Operation)
**Meaning:** A Wi-Fi 7 feature that lets one connection use several bands, for example 5 and 6 GHz, together or by switching rapidly. It lowers latency and avoids interference, although many client devices support only the simpler modes.
**Usage:** "With MLO the headset jumps to 6 GHz when the 5 GHz channel gets busy, without reconnecting."
**Related:** 802.11be, 2.4 GHz / 5 GHz / 6 GHz Wi-Fi bands, band steering, Latency
**Plain:** A device stays connected over several radio bands at once instead of choosing one.
**Simple:** Having the train and the bus ticket, and boarding whichever comes first.

### OWE (Opportunistic Wireless Encryption, Enhanced Open)
**Meaning:** A method that encrypts traffic on open Wi-Fi networks without a password, by performing a key exchange when a device joins. It stops passive eavesdropping but does not prove that the access point is genuine.
**Usage:** "Turn on OWE for the guest network, visitors still need no password but the air is encrypted."
**Related:** WPA3, evil twin, SAE, access point
**Plain:** Public Wi-Fi without a password can still be scrambled for each guest. It does not tell you who runs it.
**Simple:** A private whisper with a stranger: nobody overhears, but you still do not know who it is.

### client isolation (AP isolation)
**Meaning:** An access point setting that prevents wireless clients from talking directly to one another. It is sensible for guest networks, but it is also why casting, printing or local multiplayer fails between devices on the same Wi-Fi.
**Usage:** "The phone can't find the dev server because the guest Wi-Fi has client isolation on."
**Related:** access point, Private VLAN, mDNS, SSID
**Plain:** Devices on the same Wi-Fi cannot see each other and only reach the internet.
**Simple:** A hotel corridor where every guest can reach the lobby but not knock on other doors.

### airtime fairness
**Meaning:** An access point feature that shares transmission time instead of packet count between clients, so one slow or distant device cannot drag everyone down. Very old devices may then become unusably slow.
**Usage:** "One old scanner on the far shelf halved everyone's speed until we enabled airtime fairness."
**Related:** access point, CSMA/CA, RSSI, Channel Width
**Plain:** Each device gets the same amount of speaking time, so a slow one does not hold up the rest.
**Simple:** A debate with a two-minute limit per speaker, however slowly someone talks.

### Wi-Fi HaLow (802.11ah)
**Meaning:** A Wi-Fi variant using frequencies below 1 GHz to reach up to about a kilometre with low power and modest speed. It targets sensors and cameras and needs its own radio hardware, so ordinary phones and laptops cannot join.
**Usage:** "The barn cameras are out of range for normal Wi-Fi, but HaLow covers the whole farm."
**Related:** ISM Band, LoRa / LoRaWAN, Target Wake Time, Path Loss
**Plain:** A slow Wi-Fi for simple devices that reaches much further and saves battery.
**Simple:** A foghorn instead of a conversation: little detail, but audible across the whole bay.

### network slicing (5G slice)
**Meaning:** A 5G capability that divides one physical mobile network into several logical ones with their own guarantees for speed, latency or reliability. It requires a 5G standalone core and is sold mainly to businesses, broadcasters and emergency services.
**Usage:** "The stadium cameras get their own network slice so forty thousand phones can't choke the feed."
**Related:** 5G Core Concepts, VLAN, SDN, private 5G
**Plain:** One mobile network is split into several virtual ones, each with its own guaranteed quality.
**Simple:** A road with a reserved lane for ambulances, whatever the traffic next to it does.
