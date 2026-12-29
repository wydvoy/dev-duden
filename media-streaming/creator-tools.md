# Creator, Editing and Broadcasting Tools

Live production setups, OBS concepts, chat integrations and video editing terms used by streamers and the developers who build for them.

### OBS Studio (Open Broadcaster Software)
**Meaning:** A free, open-source program for recording and live streaming that composes sources such as cameras, windows and media into scenes, then encodes the result. It is extended through plugins, scripts and a WebSocket remote control interface.
**Usage:** "Reproduce it in a clean OBS Studio profile first, a third-party plugin may be causing the crash."
**Related:** live production software, browser source, scene collection, encoder overload
**Plain:** A free program that mixes your camera, screen and sound into one show and sends it out live or saves it.
**Simple:** It is a home TV studio control desk that happens to be a free download.

### browser source (OBS browser source)
**Meaning:** A source in streaming software that renders a web page, usually with a transparent background, as a layer in the scene. Overlays, alerts and chat widgets are commonly built this way, so they are ordinary HTML, CSS and JavaScript.
**Usage:** "Ship the scoreboard as a browser source so streamers only have to paste a URL."
**Related:** OBS Studio, stream overlay, stream alerts
**Plain:** A web page shown as one layer of a live video. It lets people add live graphics without installing anything extra.
**Simple:** Like taping a see-through sheet with a live scoreboard over your TV picture.

### scene collection and profile (OBS)
**Meaning:** Two separate groups of saved OBS settings. A scene collection stores scenes and their sources, while a profile stores output, video and streaming settings. Switching one does not switch the other.
**Usage:** "Import the scene collection, but keep your own profile or you'll inherit my bitrate."
**Related:** OBS Studio, browser source, bitrate
**Plain:** One saved set holds what viewers see, and the other holds how it is sent or recorded. You can swap each one separately.
**Simple:** The stage decorations are packed in one box and the lighting and sound settings in another.

### virtual camera
**Meaning:** A software device that appears to the operating system as a webcam but outputs video produced by a program. It lets a composed scene or processed image be used in any video call app.
**Usage:** "Select the virtual camera in the meeting app and your whole OBS scene shows up as the webcam."
**Related:** OBS Studio, getUserMedia, virtual audio device
**Plain:** A pretend webcam. Other apps think it is a real camera, but the picture comes from a program.
**Simple:** A puppet sitting in your chair during the call, showing whatever you tell it to.

### virtual audio device (virtual audio cable, audio loopback device)
**Meaning:** A software audio device whose output is made available as an input, so one application's sound can be routed into another without physical cabling. Careless routing can create echo or feedback loops.
**Usage:** "Route the music player through a virtual audio device so it gets its own fader."
**Related:** virtual camera, mix-minus, audio interface
**Plain:** A pretend sound cable inside the computer. It carries sound from one program to another.
**Simple:** Like a pipe under the floor carrying music from one room straight into the next.

### replay buffer (instant replay recording)
**Meaning:** A recording mode that continuously keeps only the last configured number of seconds of encoded video and writes them to disk on demand. It captures unexpected moments without recording the whole session.
**Usage:** "Bind a hotkey to save the replay buffer so we catch the last 60 seconds after a good play."
**Related:** live clipping, OBS Studio, ring buffer
**Plain:** The program always remembers the last short stretch of video. Press a key and it saves that stretch.
**Simple:** A dashcam that only keeps the latest minute until you press the save button.

### hybrid MP4 and hybrid MOV (OBS recording formats)
**Meaning:** Recording formats in OBS that write the file in fragments, then finalise it as a regular MP4 or MOV when recording stops. An interrupted recording can usually be recovered, while a completed file stays widely compatible.
**Usage:** "Switch recordings to hybrid MP4 so a power cut doesn't cost us the whole session."
**Related:** fragmented MP4, MP4, MKV, OBS Studio
**Plain:** Video files saved in small safe pieces while recording. If the computer crashes, most of the video survives.
**Simple:** Writing a diary page by page and binding it at the end: spill coffee midway and earlier pages survive.

