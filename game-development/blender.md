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

### Edit Mode and Object Mode (Blender)
**Meaning:** Object Mode handles whole objects, moving, duplicating or parenting them. Edit Mode changes the geometry inside one, its vertices, edges and faces. Tab switches between them, and scaling in Object Mode leaves a scale value on the object.
**Usage:** "You scaled it in Object Mode and never applied it, that's why the bevel is lopsided."
**Related:** apply transforms, Blender selection modes, set origin
**Plain:** In the free 3D program Blender, one mode moves whole objects around and the other reshapes them.
**Simple:** Moving a clay figure on the table versus pinching its nose into a new shape.

### vertex, edge and face select (Blender selection modes)
**Meaning:** The Edit Mode settings that choose whether clicking picks points, edges or faces, switched with the 1, 2 and 3 keys above the letters. Holding Shift while switching combines modes.
**Usage:** "Go to face select with 3 before you extrude the top."
**Related:** Edit Mode, extrude, loop selection
**Plain:** You pick whether you want to grab the corners, the lines or the flat sides of a shape.
**Simple:** With a cardboard box you can touch a corner, run a finger along a fold or press on a whole side.

### grab, rotate and scale (Blender G, R, S)
**Meaning:** Blender's basic transform shortcuts: G moves, R rotates and S scales the selection. You can then press an axis key, type a value, confirm with click or Enter and cancel with right-click or Escape.
**Usage:** "Hit S, Z, 0.5 and it's half as tall."
**Related:** axis constraint, pivot point setting, transform orientation
**Plain:** Three keys in Blender for moving, turning and resizing things.
**Simple:** What you do with a photo on a phone screen: drag it, twist it or pinch it bigger.

### axis constraint (Blender X, Y, Z lock)
**Meaning:** Limiting a transform to one direction by pressing X, Y or Z after G, R or S. Pressing the same key again switches to another orientation, and Shift with an axis locks that axis out, moving on the other two.
**Usage:** "Press G then Shift Z to slide it around the floor without lifting it."
**Related:** transform orientation, snapping, grab rotate and scale
**Plain:** You tell Blender to move something only sideways, only forward or only up and down.
**Simple:** A drawer slides in and out but not up or sideways, which makes it easy to place.

### proportional editing (Blender soft selection)
**Meaning:** A mode, toggled with O, in which transforming selected elements also moves nearby ones with a strength that fades with distance. The mouse wheel sets the radius, and a connected-only option avoids dragging separate parts.
**Usage:** "Turn on proportional editing and pull one vertex up, you get a smooth hill."
**Related:** Sculpt Mode, falloff, Edit Mode
**Plain:** Moving one point gently drags its neighbors along, so the surface bends smoothly.
**Simple:** Lift a bedsheet by one pinch and the cloth around it rises too, less the farther away.

### 3D cursor (Blender)
**Meaning:** A movable marker in the viewport, placed with Shift and right-click, that decides where new objects appear and can serve as a pivot or an origin target. It is not the mouse pointer.
**Usage:** "Snap the 3D cursor to that hinge, then set the door's origin to it."
**Related:** set origin, pivot point setting, snapping
**Plain:** A small target you can place in the 3D scene to say "put new things here" or "turn around this".
**Simple:** A pin stuck in a map that marks where the next item goes.

### set origin (Blender Origin to Geometry)
**Meaning:** Object menu commands that move an object's origin, the point its position, rotation and scale refer to. Options include the geometry's center, the 3D cursor or a center of mass, and the origin becomes the pivot in engines.
**Usage:** "Set the origin to the base of the barrel so it sits on the floor in engine."
**Related:** 3D cursor, pivot, FBX export
**Plain:** Choosing the handle point of an object, which decides what it turns around and where it is placed.
**Simple:** Where you put the pin through a paper arrow decides how it spins.

### pivot point setting (Blender median, individual origins)
**Meaning:** The option that picks the center for rotating and scaling: median point, bounding box center, 3D cursor, active element or individual origins, where each object or connected selection transforms around its own center.
**Usage:** "Switch to individual origins so all the fence posts rotate in place."
**Related:** set origin, 3D cursor, transform orientation
**Plain:** It decides what point things spin or grow around when you change several at once.
**Simple:** A class told to turn around can each spin on the spot, or all walk in a circle around the teacher.

### transform orientation (Blender global, local, normal)
**Meaning:** The set of axes that moves and rotations follow: global uses the world axes, local the object's own, and normal aligns with the selected face or element.
**Usage:** "Use normal orientation and move on Z to pull the slanted face straight out."
**Related:** axis constraint, normals, pivot point setting
**Plain:** It decides what "up" and "sideways" mean: for the whole scene, for the object or for the surface you picked.
**Simple:** "Forward" on a ship means toward the bow, whichever way north happens to be.

### snapping in Blender (vertex, face, increment snap)
**Meaning:** Making transformed elements jump to targets such as vertices, edges, faces or fixed increments. It is toggled with the magnet button or Shift and Tab, and holding Ctrl temporarily inverts it.
**Usage:** "Enable vertex snap and drag the corner onto the other wall, no gaps."
**Related:** grid snapping, mesh gap, 3D cursor
**Plain:** Things you move click into place exactly on a corner, a surface or a grid line.
**Simple:** Magnetic building tiles pull together so the edges meet exactly.

### viewport shading modes (Blender solid, material preview, rendered)
**Meaning:** Ways the 3D viewport draws the scene: wireframe shows edges, solid shows plain surfaces for modeling, material preview shows materials under preset lighting and rendered uses the render engine with the scene's lights.
**Usage:** "It's only gray because you're in solid mode, switch to material preview."
**Related:** X-ray mode, Shader Editor, EEVEE
**Plain:** Different views while working, from bare outlines to something close to the final picture.
**Simple:** An architect's line drawing, white model and painted model of the same house.

### X-ray mode (Blender)
**Meaning:** A viewport toggle, Alt and Z, that makes surfaces see-through. In Edit Mode it also lets box select pick vertices, edges and faces on the far side, which normal solid view would skip.
**Usage:** "Box select only grabbed the front verts, turn on X-ray first."
**Related:** viewport shading modes, Edit Mode, Blender selection modes
**Plain:** You can look and select straight through an object.
**Simple:** A glass box lets you see and point at the back corners without turning it around.

