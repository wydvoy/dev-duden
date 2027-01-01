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

### WebGL (WebGL2)
**Meaning:** The browser API that gives web games access to the graphics card, based on OpenGL ES. WebGL2 adds features such as instancing by default and more texture formats. Most web 3D engines use it and hide its low-level setup.
**Usage:** "Require WebGL2 and show a clear message if the context can't be created."
**Related:** WebGPU, canvas element, three.js, shader
**Plain:** The part of a web browser that lets a game draw fast 3D graphics using the graphics card.
**Simple:** A service hatch between a web page and the graphics card, where drawing orders are passed through.

### WebGPU
**Meaning:** A newer browser graphics API modeled on modern native APIs, with compute shaders and lower overhead than WebGL. Games use it for heavier effects and simulations, usually keeping a WebGL fallback for browsers or devices without it.
**Usage:** "Run the particle simulation in a WebGPU compute shader and fall back to fewer particles otherwise."
**Related:** WebGL, compute shader, WGSL, feature detection
**Plain:** A more modern way for browsers to use the graphics card, including for heavy calculations.
**Simple:** A wider, newer road to the same destination, with the old one kept open for older cars.

### WebAssembly in games (Wasm)
**Meaning:** A compact binary format that runs at near-native speed in browsers. Web games use it to ship engines and physics libraries written in languages such as C++ or Rust, while JavaScript handles browser APIs and glue.
**Usage:** "The physics is Wasm, so load and initialize it before starting the game loop."
**Related:** Emscripten, JavaScript, compiled language, load time
**Plain:** A way to run fast, prebuilt program code inside a web page, so bigger games work in the browser.
**Simple:** Delivering furniture already assembled instead of with instructions to build it on the spot.

### canvas element (HTML canvas, 2D context)
**Meaning:** The HTML element a web game draws into. You request a context from it: 2d for drawing images and shapes, or WebGL or WebGPU for the graphics card. Its internal pixel size is set separately from its size on the page.
**Usage:** "The game looks blurry, scale the canvas width and height by devicePixelRatio."
**Related:** WebGL, requestAnimationFrame, device pixel ratio, sprite
**Plain:** A blank rectangle on a web page that the game paints on, over and over.
**Simple:** A whiteboard in a frame that gets wiped and redrawn many times a second.

### requestAnimationFrame (rAF)
**Meaning:** The browser function that runs your callback before the next repaint, used to drive a web game's loop. Its rate follows the display, and it pauses or slows in hidden tabs, so movement should use elapsed time, not frame counts.
**Usage:** "The game runs twice as fast on my high refresh monitor, multiply by delta in the rAF loop."
**Related:** game loop, delta time, refresh rate, canvas element
**Plain:** The game asks the browser to call it back each time the screen is about to redraw.
**Simple:** A conductor's beat: every tick you play the next note, and faster conductors mean more ticks.

### scene in three.js (THREE.Scene)
**Meaning:** The root container of everything to be drawn in three.js: meshes, lights and groups, plus background, environment and fog settings. The renderer draws a scene from the viewpoint of a camera.
**Usage:** "You created the mesh but never did scene.add, that's why it's invisible."
**Related:** PerspectiveCamera, WebGLRenderer, Object3D, Mesh in three.js
**Plain:** The virtual stage where you place all the things your 3D web game should show.
**Simple:** A dollhouse room: only what you put inside it can be photographed.

### PerspectiveCamera (three.js)
**Meaning:** The three.js camera that makes distant things look smaller, set by vertical field of view, aspect ratio and near and far clipping distances. After changing these you call updateProjectionMatrix.
**Usage:** "Don't set near to something tiny with a huge far value, you'll get z-fighting."
**Related:** OrthographicCamera, field of view, z-fighting, near clipping plane
**Plain:** The virtual eye of the scene that sees depth the way your own eyes do.
**Simple:** A normal photo: the far end of a road looks narrow and the near end wide.

### OrthographicCamera (three.js)
**Meaning:** A three.js camera without perspective shrinking, defined by left, right, top and bottom edges of a box. Objects keep the same size at any distance, which suits 2D games, isometric views, minimaps and UI overlays.
**Usage:** "Use an OrthographicCamera for the isometric map and recompute its edges on resize."
**Related:** PerspectiveCamera, isometric view, frustum, 2D game
**Plain:** A viewpoint where far things are not drawn smaller, giving a flat or model-like look.
**Simple:** An architect's floor plan drawing: a chair at the back is the same size as one at the front.

### WebGLRenderer (three.js)
**Meaning:** The three.js object that turns a scene and camera into pixels using WebGL. It owns the canvas and settings such as size, pixel ratio, antialiasing, shadows and tone mapping.
**Usage:** "Cap the pixel ratio at 2 on the renderer, phones are melting."
**Related:** scene in three.js, canvas element, requestAnimationFrame, render target
**Plain:** The part that actually paints your 3D world onto the web page.
**Simple:** The camera operator and printer in one: it takes the view and produces the picture.