### obs-websocket (OBS remote control API)
**Meaning:** The WebSocket interface built into OBS Studio since version 28 that lets external programs switch scenes, change sources, control outputs and subscribe to events. Protect it with a password, because a connected client can control the broadcast.
**Usage:** "The bot talks to obs-websocket to switch to the break scene when the timer starts."
**Related:** OBS Studio, control surface, WebSocket
**Plain:** A way for other programs to press the buttons in the streaming software for you.
**Simple:** A remote control for your studio desk that other apps can hold.

### game capture vs window capture vs display capture
**Meaning:** Three ways to capture a screen in streaming software. Game capture hooks the game's rendered frames, window capture records one application window, and display capture records the whole monitor, including notifications. A black picture often means the wrong method or GPU is in use.
**Usage:** "Use game capture instead of display capture so chat popups never leak onto the stream."
**Related:** OBS Studio, capture card, screen capture protection
**Plain:** You can film just the game, just one window, or everything on the screen. Filming everything may also show private messages.
**Simple:** Photographing one painting, one wall, or the entire room with your laundry in it.

### stream overlay
**Meaning:** Graphics layered over live video, such as a camera frame, scoreboard, goal bar or chat box. Dynamic overlays are often web pages fed by platform events over a WebSocket.
**Usage:** "Keep the stream overlay clear of the minimap, viewers need to read it."
**Related:** browser source, lower third, stream alerts
**Plain:** Extra pictures and text placed on top of a live video.
**Simple:** Stickers on a window: you still see the street, plus whatever the stickers say.

### stream alerts (follow and donation alerts)
**Meaning:** Short on-screen animations and sounds triggered when a viewer follows, subscribes, donates or raids. Alert systems queue events so that a burst does not play all animations at once.
**Usage:** "Test the stream alerts with a fake raid, the queue froze when 40 events arrived together."
**Related:** Twitch EventSub, browser source, stream overlay
**Plain:** A little animation or sound that plays when a viewer does something special, such as donating.
**Simple:** The bell above a shop door that rings every time a customer walks in.

### Twitch EventSub
**Meaning:** Twitch's event subscription service, which notifies an application about events such as follows, chat messages, or a stream going live. Events are delivered through webhooks, WebSockets or conduits, so consumers need to handle repeated deliveries and reconnects.
**Usage:** "Subscribe to stream.online in EventSub instead of polling the API every minute."
**Related:** webhook, stream alerts, stream chatbot, idempotency
**Plain:** A service that tells your program when something happens on a Twitch channel, so it need not keep asking.
**Simple:** Asking the baker to phone you when the bread is ready instead of walking over every five minutes.

### stream chatbot (chat bot)
**Meaning:** A program that joins a live stream's chat to run commands, post timed messages and moderate viewers. It needs scoped credentials and must respect the platform's message rate limits.
**Usage:** "The stream chatbot answers !specs, so I don't have to repeat my hardware every ten minutes."
**Related:** Twitch EventSub, rate limiting, OAuth scope
**Plain:** A helper program in the chat that answers common questions and removes bad messages.
**Simple:** A friendly host at a party who answers the same question all night and shows troublemakers out.

### Enhanced Broadcasting (multitrack video, client-side ladder)
**Meaning:** A streaming mode, introduced by Twitch, in which the streamer's own GPU encodes several quality levels and uploads all of them. Viewers get quality options without server transcoding, at the cost of more upload bandwidth and encoder load.
**Usage:** "With Enhanced Broadcasting the streamer sends the 480p rendition too, so mobile viewers stop buffering."
**Related:** encoding ladder, simulcast, Enhanced RTMP, NVENC
**Plain:** The streamer's computer sends the video in several sizes, so the platform does not need to make them.
**Simple:** A restaurant supplier delivering small, medium and large portions so the kitchen never has to cut anything.

### stream delay (broadcast delay)
**Meaning:** An intentional pause between what happens and when viewers see it, added in the encoder or by the platform. Competitive events use it to stop opponents from exploiting the broadcast, but it makes live chat interaction awkward.
**Usage:** "Set a two-minute stream delay for the finals so nobody can feed positions to a team."
**Related:** glass-to-glass latency, stream sniping, live streaming (live video)
**Plain:** The live video is held back on purpose, so nobody can use it to cheat.
**Simple:** Reading out a rival's chess moves only after the game has moved on, so hints arrive too late.

