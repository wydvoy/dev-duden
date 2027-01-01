### ACES (Academy Color Encoding System)
**Meaning:** A film industry system for colour encoding and output transforms. In games the name often means a filmic tone curve fitted to it.
**Usage:** "The ACES curve shifts our saturated blues toward purple, so check the neon signs."
**Related:** tone mapping, AgX, colour grading
**Plain:** A film industry system for handling colour and converting it for screens. In games the name often refers to a film-like curve that turns bright scene light into screen colours.
**Simple:** A game switches its colour setting to the movie-style option, and the bright neon signs suddenly look like a film still.

### AgX
**Meaning:** A display transform that moves bright saturated colours smoothly toward white and avoids the hue shifts of simpler filmic curves.
**Usage:** "With AgX the fire goes to a pale yellow instead of clipping to flat orange."
**Related:** ACES, tone mapping, HDR
**Plain:** A way of converting the game's bright scene colours for the screen, where very bright, strong colours fade smoothly toward white without changing to a different hue.
**Simple:** A blazing fire in the game glows from orange to pale yellow at its hottest part, instead of turning into a flat orange blob.

### exposure adaptation (auto exposure, eye adaptation)
**Meaning:** Adjusting exposure over time to scene brightness, usually from a histogram, with limits and separate speeds for bright and dark.
**Usage:** "Exposure adaptation pumps when a lamp enters the frame, so clamp it to two stops."
**Related:** tone mapping, physical camera, light units
**Plain:** The game adjusts image brightness over time to match the scene, usually by counting how bright the pixels are, with limits and different speeds for getting brighter or darker.
**Simple:** You step out of a dark cave and the screen is blinding white, then slowly settles so you can see the valley.

### physical camera (aperture, shutter, ISO)
**Meaning:** A virtual camera controlled with real lens settings, where one setting affects exposure, depth of field or motion blur as on a real camera.
**Usage:** "With the physical camera at f/1.8 the background blurs and the exposure rises, so raise the shutter speed."
**Related:** exposure adaptation, depth of field, motion blur
**Plain:** A virtual camera controlled with real camera settings (lens opening, shutter time, sensitivity), where changing one affects brightness, background blur or motion blur, like a real camera.
**Simple:** Opening the virtual lens wider makes the background go soft and the whole picture brighter, just like a phone's portrait photo.

### bokeh
**Meaning:** The look of out-of-focus areas, especially the shape and edge of bright spots formed by the aperture.
**Usage:** "The bokeh is hexagonal because the lens profile has six blades."
**Related:** depth of field, physical camera, lens distortion
**Plain:** How the blurry, out-of-focus parts of an image look, especially the shape and edges of bright spots, which come from the lens opening.
**Simple:** In a night photo of a friend, the street lights behind them become soft glowing circles.

### halation
**Meaning:** A soft, often reddish glow around bright edges caused by light scattering back inside film stock.
**Usage:** "Keep halation below bloom, it should only show on hard backlight."
**Related:** post-process bloom, film grain, colour grading
**Plain:** A soft, often reddish glow around bright edges, caused by light bouncing back inside photographic film. Games add it to imitate a film look.
**Simple:** In an old movie, a bright window behind an actor has a faint red haze around its edges.

### image stability
**Meaning:** How free a moving image is from shimmer, crawl, flicker and ghosting. Still screenshots cannot show it.
**Usage:** "The screenshot is sharp but image stability is poor, so judge it in a slow pan."
**Related:** temporal aliasing, shimmering, ghosting
**Plain:** How free a moving image is from shimmering, crawling edges, flicker and ghost trails. You can only judge it in motion, not from a still screenshot.
**Simple:** A fence looks perfect in a screenshot, but as the camera pans, its thin bars sparkle and crawl.

### reference matching (photo target)
**Meaning:** Recreating a chosen photograph in the engine under the same camera and light to find what the renderer or assets get wrong.
**Usage:** "Reference matching showed our asphalt was twice as bright as the photo."
**Related:** look development, A/B capture, PBR
**Plain:** Rebuilding a real photograph inside the game engine with the same camera and lighting, then comparing them to spot what looks wrong in the game.
**Simple:** An artist puts a street photo next to the game's copy of it and notices the game's road looks far too bright.

### look development (look-dev)
**Meaning:** Finalising how materials and assets look under neutral, repeatable lighting before they go into real scenes.
**Usage:** "The jacket passed look development under three HDRIs, so the problem is the level lighting."
**Related:** reference matching, image-based lighting, material layering
**Plain:** Settling how materials and objects should look under neutral, repeatable lighting before they are placed into real game scenes.
**Simple:** Before a jacket goes into a level, an artist checks it under the same few test lights, like a product photo booth.

