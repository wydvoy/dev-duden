# 3D Modeling & Texturing

Terms for meshes, topology, UVs, baking and texturing in game art.

### polygon mesh (vertices, edges, faces)
**Meaning:** The standard way to represent 3D surfaces in games: a set of vertices (points) connected by edges into flat faces, usually triangles or quads, plus per-vertex data such as normals, UVs and colours.
**Usage:** "The mesh has a stray vertex floating off to the side that blows up the bounds."
**Related:** polygon face types (quads, tris, n-gons), surface normal (vertex normal, face normal), UV mapping (UV unwrapping, UV coordinates)
**Plain:** How 3D objects are made in games: lots of points joined by lines into small flat shapes that together form the surface.
**Simple:** Like a geodesic dome built from straight struts and flat panels that together look round.

### polygon face types (quads, tris, n-gons)
**Meaning:** Polygon types in modeling: triangles have three sides, quads four and n-gons five or more. Quads give clean edge loops and predictable subdivision and deformation, while everything is triangulated for the GPU at export.
**Usage:** "Fix the n-gons on the shoulder; they pinch when the arm bends."
**Related:** polygon mesh (vertices, edges, faces), subdivision surface modeling (SubD), support loops (holding edges, control loops)
**Plain:** The kinds of flat shapes a 3D model is built from: three-sided, four-sided, or more. Four-sided ones are easiest to edit and bend nicely.
**Simple:** Like building with tiles: square tiles line up neatly in rows, while odd-shaped ones make awkward gaps when the floor flexes.

### surface normal (vertex normal, face normal)
**Meaning:** A unit vector perpendicular to a surface that lighting uses to decide how light hits it. Face normals belong to each polygon; vertex normals are stored per vertex and interpolated, which makes low-poly shapes look smooth or creased.
**Usage:** "The normals are flipped on that wall, so it renders black from the inside."
**Related:** normal mapping, smoothing groups (hard and soft edges), flat shading vs smooth shading, weighted normals (face-weighted normals)
**Plain:** An arrow pointing straight out of a surface that tells the game which way the surface faces, so light can shine on it correctly.
**Simple:** Like a pin stuck straight out of a ball: it shows which way each spot on the ball faces.

### digital sculpting
**Meaning:** Shaping very dense meshes with brush tools that push, pull, smooth and carve the surface, like working clay. Used to make high-poly characters and props whose detail is later baked onto a game-ready low-poly mesh.
**Usage:** "The sculpt is at 12 million polys; decimate a copy for the bake."
**Related:** ZBrush, high-poly and low-poly (polycount), texture baking (normal map baking, high-to-low bake), retopology
**Plain:** Making detailed 3D models on a computer by pushing and pulling the surface with brushes, much like modelling with clay.
**Simple:** Like shaping a face from clay with your thumbs, but the clay is on screen and you can undo.

### UV seams and UV islands (UV shells)
**Meaning:** UV seams are mesh edges where the surface is cut so it can unfold flat; UV islands are the separate connected pieces of the unwrapped layout. Seam placement controls visible texture breaks, stretching and normal map bake quality.
**Usage:** "Hide the seam under the arm and merge those two islands, the texture breaks right on the chest."
**Related:** UV mapping (UV unwrapping, UV coordinates), UV packing (UV layout efficiency), texture baking (normal map baking, high-to-low bake)
**Plain:** Seams are where a 3D model's surface is cut so it can lie flat for painting; islands are the separate flat pieces that result.
**Simple:** Like the stitched seams on a stuffed toy and the flat fabric pieces it was sewn from.

### asset texel density (texture pixels per meter)
**Meaning:** How many texture pixels cover one unit of surface on a model, such as 512 pixels per meter. Keeping it consistent across assets avoids some objects looking blurry next to sharp ones, and it is budgeted by platform and camera distance.
**Usage:** "Your crate is at 2048 per meter but the wall is 512; match the project texel density."
**Related:** UV mapping (UV unwrapping, UV coordinates), texel density (lighting), texture memory (texture budget), UV packing (UV layout efficiency)
**Plain:** How much texture detail is spread over each bit of a 3D model's surface. Keeping it even stops some objects looking blurry next to sharp ones.
**Simple:** Like printing photos for one wall: if one is grainy and the rest are sharp, the grainy one stands out.

### Substance 3D Painter
**Meaning:** Adobe's widely used application for painting PBR textures directly onto 3D models in layers, with masks, smart materials and baked mesh maps, then exporting texture sets configured for a target game engine.
**Usage:** "Export from Substance Painter with the Unreal preset so the ORM map packs correctly."
**Related:** PBR (Physically Based Rendering), smart materials and smart masks, Substance 3D Designer, channel packing (ORM texture)
**Plain:** A popular program where artists paint colours, metal, rust and wear directly onto 3D models, ready to use in games.
**Simple:** Like painting a model car with a brush that also knows which bits are metal and which are plastic.

### FBX (Filmbox format)
**Meaning:** Autodesk's proprietary, long-standard interchange format for moving meshes, skeletons, skin weights, animation, cameras and materials between DCC tools and game engines. Its differing units, axes and SDK versions are a common source of import issues.
**Usage:** "Re-export the FBX with centimetre units; it came in at a hundredth of the size."
**Related:** glTF (GL Transmission Format), DCC tool (digital content creation), Y-up vs Z-up (up axis conventions), asset pipeline (import pipeline)
**Plain:** A common file type for moving 3D models and their animations from art programs into game engines.
**Simple:** Like a standard shipping container that fits every truck and ship, so goods move between ports without unpacking.

### flat shading vs smooth shading
**Meaning:** Two ways of lighting a mesh: flat shading uses one normal per face so every polygon is visibly faceted, while smooth shading interpolates shared vertex normals so the surface looks curved. Hard edges mix the two on one model.
**Usage:** "It's meant to be faceted, so leave flat shading on for the rocks."
**Related:** surface normal (vertex normal, face normal), smoothing groups (hard and soft edges), low-poly art style
**Plain:** Two ways of lighting a 3D shape: one shows every flat side sharply, the other blends them so it looks smoothly rounded.
**Simple:** A cut gemstone shows each flat side catching light; a polished pebble looks evenly rounded.

### subdivision surface modeling (SubD)
**Meaning:** Modeling a low-density control cage, usually of quads, that is smoothed by repeated subdivision (such as Catmull-Clark) into a dense curved surface. It is used for high-poly sources, cinematic models and organic or polished hard-surface shapes.
**Usage:** "Add a support loop before you subdivide, or that edge melts into a blob."
**Related:** polygon face types (quads, tris, n-gons), support loops (holding edges, control loops), hard-surface modeling, high-poly and low-poly (polycount)
**Plain:** Building a simple, blocky 3D shape that the software then smooths into a detailed, rounded one by splitting it into many smaller pieces.
**Simple:** Like a rough wire frame that the computer wraps in smooth clay, rounding every corner.

