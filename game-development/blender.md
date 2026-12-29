# Blender and 3D asset creation

Everyday Blender terms, modeling operations, headless scripting and the tools around them.

### headless Blender (background mode, blender -b)
**Meaning:** Running Blender from the command line without its window, using the --background flag, usually together with a Python script or render flags. It lets scripts, build servers and coding agents create, convert and render models automatically.
**Usage:** "Run headless Blender in CI: blender -b prop.blend -P export.py, and fail the job if the script errors."
**Related:** bpy, Blender Python script, asset pipeline, headless build
**Plain:** Using Blender without opening its window. A script tells it what to build, change or render.
**Simple:** Ordering by letter from a workshop: you never go in, but the finished chair arrives.

### bpy (Blender Python API)
**Meaning:** Blender's Python module, which gives scripts access to scene data, operators and settings, so nearly everything in the interface can be automated. It also exists as a package that can be imported outside the Blender application.
**Usage:** "Write a bpy script that generates the crates, applies the modifiers and exports GLB."
**Related:** headless Blender, bmesh, Blender operator, Blender add-on
**Plain:** The set of Python commands that lets a program control Blender.
**Simple:** A remote control with a button for everything the machine can do.

### Blender operator (bpy.ops)
**Meaning:** A Blender action such as extrude, join or export that can be called from Python. Operators depend on the current context, meaning the mode, selection and active object, so they often fail in background scripts where direct data access works.
**Usage:** "The operator's poll failed because nothing is active in background mode; use bmesh instead."
**Related:** bpy, bmesh, headless Blender, undo/redo stack
**Plain:** One Blender command, like "extrude" or "export", that a script can press for you. It only works if the right thing is selected.
**Simple:** Telling someone "lift it": useless unless they already have their hands on the box.

### bmesh (Blender mesh editing API)
**Meaning:** Blender's Python module for editing mesh data directly, with access to connected vertices, edges and faces and with functions such as bevel and extrude. It works without selections or edit mode, which makes it reliable in scripts.
**Usage:** "Build the staircase with bmesh, then write it to the mesh and free it."
**Related:** bpy, Blender operator, polygon mesh, procedural modeling
**Plain:** A set of commands for changing a shape's points and surfaces directly from a script.
**Simple:** Reshaping the clay with your own hands instead of asking someone to press a button.

### procedural modeling (code-driven modeling)
**Meaning:** Creating geometry from rules, node graphs or scripts with adjustable parameters rather than by moving points by hand, so variations and later changes are cheap.
**Usage:** "Make the fence procedural, then the length and number of posts are just two sliders."
**Related:** Geometry Nodes, Houdini and HDAs, bpy, procedural content generation
**Plain:** Making 3D shapes from rules and numbers, so you can change a number and get a new version.
**Simple:** A knitting pattern: change the size at the top and the whole jumper adapts.

### Geometry Nodes (Blender)
**Meaning:** Blender's node-based system for creating and changing geometry, used as a modifier. It handles scattering, instancing and parametric objects without destroying the original mesh.
**Usage:** "Scatter the rocks with Geometry Nodes, and realise the instances before exporting."
**Related:** Blender modifier, procedural modeling, Houdini and HDAs, realize instances
**Plain:** A way to build or scatter 3D shapes in Blender by connecting boxes that each do one step.
**Simple:** A marble run: change one piece of track and everything after it changes too.

### realize instances (Blender)
**Meaning:** Turning instances, which share one mesh, into real separate geometry. Exporters and some later operations need it, but memory use and triangle count rise sharply.
**Usage:** "The export is empty because the scatter is still instances; realise them or export the points."
**Related:** Geometry Nodes, GPU instancing, apply modifiers, polygon mesh
**Plain:** Turning repeated references to one shape into real copies.
**Simple:** Printing out every page instead of writing "same as page one" a hundred times.

