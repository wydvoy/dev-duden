# Wireless & IoT

Terms for wireless protocols and connected IoT devices.

### duty cycling (radio duty cycle)
**Meaning:** Keeping a device or radio asleep most of the time and waking it briefly to sense or communicate, so average current drops to near sleep level. In unlicensed bands it can also be a legal transmit-time limit.
**Usage:** "At a 1 percent duty cycle the node lasts five years on the coin cell."
**Related:** Low-power sleep modes, wake-up source (wake on interrupt), power profiling (current measurement), LoRa / LoRaWAN
**Plain:** Saving battery by letting a device sleep almost all the time and wake only briefly to do its work.
**Simple:** Like a lighthouse keeper who naps and wakes for a minute every hour to check the lamp.

### GNSS receiver module (GPS module, NMEA)
**Meaning:** A hardware module that tracks satellite signals and reports position, time and fix quality, usually as NMEA sentences over UART, sometimes with a binary protocol. Integration concerns include antenna placement, time to first fix and power use.
**Usage:** "The module needs a backup battery, otherwise every power cycle is a cold start and the first fix takes a minute."
**Related:** GNSS / GPS (Global Navigation Satellite System), UART (universal asynchronous receiver-transmitter), antenna (RF matching)
**Plain:** A small part that receives satellite signals and tells the device where it is and what time it is.
**Simple:** Like the location chip in your phone, as a separate small part you wire into your own gadget.

### LoRa / LoRaWAN
**Meaning:** LoRa is a long-range, low-power radio modulation using chirp spread spectrum; LoRaWAN is the network protocol on top, where devices send small packets via gateways to a network server. It suits battery sensors sending little data over kilometers.
**Usage:** "Each meter sends 20 bytes an hour over LoRaWAN; a single gateway covers the whole estate."
**Related:** duty cycling (radio duty cycle), NB-IoT / LTE-M, Zigbee, antenna (RF matching)
**Plain:** A radio technology for sending tiny messages over long distances on very little battery, used by sensors such as water meters.
**Simple:** Like a whistle that carries across a valley: you can't say much, but it travels far using little breath.

### NFC / RFID
**Meaning:** RFID identifies tags by radio, from passive inventory labels to long-range tags; NFC is a short-range, high-frequency RFID family for centimeter-range exchanges such as payment cards and phone tap interactions. Passive tags draw power from the reader's field.
**Usage:** "Provision the device by tapping a phone on its NFC tag instead of pairing over Bluetooth."
**Related:** Bluetooth / BLE, antenna (RF matching), smart card
**Plain:** Ways of reading small chips wirelessly when they come close to a reader, like tapping a bank card or scanning a shop tag.
**Simple:** Like tapping your transit card on the gate: the card has no battery, the gate powers it for a moment.

### antenna matching (RF matching network)
**Meaning:** The antenna radiates and receives RF energy; a matching network of inductors and capacitors tunes impedance to the radio, typically 50 ohms, so power is not reflected. Enclosure, ground plane and nearby parts shift tuning, so it is verified on the final product.
**Usage:** "Range dropped in the plastic housing; retune the pi network with the VNA."
**Related:** inductor (ferrite bead), Capacitor, PCB (printed circuit board), Bluetooth / BLE
**Plain:** The part that sends and receives radio signals, plus small components that tune it so the signal isn't wasted.
**Simple:** Like tuning a guitar string to the right note; slightly off and the sound gets weak.

### NB-IoT / LTE-M
**Meaning:** Low-power cellular standards for IoT on existing mobile networks: NB-IoT uses narrow bandwidth for tiny, infrequent messages and deep coverage; LTE-M offers more throughput, mobility and voice. Power-saving modes let devices sleep for long periods.
**Usage:** "Trackers move between cells, so use LTE-M; the static meters can stay on NB-IoT."
**Related:** LoRa / LoRaWAN, duty cycling (radio duty cycle), SIM provisioning
**Plain:** Mobile-phone network options made for small devices that send little data and must run for years on a battery.
**Simple:** Like a text-only phone plan that costs little power, made for machines instead of people.

### Thread / Matter
**Meaning:** Thread is a low-power IPv6 mesh network protocol on 802.15.4 radios; Matter is an application-layer smart-home standard that runs over Thread, Wi-Fi or Ethernet. Together they let devices from different vendors interoperate with common controllers.
**Usage:** "Ship the sensor as a Matter-over-Thread device so it works with any of the major home hubs."
**Related:** Zigbee, Bluetooth / BLE, mesh network
**Plain:** A shared way for smart-home gadgets from different brands to talk to each other and to any home app, even through a low-power network.
**Simple:** Like a universal language that lets lights, locks and speakers from different shops understand each other.

### Zigbee
**Meaning:** A low-power mesh networking protocol on 802.15.4 radios, where mains-powered devices route messages for battery devices. Widely used in home automation and lighting; newer smart-home designs often favor Thread.
**Usage:** "The battery sensors are Zigbee end devices, so the plugs have to act as routers."
**Related:** Thread / Matter, Bluetooth / BLE, mesh network
**Plain:** A wireless system where smart-home gadgets pass messages along to each other to reach farther while using little power.
**Simple:** Like people in a line passing a note hand to hand to reach the far end of a hall.