### local view and hide (Blender isolate)
**Meaning:** Local view, on the numpad slash key, shows only the selected objects until toggled off. H hides the selection and Alt and H reveals it again, in Object Mode and Edit Mode.
**Usage:** "Go into local view on the engine block so the rest of the car is out of the way."
**Related:** Outliner, collection, Edit Mode
**Plain:** Temporarily putting everything else out of sight so you can work on one thing.
**Simple:** Clearing the desk of all but the piece you are gluing, knowing the rest is just in a drawer.

### Blender workspace (editor areas)
**Meaning:** A saved screen layout of editor areas for a task, such as Modeling, UV Editing, Shading or Animation, picked with the tabs at the top. Areas can be split, joined and switched to other editors.
**Usage:** "Click the Shading workspace tab, the node editor is already set up there."
**Related:** Shader Editor, UV Editor, Outliner
**Plain:** Ready-made arrangements of Blender's panels for different kinds of work.
**Simple:** A desk set up one way for drawing and another way for sewing.

### Outliner (Blender)
**Meaning:** The editor listing the scene's data as a tree of collections, objects and their contents. You can select, rename, nest and toggle visibility or render inclusion there.
**Usage:** "Find it in the Outliner, it's probably hidden or parented to the wrong empty."
**Related:** collection, parenting, local view
**Plain:** A list of everything in your 3D scene, where you can find and organize things.
**Simple:** The table of contents of a binder, with sections you can open and close.

### collection (Blender)
**Meaning:** A named grouping of objects in a Blender file, which can be nested, hidden, excluded from rendering or instanced as a whole. An object can belong to more than one, and grouping this way doesn't change transforms.
**Usage:** "Put all the collision meshes in their own collection so you can toggle them off."
**Related:** Outliner, parenting, instancing
**Plain:** A folder for objects in a 3D scene, so you can manage them together.
**Simple:** A labeled drawer of building bricks that you can pull out or put away in one go.

### parenting (Blender Ctrl+P)
**Meaning:** Linking child objects to a parent, made the active selection, so they inherit its movement, rotation and scale while keeping their own local transforms. The same menu also binds meshes to armatures.
**Usage:** "Select the wheels, then the car body last, and hit Ctrl P."
**Related:** armature, Outliner, join and separate
**Plain:** One object is told to follow another, while still being able to move on its own.
**Simple:** Things on a tray go where the tray goes, and you can still shift a cup on it.

### linked duplicate (Blender Alt+D)
**Meaning:** A copy made with Alt and D that is a separate object sharing the original's mesh data, so editing one edits all. Shift and D instead makes an independent mesh copy.
**Usage:** "Use Alt D for the windows, then fixing one frame fixes all twenty."
**Related:** instancing, collection, modifier
**Plain:** Copies that stay connected: change the shape of one and the others change too.
**Simple:** Several screens showing the same document: fix a typo once and every screen shows it.

### join and separate (Blender Ctrl+J, P)
**Meaning:** Ctrl and J in Object Mode merges the selected objects into the active one. P in Edit Mode splits geometry into a new object by selection, material or loose parts. Joining doesn't weld vertices together.
**Usage:** "Join the bolts into the bracket, but keep the lid separate so it can open."
**Related:** merge by distance, parenting, mesh
**Plain:** Combining several objects into one, or breaking one into pieces.
**Simple:** Putting beads on one string, or cutting the string to make two necklaces.

### fill and grid fill (Blender)
**Meaning:** F creates an edge or face from the selected elements, closing simple holes. Grid Fill, in the Face menu, fills a closed edge loop with an even grid of quads, which works best with an even number of vertices.
**Usage:** "F gives you one big n-gon on that cap, use Grid Fill for clean quads."
**Related:** n-gon, bridge edge loops, edge loop
**Plain:** Tools that cover a hole in a 3D shape, either with one flat patch or with a neat grid.
**Simple:** Patching a sock with a single scrap or darning it in a tidy crisscross.

### bridge edge loops (Blender)
**Meaning:** An Edge menu command that connects two or more selected edge loops with faces, for joining limbs to bodies or making tunnels. Matching vertex counts give the cleanest result.
**Usage:** "Delete the facing caps and bridge the two loops."
**Related:** edge loop, fill and grid fill, extrude
**Plain:** It builds a wall of faces between two rings, linking them like a tube.
**Simple:** Stretching a sleeve of fabric between two hoops.

### knife tool (Blender)
**Meaning:** An Edit Mode tool on K that cuts new edges and vertices where you click across a mesh, confirmed with Enter. It can constrain angles or cut through to the back side.
**Usage:** "Knife in the panel line, then clean up the n-gons it leaves."
**Related:** loop cut, bisect tool, n-gon
**Plain:** A tool for slicing new lines into the surface of a shape wherever you draw them.
**Simple:** Scoring lines into pie crust with the tip of a knife.

### bisect tool (Blender)
**Meaning:** An Edit Mode operation that cuts selected geometry along a straight plane you draw or enter numerically, optionally filling the cut or deleting one side.
**Usage:** "Bisect down the middle, clear one half and add a mirror modifier."
**Related:** knife tool, mirror modifier, loop cut
**Plain:** Slicing a 3D shape cleanly in one flat cut.
**Simple:** Cutting a loaf with one straight stroke, then keeping both halves or only one.

### dissolve vs delete (Blender)
**Meaning:** Deleting removes the selected elements along with the faces that depend on them, leaving a hole. Dissolving removes vertices or edges and merges the neighboring faces, so the surface stays closed.
**Usage:** "Don't delete that loop, dissolve it or you'll open the mesh."
**Related:** edge loop, mesh cleanup, n-gon
**Plain:** One removes lines and the surface around them, the other removes only the lines and keeps the surface.
**Simple:** Tearing out fence panels leaves a gap, while removing the divider between two garden beds leaves one bigger bed.

