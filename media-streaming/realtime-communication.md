# Realtime Communication

### WebRTC (Web Real-Time Communication)
**Meaning:** An open browser and app framework for peer-to-peer audio, video and data with built-in NAT traversal, codecs and encryption. Also used for ultra-low-latency streaming.
**Usage:** "WebRTC made in-browser video calls possible without plugins."
**Related:** ICE, SFU, RTCPeerConnection

### RTCPeerConnection
**Meaning:** The WebRTC API object managing signalling state, media negotiation, transport and sources for one peer connection.
**Usage:** "One RTCPeerConnection per remote peer keeps renegotiation sane."
**Related:** WebRTC, SDP, signalling

### signalling (WebRTC signalling)
**Meaning:** The out-of-band exchange of SDP offers/answers and ICE candidates before media can flow; WebRTC leaves it to the app.
**Usage:** "Signalling is custom, but media transport is standard."
**Related:** SDP, ICE candidate, offer/answer

### offer/answer model
**Meaning:** SDP negotiation where one side offers capabilities and the other answers with a compatible subset.
**Usage:** "Glare happens when both sides offer at once in the offer/answer model."
**Related:** SDP, perfect negotiation

### perfect negotiation
**Meaning:** A pattern resolving offer collisions by designating one polite peer that rolls back its offer.
**Usage:** "Perfect negotiation ended our simultaneous-offer crashes for good."
**Related:** offer/answer model, glare

### glare (signalling glare)
**Meaning:** The collision when both peers send offers simultaneously, invalidating both negotiation rounds.
**Usage:** "Glare burned an afternoon until we added polite-peer logic."
**Related:** perfect negotiation, offer/answer

### ICE (Interactive Connectivity Establishment)
**Meaning:** The framework gathering candidate addresses and checking reachability so peers can connect through NATs and firewalls.
**Usage:** "ICE is why two laptops behind different routers can still talk."
**Related:** STUN, TURN, candidate pair

### ICE candidate
**Meaning:** A reachable address-transport pair a peer proposes during connectivity checks, typed host, srflx, relay or prflx.
**Usage:** "No relay candidates means that user is behind a symmetric NAT."
**Related:** ICE, STUN, TURN

### host candidate
**Meaning:** A local interface address candidate, reachable only on the same LAN.
**Usage:** "Host candidates fail immediately across the internet, as expected."
**Related:** ICE candidate, srflx candidate

### server-reflexive candidate (srflx)
**Meaning:** A NAT-mapped public address discovered via STUN, usable when the NAT binding allows inbound media.
**Usage:** "Srflx candidates fixed most of our home-user connections."
**Related:** STUN, ICE candidate

### relay candidate (TURN)
**Meaning:** An address on a TURN server that relays media when direct paths are impossible.
**Usage:** "Relay candidates cost bandwidth but save the symmetric-NAT users."
**Related:** TURN, ICE candidate

### candidate pair (ICE nominated pair)
**Meaning:** A checked host/srflx/relay combination nominated to carry actual media for a stream.
**Usage:** "The nominated pair should stay stable; flapping pairs cause freezes."
**Related:** ICE, connectivity checks

### STUN (Session Traversal Utilities for NAT)
**Meaning:** A protocol by which a client discovers its public mapped address via a STUN server.
**Usage:** "STUN is cheap; TURN is the expensive fallback."
**Related:** ICE, TURN, srflx candidate

### TURN (Traversal Using Relays around NAT)
**Meaning:** A relay protocol forwarding media through a server when peer-to-peer paths fail.
**Usage:** "TURN capacity planning is a real budget line at scale."
**Related:** relay candidate, ICE, coturn concepts

### TURN server capacity / TURN cost
**Meaning:** Relay bandwidth and allocation limits that dominate WebRTC infrastructure cost for hard NATs.
**Usage:** "Only ~8% of calls need TURN, but they use most of the bandwidth."
**Related:** TURN, relay candidate

### NAT traversal
**Meaning:** The collection of ICE/STUN/TURN techniques letting peers connect despite address translators and firewalls.
**Usage:** "NAT traversal success rate is the first WebRTC health metric."
**Related:** ICE, STUN, TURN

