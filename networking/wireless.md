### WPA2 (Wi-Fi Protected Access 2)
**Meaning:** Wi-Fi security standard using AES-CCMP encryption and 802.1X authentication, replacing WPA and WEP.
**Usage:** "The corporate WPA2-Enterprise network uses RADIUS for per-user credentials."
**Related:** AES, 802.1X, CCMP, PSK, EAP

### WPA3 (Wi-Fi Protected Access 3)
**Meaning:** Successor to WPA2 using SAE key exchange for stronger password protection and individualized data encryption.
**Usage:** "WPA3-Personal replaces PSK with SAE: dictionary attacks are infeasible."
**Related:** SAE, Dragonfly, forward secrecy, PMF

### 802.11 Concepts
**Meaning:** IEEE standards for wireless local area networks, defining the PHY and MAC over unlicensed radio spectrum.
**Usage:** "802.11be delivers multi-link operation across 2.4, 5, and 6 GHz bands."
**Related:** 802.11a/b/g/n/ac/ax, Wi-Fi, beacon frame, data frame

### ESS (Extended Service Set)
**Meaning:** Multiple access points providing seamless roaming under a single SSID, using coordinated channel and timing.
**Usage:** "The enterprise WLAN uses an ESS: roaming between APs is transparent."
**Related:** BSS, SSID, roaming, mobility domain

### BSS (Basic Service Set)
**Meaning:** Fundamental wireless cell consisting of one AP and its associated clients, identified by BSSID.
**Usage:** "Each BSS has a unique BSSID: the AP's MAC address."
**Related:** ESS, AP, MAC, cell

### SSID (Service Set Identifier)
**Meaning:** String identifying a wireless network, broadcast in beacon frames to announce its presence.
**Usage:** "The SSID 'corporate-guest' is open; 'corporate-employee' requires 802.1X."
**Related:** ESS, BSSID, beacon, profile

### BSSID (Basic Service Set Identifier)
**Meaning:** MAC address of the access point, uniquely identifying a BSS within an ESS.
**Usage:** "Connect to the BSSID 00:11:22:33:44:55 for the 5 GHz band."
**Related:** AP, MAC, SSID, cell

### 4G Core Concepts
**Meaning:** Long-Term Evolution (LTE) core network architecture using EPC ( Evolved Packet Core) with MME, S-GW, P-GW, and HSS for subscriber management.
**Usage:** "The 4G core routes S1 and Sgi interfaces: the SGW forwards data, the PGW handles policy."
**Related:** EPC, LTE, MME, S-GW, P-GW, HSS

### 5G Core Concepts
**Meaning:** Next-generation network architecture (5GC/AMF, SMF, UPF, NRF) built on cloud-native principles and Service-Based Architecture.
**Usage:** "The 5G core uses Network Slicing: each slice gets dedicated AMF and SMF instances."
**Related:** Service-Based Architecture, AMF, SMF, UPF, NRF, network slicing

### Bluetooth / BLE
**Meaning:** Short-range wireless technology for personal area networks, with BLE offering low-energy periodic advertising and connectionless data broadcasting.
**Usage:** "BLE beacons transmit advertisement packets: phones pick up the UUID for proximity triggers."
**Related:** Classic Bluetooth, Gatt, ATT, advertising, connection

### RF (Radio Frequency)
**Meaning:** Oscillating electromagnetic frequency range from approximately 3 kHz to 300 GHz, used for wireless transmission.
**Usage:** "The 2.4 GHz ISM band is crowded: consider 5 GHz or 6 GHz for less interference."
**Related:** ISM band, EIRP, path loss, noise floor, SNR

### ISM Band (Industrial, Scientific, and Medical Band)
**Meaning:** Portion of the radio spectrum reserved for ISM use, including Wi-Fi, Bluetooth, and other ISM devices.
**Usage:** "The 2.4 GHz and 5 GHz ISM bands are shared by Wi-Fi and Bluetooth: coexistence is essential."
**Related:** Wi-Fi, Bluetooth, spectrum, unlicensed, shared

### Channel Width
**Meaning:** Bandwidth of the radio channel in MHz, determining data rate and interference susceptibility.
**Usage:** "The 20 MHz channel is narrow but clean: the 80 MHz channel has higher throughput."
**Related:** Data rate, interference, 20/40/80/160 MHz, throughput

### Channel Plan
**Meaning:** Organized set of non-overlapping channel frequencies for a given band, used to avoid co-channel interference.
**Usage:** "The 2.4 GHz channel plan uses 1, 6, and 11 as non-overlapping channels."
**Related:** Frequencies, non-overlapping, co-channel interference, selection