### Blender modifier (modifier stack)
**Meaning:** A non-destructive operation on an object, such as mirror, bevel or subdivision, that recalculates live while the base mesh stays editable. Modifiers run in order from top to bottom, and the order changes the result.
**Usage:** "Put the bevel after the boolean in the modifier stack or the cut edges stay razor sharp."
**Related:** mirror modifier, bevel modifier, apply modifiers, Geometry Nodes
**Plain:** An effect placed on a 3D shape that you can change or remove later, because the original stays untouched.
**Simple:** Wearing sunglasses: the world looks different, but you can take them off at any time.

### apply modifiers
**Meaning:** Making the results of modifiers permanent in the mesh, or letting the exporter do so. Applying changes the vertex count, which can remove or block shape keys, so rigged faces need care.
**Usage:** "Tick apply modifiers in the GLB export, but not on the head, it has shape keys."
**Related:** Blender modifier, export settings, blend shapes, realize instances
**Plain:** Locking in the effects on a shape so that they become part of it for good.
**Simple:** Baking the cookie: afterwards you can't reshape the dough.

### mirror modifier (symmetry modeling)
**Meaning:** A modifier that copies one half of a model across an axis so only one side has to be modelled. Clipping keeps the middle vertices on the seam so the halves join without a gap.
**Usage:** "Turn on clipping in the mirror modifier, there's a slit down the middle of the helmet."
**Related:** Blender modifier, symmetry, overlapping and mirrored UVs, pivot point
**Plain:** You build half of a shape and the computer makes the matching other half.
**Simple:** Folding wet paint on paper to get a butterfly with two equal wings.

### array modifier
**Meaning:** A modifier that repeats a mesh a set number of times at a fixed offset or along a curve, used for chains, fences and stairs. With merge enabled, touching copies join into one surface.
**Usage:** "Use an array with a curve for the tank tracks instead of placing every link."
**Related:** Blender modifier, mirror modifier, spline tools, instancing
**Plain:** A tool that repeats one shape many times in a neat row or along a line.
**Simple:** Paper dolls: cut one, unfold, and get a whole row.

### bevel (chamfer, edge rounding)
**Meaning:** Replacing a sharp edge with one or more narrow faces so it catches light as real objects do. In games, small bevels with weighted normals make hard surfaces look much better for few triangles.
**Usage:** "Everything looks like cardboard because no edge has a bevel."
**Related:** weighted normals, bevelled edges, support loops, hard-surface modeling
**Plain:** Slightly rounding or cutting off a sharp edge so that it shines like a real object's edge.
**Simple:** The softened edge of a wooden table that doesn't hurt when you bump it.

### extrude (extrusion)
**Meaning:** Pulling selected faces, edges or vertices outward to create new geometry connected to the original. It is the basic step for growing shapes in polygon modeling.
**Usage:** "Start from a cube, extrude the arms out, and keep it all quads."
**Related:** inset faces, loop cut, box modeling, polygon mesh
**Plain:** Pulling part of a surface outward so that the shape grows.
**Simple:** Pushing dough through a press so it comes out as a longer piece.

### inset faces
**Meaning:** Creating a smaller copy of a face inside its own border, leaving a ring of new faces around it. It is usually followed by an extrude to make windows, panels or buttons.
**Usage:** "Inset the panel, then push it in two centimetres for the vent."
**Related:** extrude, bevel, loop cut, hard-surface modeling
**Plain:** Drawing a smaller frame inside a flat surface so the middle can be pushed in or out.
**Simple:** The line inside a picture frame where the frame ends and the picture begins.

### loop cut (edge loop insertion)
**Meaning:** Adding a ring of edges around a mesh through a strip of quads, to add detail or control how it bends or smooths. The cut stops where it meets a triangle or n-gon.
**Usage:** "Add two loop cuts at the elbow so it doesn't collapse when the arm bends."
**Related:** model topology, support loops, extrude, polygon face types
**Plain:** Adding a new ring of lines around a shape so it can bend or show more detail.
**Simple:** Adding another fold line to a paper lantern so it can bend there.