### Mesh in three.js (geometry plus material)
**Meaning:** A visible three.js object made of a geometry, which holds the vertices and triangles, and a material, which defines how the surface looks. Many meshes can share one geometry or material to save memory.
**Usage:** "Reuse the same geometry for all the coins instead of creating one per mesh."
**Related:** BufferGeometry, MeshBasicMaterial, InstancedMesh, Object3D
**Plain:** An object you can see: its shape plus what it is covered in.
**Simple:** A lampshade: a wire frame gives the shape and the fabric gives the look.

### Object3D (three.js)
**Meaning:** The base class for things placed in a three.js scene, including meshes, lights and cameras. It provides position, rotation, scale and parent-child relations, so moving a parent moves its children.
**Usage:** "Add the gun as a child of the camera object and it'll follow your view."
**Related:** scene graph, Group, transform, world position
**Plain:** The common foundation for anything that has a place and direction in the 3D world.
**Simple:** A tray carrying cups: slide the tray and every cup goes with it.

### Group (three.js)
**Meaning:** An Object3D with no visible content of its own, used as a parent to move, rotate, hide or organize several objects together. It is also handy as a pivot point for rotating something off its center.
**Usage:** "Put the door mesh in a Group at the hinge and rotate the group."
**Related:** Object3D, scene graph, pivot point, Mesh in three.js
**Plain:** An invisible folder for objects, so you can handle them as one.
**Simple:** A keyring: the keys stay separate but move together.

### three.js clock and delta (THREE.Clock, Timer)
**Meaning:** Helpers that measure time between frames so movement runs at the same speed on any display. Clock is the older, now deprecated class, and Timer replaces it. Timer is updated once per frame and then returns the same delta to every caller.
**Usage:** "Clock gives almost zero on a second getDelta call in the same frame, switch to Timer."
**Related:** delta time, requestAnimationFrame, game loop, AnimationMixer
**Plain:** A stopwatch that tells the game how long the last picture took, so things move at a steady speed.
**Simple:** Walking a set distance per second, not per step, so short and long strides arrive together.

### window resize handling (three.js aspect update)
**Meaning:** Updating a three.js game when the browser window changes: set the camera's aspect ratio, call updateProjectionMatrix and resize the renderer. Without it the picture is stretched, cropped or blurry.
**Usage:** "Everything looks squashed after rotating the phone, the resize listener doesn't update the camera."
**Related:** PerspectiveCamera, WebGLRenderer, device pixel ratio, responsive design
**Plain:** When the window changes shape, the game must adjust its view to match.
**Simple:** Re-hanging a projector screen and refocusing so the film doesn't look stretched.

### MeshBasicMaterial (three.js)
**Meaning:** A three.js material that shows a color or texture at full brightness and ignores lights and shading. It is cheap and useful for UI planes, baked lighting, debugging and skyboxes.
**Usage:** "If it shows with MeshBasicMaterial but not Standard, you're missing a light."
**Related:** MeshStandardMaterial, baked lighting, unlit shader, Mesh in three.js
**Plain:** A surface that looks the same no matter how the scene is lit.
**Simple:** A glow-in-the-dark sticker: visible in a dark room, with no shadows on it.

### MeshPhysicalMaterial (three.js)
**Meaning:** An extension of three.js's standard physically based material with extra effects such as clearcoat, transmission for glass, sheen for fabric and iridescence. The extras add shader cost, so use them only where visible.
**Usage:** "Only the car paint needs Physical with clearcoat, keep everything else Standard."
**Related:** MeshStandardMaterial, PBR, transmission, environment map
**Plain:** A richer surface type for realistic glass, glossy paint or velvet, at a higher price in speed.
**Simple:** The premium finish options at a car dealer: nicer shine, extra cost.

### ShaderMaterial and RawShaderMaterial (three.js)
**Meaning:** three.js materials that run your own vertex and fragment shaders. ShaderMaterial adds common attributes, uniforms and helper code for you, while RawShaderMaterial adds almost nothing, so you declare everything yourself.
**Usage:** "Use ShaderMaterial for the water, I don't want to redeclare the matrices."
**Related:** GLSL, uniforms in three.js, onBeforeCompile, fragment shader
**Plain:** Materials where you write the small graphics programs that decide how a surface is drawn.
**Simple:** A recipe from scratch with a stocked pantry, versus the same with an empty one.

### onBeforeCompile (three.js)
**Meaning:** A hook on three.js materials that lets you edit the shader source before it is compiled, typically by replacing chunks. It keeps built-in lighting and shadows while adding effects, but the edits can break when three.js changes its shader code.
**Usage:** "Inject the wind sway in onBeforeCompile so the grass still receives shadows."
**Related:** ShaderMaterial and RawShaderMaterial, shader chunk, vertex shader, uniforms in three.js
**Plain:** A chance to slip your own lines into the engine's ready-made graphics program just before it is used.
**Simple:** Adding one extra step to a printed recipe instead of writing a new cookbook.