### symmetric NAT
**Meaning:** The strictest NAT type where each destination gets a unique mapping, usually forcing TURN relay.
**Usage:** "Symmetric NAT behind carrier-grade NAT means TURN or nothing."
**Related:** NAT traversal, TURN

### mDNS candidates (privacy)
**Meaning:** Local candidates hidden behind .local mDNS names so browsers do not leak LAN addresses.
**Usage:** "mDNS candidates protect home-network privacy in modern browsers."
**Related:** ICE candidate, privacy

### ICE consent / consent freshness
**Meaning:** Periodic STUN consent checks proving the remote peer is still present and authorised.
**Usage:** "Consent freshness failure tears down zombie calls cleanly."
**Related:** ICE, STUN binding request

### DTLS handshake (media security)
**Meaning:** The TLS handshake over UDP establishing keys for SRTP media protection in WebRTC.
**Usage:** "The DTLS handshake is part of every WebRTC join timeline."
**Related:** SRTP, DTLS-SRTP, fingerprint

### DTLS-SRTP
**Meaning:** SRTP keys derived from the DTLS handshake, the standard WebRTC media encryption binding.
**Usage:** "DTLS-SRTP gives us encrypted media with certificate fingerprints."
**Related:** SRTP, fingerprint verification

### certificate fingerprint (SDP fingerprint)
**Meaning:** A hash in SDP identifying the DTLS certificate so signalling tampering is detectable.
**Usage:** "Verify the fingerprint or a MITM could substitute its own keys."
**Related:** DTLS, SDP

### SFU (selective forwarding unit)
**Meaning:** A media server that forwards received RTP streams to participants without decoding or mixing.
**Usage:** "An SFU scales to dozens of speakers because it never transcodes."
**Related:** MCU, forwarding, RTP

### MCU (multipoint control unit)
**Meaning:** A media server that decodes all streams, composites views, and re-encodes per participant.
**Usage:** "MCU mixing suits recorded panel shows, not interactive calls."
**Related:** SFU, transcoding, compositing

### simulcast
**Meaning:** Sending the same video at several resolutions/bitrates simultaneously so the SFU forwards the best fitting layer.
**Usage:** "Simulcast from the publisher saves the SFU from transcoding."
**Related:** SVC, layer, RID

### scalability layers / SVC (scalable video coding)
**Meaning:** Encoding one stream with spatial, temporal and quality layers decoders can drop or select granularly.
**Usage:** "SVC layers adapt gracefully where simulcast wastes uplink."
**Related:** simulcast, VP9/AV1 SVC

### spatial layer
**Meaning:** A resolution tier within a scalable stream, e.g. 180p, 360p, 720p sub-streams of one encode.
**Usage:** "Each spatial layer is an independently useful picture size."
**Related:** SVC, temporal layer, simulcast

### temporal layer
**Meaning:** A frame-rate tier within a scalable stream, treasured for shedding frames before dropping resolution.
**Usage:** "Dropping the top temporal layer halves fps without blur."
**Related:** SVC, hierarchical B-frames

### quality layer (SNR scalability)
**Meaning:** A refinement tier improving fidelity of the same spatial-temporal picture with extra bits.
**Usage:** "Quality layers tune sharpness without changing dimensions."
**Related:** SVC, spatial layer

### RID (restriction identifier)
**Meaning:** WebRTC header identifying which simulcast/SVC layer a packet belongs to for SFU routing.
**Usage:** "The SFU routes by RID, not by parsing the video bitstream."
**Related:** simulcast, SVC, RTP header extension

### RTP header extension (mid, rid, abs-send-time)
**Meaning:** Per-packet metadata (stream ID, layer ID, send time) enabling SFU forwarding and congestion estimation.
**Usage:** "Abs-send-time lets the receiver estimate bottleneck bandwidth."
**Related:** RID, TWCC, SFU

