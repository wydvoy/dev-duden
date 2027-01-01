# Images and display

Image formats, screens and display terms.

### still image
**Meaning:** A single picture with no timeline. In video work it serves as poster, thumbnail, overlay, slate or a photo upload, and an encoder that receives one has to repeat it for a set duration to turn it into video.
**Usage:** "Loop the still image for ten seconds and mix it with the intro jingle."
**Related:** poster frame (video poster), thumbnail, image sequence, frame (video frame)
**Plain:** An ordinary picture that doesn't move, like a photo.
**Simple:** A paused moment you could print and hang on the wall.

### JPEG
**Meaning:** The common lossy format for photos. It converts color into brightness and color parts, transforms 8x8 pixel blocks and discards fine detail. It has no transparency, and heavy or repeated saving shows blocks and halos around sharp edges.
**Usage:** "Export the thumbnail as JPEG, but keep the text layer in the project, resaving blurs it."
**Related:** JPEG quality setting, progressive JPEG, PNG, WebP
**Plain:** The usual file type for photos. It makes files much smaller by throwing away detail the eye hardly notices.
**Simple:** Summarizing a landscape painting square by square: the big shapes survive, and some fine brush strokes are lost.

### progressive JPEG
**Meaning:** A JPEG whose data is ordered in several passes, coarse first and detail later, so a browser can show the whole picture blurry and then sharpen it while loading. The final image matches an ordinary JPEG of the same data, and the file is often slightly smaller.
**Usage:** "Save the hero shot as progressive JPEG so slow connections don't see it paint top to bottom."
**Related:** JPEG, BlurHash and LQIP (image placeholder), image resizing service (image CDN)
**Plain:** A photo that appears fuzzy all at once and becomes clear as the rest arrives.
**Simple:** A painter who first roughs in the whole scene and then adds detail, instead of finishing one strip at a time.

### JPEG quality setting
**Meaning:** The number an encoder uses to decide how strongly to quantize, usually on a scale up to 100. Lower values give smaller files with more blocking and ringing. Scales differ between programs, and the top value is still not lossless.
**Usage:** "Drop the JPEG quality setting to 80, nobody will see the difference and the file halves."
**Related:** JPEG, progressive JPEG, sharpening (unsharp mask)
**Plain:** A dial between a small file and a clean-looking picture.
**Simple:** Squeezing a sleeping bag into its sack: push harder and it takes less room but comes out more creased.

### PNG
**Meaning:** A lossless raster format with optional full alpha transparency. It suits logos, overlays, screenshots and text, where edges must stay crisp, and is a poor fit for photos because the files grow large.
**Usage:** "Send the watermark as PNG with transparency, the JPEG has a white box around it."
**Related:** APNG (animated PNG), JPEG, premultiplied alpha, indexed color (color palette image)
**Plain:** A picture file that keeps every dot exactly and can have see-through areas.
**Simple:** A clear plastic sticker: the logo is sharp, and whatever is underneath shows around it.

### GIF
**Meaning:** An old image format limited to 256 colors per frame with on or off transparency, best known for short looping animations. It compresses video-like motion very poorly, so a few seconds can weigh many megabytes.
**Usage:** "That GIF in the readme is 30 MB, record it as a short video instead."
**Related:** GIF to video conversion, APNG (animated PNG), indexed color (color palette image), WebP
**Plain:** A picture format that can move in a loop, with few colors and surprisingly big files.
**Simple:** A flip book painted with a small box of crayons: fun to watch, but every page has to be kept.

### GIF to video conversion
**Meaning:** Replacing an animated GIF with a muted, looping MP4 or WebM file, which is usually many times smaller and decodes more efficiently. On the web the video element gets autoplay, loop, muted and playsinline so it behaves like the GIF.
**Usage:** "Do the GIF to video conversion in the upload pipeline and save most of that bandwidth."
**Related:** GIF, animated preview (hover preview), FFmpeg stream specifier (-c:v, -c:a)
**Plain:** Turning a bulky moving picture into a short silent video that looks the same and loads far faster.
**Simple:** Swapping a thick stack of flip book pages for one small film clip showing the same jump.

### APNG (animated PNG)
**Meaning:** An extension of PNG that adds animation frames with full color and alpha transparency. Current browsers play it, and viewers without support show the first frame. It is lossless, so it suits small UI animations and stickers more than video footage.
**Usage:** "Use APNG for the animated badge, GIF gives it ugly jagged edges."
**Related:** PNG, GIF, WebP
**Plain:** A moving version of the PNG picture format, with smooth see-through edges and all the colors.
**Simple:** A flip book drawn on clear film in full paint, so it can sit on any background.

