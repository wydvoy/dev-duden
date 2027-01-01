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

### Wi-Fi
**Meaning:** Wireless local networking based on the IEEE 802.11 standards. Devices share radio channels in bands such as 2.4, 5 and 6 GHz and connect through access points, so performance depends on distance, obstacles and how busy the air is.
**Usage:** "It's fine on cable and drops on Wi-Fi, so look at the radio side first."
**Related:** access point, SSID, Wi-Fi channel, WPA3
**Plain:** Network and internet access without a cable, over short-range radio.
**Simple:** A conversation across a room: easy when close and quiet, harder through walls or when everyone talks.

### Wi-Fi password (network security key)
**Meaning:** The passphrase used to join a protected personal network. With WPA2 or WPA3 it is the basis for per-device encryption keys. Anyone who knows it can join, so change it when access should end.
**Usage:** "The new printer asks for the network security key, that's just the Wi-Fi password."
**Related:** WPA2, WPA3, pre-shared key, guest Wi-Fi
**Plain:** The secret word that lets a device onto a wireless network and keeps strangers out.
**Simple:** The door code of a shared house: everyone who lives there uses the same one.

### Wi-Fi channel
**Meaning:** A numbered slice of radio spectrum that an access point and its clients use. Devices on the same channel take turns, so picking a less crowded one often helps. Available channels depend on the band and country.
**Usage:** "Move the access point to another channel, everyone in the building is on this one."
**Related:** channel bonding, channel utilization, overlapping channels, interference
**Plain:** One of several lanes a wireless network can use to send its signals.
**Simple:** Radio stations on different numbers: two on the same one drown each other out.

### Wi-Fi interference
**Meaning:** Disturbance of Wi-Fi by other transmissions, such as neighboring networks on the same or overlapping channels, microwave ovens or some wireless gadgets. It causes retries, lower speeds and dropouts even with a strong signal.
**Usage:** "Full bars but terrible speed, sounds like interference."
**Related:** Wi-Fi channel, channel utilization, signal-to-noise ratio, overlapping channels (1, 6, 11)
**Plain:** Other signals get in the way and make your wireless connection slow or unreliable.
**Simple:** Trying to hear a friend in a noisy bar: they are close and loud enough, but others are talking over them.

### signal strength (Wi-Fi bars)
**Meaning:** The power at which a device receives the access point, measured in dBm and shown roughly as bars. Bars are not standardized, and they say nothing about noise, congestion or the internet connection behind the router.
**Usage:** "Don't trust the bars, read the actual dBm value in a scanner."
**Related:** dBm, signal-to-noise ratio, attenuation, dead zone
**Plain:** How loudly your device hears the wireless box. A full display does not guarantee fast internet.
**Simple:** You can hear a speaker clearly and still wait ages because they answer slowly.

### dead zone
**Meaning:** A spot where the signal is too weak or too disturbed to hold a usable connection, often behind concrete, metal or several walls. A site survey finds them, and better placement or another access point fixes them.
**Usage:** "The back meeting room is a dead zone, we need an access point there."
**Related:** site survey, attenuation, access point placement, mesh Wi-Fi
**Plain:** A place in a building where the wireless network does not work.
**Simple:** The corner of a room the lamp's light never reaches.

### Wi-Fi extender (repeater, range extender)
**Meaning:** A device that receives a Wi-Fi network and retransmits it to cover more area. A single-radio repeater must receive and send on the same channel, which can roughly halve throughput. It needs a good signal where it sits.
**Usage:** "Put the extender halfway, not in the dead spot, or it has nothing to repeat."
**Related:** mesh backhaul, access point, dead zone, airtime
**Plain:** A small box that passes your wireless signal further, often with some loss of speed.
**Simple:** A person halfway across a field relaying your shouts: it reaches further, but everything is said twice.

### guest Wi-Fi
**Meaning:** A separate wireless network for visitors that gives internet access but is blocked from internal devices, usually through its own VLAN and firewall rules and often with client isolation.
**Usage:** "Put the smart TVs on guest Wi-Fi so they can't reach our file server."
**Related:** VLAN, client isolation, captive portal, SSID
**Plain:** A second wireless network for visitors that keeps them away from your own computers.
**Simple:** A guest room with its own entrance: visitors stay comfortable without walking through your bedroom.

### public Wi-Fi
**Meaning:** A network open to anyone, such as in a café or airport, whose operator and other users are unknown. HTTPS and a VPN protect traffic content, but fake look-alike networks and exposed local services remain risks.
**Usage:** "On public Wi-Fi, connect the VPN before you open anything internal."
**Related:** evil twin, VPN, captive portal, HTTPS
**Plain:** Free shared internet in public places, where you should be careful what you trust.
**Simple:** Talking on a crowded bus: you don't know who sits next to you, so keep private things private.

