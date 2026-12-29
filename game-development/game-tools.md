# Game Engines and Creative Tools

Smaller engines, frameworks, art programs and planning tools used to make games.

### Ren'Py
**Meaning:** A free, open source engine for visual novels, using a simple script language for dialogue, choices and character images, with Python for custom logic. Saving, rollback and text skipping are built in.
**Usage:** "It's mostly dialogue and portraits, so Ren'Py gives us saves and rollback for free."
**Related:** visual novel, Twine, branching narrative, dialogue system
**Plain:** A free program for making story games with pictures, text and choices.
**Simple:** Like a ready-made photo album with speech bubbles, where you only add the pictures and the words.

### Twine
**Meaning:** A free, open source tool for writing interactive, branching stories as linked passages on a visual map, published as an HTML page. It is often used to prototype game narrative before engine work starts.
**Usage:** "Write the quest in Twine first so we can click through the branches before anyone builds a level."
**Related:** interactive fiction, branching narrative, narrative scripting language, Ren'Py
**Plain:** A free tool for writing stories in which the reader clicks to choose what happens next.
**Simple:** Like index cards on a cork board joined by string: each string is a choice the reader can follow.

### Construct (Construct 3)
**Meaning:** A commercial 2D game engine that runs in the browser and builds logic from event sheets, lists of conditions and actions, with optional JavaScript. It is popular for web games, prototypes and teaching.
**Usage:** "The marketing team built the mini game in Construct without writing a line of code."
**Related:** GDevelop, visual scripting, HTML5 game, Phaser
**Plain:** A tool for making 2D games in a web browser by listing rules such as when this happens, do that.
**Simple:** Like house rules on the fridge: if the bin is full, take it out. Enough rules make a game.

### GDevelop
**Meaning:** A free, open source game engine that builds games from no-code events and ready-made behaviours and exports to web, mobile and desktop. It is mainly used for 2D games and also supports 3D objects.
**Usage:** "GDevelop's platformer behaviour got us a jumping character in five minutes."
**Related:** Construct, visual scripting, HTML5 game, GameMaker
**Plain:** A free tool for making games by combining ready-made behaviours and simple rules instead of writing code.
**Simple:** Like cooking with a meal kit: the parts are measured out, and you decide how to combine them.

### Cocos Creator (Cocos)
**Meaning:** A game engine with a visual editor and TypeScript scripting for 2D and 3D games, widely used for mobile, web and mini games, especially in China. It grew out of the open source framework Cocos2d-x; its successor, Cocos 4, puts the engine under the MIT licence and separates it from the visual editor.
**Usage:** "The mini game platform wants a tiny package, so we're building it in Cocos Creator."
**Related:** HTML5 game, Phaser, game engine, initial download size
**Plain:** A game-making program often used for small phone and web games.
**Simple:** Like a compact toolbox made for small flats, not for building skyscrapers.

### fantasy console (PICO-8, TIC-80)
**Meaning:** A made-up retro game console that exists only as software, with deliberate limits on screen size, colours, memory and code. PICO-8, for example, offers 128 by 128 pixels and 16 colours; the limits keep projects small and finishable.
**Usage:** "Prototype it on a fantasy console; with 16 colours nobody can argue about the art."
**Related:** pixel art, chiptune, game jam, limited palette
**Plain:** A pretend old game machine that lives on your computer. Its strict limits make it easier to finish small games.
**Simple:** Like writing a poem that must fit on a postcard: less room, but you actually finish it.

### libGDX
**Meaning:** A free, open source Java framework for cross-platform 2D and 3D games on desktop, Android, iOS and the web. It supplies rendering, input, audio and utilities, but no built-in visual editor.
**Usage:** "The team knows Java, so libGDX lets us share code between desktop and Android."
**Related:** MonoGame, raylib, game engine, LÖVE
**Plain:** A set of ready-made Java code for building games that run on several kinds of device.
**Simple:** Like buying good timber and tools instead of flat-pack furniture: you design the table yourself.

### SFML (Simple and Fast Multimedia Library)
**Meaning:** A C++ library with simple interfaces for windows, 2D graphics, audio, input and networking. It is a common step for learners who want to write a game loop themselves without using raw graphics APIs.
**Usage:** "For the course we use SFML: open a window, draw a sprite, poll events, done."
**Related:** SDL, raylib, game loop, OpenGL
**Plain:** A collection of C++ code that makes it easy to open a window, draw pictures and play sounds.
**Simple:** Like training wheels for engine programming: you steer yourself, but you don't fall over at the first corner.

### Playdate
**Meaning:** A small handheld console with a one-bit black and white screen and a fold-out crank as an input. Developers build for it with a free SDK in Lua or C, or with the browser-based tool Pulp.
**Usage:** "On Playdate there's no grey, so every shade has to be a dither pattern."
**Related:** fantasy console, ordered dithering, Lua, homebrew
**Plain:** A tiny handheld game device with a black and white screen and a little crank on the side.
**Simple:** Like a pocket music box for games: turning the handle is part of the fun.