### support loops (holding edges, control loops)
**Meaning:** Extra edge loops placed close to an edge on a subdivision model so it stays tight instead of rounding off when subdivided; their distance from the edge controls how sharp the bevel looks.
**Usage:** "Pull the support loops closer to that rim; it's too soft after subdivision."
**Related:** subdivision surface modeling (SubD), edge loops, hard-surface modeling, bevel
**Plain:** Extra lines added near the edges of a 3D model so they stay crisp when the model gets smoothed.
**Simple:** Like ironing a crease into trousers so the fold stays sharp while the rest of the fabric stays soft.

### hard-surface modeling
**Meaning:** Modeling mechanical and manufactured objects such as weapons, vehicles and architecture, focused on clean planes, precise bevels and readable shapes, using SubD, booleans, mid-poly and trim techniques rather than organic sculpting.
**Usage:** "She's our hard-surface lead, so the mech and all the guns go to her."
**Related:** subdivision surface modeling (SubD), boolean modeling (mesh booleans), mid-poly modeling (custom-normals workflow), digital sculpting
**Plain:** Making 3D models of machines and built things, like guns, cars and buildings, with clean flat surfaces and sharp, neat edges.
**Simple:** Like building a model car from precise metal parts rather than shaping an animal from clay.

### ZBrush
**Meaning:** A digital sculpting application, now owned by Maxon, that handles meshes with tens of millions of polygons and is the long-time industry standard for sculpting high-poly characters, creatures and detailed props for games and film.
**Usage:** "Send me the ZBrush sculpt and I'll bake the normals onto the game mesh."
**Related:** digital sculpting, high-poly and low-poly (polycount), texture baking (normal map baking, high-to-low bake)
**Plain:** A popular program for sculpting very detailed 3D characters and creatures, as if working with digital clay.
**Simple:** Like a sculptor's studio full of clay tools, but on screen, used to make detailed monsters and heroes.

### boolean modeling (mesh booleans)
**Meaning:** Building shapes by combining meshes with set operations: union merges them, difference cuts one out of another and intersection keeps the overlap. Fast for hard-surface work but usually leaves messy topology that needs cleanup or a bevel and normals pass.
**Usage:** "Cut the vents with a boolean, then clean up the n-gons before the bake."
**Related:** hard-surface modeling, non-manifold geometry, polygon face types (quads, tris, n-gons)
**Plain:** Making 3D shapes by adding objects together or cutting one shape out of another.
**Simple:** Like a cookie cutter pressed into dough: one shape is removed from another to leave a hole.

### non-manifold geometry
**Meaning:** Mesh topology that cannot exist on a real closed surface, such as an edge shared by more than two faces, faces touching at a single vertex, or zero-thickness and inside-out parts. It breaks booleans, baking, physics and 3D printing.
**Usage:** "The cleanup script found non-manifold edges where the two hulls were stacked."
**Related:** polygon mesh (vertices, edges, faces), boolean modeling (mesh booleans), collider (collision shape), mesh cleanup
**Plain:** Broken 3D shapes that could not exist as a real solid object, which confuse tools and cause errors.
**Simple:** Like a paper box where three flaps are glued to the same edge; you can't tell inside from outside.

### pivot point (object origin)
**Meaning:** The reference point of a mesh or object that it is positioned, rotated and scaled around. It must be placed deliberately, such as at a door's hinge or a prop's base, because engines use it for placement and snapping.
**Usage:** "Move the pivot to the hinge; the door spins around its middle."
**Related:** transform, pivot painter (per-element pivot baking), DCC tool (digital content creation)
**Plain:** The point an object turns and grows around, which artists place carefully so it moves the right way in the game.
**Simple:** Like the pin in a clock's hands: move it to the end and the hand sweeps; put it in the middle and it twirls.

### UV packing (UV layout efficiency)
**Meaning:** Arranging and scaling UV islands inside the 0-1 texture space to use as much of it as possible, with enough padding between islands to survive mipmapping, while keeping texel density consistent and straightening islands where useful.
**Usage:** "Packing is at 60 percent; straighten those strips and you'll get the space back."
**Related:** UV seams and UV islands (UV shells), asset texel density (texture pixels per meter), edge padding (texture dilation)
**Plain:** Fitting all the flat pieces of a model's unfolded surface onto one square image with as little wasted space as possible.
**Simple:** Like cutting as many cookies as you can from one sheet of dough while leaving small gaps between them.

### overlapping and mirrored UVs
**Meaning:** Reusing texture space by stacking identical UV islands or mirroring one half of a symmetrical model onto the other. It saves resolution but repeats unique details; overlaps are offset out of the main tile before baking and need a separate unique UV set for lightmaps.
**Usage:** "Mirror the UVs on the left half, but offset the overlap by one tile before you bake."
**Related:** UV mapping (UV unwrapping, UV coordinates), UV packing (UV layout efficiency), lightmap UV channel (UV2, second UV set)
**Plain:** Letting several parts of a model, or both halves of a symmetrical one, share the same patch of texture to save space.
**Simple:** Like one stencil used for both the left and right wings of a paper plane.

### baking cage (projection cage)
**Meaning:** A slightly inflated copy of the low-poly mesh that defines where rays start and how far they travel when projecting detail from the high-poly mesh, so every part of the high poly is captured without hitting neighbouring geometry.
**Usage:** "Push the cage out around the barrel; the rays are missing the muzzle detail."
**Related:** texture baking (normal map baking, high-to-low bake), bake artifacts (skewing, waviness, ray misses), high-poly and low-poly (polycount)
**Plain:** An invisible shell around the simple model that controls how detail is copied onto it from the detailed version.
**Simple:** Like a mould around a statue: it decides how far you reach in to catch the details.

### bake artifacts (skewing, waviness, ray misses)
**Meaning:** Common errors in normal and other map bakes: skewing makes details slant, waviness appears on cylinders with too few sides, and ray misses leave holes or garbage where the cage did not cover the high poly; mismatched smoothing and seams cause dark edges.
**Usage:** "Those wavy lines on the barrel are a bake artifact; add sides or use a better cage."
**Related:** baking cage (projection cage), texture baking (normal map baking, high-to-low bake), smoothing groups (hard and soft edges)
**Plain:** Ugly mistakes that appear when detail is copied from a detailed model onto a simple one, like slanted, wobbly or missing details.
**Simple:** Like a photocopy where the page slipped, so text is slanted or parts are cut off.