### TWCC (transport-wide congestion control)
**Meaning:** A feedback mechanism where receivers report per-packet arrival times so senders and pacers adapt bitrate precisely.
**Usage:** "TWCC feedback is what makes loss-based guessing unnecessary."
**Related:** GCC, congestion control

### GCC (Google congestion control)
**Meaning:** The delay-and-loss hybrid congestion controller estimating bandwidth for WebRTC senders.
**Usage:** "GCC probes upward gently; aggressive probing steals the user's uplink."
**Related:** TWCC, congestion control, pacing

### congestion control (RTP)
**Meaning:** Sender algorithms probing available bandwidth and adapting encoder bitrate and frame rate.
**Usage:** "Good congestion control backs off before queues build up."
**Related:** GCC, TWCC, bandwidth estimation

### bandwidth estimation
**Meaning:** Estimating the bottleneck throughput a receiver can sustain, from loss, delay or TWCC feedback.
**Usage:** "Bandwidth estimation drives every adaptive decision in the call."
**Related:** congestion control, ABR heuristics

### pacing (packet pacing)
**Meaning:** Spreading RTP packets evenly in time instead of bursting, smoothing queues and jitter.
**Usage:** "Pacing fixed our self-inflicted bursty loss on keyframes."
**Related:** congestion control, burst

### jitter buffer
**Meaning:** A small buffer delaying playout slightly to absorb arrival-time variation and prevent choppiness.
**Usage:** "The jitter buffer trades a little delay for smooth audio."
**Related:** jitter, playout delay, packet loss concealment

### jitter (network jitter)
**Meaning:** Variation in packet inter-arrival time versus the sender's steady cadence.
**Usage:** "Jitter over 30 ms starts eating the jitter buffer alive."
**Related:** jitter buffer, PLC

### playout delay (target delay)
**Meaning:** The configured buffer depth the jitter buffer aims for, balancing smoothness against interactivity.
**Usage:** "A 100 ms playout delay feels instant; 400 ms feels like a satellite."
**Related:** jitter buffer, latency

### packet loss concealment (PLC)
**Meaning:** Audio synthesising plausible sound for lost packets so gaps are less jarring than silence.
**Usage:** "PLC hides single-packet losses almost completely on voice."
**Related:** Opus PLC, FEC, jitter buffer

### FEC (forward error correction)
**Meaning:** Redundant data sent proactively (repair packets or in-band redundancy) to recover losses without retransmit.
**Usage:** "Opus in-band FEC rescues voice without the round-trip wait."
**Related:** PLC, retransmission, RTX

### RTX (retransmission)
**Meaning:** RTP retransmission of lost packets when round-trip time allows a useful late recovery.
**Usage:** "RTX works for video on low-RTT paths; for voice, FEC wins."
**Related:** FEC, NACK

### NACK (negative acknowledgment)
**Meaning:** Receiver feedback listing missing sequence numbers so the sender can retransmit or send a keyframe.
**Usage:** "A NACK storm means the path drops more than retransmits can heal."
**Related:** RTX, PLI, FIR

### PLI (picture loss indication)
**Meaning:** RTCP feedback asking the encoder for a new keyframe after unrecoverable loss.
**Usage:** "PLI storms freeze the call; rate-limit them."
**Related:** FIR, keyframe, NACK

### FIR (full intra request)
**Meaning:** Explicit RTCP request for an intra-coded (key) frame, successor to PLI.
**Usage:** "FIR is the polite way to say send me a fresh keyframe."
**Related:** PLI, keyframe

### keyframe request (loss recovery)
**Meaning:** Signalling the sender to emit an intra frame so decoding can fully resync.
**Usage:** "Every long freeze ends with a keyframe request being honoured."
**Related:** PLI, FIR, I-frame

### decoder resynchronisation after loss
**Meaning:** Recovery process where reference damage from loss is healed by fresh intra data or refresh.
**Usage:** "Resync latency is why intra-refresh matters on lossy links."
**Related:** intra refresh, error resilience

### RTCP feedback (NACK/PLI/TWCC suite)
**Meaning:** The family of receiver reports (loss, keyframe requests, transport feedback) steering the sender.
**Usage:** "RTCP feedback volume is a health signal in itself."
**Related:** RTCP, NACK, TWCC