### GB Studio (Game Boy game maker)
**Meaning:** A free, open source drag-and-drop tool for making games that run on the original Game Boy hardware, in emulators or on the web. No programming is required, though custom scripts are possible.
**Usage:** "We made the demo in GB Studio and flashed it to a real cartridge for the booth."
**Related:** homebrew, pixel art, chiptune, visual scripting
**Plain:** A free program for making new games for the old Game Boy without writing code.
**Simple:** Like a modern kit for pressing your own vinyl record that plays on grandad's turntable.

### s&box (Garry's Mod successor)
**Meaning:** A game creation platform and engine from Facepunch, with C# scripting and its own editor and scene system. It began on Valve's Source 2 but got its own renderer in December 2026. Facepunch's engine source is under the MIT licence; some native binaries are not, and selling standalone games needs separate terms.
**Usage:** "If you like Garry's Mod but want C# and a real editor, look at s&box."
**Related:** Source engine, modding and mod support, Roblox Studio, C#
**Plain:** A platform for making and playing community-made games, from the makers of Garry's Mod.
**Simple:** Like a shared workshop where neighbours build toys and everyone can play with them right there.

### Blockbench
**Meaning:** A free, open source editor for low-poly and pixel-textured models, including UV mapping, painting and animation. It is a standard tool for Minecraft models and exports formats such as glTF.
**Usage:** "Make the props in Blockbench so the texture pixels line up with the voxel world."
**Related:** low-poly art style, voxel art, pixel art, glTF
**Plain:** A free program for making blocky 3D models with pixel-style surfaces.
**Simple:** Like building with cardboard boxes and painting them with a chunky square brush.

### MagicaVoxel
**Meaning:** A free voxel editor and path-tracing renderer for building models from small coloured cubes. Exported meshes often need optimising before they are used in a game, since naive export can create many faces.
**Usage:** "The chest looks great in MagicaVoxel, but run greedy meshing before you import it."
**Related:** voxel art, greedy meshing, voxel terrain, Blockbench
**Plain:** A free program for building 3D models out of tiny coloured cubes.
**Simple:** Like stacking sugar cubes into a castle, one coloured cube at a time.

### PureRef
**Meaning:** A lightweight program for arranging reference images on a free canvas that can stay on top of other windows. Artists keep boards open next to their sculpting or painting software.
**Usage:** "Put the armour photos into one PureRef board and share the file with the outsourcer."
**Related:** mood board, concept art, art bible, character artist
**Plain:** A simple pinboard program where artists collect pictures to look at while they work.
**Simple:** Like taping photos around your bathroom mirror while you try to copy a hairstyle.

### Megascans (Quixel Megascans)
**Meaning:** A large library of scanned real-world surfaces, plants and 3D objects from Quixel, owned by Epic Games and offered through the Fab marketplace. Scans still need consistent scale, colour and detail to fit a game's style.
**Usage:** "Use Megascans rocks for the blockout, but grade them so they match our painted trees."
**Related:** photogrammetry, asset store, RealityScan, PBR
**Plain:** A huge collection of 3D scans of real stones, plants and surfaces that artists can place in games.
**Simple:** Like a stock photo library, except that you can walk around the pictures.

### RealityScan (formerly RealityCapture)
**Meaning:** Epic Games' photogrammetry software, which turns photos or laser scans into textured 3D meshes; the desktop program was called RealityCapture until version 2.0, and a mobile app shares the name. Raw results are dense and need cleanup and retopology.
**Usage:** "Shoot two hundred overlapping photos of the statue and let RealityScan build the high poly."
**Related:** photogrammetry, Megascans, retopology, delighting
**Plain:** A program that builds a 3D model of a real object from many photos of it.
**Simple:** Like walking around a statue with a camera and having someone sculpt a copy from your snapshots.

### RizomUV
**Meaning:** A specialist program for UV unwrapping and packing, used when the tools built into modelling software are too slow or waste texture space. It is known for its cutting, straightening and packing features.
**Usage:** "Send the vehicle through RizomUV; the packing gains us a whole texture size."
**Related:** UV mapping, UV packing, texel density, UDIM
**Plain:** A program that specialises in flattening 3D models neatly so that pictures can be put on them.
**Simple:** Like a tailor who only cuts patterns and wastes almost no cloth.

### Material Maker (open source Substance alternative)
**Meaning:** A free, open source node-based tool for creating procedural textures and painting models, built on the Godot engine. It exports finished PBR texture maps to common game engines.
**Usage:** "Material Maker does the brick wall fine, and nobody needs a licence for it."
**Related:** Substance 3D Designer, procedural texturing, Godot Engine
**Plain:** A free program for building surface patterns, such as bricks or rust, by connecting small steps.
**Simple:** Like a chain of kitchen gadgets: grate, mix, press, and out comes the same dough every time.

