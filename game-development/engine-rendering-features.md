# Engine Rendering Features

Named rendering features and pipelines in Unreal, Unity and other engines.

### Nanite (Unreal Engine 5 micropolygon geometry system)
**Meaning:** Unreal Engine 5's virtualized geometry system: meshes are split into clusters in a hierarchy, and the GPU culls and picks the cluster detail per view, rasterizing tiny triangles in software. It allows film-density meshes without hand-made LODs.
**Usage:** "Enable Nanite on the rock kit and delete the manual LODs."
**Related:** virtualized geometry, level of detail (LOD), GPU-driven rendering (GPU culling, indirect draw), Lumen
**Plain:** A feature of Unreal Engine 5 that lets games show extremely detailed 3D models by automatically drawing only as much detail as the screen can show.
**Simple:** Like a map app that loads street-level detail only for the area you are zoomed into.

### Lumen (Unreal Engine 5 global illumination)
**Meaning:** Unreal Engine 5's default fully dynamic global illumination and reflection system. It traces rays against the screen, signed distance fields or hardware ray tracing and shades hits from a surface cache, so bounced light updates without baking.
**Usage:** "With Lumen we skip the lightmap bake; just watch the GI noise in dark interiors."
**Related:** global illumination (GI), hybrid GI (Lumen-style GI), Lumen surface cache, Nanite
**Plain:** A lighting system in Unreal Engine 5 that works out how light bounces around a scene as the game runs, so lights can change without pre-calculating them.
**Simple:** Opening the curtains and the whole room brightens instantly, light bouncing off walls, without repainting the shadows.

### URP (Universal Render Pipeline)
**Meaning:** Unity's scalable scriptable render pipeline, built on SRP, targeting mobile, VR, consoles and PC. It offers forward, Forward+ and deferred paths and trades some high-end features for performance and reach.
**Usage:** "We're on URP so the same project ships on Switch-class hardware and phones."
**Related:** HDRP (High Definition Render Pipeline), Built-in Render Pipeline, SRP Batcher, shader graph
**Plain:** Unity's general-purpose way of drawing graphics, designed to run well on many kinds of devices, from phones to PCs.
**Simple:** A family car: not the fastest, but it runs well on any road and nearly anyone can drive it.

### HDRP (High Definition Render Pipeline)
**Meaning:** Unity's high-end scriptable render pipeline for PC and consoles, with physically based lighting units, volumetrics, ray tracing support and advanced materials. It targets high visual fidelity at the cost of scalability.
**Usage:** "Archviz uses HDRP for the physical light units and volumetric fog."
**Related:** URP (Universal Render Pipeline), physically based rendering (PBR), volumetric fog, light units (lux, candela, lumens, nits)
**Plain:** Unity's high-quality way of drawing graphics, aimed at powerful computers and game consoles, for realistic lighting and effects.
**Simple:** A sports car tuned for a racetrack: stunning on smooth roads, but not something you take down a dirt lane.

### Niagara (Unreal VFX system)
**Meaning:** Unreal Engine's node- and module-based visual effects system, where systems contain emitters built from spawn, update and render modules and can simulate on CPU or GPU. It replaced Cascade as Unreal's standard particle tool.
**Usage:** "Expose a user parameter on the Niagara system so gameplay can set the spark color."
**Related:** VFX graph (Niagara-style node-based VFX), Cascade, particle system (emitter), GPU particles
**Plain:** Unreal Engine's tool for making visual effects like fire, smoke and sparks, built by connecting blocks that control how particles appear and move.
**Simple:** A fireworks kit where you snap pieces together to choose how many sparks, how high they fly and what color they glow.

### Shuriken (Unity Particle System)
**Meaning:** Unity's built-in, component-based particle system, configured through modules such as emission, shape and color over lifetime, simulated on the CPU. It differs from the GPU-based VFX Graph and works in every Unity render pipeline.
**Usage:** "Use the Shuriken system for the muzzle flash; VFX Graph is overkill and doesn't run on the low-end target."
**Related:** particle system (emitter), VFX graph (Niagara-style node-based VFX), Niagara, URP (Universal Render Pipeline)
**Plain:** Unity's standard tool for making effects like smoke and sparks, set up by ticking options in a list rather than wiring nodes.
**Simple:** A ready-made sparkler: set a few dials for color and length and light it, simple and works almost anywhere.