### uniforms in three.js
**Meaning:** Values passed from JavaScript to a shader that stay the same for every vertex and pixel in a draw, such as time, color or a texture. Update a uniform's value property and the shader sees it on the next render.
**Usage:** "Bump the uTime uniform each frame or the waves stand still."
**Related:** ShaderMaterial and RawShaderMaterial, GLSL, varying, attribute
**Plain:** Settings the game's main code hands to the graphics program, which it can change while running.
**Simple:** A thermostat dial outside the oven: turn it and the whole inside responds.

### TextureLoader and LoadingManager (three.js)
**Meaning:** TextureLoader fetches image files and creates textures asynchronously. A LoadingManager can be shared between loaders to track overall progress, completion and errors, which is useful for a loading bar.
**Usage:** "Start the game from the manager's onLoad, otherwise the first frames are black boxes."
**Related:** asset loading, GLTFLoader, texture, loading screen
**Plain:** Tools that fetch the game's pictures and report how far the downloading has got.
**Simple:** Waiting for all deliveries and ticking them off before opening the shop.

### CubeTexture and scene.environment (three.js)
**Meaning:** A CubeTexture is six images forming the inside of a box, usable as a background. Assigning an environment texture to scene.environment lights and reflects physically based materials that don't set their own map.
**Usage:** "Set scene.environment or the metal parts will look almost black."
**Related:** environment map, skybox, RGBELoader and PMREMGenerator, metalness
**Plain:** Pictures of the surroundings, used as the sky and as what shiny things reflect.
**Simple:** A chrome kettle looks like metal only because there is a kitchen around it to mirror.

### RGBELoader and PMREMGenerator (three.js HDR lighting)
**Meaning:** RGBELoader, renamed HDRLoader in newer releases, reads .hdr images with a wide brightness range. PMREMGenerator prefilters such an image into blurred levels so rough and smooth materials reflect it correctly.
**Usage:** "Load the studio HDR and set it as the environment, the lighting improves instantly."
**Related:** HDRI, environment map, CubeTexture and scene.environment, roughness
**Plain:** Tools that turn a special high-brightness photo of a place into realistic lighting for your objects.
**Simple:** Bringing the light of a real studio into your scene by photographing all of it.

### three.js color space (SRGBColorSpace, ColorManagement)
**Meaning:** Settings that tell three.js how to interpret and output colors. Color textures are marked SRGBColorSpace, data maps such as normal or roughness stay linear, and the renderer converts the final image. Mistakes look washed out or too dark.
**Usage:** "Your base color texture isn't tagged as sRGB, that's why it's pale."
**Related:** linear color space, sRGB, three.js tone mapping, normal map
**Plain:** Rules for reading and showing colors so pictures look the way the artist made them.
**Simple:** Telling a cook whether a recipe is in cups or grams before they measure.

### three.js tone mapping (ACESFilmicToneMapping, toneMappingExposure)
**Meaning:** Renderer settings that compress very bright lighting values into the range a screen can show. ACES filmic and other curves change contrast and color, and toneMappingExposure brightens or darkens the result.
**Usage:** "Turn on ACES and lower the exposure, the sky is blown out."
**Related:** HDR, exposure, three.js color space, post-processing
**Plain:** A way of squeezing extremely bright and dark values so the picture looks balanced on screen.
**Simple:** A camera's automatic brightness adjustment that keeps a sunny window from turning pure white.

### three.js shadows (castShadow, receiveShadow, shadow camera)
**Meaning:** Shadows need several switches: enable the renderer's shadow map, set castShadow on the light and casting objects, and receiveShadow on surfaces. A directional light's shadow camera bounds must cover the area, and tighter bounds give sharper results.
**Usage:** "No shadow at all? Check the renderer flag, then the shadow camera size."
**Related:** shadow map, DirectionalLight, shadow acne, shadow bias
**Plain:** You have to tell the game which lights and objects make shadows and which surfaces show them.
**Simple:** Setting a stage: switch on the spotlight, choose what blocks it and what the shadow falls on.

### AmbientLight and DirectionalLight (three.js)
**Meaning:** AmbientLight brightens every surface equally from no direction, so it adds no shape or shadows. DirectionalLight shines parallel rays like the sun, creating shading and able to cast shadows. Scenes often combine both.
**Usage:** "Keep the ambient low and let the DirectionalLight do the shaping."
**Related:** HemisphereLight, PointLight, three.js shadows, MeshStandardMaterial
**Plain:** One light fills in everything evenly, the other comes from one direction like sunlight.
**Simple:** A cloudy day lights all sides softly, while the sun through a window makes bright and dark sides.