### ESP-NOW
**Meaning:** Espressif's connectionless protocol for sending short packets directly between ESP chips over Wi-Fi radio, without a router. Wake-up and sending are fast, which suits battery sensors, but only Espressif devices understand it.
**Usage:** "Send the reading over ESP-NOW and go back to sleep, joining Wi-Fi takes too long."
**Related:** ESP32, duty cycling, Low-power sleep modes, MQTT
**Plain:** A way for certain small boards to send each other short messages directly, without a Wi-Fi network.
**Simple:** Calling across the garden fence instead of phoning.

### UWB (ultra-wideband)
**Meaning:** A short-range radio technique using very short pulses over a wide band to measure distance to about ten centimeters by signal travel time. It is used for digital car keys, item trackers and indoor positioning.
**Usage:** "Bluetooth signal strength is too vague for that, use UWB ranging."
**Related:** Time of Flight, RSSI, GNSS receiver module, Bluetooth / BLE
**Plain:** A radio technique that can tell very precisely how far away something is, even indoors.
**Simple:** Counting the seconds between lightning and thunder to judge the distance.

### link budget (radio link margin)
**Meaning:** The sum of transmit power, antenna gains and losses along a radio path compared with the receiver's sensitivity. What is left over is the margin; with too little, the link fails when a wall, rain or a hand gets in the way.
**Usage:** "We only have 6 dB left in the link budget, a metal enclosure will kill it."
**Related:** RSSI, antenna matching, LoRa / LoRaWAN, Path loss
**Plain:** A calculation showing whether a radio signal will still be strong enough when it arrives.
**Simple:** Checking the fuel will last: full tank, minus hills and headwind, plus a reserve.

### Home Assistant
**Meaning:** An open-source smart-home platform that runs locally and connects devices from many vendors for dashboards and automations. Embedded developers often integrate gadgets through MQTT discovery, ESPHome or Matter.
**Usage:** "Publish the MQTT discovery message and Home Assistant adds the sensor by itself."
**Related:** ESPHome, MQTT, Thread / Matter, Zigbee
**Plain:** Free software that brings lamps, sensors and heating from different makers together in one app at home.
**Simple:** One universal remote replacing the six on your coffee table.

### IoT (Internet of Things)
**Meaning:** Everyday objects and equipment with sensors or actuators that connect to a network to report data or be controlled, such as thermostats, meters and trackers. It combines electronics, firmware, radio, cloud services and long-term security updates.
**Usage:** "An IoT product isn't done at shipping, we have to keep updating it for years."
**Related:** IoT hub (AWS IoT Core, Azure IoT Hub), MQTT broker (Mosquitto), over-the-air update, edge AI (on-device inference)
**Plain:** Ordinary things like lamps, heaters or plant pots that are connected to the internet or a local network.
**Simple:** A plant pot that sends your phone a message when the soil is dry.

### Wi-Fi on microcontrollers (station mode)
**Meaning:** In station mode a microcontroller joins an existing wireless network as a client, like a phone does, and gets an IP address. Firmware must handle wrong passwords, weak signal and reconnecting after the router restarts.
**Usage:** "Register for the disconnect event and reconnect, station mode won't fix every drop for you."
**Related:** access point mode (SoftAP), Wi-Fi provisioning (captive portal setup), retry with backoff (device reconnect), RSSI (signal strength)
**Plain:** The small board logs in to your home Wi-Fi just like any other device.
**Simple:** A houseguest who asks for the Wi-Fi password and then uses your network like everyone else.

### access point mode (SoftAP)
**Meaning:** A mode in which the microcontroller creates its own Wi-Fi network that phones or laptops join directly. It is used for first-time setup or local control where there is no router, with limits on the number of clients.
**Usage:** "If it can't find the saved network, fall back to SoftAP so the user can reconfigure it."
**Related:** Wi-Fi on microcontrollers (station mode), Wi-Fi provisioning (captive portal setup), web server on a device
**Plain:** The gadget makes its own small Wi-Fi network that you can connect to with your phone.
**Simple:** A food truck that brings its own counter, so you can order without there being a restaurant nearby.

### Wi-Fi provisioning (captive portal setup)
**Meaning:** Giving a new device the network name and password, often through its own temporary access point with a setup page that opens automatically, or through Bluetooth from an app. Credentials should be transferred and stored securely.
**Usage:** "Users get stuck in provisioning because their phone leaves a network without internet."
**Related:** access point mode (SoftAP), non-volatile storage (NVS, Preferences), Bluetooth Low Energy (BLE), factory reset
**Plain:** The first-time setup where you tell a new gadget which Wi-Fi to use. A captive portal is a page that pops up by itself.
**Simple:** A new employee hands you a form to fill in once, and from then on knows how to get into the building.