### Built-in Render Pipeline (Unity legacy pipeline, BiRP)
**Meaning:** Unity's original general-purpose renderer with forward and deferred paths, customizable mainly through command buffers rather than C# pipeline code. URP and HDRP supersede it, but many older assets and tutorials still target it.
**Usage:** "That asset store shader only works in the Built-in Render Pipeline; it needs porting to URP."
**Related:** URP (Universal Render Pipeline), HDRP (High Definition Render Pipeline), surface shader, forward vs deferred rendering
**Plain:** The older way Unity draws graphics, used before its newer options. Many older add-ons and guides still assume it.
**Simple:** An old phone charger: it still works and lots of gear uses it, but new devices expect the new plug.

### ShaderLab (Unity shader syntax)
**Meaning:** Unity's declarative language for shader files that wraps HLSL code with Properties, SubShader and Pass blocks, tags and render state such as blending and culling. Unity uses it to bind material settings and pick passes per pipeline.
**Usage:** "Add a ShaderLab tag so URP picks up the pass for depth only."
**Related:** HLSL, multi_compile and shader_feature, shader graph, surface shader
**Plain:** The text format Unity uses to package a shader: it lists the settings an artist can change and how the drawing should be done.
**Simple:** The cover sheet on a recipe card listing ingredients and oven settings, around the actual cooking steps.

### multi_compile and shader_feature (Unity shader keywords)
**Meaning:** Unity shader pragmas that declare keywords, each generating compiled shader variants. multi_compile always builds every variant for runtime toggling; shader_feature builds only variants used by materials in the build, which limits variant counts.
**Usage:** "Switch that pragma to shader_feature; multi_compile is adding thousands of variants to the build."
**Related:** shader permutation (shader variant explosion), ShaderLab, shader stripping, shader compilation stutter
**Plain:** Switches inside a shader that create separate versions of it. One kind builds every version just in case; the other builds only the versions actually used.
**Simple:** Printing a menu in every language just in case, versus printing only the languages your guests actually speak.

### master material (parent material, uber material)
**Meaning:** An Unreal practice of building one heavily parameterized base material and deriving many material instances from it that only change parameters. Instances avoid recompiling shaders and keep looks consistent across assets.
**Usage:** "Don't make a new material for the crate; make an instance of the prop master material."
**Related:** material instance, material function, uber shader, shader permutation (shader variant explosion)
**Plain:** One main surface template with many adjustable settings, from which artists make variations just by changing those settings.
**Simple:** A basic cake recipe where you only swap the flavor and icing color to make dozens of different cakes.

### material function (Unreal reusable material graph)
**Meaning:** An Unreal asset containing a reusable subgraph of material nodes with defined inputs and outputs, dropped into many materials like a function call. Editing it updates every material that uses it.
**Usage:** "Put the wetness logic in a material function so rocks and walls share it."
**Related:** master material, shader graph, material parameter collection, node-based shader editor
**Plain:** A reusable piece of a material's logic that can be plugged into many materials, so one change updates them all.
**Simple:** A sauce you make once and use in many dishes; improve the sauce and every dish gets better.

### custom depth and custom stencil (Unreal)
**Meaning:** Unreal per-object options that render selected meshes into an extra depth buffer and stencil value, which post-process materials then read. Common uses include outlines, x-ray silhouettes through walls and highlighting interactable objects.
**Usage:** "Turn on custom depth with stencil value two for pickups so the post process draws the outline."
**Related:** stencil test / stencil buffer, post process volume, post-process outline / toon shading, depth buffer (depth-stencil buffer)
**Plain:** A way to mark chosen objects in a scene so a later screen effect can find them, for example to draw outlines or show them through walls.
**Simple:** Highlighting certain words in a book so a friend can later find and circle just those.

### light mobility (static, stationary, movable lights)
**Meaning:** An Unreal light setting deciding how much is baked: static lights are fully baked into lightmaps, stationary lights bake indirect light and static shadows but keep dynamic direct light, and movable lights are fully dynamic. It trades quality, flexibility and cost.
**Usage:** "Set the lamp to stationary so we can dim it at runtime but keep baked bounce."
**Related:** baked lighting / lightmaps, Lightmass, dynamic lighting, Lumen
**Plain:** A setting that decides whether a light's effect is calculated ahead of time, partly ahead of time, or live while the game runs.
**Simple:** A painted sunset on a wall never changes; a dimmer switch can change brightness; a torch can be carried anywhere.