### Wi-Fi generations (Wi-Fi 4 to 7)
**Meaning:** Simple marketing names for 802.11 amendments: Wi-Fi 4 is 802.11n, 5 is ac, 6 and 6E are ax, with 6E adding the 6 GHz band, and 7 is be. Both ends must support a generation to use its features.
**Usage:** "The access point is Wi-Fi 7 but your laptop is Wi-Fi 5, so you get Wi-Fi 5."
**Related:** 802.11ax, 6 GHz band, backward compatibility, MCS index
**Plain:** Version numbers for wireless networking. A higher number usually means faster and better in crowds.
**Simple:** Like phone models: the new feature only works if both your phone and the other side have it.

### legacy 802.11 standards (a, b, g)
**Meaning:** Early Wi-Fi versions with low data rates. Their frames take much longer to send, and protection mechanisms for old clients add overhead, so a few legacy devices or low basic rates can slow a whole cell.
**Usage:** "Disable the lowest legacy rates, one old scanner shouldn't eat all the airtime."
**Related:** airtime, basic rate, backward compatibility, Wi-Fi generations
**Plain:** Very old kinds of Wi-Fi that still work but hold others back.
**Simple:** One slow walker on a narrow path delays everyone behind them.

### Wi-Fi association
**Meaning:** The step where a client, after 802.11 authentication, registers with one access point by exchanging association request and response frames. Then any WPA key handshake follows and data can flow.
**Usage:** "The client associates and then fails the four-way handshake, so check the passphrase."
**Related:** SSID, four-way handshake, roaming, access point
**Plain:** The moment your device officially joins a particular wireless box.
**Simple:** Checking in at one reception desk: you are now on that desk's guest list.

### probe request
**Meaning:** A management frame a client sends to find networks, either for any network or for a named one. Access points answer with a probe response. Devices use random MAC addresses while probing to reduce tracking.
**Usage:** "The capture shows probe requests but no responses on that channel."
**Related:** beacon frame, SSID, MAC address randomization, active scanning
**Plain:** Your device calling out "which networks are here?".
**Simple:** Walking into a dark room and asking "anyone here?", then waiting for voices.

### management, control and data frames
**Meaning:** The three 802.11 frame types. Management frames handle discovery, joining and leaving, control frames coordinate access to the radio, such as acknowledgments, and data frames carry the actual traffic.
**Usage:** "Filter the capture to management frames to see why the client keeps leaving."
**Related:** beacon frame, probe request, RTS/CTS, Protected Management Frames
**Plain:** Wireless messages come in three kinds: setting up, keeping order and carrying your data.
**Simple:** In a meeting: introductions, "go ahead" and "got it" signals, and the actual discussion.

### RTS/CTS
**Meaning:** An optional exchange before sending on Wi-Fi: the sender asks with Request to Send and the receiver answers Clear to Send, which tells others to stay quiet. It helps with hidden nodes but adds overhead.
**Usage:** "Lower the RTS threshold, the two far clients can't hear each other and keep colliding."
**Related:** hidden node problem, CSMA/CA, airtime, control frame
**Plain:** A device asks for permission to talk so that two don't speak at once.
**Simple:** Raising your hand and waiting for the chair to nod, which also tells the others to wait.

### airtime
**Meaning:** The share of time a device or network occupies the radio channel. Only one transmission per channel and area works at a time, so slow or far clients use far more airtime for the same data.
**Usage:** "Throughput is low because one distant client is hogging the airtime."
**Related:** channel utilization, airtime fairness, MCS index, legacy 802.11 standards
**Plain:** Wireless devices share time on the air, and slow ones take up more of it.
**Simple:** One microphone for a whole panel: a slow talker leaves less time for everyone else.

### guard interval
**Meaning:** A short gap placed between radio symbols so that delayed reflections of one symbol die out before the next. A shorter interval raises speed slightly, while a longer one copes better with large or reflective spaces.
**Usage:** "Use the longer guard interval on the outdoor link, echoes are corrupting symbols."
**Related:** multipath propagation, symbol, OFDM, MCS index
**Plain:** A tiny pause between pieces of a radio signal so echoes don't blur them together.
**Simple:** Pausing between words in an echoing hall so each one fades before the next.