### edge slide (Blender GG)
**Meaning:** Moving selected edges or loops along the neighboring faces, started by pressing G twice, so you can reposition them without noticeably changing the surface shape.
**Usage:** "Double tap G and slide the support loop closer to the corner."
**Related:** edge loop, loop cut, support edge
**Plain:** Shifting a line across a shape while it stays stuck to the surface.
**Simple:** Rolling a rubber band a little way up a bottle: it moves but still hugs the glass.

### shrink/fatten (Blender Alt+S)
**Meaning:** An Edit Mode transform that moves selected vertices along their normals, inflating or thinning a surface. An even-thickness option keeps offsets consistent around sharp angles.
**Usage:** "Duplicate the torso faces and Alt S them out a bit for the shirt."
**Related:** normals, extrude, solidify modifier
**Plain:** Puffing a shape out or pulling it in, each part moving straight away from its surface.
**Simple:** Blowing a little more air into a balloon: every spot moves outward.

### spin tool (Blender)
**Meaning:** An Edit Mode tool that extrudes selected geometry in steps around an axis through the 3D cursor or a chosen center, producing arcs and solids of revolution such as vases, pipe bends and rings.
**Usage:** "Draw half the vase profile and spin it 360 degrees, then merge the doubled verts."
**Related:** 3D cursor, extrude, merge by distance
**Plain:** You draw an outline and the tool sweeps it around in a circle to make a round object.
**Simple:** A potter's wheel turns one hand shape into a whole bowl.

### edge ring and edge loop selection (Blender Alt+click)
**Meaning:** Alt and click on an edge selects its loop, the edges running end to end through the mesh. Ctrl and Alt and click selects the ring, the parallel edges across the neighboring faces.
**Usage:** "Alt click the waist loop and scale it in."
**Related:** edge loop, loop cut, edge slide
**Plain:** Shortcuts that select a whole line of edges, or a whole row of side-by-side ones, with one click.
**Simple:** On a ladder, one long side rail is like a loop, and the set of rungs is like a ring.

### subdivision surface modifier (Blender subsurf)
**Meaning:** A modifier that splits faces and smooths the result, giving a high-resolution surface from a light control cage. Support loops or creases keep chosen edges sharp, and viewport and render levels are set separately.
**Usage:** "Add a subsurf and two support loops so the corners don't turn into soap."
**Related:** support edge, crease, high poly
**Plain:** It turns a blocky shape into a smooth one by adding many small faces, while you keep editing the simple version.
**Simple:** Sanding a wooden block round, except you can still reshape the block underneath.

### curve modifier (Blender)
**Meaning:** A modifier that deforms a mesh along a curve object on a chosen axis, used for pipes, rails, chains or roads. The mesh needs enough subdivisions, and matching origins and applied scale avoid offsets.
**Usage:** "Array one chain link, then add a curve modifier to hang it."
**Related:** array modifier, Bezier curve, apply transforms
**Plain:** It bends an object so it follows a line you draw.
**Simple:** A strand of beads laid along a winding path takes the path's shape.

### lattice (Blender lattice modifier)
**Meaning:** A grid-like cage object that, through the Lattice modifier, deforms another object as you move the cage points. It reshapes dense meshes smoothly without editing their vertices directly.
**Usage:** "Put a lattice around the bus and squash it for the cartoon version."
**Related:** modifier, proportional editing, simple deform modifier
**Plain:** A frame around an object: push the frame and the object inside bends with it.
**Simple:** A soft toy inside a net bag changes shape when you pull the net.

### simple deform modifier (Blender bend, twist, taper)
**Meaning:** A modifier that applies twist, bend, taper or stretch to a mesh around a chosen axis, with limits and an optional control object. The mesh needs enough edge loops to curve smoothly.
**Usage:** "Subdivide the beam first or the bend modifier has nothing to bend."
**Related:** modifier, curve modifier, loop cut
**Plain:** One setting that twists, bends or narrows a whole shape.
**Simple:** Wringing a towel, bending a straw or sharpening a pencil to a point.

### displace modifier (Blender)
**Meaning:** A modifier that pushes vertices along their normals or an axis according to a texture's values, for terrain, rocks or rough surfaces. It needs dense geometry to show detail.
**Usage:** "Subdivide the plane and drive a displace modifier with noise for quick terrain."
**Related:** height map, subdivision surface modifier, displacement map
**Plain:** A gray picture tells the program how far to push each point of a surface out or in.
**Simple:** A pin art toy: how hard something presses in each spot sets how far each pin sticks out.

### triangulate modifier (Blender)
**Meaning:** A modifier that converts quads and n-gons into triangles without permanently changing the mesh. Using it before baking and export locks the same triangulation in Blender and the engine, avoiding normal map shading errors.
**Usage:** "Add a triangulate modifier before the bake so the engine doesn't split those quads differently."
**Related:** normal map, n-gon, FBX export
**Plain:** It cuts every face into triangles, the shape graphics chips work with, while your original stays editable.
**Simple:** Folding each square of paper along one chosen diagonal, so everyone folds it the same way.

### data transfer modifier (Blender)
**Meaning:** A modifier that copies data such as custom normals, UVs, vertex colors or vertex group weights from a source mesh to another, mapping by nearest point or matching topology.
**Usage:** "Transfer the body weights onto the shirt instead of painting them again."
**Related:** weight painting, vertex groups, custom normals
**Plain:** It copies surface information from one 3D object to another that sits close to it.
**Simple:** Tracing paper laid over a finished drawing picks up its markings onto a new sheet.

### skin modifier (Blender)
**Meaning:** A modifier that generates a closed mesh around a skeleton of vertices and edges, with adjustable radius at each point. It is a quick way to block out creatures, trees or base meshes for sculpting.
**Usage:** "Extrude a stick figure, add a skin modifier and you have a base mesh to sculpt."
**Related:** base mesh, subdivision surface modifier, Sculpt Mode
**Plain:** Draw a stick figure and the program wraps a body around it.
**Simple:** Wrapping clay around a wire frame, thicker at the belly and thinner at the fingers.

### wireframe modifier (Blender)
**Meaning:** A modifier that replaces a mesh's faces with solid struts along its edges, with adjustable thickness. It is used for lattices, cages and stylized displays, and differs from the wireframe viewport mode.
**Usage:** "Throw a wireframe modifier on a subdivided cylinder and you've got a metal cage."
**Related:** modifier, viewport shading modes, solidify modifier
**Plain:** It turns the lines of a shape into real bars and removes the walls between them.
**Simple:** Building a cube out of drinking straws instead of cardboard sides.

