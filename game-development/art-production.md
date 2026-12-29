# Art Production

Terms for game art roles, tools, file formats and the art pipeline.

### technical artist (tech art)
**Meaning:** A game development role bridging art and engineering, responsible for shaders, art tools and pipelines, rigging, performance budgets and helping artists get content into the engine correctly and efficiently.
**Usage:** "Ask tech art to write a validator so oversized textures get flagged on import."
**Related:** asset pipeline (import pipeline), DCC tool (digital content creation), art budget (asset budget per scene), fragment shader (pixel shader)
**Plain:** A game team member who is part artist, part programmer, making tools and visual effects and helping art work smoothly in the game.
**Simple:** Like a stage technician who knows both the costumes and the lighting rig and makes them work together.

### concept art
**Meaning:** Early design drawings and paintings that explore and define characters, environments, props and mood before production, giving modelers and designers a clear visual target.
**Usage:** "Concept art for the swamp is approved, so modeling can start blocking it out."
**Related:** art bible (style guide), turnaround (model sheet, orthographic reference), mood board
**Plain:** Sketches and paintings made early on to show what a game's characters and places should look like before they are built.
**Simple:** Like an architect's drawing of a house before anyone lays a brick.

### pixel art
**Meaning:** Digital art made deliberately at low resolution where individual pixels are placed by hand, often with limited palettes, widely used in indie and retro-style games and requiring pixel-perfect rendering to display cleanly.
**Usage:** "Keep the pixel art at 16 by 16 and don't rotate sprites, it breaks the grid."
**Related:** pixel-perfect rendering (pixel art camera), sprite (2D sprite, sprite renderer), tilemap (tileset, tile-based level)
**Plain:** Game art drawn one tiny square at a time with a small set of colours, giving a blocky retro look.
**Simple:** Like a picture made from small square mosaic tiles, each placed by hand.

### Blender
**Meaning:** A free, open-source 3D creation suite covering modeling, sculpting, UVs, rigging, animation, rendering and compositing, widely used by indie and increasingly by larger game studios as a DCC tool.
**Usage:** "We do everything in Blender now and export glTF straight to the engine."
**Related:** DCC tool (digital content creation), Maya and 3ds Max, glTF (GL Transmission Format)
**Plain:** A free program for making 3D models, animations and renders, used by hobbyists and game studios.
**Simple:** Like a free, fully stocked workshop anyone can walk into to build 3D things.

### art bible (style guide)
**Meaning:** A living document that defines a game's visual rules, such as shape language, colour palettes, materials, lighting and reference, so every artist and outsourcer produces consistent work.
**Usage:** "Check the art bible: villains use sharp triangles and desaturated greens."
**Related:** art direction (art director), concept art, mood board
**Plain:** A guidebook that describes exactly how a game should look, so all the artists make things that fit together.
**Simple:** Like a brand book that tells everyone which colours and fonts a company uses.

### turnaround (model sheet, orthographic reference)
**Meaning:** Drawings of a character or prop from front, side, back and often three-quarter views at the same scale and pose, used as direct reference when modeling.
**Usage:** "Line up the front and side turnaround in the viewport before you start blocking."
**Related:** concept art, perspective vs orthographic projection (camera projection), digital sculpting
**Plain:** Drawings of one character from the front, side and back, so a 3D artist can build it accurately.
**Simple:** Like the front and side photos on an ID card that show the same face from two angles.

### paintover
**Meaning:** Painting directly over a screenshot or render of work in progress to show the intended changes, such as lighting, composition or detail, as quick direction for artists.
**Usage:** "I did a paintover on the plaza shot: warmer light, and push the statue to the left."
**Related:** art direction (art director), concept art, art pass (polish pass)
**Plain:** Painting on top of a game screenshot to show how it should be improved.
**Simple:** Like a teacher sketching corrections in red pen over a student's drawing.

### mood board
**Meaning:** A collection of reference images, colours and textures assembled to establish the look and feeling for a game, level or character before concept work begins.
**Usage:** "Pin some foggy northern coastlines to the mood board for act two."
**Related:** concept art, art bible (style guide), art direction (art director)
**Plain:** A collage of pictures gathered to show the feeling and style wanted for a game or scene.
**Simple:** Like cutting magazine pictures onto a board to plan the look of a new room.