### Lightmass (Unreal light baking, GPU Lightmass)
**Meaning:** Unreal's offline global illumination baker that computes bounced light and shadows for static and stationary lights into lightmaps and volumetric lighting samples. GPU Lightmass is a faster variant using hardware ray tracing.
**Usage:** "Lightmass took three hours; try GPU Lightmass for the interior bake."
**Related:** baked lighting / lightmaps, light mobility, global illumination (GI), lightmap texel density
**Plain:** Unreal's tool that calculates how light bounces around a level ahead of time and saves the result, so the game doesn't have to do it while running.
**Simple:** Like taking a long-exposure photo of a room's light once and hanging it up, instead of re-lighting the room every day.

### MetaHuman (Unreal digital humans)
**Meaning:** Epic Games' framework and tools for creating realistic, fully rigged digital human characters for Unreal Engine, with ready-made facial rigs, hair, clothing and LODs. It also supports creating characters from scans and capturing facial performance.
**Usage:** "Use a MetaHuman for the cinematic lead; we only need to retarget the body animation."
**Related:** facial animation (blendshapes, facial rig), retargeting, Animation Blueprint, Unreal Engine
**Plain:** A set of tools for Unreal Engine that makes very lifelike human characters, already set up so they can move and show facial expressions.
**Simple:** Like a dress-up doll kit with realistic faces: pick features and the doll is ready to act out scenes.

### MetaSounds (Unreal procedural audio graphs)
**Meaning:** Unreal Engine 5's node-based audio system where sound sources are graphs of sample-accurate DSP and logic nodes, able to generate and process audio procedurally. It is the successor to Sound Cues for most new audio work.
**Usage:** "Build the engine sound as a MetaSound so RPM drives pitch and layers directly."
**Related:** procedural audio, game audio middleware (Wwise, FMOD), DSP, pitch and gain randomization
**Plain:** Unreal Engine's tool for building sounds by wiring together blocks, so a sound can change live with what happens in the game.
**Simple:** A music box where you can swap gears while it plays, so the tune changes with how fast you turn it.

### Cinemachine (Unity camera system)
**Meaning:** A Unity package of procedural virtual cameras that follow, aim, frame and shake automatically, while a brain on the real camera blends between them by priority. It replaces hand-written camera scripts for gameplay and cutscenes.
**Usage:** "Raise the boss-arena Cinemachine camera's priority on trigger and let the brain blend."
**Related:** camera rig, camera shake (screen shake), Timeline, third-person camera
**Plain:** A Unity add-on that moves the game camera automatically, following characters, framing shots and switching smoothly between views.
**Simple:** A TV director with several camera operators, choosing which shot goes on screen and cutting smoothly between them.

### Animation Blueprint (AnimBP, Unreal)
**Meaning:** An Unreal asset that drives a skeletal mesh's pose each frame, with an Event Graph that reads gameplay state into variables and an Anim Graph of state machines, blend spaces and IK nodes that produce the final pose.
**Usage:** "Read the crouch flag in the Animation Blueprint, not in the character tick."
**Related:** animation state graph (locomotion state machine), blend tree, Animator Controller, blueprints / visual scripting
**Plain:** In Unreal Engine, the setup that decides which animation a character plays at each moment based on what it is doing.
**Simple:** A puppeteer watching the stage and choosing which moves to make the puppet perform next.

### Animator Controller (Mecanim, Unity)
**Meaning:** Unity's animation state machine asset, part of the Mecanim system, with states, transitions, parameters, blend trees and layers with avatar masks. Scripts set parameters and the controller chooses and blends clips.
**Usage:** "Add an upper-body layer to the Animator Controller so he can reload while running."
**Related:** blend tree, Animation Blueprint, Humanoid rig and Avatar, finite state machine (FSM)
**Plain:** Unity's chart of a character's animations and the rules for switching between them, like from walking to jumping.
**Simple:** A flowchart on the fridge: if hungry go to kitchen, if tired go to bed, deciding what happens next.