### merge by distance (remove doubles, weld)
**Meaning:** Joining vertices that lie closer together than a set limit. It repairs split seams, duplicate points and shading cracks after imports, mirrors or booleans.
**Usage:** "Merge by distance first; the shading breaks because every edge has two vertices on it."
**Related:** non-manifold geometry, recalculate normals, watertight mesh, boolean modeling
**Plain:** Joining points that sit in almost the same place so the shape has no hidden cracks.
**Simple:** Gluing together two sheets that only looked like one.

### recalculate normals (flipped normals fix)
**Meaning:** Making all faces of a mesh point consistently outward. Faces that point inward vanish in engines with backface culling and look dark or inverted.
**Usage:** "The roof is invisible in the engine because its normals are flipped; recalculate them outside."
**Related:** surface normal, backface culling, face orientation overlay, polygon mesh
**Plain:** Making sure that every surface of a shape faces outward so it can be seen.
**Simple:** Turning a jumper the right way out before you wear it.

### face orientation overlay (Blender)
**Meaning:** A viewport overlay that shows back faces in red, so flipped normals are noticed before export. Older versions also coloured front faces blue.
**Usage:** "Switch on face orientation; every red patch will be a hole in the game."
**Related:** recalculate normals, backface culling, surface normal, viewport display modes
**Plain:** A view that paints the back of each surface red, so you notice parts that are inside out.
**Simple:** A shirt with a coloured lining: if you see the lining, it's inside out.

### watertight mesh (closed mesh, manifold mesh)
**Meaning:** A mesh whose surface encloses a volume with no holes, loose edges or inner faces. Booleans, voxel remeshing, 3D printing and convex decomposition need or work best with one.
**Usage:** "The boolean fails since the wall isn't watertight, there's a missing face at the bottom."
**Related:** non-manifold geometry, boolean modeling, merge by distance, voxel remesh
**Plain:** A 3D shape with no holes in its skin.
**Simple:** A balloon that holds air because there isn't a single hole in it.

### box modeling (primitive-based modeling)
**Meaning:** Building a model by starting with a simple primitive such as a cube and refining it step by step with extrusions, loop cuts and bevels.
**Usage:** "Box model the car first and only add detail once the proportions are right."
**Related:** extrude, loop cut, blockout, hard-surface modeling
**Plain:** Making a 3D object by starting with a simple block and shaping it bit by bit.
**Simple:** Carving a toy from a wooden block, rough shape first and details last.

### primitive assembly (building from primitives)
**Meaning:** Making an object by combining cubes, spheres and cylinders without shaping one connected mesh. It is quick and easy to generate from code, but looks crude if silhouettes, bevels and overlaps are neglected.
**Usage:** "The hero is still a primitive assembly, two spheres and four cylinders; it needs one shaped body."
**Related:** box modeling, silhouette readability, low-poly art style, kitbashing
**Plain:** Putting an object together from simple balls, boxes and tubes.
**Simple:** A snowman: three balls and a carrot, and everyone knows what it is.

### lathe (revolve, spin, screw modifier)
**Meaning:** Creating a round object by rotating a profile curve around an axis, which suits bottles, columns, wheels and barrels.
**Usage:** "Draw half the vase outline and lathe it with sixteen segments."
**Related:** curve modeling, extrude, sweep along a curve, primitive assembly
**Plain:** Spinning a drawn outline around a middle line to make a round object.
**Simple:** A potter's wheel turning a hand's outline into a round pot.

### sweep along a curve (curve to mesh, bevel curve)
**Meaning:** Pulling a profile shape along a path to make cables, pipes, rails and mouldings. The path stays editable, so the shape can be rerouted later.
**Usage:** "Make the cables by sweeping a small circle along curves, six sides is plenty."
**Related:** spline tools, lathe, curve modeling, array modifier
**Plain:** Pulling a flat shape along a line to make things such as pipes or rails.
**Simple:** Squeezing toothpaste along a line on the table.