### Co-Channel Interference
**Meaning:** Interference occurring when two or more BSSs use the same channel, degrading performance.
**Usage:** "Co-channel interference between the APs reduces the throughput: channel reuse is needed."
**Related:** Interference, same channel, performance, degradation

### Adjacent Channel Interference
**Meaning:** Interference occurring when BSSs use channels adjacent to each other, causing spectral overlap.
**Usage:** "Adjacent channel interference from the neighbor's 5 GHz AP bleeds into our channel."
**Related:** Spectral overlap, neighbor, bleed, performance

### Transmit Power
**Meaning:** Power level at which the AP transmits, affecting cell size and coverage area.
**Usage:** "Reduce the transmit power: the cell size shrinks and co-channel interference decreases."
**Related:** Cell size, coverage, power level, reduction

### Cell Size
**Meaning:** Physical area covered by an AP's signal, determined by transmit power, frequency, and environment.
**Usage:** "The office cell size is 30 meters: the AP is mounted on the ceiling."
**Related:** Transmit power, frequency, environment, area

### Path Loss
**Meaning:** Signal attenuation over distance, following the Free-Space Path Loss model or cluttered indoor models.
**Usage:** "The path loss at 100 meters is 70 dB: the signal is too weak for reliable reception."
**Related:** Distance, attenuation, signal strength, reception

### Noise Floor
**Meaning:** The background level of radio noise in the environment, typically expressed in dBm.
**Usage:** "The noise floor is -100 dBm: the minimum signal level for connectivity."
**Related:** Background, dBm, sensitivity, reception

### SNR (Signal-to-Noise Ratio)
**Meaning:** Difference between the received signal strength and the noise floor, indicating link quality.
**Usage:** "The SNR of 25 dB is adequate for 802.11n: higher is better for throughput."
**Related:** Received signal, noise floor, link quality, throughput

### RSSI (Received Signal Strength Indicator)
**Meaning:** Measurement of the power present in a received radio signal, often used for signal strength reporting.
**Usage:** "The RSSI of -65 dBm indicates a good signal: the client stays connected."
**Related:** Signal power, dBm, connection quality, reporting

### Roaming
**Meaning:** Seamless transition of a client device from one AP to another within the same ESS, maintaining connectivity.
**Usage:** "The client roams from AP1 to AP2: the handoff is transparent to the user."
**Related:** ESS, BSS, handoff, seamless, connectivity

### PMKID (Pairwise Master Key Identifier)
**Meaning:** Identifier used in WPA3-SAE and WPA2-PSK handshakes to speed up the 4-way handshake.
**Usage:** "The PMKID allows the 4-way handshake to skip the: expensive exponentiation step."
**Related:** WPA3, WPA2, handshake, exponentiation, speed

### FT (Fast BSS Transition)
**Meaning:** 802.11r feature enabling faster roaming by completing the handshake while still associated with the current AP.
**Usage:** "FT reduces roaming latency: the handshake starts before the client leaves the AP."
**Related:** 802.11r, roaming, latency, handoff, pre-authentication

### 802.11w (PMF)
**Meaning:** Protected Management Frames, securing management frames from spoofing and disassociation attacks.
**Usage:** "802.11w protects the disassociation frame: the attacker cannot force the client off the network."
**Related:** Management frames, spoofing, disassociation, security

### 802.11k (Radio Resource Management)
**Meaning:** Standard enabling the AP to provide radio resource measurements, assisting roaming and client steering.
**Usage:** "802.11k measurements assist the client: the AP reports neighbor AP capabilities."
**Related:** Client steering, roaming, neighbor report, capabilities

### 802.11v (BSS Transition Management)
**Meaning:** Standard enabling the AP to request or require that a client transition to a different BSS.
**Usage:** "802.11v BSS transition management: the AP requests the client to move."
**Related:** Client steering, BSS transition, request, relocation

### 802.11ac (Wi-Fi 5)
**Meaning:** Wireless standard operating in the 5 GHz band, delivering throughput up to 6.936 Gbps with MU-MIMO.
**Usage:** "802.11ac Wave 2 delivers MU-MIMO: multiple users receive data simultaneously."
**Related:** 5 GHz, MU-MIMO, throughput, Wave 2, standard

### 802.11ax (Wi-Fi 6)
**Meaning:** Wireless standard operating in 2.4 GHz and 5 GHz bands, improving efficiency with OFDMA and Target Wake Time.
**Usage:** "802.11ax in the office improves capacity: OFDMA serves multiple clients per AP."
**Related:** 2.4/5 GHz, OFDMA, Target Wake Time, efficiency, Wi-Fi 6