### DirectX vs OpenGL normal maps (green channel flip)
**Meaning:** Two conventions for tangent-space normal maps that differ in the direction of the green (Y) channel. Using the wrong one makes bumps look like dents under lighting; fixing it means inverting the green channel or setting the import flag.
**Usage:** "Unreal wants DirectX normals; flip the green channel or the rivets look pushed in."
**Related:** tangent-space normal mapping, normal mapping, texture baking (normal map baking, high-to-low bake)
**Plain:** Two ways of storing fake surface bumps in an image that disagree on up and down. Use the wrong one and bumps look like dents.
**Simple:** Like reading a map upside down: the hills look like valleys until you turn it the right way.

### ID map (material ID map)
**Meaning:** A baked texture filled with flat colours that mark different material regions of a model, such as metal, leather and cloth, so texturing tools can mask each region in one click.
**Usage:** "Bake an ID map from the high poly so the straps mask instantly in Painter."
**Related:** texture baking (normal map baking, high-to-low bake), Substance 3D Painter, smart materials and smart masks
**Plain:** A colour-coded image of a model where each colour marks a different material, so painting tools can select each part fast.
**Simple:** Like a colouring book where every area has a number telling you which crayon to use.

### channel packing (ORM texture)
**Meaning:** Storing separate grayscale maps in the red, green and blue channels of one texture, such as occlusion, roughness and metallic in an ORM map, to save texture samples, memory and file count.
**Usage:** "Channel-pack AO, roughness and metal into one ORM, three textures per material is too many."
**Related:** PBR (Physically Based Rendering), metalness / roughness workflow, texture compression (BC / ASTC)
**Plain:** Putting three black-and-white images into one colour image, one per colour channel, so the game loads fewer files.
**Simple:** Like one egg carton holding three different kinds of eggs in separate rows instead of three cartons.

### Substance 3D Designer
**Meaning:** Adobe's node-based application for building procedural materials and textures, often tileable, from graphs of noises, patterns and filters, with exposed parameters so one material can produce many variations.
**Usage:** "Build the cobblestones in Substance Designer so we can tweak stone size per level."
**Related:** Substance 3D Painter, procedural content generation (PCG), tileable texture (seamless texture), PBR (Physically Based Rendering)
**Plain:** A program for creating surface materials like stone or wood by connecting building blocks, so you can change them easily later.
**Simple:** Like a recipe for a brick wall pattern: change one ingredient and you get bigger or older bricks.

### smart materials and smart masks
**Meaning:** Reusable presets in texturing tools that build layered materials or masks automatically from a model's baked maps, such as adding wear on edges using curvature and dirt in crevices using ambient occlusion.
**Usage:** "Drop the worn-steel smart material on it, then hand-paint the scratches that matter."
**Related:** Substance 3D Painter, cavity map, ID map (material ID map)
**Plain:** Ready-made painting presets that add realistic wear and dirt by themselves, based on the shape of the model.
**Simple:** Like a spray that makes edges look chipped and corners look dusty wherever they would on a real object.

### hand-painted texturing
**Meaning:** A stylized texturing approach where light, shadow, colour shifts and detail are painted directly into the base colour by hand, rather than produced by PBR maps and real-time lighting; common in stylized and mobile games.
**Usage:** "It's hand-painted, so the highlight is in the diffuse and the roughness map is flat."
**Related:** art style (stylized vs realistic), PBR (Physically Based Rendering), concept art
**Plain:** Painting a 3D model's colours, shadows and highlights by hand, like an illustration, instead of letting the game calculate the lighting.
**Simple:** Like a painted theatre backdrop where the shadows are brushed on rather than made by stage lights.

### Houdini and HDAs (Houdini Digital Assets)
**Meaning:** Houdini is SideFX's node-based procedural 3D application; an HDA packages a Houdini node network into a reusable tool with parameters that can run inside other DCC tools and game engines to generate content such as buildings, roads or terrain.
**Usage:** "The fence is an HDA; draw a spline in the editor and it builds the posts and rails."
**Related:** procedural content generation (PCG), DCC tool (digital content creation), procedural placement tools
**Plain:** A 3D program for building content through recipes of connected steps, and packaged recipes that other tools and game editors can run.
**Simple:** Like a bread machine: set a few dials and it makes a different loaf each time without hand kneading.

### glTF (GL Transmission Format)
**Meaning:** An open, royalty-free Khronos format for delivering 3D scenes and models, with meshes, PBR materials, skins and animation in JSON plus binary buffers or a single .glb file; it is widely called the JPEG of 3D.
**Usage:** "Ship the web viewer models as .glb; glTF loads straight into the renderer with no conversion."
**Related:** FBX (Filmbox format), USD (Universal Scene Description), PBR (Physically Based Rendering)
**Plain:** An open, free file type for sharing 3D models, built to load quickly in apps and on the web.
**Simple:** Like a photo format that every phone and browser can open, but for 3D objects.

### USD (Universal Scene Description)
**Meaning:** An open framework and file format, originally from Pixar, for describing and composing 3D scenes from layered files so many people and tools can work on the same scene non-destructively; increasingly used in game and virtual production pipelines.
**Usage:** "Lighting works in its own USD layer, so it never overwrites the set dressing."
**Related:** glTF (GL Transmission Format), FBX (Filmbox format), DCC tool (digital content creation), asset pipeline (import pipeline)
**Plain:** A shared way to describe a whole 3D scene in layers, so different people and programs can work on it at once without overwriting each other.
**Simple:** Like tracing paper sheets stacked on a drawing: each artist works on their own sheet, and together they show the full picture.

### DCC tool (digital content creation)
**Meaning:** The umbrella term for the authoring applications artists use to create game assets, such as Maya, 3ds Max, Blender, Houdini and ZBrush, as opposed to the game engine and its editor.
**Usage:** "Write the exporter as a plugin for each DCC tool so artists never touch the command line."
**Related:** Blender, Maya and 3ds Max, Houdini and HDAs (Houdini Digital Assets), asset pipeline (import pipeline)
**Plain:** The general name for the programs artists use to make 3D models, animations and textures before they go into a game.
**Simple:** Like the workshop where furniture is built, before it goes into the house where people use it.

### Y-up vs Z-up (up axis conventions)
**Meaning:** Tools and engines disagree on which axis points up, and also on handedness and units, so assets can arrive rotated 90 degrees or mirrored unless the exporter or importer converts the coordinate system.
**Usage:** "Blender is Z-up and the engine is Y-up; tick the axis conversion or every prop lies on its back."
**Related:** FBX (Filmbox format), coordinate system, DCC tool (digital content creation), transform
**Plain:** Different programs disagree about which direction counts as up, so a model can show up lying on its side when moved between them.
**Simple:** Like two maps where one puts north at the top and the other puts it on the left.

