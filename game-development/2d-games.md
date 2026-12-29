# 2D Games

Terms for sprites, tilemaps and other 2D game building blocks.

### parallax scrolling
**Meaning:** A 2D technique where background layers scroll at different speeds relative to the camera, with distant layers moving slower, creating an illusion of depth. Usually implemented as a per-layer scroll factor.
**Usage:** "Set the mountains to a 0.2 parallax factor and the trees to 0.6 so the scene feels deep."
**Related:** sprite, tilemap, camera follow, depth cue
**Plain:** A trick in 2D games where far-away background pictures slide more slowly than near ones, making a flat scene look deep.
**Simple:** Like looking out a train window: nearby fences rush past while distant hills barely move.

### sprite (2D sprite, sprite renderer)
**Meaning:** A 2D image drawn as a game object, usually a textured quad positioned by a transform, often cut from a sprite sheet or texture atlas. The basic unit of 2D graphics for characters, items and effects.
**Usage:** "Pack the enemy sprites into one atlas so they batch into a single draw call."
**Related:** flipbook texture (sprite sheet animation), texture atlas, tilemap, draw call
**Plain:** A flat picture in a game, like a character or coin, that can be moved around the screen.
**Simple:** Like a paper cut-out puppet you slide across a stage backdrop.

### tilemap (tileset, tile-based level)
**Meaning:** A grid where each cell references a tile from a tileset, used to build 2D levels from small reusable images. Tiles can carry collision and metadata, and engines render them efficiently in chunks.
**Usage:** "Paint the platforms on the tilemap and give the ground tiles a composite collider."
**Related:** sprite, tile collision, autotiling, level design
**Plain:** A way of building 2D game levels from a grid of small, reusable square pictures, like ground, wall and grass pieces.
**Simple:** Like building a floor from bathroom tiles chosen from a box of a few designs.

### isometric projection (isometric view)
**Meaning:** A parallel projection that shows three axes at equal angles, giving a 3D-looking top-down view without perspective. Games usually use a 2:1 dimetric approximation and need depth sorting so objects overlap correctly.
**Usage:** "The tiles are 64 by 32 for the 2:1 isometric look, and we sort by the tile's y."
**Related:** perspective vs orthographic projection (camera projection), tilemap (tileset, tile-based level), sorting layers and order in layer (2D draw order)
**Plain:** A way of drawing a game world from an angle above so you see tops and sides, but faraway things don't get smaller.
**Simple:** Like a city-building game where you look down at a corner of each house and every house stays the same size.

### nine-slice scaling (9-slice sprite)
**Meaning:** Splitting an image into a three-by-three grid so the four corners keep their size, the edges stretch or tile in one direction and the centre fills the rest, letting one small image make UI panels and buttons of any size.
**Usage:** "Make the dialog frame a nine-slice so it doesn't blur the corners when the text gets longer."
**Related:** sprite (2D sprite, sprite renderer), UI scaling and resolution independence (safe areas), texture atlas (packing)
**Plain:** A trick for stretching a picture of a box or button so its corners stay sharp while only the middle and edges grow.
**Simple:** Like a picture frame where the fancy corners stay the same while the straight sides get longer for a bigger photo.

### pixel-perfect rendering (pixel art camera)
**Meaning:** Rendering low-resolution pixel art so each art pixel maps to a whole number of screen pixels, using integer scaling, point filtering and pixel snapping, which prevents blurry, uneven or shimmering pixels when the camera moves.
**Usage:** "Turn on the pixel-perfect camera; at 1.5x scale some pixels were doubling and others weren't."
**Related:** pixel art, sprite (2D sprite, sprite renderer), texture filtering (point, bilinear, trilinear)
**Plain:** Displaying blocky, retro-style game art so every tiny square stays crisp and the same size, even when the screen is bigger.
**Simple:** Like enlarging a cross-stitch pattern by exactly double or triple, so every stitch stays an even square.

### sorting layers and order in layer (2D draw order)
**Meaning:** Settings that decide which 2D sprites draw on top of others: sprites are grouped into named layers such as background, characters and foreground, and an order number sorts them within each layer, often supplemented by sorting on Y position.
**Usage:** "Put the tree canopy on the foreground sorting layer so the player walks behind it."
**Related:** sprite (2D sprite, sprite renderer), isometric projection (isometric view), painter's algorithm
**Plain:** Rules telling a 2D game which pictures to draw in front of others, so characters can walk behind trees or in front of walls.
**Simple:** Like stacking paper cut-outs on a table: whatever goes down last sits on top.