### curve modeling (Bezier and NURBS curves)
**Meaning:** Building shapes from editable mathematical curves rather than polygons. Curves stay smooth at any resolution and are turned into a mesh before export.
**Usage:** "Model the logo as curves and convert to mesh at the end with a sensible resolution."
**Related:** sweep along a curve, lathe, Bezier curve, spline tools
**Plain:** Making shapes from smooth lines with handles that bend them.
**Simple:** Bending a garden hose into shape instead of stacking bricks.

### CSG (constructive solid geometry)
**Meaning:** Describing solids by adding, subtracting and intersecting simple volumes. Level editors use it for fast blockouts, and code-based modellers build whole objects with it.
**Usage:** "Block out the corridor with CSG brushes and replace them with modular pieces later."
**Related:** boolean modeling, blockout, CSG nodes (Godot), watertight mesh
**Plain:** Making shapes by adding simple blocks together or cutting one block out of another.
**Simple:** Pressing a round cutter into dough to leave a hole.

### voxel remesh (remesh modifier)
**Meaning:** Rebuilding a mesh from a voxel grid so its surface has even density and no overlaps. It joins separate parts and helps sculpting, but it blurs sharp edges and loses UVs.
**Usage:** "Voxel remesh the joined body parts before sculpting, then retopo at the end."
**Related:** digital sculpting, retopology, watertight mesh, dynamic topology
**Plain:** Rebuilding a messy shape out of small equal cells so that it becomes one clean skin.
**Simple:** Melting several candles together and letting them set as one smooth lump.

### dynamic topology (dyntopo)
**Meaning:** A sculpting mode that adds or removes triangles under the brush as you work, so detail appears only where it is needed. The resulting mesh needs retopology before animation.
**Usage:** "Rough out the creature with dyntopo and don't worry about topology yet."
**Related:** digital sculpting, voxel remesh, multiresolution sculpting, retopology
**Plain:** A sculpting mode where the clay gets finer exactly where you are working.
**Simple:** Clay that grows more clay under your fingers wherever you add detail.

### multiresolution sculpting (multires modifier)
**Meaning:** Sculpting on several subdivision levels of one mesh, so big forms can be changed on a low level while fine detail on the higher levels is kept. The difference can be baked to a normal map.
**Usage:** "Fix the jaw on level one, the pores on level five come along with it."
**Related:** digital sculpting, texture baking, subdivision surface modeling, dynamic topology
**Plain:** Sculpting with coarse and fine layers, so you can change the big shape without losing the tiny details.
**Simple:** Moving a whole pillow without disturbing the stitching on its cover.

### decimate modifier (polygon reduction)
**Meaning:** A Blender modifier that reduces triangle count by collapsing edges, undoing subdivisions or merging flat areas. It is fine for static props and distant LODs but gives poor topology for bending characters.
**Usage:** "Decimate the scan to five percent for the far LOD, nobody will see it."
**Related:** mesh simplification, LOD, retopology, photogrammetry
**Plain:** A tool that removes triangles from a shape while trying to keep how it looks.
**Simple:** Rounding a long number: 3.14159 becomes 3.14 and is still good enough.

### shrinkwrap modifier
**Meaning:** A modifier that pulls a mesh onto another surface. It is used for retopology over a sculpt, for clothes that follow a body and for roads laid on terrain.
**Usage:** "Put a shrinkwrap with a small offset on the belt so it hugs the coat."
**Related:** retopology, Blender modifier, constraint, terrain
**Plain:** A tool that makes one shape cling tightly to the surface of another.
**Simple:** Cling film pulled over a bowl of fruit.

### solidify modifier (mesh thickness)
**Meaning:** A modifier that gives a flat surface thickness by adding a second skin and side faces. Paper-thin geometry otherwise looks fake at edges and disappears from behind.
**Usage:** "The cape vanishes from behind; solidify it by a centimetre or make the material two-sided."
**Related:** backface culling, Blender modifier, two-sided material, watertight mesh
**Plain:** A tool that makes a paper-thin surface into something with real thickness.
**Simple:** Turning a drawn door on paper into a real slab of wood.