### HDR rendering (scene-referred rendering)
**Meaning:** Rendering lighting into floating-point buffers in real physical ranges, far above display white, and only compressing to the display at the end with tone mapping.
**Usage:** "Keep the lighting buffer in HDR; clamping to 1.0 before bloom is why the sun looks dull."
**Related:** tone mapping, linear colour space, post-process bloom, exposure adaptation
**Plain:** The game calculates lighting with real-world brightness ranges, far brighter than a screen can show, and only squeezes it down to screen brightness at the very end.
**Simple:** A game keeps the sun far brighter than a lamp in its calculations, so after fitting to your screen the sun still looks dazzling.

### filmic tone curve
**Meaning:** A tone mapping curve with a soft toe for shadows and a long shoulder that rolls highlights off to white, imitating film instead of clipping.
**Usage:** "The filmic shoulder keeps the sky from clipping, but raise the toe so night scenes aren't crushed."
**Related:** ACES, AgX, post-process tonemapper, colour grading LUT
**Plain:** A curve for converting scene brightness to screen brightness that treats dark areas softly and eases bright areas gradually toward white, imitating film instead of cutting them off.
**Simple:** A sunset sky fades softly into white near the sun instead of turning into a flat white patch.

### EV100 (exposure value at ISO 100)
**Meaning:** A single number for exposure, combining aperture, shutter and ISO and normalised to ISO 100; each step of 1 doubles or halves the light, which keeps exposure tuning tied to real light values.
**Usage:** "Lock exposure at EV100 14 for the noon test; then the sun at 100,000 lux should read correctly."
**Related:** physical camera, exposure adaptation, light units
**Plain:** A single number for camera exposure, combining lens opening, shutter time and sensitivity, set to a standard sensitivity of 100. Each step of 1 doubles or halves the light.
**Simple:** Moving one notch on the brightness dial doubles the light let in, so a sunny scene and a dim room each get their own setting.

### local exposure (local tone mapping)
**Meaning:** Exposure that varies across the image, usually from a blurred luminance pyramid, so bright windows and dark interiors are both readable in the same frame.
**Usage:** "With local exposure on you can see into the room and out the window without the outside blowing out."
**Related:** exposure adaptation, filmic tone curve, HDR rendering
**Plain:** Exposure that varies across one image, usually worked out from a blurred brightness map, so both bright windows and dark rooms stay readable at the same time.
**Simple:** Inside a dim room, you can see the furniture and also the sunny garden through the window in the same picture.

### per-object motion blur
**Meaning:** Motion blur driven by per-pixel velocity from each object's own movement, so a spinning wheel or swinging sword blurs even when the camera is still.
**Usage:** "Camera-only blur misses the sword swing; write object velocities so it blurs on its own."
**Related:** post-process motion blur, velocity buffer, post-process motion vector pass
**Plain:** Motion blur based on how each object itself moves, measured per pixel, so a spinning wheel or swinging sword blurs even when the camera stays still.
**Simple:** The camera holds still while a knight swings a sword, and only the blade smears across the screen.

### lens distortion (post-process)
**Meaning:** Bending the rendered image to imitate a real lens, usually barrel distortion toward the edges, sometimes used to match live footage or to sell a wide lens.
**Usage:** "Add a touch of barrel distortion on the bodycam view, then crop so the edges don't show black."
**Related:** post-process chromatic aberration, post-process vignette, cine camera
**Plain:** Bending the finished game image to imitate a real lens, usually bulging toward the edges, to match real video footage or suggest a wide lens.
**Simple:** A body-camera scene in a game bends the walls near the screen edges outward, like a fisheye lens.

### cine camera (filmback, focal length, sensor size)
**Meaning:** A camera set up like a real film camera, with focal length in millimetres and a sensor or filmback size, so field of view and depth of field behave as they would on set.
**Usage:** "Use a 35 mm lens on a Super 35 filmback for the cutscene; the depth of field will match the reference."
**Related:** physical camera, post-process depth of field, bokeh
**Plain:** A virtual camera set up like a real film camera, with lens length and sensor size, so its view width and background blur behave as they would on a film set.
**Simple:** A cutscene uses the same lens size as the movie it imitates, so the actor's face looks sharp and the background softens the same way.