### 2.4 GHz band
**Meaning:** A license-free frequency range used worldwide by Wi-Fi, Bluetooth, Zigbee, Thread and many proprietary radios. It offers good data rates but is crowded, disturbed by microwave ovens and weaker through walls than lower bands.
**Usage:** "The sensor drops out near the kitchen, 2.4 GHz doesn't like the running microwave."
**Related:** radio interference (coexistence), sub-GHz radio (868 MHz, 915 MHz, 433 MHz), Bluetooth Low Energy (BLE)
**Plain:** A shared slice of radio frequencies that many wireless gadgets use at once. GHz, gigahertz, is a measure of frequency.
**Simple:** A busy café where many tables talk at once: it works, but sometimes you have to repeat yourself.

### sub-GHz radio (868 MHz, 915 MHz, 433 MHz)
**Meaning:** Radio links below 1 GHz, which travel farther and pass obstacles better than 2.4 GHz at lower data rates. Allowed frequencies, power and transmit time differ by region, for example 868 MHz in Europe and 915 MHz in North America.
**Usage:** "Order the 868 MHz version for Europe, the 915 one isn't legal here."
**Related:** spreading factor, LoRaWAN gateway (The Things Network), Z-Wave, 2.4 GHz band
**Plain:** Lower radio frequencies that reach farther but carry less information.
**Simple:** The deep bass from a party travels several houses down, while the words of the song get lost.

### Bluetooth Low Energy (BLE)
**Meaning:** A short-range 2.4 GHz radio technology designed for battery devices that exchange small amounts of data. Devices advertise, connect and expose values through GATT. It is not directly compatible with Bluetooth Classic.
**Usage:** "The phone app reads the sensor over BLE, so a coin cell lasts for months."
**Related:** GATT (service and characteristic), BLE advertising (beacon), Bluetooth Classic (SPP, A2DP), BLE central and peripheral
**Plain:** A power-saving kind of Bluetooth for gadgets like fitness bands and sensors.
**Simple:** A short text message now and then instead of a phone call that stays open all day.

### Bluetooth Classic (SPP, A2DP)
**Meaning:** The original Bluetooth radio mode for continuous connections, with profiles such as SPP for a serial port replacement and A2DP for streaming audio. Among ESP32 chips only some, such as the original ESP32, support it.
**Usage:** "That speaker project needs A2DP, so a C3 won't work."
**Related:** Bluetooth Low Energy (BLE), ESP32-S3 and ESP32-C3, UART, NimBLE (Bluedroid)
**Plain:** The older form of Bluetooth, used for things like wireless music and cable replacement.
**Simple:** A steady garden hose rather than an occasional cup of water: good for music that must keep flowing.

### BLE advertising (beacon)
**Meaning:** Short packets a BLE device broadcasts periodically to announce itself, with a name, identifiers or small data. A beacon only advertises, and a longer advertising interval saves power but makes discovery slower.
**Usage:** "Put the battery level in the advertising data, then nobody needs to connect."
**Related:** Bluetooth Low Energy (BLE), BLE scanner app (nRF Connect), indoor positioning (BLE angle of arrival), BLE central and peripheral
**Plain:** A device repeatedly calls out "here I am" so that phones nearby can notice it.
**Simple:** A lighthouse blinks its pattern for any ship that looks, without knowing who is watching.

### GATT (service and characteristic)
**Meaning:** The Generic Attribute Profile defines how data is organized over a BLE connection. A device offers services, each grouping characteristics that a client can read, write or subscribe to, identified by UUIDs.
**Usage:** "Add a notify characteristic for the temperature so the app doesn't have to poll."
**Related:** Bluetooth Low Energy (BLE), BLE central and peripheral, MTU size (BLE MTU), UUID
**Plain:** The filing system a Bluetooth gadget uses to offer its values and settings.
**Simple:** A menu with sections (services) and dishes (characteristics): some you can only look at, others you can change.

### BLE central and peripheral
**Meaning:** Connection roles in Bluetooth Low Energy. The peripheral advertises and waits, such as a heart rate strap, and the central scans and starts the connection, such as a phone. Many chips can act as either or both.
**Usage:** "Our board has to be a central here, it connects to the sensors, not the other way around."
**Related:** BLE advertising (beacon), GATT (service and characteristic), BLE connection interval
**Plain:** One side announces itself and offers data, the other looks for it and makes the connection.
**Simple:** A shop hangs out a sign and waits. The customer walks in and starts the conversation.

### BLE connection interval
**Meaning:** How often two connected BLE devices meet to exchange data, classically between 7.5 ms and 4 s, with much shorter intervals as an optional feature in newer Bluetooth versions. Short intervals lower delay and raise throughput, long ones save power, and the central has the final say.
**Usage:** "Request a longer connection interval after the sync, the idle current is too high."
**Related:** BLE central and peripheral, latency (sensor-to-cloud delay), deep sleep, MTU size (BLE MTU)
**Plain:** The rhythm at which two connected gadgets check in with each other. Less often means longer battery life.
**Simple:** Checking your mailbox every hour gets news faster than once a day, but you walk out there far more.

