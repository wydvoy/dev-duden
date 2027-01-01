# Web graphics and media

Drawing, 3D, images and video in the browser.

### WebGL
**Meaning:** A JavaScript API for drawing 2D and 3D graphics on a canvas using the graphics card, with shaders written in GLSL. Web developers use it for product viewers, maps and visual effects, often through libraries such as three.js.
**Usage:** "The 3D product viewer uses WebGL, so show a static image if the context can't be created."
**Related:** canvas, shader, three.js, WebGPU
**Plain:** WebGL lets a web page draw fast 3D pictures using the graphics chip, without installing anything.
**Simple:** A furniture shop page where you drag a chair around and view it from every side.

### WebGPU
**Meaning:** A newer browser API for the graphics card, with shaders written in WGSL. It supports both drawing and general computation, such as running machine learning models in the page, with less overhead than WebGL. Check support and offer a fallback.
**Usage:** "Feature-detect WebGPU and fall back to WebGL on browsers that don't have it."
**Related:** WebGL, compute shader, WGSL, feature detection
**Plain:** It is a newer way for websites to use the graphics chip, both for pictures and for heavy calculations. GPU means graphics processing unit.
**Simple:** A photo editing site applies a filter to millions of dots at once on your graphics chip instead of one after another.

### WebAssembly (Wasm)
**Meaning:** A compact binary format that browsers run at near native speed, compiled from languages such as C++ or Rust. Web apps use it for heavy work like image processing and call it from JavaScript, which still handles most page interaction.
**Usage:** "Compile the image codec to Wasm and run it in a web worker so the page stays responsive."
**Related:** JavaScript, web worker, Emscripten, Rust
**Plain:** It lets programs written in other languages run fast inside a web page.
**Simple:** A video converter that once needed installing now does its work right in your browser tab.

### 2D canvas context (getContext)
**Meaning:** The object returned by canvas.getContext("2d"), which holds the drawing commands and state for a canvas, such as fillRect, drawImage and the current color. What you draw becomes pixels, so shapes can't be clicked or restyled separately.
**Usage:** "Get the 2D context once, then clear and redraw the chart whenever the data changes."
**Related:** canvas, drawImage, requestAnimationFrame, SVG
**Plain:** It is the set of pens and paints a web page uses to draw on a blank area.
**Simple:** Painting on paper: once a red circle is there you can't pick it up and move it, you paint the sheet again.

### canvas blurry on high-DPI screens (devicePixelRatio)
**Meaning:** A canvas looks soft when its pixel buffer is smaller than the screen area it covers. Multiply the width and height attributes by window.devicePixelRatio, keep the CSS size unchanged and scale the drawing context to match.
**Usage:** "The chart text is fuzzy on the laptop screen, we never accounted for devicePixelRatio."
**Related:** canvas, CSS pixel, retina display, scale
**Plain:** Sharp screens pack more tiny dots into the same space. A drawing made with too few dots gets stretched and looks smudged.
**Simple:** A small photo blown up to poster size looks mushy. Print it with more detail and it stays crisp.

### tainted canvas
**Meaning:** A canvas that has had a cross-origin image or video drawn onto it without CORS permission. It still displays, but reading pixels with getImageData or exporting with toDataURL throws a security error. Serve the file with CORS headers and set crossorigin.
**Usage:** "Export fails because the avatar from the other domain taints the canvas."
**Related:** CORS, crossorigin attribute, toDataURL, same-origin policy
**Plain:** After drawing a picture borrowed from another website, the page may show it but is not allowed to copy the result out.
**Simple:** A collage with a picture on loan: you may hang it up, but you aren't allowed to photocopy the whole collage.

### Konva and PixiJS (canvas libraries)
**Meaning:** JavaScript libraries that add objects, events and animation on top of canvas drawing. Konva is a 2D canvas library suited to editors with draggable shapes, PixiJS is a fast renderer using the graphics card, suited to many moving sprites.
**Usage:** "For the drag-and-drop seating plan use Konva, we don't need thousands of sprites."
**Related:** canvas, sprite, WebGL, event handling
**Plain:** These are ready-made tools that make it easier to build moving and clickable drawings on a web page.
**Simple:** A seating plan where you drag tables around: the library remembers where each table is, so you don't have to.