### Smart UV Project (automatic unwrapping)
**Meaning:** Blender's automatic UV unwrap that cuts a mesh into islands by face angle. It is quick and works in scripts for props and lightmaps, but it makes many small islands and visible seams.
**Usage:** "Smart UV Project is fine for the crates, but unwrap the hero's face by hand."
**Related:** UV mapping, UV seams and UV islands, UV packing, lightmap UV channel
**Plain:** A one-click way to flatten a 3D shape so a picture can be put on it.
**Simple:** Letting a machine peel the orange: fast, but in many small pieces.

### apply transforms (freeze transforms)
**Meaning:** Baking an object's scale and rotation into its mesh so the object reads as scale 1 and rotation 0. Skipping it causes stretched bevels, wrong physics sizes and broken rigs after export.
**Usage:** "Apply the scale before rigging, the armature is at 0.01 and every animation explodes."
**Related:** pivot point, export settings, rigging, non-uniform scale
**Plain:** Resetting an object's size and rotation numbers without changing how it looks.
**Simple:** Setting the kitchen scale back to zero with the bowl already on it.

### non-uniform scale (skewed scaling)
**Meaning:** Scaling an object by different amounts along its axes. Rotated children under such a parent become sheared, and normals, colliders and physics often misbehave.
**Usage:** "The hinge skews when it opens because the wall it's parented to has non-uniform scale."
**Related:** apply transforms, transform hierarchy, surface normal, collider
**Plain:** Stretching an object more in one direction than in the others. Things attached to it may then bend strangely.
**Simple:** Drawing on a balloon and pulling it sideways: the circle becomes an egg.

### Principled BSDF (Blender PBR shader)
**Meaning:** Blender's all-purpose physically based shader node, with inputs such as base colour, roughness, metallic and emission. The glTF exporter reads it directly, while arbitrary node setups must be baked first.
**Usage:** "Plug your textures straight into the Principled BSDF, the noise nodes won't survive the GLB export."
**Related:** PBR, metalness / roughness workflow, glTF, texture baking
**Plain:** Blender's main realistic surface setting, with sliders for things like colour, shine and metal.
**Simple:** One mixing desk with all the sliders you need for how a surface looks.

### Cycles (Blender path tracer)
**Meaning:** Blender's physically based path tracing renderer. It is slow compared with a real-time renderer but accurate, and it is also the engine used to bake normals, ambient occlusion and lighting to textures.
**Usage:** "Switch to Cycles before baking, EEVEE has no texture bake."
**Related:** EEVEE, path tracing, texture baking, headless Blender
**Plain:** Blender's slow but very realistic way of drawing a picture by following rays of light.
**Simple:** An oil painting that takes a week, compared with a quick photo.

### EEVEE (Blender real-time renderer)
**Meaning:** Blender's real-time renderer, based on rasterization like a game engine. It gives quick previews and stylised renders that look closer to in-game results than path tracing does.
**Usage:** "Check the character in EEVEE, it's closer to what the engine will show."
**Related:** Cycles, rasterization, Principled BSDF, viewport
**Plain:** Blender's fast way of drawing a scene, almost instantly, similar to how games do it.
**Simple:** A quick sketch that already shows how the finished picture will feel.

### turntable render check (multi-angle render)
**Meaning:** Rendering a model from several fixed angles, often by script, and looking at the pictures to catch wrong proportions, holes and floating parts. It is how an agent or build system can "see" a model it made.
**Usage:** "Render front, side, back and three-quarter views after every change and look at them before moving on."
**Related:** asset turntable, headless Blender, silhouette readability, visual regression
**Plain:** Taking pictures of a 3D model from all sides to spot mistakes.
**Simple:** Turning in front of a mirror before leaving the house.

