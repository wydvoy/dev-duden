# Web games

Terms from building 2D and 3D games that run in the browser, from three.js to web game portals.

### three.js
**Meaning:** The most widely used JavaScript library for 3D graphics in the browser. It wraps WebGL and WebGPU in a scene graph of cameras, lights, meshes and materials, but it is a renderer, not a full game engine: physics, input and game logic are up to you.
**Usage:** "Three.js gives us the rendering; we still need Rapier for physics and our own game loop."
**Related:** WebGPURenderer, React Three Fiber, scene graph, Babylon.js
**Plain:** A free code library for showing 3D worlds on a web page. It draws the picture, but the game rules are yours to write.
**Simple:** A camera crew that films whatever you put on stage, but doesn't write the play.

### React Three Fiber (R3F)
**Meaning:** A React renderer for three.js that lets you describe a 3D scene as JSX components, with hooks such as useFrame for per-frame logic. State that changes every frame should be changed through refs, not React state, to avoid constant re-renders.
**Usage:** "Move the player with a ref inside useFrame; setting state sixty times a second is what's killing R3F."
**Related:** three.js, Drei, React, per-frame update
**Plain:** A way to build three.js 3D scenes using React, the popular tool for building web pages from reusable parts.
**Simple:** Building a model town from labelled kits instead of gluing every wall yourself.

### Drei
**Meaning:** A companion library for React Three Fiber with ready-made helpers such as camera controls, model loading, environment lighting, text and shadows, so common 3D scene parts don't have to be written from scratch.
**Usage:** "Don't hand-roll the loader, Drei's useGLTF already caches the model."
**Related:** React Three Fiber, three.js, OrbitControls
**Plain:** A box of ready-made parts for 3D web scenes built with React.
**Simple:** A bag of pre-cut shelves and brackets that fit the furniture you already bought.

### Babylon.js
**Meaning:** An open-source 3D engine for the web, written in TypeScript, that includes far more game features out of the box than three.js, such as physics integration, collisions, animation, GUI and an inspector.
**Usage:** "If we want physics, GUI and an inspector without picking libraries, Babylon.js is the quicker start."
**Related:** three.js, PlayCanvas, WebGPU, game engine
**Plain:** A free 3D engine for browser games that comes with many game features already built in.
**Simple:** A furnished flat, where three.js is an empty one with good windows.

### PlayCanvas
**Meaning:** A web-first 3D game engine with an open-source runtime and a cloud editor in which a team can edit the same scene together in the browser, commonly used for browser games, ads and product viewers.
**Usage:** "The PlayCanvas editor lets the artist move props while I'm scripting in the same scene."
**Related:** Babylon.js, three.js, playable ad, game engine
**Plain:** A game engine that you use inside your web browser, with several people editing at once.
**Simple:** A shared online document, but for a 3D game world.

### PixiJS
**Meaning:** A fast 2D rendering library for the browser that draws sprites, text and effects on the GPU through WebGL or WebGPU. It handles drawing only, so game logic, physics and input come from you or other libraries.
**Usage:** "Pixi will happily draw ten thousand sprites as long as they share an atlas."
**Related:** Phaser, sprite, texture atlas, WebGL
**Plain:** A tool that draws flat 2D pictures on a web page very quickly by using the graphics card.
**Simple:** A lightning-fast sticker machine that places thousands of stickers but doesn't decide where they go.

### WebGPURenderer (three.js)
**Meaning:** The newer three.js renderer that draws with WebGPU and falls back to a WebGL 2 backend where WebGPU is missing. It starts up asynchronously and uses node materials, so ShaderMaterial, onBeforeCompile changes and EffectComposer passes must be ported.
**Usage:** "After switching to WebGPURenderer, await init before the first render and port the custom shaders to TSL."
**Related:** TSL, WebGPU, three.js, WebGL
**Plain:** The modern drawing engine inside three.js. It uses the browser's newest graphics system and an older one when that isn't there.
**Simple:** A hybrid car that runs on electricity and switches to petrol when there is no charge.