### instanced static mesh (ISM, HISM)
**Meaning:** An Unreal component that renders many copies of one static mesh with different transforms through instanced draws. The hierarchical variant (HISM) groups instances into a tree for per-cluster culling and LOD, which suits foliage.
**Usage:** "Convert those 4,000 fence posts to an instanced static mesh; it's one draw call per LOD instead of thousands."
**Related:** GPU instancing, draw call, foliage instancing, level of detail (LOD)
**Plain:** A way to draw thousands of copies of the same object, like trees or fence posts, very cheaply by sending them to the graphics card together.
**Simple:** Using a rubber stamp to print a hundred identical stars instead of drawing each one by hand.

### post process volume
**Meaning:** A world-space volume that applies post-processing settings such as exposure, color grading, bloom and ambient occlusion while the camera is inside it, blending with others by priority and blend weight. An unbound volume applies everywhere.
**Usage:** "Add a post process volume in the cave so exposure adapts darker there."
**Related:** post-process color grading, post-process bloom, auto exposure (eye adaptation), custom depth and custom stencil
**Plain:** An invisible zone in a level that changes the look of the picture, like brightness or color, whenever the camera is inside it.
**Simple:** Putting on tinted sunglasses whenever you step into a certain room, and taking them off as you leave.

### Lumen surface cache (cards)
**Meaning:** Lumen's low-resolution captures of mesh surfaces, taken from several directions as cards and stored in an atlas with material properties and lighting. Ray hits shade from this cache instead of evaluating full materials, keeping tracing cheap.
**Usage:** "The wall is black in Lumen because it has no cards; check the surface cache view."
**Related:** Lumen, radiance cache, signed distance field (SDF), global illumination (GI)
**Plain:** A rough, simplified snapshot of every surface in the scene that Unreal's lighting system looks up, instead of the full detailed surfaces, to save time.
**Simple:** Checking a small printed map of the house to know what color each room is, instead of walking into every room.

### Cascade (legacy Unreal particle editor)
**Meaning:** Unreal Engine 3 and 4's emitter- and module-based particle editor, simulated mainly on the CPU. Niagara replaced it, and Cascade is deprecated in Unreal Engine 5, so old effects are typically converted.
**Usage:** "Those Cascade effects still work, but convert them to Niagara before the engine upgrade."
**Related:** Niagara, particle system (emitter), VFX graph (Niagara-style node-based VFX), legacy migration
**Plain:** Unreal Engine's older tool for making effects like smoke and sparks, now replaced by a newer tool.
**Simple:** An old flip-phone still makes calls, but new features only come to smartphones, so people switch.

### SRP Batcher (Unity)
**Meaning:** A Unity Scriptable Render Pipeline optimization that keeps each material's properties in persistent GPU constant buffers, so consecutive draws using the same shader variant need far fewer state changes. Shaders must declare compatible per-material buffers.
**Usage:** "The frame debugger says the shader isn't SRP Batcher compatible; move the properties into the per-material buffer."
**Related:** draw call batching (dynamic batching, static batching), URP (Universal Render Pipeline), MaterialPropertyBlock, constant buffer
**Plain:** A Unity speed-up that stores each material's settings on the graphics card so the computer doesn't resend them every time it draws something.
**Simple:** Leaving your tools laid out on the bench between jobs instead of packing and unpacking the toolbox for each one.

### GPU Resident Drawer (Unity 6)
**Meaning:** A Unity 6 feature that automatically renders compatible GameObject mesh renderers through the BatchRendererGroup API with GPU instancing, cutting CPU draw overhead in large scenes without code changes. In URP it requires the Forward+ path.
**Usage:** "Turning on the GPU Resident Drawer halved our render thread time in the forest level."
**Related:** GPU-driven rendering (GPU culling, indirect draw), GPU instancing, SRP Batcher, draw call
**Plain:** A Unity 6 feature that hands more of the drawing work to the graphics card, so scenes with many objects run faster.
**Simple:** Instead of a manager handing out every task one by one, the team gets the whole list and gets on with it.

