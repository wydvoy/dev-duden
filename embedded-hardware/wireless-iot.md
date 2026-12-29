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