### TSL (Three.js Shading Language)
**Meaning:** A way to write shaders for three.js in JavaScript by combining node functions, which three.js then translates to WGSL or GLSL depending on the backend. One shader source therefore works on both WebGPU and WebGL 2.
**Usage:** "Write the water in TSL so it compiles to WGSL on WebGPU and GLSL on the fallback."
**Related:** WebGPURenderer, node material, WGSL, GLSL
**Plain:** A way to write graphics effects in normal JavaScript, which three.js then translates for whichever graphics system is in use.
**Simple:** Writing one recipe that is translated automatically for a gas stove or an electric one.

### node material (three.js NodeMaterial)
**Meaning:** A three.js material whose colour, roughness, position and other inputs can each be replaced by a TSL node, so built-in lighting is kept while single parts are customised.
**Usage:** "Keep MeshStandardNodeMaterial and override positionNode for the wind, then the shadows still work."
**Related:** TSL, WebGPURenderer, material graph, MeshStandardMaterial
**Plain:** A surface look built from swappable pieces, so you can change one part and keep the rest.
**Simple:** A sandwich where you swap only the cheese and leave everything else as it was.

### Rapier
**Meaning:** An open-source physics engine written in Rust, in 2D and 3D versions, with WebAssembly builds for JavaScript. It offers rigid bodies, joints, scene queries and a character controller, and its JavaScript version is designed to give identical results on every platform.
**Usage:** "Use Rapier's kinematic character controller; pushing a dynamic body around feels like ice."
**Related:** Jolt Physics, cannon-es, WebAssembly, character controller
**Plain:** A fast tool that works out how things fall, bump and roll in a game. It is popular for games in the browser.
**Simple:** The invisible referee who decides exactly how every ball bounces.

### cannon-es
**Meaning:** A maintained fork of the cannon.js physics engine, written in plain JavaScript. It is small and easy to read but slower and less stable than WebAssembly engines when many bodies interact.
**Usage:** "cannon-es is fine for a few crates, but the tower of 200 needs Rapier."
**Related:** Rapier, Ammo.js, physics engine, rigid body
**Plain:** A small physics tool for browser games. It is simple to use but struggles with lots of objects.
**Simple:** A bicycle: easy to understand and good for short trips, but not for moving house.

### Ammo.js
**Meaning:** A port of the Bullet physics engine to JavaScript and WebAssembly through Emscripten. It has a wide feature set including soft bodies and vehicles, but its API is awkward and objects must be freed by hand.
**Usage:** "Remember to destroy every Ammo vector you create, or the WASM heap keeps growing."
**Related:** Bullet, Emscripten, Rapier, cloth / soft body
**Plain:** A big, older physics engine made to work in the browser. It can do a lot but is fiddly to use.
**Simple:** A huge old toolbox: every tool is in there, but you must put each one back yourself.

### Matter.js
**Meaning:** A 2D rigid body physics engine in JavaScript, common in small browser games and interactive pages, with bodies, constraints, stacking and a simple built-in debug renderer.
**Usage:** "Matter.js is enough for the slingshot prototype, we can draw the bodies with Pixi."
**Related:** Box2D, Phaser, rigid body, constraint
**Plain:** A small tool that makes flat shapes fall, stack and bounce on a web page.
**Simple:** Wooden blocks on a table, but drawn in your browser.

### KAPLAY (Kaboom.js successor)
**Meaning:** A small JavaScript and TypeScript library for making 2D browser games quickly, continuing the discontinued Kaboom.js. Objects are built by combining components such as position, sprite and area.
**Usage:** "For the weekend jam just use KAPLAY, we'll have a jumping sprite in twenty lines."
**Related:** Phaser, game jam, component-based design, Kaboom.js
**Plain:** A beginner-friendly tool for making small 2D games in the browser with very little code.
**Simple:** A cake mix: a few simple steps and you have something to share.

### A-Frame
**Meaning:** A web framework for building VR and 3D scenes with HTML-like tags on top of three.js, using an entity-component structure so behaviour is attached as attributes.
**Usage:** "The A-Frame demo is one HTML file, so students can open it straight on the headset."
**Related:** WebXR, three.js, ECS
**Plain:** A way to make simple virtual reality scenes by writing web page tags.
**Simple:** Setting up a doll's house by writing labels like "chair here" and "lamp there".