### Shade Smooth and Shade Auto Smooth (Blender)
**Meaning:** Shade Smooth blends lighting across faces without adding geometry. Shade Auto Smooth does the same but keeps edges sharp where the angle between faces exceeds a threshold, so curved parts look round and corners stay crisp.
**Usage:** "Use auto smooth, plain smooth makes the box look inflated."
**Related:** normals, hard edge, bevel
**Plain:** Settings that make a faceted shape look smooth by changing how light falls on it, while real corners can stay sharp.
**Simple:** Soft shading makes a drawn many-sided barrel read as round, while a firm line keeps the rim crisp.

### Shader Editor (Blender shader nodes)
**Meaning:** The node editor where materials are built by linking inputs, textures and math into a surface shader such as Principled BSDF. Many node effects don't export to engines and must be baked into textures.
**Usage:** "Looks great in the Shader Editor, but bake it down or the engine gets none of it."
**Related:** Principled BSDF, texture baking, Node Wrangler
**Plain:** A screen where you design how a surface looks by connecting boxes with wires.
**Simple:** Plugging guitar effect pedals into each other, each changing the signal before passing it on.

### ColorRamp node (Blender)
**Meaning:** A node, labeled Color Ramp, that maps a value from 0 to 1 onto a gradient you define with color stops. It tints grayscale textures or tightens stops to raise contrast and make masks.
**Usage:** "Feed the noise into a Color Ramp and squeeze the stops to get sharp rust patches."
**Related:** Noise Texture, Shader Editor, mask
**Plain:** It swaps shades of gray for colors you choose, or turns soft shades into crisp black and white.
**Simple:** A map legend that colors low ground green and high ground brown according to height.

### Noise Texture and Voronoi Texture (Blender)
**Meaning:** Procedural texture nodes. Noise gives soft, random variation good for dirt and grain, while Voronoi builds cell patterns from scattered points, good for stones, scales or cracks. Both are generated, so they need no image file.
**Usage:** "Mix a Voronoi for the cobbles with noise to break up the color."
**Related:** procedural texture, ColorRamp node, Mapping node
**Plain:** Built-in pattern makers: one makes cloudy blotches, the other makes patches like cracked mud.
**Simple:** Sponge painting gives speckled clouds, while a giraffe's coat looks like fitted cells.

### Mapping and Texture Coordinate nodes (Blender)
**Meaning:** Texture Coordinate supplies positions to look up a texture, such as UV, generated or object space. Mapping then offsets, rotates and scales them, so you can move or tile a pattern without touching the mesh.
**Usage:** "Plug object coordinates into Mapping and scale it until the bricks look right."
**Related:** UV mapping, Shader Editor, tiling texture
**Plain:** They decide where a picture sits on a surface, how big it is and which way it turns.
**Simple:** Positioning a projector: choose what it aims at, then shift, turn and zoom the image.

### Bump node and Normal Map node (Blender)
**Meaning:** Bump turns a grayscale height value into tilted surface normals. Normal Map reads a colored normal map, which should be set to Non-Color data. Both change only shading and feed the shader's normal input.
**Usage:** "Your normal map looks wrong because the image is set to sRGB, switch it to Non-Color."
**Related:** normal map, bump map, Principled BSDF
**Plain:** Two tools that make a flat surface look dented or rough by changing how light hits it.
**Simple:** Makeup shading can suggest cheekbones without changing the shape of the face.

### Node Wrangler (Blender add-on)
**Meaning:** An add-on shipped with Blender, enabled in preferences, that adds shortcuts for node editing, such as Ctrl and T to add mapping and coordinate nodes and a quick preview of any node's output.
**Usage:** "Enable Node Wrangler, then Ctrl Shift T sets up the whole texture set for you."
**Related:** Shader Editor, Mapping node, texture set
**Plain:** An optional extra that saves many clicks when wiring up materials.
**Simple:** A power screwdriver for a job you could do by hand, only much faster.

### UV Editor (Blender)
**Meaning:** The editor that shows a mesh's UV islands over an image, where you move, scale, straighten, stitch and pack them. It works alongside selection in Edit Mode.
**Usage:** "Open the UV Editor and pack the islands, there's half a texture of empty space."
**Related:** UV island, mark seam, UV packing
**Plain:** A window showing the surface of your object laid flat, so you can arrange where the picture goes.
**Simple:** Laying sewing pattern pieces on a length of fabric to fit them without waste.

### mark seam (Blender)
**Meaning:** Tagging selected edges, through the Edge menu or the UV menu, as places where unwrapping should cut the surface. Seams only guide the UVs and don't split the mesh itself.
**Usage:** "Mark a seam down the inside of the leg where nobody looks, then unwrap."
**Related:** UV unwrapping, UV island, UV Editor
**Plain:** Drawing where the surface may be cut open so it can be flattened.
**Simple:** Deciding where to snip a cardboard box so it lies flat on the floor.

### UV checker grid (checker texture)
**Meaning:** A test image of regular squares, often with colors and labels, applied to a model to check its UVs. Squares should look square and similar in size, so stretching, mirroring and uneven texel density show at once.
**Usage:** "Put the checker on before you paint, the squares on the shoulder are huge."
**Related:** texture stretching, texel density, UV unwrapping
**Plain:** A checkered pattern wrapped on an object to see whether pictures will sit on it without distortion.
**Simple:** Graph paper printed on a balloon shows exactly where the rubber has been pulled.

### texture stretching (UV distortion)
**Meaning:** Texture detail appearing pulled, squashed or skewed because the shape of a face in UV space doesn't match its shape in 3D. Better seams, relaxing the UVs or re-unwrapping reduce it.
**Usage:** "The wood grain smears down that side, the UVs are squashed."
**Related:** UV checker grid, mark seam, unwrapping methods
**Plain:** The picture on an object looks smeared because it was flattened badly.
**Simple:** A logo on a T-shirt distorts when you tug one corner of the cloth.