### modulation (QAM, 1024-QAM, 4096-QAM)
**Meaning:** The way bits are encoded onto a radio wave. Quadrature amplitude modulation varies amplitude and phase, and higher orders pack more bits into each symbol but need a much cleaner signal, typically close to the access point.
**Usage:** "You only get 4096-QAM almost next to the access point."
**Related:** MCS index, signal-to-noise ratio, symbol, data rate
**Plain:** The method of packing data into radio waves. Denser packing is faster but easier to garble. QAM is short for quadrature amplitude modulation.
**Simple:** Reading a chart with four colors is easy from far away, but telling hundreds of shades apart needs a close, clear look.

### MCS index
**Meaning:** Modulation and Coding Scheme index, a number that stands for a combination of modulation and error-correction rate, and in 802.11n also the number of spatial streams. Devices change it constantly to suit signal quality.
**Usage:** "The client sits at a low MCS, so the signal is weak or noisy."
**Related:** modulation, spatial stream, data rate, rate adaptation
**Plain:** A code for how fast and how cautiously two wireless devices are currently talking.
**Simple:** Gears on a bicycle: the device shifts down when the road to the access point gets steep.

### data rate vs real throughput (PHY rate)
**Meaning:** The PHY rate is the speed at which bits of a frame go over the air. Application throughput is much lower, often around half or less, because of acknowledgments, waiting, headers, retries and sharing the channel.
**Usage:** "The adapter says 1200 Mbps, but that's the PHY rate, not what the copy will reach."
**Related:** throughput, airtime, MCS index, speed test
**Plain:** The big number on the box is a theoretical radio speed. What you actually get is noticeably less.
**Simple:** A train's top speed compared with your real travel time, including stops and waiting on the platform.

### channel utilization
**Meaning:** The percentage of time a Wi-Fi channel is sensed as busy, by your own traffic, other networks or noise. High values mean devices wait longer to transmit, even when signal strength is good.
**Usage:** "Channel utilization is at 80 percent before we even send anything."
**Related:** airtime, Wi-Fi channel, interference, spectrum analyzer
**Plain:** How much of the time the wireless lane is already occupied.
**Simple:** How often a shared bathroom is taken when you walk past.

### overlapping channels (1, 6, 11)
**Meaning:** In the 2.4 GHz band, channels are spaced 5 MHz apart but a signal is about 20 MHz wide, so neighbors overlap. Channels 1, 6 and 11 are the usual set that stays clear of each other.
**Usage:** "Someone set channel 3, which interferes with both 1 and 6, move it."
**Related:** Wi-Fi channel, 2.4 GHz band, co-channel interference, channel bonding
**Plain:** Most lanes in the older wireless band spill into each other, and only three can be used side by side cleanly.
**Simple:** Wide beach towels on narrow marked spots: only every fifth spot fits without covering a neighbor.

### channel bonding
**Meaning:** Combining neighboring Wi-Fi channels into one wider channel, such as 40, 80 or 160 MHz, for higher data rates. Wider channels pick up more noise and leave fewer separate channels for nearby access points.
**Usage:** "In the dense office, drop to 40 MHz, channel bonding is causing more overlap than speed."
**Related:** channel width, Wi-Fi channel, interference, data rate
**Plain:** Joining lanes makes a wider, faster road, but leaves less room for neighbors.
**Simple:** Taking two parking spaces for a wide truck: more load, but fewer spots for others.

### antenna gain (dBi)
**Meaning:** How strongly an antenna concentrates radio energy in certain directions compared with an ideal antenna radiating equally everywhere, expressed in dBi. It adds no power, so more gain one way means less elsewhere, and legal limits apply.
**Usage:** "The high-gain antenna flattens the pattern, so the floor above gets less signal."
**Related:** directional antenna, transmit power, EIRP, dBm
**Plain:** How much an antenna focuses its signal in one direction instead of spreading it all around.
**Simple:** A flashlight's reflector doesn't add battery power. It narrows the light so it reaches further.

### omnidirectional vs directional antenna
**Meaning:** An omnidirectional antenna radiates roughly equally all around its axis and suits covering a room. A directional antenna focuses toward one side for longer reach and less interference from elsewhere, and must be aimed.
**Usage:** "Use directional antennas for the link to the warehouse, omnis waste power sideways."
**Related:** antenna gain, wireless bridge, beamwidth, access point placement
**Plain:** One kind of antenna sends all around, the other mostly one way.
**Simple:** A bare light bulb lights the whole room, while a spotlight lights one far wall.