### WebXR
**Meaning:** The browser API for virtual and augmented reality. It gives a web page the headset's poses, controllers and render targets, and requires a user action to enter an immersive session.
**Usage:** "The WebXR session has to start from the button click, the browser blocks it on page load."
**Related:** OpenXR, A-Frame, immersive session, stereo rendering
**Plain:** The feature that lets a web page run on a VR or AR headset without installing an app.
**Simple:** Stepping into a painting in an online gallery by putting on goggles.

### Draco compression (Draco mesh compression)
**Meaning:** A mesh compression format from Google that makes geometry much smaller to download, used in glTF through an extension. It needs a decoder in the browser and costs time to unpack, and it does nothing for textures.
**Usage:** "Draco cut the download from 9 MB to 1 MB, but the decode now shows up as a hitch on phones."
**Related:** meshopt compression, glTF, KTX2, mesh compression
**Plain:** A way to shrink 3D shapes so they download faster. The device must unpack them first.
**Simple:** Vacuum-packing a duvet: small in the post, but it needs a moment to puff up again.

### meshopt compression (meshoptimizer, EXT_meshopt_compression)
**Meaning:** A compression scheme for glTF vertex, index and animation data that is quick to decode and works together with ordinary gzip or Brotli. The meshoptimizer library behind it also reorders and simplifies meshes for faster drawing.
**Usage:** "Run gltfpack with meshopt; it decodes faster than Draco and covers the animations too."
**Related:** Draco compression, gltfpack, glTF, mesh simplification
**Plain:** A way to make 3D models and their movements smaller to download and very quick to unpack.
**Simple:** Folding clothes neatly so they fit in less space and can be worn straight away.

### gltfpack
**Meaning:** A command-line tool from the meshoptimizer project that optimises glTF files by merging meshes, quantising and compressing geometry and animation, simplifying triangles and optionally converting textures to KTX2.
**Usage:** "Pipe the export through gltfpack before upload, but keep node names or the scripts won't find the door."
**Related:** glTF Transform, meshopt compression, KTX2, asset pipeline
**Plain:** A small program that makes 3D model files smaller and faster to draw.
**Simple:** A packing expert who refits your suitcase so it closes easily.

### glTF Transform
**Meaning:** A JavaScript library and command-line tool for inspecting and editing glTF files, with ready functions to remove duplicates, resize textures, compress and prune unused data in an automated asset pipeline.
**Usage:** "Add a glTF Transform step that resizes every texture to 1K and prunes unused materials."
**Related:** gltfpack, glTF, asset pipeline, KTX2
**Plain:** A tool for cleaning up and changing 3D model files automatically.
**Simple:** A photo tool that resizes a whole folder at once, but for 3D models.

### KTX2 (Basis Universal textures)
**Meaning:** A texture container that, combined with Basis Universal supercompression, stores one small file that is converted on load to whichever GPU format the device supports. Unlike PNG or JPEG, the texture stays compressed in video memory.
**Usage:** "The PNGs are small on disk but 400 MB in VRAM; convert them to KTX2."
**Related:** texture compression, glTF, VRAM texture footprint
**Plain:** A picture format for games that stays small even while the graphics card is using it.
**Simple:** A folding map you can read while it is still folded.

### WebGL context loss (webglcontextlost)
**Meaning:** The event where the browser takes the graphics context away, for example after a GPU reset, too many contexts or a phone putting the tab in the background. All GPU resources are gone and must be recreated after the context is restored.
**Usage:** "On iOS the game comes back black because nobody handles the context loss."
**Related:** WebGL, GPU reset, resource re-creation, page visibility pause
**Plain:** When the browser suddenly loses its connection to the graphics card, and the game has to load its pictures again.
**Simple:** A whiteboard wiped clean while you were out: you must draw everything again.

### device pixel ratio cap (setPixelRatio limit)
**Meaning:** Limiting the render resolution on high-density screens, because a phone with a ratio of 3 asks for nine times the pixels of a ratio of 1. Capping at around 1.5 to 2 usually looks almost the same and saves a lot of GPU time.
**Usage:** "Cap the pixel ratio at two, nobody can see the difference and the phone stops overheating."
**Related:** render scale, fill rate, dynamic resolution scaling, thermal throttling
**Plain:** Drawing a bit less detail on very sharp screens. It looks nearly the same and runs much faster.
**Simple:** Printing a poster slightly less finely, because nobody stands close enough to notice.