### live unwrap and pin (Blender UV)
**Meaning:** Pinning, with P in the UV Editor, fixes chosen UV points in place. With Live Unwrap on, moving pins or changing seams recalculates the other UVs around them immediately.
**Usage:** "Pin the two top corners straight and let live unwrap relax the rest."
**Related:** UV Editor, mark seam, texture stretching
**Plain:** You nail down a few points of the flat layout and the rest adjusts around them as you work.
**Simple:** Tack two corners of a cloth to a board, drag one and the fabric settles by itself.

### Texture Paint mode (Blender)
**Meaning:** A mode for painting onto a model's textures directly in the 3D view or image editor, using brushes, stencils and masks. The mesh needs usable UVs and an image to receive the paint.
**Usage:** "Switch to Texture Paint and dab some wear on the edges."
**Related:** UV Editor, texture set, image not saved warning
**Plain:** Painting color straight onto a 3D object with a brush.
**Simple:** Decorating a plaster figure with paint, except the paint is stored on a flat sheet behind the scenes.

### baking in Blender (Cycles bake, selected to active)
**Meaning:** Using the Cycles renderer to save normals, ambient occlusion, color or lighting into an image. The target image node must be selected, and Selected to Active transfers detail from a high-poly object onto a low-poly one.
**Usage:** "Select the high poly, then the low poly, tick selected to active and bake normals."
**Related:** texture baking, normal map, high poly
**Plain:** Calculating surface detail or lighting once and storing it in a picture for reuse.
**Simple:** Making a crayon rubbing of a carved stone captures its detail on a flat sheet.

### image not saved warning (Blender unsaved texture)
**Meaning:** Painted or baked images live in memory until saved: saving the .blend file alone may not keep them unless they are packed. An asterisk in the image menu marks unsaved changes, and Blender offers to save them when you quit.
**Usage:** "Hit save on the image itself, saving the scene file didn't store that bake and a crash would lose it."
**Related:** Texture Paint mode, baking in Blender, packed file
**Plain:** The picture you painted is a separate thing from the project file and has to be saved too.
**Simple:** Saving your letter doesn't save the photo you were still editing in another window.

### Sculpt Mode (Blender)
**Meaning:** A mode for shaping meshes with brushes that push, pull, smooth and crease the surface. Detail needs enough geometry, provided by remeshing, dynamic topology or a multiresolution modifier, and results usually get retopologized for games.
**Usage:** "Block it out, voxel remesh and then go into Sculpt Mode for the face."
**Related:** remeshing, retopology, multiresolution modifier
**Plain:** Shaping a 3D object with brush strokes, much like working with clay.
**Simple:** Thumbing a lump of clay into a head, adding here and smoothing there.

### Clay Strips, Crease and Grab brush (Blender sculpting)
**Meaning:** Three common sculpt brushes: Clay Strips builds up volume in flat bands, Crease cuts sharp grooves or ridges and Grab drags an area to change large shapes and proportions.
**Usage:** "Fix the proportions with Grab before you touch Clay Strips."
**Related:** Sculpt Mode, remeshing, proportional editing
**Plain:** Tools for adding material, carving lines and pulling big parts around when sculpting on a computer.
**Simple:** With real clay you slap on strips, score a line with a tool and tug the nose longer.

### mask and face sets (Blender sculpting)
**Meaning:** Two ways to control which parts of a mesh a sculpt brush affects. A mask protects the painted vertices from changes, while face sets split the surface into colored groups that you can hide, isolate or mask one at a time.
**Usage:** "Mask the head before you pull the shoulders out, or the chin will move with them."
**Related:** sculpt mode, brush, remesh, vertex group (Blender)
**Plain:** While shaping a 3D model like clay, these let you lock some areas or work on one region only, so you don't ruin parts that are already finished.
**Simple:** Painters put tape over the window frame before painting the wall. The taped part stays untouched however wildly you brush.

### physics simulations in Blender (rigid body, cloth, fluid simulation)
**Meaning:** Blender's built-in solvers that calculate how objects fall and collide, how fabric drapes and how liquid or smoke flows. The result is usually baked into a cache or keyframes, because game engines can't run these Blender setups directly.
**Usage:** "Bake the rigid body sim to keyframes before you export the crumbling wall."
**Related:** baking, Mantaflow (Blender fluid and smoke), rigid body, cloth simulation
**Plain:** Blender can work out falling, flapping and splashing for you, so you don't animate every piece by hand. The movement is saved first and then used in the game.
**Simple:** You drop a tablecloth over a chair and film how it lands. The game later replays the film and doesn't drop the cloth again.

### Mantaflow (Blender fluid and smoke)
**Meaning:** The fluid simulation framework built into Blender for smoke, fire and liquids. It works inside a domain box with flow and effector objects, and games usually receive the result as rendered flipbook textures or baked meshes.
**Usage:** "I simulated the campfire in Mantaflow and rendered it out as a flipbook for the particle system."
**Related:** flipbook, domain, volumetrics, physics simulations in Blender
**Plain:** Mantaflow is the part of Blender that imitates smoke, flames and water. Developers usually turn its output into short picture sequences for their games.
**Simple:** It is like filming a real candle inside a glass box, then showing that little film in the game wherever a flame is needed.

### hair curves (Blender hair system)
**Meaning:** Blender's newer hair system, where strands are real curve objects attached to a surface mesh and shaped with sculpt brushes and Geometry Nodes. For games they are typically converted into hair cards or baked into textures.
**Usage:** "Groom it with hair curves first, then bake the strands onto cards for the in-game model."
**Related:** hair cards, Geometry Nodes, particle system in Blender, grooming
**Plain:** A way to make hair in Blender from many thin lines you can comb and style. Games usually need a simpler version so they run fast.
**Simple:** A stylist arranges every strand of a wig, then takes photos of the locks and glues those flat pictures onto the game character.

### particle system in Blender (emitter, hair)
**Meaning:** Blender's older system that creates many points or strands from a mesh, either as flying particles (emitter) or as static hair used to scatter objects such as grass. Newer setups often use Geometry Nodes, and engines don't import these particles directly.
**Usage:** "That grass comes from an old particle system, so make the instances real before exporting."
**Related:** instance on points, hair curves, Geometry Nodes, scattering
**Plain:** A Blender tool that spreads lots of small things over a surface or throws them into the air, like sparks, pebbles or blades of grass.
**Simple:** A salt shaker over a plate: one object releases hundreds of grains, and you choose how many and where they land.