### stream sniping
**Meaning:** Watching an opponent's live broadcast to learn their position or plans and gain an advantage against them in a game. Countermeasures include stream delay, hidden lobby codes and anonymous player names.
**Usage:** "Hide the lobby code in streamer mode, stream sniping ruined the last community night."
**Related:** stream delay, live streaming (live video), game capture vs window capture vs display capture
**Plain:** Cheating by watching another player's live video to see where they are.
**Simple:** Playing cards against someone who is sitting in front of a mirror.

### VOD track (separate archive audio)
**Meaning:** A separate audio track sent alongside a live stream and used for the saved recording instead of the live mix. Streamers use it to leave out music that could get the archive muted; it does not grant any music rights.
**Usage:** "Take the music off the VOD track so the replay isn't muted tomorrow."
**Related:** video on demand (VOD), Content ID matching, multitrack recording
**Plain:** The saved video can have different sound from the live show, for example without the background music.
**Simple:** A wedding video where the band was live in the hall but left off the copy sent to guests.

### control surface (Stream Deck, macro pad)
**Meaning:** A physical panel of programmable keys, dials or faders that triggers software actions such as changing scenes or muting a microphone. Many offer a plugin SDK so developers can show live state on the keys.
**Usage:** "Write a control surface plugin so the key turns red while the mic is live."
**Related:** obs-websocket, tally, production switcher
**Plain:** A small box of buttons that you can program to do things in your software.
**Simple:** A TV remote where you decide what every button does.

### IRL streaming (in real life streaming)
**Meaning:** Live streaming from outdoors or on the move, typically over mobile networks. Setups rely on adaptive bitrate, loss-tolerant transport and a relay that shows a fallback scene when the connection drops.
**Usage:** "For IRL streaming, send SRT to a relay so a tunnel doesn't end the broadcast."
**Related:** bonded cellular, SRT (Secure Reliable Transport), ingest server
**Plain:** Broadcasting live while walking around instead of sitting at a desk. The main challenge is a shaky mobile connection.
**Simple:** A reporter walking through a city whose studio shows a still picture whenever the signal fades.

### PTZ camera (pan-tilt-zoom camera)
**Meaning:** A camera whose direction and zoom are controlled remotely, through protocols such as VISCA, ONVIF or NDI. One operator can run several cameras and recall saved positions called presets.
**Usage:** "Map the PTZ camera presets to keys so one person can cover the whole panel."
**Related:** camera aiming, NDI, control surface
**Plain:** A camera that can turn and zoom by remote control.
**Simple:** An owl on a pole that turns its head wherever you point.

### two-PC streaming setup (dual PC streaming)
**Meaning:** A setup in which one computer runs the game and a second captures, encodes and broadcasts it, usually through a capture card or network video. It removes encoding load from the game machine but complicates audio routing.
**Usage:** "With hardware encoders this good, a two-PC streaming setup is rarely worth the extra audio headaches."
**Related:** capture card, NVENC, NDI, encoder overload
**Plain:** One computer plays the game while another handles the broadcast.
**Simple:** One person cooks while another films, so neither slows the other down.

### Content ID matching (automated copyright claims)
**Meaning:** Automated comparison of uploaded video and audio against reference files supplied by rights holders, best known from YouTube's Content ID. A match can block, monetise or track the upload, and it is separate from a legal takedown notice.
**Usage:** "The trailer got a Content ID claim because the licensed track is also in the label's reference library."
**Related:** video fingerprinting, DMCA takedown, VOD track
**Plain:** A system that checks uploads for copied music or video. The owner can then block it or earn money from it.
**Simple:** A librarian who recognises a borrowed paragraph from any book within seconds.

