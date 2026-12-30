# Realtime Communication

### WebRTC (Web Real-Time Communication)
**Meaning:** An open browser and app framework for peer-to-peer audio, video and data with built-in NAT traversal, codecs and encryption. Also used for ultra-low-latency streaming.
**Usage:** "WebRTC made in-browser video calls possible without plugins."
**Related:** ICE, SFU, RTCPeerConnection
**Plain:** An open set of tools built into browsers and apps for sending audio, video and data directly between devices. It handles getting past home routers, compressing media and encrypting it, and also powers very-low-delay streaming.
**Simple:** You click a link and a video call opens right in the browser, with no extra program to install.

### RTCPeerConnection
**Meaning:** The WebRTC API object managing signalling state, media negotiation, transport and sources for one peer connection.
**Usage:** "One RTCPeerConnection per remote peer keeps renegotiation sane."
**Related:** WebRTC, SDP, signalling
**Plain:** The main object a web page creates to manage one connection to another participant. It tracks setup messages, agrees on media formats, and carries the audio and video.
**Simple:** In a group video call, the page keeps one separate line open to each other person, each with its own settings.

### signalling (WebRTC signalling)
**Meaning:** The out-of-band exchange of SDP offers/answers and ICE candidates before media can flow; WebRTC leaves it to the app.
**Usage:** "Signalling is custom, but media transport is standard."
**Related:** SDP, ICE candidate, offer/answer
**Plain:** Before audio or video can flow, the two sides swap descriptions of what they support and their possible network addresses through a separate channel. WebRTC leaves building that exchange to the app.
**Simple:** Before two friends meet at a café, they text each other which café and which table. The texting happens apart from the meeting.

### offer/answer model
**Meaning:** SDP negotiation where one side offers capabilities and the other answers with a compatible subset.
**Usage:** "Glare happens when both sides offer at once in the offer/answer model."
**Related:** SDP, perfect negotiation
**Plain:** One side sends a list of the formats and options it can handle. The other replies with the part of that list it also supports, and both use that agreed set.
**Simple:** You text: 'I can do pizza, sushi or tacos.' Your friend replies: 'Sushi or tacos work.' Now you both know the options.

### perfect negotiation
**Meaning:** A pattern resolving offer collisions by designating one polite peer that rolls back its offer.
**Usage:** "Perfect negotiation ended our simultaneous-offer crashes for good."
**Related:** offer/answer model, glare
**Plain:** A way to handle both sides starting setup at the same time. One side is chosen in advance as the polite one; it drops its own proposal and accepts the other's.
**Simple:** Two people reach a narrow door together. They agreed earlier that one always steps back, so nobody gets stuck.

### glare (signalling glare)
**Meaning:** The collision when both peers send offers simultaneously, invalidating both negotiation rounds.
**Usage:** "Glare burned an afternoon until we added polite-peer logic."
**Related:** perfect negotiation, offer/answer
**Plain:** Both peers send a setup proposal at the exact same moment. Each expects an answer to its own, so the two proposals clash and both setup attempts fail.
**Simple:** Two friends call each other at the same instant, and both just hear a busy tone.

### ICE (Interactive Connectivity Establishment)
**Meaning:** The framework gathering candidate addresses and checking reachability so peers can connect through NATs and firewalls.
**Usage:** "ICE is why two laptops behind different routers can still talk."
**Related:** STUN, TURN, candidate pair
**Plain:** A method that collects possible network addresses for each device and tests which ones can actually reach each other. It lets devices connect even when routers and firewalls are in the way.
**Simple:** Two friends try every door of a big building, front, side and back, until they find one where they can meet.

### ICE candidate
**Meaning:** A reachable address-transport pair a peer proposes during connectivity checks, typed host, srflx, relay or prflx.
**Usage:** "No relay candidates means that user is behind a symmetric NAT."
**Related:** ICE, STUN, TURN
**Plain:** One possible address and connection type a device suggests for reaching it. Types include its local address, its public address seen from outside, or a relay server's address.
**Simple:** Inviting a friend, you list: 'my flat, the lobby downstairs, or the café across town.' Each is one place they could find you.

### host candidate
**Meaning:** A local interface address candidate, reachable only on the same LAN.
**Usage:** "Host candidates fail immediately across the internet, as expected."
**Related:** ICE candidate, srflx candidate
**Plain:** A candidate using the device's own local network address. It only works when the other device is on the same home or office network.
**Simple:** Telling a friend 'room 12' works if they're in your building, but means nothing to someone across town.

### server-reflexive candidate (srflx)
**Meaning:** A NAT-mapped public address discovered via STUN, usable when the NAT binding allows inbound media.
**Usage:** "Srflx candidates fixed most of our home-user connections."
**Related:** STUN, ICE candidate
**Plain:** The public address a router gives a device, found by asking a helper server what address it sees. It works if the router lets incoming media through that address.
**Simple:** You ask a friend outside what your building's street address looks like, then give that address to visitors.

### relay candidate (TURN)
**Meaning:** An address on a TURN server that relays media when direct paths are impossible.
**Usage:** "Relay candidates cost bandwidth but save the symmetric-NAT users."
**Related:** TURN, ICE candidate
**Plain:** An address on a relay server that passes media between the devices. It is used when the devices can't reach each other directly.
**Simple:** Two friends can't visit each other's homes, so both drop letters at a post office that forwards them.

### candidate pair (ICE nominated pair)
**Meaning:** A checked host/srflx/relay combination nominated to carry actual media for a stream.
**Usage:** "The nominated pair should stay stable; flapping pairs cause freezes."
**Related:** ICE, connectivity checks
**Plain:** Addresses from both sides are paired up and tested. The working pair that gets picked carries the actual audio or video for that stream.
**Simple:** After testing many routes between two houses, the friends pick one road and use it for every trip.

### STUN (Session Traversal Utilities for NAT)
**Meaning:** A protocol by which a client discovers its public mapped address via a STUN server.
**Usage:** "STUN is cheap; TURN is the expensive fallback."
**Related:** ICE, TURN, srflx candidate
**Plain:** A simple way for a device to learn its public address. It sends a message to a helper server, which replies with the address the message appeared to come from.
**Simple:** You mail a postcard to a friend asking, 'What return address do you see?' They write back with it.

### TURN (Traversal Using Relays around NAT)
**Meaning:** A relay protocol forwarding media through a server when peer-to-peer paths fail.
**Usage:** "TURN capacity planning is a real budget line at scale."
**Related:** relay candidate, ICE, coturn concepts
**Plain:** A method for sending media through a relay server when a direct connection between the devices fails. Both sides send to the server, which forwards everything on.
**Simple:** Two kids can't throw a ball over a tall fence, so each hands it to a neighbor who passes it across.