### WebP
**Meaning:** An image format from Google, based on VP8 video coding for lossy mode, that also offers lossless compression, transparency and animation. Files are often smaller than comparable JPEG or PNG, and current browsers support it.
**Usage:** "Have the image service return WebP when the browser accepts it."
**Related:** AVIF, JPEG, PNG, image resizing service (image CDN)
**Plain:** A newer picture format for websites that usually makes files smaller than the old ones.
**Simple:** A collapsible box that holds the same things as a rigid one but takes less room in the truck.

### AVIF
**Meaning:** An image format that stores AV1-coded pictures in the HEIF container. It supports high bit depth, HDR, wide color and transparency and often beats JPEG and WebP on size, but encoding is slow and very low bitrates smooth away texture.
**Usage:** "Generate AVIF for the big banners and keep a JPEG fallback."
**Related:** HEIC and HEIF, WebP, JPEG XL, HDR-capable display (peak brightness)
**Plain:** A modern picture format that makes very small files and can show brighter, richer colors.
**Simple:** A vacuum storage bag: it shrinks the bundle a lot, takes longer to pack, and may flatten the fluffy parts.

### HEIC and HEIF
**Meaning:** HEIF is a container for images and image sequences, and HEIC is its common variant with HEVC compression, used by iPhone cameras. Browser and software support is uneven, so upload pipelines often convert to JPEG or another web format.
**Usage:** "Half the profile uploads are HEIC and the web viewer shows nothing, convert on ingest."
**Related:** AVIF, JPEG, EXIF, image orientation (EXIF rotation, rotation metadata)
**Plain:** The photo format many iPhones use. It saves space, but some programs and websites can't open it.
**Simple:** A neat new plug that fits your own phone but needs an adapter at a friend's house.

### JPEG XL
**Meaning:** A newer image format offering lossy and lossless compression, HDR, progressive loading and the ability to repack existing JPEG files smaller and restore them bit for bit. Browser support came late and isn't universal, so web delivery needs a fallback.
**Usage:** "Archive the originals as JPEG XL, but keep a JPEG fallback on the site for browsers that lack it."
**Related:** JPEG, AVIF, progressive JPEG
**Plain:** A modern successor to the photo format JPEG. It can shrink old photos without losing anything, but not every browser can show it.
**Simple:** Refolding a packed suitcase more cleverly: it takes less space, and unfolding gives back exactly the same clothes.

### JPEG 2000
**Meaning:** An image codec based on wavelet transforms, with lossy and lossless modes and scalable resolution. Browsers largely ignore it, but it is the picture format inside digital cinema packages and is used in archives, broadcast contribution and medical imaging.
**Usage:** "The DCP encode is slow because every frame becomes its own JPEG 2000 image."
**Related:** DCP (Digital Cinema Package), DPX, TIFF, mezzanine file
**Plain:** A high-quality relative of JPEG used mainly by cinemas and archives, not websites.
**Simple:** Professional film reels versus a home video: excellent, but you won't meet them in everyday life.

### TIFF
**Meaning:** A flexible raster container that can hold high bit depths, several color models, layers or pages and either no, lossless or lossy compression. It is common for scans, print and archive masters, and browsers generally don't display it.
**Usage:** "Keep the scan as 16-bit TIFF and export web copies from it."
**Related:** DPX, OpenEXR (EXR), PNG, ICC profile
**Plain:** A roomy picture format that keeps top quality, used for scanning and printing. The files are big.
**Simple:** The archival folder where the photo lab keeps your print flat and untouched.

### BMP
**Meaning:** A simple Windows bitmap format that stores pixels with little or no compression. It is easy to read and write, which suits quick debugging dumps, but files are large and it's rarely used for delivery.
**Usage:** "Dump the decoded frame as BMP so we can see whether the colors are wrong before scaling."
**Related:** PNG, TIFF, stride (pitch, line size)
**Plain:** An old, plain picture format that writes down every dot one by one, making big files.
**Simple:** Writing "white, white, white, white" a thousand times instead of saying "a thousand white".

### SVG in video workflows
**Meaning:** Vector graphics such as logos and titles prepared as SVG, which must be rasterized to pixels at the target size before most video tools can composite them. Render one image per output resolution and check fonts, which may be substituted on the render machine.
**Usage:** "Rasterize the SVG logo at each ladder height instead of scaling up one small PNG."
**Related:** raster image vs vector image, PNG, premultiplied alpha
**Plain:** SVG, scalable vector graphics, describes shapes that can be any size. Before it goes onto video it has to be turned into dots.
**Simple:** A dress pattern can be cut in any size, but you must sew the actual dress before anyone can wear it.

