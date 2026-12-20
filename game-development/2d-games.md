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