### hair cards
**Meaning:** Real-time hair made from many textured strips (cards) with alpha transparency layered over the scalp, instead of simulating individual strands; cheap to render but needing careful sorting, alpha handling and anisotropic shading.
**Usage:** "We're on hair cards for console; strand hair only goes in the cinematics."
**Related:** alpha testing (cutout), anisotropic highlight (stretched specular), strand hair (groom)
**Plain:** Game hair made from many thin flat strips with pictures of hair on them, layered so it looks like a full head.
**Simple:** Like a wig made of many ribbon strips, each printed with strands of hair.

### collision mesh (simple collision, UCX)
**Meaning:** A simplified, usually convex, shape set authored or generated for an asset's physics and queries instead of its visual mesh. In the FBX-to-Unreal workflow, meshes prefixed UCX_ are imported as convex collision.
**Usage:** "The rock has no collision mesh, so it's using per-poly and tanking the physics."
**Related:** collider (collision shape), convex hull, concave collision mesh, FBX (Filmbox format)
**Plain:** A simple invisible shape around an object that the game uses to work out bumps and hits, instead of the detailed visible model.
**Simple:** Like a cardboard box around a fancy vase that tells movers how much space it takes.

### skeletal mesh vs static mesh
**Meaning:** Two main mesh asset types: a skeletal mesh is skinned to bones so it can deform and animate, like characters, while a static mesh is rigid and only moves as a whole, which makes it far cheaper to render, batch and light.
**Usage:** "The door doesn't need to bend, make it a static mesh and rotate it."
**Related:** skinning / vertex skinning, skeletal animation (skeleton), draw call batching (dynamic batching, static batching)
**Plain:** The difference between a 3D object with bones that can bend, like a character, and one that stays rigid, like a rock.
**Simple:** Like a puppet with joints versus a wooden block: one bends its arms, the other only moves whole.

### power-of-two textures
**Meaning:** Textures whose dimensions are powers of two, such as 256, 512 or 2048, which give clean mip chains, efficient block compression and tiling, and are still required or preferred on many platforms and engines.
**Usage:** "That texture is 1000 by 1000; resize it to 1024 or it won't compress or mip properly."
**Related:** mipmap generation (asset side), texture compression (BC / ASTC), texture memory (texture budget)
**Plain:** Game images sized in numbers that keep doubling, like 256, 512 or 1024, which graphics hardware handles best.
**Simple:** Like paper sizes that fold exactly in half again and again without any leftover strip.

### sRGB vs linear textures (non-color data)
**Meaning:** Colour textures such as albedo are stored with sRGB encoding and converted to linear when sampled, while data textures such as normals, roughness and masks must be flagged linear (non-colour) or their values are distorted and shading breaks.
**Usage:** "Untick sRGB on the roughness map; it's data, not colour."
**Related:** sRGB, gamma / sRGB transfer, channel packing (ORM texture), PBR (Physically Based Rendering)
**Plain:** Picture textures need colour correction applied, but textures that store numbers, like bumpiness, must be left untouched or the lighting goes wrong.
**Simple:** Like converting a recipe's oven temperature: right for the oven, but you shouldn't 'convert' the number of eggs.

### mid-poly modeling (custom-normals workflow)
**Meaning:** A hard-surface approach that uses moderately dense meshes with real bevels and custom or weighted normals to get smooth shading without a high-poly bake, often paired with tiling materials and trim sheets.
**Usage:** "Go mid-poly on the crates, bevels and weighted normals look fine and we skip the bake."
**Related:** weighted normals (face-weighted normals), hard-surface modeling, trim sheet, high-poly and low-poly (polycount)
**Plain:** A way of making machine-like models with a medium amount of detail built in, so they look smooth without the usual extra detail-copying step.
**Simple:** Like sanding the real edges of a table round instead of painting a rounded look on square edges.

### floaters (floating geometry for baking)
**Meaning:** Detail pieces such as bolts, panels or seams that hover just above the high-poly surface instead of being merged in; because normal bakes project along rays, they still bake cleanly onto the low poly and save modeling time.
**Usage:** "Don't boolean the rivets in, just float them, they'll bake fine."
**Related:** texture baking (normal map baking, high-to-low bake), baking cage (projection cage), high-poly and low-poly (polycount)
**Plain:** Small decorative parts that hover just above a detailed model's surface but still show up correctly when copied onto the game model.
**Simple:** Like stickers held just above a photo when you take a picture: from the front they look stuck on.

### UDIM (multi-tile UVs)
**Meaning:** A UV tile numbering scheme (1001, 1002 and up) that spreads one model's UVs across many texture tiles so it can carry very high texture resolution; standard in film and increasingly supported in game texturing tools and engines via virtual textures.
**Usage:** "The hero bust uses eight UDIM tiles, so stream it with virtual texturing."
**Related:** UV mapping (UV unwrapping, UV coordinates), virtual texturing (feedback-driven texture streaming), asset texel density (texture pixels per meter)
**Plain:** A way of giving one model several texture images side by side, each numbered, so it can have much more detail.
**Simple:** Like a big mural painted on several numbered panels that line up into one picture.

### edge padding (texture dilation)
**Meaning:** Extending the colours at UV island borders outward into the empty texture space around them, so mipmapping and texture filtering sample matching colour instead of background and no seams or coloured outlines appear.
**Usage:** "The seams glow orange at distance, bump the edge padding to 16 pixels."
**Related:** UV packing (UV layout efficiency), lightmap padding and dilation, mipmap generation (asset side)
**Plain:** Spreading colour past the edges of each painted area on a texture, so tiny gaps don't show up as lines on the model.
**Simple:** Like painting a little past the tape when you paint a wall, so no bare strip shows.

### object-space normal map
**Meaning:** A normal map that stores surface directions relative to the object rather than to each triangle's tangent frame. It is simpler and avoids tangent mismatches but only suits rigid, non-deforming meshes and can't be tiled or mirrored.
**Usage:** "Bake an object-space normal map for the statue; it never deforms."
**Related:** tangent-space normal mapping, normal mapping, DirectX vs OpenGL normal maps (green channel flip)
**Plain:** A bump image that records which way each spot faces relative to the whole object, best for things that never bend.
**Simple:** Like compass directions for every spot on a statue: fine until the statue's arm moves.

### cavity map
**Meaning:** A baked grayscale map that highlights small crevices and fine creases on a surface, used to add darkening, dirt and wear masks in texturing and sometimes to boost micro-shadowing in shading.
**Usage:** "Multiply the cavity map into the dirt mask so grime collects in the panel lines."
**Related:** baked ambient occlusion (precomputed AO), smart materials and smart masks, curvature map
**Plain:** An image marking the small cracks and grooves on a model, used to put dirt and shadow in them.
**Simple:** Like dust that collects in the grooves of a carved wooden door.