### Lottie
**Meaning:** A format and set of players for vector animations stored as JSON, typically exported from design tools such as After Effects. On websites it gives scalable, controllable animations, often smaller than video, though complex ones can tax the processor.
**Usage:** "The designer sent a Lottie file for the success checkmark, play it once after submit."
**Related:** SVG, vector graphics, animation, JSON
**Plain:** It lets a designer's animation play on a website and stay sharp at any size.
**Simple:** Sheet music instead of a recording: the file describes the movements, and the page performs them.

### animated GIF and video loop
**Meaning:** Two ways to show short motion. GIF is limited to 256 colors per frame and gets large quickly, while a muted, looping, autoplaying MP4 or WebM video looks better at a fraction of the size.
**Usage:** "Replace that huge GIF with a muted looping video, it's most of the page weight."
**Related:** MP4, WebM, autoplay policy, page weight
**Plain:** A GIF is an old moving-picture format. A short silent video that repeats usually does the same job with much less data.
**Simple:** Redrawing the whole page of a flip book each time takes far more ink than noting only what moved.

### JPEG and PNG (raster images)
**Meaning:** Raster formats store pictures as pixels. JPEG compresses photos with some loss and has no transparency, PNG is lossless, supports transparency and suits screenshots and sharp edges. Logos and icons are usually better as vector SVG.
**Usage:** "Don't save the photo as PNG, it's five times bigger than the JPEG for no visible gain."
**Related:** SVG, WebP, AVIF, image compression
**Plain:** These are two common picture files made of tiny colored dots. JPEG suits photos, PNG suits crisp graphics.
**Simple:** A holiday photo goes in as JPEG, a screenshot with small text as PNG so the letters stay sharp.

### JPEG XL
**Meaning:** A newer image format offering good compression, a lossless mode and lossless recompression of existing JPEGs. Several major browsers now display it, but older versions and some other browsers don't, so sites offer it in a picture element with a widely supported fallback.
**Usage:** "We can offer JPEG XL in the picture element, but keep the JPEG for everyone else."
**Related:** AVIF, WebP, picture element, fallback
**Plain:** It is a newer kind of picture file that can be smaller at the same quality, but not every browser can open it.
**Simple:** A better new plug that not every socket takes yet, so you still pack the old one.

### image placeholder (blur-up, LQIP)
**Meaning:** A tiny, blurred or plain preview shown in the space of an image while the full file loads. LQIP means low quality image placeholder. It makes the page feel faster, and reserving the right size also prevents layout shifts.
**Usage:** "Inline a tiny blurred version so the gallery doesn't look empty on slow connections."
**Related:** lazy loading, layout shift, perceived performance, skeleton screen
**Plain:** A rough, fuzzy version of a picture appears first and then sharpens.
**Simple:** A painter's quick color sketch hangs in the frame until the finished painting arrives.

### image optimization component (next/image)
**Meaning:** A framework component, such as next/image in Next.js, that serves resized pictures in modern formats, lazy loads them by default and reserves their space. You still give it correct dimensions or sizes, and mark the main above-the-fold image to load early.
**Usage:** "Use next/image with a sizes value, otherwise phones download the desktop-width picture."
**Related:** srcset, lazy loading, layout shift, LCP
**Plain:** It is a building block that automatically prepares each picture to fit the visitor's screen and load at a sensible time.
**Simple:** A photo lab that prints each picture in wallet size or poster size depending on the frame you bring.

### autoplay policy
**Meaning:** Browser rules that limit media from starting by itself. Muted video is usually allowed, playback with sound generally needs a user gesture or prior engagement. The play() call returns a promise that rejects when blocked, so handle it.
**Usage:** "The intro doesn't start because it has sound, mute it and add an unmute button."
**Related:** muted attribute, user gesture, video element, promise
**Plain:** Browsers stop websites from suddenly playing loud videos until you show you want it.
**Simple:** A stranger may wave through your window, but needs an invitation before shouting in your living room.