### BLE pairing and bonding
**Meaning:** Pairing is the exchange in which two BLE devices agree on encryption keys, with methods that differ in protection against eavesdroppers in the middle. Bonding stores those keys so later connections are secured without repeating it.
**Usage:** "After the firmware erase the phone still has the old bond, remove the device and pair again."
**Related:** Bluetooth Low Energy (BLE), non-volatile storage (NVS, Preferences), GATT (service and characteristic)
**Plain:** Pairing is the first secure introduction. Bonding means both remember it for next time.
**Simple:** Exchanging house keys with a new neighbor once, then keeping them so you needn't arrange it again.

### MTU size (BLE MTU)
**Meaning:** The Maximum Transmission Unit for BLE's attribute protocol, which limits how much data fits in one read, write or notification. The default is 23 bytes, leaving 20 for a notification's value, and a larger size can be negotiated.
**Usage:** "The JSON arrives cut off at 20 bytes, negotiate a bigger MTU or split it."
**Related:** GATT (service and characteristic), BLE connection interval, Bluetooth Low Energy (BLE)
**Plain:** The biggest chunk of data two Bluetooth devices send in one go. Longer messages must be split.
**Simple:** A text too long for one message gets cut into several, unless both phones agree to allow longer ones.

### BLE scanner app (nRF Connect)
**Meaning:** A phone or desktop tool that lists nearby BLE devices, shows their advertising data and signal strength, connects and reads or writes characteristics. nRF Connect from Nordic Semiconductor is a widely used one.
**Usage:** "Check with nRF Connect first whether the board advertises before blaming our app."
**Related:** BLE advertising (beacon), GATT (service and characteristic), RSSI (signal strength)
**Plain:** An app that shows what Bluetooth gadgets around you are saying, so you can test your own.
**Simple:** A stethoscope for your gadget: you listen directly before deciding which part is ill.

### NimBLE (Bluedroid)
**Meaning:** Two Bluetooth host stacks available in ESP-IDF. Apache NimBLE supports only Low Energy and uses noticeably less flash and RAM, while Bluedroid is larger and also supports Bluetooth Classic on chips that have it.
**Usage:** "Switch to NimBLE, we only need BLE and we're short on RAM."
**Related:** Bluetooth Low Energy (BLE), Bluetooth Classic (SPP, A2DP), firmware size (flash usage report), Kconfig (menuconfig)
**Plain:** Two alternative software packages that handle Bluetooth on these chips, one lighter and one fuller.
**Simple:** A slim travel toolkit or the full toolbox: the slim one is enough if you only ever tighten screws.

### mesh network
**Meaning:** A network in which nodes forward messages for each other, so data can travel beyond one radio hop and route around failed nodes. Thread, Zigbee and Bluetooth Mesh use it, and relaying nodes usually need steady power.
**Usage:** "Add a mains-powered plug halfway, it relays for the sensor in the garage."
**Related:** Zigbee2MQTT, Meshtastic, RSSI (signal strength), packet loss (wireless packet loss)
**Plain:** Devices pass messages along for one another, so the network reaches farther than a single radio can.
**Simple:** A note handed from desk to desk to reach the far side of the classroom.

### RSSI (signal strength)
**Meaning:** Received Signal Strength Indicator, a number showing how strong a received radio signal is, often in dBm where values closer to zero are stronger. It is a rough clue for link quality and a poor measure of distance.
**Usage:** "RSSI is around minus 85 dBm at that spot, move the gateway or the antenna."
**Related:** antenna (PCB antenna, external antenna), packet loss (wireless packet loss), indoor positioning (BLE angle of arrival)
**Plain:** A reading of how loudly the device hears the other radio. Minus 50 is much better than minus 90.
**Simple:** A voice sounds fainter from farther away, but also through a closed door, so loudness alone won't tell you the distance.

### antenna (PCB antenna, external antenna)
**Meaning:** The part that turns electrical signals into radio waves and back. A PCB antenna is a copper trace on the board, cheap but sensitive to nearby metal and the enclosure, while an external antenna on a connector can be placed better.
**Usage:** "Keep the ground plane and the battery away from the PCB antenna, or range will be terrible."
**Related:** RSSI (signal strength), 2.4 GHz band, FCC certification (Part 15)
**Plain:** The piece that sends and catches the radio signal. PCB means printed circuit board.
**Simple:** Cupping your hand over your mouth muffles your voice, and metal near an antenna does something similar to its signal.

### packet loss (wireless packet loss)
**Meaning:** Radio messages that never arrive intact because of weak signal, collisions, interference or a sleeping receiver. Firmware and protocols cope with acknowledgements, retries, sequence numbers and by tolerating missing readings.
**Usage:** "Number each reading, then we can see how many the gateway actually misses."
**Related:** RSSI (signal strength), radio interference (coexistence), retry with backoff (device reconnect), MQTT topic (publish and subscribe)
**Plain:** Some wireless messages get lost on the way, so important ones need to be confirmed or sent again.
**Simple:** Calling across a windy field, a few words vanish, so you ask "did you get that?"