### dBm
**Meaning:** A logarithmic unit of power relative to one milliwatt, used for radio signals. Received Wi-Fi values are negative: around -50 dBm is strong and -80 dBm weak. A difference of 3 dB is about double or half the power.
**Usage:** "We're at -78 dBm in that corner, too weak for video calls."
**Related:** signal strength, attenuation, signal-to-noise ratio, dBi
**Plain:** The number that measures how strong a radio signal is. Closer to zero is stronger.
**Simple:** Like floors below ground: minus 50 is much nearer the surface than minus 80.

### attenuation
**Meaning:** The loss of signal power as it travels, through distance, walls, water, metal, glass coatings or cables and connectors. Higher frequencies usually suffer more. It is measured in decibels.
**Usage:** "That fire door adds so much attenuation that the 5 GHz signal is gone behind it."
**Related:** dBm, path loss, frequency band, dead zone
**Plain:** A signal gets weaker the further it goes and the more things it passes through.
**Simple:** A voice fades across a long hall and becomes a mumble behind a closed door.

### multipath propagation
**Meaning:** A radio signal reaching the receiver over several paths because of reflections, each arriving slightly later. Copies can cancel or blur each other, though MIMO systems use the different paths to carry separate streams.
**Usage:** "Moving the antenna a few centimeters fixed it, classic multipath fading."
**Related:** fading, MIMO, guard interval, reflection
**Plain:** The signal bounces off things and arrives more than once, which can help or hurt.
**Simple:** In a tiled bathroom your voice comes back from every wall, slightly out of step.

### line of sight
**Meaning:** An unobstructed straight path between two antennas. Microwave and other high-frequency links usually need it, and trees, buildings or terrain in the way weaken or block the link.
**Usage:** "The link worked in winter, now the leaves block line of sight."
**Related:** Fresnel zone, wireless bridge, mmWave, attenuation
**Plain:** The two antennas can "see" each other with nothing in between.
**Simple:** Signaling with a flashlight only works if your friend can actually see the light.

### Fresnel zone
**Meaning:** An elongated, football-shaped region around the straight line between two antennas where obstacles disturb the signal, even if the line itself is clear. A common rule keeps at least 60 percent of the first zone free.
**Usage:** "You can see the other antenna, but the roof edge cuts into the Fresnel zone, raise the mast."
**Related:** line of sight, wireless bridge, attenuation, antenna height
**Plain:** A radio link needs some free space around its path, not just a clear view.
**Simple:** A wide cart needs room on both sides of the line it drives, not only a clear view of the exit.

### wireless bridge (point-to-point link)
**Meaning:** A pair of radios with directional antennas that joins two network segments, typically in separate buildings, where laying cable is impractical. Alignment, line of sight and weather affect its performance.
**Usage:** "We connected the gatehouse with a point-to-point link instead of digging up the yard."
**Related:** directional antenna, line of sight, Fresnel zone, backhaul
**Plain:** Two antennas facing each other that work like a network cable through the air.
**Simple:** Two people on facing balconies passing messages with a pair of aimed megaphones.

### mesh backhaul
**Meaning:** The link that carries traffic between mesh Wi-Fi units and back to the router. A wired backhaul is fastest and most stable. A wireless one shares radio capacity, sometimes on a dedicated band.
**Usage:** "Run a cable for the mesh backhaul and the speed on the upper floor doubles."
**Related:** mesh Wi-Fi, access point, airtime, Wi-Fi extender
**Plain:** The connection the wireless boxes in your home use to talk to each other.
**Simple:** The service corridor between kitchen and dining rooms: if it is narrow, every table waits.

### roaming threshold (sticky client)
**Meaning:** The signal level at which a device starts looking for a better access point. Clients decide this themselves, and a sticky one holds on to a weak, distant one. Tuning power and minimum rates, or steering standards, can help.
**Usage:** "That laptop is a sticky client, it stays on the lobby access point from across the floor."
**Related:** roaming, 802.11k/v, transmit power, minimum data rate
**Plain:** Some devices cling to a far-away wireless box although a nearer one is available.
**Simple:** Someone keeps shouting to a friend across the hall instead of asking the person right next to them.

### PMK, PTK and GTK
**Meaning:** Keys in WPA security. The Pairwise Master Key comes from the passphrase or the login. The four-way handshake derives from it a Pairwise Transient Key for one client's traffic, and delivers the Group Temporal Key for broadcast and multicast.
**Usage:** "Unicast works but discovery fails after a while, maybe the GTK rekey goes wrong."
**Related:** four-way handshake, WPA2, WPA3, session key
**Plain:** A set of secret keys made when you join protected Wi-Fi: a root one, a personal one and a shared one.
**Simple:** A master contract, a private locker key made from it for you, and one shared key for the common room.