### video poster image
**Meaning:** The picture a video element shows before playback starts, set with the poster attribute. Choose a representative frame at the right size, since a large video can be the biggest visible content and affect loading scores.
**Usage:** "Set a poster so visitors don't stare at a black box before pressing play."
**Related:** video element, LCP, preload, thumbnail
**Plain:** It is the still picture you see on a video before it starts.
**Simple:** The cover of a book, shown until someone opens it.

### HLS in the browser (hls.js)
**Meaning:** HTTP Live Streaming splits video into small segments listed in playlists, so the player can adapt quality to the connection. Safari and newer Chromium browsers play it natively. Elsewhere, sites use the hls.js library, which feeds segments through Media Source Extensions.
**Usage:** "The live stream plays in Safari but not in Firefox, add hls.js."
**Related:** Media Source Extensions, adaptive bitrate streaming, playlist, CDN
**Plain:** HLS (HTTP Live Streaming) sends video in short pieces, switching to lower quality when your internet gets slow.
**Simple:** A long story delivered chapter by chapter, with a thinner pocket edition of the next one when your mailbox is small.

### Media Source Extensions (MSE)
**Meaning:** A browser API that lets JavaScript hand media segments to a video or audio element through buffers, instead of pointing it at one file. Streaming players build adaptive quality and live playback on it.
**Usage:** "The player appends segments to the MSE buffer and removes old ones so memory doesn't grow."
**Related:** HLS, DASH, SourceBuffer, adaptive bitrate streaming
**Plain:** It lets a web page feed a video player piece by piece while the video is playing.
**Simple:** Keeping a fire going by adding one log at a time instead of stacking the whole woodpile at once.

### Encrypted Media Extensions (EME)
**Meaning:** A browser API that connects a web video player to a content decryption module for copy-protected video. The page passes license messages between the module and a license server, and page scripts don't handle the protected frames. It is how DRM works on the web.
**Usage:** "The trailer plays but the paid film doesn't, check the EME license request."
**Related:** DRM, license server, Media Source Extensions, content decryption module
**Plain:** It lets streaming sites play protected films that can't simply be copied. DRM means digital rights management.
**Simple:** A film in a locked can, with the key passed straight to the projector so the audience never holds it.

### WebCodecs
**Meaning:** A low-level browser API giving JavaScript direct access to video and audio encoders and decoders, frame by frame. Web video editors and real-time apps use it. It doesn't read or write container files such as MP4, a library does that.
**Usage:** "Use WebCodecs to decode frames for the timeline preview, and a muxing library to write the MP4."
**Related:** codec, video frame, web worker, WebAssembly
**Plain:** It lets a website take video apart into single pictures and put it together again quickly.
**Simple:** An online clip editor pulls single pictures out of your video to fill the thumbnail strip without playing it through.

### getUserMedia (camera and microphone access)
**Meaning:** The browser function navigator.mediaDevices.getUserMedia, which asks the user for permission and returns a live stream from camera or microphone. It works only in secure contexts, and you should stop the tracks when finished so the device turns off.
**Usage:** "Handle the case where the user denies getUserMedia, right now the page just stays blank."
**Related:** MediaStream, permissions, secure context, WebRTC
**Plain:** This is how a website asks to use your camera or microphone. You can say no.
**Simple:** A video call page shows a prompt, and only after you click allow does your camera light come on.

### getDisplayMedia (screen sharing)
**Meaning:** The browser function navigator.mediaDevices.getDisplayMedia, which lets the user pick a screen, window or tab and returns it as a video stream. It needs a user action and asks every time, and the page can't choose the source itself.
**Usage:** "Call getDisplayMedia from the share button click, it fails if you call it on page load."
**Related:** getUserMedia, WebRTC, MediaStream, permissions
**Plain:** It is what lets a website share your screen, after you choose exactly what to show.
**Simple:** In an online meeting you pick the slideshow window, and your private chat window stays unseen.