### radio interference (coexistence)
**Meaning:** Disturbance of a wireless link by other transmitters or electrical noise. Coexistence means the measures that let radios share a band or a chip, such as channel selection, frequency hopping and time-sharing between Wi-Fi and Bluetooth.
**Usage:** "Wi-Fi and BLE share one radio on that chip, so enable software coexistence and expect some slowdown."
**Related:** 2.4 GHz band, packet loss (wireless packet loss), EMC Directive (emissions and immunity)
**Plain:** Other signals talking over yours, and the tricks that help several wireless gadgets get along.
**Simple:** Two people sharing one phone line must take turns, or both conversations suffer.

### spreading factor
**Meaning:** A LoRa radio setting that controls how long each symbol is spread in time. A higher spreading factor reaches farther and tolerates weaker signals, but sends much more slowly, using more airtime and battery.
**Usage:** "Only the far sensor needs SF12, the close ones waste airtime with it."
**Related:** sub-GHz radio (868 MHz, 915 MHz, 433 MHz), LoRaWAN gateway (The Things Network), airtime, duty cycle limit
**Plain:** A dial that trades speed for distance in a long-range radio system.
**Simple:** Speaking very slowly and clearly gets understood across a valley, but saying one sentence takes a long time.

### LoRaWAN gateway (The Things Network)
**Meaning:** A receiver that hears LoRa packets from many nodes and forwards them over the internet to a network server, which passes data to applications. The Things Network is a community-based LoRaWAN network where people can add gateways.
**Usage:** "There's no gateway in range on that farm, so we'll mount our own and register it."
**Related:** spreading factor, sub-GHz radio (868 MHz, 915 MHz, 433 MHz), IoT hub (AWS IoT Core, Azure IoT Hub)
**Plain:** A base station that picks up long-range messages from small sensors and sends them on to the internet.
**Simple:** A lookout tower that hears faint calls from far-off fields and relays them to town by telephone.

### Meshtastic
**Meaning:** An open-source project that turns inexpensive LoRa boards into an off-grid mesh for short text messages and positions. Nodes relay for each other, and a phone usually connects to a node over Bluetooth.
**Usage:** "We flashed Meshtastic on the boards to text between the huts where there's no coverage."
**Related:** mesh network, spreading factor, Bluetooth Low Energy (BLE), sub-GHz radio (868 MHz, 915 MHz, 433 MHz)
**Plain:** Free software that lets small radio boards send text messages without any phone network or internet.
**Simple:** Walkie-talkies that send texts and pass each other's messages along the valley.

### SIM and eSIM (cellular module, AT commands)
**Meaning:** A SIM holds the subscription identity a cellular modem needs to join a mobile network. It can be a removable card or an embedded eSIM whose profile can be provisioned remotely. The device design must also account for data costs, coverage and roaming.
**Usage:** "Solder an eSIM, a card tray in a vibrating machine is asking for trouble."
**Related:** AT command, LTE Cat 1 (4G IoT module), satellite IoT
**Plain:** The tiny ID that lets a device use a mobile network, either as a little card or built in.
**Simple:** A library card for the phone network: without it, the device may stand at the door but borrow nothing.

### AT command
**Meaning:** A short text instruction, starting with AT, sent over a serial link to a modem or radio module, which replies with results such as OK or ERROR. Firmware must handle delays, unsolicited messages and vendor-specific commands.
**Usage:** "Send AT+CSQ and check the signal quality before you try to open a connection."
**Related:** UART, SIM and eSIM (cellular module, AT commands), LTE Cat 1 (4G IoT module), timeout (peripheral timeout)
**Plain:** A simple typed order that tells a communication module what to do. It answers in plain text.
**Simple:** Ordering at a drive-through: you say a set phrase, wait, and hear "OK" or "sorry, can't do that".

### LTE Cat 1 (4G IoT module)
**Meaning:** A 4G device category with moderate speed, up to about 10 Mbit/s down and 5 Mbit/s up, used in trackers, terminals and alarms. It has better throughput and mobility than the lowest-power cellular IoT options but uses more energy.
**Usage:** "We need firmware updates and some audio, so NB-IoT is too slow, take Cat 1."
**Related:** SIM and eSIM (cellular module, AT commands), AT command, NB-IoT, LTE-M
**Plain:** A mobile network connection for devices that need more than a trickle of data but not phone-level speed. LTE is another name for 4G.
**Simple:** A small delivery van for data: bigger than a bike courier, far smaller than a truck.

### satellite IoT
**Meaning:** Connecting devices through satellites where there is no cellular or other network, typically for small, infrequent messages from ships, remote sites or trackers. It needs a suitable antenna with sky view and has higher cost and delay.
**Usage:** "The buoy sends one position a day over satellite, that's all the plan allows."
**Related:** LTE Cat 1 (4G IoT module), LoRaWAN gateway (The Things Network), latency (sensor-to-cloud delay), antenna (PCB antenna, external antenna)
**Plain:** Devices send short messages via satellites from places with no phone signal.
**Simple:** A postcard from a remote island: short, not cheap and not instant, but it gets out.