### PointerLockControls (three.js)
**Meaning:** A three.js addon that hides and locks the mouse pointer and turns mouse movement into camera rotation, as in first-person games. The lock must start from a user click, and walking is coded separately.
**Usage:** "Add a click to play overlay, the browser won't lock the pointer on its own."
**Related:** Pointer Lock API, first-person camera, mouse look, keyboard input
**Plain:** It lets the mouse turn your view in a browser game without the cursor leaving the window.
**Simple:** Grabbing a camera on a swivel: moving your hand turns the view endlessly in any direction.

### TransformControls (three.js)
**Meaning:** A three.js addon that shows draggable arrows and rings on an object for moving, rotating or scaling it in the scene, as in level editors. Disable orbit controls while dragging so both don't react.
**Usage:** "Listen for dragging-changed and switch OrbitControls off."
**Related:** OrbitControls, gizmo, raycasting, level editor
**Plain:** Little handles you drag with the mouse to move or turn a 3D object.
**Simple:** The corner handles you pull to resize a picture in a slideshow, but in three dimensions.

### CSS2DRenderer and CSS3DRenderer (three.js labels)
**Meaning:** Addon renderers that position HTML elements using 3D coordinates. CSS2DRenderer keeps labels flat and facing the viewer, while CSS3DRenderer rotates and scales elements in perspective. They layer over the canvas, so scene objects don't naturally hide them.
**Usage:** "Use CSS2DRenderer for name tags, the text stays crisp and clickable."
**Related:** HTML overlay, billboard, Object3D, world to screen projection
**Plain:** Ways to pin ordinary web page text and boxes onto points in a 3D scene.
**Simple:** Sticky labels on a glass pane lined up with the things behind it.

### Points and PointsMaterial (three.js)
**Meaning:** A three.js object that draws each vertex of a geometry as a square dot or sprite, with size and texture set by PointsMaterial. Thousands render in one draw call, which suits stars, snow and simple particles.
**Usage:** "Make the starfield one Points object, not ten thousand little meshes."
**Related:** BufferGeometry, particle system, draw calls, sprite
**Plain:** An efficient way to show huge numbers of tiny dots.
**Simple:** Sprinkling a whole handful of glitter in one throw instead of gluing each speck.

### Line2 fat lines (three.js)
**Meaning:** Addon classes, Line2 with LineGeometry and LineMaterial, that draw lines of chosen width by building them from triangles. They exist because the basic line material's linewidth setting is ignored by WebGL on most platforms.
**Usage:** "linewidth does nothing, switch the path outline to Line2."
**Related:** LineBasicMaterial, three.js examples and addons, BufferGeometry, material resolution
**Plain:** The way to get thick lines, since ordinary ones stay hair thin.
**Simple:** Using a strip of ribbon where a thread is too fine to see.

### CanvasTexture and VideoTexture (three.js)
**Meaning:** Textures fed from live sources. CanvasTexture shows a 2D canvas you draw on and needs needsUpdate set after changes. VideoTexture shows a playing video element and refreshes by itself.
**Usage:** "Draw the scoreboard on a canvas and flag the texture only when the score changes."
**Related:** canvas element, texture, Mesh in three.js, autoplay policy
**Plain:** They put a live drawing or a video onto the surface of a 3D object.
**Simple:** A TV set inside a dollhouse that shows a real moving picture.

### WebGLRenderTarget (three.js)
**Meaning:** An off-screen buffer the renderer can draw into, whose texture can then be used on a material or processed further. It powers mirrors, security monitors, portals and post-processing passes.
**Usage:** "Render the minimap into a small render target and put it on a plane."
**Related:** render to texture, post-processing, WebGLRenderer, portal effect
**Plain:** The game draws a view into a hidden picture first, then uses that picture somewhere else.
**Simple:** Taking a photo of one room and hanging it as a picture in another.

### three.js layers
**Meaning:** A bitmask on objects, cameras and raycasters that controls what each one considers. A camera renders only objects sharing a layer with it, which helps hide helpers, split views or limit picking.
**Usage:** "Put the debug gizmos on layer 1 and enable it only on the editor camera."
**Related:** raycaster, PerspectiveCamera, Object3D, collision layer
**Plain:** Tags that decide which objects a viewpoint or click test can notice.
**Simple:** Colored glasses that reveal only the writing in matching ink.

### renderer.info (three.js stats)
**Meaning:** A property of the three.js renderer reporting draw calls, triangles and points rendered, plus geometries and textures held in memory. A steadily rising memory count often means resources aren't being disposed.
**Usage:** "Texture count climbs every level reload, renderer.info shows we never call dispose."
**Related:** draw calls, dispose, memory leak, stats.js
**Plain:** A small report on how much work and memory your 3D scene is using.
**Simple:** The dashboard in a car showing fuel use and engine speed.