### MediaRecorder
**Meaning:** A browser API that records a media stream, such as microphone, camera, screen or canvas, and delivers the result in chunks you can join into a file. Supported formats differ between browsers, so check with isTypeSupported.
**Usage:** "The voice message records fine, but Safari produces a different format than we expected."
**Related:** getUserMedia, Blob, MediaStream, codec
**Plain:** It lets a web page record sound or video and keep it as a file.
**Simple:** The voice memo button in a web chat: press, talk, stop, and a clip is ready to send.

### Picture-in-Picture
**Meaning:** A browser feature that moves a video into a small window floating above other windows, so people keep watching while doing something else. Pages can request it from a user action, and a newer API allows custom content in such a window where supported.
**Usage:** "Add a Picture-in-Picture button to the course player so students can take notes."
**Related:** video element, Fullscreen API, media controls, user gesture
**Plain:** The video shrinks into a little window that stays on top while you use other things.
**Simple:** A small TV propped in the corner of your desk while you answer emails.

### Fullscreen API
**Meaning:** A browser API that shows an element, such as a video, game or presentation, filling the whole screen. It must be started by a user action with requestFullscreen(), the user can always leave, and support on some phones is limited.
**Usage:** "Request fullscreen on the player container, not the video, so our custom controls stay visible."
**Related:** user gesture, video element, Picture-in-Picture, CSS pseudo-class
**Plain:** It lets a website use your entire screen for one thing, hiding the browser's own bars.
**Simple:** Pushing everything off a table to spread out one large map.

### subtitles track (WebVTT)
**Meaning:** A text file in WebVTT format with timed cues, attached to a video with a track element, that the browser shows in sync as subtitles or captions. It helps deaf and hard of hearing users and anyone watching without sound.
**Usage:** "Upload a VTT file per language and add one track element for each."
**Related:** captions, track element, accessibility, video element
**Plain:** It is a list of lines with times, so the right words appear on the video at the right moment.
**Simple:** A script where every line says "show at second 12, hide at second 15".

### Web Speech API
**Meaning:** A browser API with two parts: speech recognition, which turns spoken words into text, and speech synthesis, which reads text aloud. Synthesis is widely supported, recognition much less, and it may send audio to a remote service.
**Usage:** "The read-aloud button uses speech synthesis, but hide voice search where recognition isn't available."
**Related:** speech synthesis, speech recognition, accessibility, feature detection
**Plain:** It lets a web page speak text out loud and, in some browsers, understand what you say.
**Simple:** A language learning site says a word aloud, then listens while you try to repeat it.

### WebXR
**Meaning:** A browser API for virtual and augmented reality on headsets and supporting phones. It provides head and controller positions and a way to render each eye's view, usually through WebGL and a library such as three.js. Support varies, so provide a flat view.
**Usage:** "Offer the Enter VR button only if WebXR reports that immersive sessions are supported."
**Related:** WebGL, three.js, virtual reality, augmented reality
**Plain:** It lets a website work with VR (virtual reality) headsets or place virtual objects in your camera view.
**Simple:** A museum's web page where you put on a headset and walk around a statue.

### sprite animation on the web (steps())
**Meaning:** Animating by showing frames from one image, the sprite sheet, in turn. In CSS you shift the background position and use the steps() timing function so it jumps from frame to frame instead of sliding.
**Usage:** "Use steps(8) for the loading mascot, otherwise you see it sliding between frames."
**Related:** sprite sheet, CSS animation, background-position, keyframes
**Plain:** One picture holds many drawings of a movement, and the page shows them one after another so it seems to move.
**Simple:** A comic strip viewed through a window one panel wide, jumping panel by panel so the figure walks.

### particle effect on a website (tsParticles)
**Meaning:** Many small moving elements, such as dots, snow or confetti, drawn as decoration, often on a canvas with a library such as tsParticles. It costs processor time and battery, so keep counts low and respect reduced motion settings.
**Usage:** "The confetti is fine, but pause the background particles for people who prefer reduced motion."
**Related:** canvas, prefers-reduced-motion, requestAnimationFrame, animation
**Plain:** These are the little floating dots or falling confetti some websites show for decoration.
**Simple:** Confetti at a party looks great for a moment, and someone pays for every piece when sweeping.