### TURN server capacity / TURN cost
**Meaning:** Relay bandwidth and allocation limits that dominate WebRTC infrastructure cost for hard NATs.
**Usage:** "Only ~8% of calls need TURN, but they use most of the bandwidth."
**Related:** TURN, relay candidate
**Plain:** Relay servers must forward every bit of audio and video for calls that can't connect directly. That traffic, and how many calls each server can hold, makes up most of the running cost.
**Simple:** Most friends talk directly for free, but a few need a paid courier for every message, and those couriers make up the biggest bill.

### NAT traversal
**Meaning:** The collection of ICE/STUN/TURN techniques letting peers connect despite address translators and firewalls.
**Usage:** "NAT traversal success rate is the first WebRTC health metric."
**Related:** ICE, STUN, TURN
**Plain:** The set of techniques that let two devices connect even though routers rewrite their addresses and firewalls block traffic. They include discovering public addresses, testing routes and falling back to relays.
**Simple:** Two people in different gated neighborhoods find a way to talk: trying every gate, and using a messenger if all gates stay shut.

### symmetric NAT
**Meaning:** The strictest NAT type where each destination gets a unique mapping, usually forcing TURN relay.
**Usage:** "Symmetric NAT behind carrier-grade NAT means TURN or nothing."
**Related:** NAT traversal, TURN
**Plain:** The strictest kind of router address rewriting. It uses a different public address for each destination, so a discovered address can't be reused by others, and calls usually need a relay server.
**Simple:** Your building gives you a new return address for each friend you write to, so friends can't reach you directly and use a forwarding service.

### mDNS candidates (privacy)
**Meaning:** Local candidates hidden behind .local mDNS names so browsers do not leak LAN addresses.
**Usage:** "mDNS candidates protect home-network privacy in modern browsers."
**Related:** ICE candidate, privacy
**Plain:** Browsers hide a device's local network address behind a made-up name ending in .local. Devices on the same network can still look it up, but websites can't see the real address.
**Simple:** Instead of giving strangers your room number, you give a nickname that only people in your building can match to your room.

### ICE consent / consent freshness
**Meaning:** Periodic STUN consent checks proving the remote peer is still present and authorised.
**Usage:** "Consent freshness failure tears down zombie calls cleanly."
**Related:** ICE, STUN binding request
**Plain:** During a call, a device regularly sends small check messages to the other side. Replies prove the other side is still there and still agrees to receive media; without them, sending stops.
**Simple:** On a walkie-talkie you ask 'Still there?' every so often. If nobody answers, you stop talking and hang up.

### DTLS handshake (media security)
**Meaning:** The TLS handshake over UDP establishing keys for SRTP media protection in WebRTC.
**Usage:** "The DTLS handshake is part of every WebRTC join timeline."
**Related:** SRTP, DTLS-SRTP, fingerprint
**Plain:** At the start of a call, the two devices run a secure introduction over a fast connection type with no delivery guarantees. It agrees on secret keys later used to encrypt the audio and video.
**Simple:** Before talking, two spies quickly swap a secret password, so every sentence afterward can be spoken in their private code.

### DTLS-SRTP
**Meaning:** SRTP keys derived from the DTLS handshake, the standard WebRTC media encryption binding.
**Usage:** "DTLS-SRTP gives us encrypted media with certificate fingerprints."
**Related:** SRTP, fingerprint verification
**Plain:** The keys that encrypt a call's audio and video come from the secure introduction both devices did at the start. This is the standard way WebRTC calls lock their media.
**Simple:** Two friends agree on a code during a handshake, then use that same code to scramble every message they send afterward.

### certificate fingerprint (SDP fingerprint)
**Meaning:** A hash in SDP identifying the DTLS certificate so signalling tampering is detectable.
**Usage:** "Verify the fingerprint or a MITM could substitute its own keys."
**Related:** DTLS, SDP
**Plain:** The setup message includes a short unique summary (a hash) of each side's security certificate. If someone alters the setup messages to swap in their own certificate, the mismatch can be detected.
**Simple:** A friend texts you a photo of their house key before visiting. When someone arrives with a different key, you know it's not them.

### SFU (selective forwarding unit)
**Meaning:** A media server that forwards received RTP streams to participants without decoding or mixing.
**Usage:** "An SFU scales to dozens of speakers because it never transcodes."
**Related:** MCU, forwarding, RTP
**Plain:** A media server receives each participant's audio and video and passes copies on to the others. It doesn't unpack, mix or re-compress the streams; it only chooses what to forward.
**Simple:** In a group call, a post office receives each person's video and forwards copies to everyone else, without opening the envelopes.

### MCU (multipoint control unit)
**Meaning:** A media server that decodes all streams, composites views, and re-encodes per participant.
**Usage:** "MCU mixing suits recorded panel shows, not interactive calls."
**Related:** SFU, transcoding, compositing
**Plain:** A media server unpacks every participant's stream, combines them into one picture, and compresses a fresh version for each participant. Everyone receives a single combined stream.
**Simple:** A TV studio takes camera feeds from five guests, arranges them into one grid picture, and sends that single picture to everyone.

### simulcast
**Meaning:** Sending the same video at several resolutions/bitrates simultaneously so the SFU forwards the best fitting layer.
**Usage:** "Simulcast from the publisher saves the SFU from transcoding."
**Related:** SVC, layer, RID
**Plain:** A sender transmits the same video at several sizes and qualities at once. The forwarding server then passes each viewer the version that best fits their connection.
**Simple:** A baker sends small, medium and large versions of the same cake. The shop gives each customer whichever size suits them.

### scalability layers / SVC (scalable video coding)
**Meaning:** Encoding one stream with spatial, temporal and quality layers decoders can drop or select granularly.
**Usage:** "SVC layers adapt gracefully where simulcast wastes uplink."
**Related:** simulcast, VP9/AV1 SVC
**Plain:** One video stream is built in stacked layers for picture size, smoothness and sharpness. A receiver or server can drop upper layers and still have a usable, lower-quality video.
**Simple:** A layered sandwich: take off the top layers and you still have a smaller sandwich to eat.

### spatial layer
**Meaning:** A resolution tier within a scalable stream, e.g. 180p, 360p, 720p sub-streams of one encode.
**Usage:** "Each spatial layer is an independently useful picture size."
**Related:** SVC, temporal layer, simulcast
**Plain:** One picture-size level inside a layered video stream. Small, medium and large versions come from the same stream, and each size can be shown on its own.
**Simple:** A tiny phone preview gets the small picture and a big screen gets the large one, both taken from the same video.