### Pointer Lock API (mouse capture)
**Meaning:** A browser API that hides the cursor and delivers raw mouse movement to the page, needed for first-person camera control. It starts only after a user action, and pressing Escape always releases it, so the game should pause then.
**Usage:** "Treat losing pointer lock as a pause, otherwise the player spins when they click back in."
**Related:** first-person camera, PointerLockControls, mouse sensitivity, Fullscreen API
**Plain:** A browser feature that hides the mouse arrow so moving the mouse turns your view in a game.
**Simple:** Holding a steering wheel instead of pointing at things on a map.

### Gamepad API (browser controllers)
**Meaning:** The browser API for reading controllers. The page usually checks buttons and sticks every frame instead of waiting for events, and a pad stays invisible until the player presses a button on it.
**Usage:** "The pad isn't broken, the Gamepad API only reports it after the first button press."
**Related:** input dead zone, polling, XInput, requestAnimationFrame
**Plain:** The feature that lets a web page read a game controller. The page checks it again and again for button presses.
**Simple:** Glancing at a traffic light every second instead of waiting for it to call you.

### OffscreenCanvas
**Meaning:** A canvas that isn't tied to the page and can be handed to a web worker, so rendering continues smoothly while the main thread is busy.
**Usage:** "Move the renderer into a worker with OffscreenCanvas so the React UI can't cause hitches."
**Related:** web worker, render thread, Canvas API, main thread
**Plain:** A drawing surface that can work in the background, so a busy page doesn't make the picture stutter.
**Simple:** A cook working in a second kitchen, undisturbed by the noise in the dining room.

### InstancedMesh (three.js)
**Meaning:** A three.js mesh that draws many copies of one geometry and material in a single draw call, each with its own transform and optional colour. It suits grass, crates and bullets.
**Usage:** "The forest is 4,000 separate meshes; make it one InstancedMesh and the draw calls disappear."
**Related:** GPU instancing, BatchedMesh, draw call, frustum culling
**Plain:** A way to draw thousands of copies of the same object almost as cheaply as one.
**Simple:** One rubber stamp pressed a thousand times instead of drawing a thousand flowers.

### BatchedMesh (three.js)
**Meaning:** A three.js object that draws many different geometries sharing one material together, using multi-draw where available, with each item keeping its own transform and visibility.
**Usage:** "The props have different shapes but one atlas, so BatchedMesh fits better than instancing."
**Related:** InstancedMesh, draw call batching, texture atlas, material
**Plain:** A way to draw lots of different shapes together in one go, as long as they share the same surface look.
**Simple:** Posting many different letters in one big envelope because they go to the same address.

### BufferGeometry (three.js geometry)
**Meaning:** The three.js class that holds a mesh's data, such as positions, normals, UVs and indices, in typed arrays that are uploaded to the GPU. Changing the arrays later needs a needsUpdate flag.
**Usage:** "You edited the positions but never set needsUpdate, so the GPU still has the old wave."
**Related:** vertex buffer, index buffer, polygon mesh, BufferAttribute
**Plain:** The list of points and triangles that make up a 3D shape in three.js.
**Simple:** The dot-to-dot numbers behind a finished drawing.

### MeshStandardMaterial (three.js PBR material)
**Meaning:** The default physically based material in three.js, controlled mainly by colour, roughness and metalness. Metals look black without an environment map, because there is nothing for them to reflect.
**Usage:** "The sword is black because there's no environment map, not because the material is broken."
**Related:** metalness / roughness workflow, prefiltered environment map, MeshPhysicalMaterial, PBR
**Plain:** The normal realistic surface setting in three.js, where you choose the colour, how rough it is and how metallic it is.
**Simple:** A mirror in an empty dark room looks black until there is something to reflect.