### art direction (art director)
**Meaning:** Setting and guarding a game's visual identity, deciding style, quality bar and priorities, and reviewing art so it stays consistent; the art director leads this and owns the art bible.
**Usage:** "Art direction wants fewer saturated colours in the hub, so the quest markers pop."
**Related:** art bible (style guide), paintover, technical artist (tech art)
**Plain:** Deciding and protecting how a game looks overall, and checking that all the art matches that vision. The art director leads it.
**Simple:** Like a film director, but only for how everything in the game looks.

### art pass (polish pass)
**Meaning:** A scheduled round of work where artists replace placeholder assets or raise existing ones toward final quality across a level or feature, usually after gameplay is locked.
**Usage:** "The level gets its art pass once the layout is locked next sprint."
**Related:** placeholder art (programmer art), blockout (greybox, whitebox), art direction (art director)
**Plain:** A planned round of work where artists make a game area look finished, replacing rough stand-in art.
**Simple:** Like painting and decorating a house once the walls are built and won't move.

### art style (stylized vs realistic)
**Meaning:** The overall visual approach of a game, from photorealistic to stylized forms like cel-shaded, low-poly or painterly; it drives production cost, hardware budget and how well the game ages.
**Usage:** "We went stylized so the art holds up on Switch and doesn't date in five years."
**Related:** art bible (style guide), low-poly art style, hand-painted texturing, toon / cel shader ramp bands
**Plain:** The overall look a game goes for, from life-like to cartoon-like, which affects cost and how long it looks good.
**Simple:** Like choosing between a photograph and a cartoon to illustrate the same story.

### low-poly art style
**Meaning:** A deliberate aesthetic built from very simple geometry with visible facets, usually with flat shading and solid colours or gradient textures, chosen for its look and for cheap production and rendering.
**Usage:** "It's a low-poly style, so keep characters under 2k tris and no normal maps."
**Related:** high-poly and low-poly (polycount), flat shading vs smooth shading, art style (stylized vs realistic)
**Plain:** A look made of few, chunky flat shapes and simple colours, chosen on purpose because it looks clean and is easy to make.
**Simple:** Like folded-paper animals: few flat sides, yet clearly a fox or a bird.

### placeholder art (programmer art)
**Meaning:** Temporary stand-in assets, such as grey boxes, capsules or rough drawings, used so features can be built and tested before final art exists; programmer art is the humorous name for those made by non-artists.
**Usage:** "It's still programmer art; the real sword model lands next milestone."
**Related:** blockout (greybox, whitebox), art pass (polish pass), prototype (gameplay prototype, paper prototype)
**Plain:** Rough, temporary pictures or shapes used in a game while it's being built, before the real art is ready.
**Simple:** Like a cardboard cut-out of a sofa put in a room to check if the real one will fit.

### outsourcing (art outsourcing, co-development)
**Meaning:** Contracting external studios to produce game work, most commonly art assets at scale; co-development means an external team works on larger parts of the game alongside the main studio.
**Usage:** "Send the prop list to outsourcing with the art bible and the texel density spec."
**Related:** art bible (style guide), asset pipeline (import pipeline), concept art
**Plain:** Hiring other companies to make parts of a game, often lots of art, while the main team focuses on the core.
**Simple:** Like a restaurant buying its bread from a bakery instead of baking it in-house.

### Maya and 3ds Max
**Meaning:** Autodesk's long-standing commercial DCC tools: Maya is the industry standard for character rigging and animation, while 3ds Max is popular for modeling, environments and architecture; both are widely used in game studios.
**Usage:** "Animation is in Maya, environment props come from 3ds Max, both export FBX."
**Related:** DCC tool (digital content creation), Blender, FBX (Filmbox format)
**Plain:** Two well-known paid programs from Autodesk that game artists use to build and animate 3D models.
**Simple:** Like two professional workshops that studios have used for decades to build their 3D sets and characters.

### key art
**Meaning:** The main promotional illustration for a game, used on store pages, box covers, posters and trailers to set its identity; it often must work in many crops and aspect ratios.
**Usage:** "Key art needs a safe zone for the logo on every store capsule size."
**Related:** concept art, store listing (store page), art direction (art director)
**Plain:** The main poster picture used to advertise a game everywhere, like on store pages and box covers.
**Simple:** Like the movie poster on the cinema wall that tells you what kind of film it is.