### temporal layer
**Meaning:** A frame-rate tier within a scalable stream, treasured for shedding frames before dropping resolution.
**Usage:** "Dropping the top temporal layer halves fps without blur."
**Related:** SVC, hierarchical B-frames
**Plain:** One frame-rate level in a layered video stream. Upper levels add extra frames between the others, so they can be dropped to save data while the picture stays sharp.
**Simple:** A flipbook where every other page can be torn out. The motion gets choppier, but each picture stays just as sharp.

### quality layer (SNR scalability)
**Meaning:** A refinement tier improving fidelity of the same spatial-temporal picture with extra bits.
**Usage:** "Quality layers tune sharpness without changing dimensions."
**Related:** SVC, spatial layer
**Plain:** An extra layer that adds detail to the same picture, at the same size and frame rate. Receiving it makes the image sharper; dropping it saves data.
**Simple:** A drawing gets a rough first coat, then a second pass adds fine details. Skip the second pass and you still have the drawing, just blurrier.

### RID (restriction identifier)
**Meaning:** WebRTC header identifying which simulcast/SVC layer a packet belongs to for SFU routing.
**Usage:** "The SFU routes by RID, not by parsing the video bitstream."
**Related:** simulcast, SVC, RTP header extension
**Plain:** A label on each packet saying which version or layer of a video it belongs to. The forwarding server routes packets by this label without opening the video itself.
**Simple:** Each envelope is stamped small, medium or large, so the mail room sorts them by stamp without opening any.

### RTP header extension (mid, rid, abs-send-time)
**Meaning:** Per-packet metadata (stream ID, layer ID, send time) enabling SFU forwarding and congestion estimation.
**Usage:** "Abs-send-time lets the receiver estimate bottleneck bandwidth."
**Related:** RID, TWCC, SFU
**Plain:** Extra details attached to each media packet, such as which stream and layer it belongs to and when it was sent. Forwarding servers use them to route packets, and receivers to judge network capacity.
**Simple:** Each parcel carries a sticker with its sender, size class and time mailed, so sorters and recipients don't need to open it.

### TWCC (transport-wide congestion control)
**Meaning:** A feedback mechanism where receivers report per-packet arrival times so senders and pacers adapt bitrate precisely.
**Usage:** "TWCC feedback is what makes loss-based guessing unnecessary."
**Related:** GCC, congestion control
**Plain:** The receiver reports back exactly when each packet arrived. The sender and its timing control use those timings to tune how much data it sends.
**Simple:** A runner notes when each baton arrives and hands the list back, so the coach can pace the next runners just right.

### GCC (Google congestion control)
**Meaning:** The delay-and-loss hybrid congestion controller estimating bandwidth for WebRTC senders.
**Usage:** "GCC probes upward gently; aggressive probing steals the user's uplink."
**Related:** TWCC, congestion control, pacing
**Plain:** A method WebRTC senders use to estimate how much data the network can carry. It watches both growing delays and lost packets, and adjusts the sending rate to match.
**Simple:** A driver watches for slowing traffic and missed turns, easing off whenever either appears and speeding up gently when the road clears.

### congestion control (RTP)
**Meaning:** Sender algorithms probing available bandwidth and adapting encoder bitrate and frame rate.
**Usage:** "Good congestion control backs off before queues build up."
**Related:** GCC, TWCC, bandwidth estimation
**Plain:** The sender keeps testing how much data the network can handle. It then raises or lowers the video's quality and frame rate to match.
**Simple:** On slow hotel Wi-Fi, your video call turns blurrier instead of freezing, then sharpens again when the connection improves.

### bandwidth estimation
**Meaning:** Estimating the bottleneck throughput a receiver can sustain, from loss, delay or TWCC feedback.
**Usage:** "Bandwidth estimation drives every adaptive decision in the call."
**Related:** congestion control, ABR heuristics
**Plain:** Working out how much data per second can reach the receiver through the slowest part of the path. Losses, delays or detailed arrival reports feed the estimate.
**Simple:** You pour water into a funnel and watch when it starts backing up, which tells you how fast the narrow end can drain.

### pacing (packet pacing)
**Meaning:** Spreading RTP packets evenly in time instead of bursting, smoothing queues and jitter.
**Usage:** "Pacing fixed our self-inflicted bursty loss on keyframes."
**Related:** congestion control, burst
**Plain:** The sender spreads its packets evenly over time instead of firing them in bursts. This keeps network queues shorter and arrival times steadier.
**Simple:** Instead of dumping a whole bag of balls down a slide at once, you roll them one at a time so none pile up.

### jitter buffer
**Meaning:** A small buffer delaying playout slightly to absorb arrival-time variation and prevent choppiness.
**Usage:** "The jitter buffer trades a little delay for smooth audio."
**Related:** jitter, playout delay, packet loss concealment
**Plain:** Incoming audio or video is held for a short moment before playing. This small delay absorbs packets arriving at uneven times, so playback stays smooth instead of choppy.
**Simple:** Letters arrive at random times, so you wait a moment before reading and then read them in a steady rhythm.

### jitter (network jitter)
**Meaning:** Variation in packet inter-arrival time versus the sender's steady cadence.
**Usage:** "Jitter over 30 ms starts eating the jitter buffer alive."
**Related:** jitter buffer, PLC
**Plain:** Packets leave the sender at a steady rhythm but arrive with uneven gaps between them. Jitter is how much those gaps vary.
**Simple:** A friend mails you one postcard every day, but two arrive Monday, none Tuesday, and three Thursday.

### playout delay (target delay)
**Meaning:** The configured buffer depth the jitter buffer aims for, balancing smoothness against interactivity.
**Usage:** "A 100 ms playout delay feels instant; 400 ms feels like a satellite."
**Related:** jitter buffer, latency
**Plain:** The amount of waiting the jitter buffer aims to keep before playing media. More delay gives smoother playback; less delay makes conversation feel more immediate.
**Simple:** Wait longer before playing each word and a call sounds smooth but replies feel slow; wait less and it's snappy but sometimes choppy.

### packet loss concealment (PLC)
**Meaning:** Audio synthesising plausible sound for lost packets so gaps are less jarring than silence.
**Usage:** "PLC hides single-packet losses almost completely on voice."
**Related:** Opus PLC, FEC, jitter buffer
**Plain:** When audio packets go missing, the receiver creates a likely-sounding fill based on the surrounding sound. The gap then sounds less jarring than sudden silence.
**Simple:** A word drops out of a call, and you hear a quick smooth blur instead of a sudden hole of silence.