### AnimationMixer (three.js)
**Meaning:** The three.js player that runs animation clips on a model. Each clip becomes an action that can be played, looped, weighted and cross-faded, and the mixer must be updated with the frame's delta time.
**Usage:** "Crossfade from walk to run on the same AnimationMixer, don't stop one and start the other."
**Related:** animation clip, pose blending, SkinnedMesh, delta time
**Plain:** The part of three.js that plays a character's movements and blends from one to the next.
**Simple:** A DJ fading from one song into another without a gap.

### SkeletonUtils.clone (cloning skinned models)
**Meaning:** The three.js helper for copying a rigged model. An ordinary clone leaves the copy bound to the original's bones, so enemies share one skeleton or stay frozen in place.
**Usage:** "All the goblins move in sync because you used clone instead of SkeletonUtils.clone."
**Related:** SkinnedMesh, AnimationMixer, skeletal animation, object pooling
**Plain:** The correct way to copy an animated character so that each copy moves on its own.
**Simple:** Giving each puppet its own strings instead of tying them all to one hand.

### GLTFLoader (three.js model loading)
**Meaning:** The three.js loader for glTF and GLB files. It returns the scene, animation clips and cameras, and needs separate decoders plugged in for Draco, meshopt or KTX2 content.
**Usage:** "GLTFLoader throws because the file is Draco-compressed and no decoder is set."
**Related:** glTF, Draco compression, KTX2, AnimationMixer
**Plain:** The part of three.js that opens 3D model files so they can be shown.
**Simple:** A delivery worker who unpacks the furniture and sets it in the room.

### OrbitControls (three.js camera controls)
**Meaning:** A three.js helper that lets the user rotate, zoom and pan the camera around a target point. It is good for model viewers and debugging, but isn't a game camera.
**Usage:** "Leave OrbitControls in for debugging, but the player needs a proper follow camera."
**Related:** orbit camera, debug camera, third-person camera, three.js
**Plain:** Ready-made controls for turning and zooming around a 3D object with the mouse or finger.
**Simple:** Walking around a statue to see it from every side.

### EffectComposer (three.js post-processing)
**Meaning:** The three.js helper for WebGLRenderer that runs a chain of full-screen passes such as bloom, outlines and colour grading. Each pass costs fill rate, and an output pass is needed for correct tone mapping and colour space.
**Usage:** "Colours look washed out since we added the composer; put an OutputPass at the end."
**Related:** post-processing, post-process bloom, render pass, tonemapping
**Plain:** A chain of picture effects, such as glow, that is applied after the 3D scene is drawn.
**Simple:** Passing a photo through several filters, one after another, before posting it.

### dispose (three.js GPU memory cleanup)
**Meaning:** Explicitly releasing geometries, materials, textures and render targets in three.js. Removing an object from the scene doesn't free its GPU memory, so levels that skip this leak until the tab crashes.
**Usage:** "Memory climbs on every restart because we remove the level but never dispose of its textures."
**Related:** memory leak, GPU resource lifetime, render target, object pooling
**Plain:** Telling the graphics card that it can throw away things the game no longer needs.
**Simple:** Leaving a hotel room isn't enough; you must hand back the key before someone else can use it.

### three-mesh-bvh
**Meaning:** A library that builds a bounding volume hierarchy for three.js meshes so raycasts and shape queries against detailed geometry run many times faster, making simple capsule-against-level collision possible without a physics engine.
**Usage:** "Raycasting the terrain takes 8 ms; build a BVH with three-mesh-bvh and it drops to nothing."
**Related:** BVH, raycasting, primitive colliders, character controller
**Plain:** An add-on that makes it very quick to find out what a line or shape hits in a detailed 3D scene.
**Simple:** Finding a word with a dictionary's alphabet tabs instead of reading every page.

### fixed game loop in the browser (requestAnimationFrame accumulator)
**Meaning:** Running game logic in fixed steps while drawing once per requestAnimationFrame call, because browsers draw at the screen's refresh rate and pause in hidden tabs. Clamping the elapsed time prevents a huge jump on return.
**Usage:** "The game runs double speed on a 120 Hz phone because movement is per frame, not per fixed step."
**Related:** fixed timestep, requestAnimationFrame, delta time, accumulator
**Plain:** Keeping a browser game at the same speed on every screen by moving it forward in equal small steps.
**Simple:** A metronome keeps the beat steady however often the audience claps.