### OpenEXR (EXR)
**Meaning:** A high dynamic range image format from visual effects work that stores floating-point color, usually linear light, with multiple channels such as depth and mattes. Each frame is typically one file, and it needs a color transform before viewing.
**Usage:** "The EXR renders look flat and dark because nobody applied the view transform."
**Related:** DPX, image sequence, TIFF, DCI-P3 (digital cinema color space)
**Plain:** A picture format used in film effects that records a huge range from deep shadow to blazing light.
**Simple:** A recording that captures both a whisper and a jet engine accurately, so the volume can be chosen later.

### DPX
**Meaning:** A film post-production format that stores one usually uncompressed frame per file, often in 10-bit with log or printing density values from film scans. Sequences take enormous storage and fast disks, and need the right color interpretation.
**Usage:** "The scanner delivered DPX, set the input as log before you grade it."
**Related:** image sequence, OpenEXR (EXR), mezzanine file, TIFF
**Plain:** A format for movie film scanned into a computer, one large picture file for every frame.
**Simple:** Photographing every page of a huge old manuscript separately, at full detail, with nothing squeezed.

### image sequence
**Meaning:** Video kept as consecutively numbered still files, one per frame, with audio and frame rate stored elsewhere. A crashed render can resume at the missing frame and single frames can be replaced, at the price of many files.
**Usage:** "Render to an image sequence so a crash at frame 900 doesn't cost us the first 899."
**Related:** OpenEXR (EXR), DPX, frame (video frame), render (video export)
**Plain:** A film saved as a pile of numbered pictures instead of one video file.
**Simple:** A comic drawn one panel per sheet: redo a single sheet without touching the rest.

### raster image vs vector image
**Meaning:** A raster image is a fixed grid of pixels and turns soft or blocky when enlarged. A vector image describes shapes and curves that are redrawn sharp at any size. Photos and video frames are raster, logos and diagrams are often vector.
**Usage:** "Ask design for the vector logo, the raster one falls apart on the 4K end card."
**Related:** SVG in video workflows, pixel, lanczos, bicubic and bilinear scaling
**Plain:** One kind of picture is made of colored dots, the other of drawing instructions that stay sharp however big you make it.
**Simple:** A cross-stitch has a fixed number of stitches. A recipe for drawing a circle works on a napkin or a billboard.

### DPI and PPI (image density)
**Meaning:** Dots or pixels per inch, describing how densely pixels are printed or packed on a screen. The value stored in an image file only guides printing. For video, only the pixel dimensions matter, so a 72 or 300 DPI tag changes nothing.
**Usage:** "Stop asking for 300 DPI thumbnails, just send 1280x720 pixels."
**Related:** resolution (video resolution), pixel, raster image vs vector image
**Plain:** How many dots fit into an inch on paper or a screen. Videos don't care about it, only about how many dots there are in total.
**Simple:** The same hundred tiles can cover a small table tightly or a floor with wide gaps. It's still a hundred tiles.

### indexed color (color palette image)
**Meaning:** Storing each pixel as a number pointing into a small table of colors instead of as a full color value. GIF and palette PNG work this way. Files shrink for flat graphics, while gradients show banding or dither noise.
**Usage:** "Generate a palette from the clip first, indexed color with a default palette makes the GIF look muddy."
**Related:** GIF, PNG, GIF to video conversion
**Plain:** The picture uses a short list of colors, and each dot just says which number on the list it is.
**Simple:** Paint by numbers with a limited set of pots.

### EXIF
**Meaning:** Metadata embedded in photo files by cameras and phones, such as capture time, exposure settings, device model, orientation and sometimes GPS position. Upload services usually read what they need and strip location data before publishing copies.
**Usage:** "Strip EXIF on upload, we're leaking users' home coordinates in their avatars."
**Related:** image orientation (EXIF rotation, rotation metadata), metadata (media metadata), HEIC and HEIF
**Plain:** Hidden notes inside a photo saying when and how it was taken, and sometimes where. EXIF stands for exchangeable image file format.
**Simple:** The writing on the back of an old print: date, place and who held the camera, which you may not want to hand to strangers.