### FEC (forward error correction)
**Meaning:** Redundant data sent proactively (repair packets or in-band redundancy) to recover losses without retransmit.
**Usage:** "Opus in-band FEC rescues voice without the round-trip wait."
**Related:** PLC, retransmission, RTX
**Plain:** The sender adds extra backup information to what it sends, before any loss happens. The receiver can rebuild lost pieces from it without asking for them again.
**Simple:** You send a friend a puzzle with a few spare clues. If one clue falls out, they solve it anyway without asking you.

### RTX (retransmission)
**Meaning:** RTP retransmission of lost packets when round-trip time allows a useful late recovery.
**Usage:** "RTX works for video on low-RTT paths; for voice, FEC wins."
**Related:** FEC, NACK
**Plain:** Lost media packets are sent again by the sender. This only helps when the round trip is short enough for the replacement to arrive while it's still useful.
**Simple:** A page of a story goes missing in the mail. If the replacement comes fast enough, you get it before reaching that page.

### NACK (negative acknowledgment)
**Meaning:** Receiver feedback listing missing sequence numbers so the sender can retransmit or send a keyframe.
**Usage:** "A NACK storm means the path drops more than retransmits can heal."
**Related:** RTX, PLI, FIR
**Plain:** The receiver tells the sender exactly which numbered packets never arrived. The sender can then resend them or send a fresh complete picture.
**Simple:** Receiving numbered pages 1, 2, 4 and 5, you text back 'Missing page 3,' and the sender mails it again.

### PLI (picture loss indication)
**Meaning:** RTCP feedback asking the encoder for a new keyframe after unrecoverable loss.
**Usage:** "PLI storms freeze the call; rate-limit them."
**Related:** FIR, keyframe, NACK
**Plain:** When video loss can't be repaired, the receiver sends a feedback message asking the sender for a new full picture (a keyframe) to restart from.
**Simple:** A video call freezes into smears. Your app quietly asks the other side for one complete fresh picture, and the image clears up.

### FIR (full intra request)
**Meaning:** An RTCP message asking the sender for a new keyframe that does not depend on earlier frames. It is meant for cases such as a new participant joining; for repairing lost pictures the lighter PLI message is preferred.
**Usage:** "Send a FIR when someone joins, and PLI when the picture breaks."
**Related:** PLI, keyframe, RTCP, SFU
**Plain:** A message that asks a video sender for a complete new picture, for example when someone joins a call late.
**Simple:** You walk into a film halfway through and ask for a full recap, not just the next scene.

### keyframe request (loss recovery)
**Meaning:** Signalling the sender to emit an intra frame so decoding can fully resync.
**Usage:** "Every long freeze ends with a keyframe request being honoured."
**Related:** PLI, FIR, I-frame
**Plain:** The receiver asks the sender for a full, standalone picture. This lets decoding start fresh, since most frames only describe changes from earlier ones.
**Simple:** Missing some puzzle pieces, you ask for a photo of the finished puzzle, then follow small changes from there.

### decoder resynchronisation after loss
**Meaning:** Recovery process where reference damage from loss is healed by fresh intra data or refresh.
**Usage:** "Resync latency is why intra-refresh matters on lossy links."
**Related:** intra refresh, error resilience
**Plain:** Most video frames build on earlier frames, so a loss damages the frames that follow. Recovery repairs this with fresh standalone picture data, sent all at once or bit by bit.
**Simple:** A flipbook drawn as small changes from each previous page loses a page. Later pages look wrong until a fully redrawn page appears.

### RTCP feedback (NACK/PLI/TWCC suite)
**Meaning:** The family of receiver reports (loss, keyframe requests, transport feedback) steering the sender.
**Usage:** "RTCP feedback volume is a health signal in itself."
**Related:** RTCP, NACK, TWCC
**Plain:** The group of reports a receiver sends back, covering lost packets, requests for full pictures, and arrival timings. The sender uses them to adjust what and how it sends.
**Simple:** A diner keeps telling the kitchen: 'one dish is missing, redo this plate, food is coming too fast,' and the kitchen adjusts.

### Sender Reports / Receiver Reports (RTCP SR/RR)
**Meaning:** RTCP packets carrying packet counts, loss fractions, jitter and timestamp mappings for synchronisation.
**Usage:** "SR/RR timestamp mapping is how lip sync survives separate streams."
**Related:** RTCP, synchronisation
**Plain:** Regular reports exchanged during a call. They carry counts of packets sent, the share lost, how uneven arrivals are, and timing details that help line up audio and video.
**Simple:** Now and then a sender says 'I've mailed 200 letters,' and the receiver replies 'I got 195, and they arrived unevenly.'

### audio/video synchronisation (lip sync in WebRTC)
**Meaning:** Aligning separate audio and video streams via RTP timestamps and RTCP sender reports.
**Usage:** "Lip sync in WebRTC lives or dies on SR timestamp mapping."
**Related:** RTCP SR, jitter buffer
**Plain:** Audio and video travel as separate streams and can drift apart. The receiver uses time stamps on packets and the sender's reports to line them up, so lips match the words.
**Simple:** On a call, the voice arrives a second late and mouths move first. Time stamps let the app delay the picture so sound and lips match.

### echo cancellation (AEC)
**Meaning:** Removing speaker echo from the microphone signal so remote talkers are not heard doubled.
**Usage:** "Echo cancellation is the WebRTC feature users notice by its absence."
**Related:** noise suppression, audio processing
**Plain:** Sound from your speaker gets picked up again by your microphone. Echo cancellation removes it so the other person doesn't hear their own voice coming back.
**Simple:** Without it, your friend hears their own voice repeating from your laptop speakers a moment after they speak.

### noise suppression (NS)
**Meaning:** Suppressing stationary background noise (fans, keyboards) from transmitted audio.
**Usage:** "Noise suppression saves calls in open-plan offices."
**Related:** AEC, RNNoise-class suppressors
**Plain:** Steady background sounds like fans or keyboard clatter are reduced in the audio before it's sent, so the speaker's voice comes through clearer.
**Simple:** The fan in your room hums loudly, but your friends on the call only hear your voice.

### automatic gain control (AGC)
**Meaning:** Normalising microphone level so quiet and loud talkers arrive at similar loudness.
**Usage:** "AGC keeps headset users and laptop-mic users at one level."
**Related:** audio processing, loudness
**Plain:** The microphone level is adjusted automatically so quiet and loud speakers arrive at a similar volume for listeners.
**Simple:** One friend whispers and another shouts into the call, yet both come through at a comfortable, similar volume.