### MQTT broker (Mosquitto)
**Meaning:** The server at the center of an MQTT system that receives published messages and delivers them to clients subscribed to matching topics. Mosquitto is a lightweight open-source broker often run on a Raspberry Pi or server.
**Usage:** "The sensors publish to Mosquitto on the Pi and the dashboard subscribes there."
**Related:** MQTT topic (publish and subscribe), Node-RED, Zigbee2MQTT, TLS on microcontrollers (Mbed TLS)
**Plain:** The middleman that collects messages from devices and hands them to whoever asked for them. MQTT is a light messaging method for devices.
**Simple:** A newspaper distributor: writers drop off articles, and each subscriber gets the sections they signed up for.

### MQTT topic (publish and subscribe)
**Meaning:** A hierarchical name such as home/kitchen/temperature that labels MQTT messages. Devices publish to a topic and others subscribe, optionally with wildcards, so senders and receivers don't need to know each other. A retained message gives new subscribers the last value.
**Usage:** "Subscribe to home/+/temperature to get every room at once."
**Related:** MQTT broker (Mosquitto), Sparkplug B, IoT hub (AWS IoT Core, Azure IoT Hub)
**Plain:** A named channel: one device posts readings there, and anyone interested listens to that channel.
**Simple:** A labeled notice board per room: whoever cares about the kitchen checks the kitchen board.

### HTTP request from a device (REST client)
**Meaning:** A device sending data to or fetching it from a web service over HTTP, often as a POST with JSON. It is simple and widely supported, but each request carries more overhead than MQTT, and firmware must handle timeouts and error codes.
**Usage:** "The logger POSTs a batch every ten minutes instead of one request per reading."
**Related:** TLS on microcontrollers (Mbed TLS), MQTT topic (publish and subscribe), retry with backoff (device reconnect), JSON
**Plain:** The gadget talks to a website's service the same basic way a browser does, to hand over its readings.
**Simple:** Filling in and mailing a form each time you have news, and waiting for the stamped receipt.

### web server on a device
**Meaning:** A small HTTP server inside the firmware that serves pages or an API for status, control and settings to browsers on the network. It needs authentication and input checking, and should not be exposed directly to the internet.
**Usage:** "Add a settings page to the ESP32's web server so nobody has to reflash to change the name."
**Related:** WebSocket on a device, SPIFFS, mDNS on a device (.local name), access point mode (SoftAP)
**Plain:** The gadget hosts its own little web page that you open on your phone to control it.
**Simple:** A printer's settings page in your browser: the website lives inside the printer itself.

### WebSocket on a device
**Meaning:** A persistent two-way connection between a browser page and a device, opened from an HTTP request. Either side can send at any time, which suits live readings and immediate control, at the cost of memory per open client.
**Usage:** "Push the sensor values over a WebSocket, refreshing the page every second is silly."
**Related:** web server on a device, latency (sensor-to-cloud delay), TLS on microcontrollers (Mbed TLS)
**Plain:** A connection that stays open so the device and the web page can send each other updates instantly.
**Simple:** An open phone line instead of sending a new letter for every question.

### TLS on microcontrollers (Mbed TLS)
**Meaning:** Encrypting and authenticating connections from small devices with Transport Layer Security, often using the Mbed TLS library. Handshakes need noticeable RAM and time, and certificate checks require trusted root certificates and usually the correct date.
**Usage:** "The handshake fails with out of memory, free a buffer before opening the TLS connection."
**Related:** CA certificate on device (root certificate expiry), NTP time sync (SNTP), device certificate (X.509, mutual TLS), heap fragmentation (malloc failure)
**Plain:** The same protection as the padlock in a browser, squeezed into a tiny chip.
**Simple:** Carrying a proper safe on a bicycle: possible, but you have to plan the space for it.

### CA certificate on device (root certificate expiry)
**Meaning:** A stored certificate of a certificate authority that the device uses to verify servers. Roots expire or get replaced, so devices need a way to update their trust list or they suddenly stop connecting.
**Usage:** "Half the old units went offline overnight because the root certificate in the firmware expired."
**Related:** TLS on microcontrollers (Mbed TLS), over-the-air update, device certificate (X.509, mutual TLS), NTP time sync (SNTP)
**Plain:** The device's list of whom to trust. That trust has an end date and must be renewed in time.
**Simple:** A guard with last year's list of valid badges turns everyone away once the issuer changes its design.

### CoAP (Constrained Application Protocol)
**Meaning:** A compact request and response protocol modeled on HTTP methods and designed for small devices and lossy networks. It typically runs over UDP, supports observing a value and can be secured with DTLS.
**Usage:** "The Thread nodes report over CoAP, it's much lighter than HTTP."
**Related:** HTTP request from a device (REST client), 6LoWPAN (IPv6 for low-power radio), DTLS, MQTT broker (Mosquitto)
**Plain:** A slimmed-down web language for very small devices on weak networks.
**Simple:** A postcard with the same kind of request as a letter, without envelope and fancy letterhead.

### 6LoWPAN (IPv6 for low-power radio)
**Meaning:** An adaptation layer that compresses and fragments IPv6 packets so they fit into the small frames of low-power radios such as IEEE 802.15.4. A border router connects that network to ordinary IP networks. Thread builds on it.
**Usage:** "Each Thread node gets its own IPv6 address thanks to 6LoWPAN header compression."
**Related:** mesh network, CoAP (Constrained Application Protocol), IPv6, border router
**Plain:** A way to give tiny radio devices normal internet addresses despite their very small messages. IPv6 is the newer internet addressing system.
**Simple:** Folding a large map and sending it in small envelopes, to be unfolded on arrival.