### audio unlock (user gesture for sound)
**Meaning:** Starting or resuming the browser's AudioContext inside a click, tap or key press, because browsers block sound before the user interacts. A "click to play" screen commonly does this.
**Usage:** "No sound on the first level because we never resume the AudioContext; do the audio unlock on the start button."
**Related:** autoplay policy, Web Audio API, title screen, Howler.js
**Plain:** Browsers keep games silent until the player clicks. The game uses that first click to switch the sound on.
**Simple:** A shop radio that stays off until the first customer opens the door.

### Howler.js
**Meaning:** A JavaScript audio library that plays sound effects and music through Web Audio, with a fallback to the HTML audio element, and handles formats, audio sprites, fades and unlocking on mobile.
**Usage:** "Put all the small effects in one Howler audio sprite, so it's a single download."
**Related:** Web Audio API, audio unlock, sound effects, audio sprite
**Plain:** A simple tool for playing game sounds and music on web pages.
**Simple:** A remote control that works with every brand of stereo.

### Colyseus
**Meaning:** An open-source multiplayer framework for Node.js built around rooms. The server owns a shared state object, and changes to it are sent automatically to every connected client.
**Usage:** "Each match is a Colyseus room, and clients only send inputs, never positions."
**Related:** authoritative server, state synchronization, WebSocket, room
**Plain:** A tool for building online games where a server keeps the true state of each match and tells every player about changes.
**Simple:** A referee keeps the official scoreboard and everyone sees it update.

### playable ad (interactive ad)
**Meaning:** A tiny playable version of a game shown as an advert, usually one self-contained HTML file with a strict size limit set by the ad network and a button leading to the store.
**Usage:** "The playable has to be a single HTML file under the network's size limit, so inline the textures."
**Related:** UA (User Acquisition), hyper-casual game, store listing, HTML5 game
**Plain:** An advert you can play for a few seconds before being sent to the full game.
**Simple:** A free taste of ice cream on a tiny spoon.

### web game portal (Poki, CrazyGames)
**Meaning:** A website that hosts many browser games and shares advertising income with developers. Portals usually require their SDK, fast loading, support for phones and no outside links.
**Usage:** "The portal wants its SDK's gameplayStart and commercialBreak calls before it accepts the build."
**Related:** HTML5 game, rewarded ads, itch.io, SDK
**Plain:** A website with lots of free browser games, where the makers earn part of the advert money.
**Simple:** An arcade hall: you bring the machine, they bring the visitors, and you split the coins.

### itch.io
**Meaning:** An open marketplace for indie games where anyone can publish downloads or browser games at once, set a pay-what-you-want price and choose the share the site keeps. It is also the main host for game jams.
**Usage:** "Put the jam build on itch.io as an HTML5 upload so people can play without downloading."
**Related:** game jam, Steam, pay what you want, indie games
**Plain:** A website where anyone can share or sell small games easily, including ones that play in the browser.
**Simple:** A flea market stall that you can set up yourself in five minutes.

### HTML5 game (browser game)
**Meaning:** A game that runs directly in a web browser using JavaScript or WebAssembly with canvas, WebGL or WebGPU, with no installation. First-load size and phone performance matter more than in a downloaded game.
**Usage:** "For an HTML5 game, thirty megabytes before the menu is thirty chances to close the tab."
**Related:** WebGL, WebAssembly, web game portal, initial download size
**Plain:** A game you play straight on a web page, with nothing to install.
**Simple:** A street performance: you just stop and watch, no ticket or seat needed.

### initial download size (first-load budget)
**Meaning:** The amount of data a browser or mobile game must fetch before the player can start. Teams keep it small by loading only the first level, compressing assets and streaming the rest during play.
**Usage:** "Set a budget of 10 MB before first input and stream the other biomes after the menu."
**Related:** asset streaming, KTX2, playable ad, web performance
**Plain:** How much a game has to download before you can begin. Less means fewer people give up waiting.
**Simple:** A restaurant bringing bread quickly while the main course is still cooking.