### audio level / voice activity detection (VAD)
**Meaning:** Measuring instantaneous level and detecting speech to drive PLC, DTX and active-speaker switching.
**Usage:** "VAD powers active-speaker layouts in group calls."
**Related:** DTX, active speaker
**Plain:** The audio is measured moment by moment for loudness and for whether someone is speaking. This drives gap filling, sending less during silence, and switching to the active speaker.
**Simple:** In a group call, whoever starts talking pops up as the big picture on screen.

### DTX (discontinuous transmission)
**Meaning:** Sending silence frames rarely or not at all during pauses to save bandwidth.
**Usage:** "DTX makes Opus calls nearly free while nobody speaks."
**Related:** VAD, comfort noise
**Plain:** During pauses in speech, the sender transmits silence information only rarely, or stops sending audio entirely. This saves data while nobody is talking.
**Simple:** Two people on a call sit quietly thinking. Their phones nearly stop sending sound until someone speaks again.

### comfort noise
**Meaning:** Generated low-level noise filling DTX silence so lines do not sound dead.
**Usage:** "Comfort noise keeps muted-but-open calls feeling natural."
**Related:** DTX, PLC
**Plain:** When the sender goes quiet during silence, the receiver plays a soft generated hiss. This keeps the line from sounding dead.
**Simple:** During a pause, you hear a gentle background hush, so the call doesn't feel cut off.

### video freezing / frame freeze concealment
**Meaning:** Holding the last good frame during loss, or freezing intentionally to save bitrate on static scenes.
**Usage:** "Freeze concealment hides brief loss better than macroblocking mush."
**Related:** PLC, keyframe request
**Plain:** When video data is lost, the receiver keeps showing the last good picture instead of a broken one. A sender may also freeze on purpose when the scene isn't changing, to save data.
**Simple:** On a shaky connection, your friend's face pauses mid-smile instead of turning into colored blocks, then moves again.

### screenshare optimisations
**Meaning:** Codec and scaling choices favouring sharp text: palette modes, higher chroma fidelity, lower frame rates.
**Usage:** "Screenshare needs 4:4:4 grace, not cinematic noise handling."
**Related:** screen content coding, simulcast
**Plain:** When a screen is shared, video settings are tuned to keep text crisp: colors stay exact and detailed, while fewer frames per second are sent.
**Simple:** Sharing a spreadsheet in a call, the small numbers stay perfectly readable, even though scrolling looks a little jerky.

### data channel (WebRTC SCTP data channel)
**Meaning:** A reliable or partially reliable SCTP channel over DTLS for arbitrary application data.
**Usage:** "Data channels carry chat, game state and file chunks inside WebRTC."
**Related:** SCTP, DTLS
**Plain:** A connection between two peers for sending any app data, not just audio and video. It is encrypted, and can either guarantee delivery or allow some messages to be skipped.
**Simple:** During a video call, you drag a file into the chat and it goes straight to your friend's computer, alongside the video.

### SCTP (stream control transmission protocol, in WebRTC)
**Meaning:** The transport under WebRTC data channels providing message framing and reliability options.
**Usage:** "SCTP gives data channels their ordered/reliable flavours."
**Related:** data channel, WebRTC
**Plain:** The underlying method that carries WebRTC data channel messages. It keeps each message whole and lets the app choose how strictly delivery and order are guaranteed.
**Simple:** A courier delivers each parcel as one sealed package and lets you pick standard or guaranteed delivery.

### partial reliability (data channel)
**Meaning:** Data-channel modes (ordered/unordered, reliable or time/attempt bounded) trading delivery guarantees for latency.
**Usage:** "Unordered partial reliability is perfect for game positions."
**Related:** data channel, SCTP
**Plain:** Data-channel settings that relax delivery rules for speed. Messages may arrive out of order, or be given up after a time limit or a number of retries.
**Simple:** A multiplayer game sends player positions; a late update is simply skipped, because the next one already replaces it.

### peer connection lifecycle
**Meaning:** States from new/connecting/connected through disconnected/failed/closed for an RTCPeerConnection.
**Usage:** "Disconnected is recoverable; failed means rebuild the peer connection."
**Related:** ICE connection state, restart
**Plain:** A peer connection moves through named states: new, connecting, connected, then possibly disconnected or failed, and finally closed.
**Simple:** A call app shows 'Connecting…', then 'Connected', then 'Reconnecting…' when Wi-Fi blips, and finally 'Call ended'.

### ICE restart
**Meaning:** Renegotiating fresh ICE candidates when connectivity dies, e.g. after a network switch.
**Usage:** "Wi-Fi to mobile handover calls for an ICE restart, not a reconnect."
**Related:** ICE, mobility
**Plain:** When a call's connection dies, for example after switching networks, the devices gather and test fresh addresses to reconnect, without starting a whole new call.
**Simple:** You walk out of your house mid-call and your phone switches from Wi-Fi to mobile data. The call finds a new route and continues.

### renegotiation
**Meaning:** Updating an established peer connection's SDP to add/remove tracks or change codecs.
**Usage:** "Renegotiation glare is usually the bug, not the codecs."
**Related:** offer/answer model, perfect negotiation
**Plain:** Changing the agreed setup of a call that's already running, such as adding or removing audio or video, or switching formats. The two sides exchange updated descriptions.
**Simple:** Partway through a voice call, you tap the camera button and video is added, without hanging up.

### track (MediaStreamTrack)
**Meaning:** A single audio or video source/sink unit in WebRTC, added to or removed from senders/receivers.
**Usage:** "A track is the unit the SFU forwards; a stream is just a bundle."
**Related:** sender, receiver, transceiver
**Plain:** In a live video call, a track is one single stream of sound or picture, like one microphone or one camera. Tracks can be added to or removed from what a device sends and receives.
**Simple:** During a video call, you turn off your camera. Your voice keeps going; only the picture drops out of the call.

### transceiver
**Meaning:** The unified send/receive object for a media kind in WebRTC, direction-configurable.
**Usage:** "Transceivers made direction changes (sendonly/recvonly) clean."
**Related:** track, sender, receiver
**Plain:** One object in a browser video call handles both sending and receiving one kind of media, such as audio. You can set it to send only, receive only, or both.
**Simple:** A walkie-talkie switch: flip it to talk, to listen, or to do both with the same handset.