### Zigbee2MQTT
**Meaning:** Open-source software that uses a Zigbee radio adapter to control Zigbee devices from many vendors and publish their data as MQTT messages, so no manufacturer hub is needed. Device support depends on the model.
**Usage:** "Check the supported devices list of Zigbee2MQTT before buying that plug."
**Related:** MQTT broker (Mosquitto), mesh network, Node-RED, 2.4 GHz band
**Plain:** A free translator between smart home gadgets on the Zigbee radio and your own home system.
**Simple:** One interpreter who understands gadgets from many brands, replacing a separate interpreter for each.

### Z-Wave
**Meaning:** A smart home radio standard that operates below 1 GHz, with region-specific frequencies, and builds a mesh among devices. It avoids the crowded 2.4 GHz band and uses certification to keep products interoperable.
**Usage:** "This Z-Wave lock bought abroad uses the wrong frequency for our controller."
**Related:** mesh network, sub-GHz radio (868 MHz, 915 MHz, 433 MHz), Zigbee2MQTT
**Plain:** A wireless language for home devices like locks, sensors and switches, on its own quieter radio frequencies.
**Simple:** A side street for smart home traffic while everyone else queues on the main road.

### IoT hub (AWS IoT Core, Azure IoT Hub)
**Meaning:** A managed cloud service that authenticates large numbers of devices, receives their messages, routes data to other services and sends commands back. It typically keeps a stored desired and reported state for each device.
**Usage:** "Set the new interval in the device's shadow, it picks it up next time it connects."
**Related:** device certificate (X.509, mutual TLS), MQTT topic (publish and subscribe), over-the-air update
**Plain:** An online switchboard from a cloud provider that keeps track of many devices and talks to them.
**Simple:** A school office that knows every pupil, collects their slips and passes messages on, even leaving notes for the absent.

### Blynk and ThingSpeak (IoT dashboards)
**Meaning:** Two ready-made services for showing and controlling device data. Blynk focuses on building phone and web control panels, and ThingSpeak on collecting readings into channels with charts and MATLAB analysis.
**Usage:** "For the demo, just send the values to ThingSpeak instead of writing our own backend."
**Related:** InfluxDB and Grafana (sensor dashboard), Node-RED, HTTP request from a device (REST client)
**Plain:** Online services that turn a gadget's numbers into graphs and buttons without building your own website.
**Simple:** A ready-made scoreboard: you only send the numbers, and it does the displaying.

### Node-RED
**Meaning:** An open-source visual programming tool where you wire nodes into flows that receive, transform and send data between devices, protocols and web services. It runs on Node.js, often on a Raspberry Pi.
**Usage:** "A small Node-RED flow reads Modbus and republishes the values to MQTT."
**Related:** MQTT broker (Mosquitto), InfluxDB and Grafana (sensor dashboard), Zigbee2MQTT, Modbus
**Plain:** A tool where you connect boxes on screen to say what should happen with device data.
**Simple:** Snapping together water pipes: data flows in one end, through filters and out to where you want it.

### InfluxDB and Grafana (sensor dashboard)
**Meaning:** A common pair for sensor data: InfluxDB, a time-series database, stores timestamped readings, and Grafana queries them to draw dashboards and trigger alerts.
**Usage:** "Write the readings to InfluxDB and set a Grafana alert if the freezer gets too warm."
**Related:** MQTT broker (Mosquitto), Node-RED, Blynk and ThingSpeak (IoT dashboards), time-series database
**Plain:** One program keeps all the measurements with their times, the other turns them into charts.
**Simple:** A logbook that records the greenhouse temperature every minute, and an artist who draws it as a curve.

### latency (sensor-to-cloud delay)
**Meaning:** The time from a physical measurement until it is visible or acted on elsewhere. Sampling interval, sleep and reconnect time, radio retries, gateways and cloud processing all add to it, often far more than the network itself.
**Usage:** "The alarm shows up 30 seconds late because the sensor only wakes twice a minute."
**Related:** deep sleep with Wi-Fi (wake, send, sleep), offline operation (local control), BLE connection interval, edge AI (on-device inference)
**Plain:** How long it takes between something happening and you seeing it on your screen.
**Simple:** A smoke detector that only reports once an hour could tell you about the fire far too late.

### offline operation (local control)
**Meaning:** Designing a device to keep its core functions when the internet or cloud is unavailable, with logic and controls running locally and data buffered for later upload. Safety and basic use should not depend on a server.
**Usage:** "The thermostat must keep its schedule without the cloud, sync is just a bonus."
**Related:** non-volatile storage (NVS, Preferences), ring buffer, MQTT broker (Mosquitto), latency (sensor-to-cloud delay)
**Plain:** The gadget still does its job when the internet is down.
**Simple:** A smart lamp that still works from its wall switch when your router is rebooting.