### first-person camera (viewmodel, weapon FOV)
**Meaning:** A camera placed at the player character's eye position. Shooters often render the hands and weapon (the viewmodel) as a separate layer with its own field of view so it does not clip into walls or look distorted.
**Usage:** "Render the viewmodel with a 70-degree weapon FOV so the gun doesn't stretch at high world FOV."
**Related:** third-person camera, field of view, FPS and TPS, camera damping (camera smoothing)
**Plain:** A game view seen through the character's own eyes, usually with their hands and weapon drawn at the bottom of the screen.
**Simple:** Like wearing a helmet camera: you see what you see, plus your own hands in front.

### third-person camera (spring arm, camera boom)
**Meaning:** A camera that follows and orbits the player from behind, usually mounted on a spring arm that pulls the camera closer when geometry blocks the view and adds lag for smoother motion.
**Usage:** "The spring arm needs a bigger probe radius; the camera still clips into the wall."
**Related:** first-person camera, camera damping (camera smoothing), sweeps / raycasts, camera collision
**Plain:** A game view where the camera floats behind the character and follows them, moving in closer if a wall gets in the way.
**Simple:** Like a friend filming you from behind on a selfie stick who pulls it in when walking past a pillar.

### distance fog (linear and exponential fog)
**Meaning:** A rendering effect that blends distant pixels toward a fog colour based on their depth, with linear, exponential or exponential-squared falloff; it adds atmosphere and depth cues and hides the far clip plane and streaming pop-in.
**Usage:** "Bring the exponential fog in a bit; you can see the far clip plane cutting off the mountains."
**Related:** exponential height fog, volumetric fog (height fog volume), atmospheric scattering (physically based sky), draw distance
**Plain:** A game effect that makes faraway things fade into a haze colour, adding atmosphere and hiding where the world stops being drawn.
**Simple:** Like hills fading into grey on a misty morning, the further away the paler they look.

### camera collision (camera obstruction handling)
**Meaning:** Keeping a game camera from clipping into walls or losing sight of the player, by sphere-casting from the target and pulling the camera in, fading or hiding blocking objects, or moving the camera around the obstacle.
**Usage:** "The camera collision pulls in too fast under the bridge; smooth the return and fade the pillars instead."
**Related:** third-person camera (spring arm, camera boom), camera damping (camera smoothing), sphere cast, line of sight (LOS check)
**Plain:** Stopping the game camera from going through walls or losing sight of your character when something gets in the way.
**Simple:** Like a photographer stepping closer when a crowd blocks the view, so the subject stays in the shot.

### split-screen (local multiplayer cameras)
**Meaning:** Dividing one display into viewports, one camera per local player, for couch co-op or versus play; each extra view adds rendering cost, so games often lower detail, and some merge views when players are close together.
**Usage:** "Four-player split-screen halves the resolution budget per view, so drop shadows and LODs for it."
**Related:** local multiplayer (couch co-op), viewport, LOD (level of detail), render target
**Plain:** Dividing a TV screen into sections so several people sitting together can each see their own view of the game.
**Simple:** Like a TV showing two football matches side by side, one for each person on the sofa.

### virtual camera system (camera blending, camera priorities)
**Meaning:** A camera framework where many virtual cameras each describe a shot, follow, framing or dolly, and a single real camera blends to whichever has the highest priority; Unity's Cinemachine is a well-known example.
**Usage:** "Give the boss intro camera priority 20 so it overrides the follow cam, and blend back over a second."
**Related:** third-person camera (spring arm, camera boom), cutscene (cinematic, in-engine cinematic), camera damping (camera smoothing), cine camera (filmback, focal length, sensor size)
**Plain:** A setup where a game has many planned camera shots, and the one real camera smoothly moves to whichever shot matters most right now.
**Simple:** Like a TV director switching between several camera operators, picking the best shot and smoothly cutting to it.

### pixelation and posterization (pixelate effect, color quantization)
**Meaning:** Post-processing effects that stylize the image: pixelation renders or samples at a low resolution and upscales with nearest-neighbor filtering, while posterization quantizes colors into a few bands or a fixed palette, often with dithering.
**Usage:** "We render at 320 by 180 and posterize to a 32-colour palette to get the retro look without hand-made sprites."
**Related:** post-processing, dithering, render resolution, color grading
**Plain:** Screen effects that make a game look chunky and retro, either by using big visible squares instead of fine detail, or by cutting the number of colors down to a few.
**Simple:** Like looking at a photo through a mosaic of big tiles, or repainting it with only eight crayons.