### TKIP and CCMP
**Meaning:** Two Wi-Fi encryption protocols. TKIP was a stopgap for old WEP hardware and is deprecated. CCMP, based on AES, is the standard protection in WPA2. Enabling TKIP also limits speed.
**Usage:** "Set the network to AES only, the mixed TKIP mode caps everyone's rate."
**Related:** WPA2, WEP, AES, WPA3
**Plain:** An old weak method and a newer strong one for scrambling wireless traffic.
**Simple:** A patched-up old lock compared with a proper new one. Keep the new one.

### KRACK
**Meaning:** Key reinstallation attacks, disclosed in 2017, that abused the WPA2 handshake to make a client reuse encryption values, weakening protection for an attacker within radio range. Software updates for clients and access points fix it.
**Usage:** "That old scanner never got the KRACK patch, isolate it or replace it."
**Related:** WPA2, four-way handshake, nonce reuse, patching
**Plain:** A discovered weakness in common Wi-Fi protection that updates have since closed.
**Simple:** Tricking someone into reusing a one-time code, which makes the secret easier to work out.

### captive network assistant
**Meaning:** The small browser window a phone or laptop opens when it detects that a Wi-Fi network requires a web login before internet access. It is limited compared with a full browser, which can break some login pages.
**Usage:** "The payment step fails in the captive network assistant, tell guests to open a real browser."
**Related:** captive portal, guest Wi-Fi, connectivity check, HTTP redirect
**Plain:** The pop-up window that asks you to accept terms or sign in on hotel or café Wi-Fi.
**Simple:** A small hatch at the entrance where you sign the visitor book before going in.

### Passpoint (Hotspot 2.0)
**Meaning:** A Wi-Fi Alliance program, based on 802.11u, that lets devices discover and join participating hotspots automatically using installed credentials, with WPA2 or WPA3 Enterprise security and no web login page.
**Usage:** "With a Passpoint profile, phones join at the venue without ever seeing a portal."
**Related:** 802.1X, eduroam and OpenRoaming, captive portal, RADIUS
**Plain:** Your phone recognizes partner hotspots and logs in securely by itself.
**Simple:** A transit card that opens gates in every partner city without buying a ticket each time.

### eduroam and OpenRoaming
**Meaning:** Federations that let users join Wi-Fi at many participating places with one identity. eduroam serves education and research using 802.1X and RADIUS. OpenRoaming, run by the Wireless Broadband Alliance, applies the idea more widely using Passpoint.
**Usage:** "Visiting researchers just use eduroam, their home institution checks the login."
**Related:** 802.1X, RADIUS, Passpoint, identity federation
**Plain:** Log in once with your own account and get Wi-Fi at many other places that belong to the network.
**Simple:** A library card honored by many libraries: each one asks your home library whether you are a member.

### Wi-Fi calling
**Meaning:** A carrier feature that sends phone calls and texts over Wi-Fi through an encrypted tunnel to the mobile operator, using the normal phone number. It helps indoors where cellular coverage is poor.
**Usage:** "Wi-Fi calling fails here because the firewall blocks the IPsec ports."
**Related:** VoLTE, IPsec, IMS, QoS
**Plain:** Your phone makes normal calls through the wireless internet when mobile reception is bad.
**Simple:** When the front door is stuck, you use the side door and still arrive in the same house.

### WMM (Wi-Fi Multimedia)
**Meaning:** A Wi-Fi quality of service feature based on 802.11e that sorts traffic into voice, video, best effort and background categories, giving higher ones a better chance to transmit first. It is required for higher speeds from 802.11n on.
**Usage:** "Keep WMM on, turning it off cripples modern rates and hurts voice."
**Related:** QoS, DSCP, airtime, latency
**Plain:** Wireless networks can let calls and video go ahead of things like downloads.
**Simple:** Priority boarding: those with a tight connection get on first, everyone still flies.

### WIDS and WIPS
**Meaning:** Wireless intrusion detection and prevention systems that monitor the air for rogue or look-alike access points, attack patterns and policy breaks. Detection raises alerts, prevention may also act, within what local law allows.
**Usage:** "The WIDS flagged an access point broadcasting our SSID from the parking lot."
**Related:** rogue access point, evil twin, deauthentication attack, Protected Management Frames
**Plain:** A guard for wireless networks that watches for suspicious radio activity.
**Simple:** Security cameras for the airwaves, and in the second case a guard who can also step in.

### antenna (radio antenna)
**Meaning:** The part of a radio system that turns electrical signals into radio waves and back. Its size and shape suit certain frequencies, and its placement and orientation often affect a wireless link as much as the radio itself.
**Usage:** "The router's antenna is hidden in a metal cabinet, no wonder the signal is poor."
**Related:** antenna gain, MIMO, frequency band, access point placement
**Plain:** The part that sends and catches radio signals.
**Simple:** It is the mouth and ear of a wireless device: cover it and it mumbles and mishears.