### 2D skeletal animation (cutout animation)
**Meaning:** Animating 2D characters by attaching sprite parts or a deformable mesh to a bone hierarchy and keyframing the bones, instead of drawing every frame. Tools such as Spine and engine 2D animation packages support skinning, IK and blending.
**Usage:** "Switch the boss to 2D skeletal animation; frame-by-frame was 400 sprites per move."
**Related:** skeletal animation (skeleton), skinning / vertex skinning, sprite (2D sprite, sprite renderer), IK/FK (Inverse/Forward Kinematics)
**Plain:** Moving a flat 2D character by giving it bones and bending them, rather than drawing a new picture for every step of the movement.
**Simple:** Like a paper puppet with pinned joints: move the arm piece and you get a new pose without redrawing.

### autotiling (rule tiles)
**Meaning:** A tilemap feature that picks the correct tile variant automatically from each cell's neighbours, such as edges, corners and inner corners, using rules or bitmasks, so designers paint terrain with one brush instead of placing every border tile.
**Usage:** "Set up a rule tile for the cliffs so the corners fix themselves when you paint."
**Related:** tilemap (tileset, tile-based level), procedural content generation (PCG), editor (level editor / world editor)
**Plain:** A level-making helper that chooses the right edge and corner pieces by looking at the tiles around each spot.
**Simple:** Like a jigsaw that picks the right edge piece for you as soon as you place a piece next to the border.

### Tiled (Tiled Map Editor)
**Meaning:** A free, open-source editor for tile maps with layers, objects, custom properties and automapping rules, whose files can be loaded by nearly every 2D engine and framework.
**Usage:** "Put the spawn points on an object layer in Tiled and read them by class name."
**Related:** tilemap, LDtk, autotiling, level editor
**Plain:** A free program for drawing 2D game levels from tiles.
**Simple:** A mosaic kit whose finished picture works in any game.

### LDtk (Level Designer Toolkit)
**Meaning:** A free 2D level editor with typed entities, automatic tile rules and a world view of connected rooms, made by a developer of Dead Cells.
**Usage:** "Define the chest as an LDtk entity with a loot field, then the code never guesses."
**Related:** Tiled, autotiling, metroidvania, data-driven design
**Plain:** A modern free tool for building 2D levels and linking them into a world.
**Simple:** A dolls' house plan showing every room and how the doors connect.

### Aseprite
**Meaning:** A pixel art editor with layers, frames, onion skinning, palettes and tags, that exports sprite sheets with a data file and can be run from the command line.
**Usage:** "Export from Aseprite with tags so the engine knows which frames are 'run'."
**Related:** pixel art, sprite sheet, onion skinning, animation tags
**Plain:** A drawing program made for small pixel pictures and their animations.
**Simple:** Squared paper and felt pens with a flip-book built in.

### sprite sheet (sprite strip)
**Meaning:** One image containing many frames or sprites in a grid or packed layout, with data on where each lies. Leaving a pixel or two of padding prevents neighbours from bleeding in.
**Usage:** "There's a line above the head, add padding to the sprite sheet."
**Related:** texture atlas, sprite, flipbook texture, texture bleeding
**Plain:** One big picture holding all the small pictures of a character.
**Simple:** A sheet of stickers.

### integer scaling
**Meaning:** Enlarging pixel art only by whole numbers such as 2, 3 or 4, so every pixel stays the same size and square. Leftover screen area is filled with borders or more of the world.
**Usage:** "The face looks wobbly because we scale by 2.5, switch to integer scaling."
**Related:** pixel-perfect rendering, texture filtering, letterboxing, stretch mode
**Plain:** Making small pictures bigger only two, three or four times, never in between.
**Simple:** Building a bigger mosaic by using four equal tiles for each old one.

### limited palette (colour ramp palette)
**Meaning:** Restricting art to a small, chosen set of colours so that everything fits together. Ramps go from dark to light, often shifting hue on the way.
**Usage:** "Everything clashes, redraw it in one 32-colour limited palette."
**Related:** pixel art, hue shifting, palette swap, color script
**Plain:** Using only a few chosen colours for the whole game.
**Simple:** Cooking with five ingredients that go well together.