### lil-gui (dat.GUI, debug panel)
**Meaning:** A small floating control panel for JavaScript projects with sliders, colour pickers and buttons bound to variables, used to tune game values live. It is the common successor to dat.GUI.
**Usage:** "Expose jump height and gravity in lil-gui and tune them while playing."
**Related:** tuning knobs, debug cheats, Tweakpane, console variable
**Plain:** A small box of sliders on the screen that lets the developer change game values while it is running.
**Simple:** The knobs on a mixing desk that you turn while the band is playing.

### LittleJS
**Meaning:** A very small open-source JavaScript game engine for 2D games with fast sprite rendering, physics, particles, sound and input in one package, popular for size-limited game jams.
**Usage:** "For the 13 KB jam we started from LittleJS and stripped what we didn't use."
**Related:** KAPLAY, Phaser, game jam, js13k
**Plain:** A tiny ready-to-use engine for making small 2D browser games.
**Simple:** A pocket knife: small, but it has every blade you need for a picnic.

### page visibility pause (tab hidden handling)
**Meaning:** Pausing the simulation and sound when the browser tab is hidden and resetting the clock on return. Browsers stop animation callbacks in hidden tabs, so timers and multiplayer connections drift apart if this isn't handled.
**Usage:** "Listen for visibilitychange and mute the music; right now it keeps playing in a hidden tab."
**Related:** game pause, requestAnimationFrame, delta time clamp, WebGL context loss
**Plain:** Stopping the game when the player switches to another browser tab, and picking up smoothly when they return.
**Simple:** Pressing pause on a film when the phone rings.

### bind group (WebGPU resource binding)
**Meaning:** A set of buffers, textures and samplers that a WebGPU shader receives together, matching a declared layout. Grouping resources by how often they change, such as per frame, per material and per object, reduces switching.
**Usage:** "Camera data goes in group 0, so we set it once per frame and never again."
**Related:** WGSL, descriptor heap / descriptor table, uniform buffer, WebGPU
**Plain:** A bundle of data and pictures handed to the graphics chip in one go.
**Simple:** Like a tray with everything for one table, instead of walking back for each fork.

### vertex and index buffers (indexed geometry)
**Meaning:** The two arrays behind most meshes: the vertex buffer holds positions, normals and UVs, and the index buffer lists which vertices form each triangle. Indexing lets triangles share vertices, saving memory and shader work.
**Usage:** "The export has no index buffer, so every shared corner is stored six times."
**Related:** BufferGeometry, vertex splitting, primitive topology, buffer object
**Plain:** One list holds the corner points of a 3D shape, and another says which corners make each triangle.
**Simple:** Like a dot-to-dot picture: the dots are one list, the order for joining them is another.

### vertex attribute (interleaved attributes)
**Meaning:** A value stored for each vertex, such as position, normal, UV, colour or bone weights, and read by the vertex shader. Attributes can lie in separate buffers or be interleaved in one, which is often friendlier to the cache.
**Usage:** "Pass the wind strength as a vertex attribute instead of another texture lookup."
**Related:** vertex and index buffers, vertex shader, BufferGeometry, vertex colors
**Plain:** A piece of information attached to each corner of a 3D shape, such as its colour.
**Simple:** Like name tags at a party that also list each guest's table and drink.

### varying (interpolated shader value)
**Meaning:** A value written by the vertex shader and smoothly blended across the triangle before the fragment shader reads it. Heavy calculations can move to the vertices this way, but directions such as normals must be normalised again afterwards.
**Usage:** "Renormalise the normal in the fragment shader; the varying gets shorter in the middle."
**Related:** vertex shader, fragment shader, perspective-correct interpolation, barycentric coordinates
**Plain:** A value set at the corners of a triangle and blended across its surface.
**Simple:** Like a tablecloth dyed red at one corner and blue at another, with purple in between.

### raycaster picking (three.js Raycaster, mouse picking)
**Meaning:** Finding the 3D object under the pointer by shooting a ray from the camera through the pointer position. Pointer coordinates must be converted relative to the canvas, or clicks land beside the target when the canvas does not fill the page.
**Usage:** "Picking is off because we divide by the window width, not the canvas width."
**Related:** raycasting, world-to-screen projection, three-mesh-bvh, pointer events
**Plain:** Working out which 3D thing you clicked by drawing an invisible line from your eye through the mouse.
**Simple:** Like pointing a laser through a window and seeing which toy the red dot lands on.