### stats.js
**Meaning:** A tiny JavaScript widget that shows frames per second, frame time in milliseconds and optionally memory in a corner of the page. It is a quick way to spot performance drops while developing.
**Usage:** "Keep stats.js on in dev builds and watch the milliseconds panel."
**Related:** frame rate, frame time, renderer.info, profiler
**Plain:** A little on-screen meter showing how smoothly the game is running.
**Simple:** A speedometer clipped to the corner of the screen.

### three.js examples and addons (three/addons)
**Meaning:** Optional modules shipped with three.js but outside its core, such as loaders, camera controls and post-processing passes, imported from three/addons. The official examples demonstrate them and are a common starting point.
**Usage:** "Import OrbitControls from three/addons, it isn't on the THREE object."
**Related:** GLTFLoader, OrbitControls, EffectComposer, ES modules
**Plain:** Extra ready-made pieces that come with the library but must be added one by one.
**Simple:** Extra bits in a drill box: included, but you fit the one you need.

### black screen in three.js (nothing renders)
**Meaning:** A common symptom with usual causes: render never called, objects not added to the scene, camera inside or facing away from them, clipping distances wrong, no light for lit materials or a zero-sized canvas. The browser console often helps.
**Usage:** "Black screen? Swap in MeshBasicMaterial and move the camera back first."
**Related:** scene in three.js, PerspectiveCamera, MeshBasicMaterial, browser console
**Plain:** The game shows nothing, usually because a light, a viewpoint or a drawing step is missing.
**Simple:** A blank photo: lens cap on, camera pointed the wrong way or the lights off.

### CORS error when loading assets (texture blocked)
**Meaning:** The browser refuses to use a file from another origin unless that server allows it, and pages opened straight from disk are restricted too. Serve the game over a local or web server and configure the asset host's headers.
**Usage:** "The textures are blocked by CORS because you opened index.html from the file system."
**Related:** CORS, local dev server for web games, same-origin policy, CDN
**Plain:** The browser blocks files from another place unless that place gives permission. CORS means cross-origin resource sharing.
**Simple:** A building that lets in outside deliveries only if the sender is on the approved list.

### local dev server for web games (Vite)
**Meaning:** A small web server on your own machine that serves the game while you build it, needed because modules and model files don't load reliably from disk. Vite also reloads changes quickly and bundles the release build.
**Usage:** "Run the Vite dev server and open the network address on your phone to test."
**Related:** Vite, hot module replacement, bundler, CORS error when loading assets
**Plain:** A mini website running on your computer so you can try your game as the browser expects.
**Simple:** A dress rehearsal on a home stage set up like the real theater.

### useFrame (React Three Fiber)
**Meaning:** A React Three Fiber hook that runs your function every rendered frame, receiving the scene state and the time since the last frame. Change objects through refs there, because setting React state every frame forces costly re-renders.
**Usage:** "Rotate the coin in useFrame with a ref, not with useState."
**Related:** React Three Fiber, delta time, ref, requestAnimationFrame
**Plain:** A place to put code that should run each time the picture is redrawn.
**Simple:** A flipbook artist nudging the drawing a little on every page.

### useThree and useLoader (React Three Fiber)
**Meaning:** Two React Three Fiber hooks. useThree gives access to the renderer, camera, scene and viewport size. useLoader loads assets with a three.js loader, caches them and works with Suspense. Both run inside the Canvas component.
**Usage:** "Wrap the model in Suspense, useLoader will suspend until the file arrives."
**Related:** React Three Fiber, Suspense, useFrame, TextureLoader and LoadingManager
**Plain:** One helper lets a component reach the 3D scene, the other fetches files like models and pictures.
**Simple:** A backstage pass to the equipment, and a runner who fetches props and remembers where they are.

### react-three-rapier
**Meaning:** A library that wraps the Rapier physics engine for React Three Fiber. You place a Physics component, wrap meshes in rigid bodies and colliders declaratively, and react to collisions with event handlers.
**Usage:** "Wrap the crate in a RigidBody and it falls without any extra code."
**Related:** Rapier, React Three Fiber, rigid body, collider
**Plain:** An add-on that gives web 3D objects gravity and collisions using the same style as the rest of the page code.
**Simple:** Flicking a switch that makes your toy blocks obey gravity and bump into each other.

### react-postprocessing (pmndrs postprocessing)
**Meaning:** React components for screen effects such as bloom, vignette and depth of field in React Three Fiber, built on the pmndrs postprocessing library. It merges compatible effects into fewer passes, which costs less than chaining many.
**Usage:** "Add bloom through EffectComposer and only let the neon signs exceed the threshold."
**Related:** post-processing, bloom, React Three Fiber, EffectComposer
**Plain:** Ready-made filters for the whole picture, such as glow or blur, applied efficiently.
**Simple:** Photo filters for a live game, combined in one go instead of one after another.