### sender / receiver (RTCRtpSender/Receiver)
**Meaning:** Objects representing outbound parameters/encodings and inbound streams for a transceiver.
**Usage:** "Set sender encoding parameters for simulcast scales per layer."
**Related:** transceiver, simulcast
**Plain:** For each send-and-receive pair in a call, a sender object holds the settings for outgoing media, such as picture quality, and a receiver object handles incoming media.
**Simple:** In a video chat, an outbox decides how sharp your picture goes out, and an inbox shows your friend's picture arriving.

### getUserMedia
**Meaning:** The browser API acquiring camera/microphone tracks with constraints and permission prompts.
**Usage:** "getUserMedia constraints are wishes the browser negotiates."
**Related:** MediaStreamTrack, constraints
**Plain:** A browser feature a website uses to ask for your camera or microphone. The browser shows a permission prompt and, if allowed, hands over the audio or video, trying to meet requested settings.
**Simple:** You open a video chat site and a box pops up: "Allow camera?" You tap Allow, and your face appears.

### constraints (capture constraints)
**Meaning:** Ideal/exact requirements for resolution, frame rate and devices passed to capture APIs.
**Usage:** "Exact constraints reject; ideal constraints negotiate."
**Related:** getUserMedia, media track
**Plain:** Settings a website passes when asking for camera or microphone input, such as picture size, smoothness, or which device. "Ideal" values are preferences the browser tries to meet; "exact" values must be met.
**Simple:** You ask a café for oat milk "if possible" and get regular milk. You insist "only oat" and get nothing when they're out.

### device enumeration (media devices)
**Meaning:** Listing cameras/microphones/speakers with labels revealed after permission.
**Usage:** "Labels stay empty until permission, by design."
**Related:** getUserMedia, devicechange
**Plain:** A website asks the browser for a list of available cameras, microphones and speakers. The device names stay hidden until the person grants permission.
**Simple:** A settings menu shows blank device names until you tap Allow; then it says "Laptop Webcam" and "USB Microphone".

### devicechange event
**Meaning:** Notification that audio/video devices appeared or vanished, e.g. headset unplugged.
**Usage:** "Handle devicechange or unplugged headsets leave silent calls."
**Related:** device enumeration, MediaDevices
**Plain:** A notice the browser sends to a web page when a camera, microphone or speaker is plugged in or removed, so the page can react.
**Simple:** Mid-call you unplug your headphones, and the call app switches your sound to the laptop speakers.

### stats API (getStats)
**Meaning:** WebRTC telemetry exposing per-track/pair/candidate metrics: loss, jitter, RTT, bytes, frames.
**Usage:** "getStats is where every WebRTC diagnosis starts."
**Related:** telemetry, QoE metrics
**Plain:** A browser feature that reports live numbers about a video call, such as lost data, uneven arrival timing, delay, data sent and frames shown, for each stream and connection.
**Simple:** Like a car dashboard during a call: dials show how much sound got lost and how long each bit takes to arrive.

### RTT (round-trip time, WebRTC)
**Meaning:** Estimated network round-trip delay from candidate-pair stats, key to retransmit usefulness.
**Usage:** "RTT over 300 ms makes RTX pointless for voice."
**Related:** congestion control, jitter
**Plain:** The estimated time for data to travel to the other side of a call and back. It helps decide whether resending lost pieces is worth it, since replacements may arrive too late.
**Simple:** You shout across a canyon and time how long the echo takes to come back.

### MOS (mean opinion score, call quality)
**Meaning:** A 1-5 subjective-ish quality score estimated from loss/jitter/delay models for calls.
**Usage:** "MOS below 3.5 is where users start complaining audibly."
**Related:** QoE, getStats
**Plain:** A score from 1 to 5 estimating how good a call sounds to people. It is calculated from measurements like lost data, uneven timing and delay rather than by asking listeners.
**Simple:** After a choppy call, the app guesses you'd rate it 2 out of 5 because your friend's voice kept cutting out.

### call quality dashboard metrics
**Meaning:** Aggregated join success, MOS, freeze rate and failure reasons used to operate RTC fleets.
**Usage:** "Join success rate is the call quality dashboard's headline."
**Related:** getStats, MOS
**Plain:** Combined numbers across many calls, such as how often joining works, estimated sound quality, how often video freezes, and why calls fail. Teams use them to run a calling service.
**Simple:** A wall screen shows today's calls: most joined fine, a few froze, and a red bar shows why some failed.

### TURN authentication (long-term credentials)
**Meaning:** TURN allocations authorised by username/nonce/HMAC credentials, often short-lived per session.
**Usage:** "Ephemeral TURN credentials stop relay abuse cold."
**Related:** TURN, ICE
**Plain:** A relay server (which passes call data between people who cannot connect directly) only serves users with a valid username and signed password, often issued for one session and expiring soon after.
**Simple:** A concert wristband works only tonight; tomorrow the gate won't let it through.

### coturn-style TURN deployment
**Meaning:** Operating a TURN server (e.g. the coturn implementation class) with auth, quotas and TLS.
**Usage:** "Slow TURN disks are not a thing; slow TURN bandwidth bills are."
**Related:** TURN, relay candidate
**Plain:** Running your own relay server for calls (one that passes data between people who cannot connect directly), using common open-source software, with logins, usage limits and encrypted connections.
**Simple:** A building's mailroom forwards packages for residents only, caps how many each can send, and seals every box.

### SFU cascading / multi-hop forwarding
**Meaning:** Chaining SFUs across regions so publishers upload once and viewers pull from nearby edges.
**Usage:** "Cascaded SFUs keep intercontinental calls local at the edges."
**Related:** SFU, geo routing
**Plain:** Linking several forwarding servers (which pass call video along without changing it) in different regions. A sender uploads once, and each viewer receives from a server nearby.
**Simple:** A teacher's lesson is sent once to a school in each city, and every student watches from the school closest to home.

### geo-routing for RTC (region selection)
**Meaning:** Steering clients to the nearest healthy media region to minimise RTT.
**Usage:** "Geo-routing cut our median RTT in half overnight."
**Related:** SFU, latency
**Plain:** Sending each caller to the closest working server region, so data travels a shorter path and the delay there and back stays low.
**Simple:** Your game app connects you to the European server instead of the Australian one because you're in Germany.

### publisher / subscriber roles (RTC streaming)
**Meaning:** The sending endpoint versus receiving endpoints in one-to-many WebRTC streaming.
**Usage:** "One publisher, thousands of subscribers, one SFU cascade."
**Related:** SFU, WHIP, WHEP
**Plain:** In one-to-many live video, the publisher is the one device sending the stream, and subscribers are the many devices receiving it.
**Simple:** One streamer goes live from a phone, and thousands of viewers watch the same stream on theirs.