### frequency (radio frequency band)
**Meaning:** The number of wave cycles per second, and in networking the band a radio uses, such as 2.4 or 5 GHz. Lower bands generally reach further and pass walls better, while higher ones offer wider channels and more speed.
**Usage:** "Put the sensors on 2.4 GHz for range and the laptops on 5 or 6."
**Related:** Wi-Fi channel, attenuation, spectrum, mmWave
**Plain:** Which part of the radio range a device uses. That choice affects how far and how fast it reaches.
**Simple:** Bass from a neighbor's party comes through the wall, while the high notes stay behind.

### licensed vs unlicensed spectrum
**Meaning:** Licensed bands are reserved by regulators for a holder, such as a mobile operator, which controls interference. Unlicensed bands, such as those used by Wi-Fi and Bluetooth, are free to use within power rules, but everyone must tolerate each other.
**Usage:** "Unlicensed spectrum is cheap, but we can't promise no interference on it."
**Related:** frequency band, interference, private 5G, spectrum regulation
**Plain:** Some radio space is bought for exclusive use, other space is shared by anyone.
**Simple:** A reserved parking space compared with street parking that goes to whoever is there.

### mobile network (cellular network)
**Meaning:** A radio network divided into cells, each served by a base station, connected through a core network to phone services and the internet. It handles identity, billing and moving users between cells.
**Usage:** "Test the app on a real mobile network, the office Wi-Fi hides the latency."
**Related:** cell tower, cell handover, 5G, SIM card
**Plain:** The system of radio masts that lets your phone call and go online almost anywhere.
**Simple:** A chain of lamp posts: as you walk, the next one takes over lighting your way.

### cell tower (base station, eNodeB, gNodeB)
**Meaning:** A radio site with antennas that serves phones in the surrounding cells and links them to the operator's core network. The base station is called eNodeB in 4G and gNodeB in 5G.
**Usage:** "Throughput drops at noon because that cell tower is loaded, not because of our server."
**Related:** mobile network, cell handover, backhaul, 4G core
**Plain:** The mast with antennas that your phone talks to.
**Simple:** A lifeguard tower watches its own stretch of beach, and the next tower covers the next stretch.

### cell handover
**Meaning:** Moving an active call or data session from one cell to another as the user moves or conditions change. The network normally decides using the phone's signal measurements, and poor timing causes dropped calls or stalls.
**Usage:** "The video stalls on the train at every handover."
**Related:** cell tower, RSRP, roaming, mobility management
**Plain:** Your phone switches to the next mast while you keep talking.
**Simple:** Relay runners pass the baton without stopping the race.

### 3G, 2G and network shutdown
**Meaning:** Older mobile generations that many operators have switched off or are retiring to reuse their spectrum, on timelines that differ by country and operator. Devices that only support them, such as some alarms and trackers, stop working.
**Usage:** "Check the modem in those meters, it may be 2G only and the shutdown is coming."
**Related:** 5G, LTE-M, spectrum, VoLTE
**Plain:** Old mobile networks are being turned off, so some older devices lose their connection. 2G and 3G mean second and third generation.
**Simple:** When a TV station stops its old broadcast signal, old sets go blank unless replaced or upgraded.

### 5G
**Meaning:** The fifth generation of mobile network standards, offering higher data rates, more capacity and lower delay than 4G, plus features for many small devices and for network slicing. Real performance depends on band, coverage and load.
**Usage:** "The phone shows 5G, but on a low band it isn't much faster than 4G."
**Related:** 5G standalone vs non-standalone, mmWave, sub-6 GHz 5G, network slicing
**Plain:** The newer mobile network, which can be faster and serve more devices at once.
**Simple:** A widened highway: more cars can drive at once, but your trip still depends on traffic and the route.

### 5G standalone vs non-standalone
**Meaning:** Non-standalone 5G adds the new 5G radio to an existing 4G core and relies on a 4G connection for control. Standalone 5G uses its own 5G core, which enables features such as network slicing and lower latency.
**Usage:** "Slicing needs standalone 5G, this operator is still on non-standalone here."
**Related:** 5G, 4G core, AMF, SMF and UPF, network slicing
**Plain:** Early 5G leaned on the older network behind the scenes. Full 5G is new all the way through.
**Simple:** A new engine fitted into the old car, compared with a completely new car.