### letterboxing in games (pillarboxing, fixed aspect scaling)
**Meaning:** Keeping a fixed aspect ratio by filling the unused screen area with bars, above and below or at the sides. It keeps layout and fairness intact on odd screens, but pointer input must subtract the bars' offset.
**Usage:** "Clicks are shifted on tablets because the code ignores the letterboxing offset."
**Related:** ultrawide support, integer scaling, FOV scaling, device pixel ratio cap
**Plain:** Adding empty bars around a game picture so that it is never stretched.
**Simple:** Like putting a square photo in a rectangular frame with a plain border on two sides.

### texture bleeding (atlas bleeding, mip bleeding)
**Meaning:** Neighbouring images in an atlas showing up at the edges of a sprite or tile, because filtering and smaller mip levels average pixels across the border. Padding, extruded edges, texture arrays or limited mips prevent it.
**Usage:** "There's a green line on the crate at a distance; that's texture bleeding from the grass in the atlas."
**Related:** tile bleeding, edge padding, texture atlas, mip maps
**Plain:** Colours from one picture leaking into the one beside it because they share a sheet.
**Simple:** Like wet watercolours painted side by side: leave a gap, or the blue runs into the yellow.

### delta time clamp (dt cap)
**Meaning:** Limiting the elapsed time passed to a frame update, for example to a tenth of a second. After a hitch or a hidden browser tab, an uncapped value would move objects so far in one step that they pass through walls.
**Usage:** "Clamp delta time to 100 milliseconds, or the player falls through the floor after switching tabs."
**Related:** delta time, page visibility pause, tunneling, spiral of death
**Plain:** A limit that stops the game from making one giant leap after a pause.
**Simple:** Like a teacher who, after your week of illness, gives you one day's homework at a time, not all seven.

### on-demand rendering (render on demand, frameloop demand)
**Meaning:** Drawing a new frame only when something has changed instead of continuously. It saves battery and heat in product viewers, editors and slow board games, but every change must request a frame or the image stays stale.
**Usage:** "The configurator drains phones; switch it to on-demand rendering and redraw on drag."
**Related:** requestAnimationFrame, power budget, React Three Fiber, dirty flag
**Plain:** The picture is redrawn only when something moves, instead of many times each second.
**Simple:** Like repainting a shop sign only when the prices change, not every minute.

### transparent object sorting (back-to-front sorting)
**Meaning:** Drawing see-through objects from far to near so that they blend correctly, after all opaque ones. Engines sort whole objects by their centre, so large or intersecting transparent meshes can still flicker or hide each other.
**Usage:** "The leaves pop when you orbit; use alpha test so they stop depending on transparent sorting."
**Related:** order-independent transparency, alpha testing, material blend mode, depth testing
**Plain:** Drawing glass-like things from back to front so they look right on top of each other.
**Simple:** Like stacking coloured cellophane: put the sheets down in the wrong order and the picture looks wrong.

### GSAP (GreenSock Animation Platform)
**Meaning:** A JavaScript animation library with timelines, easing and scroll-linked triggers that can animate any numeric property, including three.js objects. Web games use it for menus, camera moves and scripted sequences.
**Usage:** "Drive the intro camera with a GSAP timeline, and pause it when the player presses a key."
**Related:** tweening, easing functions, three.js, cinematic sequencer
**Plain:** Ready-made code for moving and fading things smoothly on a web page.
**Simple:** Like a stage director with a stopwatch, telling each actor when to move and how gently to stop.

### js13k (js13kGames)
**Meaning:** A yearly online game jam in which the entire web game must fit into a 13 kilobyte zip file. Entrants rely on procedural art, generated sound and heavy code minification.
**Usage:** "For js13k there's no room for images, so the whole tileset is drawn in code."
**Related:** game jam, LittleJS, sfxr-style sound generator, initial download size
**Plain:** A yearly contest to make a browser game that is smaller than a tiny photo.
**Simple:** Like packing for a month's trip into a lunchbox: everything has to do two jobs.
