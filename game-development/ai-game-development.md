# AI-assisted game development

Terms from building games with coding agents, generated assets and automated checks.

### engine MCP server (Unity, Unreal and Godot MCP)
**Meaning:** A Model Context Protocol server that lets an AI assistant read a game project's scenes, assets and logs and carry out editor actions. Unity and Epic have shown official ones, and community versions exist for most engines.
**Usage:** "With the engine MCP server the agent reads the console error itself, I don't have to paste it."
**Related:** MCP, Blender MCP, editor utility scripts, headless build
**Plain:** A link that lets an AI helper look into and work in your game editor.
**Simple:** Giving the plumber the key, not describing the leak on the phone.

### agentic playtest (AI agent playtesting)
**Meaning:** Letting an AI agent start the game, press inputs, look at screenshots or state and report problems. It finds crashes, softlocks and unreachable places well, but is a poor judge of fun.
**Usage:** "The agentic playtest found the door that never opens, but a person has to say if the fight is any good."
**Related:** automated gameplay testing, test bridge, playtesting, stuck spot
**Plain:** A computer helper plays the game to look for faults.
**Simple:** A robot that tries every door in a new hotel.

### test bridge (game state hook for automation)
**Meaning:** A small debug interface in the game that lets a script read positions and scores, set a seed, jump to a level and send input, so tests don't rely on pictures alone.
**Usage:** "Expose player position and a skip-to-boss call on the test bridge, but strip it from release."
**Related:** debug cheats, automated gameplay testing, scripting define symbols, agentic playtest
**Plain:** A hidden control panel for testing the game by script.
**Simple:** A service hatch on a washing machine that only the mechanic uses.

### screenshot review loop (visual self-check)
**Meaning:** Having an agent or pipeline render the current state, inspect the picture, fix what looks wrong and repeat, because code that runs without errors can still look broken.
**Usage:** "No errors, but the hero is under the floor; add a screenshot review loop before you call it done."
**Related:** turntable render check, visual regression, headless Blender, render capture
**Plain:** Taking a picture, looking at it, fixing things, and then doing it again.
**Simple:** Stepping back from the wall to see if the picture hangs straight.

### one-shot game prompt (single-prompt game)
**Meaning:** Asking a model for a whole game in one request. It gives quick prototypes, but controls, art direction and level quality usually need a plan, checks and several rounds.
**Usage:** "A one-shot prompt got us a running game, not a good one."
**Related:** game design document, vertical slice, iteration time, agentic coding
**Plain:** Asking for a complete game in a single message.
**Simple:** Ordering a house by postcard: something arrives, but perhaps not your house.

### prompt-to-spec (idea expansion into a design brief)
**Meaning:** Turning a rough idea into a precise brief with camera, controls, art style, scope and acceptance checks before any code is generated, using established design terms.
**Usage:** "Say 'coyote time and a trauma-based shake' in the spec, not 'make it feel good'."
**Related:** game design document, design pillars, acceptance criteria, one-shot game prompt
**Plain:** Turning a loose idea into clear instructions.
**Simple:** Telling the hairdresser "two centimetres shorter" rather than "a bit nicer".

### asset style consistency (generated asset matching)
**Meaning:** Keeping generated or collected art in one look through a shared palette, reference images, equal texel density, the same outline and one lighting model.
**Usage:** "Each tree is nice alone, but the asset style consistency is zero; repaint them from one palette."
**Related:** art bible, limited palette, asset texel density, CC0 asset library
**Plain:** Making all pictures and models look as if one person made them.
**Simple:** A choir in the same robes instead of everyone in their own clothes.

### delighting (removing baked-in light)
**Meaning:** Removing shadows and highlights captured or painted into a texture, so the engine's own lights can light the object correctly. Scans and AI-generated textures often need it.
**Usage:** "The statue has a painted shadow on the lit side, run delighting on the albedo."
**Related:** albedo, photogrammetry, text-to-3D model generation, metalness / roughness workflow
**Plain:** Taking the old light and shadow out of a surface picture.
**Simple:** Washing off yesterday's make-up before putting on new.

### AI-generated content disclosure (store AI disclosure)
**Meaning:** Telling a store, and through it the players, how generative AI was used in a game's content. Steam's survey asks about AI content that players see or hear, not about tools that only help development, and rules differ between stores.
**Usage:** "The capsule was generated, so it goes into the AI disclosure on the store form."
**Related:** asset licence check, store listing, certification, content policy
**Plain:** Saying openly which parts of a game were made with AI.
**Simple:** The list of ingredients on a packet of biscuits.

### AI texture generation (tileable texture generation)
**Meaning:** Creating surface images from text or a picture with a generative model. For games they must tile, have a consistent scale and come with or be turned into matching normal and roughness maps.
**Usage:** "The generated bricks look great until you tile them, check the seams at 4 by 4."
**Related:** tileable texture, PBR, delighting, texture synthesis
**Plain:** A computer paints a surface such as stone or wood for you.
**Simple:** Ordering wallpaper by describing it on the phone.

### motion generation (text-to-motion)
**Meaning:** Generating skeletal animation from a description or from video with a trained model. Results need foot-slide cleanup, retargeting and looping before use.
**Usage:** "Text-to-motion gave us a decent limp, but the feet slide, so lock them with IK."
**Related:** motion capture, retargeting, mocap cleanup and solving, animation clip
**Plain:** A computer creates a body movement from a sentence.
**Simple:** Telling a mime "old man climbs stairs" and filming the result.

### video-to-mocap (markerless motion capture)
**Meaning:** Working out body movement from normal video without a suit or markers. It is cheap and quick for a first version, but weak on hidden limbs, hands and fast turns.
**Usage:** "Film yourself doing the roll and run it through markerless mocap for the blockout."
**Related:** motion capture, motion generation, retargeting, pose estimation
**Plain:** Getting a character's movement from a normal video.
**Simple:** A friend copying your dance from a phone clip.

### playable world model (generative interactive environment)
**Meaning:** A neural network that produces the next video frame from past frames and player input, giving a playable-looking world without an engine. Memory, consistency and rules remain weak compared with a normal game.
**Usage:** "The world model demo is impressive, but turn around twice and the house has moved."
**Related:** neural rendering, frame generation, world model, simulation
**Plain:** An AI that dreams up a game picture by picture as you press buttons.
**Simple:** A dream you can walk around in, where rooms change when you look away.

### splat scene in games (Gaussian splat environment)
**Meaning:** Using a photographed or generated Gaussian splat as a game environment. It looks photorealistic, but needs a separate collision mesh and is hard to relight or change.
**Usage:** "Use the splat for the look and an invisible low-poly mesh for the collision."
**Related:** Gaussian splatting, photogrammetry, collision mesh, relighting
**Plain:** Building a game place out of a cloud of coloured spots taken from photos.
**Simple:** A stage backdrop so real that you must put a wall behind it to lean on.