### Adaptive Probe Volumes (APV, Unity)
**Meaning:** Unity's light probe system that automatically places probes in a grid whose density adapts to scene geometry, and samples them per pixel. It replaces hand-placed light probe groups and gives smoother indirect lighting on dynamic and large objects.
**Usage:** "Switch to Adaptive Probe Volumes; nobody wants to hand-place probes across the whole city again."
**Related:** light probes, irradiance volume (probe grid), light probe leak, baked lighting / lightmaps
**Plain:** A Unity feature that automatically scatters many small light sensors through a scene, then uses them to light moving objects smoothly.
**Simple:** Like a weather app with sensors spread over a city, more where buildings are dense, telling you the temperature at any street.

### surface shader (Unity Built-in pipeline)
**Meaning:** A Unity Built-in Render Pipeline shader type where authors write only a surface function setting albedo, normal and other properties, and Unity generates the lighting passes. Surface shaders are not supported in URP or HDRP.
**Usage:** "That's a surface shader, so it'll go pink when we switch to URP; rebuild it in Shader Graph."
**Related:** Built-in Render Pipeline, ShaderLab, shader graph, URP (Universal Render Pipeline)
**Plain:** An older, shorter way to write Unity shaders where you only describe how a surface looks, and Unity adds the lighting for you.
**Simple:** Filling in a form with paint colors and shine, and the shop mixes the actual paint for you.

### MaterialPropertyBlock (Unity per-renderer overrides)
**Meaning:** A Unity API for overriding material properties such as color on a single renderer without creating a new material instance. It avoids material duplication, though in SRP it breaks SRP Batcher compatibility for that renderer.
**Usage:** "Tint the crates with a MaterialPropertyBlock instead of cloning materials at runtime."
**Related:** material instance, SRP Batcher, GPU instancing, renderer
**Plain:** A way in Unity to change a setting, like color, on just one object without making a whole new copy of its material.
**Simple:** Putting a colored sticker on one mug instead of ordering a whole new set of mugs in that color.

### material parameter collection (MPC, Unreal global material parameters)
**Meaning:** An Unreal asset holding global scalar and vector parameters that any material can read, updated once from gameplay to affect all of them. Common uses are wind, wetness, time of day and player position effects.
**Usage:** "Drive rain wetness from a material parameter collection so every surface gets wet together."
**Related:** master material, material function, global shader constants, weather system
**Plain:** A shared set of settings that every material in a game can read, so changing one value, like wetness, updates the whole world at once.
**Simple:** A single thermostat setting the temperature for every room in the house.

### Progressive Lightmapper (Unity)
**Meaning:** Unity's path-tracing lightmap baker, running on CPU or GPU, that refines lightmaps progressively and prioritizes the view in the editor for fast previews. It replaced Enlighten for baked lightmaps.
**Usage:** "Use the GPU Progressive Lightmapper and drop the sample count for iteration bakes."
**Related:** baked lighting / lightmaps, Lightmass, path tracing, Adaptive Probe Volumes
**Plain:** Unity's tool for calculating lighting in advance, showing a rough result quickly and improving it the longer it runs.
**Simple:** A photo developing in a tray: a faint image appears first and gets sharper the longer you wait.

### Enlighten (precomputed realtime GI)
**Meaning:** Lighting middleware that precomputes how static surfaces see each other, so bounced light can be recalculated quickly at runtime when lights change. Geometry must stay static. Unity still includes it but marks it as deprecated, and dynamic global illumination has replaced it in many newer projects.
**Usage:** "Our old project uses Enlighten for the day and night cycle, for the new one choose a method that isn't deprecated."
**Related:** global illumination (GI), baked lighting / lightmaps, radiosity, Progressive Lightmapper
**Plain:** An older lighting tool that works out ahead of time how surfaces face each other, so bounced light can update live when lights change. Newer methods have mostly taken over.
**Simple:** Knowing in advance which mirrors face which windows, so you can quickly tell how the room brightens when any curtain opens.

### Substrate (Unreal layered material framework)
**Meaning:** An Unreal Engine 5 material framework that replaces fixed shading models with composable slabs, each a physically based layer, which can be stacked and mixed to describe surfaces like coated metal, dusty glass or skin.
**Usage:** "With Substrate we can put clear coat over the car paint and dust on top in one material."
**Related:** physically based rendering (PBR), shading model, master material, BRDF
**Plain:** A newer Unreal system for describing what surfaces are made of by stacking realistic layers, like varnish over wood, instead of choosing from fixed presets.
**Simple:** Layering clear nail polish over glitter over a base color, instead of buying a single bottle in one finish.