### armature (Blender rig object)
**Meaning:** Blender's object type that holds bones. A mesh is bound to it with an armature modifier and vertex groups, and the bones are posed in pose mode while their rest position is changed in edit mode.
**Usage:** "Parent the mesh to the armature with automatic weights, then fix the shoulders by hand."
**Related:** bone, skin weights, rigging, NLA editor
**Plain:** The skeleton object in Blender that you put inside a character to move it.
**Simple:** The wire frame inside a clay figure that lets you bend its arms.

### automatic weights (heat map weighting)
**Meaning:** Letting the software calculate how strongly each bone moves each vertex, from distance and shape. It gives a quick start for simple characters, but armpits, hips and separate parts usually need manual correction.
**Usage:** "Automatic weights failed on the overlapping coat; merge the doubles and try again."
**Related:** skin weights, armature, auto-rigging
**Plain:** The computer guesses which bone should move which part of the body.
**Simple:** A tailor's first rough fitting: mostly right, with pins still needed at the shoulders.

### rigid skinning (one bone per vertex)
**Meaning:** Attaching each part of a model fully to a single bone with no blending. It suits robots, toys and blocky characters and avoids stretched joints, but organic bodies show gaps or hard creases.
**Usage:** "Rigid skin the knight's armour plates and only smooth-weight the cloth."
**Related:** skin weights, linear blend skinning vs dual quaternion skinning, segmented character, rigging
**Plain:** Each part of the figure follows just one bone and never stretches.
**Simple:** A toy action figure whose hard plastic arms turn at the joints.

### segmented character (part-based character)
**Meaning:** A character made from separate rigid pieces for the head, body and limbs, moved by transforms instead of a deforming skin. It is easy to animate from code and reads as a deliberate toy or robot style.
**Usage:** "A segmented character is fine for our toy look, just hide the joints under the shoulder pads."
**Related:** rigid skinning, procedural animation, primitive assembly, skeletal mesh vs static mesh
**Plain:** A game figure built from separate solid parts that each move on their own.
**Simple:** A jointed wooden puppet with pins at its shoulders and knees.

### NLA editor (Nonlinear Animation, action strips)
**Meaning:** Blender's editor for layering and arranging animation actions as strips. For glTF export, each NLA track or action can become a separately named clip, which is how idle, walk and attack reach the engine in one file.
**Usage:** "Push each action down to its own NLA track or only the active clip ends up in the GLB."
**Related:** animation clip, armature, glTF, dope sheet and graph editor workflow
**Plain:** A place in Blender to arrange finished movements in rows, like clips in a video editor.
**Simple:** Laying song tapes in order to make one mix.

### Blender driver (driven property)
**Meaning:** A property whose value is calculated from other properties or a small expression, such as a wheel's rotation from the car's distance. Drivers aren't exported, so the result must be baked into keyframes.
**Usage:** "The wheels use a driver, so bake the action before exporting."
**Related:** driven key, animation baking, constraint, control rig
**Plain:** A setting that changes automatically when something else changes.
**Simple:** A bicycle wheel that turns because the pedals do.

### animation baking (bake action)
**Meaning:** Writing the final result of constraints, drivers, IK and simulation into plain keyframes on the bones, so an engine that knows none of these systems plays the same motion.
**Usage:** "Bake the IK legs to keyframes, the engine only understands bone transforms."
**Related:** IK/FK switching, Blender driver, animation clip, animation compression
**Plain:** Recording a complicated movement frame by frame, so it can be played back anywhere.
**Simple:** Filming a puppet show so it can be shown without the puppeteer.

### GLB export settings (glTF export options)
**Meaning:** The choices that decide whether a model works in the engine: apply modifiers, include only wanted objects, export animations and skins, axis conversion and texture format. A saved script or preset keeps them the same every time.
**Usage:** "Commit the export script, half our bugs are someone clicking different GLB settings."
**Related:** glTF, apply modifiers, Y-up vs Z-up, asset import
**Plain:** The options you choose when saving a 3D model for use in a game.
**Simple:** Choosing paper size and margins before printing.