### image orientation (EXIF rotation, rotation metadata)
**Meaning:** A flag saying how a photo or video should be turned for display, while the stored pixels stay as the sensor captured them. Software that ignores it, or applies it twice, shows media sideways or upside down.
**Usage:** "The clip is portrait on the phone but sideways in our player, apply the rotation metadata when transcoding."
**Related:** EXIF, metadata (media metadata), aspect ratio cropping (smart crop)
**Plain:** A hidden note telling the screen "turn me this way up".
**Simple:** A "this side up" arrow on a parcel: the contents weren't moved, so whoever ignores the arrow gets them sideways.

### ICC profile
**Meaning:** A standard description of how a device or color space maps its numbers to real colors. Embedded in images, it lets viewers convert correctly. Stripping a wide-gamut profile during resizing, without converting first, makes photos look dull or shifted.
**Usage:** "The resized photos look washed out, the service drops the ICC profile without converting to sRGB."
**Related:** DCI-P3 (digital cinema color space), EXIF, image resizing service (image CDN)
**Plain:** A small guide inside a picture that says what its color numbers really look like. ICC is the International Color Consortium.
**Simple:** A recipe saying whether "one cup" means a teacup or a mug, so the dish comes out the same in another kitchen.

### premultiplied alpha
**Meaning:** Storing each color channel already multiplied by the pixel's opacity, which makes blending and filtering simpler and cleaner. Treating premultiplied data as straight, or the reverse, gives dark or bright fringes around semi-transparent edges.
**Usage:** "The lower third has a black outline, the compositor reads premultiplied alpha as straight."
**Related:** PNG, SVG in video workflows, lanczos, bicubic and bilinear scaling
**Plain:** A way of saving see-through pictures where the colors are already faded to match how transparent each dot is. Mixing up the two ways leaves ugly edges.
**Simple:** Juice already diluted versus concentrate: add water to the diluted one again and it comes out wrong.

### lanczos, bicubic and bilinear scaling
**Meaning:** Filters that compute new pixel values when resizing. Bilinear is fast and soft, bicubic is a common sharper middle ground, and Lanczos keeps more detail but can leave faint halos near hard edges. FFmpeg's scale filter lets you choose.
**Usage:** "Use lanczos for the downscale, bilinear makes the subtitles in the picture mushy."
**Related:** sharpening (unsharp mask), resolution (video resolution), image resizing service (image CDN)
**Plain:** Different methods for making a picture bigger or smaller, each balancing speed against sharpness.
**Simple:** Redrawing a map smaller: a quick sketch blurs the streets, a careful one keeps them crisp but takes longer.

### image resizing service (image CDN)
**Meaning:** A server or CDN feature that creates image variants on request, choosing size, crop, quality and format from URL parameters and browser headers, then caches them. It replaces generating every size at upload, and needs limits or signed URLs against abuse.
**Usage:** "Request the poster at 640 wide from the image CDN instead of shipping the 4K original."
**Related:** cache (media cache), WebP, aspect ratio cropping (smart crop), thumbnail
**Plain:** A service that hands each device a picture in the right size and type, made from one original. CDN means content delivery network.
**Simple:** A print kiosk that keeps your one photo and prints a wallet size or a poster when someone asks.

### thumbnail
**Meaning:** A small preview picture representing a video in lists, search and recommendations. Creators design it for clicks, so it must read at phone size with few elements, while services generate default candidates from frames and serve several sizes.
**Usage:** "The thumbnail text is unreadable on a phone, use three words at most."
**Related:** click-through rate (thumbnail CTR), poster frame (video poster), contact sheet
**Plain:** The little picture you see before clicking a video.
**Simple:** A book cover on a shelf: you decide in a second whether to pick it up.

### poster frame (video poster)
**Meaning:** The image shown in a player before playback starts, often a chosen frame or a designed picture. In HTML it is set with the poster attribute on the video element, so visitors don't face a black box while nothing has loaded.
**Usage:** "Set a poster frame, the embed is just a black rectangle until you press play."
**Related:** thumbnail, preload attribute (none, metadata, auto), still image
**Plain:** The picture you see in the video box before pressing play.
**Simple:** A theater curtain with the show's artwork on it, there until the performance begins.

### animated preview (hover preview)
**Meaning:** A short muted loop or series of frames that plays when a pointer rests on a thumbnail. It is generated ahead of time as a tiny video or animated image and loaded only on demand, so listing pages stay light.
**Usage:** "Load the hover preview on mouseenter, not for all fifty cards at once."
**Related:** thumbnail, GIF to video conversion, contact sheet
**Plain:** A few seconds of silent video that start playing when you point at a video's picture.
**Simple:** Flipping quickly through a magazine in the shop before deciding to buy it.