### thickness map
**Meaning:** A baked map storing how thick the mesh is at each point, so shaders can approximate light passing through thin parts for subsurface scattering and translucency, such as ears, leaves and fabric.
**Usage:** "Plug the thickness map in so light shines through the ear and not the skull."
**Related:** translucent shading and thickness (SSS thickness term), foliage translucency, subsurface scattering (SSS)
**Plain:** An image recording how thick each part of a model is, so thin parts like ears or leaves can glow when light passes through.
**Simple:** Like holding a torch behind your hand: your fingers glow red, but your palm stays dark.

### SpeedTree
**Meaning:** A widely used procedural tool and runtime for modeling trees, plants and foliage for games and film, generating branches, leaves, wind animation and LODs, with integrations for major game engines.
**Usage:** "Generate the pine variants in SpeedTree, they come with wind and LODs set up."
**Related:** procedural content generation (PCG), foliage translucency, LOD (level-of-detail)
**Plain:** A popular program for building realistic trees and plants for games, including how they sway in the wind.
**Simple:** Like a garden kit that grows endless different trees from a few settings, each ready to wave in the wind.

### LOD screen size (LOD switch thresholds)
**Meaning:** The on-screen size of a mesh's bounds, as a fraction of the screen, below which the engine switches to the next simpler level of detail; tuning these thresholds trades visible popping against triangle and draw cost.
**Usage:** "Drop LOD1's screen size to 0.3; you can see it pop at mid-range."
**Related:** LOD (level-of-detail), dithered LOD transition (LOD crossfade), HLOD (hierarchical level of detail)
**Plain:** The size on screen at which a game swaps an object for a simpler version, to save work when it looks small.
**Simple:** Like swapping a detailed painting for a sketch once it's so far away no one can tell the difference.

### BC5 normal map compression (two-channel normals)
**Meaning:** Compressing a tangent-space normal map in BC5, which stores only the X and Y channels at higher quality, with the shader reconstructing Z from the fact that the normal has unit length.
**Usage:** "Switch normals to BC5; the BC1 version has blocky banding on the chrome."
**Related:** block compression (BCn-style compression), texture compression (BC / ASTC), normal mapping
**Plain:** A way of shrinking surface-bump images by saving only two of the three directions and working out the third when the game runs.
**Simple:** Like noting just the left-right and forward-back of a slope; the up-down part can be worked out.

### detail normal and macro variation (anti-tiling detail)
**Meaning:** Layering a small, tiled detail normal map for close-up surface texture with large-scale variation masks or tints for distance, so repeating materials look rich up close and don't show an obvious grid from afar.
**Usage:** "Add a detail normal for the pores and a macro variation pass so the cliff doesn't tile."
**Related:** texture bombing (anti-tiling, stochastic texturing), tileable texture (seamless texture), normal mapping
**Plain:** Mixing a fine bumpy pattern for close-up views with large patches of colour change for far views, so repeated surfaces look natural.
**Simple:** Like a lawn that has tiny blades up close and lighter and darker patches when seen from far away.

### vertex normal transfer (data transfer normals)
**Meaning:** Copying normals from a simple proxy shape, such as a sphere or dome, onto a mesh so its shading follows the proxy. Used for stylized foliage and soft shapes so clumps of cards shade as one rounded volume.
**Usage:** "Transfer normals from a sphere onto the bush, the cards shade like one soft ball."
**Related:** surface normal (vertex normal, face normal), weighted normals (face-weighted normals), hair cards
**Plain:** Borrowing the light-facing directions from a simple shape like a ball and giving them to a messy model, so it lights smoothly.
**Simple:** Like a scruffy bush trimmed into a ball: light now falls on it as one round shape.

### vertex splitting (split vertices, vertex count vs GPU vertices)
**Meaning:** The duplication of a vertex wherever its normal, UV or material differs between neighbouring faces, since the GPU stores one set of values per vertex. Hard edges and UV seams therefore raise the real vertex count above what the modelling tool shows.
**Usage:** "Blender says 4,000 vertices, the engine says 9,000: that's vertex splitting from all the hard edges."
**Related:** vertex and index buffers, UV seams and UV islands, smoothing groups, triangle budget / vertex cost
**Plain:** One corner of a 3D shape is stored several times when the surfaces meeting there look different.
**Simple:** Like a house on the border of three towns that has to be listed in all three phone books.

### base mesh (body base, starting mesh)
**Meaning:** A clean, simple model with sensible proportions and topology that serves as the starting point for new characters or props. Reusing one saves time and lets different characters share UVs, rigs and clothes.
**Usage:** "Start all villagers from the same base mesh so they can share the rig and the jackets."
**Related:** digital sculpting, model topology, retargeting, modular character
**Plain:** A plain starting model that artists reshape into many different characters.
**Simple:** Like a plain bread dough that can become rolls, pizza or pretzels.

### primary, secondary and tertiary forms (big, medium, small shapes)
**Meaning:** A way of building a sculpt from large masses, through mid-sized shapes such as muscles and folds, to fine detail such as pores and scratches. Adding tertiary detail over weak primary forms is a classic beginner mistake.
**Usage:** "The pores are lovely, but the primary forms are off; the skull is too narrow."
**Related:** digital sculpting, silhouette readability, shape language, blockout
**Plain:** Working from the big shapes to the middle ones and only then to the tiny details.
**Simple:** Like building a snowman: first the three balls, then the arms, and the button eyes last.

### greeble (nurnies, surface detailing)
**Meaning:** Small mechanical-looking detail, such as pipes, panels and vents, added to a surface to suggest scale and complexity. Without calm areas in between it turns into noise.
**Usage:** "Keep the greebles near the engines and leave the hull plates empty so the eye can rest."
**Related:** hard-surface modeling, kitbashing, floaters, visual noise
**Plain:** Little pipes, boxes and panels stuck on a model to make it look large and complicated.
**Simple:** Like gluing random parts from a broken radio onto a shoebox to make a spaceship.

### sculpting alpha (alpha brush, detail stamp)
**Meaning:** A greyscale image used as a brush shape to stamp details such as pores, scales, stitches or cracks into a sculpt. It is fast, but obvious repetition gives it away unless size and rotation vary.
**Usage:** "Use the lizard alpha for the neck, but sculpt around the eyes by hand."
**Related:** digital sculpting, height map, ZBrush, decals
**Plain:** A stamp that presses a pattern, such as skin or stitching, into a digital sculpture.
**Simple:** Like pressing a leaf into wet clay to get all its veins at once.