### DMCA takedown (notice and takedown, copyright strike)
**Meaning:** A formal notice under US copyright law asking an online service to remove allegedly infringing material. Hosts act on valid notices to keep their liability protection, and the uploader can answer with a counter-notice.
**Usage:** "We need an intake form and an audit trail for DMCA takedown requests before user uploads go live."
**Related:** Content ID matching, user-generated content requirements
**Plain:** A legal request telling a website to remove something that may have been copied without permission.
**Simple:** A shop owner asking a market to clear a stall selling copies, with the stallholder allowed to object.

### vertical video (9:16, short-form video)
**Meaning:** Video framed taller than wide, usually 9:16, for full-screen viewing on phones. Converting landscape footage requires reframing, and interface buttons cover parts of the image, so safe areas matter.
**Usage:** "Render a vertical video crop with the captions above the button area."
**Related:** aspect ratio, safe area, live clipping
**Plain:** Video made to fill a phone held upright.
**Simple:** A portrait painting instead of a landscape one: tall people fit, wide beaches do not.

### NLE (non-linear editor, video editing software)
**Meaning:** Video editing software in which clips can be placed, trimmed and rearranged in any order on a timeline without altering the source files. Examples include DaVinci Resolve, Premiere Pro and Final Cut Pro.
**Usage:** "Deliver constant frame rate files, the NLE drifts out of sync on variable frame rate recordings."
**Related:** proxy editing, EDL, variable frame rate
**Plain:** A program for cutting and arranging video in any order while the original recordings stay untouched.
**Simple:** Arranging photos in an album with removable corners instead of cutting up the negatives.

### proxy editing (proxy workflow)
**Meaning:** Editing with small, easy-to-decode copies of the footage, then relinking to the full-quality originals for grading and export. It keeps playback smooth on modest hardware, but relinking needs matching names and timecode.
**Usage:** "Generate half-resolution proxies overnight, nobody can scrub the 8K files on a laptop."
**Related:** NLE, mezzanine codec, intra-only codec, timecode
**Plain:** You edit light copies of the video, and the program swaps in the full-quality files at the end.
**Simple:** Planning furniture with cardboard cut-outs before carrying in the heavy sofa.

### J-cut and L-cut (split edit)
**Meaning:** Edits in which sound and picture change at different times. In a J-cut the next clip's audio starts before its picture; in an L-cut the previous clip's audio continues under the new picture.
**Usage:** "Use a J-cut there so we hear the engine before we see the car."
**Related:** NLE, B-roll, switcher transition
**Plain:** The sound changes a little before or after the picture, which makes the switch feel smoother.
**Simple:** Hearing the sea before you come over the hill and see it.

### B-roll (cutaway footage)
**Meaning:** Supplementary footage shown while the main audio or story continues, such as close-ups, locations or screen recordings. It illustrates the point and hides cuts in the primary footage, called A-roll.
**Usage:** "Cover the edit in the interview with B-roll of the build screen."
**Related:** J-cut and L-cut, NLE
**Plain:** Extra shots shown while someone keeps talking. They make the video richer and hide where it was cut.
**Simple:** While grandma tells the recipe, you watch her hands kneading the dough.

### EDL (edit decision list, AAF, FCPXML, timeline interchange)
**Meaning:** Files that describe an edit, meaning which clip ranges appear where, so a project can move between editing, colour and audio tools. An EDL is a simple list of cuts, while AAF and FCPXML carry more, although effects often do not survive.
**Usage:** "Export an AAF for the sound mixer and check that the clip handles are included."
**Related:** NLE, timecode, OpenTimelineIO
**Plain:** Files that tell another editing program how a video was cut together.
**Simple:** Handing over a recipe with the steps in order rather than the finished cake.

### OpenTimelineIO (OTIO)
**Meaning:** An open-source API and file format for editorial timelines, holding clips, timing, tracks, transitions and markers but not the media itself. Pipeline tools use it, with adapters, to exchange cuts between applications.
**Usage:** "Generate the rough cut as OpenTimelineIO so the editor can open it instead of a flattened MP4."
**Related:** EDL, NLE, media asset management
**Plain:** An open way to store the plan of an edited video so that different programs can read it.
**Simple:** Sheet music any orchestra can play, with no recording included.