### Sender Reports / Receiver Reports (RTCP SR/RR)
**Meaning:** RTCP packets carrying packet counts, loss fractions, jitter and timestamp mappings for synchronisation.
**Usage:** "SR/RR timestamp mapping is how lip sync survives separate streams."
**Related:** RTCP, synchronisation

### audio/video synchronisation (lip sync in WebRTC)
**Meaning:** Aligning separate audio and video streams via RTP timestamps and RTCP sender reports.
**Usage:** "Lip sync in WebRTC lives or dies on SR timestamp mapping."
**Related:** RTCP SR, jitter buffer

### echo cancellation (AEC)
**Meaning:** Removing speaker echo from the microphone signal so remote talkers are not heard doubled.
**Usage:** "Echo cancellation is the WebRTC feature users notice by its absence."
**Related:** noise suppression, audio processing

### noise suppression (NS)
**Meaning:** Suppressing stationary background noise (fans, keyboards) from transmitted audio.
**Usage:** "Noise suppression saves calls in open-plan offices."
**Related:** AEC, RNNoise-class suppressors

### automatic gain control (AGC)
**Meaning:** Normalising microphone level so quiet and loud talkers arrive at similar loudness.
**Usage:** "AGC keeps headset users and laptop-mic users at one level."
**Related:** audio processing, loudness

### audio level / voice activity detection (VAD)
**Meaning:** Measuring instantaneous level and detecting speech to drive PLC, DTX and active-speaker switching.
**Usage:** "VAD powers active-speaker layouts in group calls."
**Related:** DTX, active speaker

### DTX (discontinuous transmission)
**Meaning:** Sending silence frames rarely or not at all during pauses to save bandwidth.
**Usage:** "DTX makes Opus calls nearly free while nobody speaks."
**Related:** VAD, comfort noise

### comfort noise
**Meaning:** Generated low-level noise filling DTX silence so lines do not sound dead.
**Usage:** "Comfort noise keeps muted-but-open calls feeling natural."
**Related:** DTX, PLC

### video freezing / frame freeze concealment
**Meaning:** Holding the last good frame during loss, or freezing intentionally to save bitrate on static scenes.
**Usage:** "Freeze concealment hides brief loss better than macroblocking mush."
**Related:** PLC, keyframe request

### screenshare optimisations
**Meaning:** Codec and scaling choices favouring sharp text: palette modes, higher chroma fidelity, lower frame rates.
**Usage:** "Screenshare needs 4:4:4 grace, not cinematic noise handling."
**Related:** screen content coding, simulcast

### data channel (WebRTC SCTP data channel)
**Meaning:** A reliable or partially reliable SCTP channel over DTLS for arbitrary application data.
**Usage:** "Data channels carry chat, game state and file chunks inside WebRTC."
**Related:** SCTP, DTLS

### SCTP (stream control transmission protocol, in WebRTC)
**Meaning:** The transport under WebRTC data channels providing message framing and reliability options.
**Usage:** "SCTP gives data channels their ordered/reliable flavours."
**Related:** data channel, WebRTC

### partial reliability (data channel)
**Meaning:** Data-channel modes (ordered/unordered, reliable or time/attempt bounded) trading delivery guarantees for latency.
**Usage:** "Unordered partial reliability is perfect for game positions."
**Related:** data channel, SCTP

### peer connection lifecycle
**Meaning:** States from new/connecting/connected through disconnected/failed/closed for an RTCPeerConnection.
**Usage:** "Disconnected is recoverable; failed means rebuild the peer connection."
**Related:** ICE connection state, restart

### ICE restart
**Meaning:** Renegotiating fresh ICE candidates when connectivity dies, e.g. after a network switch.
**Usage:** "Wi-Fi to mobile handover calls for an ICE restart, not a reconnect."
**Related:** ICE, mobility

### renegotiation
**Meaning:** Updating an established peer connection's SDP to add/remove tracks or change codecs.
**Usage:** "Renegotiation glare is usually the bug, not the codecs."
**Related:** offer/answer model, perfect negotiation