### Pose Mode (Blender)
**Meaning:** The Blender mode for moving, rotating and scaling the bones of a selected armature without changing its structure. Animators set character poses and keyframes here, while Edit Mode is used to build the skeleton itself.
**Usage:** "You're in Edit Mode, so you're moving the skeleton. Switch to Pose Mode to animate."
**Related:** armature, rest pose, keyframe, Edit Mode
**Plain:** The setting in Blender where you bend a character's arms and legs into position, much like posing a figure.
**Simple:** A wooden artist's mannequin: you twist its joints into a running pose, but you don't saw the limbs longer.

### vertex group (Blender)
**Meaning:** A named set of vertices on a mesh, each with a weight from 0 to 1. Armatures use groups named after bones to deform a character, and modifiers or particle systems use them to limit where they act.
**Usage:** "The elbow stretches weirdly because a few vertices are still in the hand's vertex group."
**Related:** weight painting, skinning, armature, modifier
**Plain:** A labeled selection of points on a 3D model, with a strength for each point. It tells Blender which part of the surface should follow which bone.
**Simple:** A seating chart for a choir: each singer belongs to a voice group, and some follow that section's conductor fully, others only half.

### bone constraint (Blender IK constraint)
**Meaning:** A rule on a bone in Pose Mode that makes it follow, copy or stay within limits of a target, such as inverse kinematics that bends a leg to reach a foot control. Engines usually need the resulting motion baked to keyframes.
**Usage:** "Add an IK constraint on the shin and you only have to move the foot target."
**Related:** inverse kinematics, pole target, Pose Mode (Blender), rig
**Plain:** An automatic rule for a character's skeleton. You move one handle, and the connected joints adjust themselves to fit.
**Simple:** Pull a puppet's hand with a string and the elbow bends on its own, without you touching it.

### action (Blender action slot)
**Meaning:** The data block in Blender that stores keyframes, such as a character's walk cycle. In newer versions an action has slots, so several objects can keep their own separate channels inside the same action.
**Usage:** "Name each action properly, because those names show up as clip names in the engine."
**Related:** Action Editor, keyframe, F-curve, NLA editor
**Plain:** A saved piece of animation, like one walk or one jump, that you can reuse and switch between.
**Simple:** A music box cylinder: each one holds a single tune, and you swap cylinders to make the same box play something else.

### Action Editor and push down (Blender)
**Meaning:** The Action Editor is where you create, rename and switch animation clips in Blender. Push Down places the current action on a track in the NLA editor, which keeps it saved with the object and lets exporters include it as a separate clip.
**Usage:** "Push down every action before you export, or only the active one may reach the engine."
**Related:** action (Blender action slot), NLA editor, fake user, FBX
**Plain:** The place in Blender where you manage a character's different animations, and a button that files the finished one away so it isn't lost.
**Simple:** You finish a drawing, put it into the folder and start on a clean sheet. The folder goes along when you send your work.

### timeline and keyframe insert (Blender I key)
**Meaning:** The timeline shows the frames of an animation and lets you scrub and play them. Pressing I stores the current location, rotation or other values as a keyframe on that frame, and Blender fills in the frames between.
**Usage:** "Go to frame 20, move the door open and hit I, that's your whole animation."
**Related:** keyframe, auto keying, interpolation, Dope Sheet
**Plain:** You tell Blender where something should be at certain moments, and it creates the movement in between by itself.
**Simple:** A flipbook where you draw only the first and last page, and a helper draws all the pages in the middle.

### interpolation mode (Blender Bezier, linear, constant)
**Meaning:** The setting that decides how a value changes from one keyframe to the next. Bezier eases smoothly with adjustable handles, linear changes at a steady rate and constant holds the value until the next key.
**Usage:** "Set the gear to linear, otherwise it speeds up and slows down on every loop."
**Related:** keyframe, F-curve, easing, Graph Editor
**Plain:** It controls the style of the movement between two poses: gentle start and stop, even speed, or a sudden jump.
**Simple:** A lift glides to a stop, a conveyor belt runs evenly and a light switch just flips. Each is a different way to get from one state to another.

### cycles modifier (Blender looping F-curve)
**Meaning:** An F-curve modifier in the Graph Editor that repeats the keyed range before and after its keyframes, optionally adding an offset each time. It is used for walk cycles, spinning wheels and other loops without copying keys.
**Usage:** "Put a Cycles modifier on the curve and the fan spins for the whole scene."
**Related:** F-curve, loop, Graph Editor, walk cycle
**Plain:** A switch that makes a short movement repeat forever, so you only animate it once.
**Simple:** Wallpaper with a repeating pattern: you design one tile and it continues as far as the wall goes.

### bone roll (Blender)
**Meaning:** The rotation of a bone around its own long axis, which sets the direction of its local X and Z axes. Inconsistent roll makes mirrored poses, constraints and retargeted animations twist the wrong way.
**Usage:** "Recalculate the bone roll, the left knee bends sideways compared to the right one."
**Related:** armature, local axes, retargeting, Edit Mode
**Plain:** It decides which way a bone in a character's skeleton is facing. If two matching bones face differently, the same bend looks wrong on one side.
**Simple:** Two door hinges screwed on at different angles: push both doors the same way and one of them swings crooked.

### rest pose vs pose position (Blender)
**Meaning:** Rest position shows the armature as it was built in Edit Mode, the shape the mesh was bound to. Pose position shows the bones with their current posing and animation applied, and the armature settings switch between the two.
**Usage:** "The model looks frozen because the armature is still set to rest position."
**Related:** armature, Pose Mode (Blender), bind pose, skinning
**Plain:** One view shows the character standing in its neutral starting shape, the other shows it as currently posed or animated.
**Simple:** An office chair has its factory setting and the way you've adjusted it today. You can look at either one.