### Movie Render Queue (Unreal offline rendering)
**Meaning:** An Unreal tool for rendering Sequencer cinematics offline at high quality, accumulating many temporal and spatial samples per frame for clean anti-aliasing and motion blur and outputting passes such as EXR layers.
**Usage:** "Render the trailer through Movie Render Queue with 64 samples so motion blur is clean."
**Related:** cinematics, temporal anti-aliasing (TAA), motion blur, path tracing
**Plain:** A tool in Unreal for making very high-quality videos from game scenes, taking extra time per picture because it doesn't need to run live.
**Simple:** Taking each photo of a film slowly with a tripod, rather than filming fast with a phone while walking.

### Humanoid rig and Avatar (Unity)
**Meaning:** Unity's mapping of a character's skeleton to a standard human bone definition, stored as an Avatar. Humanoid animations then work on any mapped character, enabling retargeting, muscle limits and humanoid IK.
**Usage:** "Set the import to Humanoid and fix the Avatar mapping so the mocap retargets onto her."
**Related:** retargeting, Animator Controller, skeletal animation (skeleton), T-pose vs A-pose (reference pose for retargeting)
**Plain:** A Unity setting that matches a character's bones to a standard human body plan, so animations made for one person-shaped character work on others.
**Simple:** A sewing pattern labelled shoulder, elbow, knee, so the same dance instructions fit dancers of any size.

### Godot renderers (Forward+, Mobile, Compatibility)
**Meaning:** Godot 4's three rendering methods: Forward+ is the full-featured clustered renderer for desktop, Mobile is a simpler path for phones and lower-end GPUs, and Compatibility uses OpenGL for old hardware and the web. Each trades features for reach.
**Usage:** "The web export needs the Compatibility renderer, so SDFGI and volumetric fog are off."
**Related:** forward vs deferred rendering, clustered shading (Forward+), SDFGI, Godot shading language and visual shaders
**Plain:** Godot offers three ways to draw graphics: one with all features for strong computers, one lighter for phones, and one basic for older devices and web browsers.
**Simple:** Three versions of the same book: full color hardback, lighter paperback, and plain large print anyone can read.

### SDFGI (Godot signed distance field global illumination)
**Meaning:** Godot 4's real-time global illumination for large scenes, which builds cascades of signed distance fields of static geometry around the camera and traces them for bounced light. It needs no baking and is available in the Forward+ renderer.
**Usage:** "Turn on SDFGI for the open world; baking lightmaps for terrain this size isn't practical."
**Related:** Signed Distance Field (SDF), global illumination (GI), Godot renderers, DDGI (dynamic diffuse global illumination)
**Plain:** A Godot lighting feature that works out bounced light live using a simplified shape map of the world around the camera, so nothing needs pre-calculating.
**Simple:** Like a bat sensing a cave's walls with sound to know where light would spread, updated as it flies.

### Godot shading language and visual shaders
**Meaning:** Godot's GLSL-like shader language, where each shader declares a type such as spatial, canvas_item, particles, sky or fog and fills engine-defined functions; visual shaders are the node-based editor that produces the same shaders.
**Usage:** "Write it as a canvas_item shader so the 2D sprites get the dissolve."
**Related:** GLSL, shader graph, Godot renderers, ShaderLab
**Plain:** Godot's own language for writing graphics effects, plus a version where you connect blocks visually instead of typing code.
**Simple:** Writing a recipe by hand, or building it from picture cards; either way you end up with the same dish.

### Unreal PCG framework (PCG graph, Procedural Content Generation framework)
**Meaning:** Unreal Engine 5's node-graph framework for rule-based content generation, which samples landscapes, splines and volumes into point data, filters and transforms it, and spawns meshes or actors, in the editor or at runtime.
**Usage:** "Use the PCG graph to scatter trees by slope and clear them along the road spline."
**Related:** procedural content generation (PCG), instanced static mesh, foliage instancing, world partition
**Plain:** A tool in Unreal Engine for filling worlds automatically, like placing trees and rocks, by setting rules in a diagram instead of placing everything by hand.
**Simple:** A gardener told 'plant trees on hills, keep paths clear' who then plants the whole park by those rules.