### voxel art
**Meaning:** Art built from voxels, small cubes on a 3D grid, giving a blocky 3D look; made in tools such as MagicaVoxel and used in many indie and building games, often with simple flat colours.
**Usage:** "Model the props as voxel art, then export them as meshes so they batch."
**Related:** Voxel Grid, pixel art, low-poly art style
**Plain:** 3D art made from many tiny cubes, giving a blocky look.
**Simple:** Like building a sculpture from toy building bricks.

### asset turntable (model presentation)
**Meaning:** A render or video of a finished model rotating 360 degrees under neutral lighting, often with wireframe and texture breakdowns, used for reviews, approvals and portfolios.
**Usage:** "Post a turntable with wireframe so the lead can sign off the topology."
**Related:** art pass (polish pass), art direction (art director), DCC tool (digital content creation)
**Plain:** A short video of a 3D model spinning slowly, so people can check it from every side.
**Simple:** Like a cake displayed on a slowly turning stand in a bakery window.

### art budget (asset budget per scene)
**Meaning:** Agreed limits for what art may cost in a scene or per asset, such as triangles, texture memory, material count and draw calls, derived from frame-time and memory targets and enforced through reviews and tools.
**Usage:** "The market scene is over its art budget, 300 draw calls more than allowed."
**Related:** high-poly and low-poly (polycount), draw call, texture memory (texture budget), technical artist (tech art)
**Plain:** Limits on how detailed and heavy the art in each scene can be, so the game runs smoothly.
**Simple:** Like a weight limit for luggage: you can pack what you like as long as the bag stays under it.

### character artist
**Meaning:** The artist who builds playable characters, enemies and creatures from concept to game-ready model: sculpt, retopology, UVs, baking, textures and often clothes and hair. Close work with rigging and animation keeps the result able to move.
**Usage:** "Ask the character artist for a rough mesh now, so animation can test the cape early."
**Related:** environment artist, digital sculpting, retopology, technical animator
**Plain:** The person who builds the people and creatures of a game in 3D.
**Simple:** Like a puppet maker who carves the figure, sews its clothes and leaves room for the strings.

### environment artist (prop artist, world artist)
**Meaning:** The artist who creates the places in a game: modular buildings, terrain, props, materials and their arrangement in the level. In larger teams props, materials and world assembly are separate specialities.
**Usage:** "The environment artist can start the art pass once the blockout has survived two playtests."
**Related:** set dressing, modular kit, art pass, level design
**Plain:** The person who builds and decorates the places you walk through in a game.
**Simple:** Like a film set builder: the actors come and go, but every wall and teacup is theirs.

### lighting artist
**Meaning:** The artist who places and tunes light, exposure, fog and colour in levels and cutscenes to guide players, set mood and stay within the performance budget. The work depends on finished materials, so it is often squeezed near the end.
**Usage:** "Give the lighting artist final materials first, or the whole level gets lit twice."
**Related:** motivated lighting, light baking, color script, post process volume
**Plain:** The person who decides where light falls in a game and how each place feels.
**Simple:** Like the lighting technician at a concert: same stage, but suddenly it's intimate, eerie or wild.

### technical animator (rigger, tech animator)
**Meaning:** A specialist between animation and code who builds rigs, skinning, export tools and in-engine animation graphs. The role solves deformation problems and keeps animations cheap enough to run.
**Usage:** "The technical animator can add twist bones, so animators don't have to fake the forearm."
**Related:** rigging, technical artist, animation state graph, control rig
**Plain:** The person who gives game characters their digital skeleton and makes their animations work in the engine.
**Simple:** Like the person who strings the puppet, so that the puppeteer can make it dance.

### UI artist and UX designer (game UI/UX roles)
**Meaning:** Two related roles: the UX designer decides what information players need and how menus flow, and the UI artist gives it its look, icons and motion. In small teams one person does both.
**Usage:** "Let the UX designer test the inventory in grey boxes before the UI artist paints a single icon."
**Related:** HUD, art bible, UI animation, focus testing
**Plain:** One person plans how a game's menus work, the other makes them look good.
**Simple:** Like an architect who decides where the doors go and a decorator who chooses the handles.