### simulcast vs SVC trade-offs
**Meaning:** Simulcast spends uplink on separate encodes; SVC spends less but needs capable encoders/decoders.
**Usage:** "Simulcast vs SVC is uplink cost versus ecosystem maturity."
**Related:** simulcast, SVC
**Plain:** Simulcast sends several separate copies of a video at different qualities, using more upload. Layered video (SVC) sends one stream with stacked quality levels, using less upload but needing capable devices.
**Simple:** You mail three separate photos in different sizes, or one photo with add-on sheets for detail; add-ons need a viewer who can stack them.

### layer selection at SFU (forwarding policy)
**Meaning:** Choosing spatial/temporal layer per subscriber from bandwidth, screen size and CPU budgets.
**Usage:** "Layer selection keeps thumbnails cheap and the speaker sharp."
**Related:** simulcast, SVC, ABR
**Plain:** A forwarding server picks which quality version of each video to send to each viewer, based on their connection speed, screen size and processing power.
**Simple:** In a group call, small thumbnails get blurry, cheap video while the big speaker window gets the sharp version.

### bandwidth-based layer switching
**Meaning:** SFU/player logic stepping layers up/down as estimated throughput changes.
**Usage:** "Bandwidth-based switching must dampen, or tiles strobe seizes."
**Related:** layer selection, congestion control
**Plain:** A server or video player moves to a higher or lower quality version as the estimated connection speed rises or falls.
**Simple:** Your train enters a tunnel, the video gets blurrier for a moment, then sharpens again outside.

### playout / render scheduling (receiver)
**Meaning:** Receiver timing of frame presentation under jitter-buffer and decode constraints.
**Usage:** "Render scheduling bugs look like network freezes."
**Related:** jitter buffer, decoder
**Plain:** On the receiving device, deciding exactly when each video frame appears on screen, while frames arrive unevenly and need time to be unpacked.
**Simple:** Flipbook pages arrive out of rhythm, so you hold a few back and keep the flipping smooth.

### offer munging
**Meaning:** Hand-editing SDP offers/answers to force codec or candidate choices.
**Usage:** "Offer munging works but breaks the moment browsers update parsers."
**Related:** SDP, offer/answer model
**Plain:** Manually editing the text description two devices swap when setting up a call, to force a certain video format or connection route instead of the normal choice.
**Simple:** Before handing over a restaurant order form, you scribble out every option except pasta so the kitchen can only make pasta.

### codec negotiation (WebRTC)
**Meaning:** Selecting mutually supported codecs (VP8/VP9/AV1/H.264, Opus/PCMU) via SDP.
**Usage:** "Codec negotiation silently falls back to VP8 on old Safari."
**Related:** SDP, simulcast
**Plain:** When a call starts, both sides share which audio and video compression formats they support and pick one they have in common.
**Simple:** Two travelers compare the languages they speak and settle on French, the only one they share.

### H.264 in WebRTC (browser variance)
**Meaning:** H.264 support in WebRTC varies by platform licence/patent handling and must be negotiated explicitly.
**Usage:** "H.264 in WebRTC is fine on some browsers and absent on others; negotiate."
**Related:** codec negotiation, VP8
**Plain:** Support for H.264, a common video compression format, in browser calls differs by platform because of licensing and patent rules, so apps must check and agree on it explicitly.
**Simple:** A movie disc plays on some players but not others, so you check each player before movie night.

### AV1 in WebRTC
**Meaning:** AV1 real-time encode/decode emerging for efficiency, with uneven hardware support.
**Usage:** "AV1 WebRTC shines where hardware decode exists, struggles elsewhere."
**Related:** AV1, simulcast, SVC
**Plain:** AV1 is a newer video compression format that makes video smaller, now starting to be used in live calls. Devices with a built-in chip for it handle it well; others struggle.
**Simple:** A new way to pack video takes less space, but only newer phones play it smoothly; older ones stutter.

### hardware encode for WebRTC publishers
**Meaning:** GPU/SoC encoders letting laptops and phones publish simulcast layers affordably.
**Usage:** "Hardware encode for WebRTC publishers only works with thermal headroom."
**Related:** hardware encoding, simulcast
**Plain:** Using a dedicated chip in laptops and phones to compress outgoing video, so they can affordably send several quality versions at once.
**Simple:** A phone's built-in video chip shrinks your livestream into three sizes at once, leaving the rest of the phone free.

### thermal throttling (mobile RTC)
**Meaning:** SoC clock reduction under sustained encode load causing frame drops mid-call.
**Usage:** "Thermal throttling at minute twenty is a classic mobile call killer."
**Related:** hardware decode, encoder preset
**Plain:** During a long call, a phone's chip heats up from constant video compressing and slows itself down, causing dropped video frames.
**Simple:** Twenty minutes into a video call, your phone feels hot and your picture starts stuttering.

### recording WebRTC (SFU recording)
**Meaning:** Capturing forwarded or composited streams server-side for later playback.
**Usage:** "SFU recording stores layers separately; players rebuild the view."
**Related:** SFU, compositing, MCU
**Plain:** A server saves the video streams it passes along, or a combined version of them, so the call can be played back later.
**Simple:** A webinar's server keeps a copy of everything it relays, so people who missed it can press play later.

### compositing (MCU-style layout)
**Meaning:** Decoding streams and rendering a tiled layout into one outgoing video.
**Usage:** "Compositing costs CPU per viewer; SFUs avoid it entirely."
**Related:** MCU, transcoding
**Plain:** A server unpacks each person's video, arranges them into a grid, and sends everyone one single combined video.
**Simple:** Like a TV news show with four guests in boxes: you get one picture, not four separate ones.

### server-side transcoding for RTC gateways
**Meaning:** Transcoding between WebRTC and other protocols (RTMP/HLS) at gateways.
**Usage:** "RTC gateways transcode WebRTC outliers into the HLS ladder."
**Related:** transcoding, gateway
**Plain:** A server between systems converts live call video into formats that other streaming methods use, such as large-scale broadcast streaming, and back.
**Simple:** A conference interpreter turns a speaker's live words into another language for a different audience.

### WebRTC-to-HLS gateway
**Meaning:** A bridge publishing interactive sessions out as adaptive HLS for mass viewing.
**Usage:** "The WebRTC-to-HLS gateway lets a webinar scale to broadcast size."
**Related:** SFU, transcoding, HLS
**Plain:** A bridge server takes a live interactive call and republishes it as ordinary streaming video that adjusts quality, so very large audiences can watch.
**Simple:** Five people chat in a video call while ten thousand viewers watch it like a regular livestream.

