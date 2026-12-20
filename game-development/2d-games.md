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