### contact sheet
**Meaning:** One image holding a grid of small frames sampled across a video, often with timestamps. It gives a quick overview for review and quality checks, and a related sprite sheet supplies the previews shown while scrubbing a player timeline.
**Usage:** "Make a contact sheet per upload so moderators can scan it without playing the whole file."
**Related:** thumbnail, scrubbing, animated preview (hover preview), image sequence
**Plain:** A single page of tiny snapshots showing what happens all through a video.
**Simple:** The old photo lab sheet with every shot of a film roll printed small, side by side.

### BlurHash and LQIP (image placeholder)
**Meaning:** Ways of showing a rough stand-in while the real image loads. LQIP, low-quality image placeholder, is a tiny blurry version of the picture. BlurHash encodes a blur as a short text string that the app decodes into a soft preview.
**Usage:** "Store the BlurHash with the record so cards have color before the posters arrive."
**Related:** progressive JPEG, thumbnail, image resizing service (image CDN)
**Plain:** A fuzzy patch of the right colors that fills the space until the sharp picture shows up.
**Simple:** A dust sheet in roughly the shape and color of the sofa, until the real one is uncovered.

### sharpening (unsharp mask)
**Meaning:** Boosting contrast along edges so a picture looks crisper, classically by subtracting a blurred copy to find detail and adding some back. Often applied after downscaling. Too much causes halos and amplifies noise, which then costs bitrate.
**Usage:** "Back off the unsharp mask, the encoder is wasting bits on the grain it exaggerated."
**Related:** lanczos, bicubic and bilinear scaling, JPEG quality setting, compression (media compression)
**Plain:** Making outlines stand out so the picture seems clearer. It can't recover detail that was never there.
**Simple:** Tracing the outlines of a pencil drawing a bit darker: easier to see, but overdo it and it looks harsh.

### aspect ratio cropping (smart crop)
**Meaning:** Cutting a picture or video to a different shape, such as wide to upright, while keeping what matters in frame. Smart cropping detects faces, salient areas or motion to place the window, and needs manual overrides for text and group shots.
**Usage:** "Smart crop cut the second speaker out of the vertical version, set the region by hand."
**Related:** cropdetect (black bar detection), YouTube Shorts, Reels and TikTok, image resizing service (image CDN)
**Plain:** Trimming a picture into a new shape while trying to keep the important part in view.
**Simple:** Fitting a wide family photo into a tall frame: you slide it until the faces stay in.

### LCD, OLED and mini-LED (display types)
**Meaning:** LCD panels filter light from a backlight, so blacks can glow. Mini-LED is an LCD with many small backlight zones for deeper blacks and high brightness. OLED pixels emit their own light and turn fully off, with fast response but some burn-in risk.
**Usage:** "Test the dark scenes on an OLED and a cheap LCD, banding looks very different."
**Related:** HDR-capable display (peak brightness), burn-in (OLED image retention), VRR (variable refresh rate)
**Plain:** Three kinds of screen. They differ in how black the blacks are and how bright they get. LED means light-emitting diode.
**Simple:** A blind over one big window, a wall of many small windows with blinds, and thousands of tiny candles each lit on its own.

### VRR (variable refresh rate)
**Meaning:** A display feature where the screen refreshes when a new frame is ready, within a supported range, instead of on a fixed clock. It removes tearing and reduces judder in games, and some players and devices use it to match video frame rates.
**Usage:** "With VRR on, the uneven game capture preview stops tearing."
**Related:** 24p playback (cinema mode), frame timing (frame pacing), motion smoothness (24 vs 60 fps look)
**Plain:** The screen updates in step with the picture source, not at one fixed speed, so motion looks cleaner.
**Simple:** An automatic door that opens when someone arrives, not every five seconds whether anyone is there or not.

### 24p playback (cinema mode)
**Meaning:** Showing 24 frames per second material at that rate or an exact multiple, without pulldown. On a 60 Hz output some frames are held longer than others and pans judder, so players switch the display mode when the device allows it.
**Usage:** "The TV app should switch to 24p playback, the credits stutter at 60 Hz."
**Related:** cadence, VRR (variable refresh rate), motion smoothing (soap opera effect), frame timing (frame pacing)
**Plain:** Films have 24 pictures a second. This setting lets the screen show each for the same length of time, as a cinema does.
**Simple:** Playing a waltz in three-four time instead of squeezing it into a march, where some steps come out longer.