### Theatre.js
**Meaning:** A JavaScript animation library with a visual timeline editor for the browser. Developers use it to keyframe cameras, objects and values in web 3D scenes, then play the saved animation in the finished site or game.
**Usage:** "Keyframe the intro camera move in Theatre.js instead of guessing numbers in code."
**Related:** keyframe, timeline editor, tween, React Three Fiber
**Plain:** A tool for choreographing movement on a timeline, directly in the browser.
**Simple:** A video editing timeline, but what you move around are things in your 3D scene.

### Spline design tool (web 3D)
**Meaning:** A browser-based 3D design tool for building simple interactive scenes with materials, animation and events, then embedding or exporting them to websites. It favors designers and small interactive pieces over complex game logic.
**Usage:** "The landing page mascot is a Spline scene, watch the file size before shipping it."
**Related:** web 3D, embed, glTF, interaction design
**Plain:** An online program for making clickable 3D graphics without much coding.
**Simple:** A drag-and-drop poster maker, for little 3D scenes that react to your mouse.

### Triplex (React Three Fiber editor)
**Meaning:** An open-source visual editor for React Three Fiber projects, available as a VS Code extension, that shows components as a 3D scene you can select and adjust, writing changes back to the source code. It bridges hand coding and a scene editor.
**Usage:** "Nudge the lights in Triplex and commit the changed JSX."
**Related:** React Three Fiber, scene editor, JSX, visual scripting
**Plain:** A tool that lets you arrange a coded 3D scene by clicking and dragging, and updates the code for you.
**Simple:** Rearranging furniture by hand while the floor plan redraws itself.

### Arcade Physics (Phaser)
**Meaning:** Phaser's lightweight physics system using axis-aligned rectangles and circles. It handles velocity, gravity and collisions cheaply but has no realistic rotation or complex shapes, for which Phaser also offers Matter.js.
**Usage:** "Arcade Physics is enough for a platformer, we don't need Matter."
**Related:** Phaser, AABB, Matter.js, collider
**Plain:** A simple set of movement and bumping rules for 2D web games, built for speed rather than realism.
**Simple:** Boxes on rails: they slide, drop and bump into each other, but never tip over.

### Phaser scene (preload, create, update)
**Meaning:** The unit Phaser games are organized into, such as menu or level. preload queues assets, create builds objects once they are loaded, and update runs every frame. Several scenes can run at once, for example a HUD over gameplay.
**Usage:** "You're creating the sprite in update, so you get a new one every frame. Move it to create."
**Related:** Phaser, game loop, asset loading, HUD
**Plain:** One screen or part of a game, with a step to fetch files, a step to set up and a step that repeats.
**Simple:** Putting on a play: collect props, set the stage, then perform moment by moment.

### Phaser tweens and timers
**Meaning:** Built-in Phaser helpers. A tween smoothly changes properties, such as position or alpha, over a duration with easing. A timer event calls a function after a delay or repeatedly, and both pause with their scene.
**Usage:** "Use a tween for the coin pop and a time event to respawn it, not setTimeout."
**Related:** easing, delayed call, Phaser scene, animation
**Plain:** One tool slides or fades things smoothly, the other does something after a wait.
**Simple:** A dimmer that fades the light gently, and a kitchen timer that rings later.

### Pixi container and ticker (PixiJS)
**Meaning:** In PixiJS, a Container groups display objects so they move, scale and fade together, and the Ticker calls your update functions each frame. Together they form the base of a 2D scene and its loop.
**Usage:** "Scroll the world by moving one container and update it from the app ticker."
**Related:** PixiJS, sprite, game loop, delta time
**Plain:** One holds items as a group, the other is the regular beat on which the game updates them.
**Simple:** A tray of figurines that you slide as one, nudged at every tick of a metronome.

### Excalibur.js
**Meaning:** An open-source 2D game engine for the web written in TypeScript, built around scenes and actors, with physics, collisions, sprites, audio and input. Its typing helps editors catch mistakes early.
**Usage:** "We picked Excalibur for the jam because the team already writes TypeScript."
**Related:** TypeScript, actor, scene, HTML canvas
**Plain:** A free toolkit for making flat browser games in TypeScript, a stricter form of JavaScript.
**Simple:** A starter workshop for browser games with the benches and tools already set out.

### melonJS
**Meaning:** A lightweight open-source JavaScript engine for web games, with sprites, collision handling, audio and support for maps made in the Tiled editor. It began as a 2D engine, and newer versions add 3D meshes and cameras.
**Usage:** "Draw the levels in Tiled and load them straight into melonJS."
**Related:** Tiled, tilemap, sprite sheet, HTML canvas
**Plain:** A small free toolkit for building games, mostly flat 2D ones, that run in a web browser.
**Simple:** A compact art kit: not everything imaginable, but what a small picture needs.