### real-world scale (unit scale)
**Meaning:** Modelling to true dimensions, commonly one unit per metre, so physics, lighting, cameras and character movement behave as expected and assets from different people fit together.
**Usage:** "The door is six metres tall; agree on one unit equals one metre and re-export."
**Related:** scale reference, apply transforms, character metrics, Y-up vs Z-up
**Plain:** Building everything in its true size so that all the parts of a game fit together.
**Simple:** A doll's house only works if the chairs and the dolls are made to the same scale.

### Blender add-on (Blender extension)
**Meaning:** A Python package that adds tools, panels or import and export formats to Blender. Since version 4.2, extensions can be installed and updated from an online platform inside the program.
**Usage:** "Put the export button in a small add-on so the artists don't have to run the script."
**Related:** bpy, asset pipeline, editor plugins, Blender operator
**Plain:** A small extra that gives Blender new buttons or features.
**Simple:** Clipping a new attachment onto a vacuum cleaner.

### data-block and fake user (Blender)
**Meaning:** Blender stores meshes, materials and actions as shared data-blocks counted by their users. Blocks without users are dropped when the file is saved and reopened, unless a fake user protects them.
**Usage:** "The attack animation vanished because the action had no fake user."
**Related:** reference counting, NLA editor, bpy, asset library
**Plain:** Blender throws away items that nothing uses. A "fake user" mark tells it to keep them anyway.
**Simple:** Putting a "reserved" sign on an empty chair so nobody clears it away.

### Grease Pencil (Blender 2D drawing)
**Meaning:** Blender's tool for drawing and animating 2D strokes inside 3D space, used for storyboards, 2D animation, notes and effects.
**Usage:** "Sketch the slash arc in Grease Pencil over the attack so animation and VFX agree."
**Related:** storyboard, onion skinning, smear frames, 2D skeletal animation
**Plain:** A tool for drawing flat pictures and cartoons inside a 3D scene.
**Simple:** Drawing in the air with a sparkler, except that the line stays there.

### marking sharp edges (mark sharp)
**Meaning:** Flagging edges so shading breaks there while the rest of the surface stays smooth. The flags reach the engine as split vertex normals, which adds vertices.
**Usage:** "Mark the rim sharp and shade the rest smooth, then you don't need extra loops."
**Related:** smoothing groups, flat shading vs smooth shading, weighted normals, support loops
**Plain:** Telling the computer which edges should look hard while everything else looks smooth.
**Simple:** Ironing a sharp crease into otherwise soft trousers.

### quad remesher (automatic retopology, QuadriFlow, Instant Meshes)
**Meaning:** Software that automatically rebuilds a dense mesh as a cleaner mesh made mostly of quads with a chosen face count. It is good for props and a first pass, but loops around eyes, mouth and joints still need a person.
**Usage:** "Run the generated model through a quad remesher, then redo the face loops by hand."
**Related:** retopology, polygon face types, digital sculpting, text-to-3D model generation
**Plain:** A program that redraws a messy 3D surface as neat squares.
**Simple:** Re-tiling a cracked floor with even tiles.

### Marmoset Toolbag
**Meaning:** A real-time rendering, baking and texturing tool, popular for fast high-to-low bakes with live preview and for portfolio renders of game models.
**Usage:** "Bake it in Marmoset, you can paint the cage offset where the ray misses."
**Related:** texture baking, baking cage, Substance 3D Painter, asset turntable
**Plain:** A program artists use to transfer fine detail onto game models and to show them off nicely.
**Simple:** A photo studio with perfect lights for showing your sculpture.