### DynaMesh and ZRemesher (ZBrush remeshing)
**Meaning:** Two ZBrush tools for rebuilding a mesh: DynaMesh spreads polygons evenly so that shapes can be stretched and merged freely, while ZRemesher creates a lower, cleaner quad layout. Neither guarantees topology ready for animation.
**Usage:** "DynaMesh until the forms are right, then ZRemesher, then fix the loops around the mouth by hand."
**Related:** ZBrush, voxel remesh, quad remesher, retopology
**Plain:** Two tools that rebuild the net of a digital sculpture, one for free shaping and one for tidying up.
**Simple:** One is kneading the clay smooth again; the other is drawing a neat grid on the finished pot.

### modular character (character part system)
**Meaning:** A character split into exchangeable parts such as head, torso, hands and boots that share one skeleton. Parts must meet at fixed seams, and hidden body areas are removed or masked so that skin does not poke through clothes.
**Usage:** "Mask the torso under the armour, or the skin clips through on every breath."
**Related:** base mesh, segmented character, character creator, skin weights
**Plain:** A character made of swappable pieces, so that one body can wear many outfits.
**Simple:** Like paper dolls with tabs: any hat fits, because every hat uses the same tabs.

### deformation topology (joint loops, bend topology)
**Meaning:** An arrangement of edge loops that lets a mesh bend cleanly at places such as elbows, knees, shoulders and mouth. Usually this means a few extra loops on the outer side and fewer on the side that folds.
**Usage:** "The elbow collapses because it has a single loop; it needs three to bend."
**Related:** model topology, skin weights, corrective blendshapes, candy-wrapper effect
**Plain:** Placing the lines of a 3D model so that arms and faces bend without ugly creases.
**Simple:** Like the ribbed part of a bendy straw: the folds are put exactly where it has to turn.

### sliver triangles (long thin triangles)
**Meaning:** Very narrow triangles, often left by booleans or automatic triangulation. They waste GPU work because pixels are shaded in small blocks, and can cause shading errors and poor collision or simulation results.
**Usage:** "The boolean left a fan of sliver triangles on the cap; re-cut it into even pieces."
**Related:** quad overdraw, boolean modeling, polygon face types, mesh cleanup
**Plain:** Needle-thin triangles in a 3D model that are awkward to draw and light properly.
**Simple:** Like cutting a cake into splinters: the same amount of cake, but a mess to serve.

### crease weight (edge crease)
**Meaning:** A value on an edge that keeps it sharp when a subdivision surface smooths the mesh, without adding support loops. Not every export format or engine carries creases over, so the smoothed result may need to be applied first.
**Usage:** "Crease the blade edge to 1 instead of adding six loops."
**Related:** subdivision surface modeling, support loops, bevel, hard-surface modeling
**Plain:** A setting that tells the smoothing tool to leave a certain edge sharp.
**Simple:** Like ironing a shirt but telling the iron to keep the fold in the sleeve.

### material slot (submesh, material section)
**Meaning:** A numbered place on a mesh that takes one material, with each slot covering part of the faces. Every extra slot usually means another draw call per object, so props are merged down to one or two.
**Usage:** "The lamp has seven material slots for seven screws; bake it down to one."
**Related:** draw call, texture atlas, trim sheet, UV mapping
**Plain:** A labelled part of a 3D object that can be given its own surface look.
**Simple:** Like paint-by-numbers areas: more numbers mean more brushes to wash.

### clay render (grey material render)
**Meaning:** An image of a model with one plain neutral material and simple lighting, showing form without textures or colour. Reviewers use it, often with a wireframe view, to judge shape and proportion honestly.
**Usage:** "Send a clay render before you texture; the red paint is hiding the weak shapes."
**Related:** asset turntable, silhouette readability, digital sculpting, blockout
**Plain:** A picture of a 3D model in plain grey, so only its shape can be judged.
**Simple:** Like looking at a house before it's painted: every crooked wall shows.

### 3D model (game model)
**Meaning:** A digital object for use in a game, built from a mesh with UVs and materials, and often a skeleton and animations. Unlike film models it has to render in real time, so triangle, texture and bone counts are kept within budgets.
**Usage:** "The model looks great but it's two million triangles, we need a game-ready version."
**Related:** mesh, texture, rig
**Plain:** An object with shape and surface inside the computer that the game can show from any side.
**Simple:** A hollow paper sculpture: a folded frame for the shape, with colors painted on the outside.

### pole (star vertex, E-pole and N-pole)
**Meaning:** A vertex in a quad mesh where a number of edges other than four meet, commonly three (N-pole) or five (E-pole). Poles are needed to redirect edge flow, but placed on joints or strongly curved areas they cause pinching and poor deformation.
**Usage:** "Move that five-edge pole off the elbow, it creases every time the arm bends."
**Related:** edge flow, edge loop, retopology
**Plain:** A point on a 3D surface where the grid of lines stops being a neat crossing. Artists put these where they won't show.
**Simple:** On a stitched ball, most seams cross evenly, but here and there three or five meet in one spot.

### mesh gap (crack between modular pieces)
**Meaning:** A visible sliver between two meshes that should touch, such as modular wall segments, often letting light or background through. Causes include pieces not built to the grid, wrong pivots, unmatched border vertices and rounding at large distances from the origin.
**Usage:** "There's light leaking between the wall modules, snap their edges to the grid and check the pivots."
**Related:** modular kit, grid snapping, light leaking
**Plain:** A thin crack where two parts of a 3D scene don't quite meet, so you can see through.
**Simple:** Two floor tiles laid a hair apart: the dark line between them catches your eye at once.

### t-junction (T-vertex)
**Meaning:** A spot where one face's vertex lies on the middle of a neighboring face's edge without being connected to it. Rounding during rendering can open flickering pinholes there, and it also disturbs shading and subdivision.
**Usage:** "Those sparkling dots along the floor are T-junctions, add a vertex on the big face and merge them."
**Related:** watertight mesh, n-gon, mesh cleanup
**Plain:** A corner that only leans against the side of the next shape instead of joining it, which can leave tiny holes.
**Simple:** A third road that just touches the curb of a highway without a real junction: it looks joined but isn't.

### texture (texture map)
**Meaning:** An image mapped onto a model's surface through UV coordinates. In game art it can hold color or other surface data such as roughness or normals, and artists author it at sizes chosen to suit how close the camera gets.
**Usage:** "The crate texture looks muddy up close, repaint it or give it more UV space."
**Related:** UV mapping, material, texture set
**Plain:** A picture wrapped around a 3D object to give it color and surface detail.
**Simple:** The printed label around a tin can: the can is the shape, the label is what you see on it.

### texture set (map set)
**Meaning:** The group of textures that belong to one material on a model, such as base color, normal, roughness, metallic and ambient occlusion, all sharing the same UV layout. Several grayscale maps are often packed into the channels of one image.
**Usage:** "The character has two texture sets, one for the body and one for the gear."
**Related:** PBR, channel packing, material
**Plain:** A bundle of matching pictures for one object, each describing a different thing such as color, shine or bumps.
**Simple:** Transparent overlays of one city map: one shows streets, one hills, one water, all lining up.