### p5.js
**Meaning:** A JavaScript library for creative coding with simple drawing, input and sound functions, built around setup and draw. Beginners and jam developers use it for sketches, prototypes and small games.
**Usage:** "Mock up the mechanic in p5.js before we build it in the real engine."
**Related:** creative coding, HTML canvas, game loop, prototype
**Plain:** A friendly tool for drawing shapes and making things move on a web page with very little code.
**Simple:** A box of crayons for programming: quick to pick up and great for trying ideas.

### planck.js (Box2D for JavaScript)
**Meaning:** A JavaScript rewrite of the Box2D 2D physics engine, with rigid bodies, shapes, joints and contact events. It only simulates, so drawing is done by your canvas code or a rendering library, and units are meters rather than pixels.
**Usage:** "Convert pixels to meters before handing positions to planck, or everything moves in slow motion."
**Related:** Box2D, rigid body, joint, physics timestep
**Plain:** A library that works out how flat objects fall, collide and swing, leaving the drawing to you.
**Simple:** A referee who decides where every ball ends up, while someone else paints the match.

### Emscripten
**Meaning:** A toolchain that compiles C and C++ code to WebAssembly with JavaScript glue, mapping graphics, audio, files and input to browser features. Game developers use it to bring native engines and games to the web.
**Usage:** "The port builds with Emscripten, but the blocking main loop has to become a callback."
**Related:** WebAssembly, WebGL, SDL, main loop
**Plain:** A translator that turns programs written for computers into a form that runs in a web page.
**Simple:** Dubbing a film into another language so a new audience can follow it.

### localStorage saves (browser save data)
**Meaning:** Keeping small save data in the browser as text key-value pairs. It is simple and synchronous but limited to a few megabytes, editable by players and lost if site data is cleared.
**Usage:** "Store the save as versioned JSON in localStorage and handle parse errors."
**Related:** IndexedDB, serialization, save versioning, cloud save
**Plain:** The browser keeps a small note of your progress on your device, which can disappear if you clear browsing data.
**Simple:** A sticky note on your own monitor: handy, small, and gone if someone tidies the desk.

### IndexedDB for games
**Meaning:** The browser's asynchronous database for larger structured data and binary files. Games use it to cache assets and hold bigger saves. Storage is still limited by quotas and can be cleared by the user or browser.
**Usage:** "Cache the level packs in IndexedDB so the second launch doesn't download them again."
**Related:** localStorage saves, Service worker caching, storage quota, asset caching
**Plain:** A roomier storage space inside the browser for a game's files and progress.
**Simple:** A filing cabinet compared with a sticky note: more space, but you open a drawer and wait a moment.

### Service worker caching for games (offline web game)
**Meaning:** A script running between the page and the network that stores game files and serves them later, allowing faster or offline starts. Versioning the cache matters, or players keep receiving an old build after updates.
**Usage:** "Bump the cache version or the service worker will keep serving last week's bundle."
**Related:** progressive web app, cache invalidation, IndexedDB for games, asset loading
**Plain:** The browser keeps copies of the game so it can start without downloading everything, sometimes with no internet.
**Simple:** A pantry stocked ahead: you can cook without going to the shop, but must replace old items.

### mobile browser games (touch, viewport, 100vh)
**Meaning:** Running web games on phones brings touch input, small screens, shifting address bars that make 100vh taller than the visible area, audio that needs a tap to start, limited memory and heat. Testing on real devices is necessary.
**Usage:** "The jump button hides under the address bar, use dynamic viewport units or the visual viewport."
**Related:** viewport, touch controls, safe area, autoplay policy
**Plain:** Games in a phone's browser must cope with fingers, small screens and toolbars that cover part of the view.
**Simple:** Serving dinner on a small wobbly tray instead of a big table: everything has to fit and stay reachable.

### preventing page scroll in games (touch-action, keydown)
**Meaning:** Stopping the browser from scrolling or zooming while the player uses controls. Set CSS touch-action none on the game area and call preventDefault on keydown for arrows and space, only while the game has focus.
**Usage:** "Space bar scrolls the page, preventDefault it while the canvas is focused."
**Related:** touch-action, preventDefault, keyboard input, focus
**Plain:** It keeps the page still when you press arrows or swipe to play.
**Simple:** Taping down a tablecloth so it doesn't slide every time you reach across.

### fullscreen and orientation lock (Fullscreen API)
**Meaning:** Browser APIs that let a web game fill the screen and, on some devices, fix it to landscape or portrait. Fullscreen must be requested from a user action, and support varies, notably on phones, so the layout must work without it.
**Usage:** "Hang the fullscreen request on the Play button, calling it on page load just gets rejected."
**Related:** user gesture, Screen Orientation API, mobile browser games, responsive design
**Plain:** A button can make the game take the whole screen and sometimes keep it sideways, but not every device allows it.
**Simple:** Asking a guest to turn off the room lights for a film: you can ask at the right moment, not force it.