### mmWave
**Meaning:** Millimeter wave radio, in 5G the very high bands from roughly 24 GHz upward. It offers very wide channels and high speeds over short distances, and walls, hands and foliage block it easily.
**Usage:** "mmWave is fast in the stadium but gone once you step behind a pillar."
**Related:** 5G, sub-6 GHz 5G, line of sight, beamforming
**Plain:** A very fast kind of 5G that only works close by and with little in the way.
**Simple:** A laser pointer: sharp and direct, but your hand is enough to block it.

### sub-6 GHz 5G
**Meaning:** 5G operating on frequencies below roughly 7 GHz, despite the name, including low and mid bands. It reaches further and passes walls better than mmWave, with mid bands giving most of the practical mix of coverage and speed.
**Usage:** "Indoors you're on sub-6 5G, don't expect mmWave speeds."
**Related:** 5G, mmWave, carrier aggregation, frequency band
**Plain:** The everyday kind of 5G that covers wide areas with good speed.
**Simple:** A floodlight that reaches the whole yard, less intense than a spotlight but far more useful.

### RSRP, RSRQ and SINR
**Meaning:** Mobile signal measurements. RSRP is the received power of the cell's reference signals, RSRQ indicates their quality relative to total received power, and SINR compares wanted signal with interference plus noise.
**Usage:** "RSRP looks fine but SINR is bad, so another cell is interfering."
**Related:** dBm, signal strength, cell tower, cell handover
**Plain:** Three numbers showing how strong and how clean your mobile signal is.
**Simple:** How loud your friend sounds, how clear they are among all the sound, and how far above the noise.

### carrier aggregation
**Meaning:** Using several radio channels, possibly in different bands, at the same time for one device to increase data rate. The phone, the cell and the operator's spectrum must all support the combination.
**Usage:** "With carrier aggregation active, the same phone gets three times the downlink."
**Related:** LTE-Advanced, 5G, frequency band, channel bonding
**Plain:** Your phone uses several radio lanes together to download faster.
**Simple:** Filling a bucket from two taps at once.

### APN (Access Point Name)
**Meaning:** A mobile data setting that names the gateway and network a connection should use, and with it the addressing and access rules. A wrong APN leaves calls working but data failing. Companies can have private ones.
**Usage:** "The SIM registers fine but gets no data, check the APN on the router."
**Related:** SIM card, mobile network, 4G core, private 5G
**Plain:** A setting that tells your phone which doorway to use to get from the mobile network to the internet.
**Simple:** Choosing the right exit from a highway: you are on the road either way, but only one exit leads where you want.

### SIM card
**Meaning:** A secure chip, removable or embedded as an eSIM, that stores the subscriber's identity and secret keys so the mobile network can authenticate the device and apply the subscription.
**Usage:** "The field router has two SIM cards from different carriers for failover."
**Related:** eSIM, IMSI and IMEI, APN, authentication
**Plain:** The small chip that tells the mobile network who you are and what plan you have.
**Simple:** A membership card with a hidden secret that the club's door can verify.

### IMSI and IMEI
**Meaning:** The IMSI is the subscriber number stored on the SIM and used by the mobile network to identify the account. The IMEI identifies the phone or modem hardware itself. Changing the SIM changes the IMSI, not the IMEI.
**Usage:** "Whitelist the modem by IMEI, but bill the line by its IMSI."
**Related:** SIM card, IMSI catcher, device identifier, mobile network
**Plain:** One number identifies your subscription, the other the device in your hand.
**Simple:** A driver's license belongs to the person, a chassis number to the car.

### IMSI catcher (fake cell tower)
**Meaning:** A device posing as a mobile base station so nearby phones connect and reveal identifiers, or in weak older networks have traffic intercepted. Newer standards hide identities better. Disabling 2G where possible reduces exposure.
**Usage:** "Turn off 2G on the travel phones, that's what many IMSI catchers fall back to."
**Related:** IMSI and IMEI, cell tower, downgrade attack, man-in-the-middle attack
**Plain:** A fake mobile mast that tricks phones nearby into identifying themselves.
**Simple:** Someone in a fake uniform collecting names at the door, and people give them out of habit.

### AMF, SMF and UPF
**Meaning:** Core functions of 5G. The Access and Mobility Management Function handles registration and movement, the Session Management Function sets up data sessions and controls forwarding, and the User Plane Function carries the actual traffic.
**Usage:** "Put a UPF on site so the factory traffic never leaves the building."
**Related:** 5G standalone, gNodeB, 4G core, control plane and user plane
**Plain:** Three jobs in the heart of a 5G network: signing devices in, arranging their connections and moving their data.
**Simple:** At a courier firm, one person registers customers, one plans the deliveries and the drivers carry the parcels.