### texture resolution (512, 1K, 2K, 4K)
**Meaning:** The pixel dimensions of a texture, where 1K usually means 1024x1024. Doubling width and height takes four times the memory, so the right size depends on how large the object appears on screen and on the platform's memory budget.
**Usage:** "That pebble doesn't need a 4K map, 512 is plenty."
**Related:** texel density, mipmap, texture compression
**Plain:** How many dots the picture on an object is made of. Bigger is sharper up close but takes much more memory.
**Simple:** A poster-size print is wasted on a postage stamp spot that nobody looks at closely.

### material vs texture vs shader
**Meaning:** A shader is the GPU program that calculates how a surface looks. A material is one configured use of a shader, with values and assigned images. A texture is one of those images, and many materials can share it or the shader.
**Usage:** "Don't write a new shader for red metal, make another material and change the color."
**Related:** material instance, texture, shader
**Plain:** The shader is the method for painting, the material is the chosen settings, and the texture is a picture used in it.
**Simple:** A cake recipe is the shader, one baker's chosen flavors are the material, and the printed sugar sheet on top is the texture.

### metallic map (metalness map)
**Meaning:** A grayscale texture in metal-roughness workflows that says which pixels are bare metal. White means metal and black means non-metal, and in-between values are mainly for transitions such as dust or thin grime over metal.
**Usage:** "The painted door looks like chrome, the metallic map should be black everywhere the paint isn't scratched."
**Related:** roughness map, base color, PBR
**Plain:** A black and white picture that tells the game which parts of an object are made of metal, so they reflect like metal.
**Simple:** Marking a drawing of a guitar: color in the strings and knobs, leave the wood blank.

### opacity map (alpha mask)
**Meaning:** A grayscale image or alpha channel that controls where a surface is see-through, used for leaves, hair cards, fences and decals. A hard cutout mask is cheaper and sorts more reliably than smooth blending.
**Usage:** "Use a masked material with an opacity map for the leaves, translucency will wreck the frame rate."
**Related:** alpha testing, transparency, overdraw
**Plain:** A black and white picture that says which parts of a surface are solid and which are invisible.
**Simple:** A stencil: paint appears only where the card is cut out, everything else stays empty.

### ambient occlusion map (AO map)
**Meaning:** A grayscale texture baked from a model that darkens creases, corners and contact areas where less surrounding light would reach. Engines apply it to indirect light, so it adds depth without casting real shadows.
**Usage:** "Bake an AO map so the gaps between the planks don't look flat in the shade."
**Related:** texture baking, ambient occlusion, channel packing
**Plain:** A picture that marks the tucked-away spots of an object so they look a bit darker, as in real life.
**Simple:** The corner of a room where two walls and the floor meet is always a little dimmer than the middle.

### specular map
**Meaning:** A texture that controls how strongly a surface reflects highlights, and in some workflows their color. It is central to older and specular-glossiness pipelines, while metal-roughness setups mostly replace it with roughness and metallic maps.
**Usage:** "This old asset ships with a specular map, convert it before using our PBR material."
**Related:** roughness map, metallic map, PBR
**Plain:** A picture telling the game where an object should shine brightly and where it should stay dull.
**Simple:** On a muddy car, the clean paint glints in the sun and the mud patches don't.

### bump map
**Meaning:** A grayscale height image used to tilt surface lighting so flat geometry appears to have small dents and ridges. It doesn't change the silhouette, and engines often convert it into a normal map.
**Usage:** "The bump map is fine for the plaster, but the brick edges at the corner still look razor straight."
**Related:** normal map, height map, displacement map
**Plain:** A gray picture that makes a smooth surface look rough by changing how light falls on it, without changing its shape.
**Simple:** A trick painting of a dented wall looks bumpy, but run your hand over it and it's flat.

### texture atlas in games (packed textures)
**Meaning:** One large image containing the textures of many sprites, icons or props, with each object's UVs pointing at its own region. Objects sharing it can use one material, which lets the engine batch them into fewer draw calls.
**Usage:** "Put all the street clutter on one atlas so it batches."
**Related:** draw call, batching, sprite padding
**Plain:** Many small pictures arranged on one big sheet, so the computer can reuse the same sheet for many objects.
**Simple:** One sticker sheet on the desk is quicker to work from than fetching a separate envelope for every sticker.

### color palette texture (gradient atlas)
**Meaning:** A tiny texture made of color swatches or gradient strips shared by many low-poly models. Each model's UVs are shrunk onto the wanted color, so one material covers them all and recoloring means editing one image.
**Usage:** "Move that UV island onto the green strip, no new texture needed."
**Related:** low poly, UV mapping, texture atlas
**Plain:** A small picture of color samples that many objects pick their colors from.
**Simple:** One shared paint box: every toy figure dips into the same pots, and swapping a pot recolors them all.

### UV channel (UV set)
**Meaning:** One of several independent UV layouts stored on a mesh. The first usually places the visible textures and may overlap or tile, while another, often without overlaps, serves lightmaps, decals or special masks.
**Usage:** "The baked shadows are blotchy because the lightmap is using UV channel zero, point it at channel one."
**Related:** UV mapping, lightmap UV, UV island
**Plain:** A 3D object can carry more than one flat layout of its surface, each used for a different kind of picture.
**Simple:** A shirt with two sewing patterns on file: one for where the print goes, one for where patches go.

### unwrapping methods (planar, box, cylindrical projection)
**Meaning:** Ways to lay a 3D surface out flat for texturing. Projections cast UVs from a plane, six box sides, a cylinder or a sphere, while seam-based unwrapping cuts the mesh and relaxes it, which suits complex shapes.
**Usage:** "Box project the walls, but the character needs a proper unwrap with seams."
**Related:** UV mapping, UV seam, texture stretching
**Plain:** Different methods for flattening the skin of a 3D object so a picture can be drawn onto it. Simple shapes get simple methods.
**Simple:** A soup can label peels off as one neat rectangle, but a glove has to be cut along its stitching.

### LOD chain creation (manual LODs, auto LODs)
**Meaning:** Producing a series of progressively lighter versions of a model for use at greater distances, by hand or with a reduction tool. Each step should lower triangles and often materials while keeping the silhouette, and switch distances need testing.
**Usage:** "Auto-generate the LODs, then hand-fix LOD2 because the tool ate the antenna."
**Related:** level of detail (LOD), decimation, impostor
**Plain:** Making simpler copies of an object to show when it is far away, so the computer has less to draw.
**Simple:** A caricature artist draws a distant person as a few strokes and a near one with eyes and buttons.