### hue shifting (colour ramp shading)
**Meaning:** Moving shadows towards cooler and highlights towards warmer hues, or the other way round, instead of just adding black or white. It makes small art look richer.
**Usage:** "The grass looks dirty since you shade with black; hue shift the dark green to blue."
**Related:** limited palette, pixel art, value hierarchy, color temperature
**Plain:** Changing the colour a little in light and shadow, not only its brightness.
**Simple:** Snow shadows that look blue instead of grey.

### jaggies and pixel clusters (pixel line cleanup)
**Meaning:** Uneven steps in a drawn pixel line, and the groups of same-coloured pixels that form shapes. Clean lines change step length gradually, and single stray pixels are avoided.
**Usage:** "Fix the jaggies on the cape, the steps go 3, 1, 4, 1."
**Related:** pixel art, manual anti-aliasing, geometric aliasing, silhouette readability
**Plain:** Bumps in a pixel line that make it look rough.
**Simple:** A staircase where one step is suddenly twice as high.

### sub-pixel animation (pixel art motion)
**Meaning:** Suggesting movement smaller than one pixel by changing the colours of neighbouring pixels, so an idle breath or a turn appears smooth at low resolution.
**Usage:** "The idle only moves a full pixel up and down, use sub-pixel animation on the shoulders."
**Related:** pixel art, idle animation, frame-by-frame animation, anti-aliasing
**Plain:** Making tiny movements by changing colours and not moving the shape.
**Simple:** Lights along a sign that seem to run although no bulb moves.

### frame-by-frame animation (traditional sprite animation)
**Meaning:** Drawing each pose of a movement separately, which gives full control of shape and timing but costs much more work than moving parts of a puppet.
**Usage:** "Do the attack frame by frame and the idle with bones."
**Related:** 2D skeletal animation, smear frames, sprite sheet, timing and spacing
**Plain:** Drawing every single picture of a movement by hand.
**Simple:** A flip-book in the corner of a school notebook.

### 2D lighting with normal maps (lit sprites)
**Meaning:** Giving flat sprites a normal map so they react to light direction and look rounded or carved. It can break a hand-painted style if light is already drawn in.
**Usage:** "Paint the sprites flat if you want normal-mapped lighting, or you get two suns."
**Related:** normal mapping, sprite, URP, shadow caster
**Plain:** Making flat drawings catch the light as if they had depth.
**Simple:** Shining a torch sideways across a coin.

### shadow caster (2D occluder)
**Meaning:** A shape attached to a 2D object that blocks 2D lights and throws a shadow, usually simpler than the sprite's outline.
**Usage:** "Give the crates a square shadow caster, the pixel-exact one kills the frame rate."
**Related:** 2D lighting with normal maps, shadow map, collider, Light Occluder
**Plain:** A simple outline that tells 2D light where to stop.
**Simple:** Your hand in front of a lamp on the wall.

### room-based camera (screen transition)
**Meaning:** A 2D camera that stays inside one room and slides or cuts to the next when the player leaves, as in many metroidvanias.
**Usage:** "Freeze the player during the room transition or they die to enemies they can't see."
**Related:** camera bounds, metroidvania, camera dead zone, LDtk
**Plain:** The view stays in one room and jumps to the next as you go through the door.
**Simple:** Turning the page of a comic book.

### tile collision with slopes (heightmask tiles)
**Meaning:** 2D collision in which each tile stores its floor height per column, so characters can walk on ramps and curves without physics bodies.
**Usage:** "Read the tile height at the feet's centre, not at both corners, or slopes jitter."
**Related:** tilemap, slope handling, character controller, step offset
**Plain:** Letting characters walk smoothly on sloped tiles.
**Simple:** A wheelchair ramp drawn on squared paper.

### tile bleeding (seams between tiles)
**Meaning:** Thin lines between tiles caused by texture sampling just outside a tile's area or by fractional camera positions. Extruded tile edges, point filtering and pixel snapping fix it.
**Usage:** "Those flickering lines are tile bleeding, extrude the tileset by one pixel."
**Related:** edge padding, sprite sheet, texture filtering, pixel-perfect rendering
**Plain:** Fine cracks that show up between neighbouring level tiles.
**Simple:** Wallpaper strips that don't quite meet.

### hit flash (damage flash)
**Meaning:** Colouring a sprite or model white or red for a few frames when it is hit. It is the cheapest clear feedback for damage and must stay short to avoid flicker problems.
**Usage:** "Add an 80 ms hit flash before you spend time on blood effects."
**Related:** hitstop, juice, hit reaction, photosensitivity warning
**Plain:** The character lights up for a moment when it gets hit.
**Simple:** A blink of the car lights when you press the key.