### motion smoothing (soap opera effect)
**Meaning:** A TV feature that interpolates extra frames between the real ones to reduce blur and judder. Films then look unnaturally fluid, like daytime video, and fast scenes may show warping. It is usually switched off by a movie or filmmaker picture mode.
**Usage:** "Before you file a bug about weird motion, ask whether motion smoothing is on."
**Related:** frame interpolation (optical flow), 24p playback (cinema mode), motion smoothness (24 vs 60 fps look)
**Plain:** The TV makes up extra pictures to make movement smoother, which can make a movie look like a cheap home video.
**Simple:** Someone "improving" a hand-drawn cartoon by adding their own drawings between the originals.

### HDR-capable display (peak brightness)
**Meaning:** A screen that accepts HDR signals and has enough brightness, contrast and color range to show them convincingly. Peak brightness is the most light a small highlight can reach. Dimmer panels tone map, and some "HDR" labels cover very modest hardware.
**Usage:** "The grade looks dull on that monitor because its peak brightness is barely above SDR."
**Related:** LCD, OLED and mini-LED (display types), DCI-P3 (digital cinema color space), AVIF
**Plain:** A screen that can show very bright highlights and deep shadows together. HDR means high dynamic range.
**Simple:** A small speaker accepts any song, but only a good one makes the drums really hit.

### HDMI-CEC
**Meaning:** Consumer Electronics Control, a channel in HDMI that lets connected devices send commands to each other. A streaming stick can wake the TV, select its input and be driven by the TV remote. Vendors brand it differently and behavior varies.
**Usage:** "Playback keeps pausing when the soundbar wakes, try disabling HDMI-CEC."
**Related:** set-top box (streaming stick), smart TV app (Tizen, webOS), Chromecast and Google Cast
**Plain:** A feature that lets the devices plugged into a TV control each other over the same cable, so one remote can do more.
**Simple:** Starting the streaming stick makes the TV switch itself on and turn to the right input.

### burn-in (OLED image retention)
**Meaning:** Lasting ghost images on OLED screens from uneven pixel wear, caused by static elements such as channel logos, scoreboards or player controls shown for very long times. Temporary retention fades. Apps reduce risk by hiding or moving static overlays and dimming idle screens.
**Usage:** "Fade out the pause overlay after a while, otherwise we risk burn-in on OLED TVs."
**Related:** LCD, OLED and mini-LED (display types), playback controls, HDR-capable display (peak brightness)
**Plain:** A picture that stays too long can leave a faint permanent shadow on some screens.
**Simple:** A rug left in one place for years: move it and its outline remains on the sun-faded floor.

### DCI-P3 (digital cinema color space)
**Meaning:** A color gamut defined for digital cinema, noticeably wider than sRGB or Rec. 709, especially in reds and greens. Many phones, laptops and TVs cover most of it, often in the Display P3 variant with a different white point and gamma.
**Usage:** "The reds clip after export because the DCI-P3 grade was never converted to Rec. 709."
**Related:** ICC profile, DCP (Digital Cinema Package), HDR-capable display (peak brightness)
**Plain:** A larger set of colors used by cinemas and many newer screens. DCI stands for Digital Cinema Initiatives.
**Simple:** A paint box with extra deep reds and greens that the standard box doesn't have.

### DCP (Digital Cinema Package)
**Meaning:** The standard folder of files delivered to cinemas: JPEG 2000 picture and uncompressed audio in MXF files, plus XML files listing how to play them. It is often encrypted, with keys issued for specific servers and dates.
**Usage:** "The festival wants a DCP, not an MP4, and test it on a real cinema server."
**Related:** JPEG 2000, DCI-P3 (digital cinema color space), master file (video master), 24p playback (cinema mode)
**Plain:** The special package of files a movie theater uses to show a film.
**Simple:** The modern film can: it holds the picture, the sound and a running order, and sometimes comes locked.

### stereoscopic 3D
**Meaning:** Video with a separate view for each eye, which the brain combines into depth. It is packed side by side or top and bottom, or coded with extensions such as MV-HEVC, and shown through glasses, headsets or special screens.
**Usage:** "The player shows two squeezed pictures because it doesn't know the file is side-by-side stereoscopic 3D."
**Related:** resolution (video resolution), DCP (Digital Cinema Package), metadata (media metadata)
**Plain:** 3D video: your left and right eye each get a slightly different picture, so things seem to have depth.
**Simple:** Hold a finger near your face and close one eye, then the other. It jumps, and that difference creates depth.