### track (MediaStreamTrack)
**Meaning:** A single audio or video source/sink unit in WebRTC, added to or removed from senders/receivers.
**Usage:** "A track is the unit the SFU forwards; a stream is just a bundle."
**Related:** sender, receiver, transceiver

### transceiver
**Meaning:** The unified send/receive object for a media kind in WebRTC, direction-configurable.
**Usage:** "Transceivers made direction changes (sendonly/recvonly) clean."
**Related:** track, sender, receiver

### sender / receiver (RTCRtpSender/Receiver)
**Meaning:** Objects representing outbound parameters/encodings and inbound streams for a transceiver.
**Usage:** "Set sender encoding parameters for simulcast scales per layer."
**Related:** transceiver, simulcast

### getUserMedia
**Meaning:** The browser API acquiring camera/microphone tracks with constraints and permission prompts.
**Usage:** "getUserMedia constraints are wishes the browser negotiates."
**Related:** MediaStreamTrack, constraints

### constraints (capture constraints)
**Meaning:** Ideal/exact requirements for resolution, frame rate and devices passed to capture APIs.
**Usage:** "Exact constraints reject; ideal constraints negotiate."
**Related:** getUserMedia, media track

### device enumeration (media devices)
**Meaning:** Listing cameras/microphones/speakers with labels revealed after permission.
**Usage:** "Labels stay empty until permission, by design."
**Related:** getUserMedia, devicechange

### devicechange event
**Meaning:** Notification that audio/video devices appeared or vanished, e.g. headset unplugged.
**Usage:** "Handle devicechange or unplugged headsets leave silent calls."
**Related:** device enumeration, MediaDevices

### stats API (getStats)
**Meaning:** WebRTC telemetry exposing per-track/pair/candidate metrics: loss, jitter, RTT, bytes, frames.
**Usage:** "getStats is where every WebRTC diagnosis starts."
**Related:** telemetry, QoE metrics

### RTT (round-trip time, WebRTC)
**Meaning:** Estimated network round-trip delay from candidate-pair stats, key to retransmit usefulness.
**Usage:** "RTT over 300 ms makes RTX pointless for voice."
**Related:** congestion control, jitter

### MOS (mean opinion score, call quality)
**Meaning:** A 1-5 subjective-ish quality score estimated from loss/jitter/delay models for calls.
**Usage:** "MOS below 3.5 is where users start complaining audibly."
**Related:** QoE, getStats

### call quality dashboard metrics
**Meaning:** Aggregated join success, MOS, freeze rate and failure reasons used to operate RTC fleets.
**Usage:** "Join success rate is the call quality dashboard's headline."
**Related:** getStats, MOS

### TURN authentication (long-term credentials)
**Meaning:** TURN allocations authorised by username/nonce/HMAC credentials, often short-lived per session.
**Usage:** "Ephemeral TURN credentials stop relay abuse cold."
**Related:** TURN, ICE

### coturn-style TURN deployment
**Meaning:** Operating a TURN server (e.g. the coturn implementation class) with auth, quotas and TLS.
**Usage:** "Slow TURN disks are not a thing; slow TURN bandwidth bills are."
**Related:** TURN, relay candidate

### SFU cascading / multi-hop forwarding
**Meaning:** Chaining SFUs across regions so publishers upload once and viewers pull from nearby edges.
**Usage:** "Cascaded SFUs keep intercontinental calls local at the edges."
**Related:** SFU, geo routing

### geo-routing for RTC (region selection)
**Meaning:** Steering clients to the nearest healthy media region to minimise RTT.
**Usage:** "Geo-routing cut our median RTT in half overnight."
**Related:** SFU, latency

### publisher / subscriber roles (RTC streaming)
**Meaning:** The sending endpoint versus receiving endpoints in one-to-many WebRTC streaming.
**Usage:** "One publisher, thousands of subscribers, one SFU cascade."
**Related:** SFU, WHIP, WHEP