### Marvelous Designer
**Meaning:** A clothing tool that simulates garments from flat sewing patterns, giving realistic folds that are later simplified or baked for games.
**Usage:** "Drape the coat in Marvelous, then retopologise it and bake the folds."
**Related:** cloth painting, retopology, texture baking, high-poly and low-poly
**Plain:** A program for making clothes for 3D characters by sewing virtual cloth.
**Simple:** Cutting and sewing a real shirt, but on a screen.

### Cascadeur
**Meaning:** An animation tool that uses physics and machine learning to help pose characters and to make jumps, falls and fights physically believable with fewer keyframes.
**Usage:** "Block the backflip in Cascadeur and let it correct the centre of mass."
**Related:** keyframe animation, blocking pass and spline pass, motion capture, auto-rigging
**Plain:** A program that helps animators make body movements that obey real weight and balance.
**Simple:** A gym coach who nudges your body so the flip actually works.

### text-to-3D model generation (AI mesh generators)
**Meaning:** Creating a 3D model from a written prompt or picture with a trained model. Results are quick for props and concepts, but often need retopology, new UVs, scale correction, baked-in light removal and a licence check.
**Usage:** "Generate three statue ideas with text-to-3D, pick one and budget an hour for cleanup."
**Related:** image-to-3D / text-to-3D, quad remesher, retopology, asset licence check
**Plain:** A computer makes a 3D object from a sentence or photo. It normally needs tidying before a game can use it.
**Simple:** A robot cook that makes the dish from its name, but leaves the kitchen in a mess.

### CC0 asset library (Kenney, Quaternius, Poly Haven)
**Meaning:** A collection of models, textures or sounds released into the public domain, so they can be used commercially and changed without credit. Staying with one source or style keeps a game from looking patched together.
**Usage:** "Use one CC0 pack for all the props, mixing five packs is why it looks like a flea market."
**Related:** asset licence check, placeholder art, asset store, kitbashing
**Plain:** Free game parts that anyone may use for anything, without paying or asking.
**Simple:** A public fruit tree: anyone can pick, and nobody sends a bill.

### asset licence check (asset license audit)
**Meaning:** Confirming that every model, sound, font and texture in a game allows the intended use, and recording source, author and conditions such as attribution or non-commercial limits before release.
**Usage:** "Keep a credits file with the source and licence of every asset, we can't trace the drum loop any more."
**Related:** CC0 asset library, open-source license, store submission, credits screen
**Plain:** Checking that you are really allowed to use every picture, sound and model in your game.
**Simple:** Checking the name tag before taking a coat from the rack.

### Blender MCP (AI agent control of Blender)
**Meaning:** A connection that lets an AI assistant read a running Blender scene and execute commands or Python in it through the Model Context Protocol. It runs code on your machine, so files should be saved and permissions kept tight.
**Usage:** "Hook the agent up through Blender MCP so it can fix the bevels while I watch the viewport."
**Related:** MCP, headless Blender, bpy, engine MCP server
**Plain:** A link that lets an AI assistant work directly inside your open Blender project.
**Simple:** Letting a helper use your keyboard while you sit beside them.

### HDRI lighting setup (environment lighting for look-dev)
**Meaning:** Lighting a model with one high dynamic range panorama to judge its materials under realistic light. Checking against several panoramas shows whether a material only works in one mood.
**Usage:** "Test the armour under the sunset and the overcast HDRI before you touch the roughness."
**Related:** HDRI, look development, asset turntable, image-based lighting
**Plain:** Lighting a 3D object with a photo of a real place to see how its surface behaves.
**Simple:** Holding a shirt to the shop window to see its true colour.

### Gaea and World Machine (terrain generators)
**Meaning:** Specialised tools that create terrain through node graphs with simulated erosion and export heightmaps and masks for game engines.
**Usage:** "Export the flow mask from Gaea too, we'll use it to place the gravel."
**Related:** heightmap terrain, hydraulic erosion, terrain splatmap, procedural content generation
**Plain:** Programs that make realistic mountains and valleys and save them for use in a game.
**Simple:** Watching a million years of rain shape a sandbox in a few seconds.