### iframe embedding (itch.io embed, sandbox attribute)
**Meaning:** Running a web game inside a frame on another page, as game portals do. The sandbox and allow attributes limit features such as fullscreen or pointer lock, and browsers may restrict the frame's storage and require a click for keyboard focus and audio.
**Usage:** "Saves work locally but vanish in the embed, test inside an iframe before you upload."
**Related:** sandboxed iframe, localStorage saves, autoplay policy, itch.io
**Plain:** Your game plays in a window inside someone else's page, with some abilities switched off by that page.
**Simple:** Running a stall inside another shop: you follow their house rules about what you may use.

### tree shaking three.js (bundle size)
**Meaning:** Letting the bundler drop unused parts of libraries from the build to shrink downloads. It works with ES module imports, but core parts of three.js such as the renderer stay large, so compressing and lazy loading matter too.
**Usage:** "The bundle is mostly renderer anyway, tree shaking won't save much without splitting the menu out."
**Related:** tree shaking, Vite, code splitting, bundle size
**Plain:** Leaving out the pieces of a code library your game never uses, so it downloads faster.
**Simple:** Packing only the tools you need from the shed, although the heavy toolbox still comes along.

### Brotli and gzip for web builds (compressed wasm)
**Meaning:** Server-side compression that shrinks game files such as JavaScript and WebAssembly during download. Brotli usually compresses smaller than gzip. Pre-compressed files need matching Content-Encoding and Content-Type headers, or the game may fail to load.
**Usage:** "The web build errors on startup because the host serves .br files without the encoding header."
**Related:** WebAssembly in games, Content-Encoding header, load time, CDN
**Plain:** Files are squeezed small for sending and unpacked by the browser on arrival.
**Simple:** Vacuum-packing bedding for a move: smaller in transit, but whoever opens it must know it was packed that way.

### WebGL draw call limit in browsers (JavaScript overhead)
**Meaning:** Web games hit CPU limits from draw calls sooner than native ones, because each call passes through JavaScript and the browser's validation layer. There is no fixed limit, but merging geometry, instancing and texture atlases cut the count.
**Usage:** "We're CPU bound at a few thousand draw calls, instance the trees."
**Related:** draw calls, instancing, texture atlas, renderer.info
**Plain:** Each separate thing the game asks the browser to draw costs time, so it pays to ask fewer, bigger things.
**Simple:** Ordering one big grocery delivery instead of a hundred separate trips for single items.

### WebGPU compute particles (storage buffers)
**Meaning:** Simulating particles on the graphics card in the browser: a compute shader updates positions and velocities held in storage buffers, and the renderer draws from the same data. The CPU no longer moves each particle, allowing far higher counts.
**Usage:** "Keep the particle state in a storage buffer and never read it back to JavaScript."
**Related:** WebGPU, compute shader, WGSL, GPU particles
**Plain:** The graphics chip moves all the tiny particles itself, so a web page can show huge swarms of them.
**Simple:** Each bird in a flock steering itself instead of one keeper moving them all by hand.

### Gaussian splat viewer on the web (Spark, splat loaders)
**Meaning:** A browser viewer that renders scenes captured as millions of soft colored blobs, using libraries such as Spark for three.js. It handles loading and depth sorting. Files can be large, and splats lack ordinary collision geometry.
**Usage:** "The splat of the castle looks great, but we need a simple collision mesh to walk in it."
**Related:** Gaussian splatting, photogrammetry, three.js, point cloud
**Plain:** A way to show a photographed real place in 3D in a web page, built from many fuzzy dots.
**Simple:** A pointillist painting you can walk around, made of countless soft dabs of color.

### WebRTC in browser games (data channels)
**Meaning:** A browser technology for direct peer-to-peer connections, whose data channels can send game messages unordered and without retransmission for low delay. It needs a signaling server to connect players and often STUN or TURN to get through routers.
**Usage:** "Send positions over an unreliable data channel and chat over a reliable one."
**Related:** peer-to-peer, signaling server, TURN server, WebSocket game loop
**Plain:** It lets two players' browsers talk to each other directly, after a helper server introduces them.
**Simple:** A friend gives you both each other's phone number, then you talk without them.

### WebSocket game loop (socket server)
**Meaning:** A multiplayer setup where browsers keep a WebSocket open to a server that runs the game at a fixed tick rate, takes in inputs and broadcasts state. Delivery is ordered and reliable, so a lost packet can delay everything behind it.
**Usage:** "The server ticks at a fixed rate and clients interpolate between the snapshots."
**Related:** authoritative server, tick rate, interpolation, WebRTC in browser games
**Plain:** Each player's browser stays on an open line to a central computer that keeps everyone's game in step.
**Simple:** A conference call with a referee who reports the score to everyone at regular intervals.