### 802.11be (Wi-Fi 7)
**Meaning:** Upcoming wireless standard operating in 2.4, 5, and 6 GHz bands, delivering extreme throughput with Preamble Puncturing.
**Usage:** "802.11be delivers multi-link operation: the device can transmit on multiple bands simultaneously."
**Related:** 2.4/5/6 GHz, Preamble Puncturing, multi-link, Wi-Fi 7, throughput

### OFDMA (Orthogonal Frequency-Division Multiple Access)
**Meaning:** Resource unit allocation technique in Wi-Fi 6/7, allowing multiple clients to transmit simultaneously on the same channel.
**Usage:** "OFDMA divides the channel into RUs: several clients transmit in one PUSO."
**Related:** Wi-Fi 6, resource units, simultaneous, efficiency

### Target Wake Time
**Meaning:** 802.11ax feature allowing devices to negotiate when to wake up and transmit, reducing power consumption.
**Usage:** "TWT allows the device to sleep: the AP schedules the wake time."
**Related:** 802.11ax, power saving, sleep, schedule

### MU-MIMO (Multi-User MIMO)
**Meaning:** Wireless technology serving multiple clients simultaneously using multiple spatial streams.
**Usage:** "MU-MIMO in 802.11ac serves multiple users: spatial streams improve throughput."
**Related:** MIMO, spatial streams, simultaneous, 802.11ac

### Beamforming
**Meaning:** Transmission technique directing the signal toward a specific client, improving signal strength and SNR.
**Usage:** "Beamforming focuses the signal: the client receives a stronger SNR and higher throughput."
**Related:** Signal direction, SNR, client, focused

### Preamble Puncturing
**Meaning:** 802.11be technique removing corrupted portions of the Preamble, allowing transmission on partially occupied channels.
**Usage:** "Preamble Puncturing enables operation on a channel with narrowband interference."
**Related:** 802.11be, interference, channel, removal, transmission

### 802.11ay (60 GHz Wi-Fi)
**Meaning:** Extremely high-throughput wireless standard operating at 60 GHz, with multi-gigabit rates.
**Usage:** "802.11ay in the dock delivers 10 Gbps: the 60 GHz link is directional."
**Related:** 60 GHz, multi-gigabit, directional, very high throughput

### 802.11az (Location Tracking)
**Meaning:** Standard improving RTT-based ranging and location services, enhancing indoor positioning accuracy.
**Usage:** "802.11az improves the RTT accuracy: the location estimate is more precise."
**Related:** RTT, location, indoor positioning, accuracy

### EIRP (Effective Isotropic Radiated Power)
**Meaning:** Total power radiated by an antenna, combining transmitter power and antenna gain in the main lobe.
**Usage:** "The EIRP must not exceed 36 dBm: the regulatory limit for the 5 GHz band."
**Related:** Transmitter power, antenna gain, regulatory, limit

### DART (Duty Cycle Mask)
**Meaning:** Regulatory constraint on the average transmit power over time, ensuring compliance with exposure limits.
**Usage:** "The DART ensures the average power: stays within the permitted mask."
**Related:** Regulatory, average power, mask, compliance

### Spectral Mask
**Meaning:** Regulatory limit on out-of-band emissions, ensuring the signal does not spill into adjacent channels.
**Usage:** "The spectral mask limits the out-of-band emissions: the filter meets the mask."
**Related:** Out-of-band, emissions, filter, mask, compliance

### DFS (Dynamic Frequency Selection)
**Meaning:** Mechanism detecting radar signals on DFS channels, temporarily switching to avoid interference.
**Usage:** "DFS detects the radar: the AP switches to a non-DFS channel immediately."
**Related:** Radar, channel switching, avoidance, compliance

### TPC (Transmit Power Control)
**Meaning:** Mechanism adjusting the AP's transmit power based on signal quality and regulatory limits.
**Usage:** "TPC reduces the AP power: the cell size shrinks and interference decreases."
**Related:** Power control, cell size, interference, adjustment

### HT (High Throughput)
**Meaning:** 802.11n feature enabling wider channels, MIMO, and higher data rates beyond 802.11a/g.
**Usage:** "The AP announces HT capabilities: the client negotiates the highest supported mode."
**Related:** 802.11n, MIMO, wider channels, data rates

### VHT (Very High Throughput)
**Meaning:** 802.11ac feature enabling even higher data rates, wider channels (up to 160 MHz), and multi-user MIMO.
**Usage:** "The AP announces VHT capabilities: the client selects the best mode."
**Related:** 802.11ac, data rates, wider channels, multi-user

### EHT (Extremely High Throughput)
**Meaning:** 802.11be/7 feature enabling extreme data rates through Preamble Puncturing, multi-link operation, and 320 MHz channels.
**Usage:** "The AP announces EHT capabilities: the client selects the extreme mode."
**Related:** 802.11be/7, extreme data rates, multi-link, 320 MHz

---
(continues on next page)