### latency in interactive vs broadcast WebRTC
**Meaning:** Interactive calls budget <150-300 ms one-way; broadcast WebRTC tolerates seconds for scale economics.
**Usage:** "Latency targets split WebRTC products into two different architectures."
**Related:** SFU, broadcasting
**Plain:** Two-way calls must keep delay to a fraction of a second, or talking feels awkward. One-way broadcasts using the same technology can allow seconds of delay to reach many viewers cheaply.
**Simple:** Chatting with a friend needs instant replies; watching a concert stream, nobody notices it's a few seconds behind.

### one-way delay (mouth-to-ear)
**Meaning:** Total audio delay from speaker mouth to listener ear including buffers and codecs.
**Usage:** "Mouth-to-ear over 400 ms makes conversation overlap badly."
**Related:** playout delay, jitter buffer
**Plain:** The total time from when someone speaks to when the listener hears it, including recording, compressing, sending, waiting and playing.
**Simple:** You say "Hi!" on a call, your friend hears it a moment later, and you both start talking at once.

### cloud gaming (game streaming)
**Meaning:** Running games on remote servers with GPUs and streaming the rendered video to the player's device while sending controller input back. Playability depends on low end-to-end latency from input, encoding, network and decoding.
**Usage:** "Cloud gaming is unplayable above about 80 ms round trip, so we route players to the nearest GPU region."
**Related:** WebRTC (Web Real-Time Communication), input latency, WebCodecs, edge computing
**Plain:** Playing a video game that actually runs on a powerful computer far away. Your device just shows the video and sends your button presses back.
**Simple:** Like a remote-controlled toy car you watch through a camera; the car is elsewhere, but you steer it live from home.

### MediaRecorder API
**Meaning:** A browser API that records a MediaStream, such as camera, microphone, screen or canvas, into compressed media chunks like WebM or MP4. Chunks are delivered through dataavailable events for saving or uploading.
**Usage:** "Use MediaRecorder with a one-second timeslice so we can upload the screen recording while it's still running."
**Related:** WebRTC (Web Real-Time Communication), WebM, getUserMedia, WebCodecs
**Plain:** A built-in browser tool that records your camera, microphone or screen into a video or audio file right inside a web page.
**Simple:** Like pressing record on a camcorder, except the camcorder is your browser tab capturing your webcam.

### LiveKit
**Meaning:** An open-source WebRTC platform with an SFU server written in Go, client SDKs and a framework for realtime voice and video AI agents. It can be self-hosted or used as a managed cloud.
**Usage:** "Run LiveKit for the rooms and let the voice agent join as another participant."
**Related:** SFU, WebRTC, mediasoup, real-time voice model
**Plain:** Ready-made building blocks for adding live voice and video calls to an app.
**Simple:** Renting a finished conference centre, with rooms and microphones, instead of pouring concrete.

### mediasoup
**Meaning:** A low-level open-source SFU library for Node.js and Rust, with media handling in C++ worker processes. It deliberately leaves signalling and room logic to the application.
**Usage:** "mediasoup gives us full control, but we have to write the signalling ourselves."
**Related:** SFU, LiveKit, WebRTC signalling
**Plain:** A building block for group video calls. It moves the video around, and developers add the rest.
**Simple:** A powerful engine delivered without a car: fast, but you build the steering.

### Jitsi Meet (Jitsi Videobridge)
**Meaning:** An open-source video conferencing application that runs in the browser and can be self-hosted. Its media server, Jitsi Videobridge, is an SFU that forwards participants' streams.
**Usage:** "Self-host Jitsi Meet if the calls must stay on our own servers."
**Related:** SFU, WebRTC, LiveKit
**Plain:** A free video meeting tool that an organisation can run on its own computers.
**Simple:** Having a meeting room in your own house instead of booking one in a hotel.

### SFrame (Secure Frame, end-to-end encrypted media)
**Meaning:** A lightweight format, standardised in RFC 9605, for end-to-end encryption of whole media frames in group calls. An SFU can forward the media without the keys, although key distribution must be solved separately.
**Usage:** "With SFrame the SFU still forwards video, but server-side recording stops working."
**Related:** SFU, SRTP, WebRTC Encoded Transform, key exchange
**Plain:** It locks call audio and video so that even the server passing them along cannot see or hear them.
**Simple:** A courier delivering a locked box without ever holding the key.

### WebRTC Encoded Transform (insertable streams, RTCRtpScriptTransform)
**Meaning:** A browser API that lets code in a worker read and change encoded audio or video frames before packetisation and after reassembly. Typical uses are end-to-end encryption and attaching per-frame metadata.
**Usage:** "Move the frame encryption to WebRTC Encoded Transform so it runs in a worker."
**Related:** SFrame, transceiver, Web Worker
**Plain:** It lets a web app step in and change call video after it is compressed but before it is sent.
**Simple:** A checkpoint on the conveyor belt where each packed box can be opened or sealed again.

### RED (redundant audio data, RFC 2198)
**Meaning:** An RTP payload format that carries copies of earlier audio frames alongside the current one. A lost packet can be recovered from the next packet without retransmission, at the cost of extra bitrate.
**Usage:** "Enable RED for Opus, voices stay clear even with heavy packet loss."
**Related:** FEC, Opus, packet loss concealment, RTX
**Plain:** Each packet of speech also includes the previous bit, so a lost one can be filled in.
**Simple:** A series that begins each episode with a recap, in case you missed the last one.

### SIP signalling (Session Initiation Protocol)
**Meaning:** A text-based signalling protocol for setting up, changing and ending voice and video calls. It negotiates media through SDP while the audio usually travels separately over RTP, and it is the main bridge between WebRTC apps and telephone networks.
**Usage:** "Connect the voice agent to a phone number through a SIP trunk."
**Related:** SDP, RTP, G.711, signalling
**Plain:** The set of messages phone systems use to ring, answer and hang up. The voice itself travels separately.
**Simple:** The receptionist who connects two callers and then leaves the conversation.

### G.711 (PCMU, PCMA, mu-law and A-law)
**Meaning:** A telephony codec that carries 8 kHz audio at 64 kbit/s using logarithmic companding. It is simple and almost universally supported in phone systems, but limited to narrowband sound.
**Usage:** "The transcripts are worse on phone calls because G.711 only gives us 8 kHz audio."
**Related:** SIP signalling, Opus, sampling rate
**Plain:** The classic sound format of telephone calls. It works almost everywhere but sounds muffled.
**Simple:** Listening to an orchestra through a closed door: you follow the tune, but the sparkle is gone.