### CRT filter (scanline shader, CRT shader)
**Meaning:** A post-processing shader that imitates an old cathode-ray tube display with dark scanlines, a phosphor or aperture-grille mask, screen curvature, bloom and slight blur, commonly used to show retro or pixel-art games the way they looked originally.
**Usage:** "Turn on the CRT filter; the scanlines soften the pixel art the way the artists intended on old TVs."
**Related:** post-processing, pixel art, bloom, lens distortion (post-process)
**Plain:** An effect that makes a modern screen look like an old bulky TV, with thin dark lines, curved edges and a soft glow.
**Simple:** Like putting an old-TV look over your sharp phone screen so a classic game feels like 1990.

### radial blur (zoom blur)
**Meaning:** A post-processing blur that smears pixels along lines radiating from a center point, typically by averaging several samples toward that point, used to sell speed, impacts, dashes or a character feeling dazed.
**Usage:** "Add a short radial blur centered on the player when the boost kicks in."
**Related:** post-process motion blur, speed lines, screen shake, juice (game juice)
**Plain:** A blur that streaks the picture outward from one spot, making it look like you are rushing forward or were just hit hard.
**Simple:** Like the streaky photo you get when you zoom the camera lens while taking the picture.

### speed lines (speed effects, FOV kick)
**Meaning:** Visual cues that convey high velocity: streaking lines drawn toward the screen edges or around the character, often combined with a widened field of view, radial blur, camera shake and wind particles that scale with speed.
**Usage:** "Speed lines only fade in above sprint speed, and we kick the FOV up five degrees on boost."
**Related:** radial blur, field of view (FOV), screen shake, juice (game juice)
**Plain:** Lines and camera tricks that make the player feel they are going very fast, like streaks rushing past the edges of the screen.
**Simple:** Like the streaks drawn behind a running cartoon character to show how fast they go.

### LUT for color grading (color lookup table)
**Meaning:** A small texture or table that maps each input color to an output color. Artists grade a screenshot in an image editor, export the result as a LUT and the game applies that look to every frame at low cost.
**Usage:** "Swap the LUT when the player enters the cave to get that cold blue mood."
**Related:** color grading, post-processing, tone mapping, color space
**Plain:** A color translation chart. The game looks up every color in it and shows the replacement, which gives the whole picture a certain mood.
**Simple:** A paint shop chart saying every warm red becomes dusty orange. The painter doesn't think about it, just looks it up.

### post-processing (post effects)
**Meaning:** Effects applied to the rendered frame before it is shown, such as bloom, color grading, ambient occlusion, depth of field and motion blur. They shape a game's look but cost GPU time, especially on weaker devices.
**Usage:** "Turn off post-processing on the low preset and see how many frames we get back."
**Related:** bloom, color grading, LUT for color grading, render pipeline
**Plain:** Finishing touches added to each picture after the game has drawn it, like a filter on a phone photo.
**Simple:** A bakery decorates the cake after it leaves the oven. The cake is done, but icing changes how it looks.

### HDR display output (HDR10, paper white)
**Meaning:** Sending a wider brightness and color range to HDR screens, often in the HDR10 format. Paper white sets how bright ordinary content such as menus appears, and games usually offer calibration screens for it and for peak brightness.
**Usage:** "The HUD is blinding on HDR, lower the paper white value."
**Related:** tone mapping, color space, calibration, peak brightness
**Plain:** HDR means high dynamic range. Compatible screens can show brighter highlights and richer colors, and the player adjusts the game to suit their screen.
**Simple:** A piano with more keys can play higher and lower, but you still decide how loud the normal melody should sound.

### contrast and saturation
**Meaning:** Contrast is the difference between dark and light areas, and saturation is how strong colors are. Games use them to set mood and to make players, enemies and items stand out from the background.
**Usage:** "Desaturate the background a bit so the pickups actually pop."
**Related:** color grading, readability, value, color theory
**Plain:** How different the dark and bright parts look, and how vivid the colors are. Both affect how easily you spot important things.
**Simple:** A yellow raincoat on a gray street is found at once. The same coat in a field of sunflowers gets lost.

### washed-out colors (double gamma, wrong color space)
**Meaning:** A pale or too dark image caused by a color conversion applied twice or skipped, for example sRGB textures treated as linear or gamma correction added again. Checking texture flags and the output color space usually fixes it.
**Usage:** "Everything looks milky in the build, I think we're applying gamma twice."
**Related:** linear color space, sRGB, gamma correction, color space
**Plain:** The picture looks faded or murky because the game translated its colors once too often or not at all.
**Simple:** Converting a price into another currency and then converting the result again: each step is valid, but doing it twice gives nonsense.