### mDNS on a device (.local name)
**Meaning:** Multicast DNS lets a device answer for a name ending in .local on the local network, so no DNS server or fixed IP address is needed. It can also announce services, and it does not normally cross routers.
**Usage:** "Open sensor.local in the browser instead of hunting for its IP address."
**Related:** web server on a device, Wi-Fi on microcontrollers (station mode), DNS
**Plain:** The board can be found on your home network by a name instead of a number.
**Simple:** Calling "Is Sam here?" in a room, and Sam answers, with no receptionist keeping a list.

### NTP time sync (SNTP)
**Meaning:** Getting the current time from a server with the Network Time Protocol, usually the simpler SNTP on microcontrollers. Devices without a battery-backed clock need it after start for timestamps and certificate checks.
**Usage:** "Wait for SNTP before connecting, the certificate looks invalid while the clock says 1970."
**Related:** RTC, TLS on microcontrollers (Mbed TLS), CA certificate on device (root certificate expiry)
**Plain:** The device asks the internet what time it is, because it forgets when it loses power.
**Simple:** After a power cut, you set the blinking oven clock by looking at your phone.

### deep sleep with Wi-Fi (wake, send, sleep)
**Meaning:** A battery pattern in which the chip sleeps almost all the time, wakes on a timer or event, connects, sends a reading and sleeps again. Connecting usually dominates the energy use, so shortening the awake time matters most.
**Usage:** "Reuse the saved channel and IP address to cut the wake time from three seconds to under one."
**Related:** deep sleep, Wi-Fi on microcontrollers (station mode), CPU clock speed vs power use, retry with backoff (device reconnect)
**Plain:** The gadget naps to save its battery and only wakes briefly to report.
**Simple:** A gauge reader who visits once an hour, jots down the number, sends it and goes back to bed.

### infrared remote (IR receiver, NEC protocol)
**Meaning:** Control with invisible light: the remote flashes an infrared LED in coded pulses on a carrier, and a receiver module removes the carrier so the microcontroller can decode timing. NEC is a widely used format, and line of sight or a reflection is needed.
**Usage:** "Print the decoded NEC codes for each button and map them in a table."
**Related:** external interrupt (EXTI, attachInterrupt), PWM, 433 MHz remote module (RF link kit)
**Plain:** The technique of a TV remote: blinks of light you can't see that spell out which button was pressed.
**Simple:** Signaling with a flashlight in an agreed blink code, using light the eye can't pick up.

### 433 MHz remote module (RF link kit)
**Meaning:** A cheap transmitter and receiver pair for sending simple on-off keyed codes at 433 MHz. The basic modules are one-way, with no acknowledgement or security, so they suit non-critical switches, not locks or anything safety related.
**Usage:** "The wall plugs use a fixed code on 433 MHz, so don't use them for the garage door."
**Related:** sub-GHz radio (868 MHz, 915 MHz, 433 MHz), replay attack (message counter), nRF24L01
**Plain:** A very simple wireless kit where one side shouts a code and the other listens. RF means radio frequency.
**Simple:** Blowing a whistle pattern: the listener reacts, but you never learn whether it was heard, and others can copy it.

### nRF24L01
**Meaning:** An inexpensive 2.4 GHz transceiver from Nordic Semiconductor, controlled over SPI, that sends small packets with optional automatic acknowledgement and retries. It is popular for links between hobby boards and is neither Wi-Fi nor standard Bluetooth.
**Usage:** "Add a capacitor right at the nRF24L01 supply pins, that fixes most of the random dropouts."
**Related:** SPI, 2.4 GHz band, packet loss (wireless packet loss), 433 MHz remote module (RF link kit)
**Plain:** A small, cheap radio part that lets two homemade devices send each other data.
**Simple:** A pair of toy walkie-talkies for circuit boards: they understand each other, not your phone.

### RFID reader (RC522)
**Meaning:** Hardware that powers and reads nearby radio tags. The RC522 module, built around the MFRC522 chip, works at 13.56 MHz with cards such as MIFARE over SPI. A tag's ID alone is easy to copy, so it is weak access control.
**Usage:** "The RC522 only checks the card UID, fine for the demo, not for a real door."
**Related:** SPI, NFC, replay attack (message counter)
**Plain:** A reader for tap cards and key fobs. RFID means identification by radio.
**Simple:** Tapping your key fob on a panel: the reader lends it a bit of power, and it answers with its number.

### indoor positioning (BLE angle of arrival)
**Meaning:** Estimating where tags are inside a building from radio measurements. With Bluetooth direction finding, a receiver with an antenna array measures the angle a signal arrives from, and several receivers combine angles into a position. Reflections limit accuracy.
**Usage:** "RSSI alone was off by meters, so the warehouse trial uses angle of arrival anchors."
**Related:** RSSI (signal strength), BLE advertising (beacon), antenna (PCB antenna, external antenna)
**Plain:** Finding things indoors, where satellite positioning works poorly, by measuring which direction their radio signal comes from.
**Simple:** Two people in different corners each point toward a ringing phone, and it lies where their arms cross.