### Krita
**Meaning:** A free, open source painting program with a strong brush engine, animation timeline and wrap-around mode for seamless textures. It is often used for concept art and hand-painted textures.
**Usage:** "Turn on wrap-around mode in Krita and paint the grass tile without visible seams."
**Related:** tileable texture, hand-painted texturing, concept art, frame-by-frame animation
**Plain:** A free digital painting program that is popular for drawings, textures and simple animation.
**Simple:** Like a full artist's studio on your computer, with every brush already in the jar.

### Plasticity (CAD modeling for artists)
**Meaning:** A 3D modelling program for artists that works with precise solids and curves instead of polygons, making clean cuts and rounded edges quick to produce. The result must be converted to a mesh and usually cleaned up for real-time use.
**Usage:** "Block the rifle in Plasticity, export the high poly, then build the game mesh around it."
**Related:** hard-surface modeling, boolean modeling, CSG, retopology
**Plain:** A 3D program for making precise machine-like shapes with smooth rounded edges.
**Simple:** Like carving a bar of soap with a perfect knife that also rounds every edge for you.

### VRM and VRoid (3D avatar format)
**Meaning:** VRM is an open file format based on glTF for humanoid 3D avatars, storing rig, expressions and usage permissions. VRoid Studio is a free program for making anime-style characters that exports to it.
**Usage:** "Let players import a VRM file so they can use the avatar they already have."
**Related:** glTF, character creator, humanoid rig, blend shapes
**Plain:** A file type for digital characters that work in many apps, and a free program for making such characters.
**Simple:** Like a passport for your avatar: one document that is accepted at many borders.

### Effekseer
**Meaning:** A free, open source particle effect editor with runtimes for several engines and platforms. An artist designs the effect in the standalone tool, and the game plays the exported file.
**Usage:** "The effect was made in Effekseer, so it plays the same in our custom engine and in Unity."
**Related:** particle system, VFX graph, middleware, sub-emitter
**Plain:** A free program for designing sparks, fire and magic effects that can be used in different game engines.
**Simple:** Like a firework designed in one workshop that can be lit in any town.

### Shadertoy
**Meaning:** A website where people write and share pixel shaders that run live in the browser, usually drawing an entire scene from mathematics alone. Copying code needs a licence check, because each shader has its own terms.
**Usage:** "There's a nice water trick on Shadertoy, but check the licence before you port it."
**Related:** fragment shader, ray marching, GLSL, signed distance fields in shaders
**Plain:** A website for writing and sharing small graphics programs that draw pictures with maths.
**Simple:** Like an open sketchbook in a cafe, where everyone draws with formulas instead of pencils.

### Spector.js (WebGL frame capture)
**Meaning:** A browser extension and library that captures a WebGL frame and lists its draw calls, state changes, shaders and textures. It answers why something is invisible or how many draw calls a web scene really makes.
**Usage:** "Capture it with Spector.js; I bet the glow pass draws the whole scene twice."
**Related:** RenderDoc, WebGL, draw call, three.js
**Plain:** A tool that records one picture drawn by a web game and shows every step taken to make it.
**Simple:** Like a slow-motion replay of a chef plating a dish, one movement at a time.

### Machinations (economy simulation tool)
**Meaning:** A browser-based tool for drawing game systems as diagrams of sources, pools, converters and drains and then simulating them. Designers use it to spot inflation or bottlenecks before the economy is built.
**Usage:** "Run the crafting loop through Machinations and see whether gold piles up by day ten."
**Related:** virtual currency sinks and faucets, balance spreadsheet, economy inflation, Monte Carlo simulation
**Plain:** A tool for drawing how money and items flow through a game, then testing it by pressing play.
**Simple:** Like testing a bathtub plan on paper: how fast do the taps fill it, and does the drain keep up?

### articy:draft (narrative design tool)
**Meaning:** A commercial tool for planning game stories, dialogue and characters in linked flow charts with a content database, with export to common engines. Writers can test branches before the game itself can play them.
**Usage:** "The quest branches live in articy, and the build imports them every night."
**Related:** branching narrative, dialogue system, Twine, narrative scripting language
**Plain:** A program for planning and organising the stories, characters and conversations of a game.
**Simple:** Like a detective's wall of photos and strings that you can also click through and play.

### TexturePacker (sprite sheet packer)
**Meaning:** A tool that packs many separate images into compact sprite sheets and writes a data file with their positions. Trimming, padding and extrusion options save memory and avoid seams.
**Usage:** "Turn on extrude in TexturePacker; the tiles are bleeding at the edges."
**Related:** sprite sheet, texture atlas, tile bleeding, PixiJS
**Plain:** A program that arranges many small game pictures tightly on one big picture.
**Simple:** Like packing a suitcase cleverly, with a list on the lid saying where everything is.