### mesh cleanup (stray vertices, doubles)
**Meaning:** Removing defects from a model before export: duplicate vertices, loose points and edges, zero-area or hidden faces, flipped normals and accidental non-manifold geometry. These cause shading errors, bad bakes and wasted data.
**Usage:** "Run merge by distance and delete loose geometry before you send me the file."
**Related:** non-manifold geometry, flipped normals, t-junction
**Plain:** Tidying up a 3D shape by deleting leftover bits and joining points that sit on top of each other.
**Simple:** Before framing a drawing, you erase the stray pencil marks and the lines drawn twice.

### scale mismatch on import (100x too big)
**Meaning:** A model arriving far too large or small because the modeling tool and engine use different units, such as meters and centimeters, or because object scale wasn't applied. Fix it in export settings, not by rescaling each placed copy.
**Usage:** "The chair came in the size of a house, check the FBX unit scale and apply transforms."
**Related:** apply transforms, FBX export, unit scale
**Plain:** One program counts in meters and another in centimeters, so objects show up gigantic or tiny.
**Simple:** A recipe meant in grams but read as kilograms gives you a cake for a whole town.

### OBJ file (Wavefront OBJ)
**Meaning:** A plain text 3D format holding vertices, UVs, normals and faces, with materials in a companion MTL file. Game artists use it to move static meshes between tools, but it carries no skeleton, skin weights or animation.
**Usage:** "OBJ is fine for the rock sculpt, but send the character as FBX or glTF."
**Related:** FBX, glTF, mesh
**Plain:** A simple, widely readable file for a still 3D shape. It cannot store movement.
**Simple:** Like a photo of a statue compared with a video of a dancer: you get the form but no motion.

### STL vs game mesh
**Meaning:** STL stores only triangles and their facet normals, made for 3D printing and CAD exchange. A game mesh also needs UVs, controlled vertex normals and sensible topology, so a downloaded STL usually needs retopology and unwrapping first.
**Usage:** "That STL has half a million slivers and no UVs, treat it as a sculpt and retopo it."
**Related:** retopology, UV mapping, OBJ file
**Plain:** A file made for printing an object describes only its shape. Games also need information for color, shading and clean structure.
**Simple:** A cookie cutter gives you the outline of a gingerbread man, but not the icing or the face.

### Alembic (ABC file)
**Meaning:** An open interchange format that stores baked geometry over time, with vertex positions per frame instead of a rig. Games use it mostly for cutscene cloth, fluids or destruction that bones can't reproduce well, and it is heavy on memory.
**Usage:** "The collapsing banner comes in as an Alembic cache, keep it to the cutscene."
**Related:** vertex animation, geometry cache, FBX
**Plain:** A file that records the exact shape of an object at every moment, so complicated movement plays back just as it was made.
**Simple:** Saving a photo of a sand castle every second as it crumbles, instead of describing how each grain should move.

### body masking (hiding skin under clothes)
**Meaning:** Hiding or removing the parts of a character's body covered by clothing or armor, through a texture mask, separate mesh sections or deleted faces. It stops skin poking through during animation and saves some drawing work.
**Usage:** "Turn on the torso mask when the chest armor is equipped."
**Related:** mesh clipping, modular character, opacity map
**Plain:** The game hides the skin underneath an outfit so it can't peek through the cloth when the character moves.
**Simple:** A shop mannequin needs no painted belly under its sweater, because nobody will see it.

### mesh clipping (intersecting geometry)
**Meaning:** Surfaces visibly passing through each other, such as a sword through a cape or a knee through a skirt. Artists reduce it with better weights, extra bones, collision on cloth, body masking or by adjusting the animation.
**Usage:** "The hair clips through the shoulder pads on every head turn."
**Related:** body masking, skin weights, cloth simulation
**Plain:** One object sinks into another as if neither were solid, which breaks the illusion.
**Simple:** A ghostly hand passing through a table, because nobody told the table to stop it.

### NURBS vs polygon modeling
**Meaning:** NURBS describe exact smooth curves and surfaces with control points, common in industrial design. Polygon modeling builds shapes from vertices and faces, which GPUs draw as triangles, so game art is mostly polygonal and NURBS data gets tessellated.
**Usage:** "The car came from the design team as NURBS, we'll need to tessellate it."
**Related:** tessellation, CAD to game conversion, mesh
**Plain:** One way stores curves as exact math, the other builds them from many small flat pieces. Games use the flat pieces.
**Simple:** A circle drawn with a compass versus one laid out with short straight matchsticks.

### CAD to game conversion (tessellation of CAD data)
**Meaning:** Turning precise engineering models into game-ready meshes. The surfaces are tessellated into triangles, then tiny hidden parts are removed, density is reduced, shading is fixed and UVs are added, since raw CAD exports are far too heavy.
**Usage:** "The pump assembly has every screw thread modeled, strip those before it goes into the engine."
**Related:** tessellation, decimation, mesh cleanup
**Plain:** Factory design files are very detailed, so they are simplified before a game or training app can show them smoothly.
**Simple:** Turning a full watch blueprint into a toy watch: the outside stays, the hundred tiny gears go.

### 3D scan cleanup (scan to game asset)
**Meaning:** Preparing a scanned object for games: removing noise and holes, retopologizing to a light mesh, unwrapping it, baking the scan's detail and color onto it and removing baked-in lighting from the color map.
**Usage:** "The scanned boulder still has the afternoon sun painted into it, delight the albedo."
**Related:** photogrammetry, retopology, texture baking
**Plain:** A scan of a real object is messy and huge, so it is repaired and simplified before it can be used in a game.
**Simple:** A flower picked from the garden needs the dirt brushed off and a trim before it goes in a vase.

### texture upscaling (AI upscaled textures)
**Meaning:** Raising the resolution of existing textures, often with a machine-learning model, for remasters and mods. The result needs review because models can invent wrong detail, smear lettering and break tiling or data maps such as normals.
**Usage:** "The upscaled signs turned the text into gibberish, redraw those by hand."
**Related:** texture resolution, remaster, tiling texture
**Plain:** A program enlarges old pictures and guesses the missing fine detail. Sometimes it guesses wrong.
**Simple:** Restoring a faded mural by painting in what was probably there: it looks sharp, but some of it is made up.

### hard edge UV split rule
**Meaning:** The baking guideline that every hard edge, where vertex normals are split, should also be a UV seam with padding between the islands. Otherwise a normal bake can leave visible lines along the edge. A seam doesn't require a hard edge.
**Usage:** "You've got a hard edge inside one UV island, split it or the normal bake will show a line."
**Related:** hard edge, normal map, UV seam
**Plain:** Where a 3D object has a sharp crease, its flat layout should be cut there too, so the saved surface detail doesn't get smeared.
**Simple:** Making a box from card is cleaner if you cut the printed sheet at a sharp fold, so neighboring colors can't bleed around it.