### VoLTE and VoNR
**Meaning:** Voice over LTE and Voice over New Radio: calls carried as IP packets on 4G and 5G with reserved quality of service, handled by the operator's IMS platform. Without them, phones fall back to older voice methods.
**Usage:** "That handset lacks VoLTE, so calls break once 3G is gone."
**Related:** IMS, QoS, Wi-Fi calling, SIP
**Plain:** Phone calls sent as data over the newer mobile networks, with priority so they sound good.
**Simple:** Voice messages travel as parcels on the same road as everything else, but in a priority lane.

### NB-IoT and LTE-M
**Meaning:** Two mobile standards for low-power devices in licensed spectrum. NB-IoT suits tiny, infrequent data from fixed sensors with deep coverage. LTE-M offers more bandwidth, lower latency and handover for moving devices.
**Usage:** "Water meters in basements go on NB-IoT, the asset trackers use LTE-M."
**Related:** LoRaWAN, IoT, power saving mode, SIM card
**Plain:** Mobile networks made for small battery gadgets that send little data and should last for years. IoT means Internet of Things.
**Simple:** A postcard service for gadgets: tiny messages, cheap to send, and no need for a parcel truck.

### LoRaWAN
**Meaning:** A network protocol on top of LoRa radio for battery devices that send small messages over long distances, usually in unlicensed bands. Devices talk to gateways, which forward to a central network server. Data rates and airtime are very limited.
**Usage:** "Soil sensors on LoRaWAN report every hour and the battery lasts for years."
**Related:** NB-IoT and LTE-M, IoT gateway, unlicensed spectrum, duty cycle
**Plain:** A radio network that lets small sensors send tiny messages very far while using little power.
**Simple:** Smoke signals: visible from far away and cheap, but only good for very short messages.

### private 5G
**Meaning:** A 5G network built for one organization's site, such as a factory or port, using dedicated or shared spectrum with its own radios and core. It gives controlled coverage, SIM-based access and predictable performance compared with shared Wi-Fi.
**Usage:** "The moving robots roam badly on Wi-Fi, so the plant is piloting private 5G."
**Related:** 5G standalone, UPF, Wi-Fi, SIM card
**Plain:** A company's own small mobile network that only its devices can use.
**Simple:** A private road on factory grounds: only your vehicles drive on it and you set the rules.

### Bluetooth pairing
**Meaning:** The process where two Bluetooth devices exchange capabilities and create shared keys, sometimes confirmed by a code or button. Stored keys, called bonding, let them reconnect securely. Methods without confirmation do not protect against interception during pairing.
**Usage:** "Delete the old pairing on both sides and pair again."
**Related:** bonding, Bluetooth Low Energy, key exchange, numeric comparison
**Plain:** Introducing two gadgets to each other once so they can talk privately afterwards.
**Simple:** Two people compare a code on their screens to be sure they reached each other, then remember one another.

### Bluetooth Low Energy advertising
**Meaning:** Short broadcasts a BLE device sends at intervals so others can discover it, connect or read small data such as a beacon identifier. Longer intervals save battery but make discovery slower. Random addresses limit tracking.
**Usage:** "The app takes ages to find the sensor, shorten the advertising interval."
**Related:** scanning, beacon, GATT, MAC address randomization
**Plain:** A small gadget regularly calls out "I'm here" so phones nearby can find it.
**Simple:** A street vendor calls out every few seconds, and passersby who want something step closer.

### UWB (ultra-wideband)
**Meaning:** A radio technology using very wide bandwidth and extremely short pulses to measure distance, and with suitable antennas direction, to within centimeters. It is used for digital car keys, item trackers and indoor positioning.
**Usage:** "UWB lets the car check you're really next to the door and not just relaying a signal."
**Related:** Bluetooth Low Energy, time of flight, relay attack, indoor positioning
**Plain:** A radio that can tell very precisely how far away something is.
**Simple:** Measuring a room by timing an echo, only with radio pulses and far finer.

### satellite-to-phone (direct to cell)
**Meaning:** Services where satellites communicate directly with ordinary or lightly adapted phones in areas without ground coverage. Capacity is limited, so messaging and emergency use often come first, and the phone needs a clear view of the sky.
**Usage:** "Direct to cell can carry a text from the site, not your video call."
**Related:** non-terrestrial network, mobile network, latency, line of sight
**Plain:** Your phone can reach a satellite when no mast is around, mostly for short messages.
**Simple:** A flare from a boat far from shore: it gets a short message out where nobody on land could hear you.