### simulcast vs SVC trade-offs
**Meaning:** Simulcast spends uplink on separate encodes; SVC spends less but needs capable encoders/decoders.
**Usage:** "Simulcast vs SVC is uplink cost versus ecosystem maturity."
**Related:** simulcast, SVC

### layer selection at SFU (forwarding policy)
**Meaning:** Choosing spatial/temporal layer per subscriber from bandwidth, screen size and CPU budgets.
**Usage:** "Layer selection keeps thumbnails cheap and the speaker sharp."
**Related:** simulcast, SVC, ABR

### bandwidth-based layer switching
**Meaning:** SFU/player logic stepping layers up/down as estimated throughput changes.
**Usage:** "Bandwidth-based switching must dampen, or tiles strobe seizes."
**Related:** layer selection, congestion control

### playout / render scheduling (receiver)
**Meaning:** Receiver timing of frame presentation under jitter-buffer and decode constraints.
**Usage:** "Render scheduling bugs look like network freezes."
**Related:** jitter buffer, decoder

### offer munging
**Meaning:** Hand-editing SDP offers/answers to force codec or candidate choices.
**Usage:** "Offer munging works but breaks the moment browsers update parsers."
**Related:** SDP, offer/answer model

### codec negotiation (WebRTC)
**Meaning:** Selecting mutually supported codecs (VP8/VP9/AV1/H.264, Opus/PCMU) via SDP.
**Usage:** "Codec negotiation silently falls back to VP8 on old Safari."
**Related:** SDP, simulcast

### H.264 in WebRTC (browser variance)
**Meaning:** H.264 support in WebRTC varies by platform licence/patent handling and must be negotiated explicitly.
**Usage:** "H.264 in WebRTC is fine on some browsers and absent on others; negotiate."
**Related:** codec negotiation, VP8

### AV1 in WebRTC
**Meaning:** AV1 real-time encode/decode emerging for efficiency, with uneven hardware support.
**Usage:** "AV1 WebRTC shines where hardware decode exists, struggles elsewhere."
**Related:** AV1, simulcast, SVC

### hardware encode for WebRTC publishers
**Meaning:** GPU/SoC encoders letting laptops and phones publish simulcast layers affordably.
**Usage:** "Hardware encode for WebRTC publishers only works with thermal headroom."
**Related:** hardware encoding, simulcast

### thermal throttling (mobile RTC)
**Meaning:** SoC clock reduction under sustained encode load causing frame drops mid-call.
**Usage:** "Thermal throttling at minute twenty is a classic mobile call killer."
**Related:** hardware decode, encoder preset

### recording WebRTC (SFU recording)
**Meaning:** Capturing forwarded or composited streams server-side for later playback.
**Usage:** "SFU recording stores layers separately; players rebuild the view."
**Related:** SFU, compositing, MCU

### compositing (MCU-style layout)
**Meaning:** Decoding streams and rendering a tiled layout into one outgoing video.
**Usage:** "Compositing costs CPU per viewer; SFUs avoid it entirely."
**Related:** MCU, transcoding

### server-side transcoding for RTC gateways
**Meaning:** Transcoding between WebRTC and other protocols (RTMP/HLS) at gateways.
**Usage:** "RTC gateways transcode WebRTC outliers into the HLS ladder."
**Related:** transcoding, gateway

### WebRTC-to-HLS gateway
**Meaning:** A bridge publishing interactive sessions out as adaptive HLS for mass viewing.
**Usage:** "The WebRTC-to-HLS gateway lets a webinar scale to broadcast size."
**Related:** SFU, transcoding, HLS

### latency in interactive vs broadcast WebRTC
**Meaning:** Interactive calls budget <150-300 ms one-way; broadcast WebRTC tolerates seconds for scale economics.
**Usage:** "Latency targets split WebRTC products into two different architectures."
**Related:** SFU, broadcasting

### one-way delay (mouth-to-ear)
**Meaning:** Total audio delay from speaker mouth to listener ear including buffers and codecs.
**Usage:** "Mouth-to-ear over 400 ms makes conversation overlap badly."
**Related:** playout delay, jitter buffer