### apply pose as rest pose (Blender)
**Meaning:** A Pose Mode command that turns the current pose into the armature's new rest pose. The skinned mesh has to be updated to match, and existing animations made for the old rest pose will look different.
**Usage:** "I changed the A-pose to a T-pose and applied it as rest pose before redoing the animations."
**Related:** rest pose, T-pose, armature modifier, retargeting
**Plain:** You declare the character's current position to be its normal one from now on.
**Simple:** You reset a kitchen scale with the bowl on it. From then on, that state counts as zero and old readings no longer compare.

### FBX export from Blender (scale 100, leaf bones)
**Meaning:** Saving Blender models and animations as FBX for an engine. Common problems are objects arriving with a scale of 100 because of unit conversion, and extra end bones from the Add Leaf Bones option, both fixed in the export settings.
**Usage:** "Apply the transforms, turn off leaf bones and export the FBX again."
**Related:** FBX, apply transforms, Blender axis conversion, asset import settings
**Plain:** FBX is a file format for handing 3D models to game software. The wrong settings can make a model the wrong size or add useless bones to its skeleton.
**Simple:** A recipe written in cups and read in liters: every ingredient is there, but the amounts come out wildly off until you agree on units.

### Blender axis conversion (rotated -90 on import)
**Meaning:** Blender treats Z as up, while some engines such as Unity treat Y as up. Exporters convert between them, and a mismatch shows up as a model lying on its side or carrying a -90 degree rotation on the X axis.
**Usage:** "The tree imports rotated -90 on X, so check the forward and up settings in the export."
**Related:** coordinate system, up axis, FBX, apply transforms
**Plain:** Programs disagree on which direction counts as up. Without a correction, a model can arrive in the game tipped over.
**Simple:** A sheet of paper handed over sideways: the drawing is fine, but someone has to turn it before it reads correctly.

### asset browser (Blender)
**Meaning:** A Blender editor that shows objects, materials, node groups and poses marked as assets, from the current file or from library folders. You drag them into a scene and choose whether they are linked or appended.
**Usage:** "Mark the crate as an asset so you can drag it into every level file from the asset browser."
**Related:** append and link (Blender), asset library, pose library, material
**Plain:** A visual catalog inside Blender of things you've saved for reuse. You pick one and drop it into your scene.
**Simple:** A box of stickers sorted by theme: you look through the pictures and stick the one you want onto the page.

### append and link (Blender)
**Meaning:** Two ways to bring data from another blend file. Append copies it into your file so you can edit it freely, while link only references the original, so changes made in the source file show up wherever it is linked.
**Usage:** "Link the character instead of appending it, then rig fixes reach every scene."
**Related:** library override (Blender), asset browser (Blender), blend file, instance
**Plain:** You can either take your own copy of something from another file, or keep a connection to the original that updates along with it.
**Simple:** Printing a timetable gives you a copy that goes out of date. Bookmarking the online one always shows the current version.

### library override (Blender)
**Meaning:** A local layer of changes on top of linked data, for example posing and animating a linked character rig. The source stays connected, so updates to the original file still arrive while your own edits are kept.
**Usage:** "Make a library override on the linked rig, otherwise you can't pose it."
**Related:** append and link (Blender), linked data, rig, blend file
**Plain:** It lets you adjust certain things on a borrowed object without cutting its connection to the original.
**Simple:** A transparent sheet over a printed map: you draw your route on it, and the map underneath can still be swapped for a newer one.

### purge orphan data (Blender unused data)
**Meaning:** Removing data blocks that nothing uses anymore, such as meshes, materials and images left behind after deleting objects. It is found under File, Clean Up, and shrinks the file, but data you want to keep needs a fake user.
**Usage:** "The blend file is huge, purge the unused data before you commit it."
**Related:** fake user, data block, Outliner, blend file
**Plain:** Cleaning out leftovers that are still stored in your project file even though nothing in the scene uses them.
**Simple:** Emptying a drawer of cables that belong to devices you threw away long ago.

### Blender preferences GPU rendering (CUDA, OptiX, HIP, Metal)
**Meaning:** The system setting where you pick which graphics card interface Cycles may use: CUDA or OptiX for NVIDIA, HIP for AMD, oneAPI for Intel and Metal on Apple. The scene's render device must also be set to GPU.
**Usage:** "Enable OptiX in the preferences, your renders are still running on the CPU."
**Related:** Cycles, GPU, ray tracing, render engine
**Plain:** A setting that lets Blender use your graphics card to create images, which is usually much faster than using only the main processor.
**Simple:** You own a dishwasher but still wash by hand until you plug it in and tell the household to use it.

### Cycles samples and denoise (Blender noise)
**Meaning:** Samples are the number of light paths Cycles traces per pixel, where more means less grain and longer renders. The denoiser cleans up the remaining noise afterwards, so you can often use far fewer samples.
**Usage:** "Drop the samples and turn on denoising, the preview doesn't need to be perfect."
**Related:** Cycles, path tracing, render time, denoising
**Plain:** Rendering with more tries per dot gives a cleaner picture but takes longer. A cleanup filter can remove much of the leftover speckle.
**Simple:** Asking ten people for directions is less reliable than asking a thousand, but quicker. A sensible friend can then smooth out the odd answers.

### Blender compositor
**Meaning:** A node editor that processes the rendered image after rendering, for example combining passes, adding glow, adjusting colors or masking in a background. It helps with promotional art, sprites and textures without rendering the scene again.
**Usage:** "Add the bloom in the compositor so we don't have to re-render the key art."
**Related:** render passes, nodes, color grading, Cycles
**Plain:** A finishing table inside Blender where you touch up the picture after it has been made.
**Simple:** A photo editor at the end of the line: the shot is already taken, and now brightness, color and background get adjusted.

### render passes in Blender (view layers)
**Meaning:** Separate images that split a render into parts such as depth, normals, shadows or object masks. View layers choose which objects and passes are rendered, so they can be recombined or turned into game textures and sprites.
**Usage:** "Render the shadow on its own view layer so the sprite and shadow stay separate."
**Related:** Blender compositor, normal map, depth buffer, alpha mask
**Plain:** Instead of one finished picture, Blender can also save its ingredients one by one, like only the shadows or only the distances.
**Simple:** A layered cake served in separate slabs: you can change the icing without baking the sponge again.