### fps (frame rate, jank)
**Meaning:** Frames per second is how often the page is redrawn. At 60 fps there are about 16 milliseconds per frame, and long JavaScript tasks or costly layout make frames miss, which users see as stutter called jank.
**Usage:** "Scrolling drops well below 60 fps because that scroll handler forces a layout every time."
**Related:** requestAnimationFrame, long task, main thread, layout thrashing
**Plain:** It counts how many pictures per second the screen shows. When some are late, movement looks jerky.
**Simple:** A film reel where a few frames stick: the actor's walk suddenly stutters.

### Mapbox, Leaflet and Google Maps embed
**Meaning:** Common ways to put interactive maps on a site. Leaflet is a lightweight open source library that needs a tile source, Mapbox offers hosted maps and a rendering library, and Google Maps can be embedded by iframe or API. Check terms, pricing and privacy.
**Usage:** "For a simple store locator, Leaflet with a tile provider is plenty."
**Related:** map tiles, iframe, geolocation, API key
**Plain:** These are ready-made tools for showing a map you can drag and zoom on a website.
**Simple:** A restaurant's contact page with a map you can zoom into to find the entrance.

### QR code generation
**Meaning:** Producing a square barcode that phone cameras can read, usually encoding a URL, Wi-Fi details or a ticket. Web apps generate it with a library on server or client as SVG or PNG. Keep enough contrast and a quiet margin.
**Usage:** "Generate the ticket QR code as SVG so it prints sharply."
**Related:** URL, SVG, error correction, deep link
**Plain:** A website can create those square patterns you scan with your phone camera to open a link.
**Simple:** A card on the table shows a square, you point your phone at it, and the menu page opens.

### PDF in the browser (PDF.js)
**Meaning:** Showing or creating PDF files in a web app. Browsers have built-in viewers, PDF.js renders PDFs with JavaScript when you need your own viewer, and creating them takes a PDF library or server-side rendering of HTML.
**Usage:** "Use PDF.js so the contract preview looks the same and we can add a signature box."
**Related:** canvas, Blob, Content-Disposition, print stylesheet
**Plain:** PDF (Portable Document Format) files can be shown or made right on a website, for things like invoices.
**Simple:** A shop page shows your invoice and lets you save it as a file that looks the same everywhere.

### Web Bluetooth, WebUSB and Web Serial
**Meaning:** Browser APIs that let a page talk to hardware the user picks: Bluetooth Low Energy devices, USB devices or serial ports. They need HTTPS and a user action, and support differs between browsers, so check before relying on them.
**Usage:** "The firmware updater runs in the browser over Web Serial, so there's no separate flashing tool to install."
**Related:** secure context, permissions, Bluetooth Low Energy, feature detection
**Plain:** These let some websites connect to gadgets such as a heart rate strap or a small circuit board, after you choose the device.
**Simple:** You plug a small hobby circuit board into your laptop, pick it from a list on a web page, and the page loads a new program onto it.

### Gamepad API
**Meaning:** A browser API that reports connected game controllers and the state of their buttons and sticks. Pages typically read it once per animation frame. A controller often appears only after the user presses a button on it.
**Usage:** "Poll the Gamepad API inside requestAnimationFrame and ignore small stick values as a dead zone."
**Related:** requestAnimationFrame, dead zone, input events, canvas
**Plain:** It lets games on websites be played with a game controller.
**Simple:** Plug a controller into your laptop, press a button, and the browser game's character starts to move.

### Screen Wake Lock API
**Meaning:** A browser API that asks the device to keep the screen from dimming or locking while a page is in use, such as a recipe or ticket view. The lock is released when the tab is hidden, so request it again on return.
**Usage:** "Request a wake lock on the recipe page so the screen doesn't turn off mid-cooking."
**Related:** visibility change, secure context, feature detection, battery
**Plain:** It lets a website keep your phone's screen on while you are still reading or following along.
**Simple:** A cooking page stays lit on the counter, so you don't have to tap it with floury fingers.