### Blender camera setup (focal length, view through camera)
**Meaning:** Placing and configuring the camera that decides what gets rendered. Focal length sets how wide or narrow the view is, orthographic mode removes perspective, and the numpad 0 key shows the view through the active camera.
**Usage:** "Use an orthographic camera for the item icons so they all match."
**Related:** focal length, orthographic projection, field of view, render
**Plain:** Setting up the virtual camera: where it stands, how much it sees and whether faraway things look smaller.
**Simple:** Framing a holiday photo: you step around, zoom in or out and check the screen before pressing the button.

### World settings (Blender environment)
**Meaning:** The settings for everything surrounding the scene, such as a plain background color, a sky texture or an HDRI image. The world also acts as a light source, which affects reflections and baked results.
**Usage:** "The model looks flat because the world is a dull gray, plug in an HDRI."
**Related:** HDRI, skybox, environment texture, lighting
**Plain:** The settings for the background and surrounding light of a 3D scene, like choosing the sky and weather.
**Simple:** The same red apple looks different on a sunny beach and in a dim cellar, because the surroundings light it.

### area, sun, point and spot light (Blender)
**Meaning:** Blender's four light types. Point shines in all directions, sun sends parallel rays across the whole scene, spot throws a cone and area emits from a flat shape, giving softer shadows as it gets larger.
**Usage:** "Swap the point light for a bigger area light to soften that face shadow."
**Related:** light source, shadow, three-point lighting, World settings (Blender environment)
**Plain:** Four kinds of virtual lamps: a bare bulb, daylight, a flashlight and a glowing panel.
**Simple:** A photo studio has different lamps for different looks, and a big soft panel flatters a face more than a tiny bright bulb.

### donut tutorial (Blender beginner tutorial)
**Meaning:** A widely known free video series that teaches Blender by modeling, texturing, lighting and rendering a donut. Many people use it as their first project, so it has become shorthand for being new to 3D.
**Usage:** "I've only done the donut tutorial, so don't expect me to rig the dragon."
**Related:** Blender, modeling, rendering, tutorial
**Plain:** A popular first lesson where beginners learn 3D design by making a doughnut on a plate.
**Simple:** Like scrambled eggs in a cooking class: small and simple, but you touch most of the basic skills once.

### auto save and recover (Blender .blend1)
**Meaning:** Blender saves temporary copies at set intervals and keeps the previous version of a file as .blend1 when you save. After a crash, the Recover menu opens the last session or an auto save.
**Usage:** "Blender crashed, but File, Recover, Auto Save got back all but the last two minutes."
**Related:** blend file, backup, crash, version control
**Plain:** Safety copies that Blender makes for you, so a crash or a bad save doesn't wipe out hours of work.
**Simple:** A notebook with carbon paper: if the top page gets ruined, the sheet underneath still holds nearly everything.

### Text Editor and Scripting workspace (Blender)
**Meaning:** The Scripting workspace arranges a text editor, Python console and info log so you can write and run scripts inside Blender. Developers use it to automate exports, renaming and other repetitive asset tasks with the bpy module.
**Usage:** "Write a few lines in the Scripting workspace to rename all two hundred meshes."
**Related:** Python, bpy, add-on, Python console
**Plain:** A place inside Blender where you can write small programs that do boring, repeated jobs for you.
**Simple:** Rather than stamping five hundred envelopes by hand, you build a little machine on your desk that stamps them all.

### simulation zone and repeat zone (Blender Geometry Nodes)
**Meaning:** Two node zones that feed their output back in. A simulation zone carries state from one frame to the next, for effects like falling particles, while a repeat zone runs its nodes a set number of times within one evaluation.
**Usage:** "Use a repeat zone to grow the branches and a simulation zone for the leaves that fall."
**Related:** Geometry Nodes, attribute and field, baking, physics simulation
**Plain:** One lets something develop over time, remembering where it was a moment ago. The other repeats a step several times in one go.
**Simple:** A snow pile grows flake by flake each minute. Folding a towel three times happens all at once, one fold after another.

### instance on points (Blender Geometry Nodes)
**Meaning:** A node that places a copy of chosen geometry on every point of another, with control over rotation and scale. The copies are instances that share one mesh, so scattering thousands of rocks or trees stays cheap.
**Usage:** "Distribute points on the terrain and use Instance on Points for the pebbles."
**Related:** instancing, Geometry Nodes, distribute points on faces, realize instances
**Plain:** A building block that puts the same object in many places at once, each turned or sized a bit differently if you like.
**Simple:** One rubber stamp used all over a page: you carve the shape once and press it wherever there's a dot.

### attribute and field (Blender Geometry Nodes)
**Meaning:** An attribute is data stored per element, such as position, normal or a custom value on each point. A field is a calculation that is evaluated for every element, so each one can get a different result from the same nodes.
**Usage:** "Store the height as an attribute and let a field shrink the grass near the top."
**Related:** Geometry Nodes, vertex group (Blender), position, random value
**Plain:** Each point of a model can carry its own information, and a rule can work out a separate answer for each point.
**Simple:** A class gets one instruction, write your age times two, and every pupil ends up with their own number.

### MPFB and MakeHuman (human generator)
**Meaning:** MakeHuman is a free program for creating human characters from sliders, and MPFB brings that functionality into Blender as an add-on. Developers use them for base meshes with rigs that they then dress, edit and optimize.
**Usage:** "Start the villagers from an MPFB base so we don't model every body from scratch."
**Related:** base mesh, rig, topology, character creator
**Plain:** Free tools that create a 3D person when you set things like height and build, giving you a starting point for a game character.
**Simple:** A tailor's adjustable dress form: you set the measurements first, then do the individual work on top.

### BlenderKit
**Meaning:** An online asset library with a Blender add-on for searching and dropping models, materials, brushes and environments straight into a scene. It offers free and paid assets, each with license terms to check before shipping a game.
**Usage:** "I grabbed a rock material from BlenderKit as a placeholder."
**Related:** asset browser (Blender), add-on, asset store, license
**Plain:** A catalog of ready-made 3D things that you can search from inside Blender and use in your own scene.
**Simple:** Borrowing furniture to stage a room instead of building each chair, while checking what the lender allows you to do with it.
