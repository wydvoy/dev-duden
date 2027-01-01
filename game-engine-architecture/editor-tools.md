### editor architecture (editor layer)
**Meaning:** The tooling layer built on the engine that reuses engine systems to author, view and manipulate content, often with its own game-like loop.
**Usage:** "The editor layer boots the same engine headless-with-UI and adds authoring tools."
**Related:** immediate mode GUI, scene viewport, editor viewport, simulation modes
**Plain:** The editor is a tool layer built on top of the game engine. It reuses the engine's systems to create, view and change game content, often running its own update loop.
**Simple:** A movie set uses the real cameras and lights, plus extra stands and tape marks only the crew needs.

### immediate mode GUI (IMGUI)
**Meaning:** A UI paradigm where panels are redrawn every frame from state, simple and flexible for tool UIs like editors and debug overlays.
**Usage:** "Build the debug panel with immediate mode GUI: no widget lifetime bookkeeping."
**Related:** retained mode UI, property grid, debug visualizers, editor architecture
**Plain:** With immediate mode GUI, the interface is redrawn from scratch every frame using current data. It is simple and flexible, so it suits tool panels and debugging screens.
**Simple:** A whiteboard you wipe and rewrite every second, always showing the latest numbers.

### retained mode UI
**Meaning:** A UI paradigm with persistent widget objects and event-driven updates, used for polished editor chrome and end-user menus.
**Usage:** "The main menu uses retained mode UI; tool panels stay immediate mode."
**Related:** immediate mode GUI, property grid, panel layout, editor architecture
**Plain:** With retained mode UI, buttons and panels exist as lasting objects that update only when events happen. It suits polished menus and editor frames.
**Simple:** A store window display stays set up all day. Staff change one sign only when a price changes.

### property grid (inspector)
**Meaning:** The panel listing an object's properties with type-appropriate editors, driven by reflection or declared metadata.
**Usage:** "The property grid edits every reflected field on the selected entity."
**Related:** reflection-based serialization, property binding, custom attribute, editor architecture
**Plain:** An inspector panel lists the settings of the selected object, each with a fitting control like a checkbox or number box. The list is built automatically from information about the object's fields.
**Simple:** Tap a photo and a side panel shows its brightness slider, date field and favorite toggle.

### custom attribute (property metadata)
**Meaning:** Decorators or annotations on fields declaring editor behavior (ranges, sliders, categories) consumed by the property grid.
**Usage:** "Tag the field with a range attribute and the inspector draws a slider."
**Related:** property grid, reflection-based serialization, property binding, editor extensibility
**Plain:** Labels attached to fields in code tell the editor how to show them, such as a slider with a range or a grouping. The inspector panel reads these labels.
**Simple:** Writing '1 to 10' on a form box makes the app show a slider stopping at those numbers.

### property binding (live editing)
**Meaning:** Connecting editor controls to live objects so edits apply immediately and changes reflect back into the UI.
**Usage:** "Property binding updates the viewport the moment we drag the slider."
**Related:** property grid, simulation modes, dirty flag, hot reload
**Plain:** Editor controls are linked directly to live game objects. Changing a control updates the object right away, and changes to the object show back in the control.
**Simple:** Drag a volume slider and the music gets louder instantly; press the volume key and the slider moves too.

### undo/redo stack (command pattern)
**Meaning:** Recording editing actions as invertible commands so users can step backward and forward through their session.
**Usage:** "Every editor action pushes an undo command onto the stack."
**Related:** transactional editing, command pattern, editor architecture, deferred commands
**Plain:** Each editing action is saved as a command that knows how to reverse itself. The user can step back and forward through their recent actions.
**Simple:** You paint a wall blue, then add a door. Undo removes the door; redo puts it back.

### transactional editing
**Meaning:** Grouping related changes into one atomic undo unit so multi-property edits undo together.
**Usage:** "Transactional editing makes the duplicate-plus-rename a single undo step."
**Related:** undo/redo stack, property binding, editor architecture
**Plain:** Several related changes are bundled into one unit, so a single undo reverses all of them together.
**Simple:** You copy a file and rename it in one move. One Undo removes the copy and its new name together.

### asset browser
**Meaning:** The tool for navigating, previewing and placing content assets, backed by the asset database with filters and thumbnails.
**Usage:** "Drag the texture from the asset browser onto the material slot."
**Related:** asset database, asset thumbnails, content drawer, GUID
**Plain:** An asset browser is the editor tool for finding, previewing and placing game content like images, models and sounds. It reads from the project's content list and offers filters and pictures.
**Simple:** A photo gallery app with folders and a search bar, where you drag a picture straight into your document.

### asset thumbnails (preview rendering)
**Meaning:** Small rendered previews generated for assets so browsers show visuals instead of bare filenames.
**Usage:** "Asset thumbnails render offline during import and cache alongside the asset."
**Related:** asset browser, derived data, asset import, content drawer
**Plain:** Small preview pictures are created for each piece of content so the browser shows images instead of bare file names.
**Simple:** In a music app, each album shows its cover picture instead of just a file name.

### content drawer (picker)
**Meaning:** A popup for choosing assets (meshes, materials, sounds) from the database with search and favorites.
**Usage:** "Open the content drawer to pick a replacement material."
**Related:** asset browser, asset database, property grid, drag-and-drop editing
**Plain:** A content drawer is a pop-up window for picking a piece of content, such as a model, material or sound, with search and favorites.
**Simple:** Choosing a sticker in a chat app: a little tray pops up with a search box and starred favorites.

### gizmo
**Meaning:** An on-screen visual handle for manipulating selected objects directly in the viewport: move, rotate, scale widgets.
**Usage:** "The gizmo snaps to the grid while you drag the selected prop."
**Related:** manipulator, snapping, selection model, editor viewport
**Plain:** A gizmo is an on-screen handle you grab to move, rotate or resize the selected object directly in the editor's 3D view.
**Simple:** In a slideshow app, you drag the little corner dots to stretch a picture or the round arrow to spin it.

### manipulator (transform gizmo)
**Meaning:** The interaction logic behind gizmos, translating mouse input into transform deltas with constraints and feedback.
**Usage:** "The manipulator constrains rotation to the selected axis while dragging."
**Related:** gizmo, snapping, selection model, property binding
**Plain:** A manipulator is the logic behind a gizmo. It turns mouse movement into position, rotation or size changes, respecting limits like a locked direction.
**Simple:** You drag a picture sideways while holding Shift, and it slides only left and right, never up.

### snapping (grid snap)
**Meaning:** Constraining manipulated objects to discrete positions, rotations or scales for aligned, tidy placement.
**Usage:** "Hold the snap key and the manipulator locks to 0.25-meter steps."
**Related:** gizmo, manipulator, editor viewport, grid
**Plain:** Snapping limits moved, rotated or resized objects to fixed steps. Objects land in neat, aligned spots instead of anywhere in between.
**Simple:** Dragging app icons on a phone home screen, they click into neat rows instead of floating anywhere.

### selection model
**Meaning:** How selected objects are tracked, queried and rendered (single, multi, hierarchical) feeding gizmos and the property grid.
**Usage:** "The selection model highlights selected nodes in the outliner and viewport."
**Related:** selection sets, gizmo, property grid, scene outliner
**Plain:** The selection model tracks which objects are selected, whether one, several or a whole branch. It shares that with the handles, inspector and highlighting.
**Simple:** Tap a photo and it gets a blue outline; the share and delete buttons now apply to it.

### selection sets (multi-select)
**Meaning:** Grouping multiple selected objects so operations and property edits apply to all of them at once.
**Usage:** "Selection sets let us move fifty props as one group."
**Related:** selection model, gizmo, property binding, scene outliner
**Plain:** Several selected objects are grouped so moves and setting changes apply to all of them at once.
**Simple:** Shift-click five files, drag once, and all five move into the folder together.

### debug visualizers (debug draw)
**Meaning:** Lightweight overlays drawing engine internals (bounds, rays, paths, timings) over the viewport for inspection.
**Usage:** "Enable debug visualizers to see the physics bounds as wireframes."
**Related:** overlay rendering, debug rendering layer, editor viewport, profiling
**Plain:** Debug visualizers draw simple overlays showing the engine's hidden workings, like collision boxes, paths or timings, on top of the 3D view.
**Simple:** A football broadcast draws a yellow line on the field that only viewers at home can see.

### overlay rendering (editor overlay pass)
**Meaning:** A render pass drawn after the scene pass for editor-only graphics (gizmos, selection outlines, grids) without affecting the frame.
**Usage:** "The overlay pass draws gizmos depth-tested but unlit."
**Related:** render pass, debug visualizers, editor viewport, gizmo
**Plain:** After the scene is drawn, a separate drawing pass adds editor-only graphics like handles, selection outlines and grids. They don't change the actual game image.
**Simple:** A teacher lays a clear plastic sheet over a map and draws arrows on it. The map underneath stays unchanged.

### in-game editor (runtime editing)
**Meaning:** Editing content while the game runs, using the same systems as the offline editor for immediate feedback.
**Usage:** "The in-game editor lets us tweak lighting during a live playtest."
**Related:** simulation modes, editor architecture, property binding, hot reload
**Plain:** You can change game content while the game is running, using the same tools as the regular editor, and see the result immediately.
**Simple:** A chef tastes the soup and adds salt while it's still cooking, instead of starting a new pot.

### editor viewport (scene viewport)
**Meaning:** The interactive 3D window showing the scene with its own camera, lighting and gizmo overlays.
**Usage:** "The editor viewport renders the level with real-time shadows."
**Related:** camera manipulation, overlay rendering, gizmo, editor architecture
**Plain:** The editor viewport is the interactive 3D window showing the scene. It has its own camera, lighting and on-screen handles.
**Simple:** A dollhouse with one open wall you can peek into, move furniture in, and view from any side.

### camera manipulation (fly camera)
**Meaning:** Editor camera controls (orbit, pan, fly, look-at-selection) for navigating large scenes.
**Usage:** "Double-click a node and the camera manipulator frames it."
**Related:** editor viewport, selection model, gizmo, simulation modes
**Plain:** Editor camera controls let you orbit, slide, fly through or jump to a selected object to move around big scenes.
**Simple:** In a map app, you pinch, drag and spin the map, or tap a pin to zoom right to it.

### scene serialization format
**Meaning:** The on-disk representation of scenes and levels (object graphs, transforms, component data) editable both by tools and by hand.
**Usage:** "The scene serialization format keeps hierarchy paths stable for diffing."
**Related:** type-tagged serialization, reflection-based serialization, GUID, scene outliner
**Plain:** This is how scenes and levels are saved to disk: objects, positions and their settings. Both tools and people can read and edit the files.
**Simple:** A recipe card lists every ingredient and step, so a machine or a person can follow it.

### editor state persistence (session restore)
**Meaning:** Saving layout, open panels, camera and selection so the editor reopens as the user left it.
**Usage:** "Editor state persistence restores my four-panel layout on relaunch."
**Related:** panel layout, keybinding, engine configuration, graceful shutdown
**Plain:** The editor saves your panel arrangement, open windows, camera position and selection, so it reopens exactly as you left it.
**Simple:** Close a web browser and reopen it, and all your tabs come back in the same order.

### command-line build tooling (batch mode)
**Meaning:** Running editor/engine functions headlessly from the CLI (cook, package, validate) for automation and build servers.
**Usage:** "The nightly runs command-line build tooling to cook and package every map."
**Related:** build automation, asset cook, batch cooking, headless build
**Plain:** Editor or engine jobs, like preparing and packaging game content or checking it for errors, run from typed commands with no window. Build servers and automated scripts use this.
**Simple:** A dishwasher runs on a timer overnight. Nobody stands there pressing buttons.

### headless build
**Meaning:** Executing engine functionality without a window or user interface, driven purely by scripts and arguments.
**Usage:** "A headless build validates all assets before the packaging step."
**Related:** command-line build tooling, build automation, asset validation, batch cooking
**Plain:** A headless build runs engine features without any window or interface. Scripts and typed settings control everything.
**Simple:** A washing machine set on a timer runs a full cycle at night while you're asleep.

### build automation (build graphs)
**Meaning:** Orchestrating build steps (compile, cook, package, sign) as a dependency graph run locally or on CI.
**Usage:** "Build automation runs cook and package in parallel where dependencies allow."
**Related:** command-line build tooling, incremental cooking, task graph, build variants
**Plain:** Build steps like compiling, preparing content, packaging and signing are arranged by what depends on what. The steps then run automatically, on a local machine or a build server.
**Simple:** Bake the cake, then frost it, while the drinks get poured at the same time since they don't depend on the cake.

### build caching (incremental build)
**Meaning:** Reusing previous build outputs when inputs are unchanged, skipping recompiles and recooks for untouched areas.
**Usage:** "Build caching turned the full rebuild into a ninety-second incremental."
**Related:** incremental cooking, cook cache, build automation, deterministic cooking
**Plain:** If a step's inputs haven't changed, the previous result is reused. Only changed parts get rebuilt.
**Simple:** You edit one chapter of a printed book. The printer reprints only that chapter, not the whole book.

### error list (diagnostics)
**Meaning:** A panel aggregating warnings and errors from compile, cook and validation with source links for one-click navigation.
**Usage:** "The error list jumps straight to the mesh failing validation."
**Related:** asset validation, logging, build automation, editor architecture
**Plain:** An error list panel collects warnings and errors from building and checking content. Each entry links to its source, so one click jumps there.
**Simple:** A spell checker lists every mistake; clicking one jumps straight to that word in your essay.

### logging sinks (log capture)
**Meaning:** Configurable output targets for engine logs (console, file, remote, on-screen) with levels and filters.
**Usage:** "Add a logging sink that mirrors editor logs to the build server."
**Related:** error list, crash handler, profiling, engine configuration
**Plain:** Logging sinks are the places where the engine's log messages get sent, like the screen, a file or another computer. Each can choose which importance levels and messages to keep.
**Simple:** Your doorbell sends alerts to your phone, but only important ones also go to your watch.

### scene outliner (hierarchy view)
**Meaning:** A tree view of scene objects showing hierarchy, names and components, driving selection and organization.
**Usage:** "Drag the light under the room node in the scene outliner."
**Related:** selection model, scene serialization format, scene graph, property grid
**Plain:** A scene outliner is a tree list of every object in the scene, showing names, nesting and parts. Clicking it selects objects and lets you rearrange them.
**Simple:** A file explorer sidebar where you drag a folder into another folder to tidy things up.

### simulation modes (edit vs play)
**Meaning:** Distinct editor states (edit mode for authoring, play mode for simulating) with separate state and transitions between them.
**Usage:** "Switching to play mode snapshots the scene so edit changes don't leak in."
**Related:** in-game editor, property binding, editor architecture, hot reload
**Plain:** The editor has separate modes: edit mode for building content and play mode for running the game. Each keeps its own state, with defined steps for switching.
**Simple:** A model train set: you arrange tracks, then flip the switch to run trains. Flip back and the track layout is untouched.

### panel layout (docking)
**Meaning:** Arranging editor panels (viewport, outliner, property grid) in dockable, resumable regions.
**Usage:** "Save the panel layout with the viewport docked left and tools right."
**Related:** editor state persistence, immediate mode GUI, retained mode UI, editor architecture
**Plain:** Editor panels like the 3D view, object list and inspector can be docked into regions, rearranged and restored later.
**Simple:** You drag a chat window to the side of your screen and it snaps into place next to your browser.

### keybinding (shortcut system)
**Meaning:** Configurable keyboard/mouse shortcuts mapping commands to editor actions, per user or context.
**Usage:** "Rebind the keybinding for duplicate to Ctrl+D in our preset."
**Related:** panel layout, command palette extensions, editor state persistence, editor extensibility
**Plain:** Keyboard and mouse shortcuts are linked to editor commands. Users can change them, and the same key can mean different things in different places.
**Simple:** In a drawing app, you change the eraser key from E to X, and now X erases.

### command palette extensions
**Meaning:** Extensible command lists invoked by name, letting plugins and scripts add editor commands discoverably.
**Usage:** "The plugin adds a command palette extension for batch renaming."
**Related:** editor extensibility, keybinding, plugin architecture, command-line build tooling
**Plain:** A command palette is a searchable list of commands you run by typing their name. Plugins and scripts can add their own commands to it.
**Simple:** Type 'dark' into a search box and 'Switch to dark mode' appears; click it and the screen darkens.

### drag-and-drop editing
**Meaning:** Dropping assets, objects or panels onto editors and viewports to create or assign content directly.
**Usage:** "Drag-and-drop editing places the prefab where you release it."
**Related:** content drawer, asset browser, gizmo, selection model
**Plain:** You drop content, objects or panels onto parts of the editor to create something or assign it directly.
**Simple:** Drag a photo onto a contact's profile, and it becomes their picture.

### procedural placement tools
**Meaning:** Tools generating content by rules (scatter, spline-based placement, rule-driven layouts) instead of manual placement.
**Usage:** "Procedural placement tools scattered the foliage along the spline."
**Related:** asset pipeline, scene outliner, gizmo, data-driven design
**Plain:** These tools create content by following rules, like scattering objects or placing them along a curved line, instead of placing each by hand.
**Simple:** Shake a salt shaker over a table and grains land everywhere; trees get sprinkled over a hill the same way.

### editor profiling hooks (timing markers)
**Meaning:** Instrumenting editor operations with timing marks so slow panels and commands are measurable.
**Usage:** "Editor profiling hooks show the outliner rebuild takes 30 ms on big scenes."
**Related:** profiling, job profiling, frame timing budget, error list
**Plain:** Editor actions are wrapped with timing markers that record how long each takes. Slow panels and commands can then be measured.
**Simple:** A runner's stopwatch records each lap, showing exactly which lap was slow.

### grid (editor grid)
**Meaning:** A visual reference grid in the viewport supporting alignment, snapping and spatial understanding during placement.
**Usage:** "Toggle the grid to align the props on half-meter spacing."
**Related:** snapping, gizmo, editor viewport, camera manipulation
**Plain:** A grid is a visual pattern of lines in the 3D view. It helps you line objects up, snap them in place and judge distances.
**Simple:** Graph paper helps you draw straight boxes the same size.

### viewport display modes
**Meaning:** Viewport shading options (lit, unlit, wireframe, depth, lightmap-only) for inspecting content under different conditions.
**Usage:** "Switch the viewport display mode to wireframe to check the topology."
**Related:** editor viewport, overlay rendering, camera manipulation, editor architecture
**Plain:** Display modes change how the 3D view is shaded, such as with lighting, without lighting, as a wire outline, or by depth. Each helps check content under different conditions.
**Simple:** Switch a photo to black and white, then to an outline sketch, to spot different problems.

### editor scalability
**Meaning:** Keeping the editor responsive on large scenes through LODs, culling, async loading and deferred panel updates.
**Usage:** "Editor scalability keeps a million-object scene navigable at interactive framerates."
**Related:** spatial culling, level streaming, editor viewport, scene outliner
**Plain:** Editor scalability keeps the editor quick on huge scenes. It shows simpler versions of distant objects, skips hidden ones, loads in the background and delays panel updates.
**Simple:** A huge map app stays smooth by showing only rough shapes when zoomed out and loading streets as you zoom in.

### multi-viewport
**Meaning:** Multiple simultaneous viewports with independent cameras for comparing angles, LODs or lighting setups side by side.
**Usage:** "Open a multi-viewport layout to compare the day and night lighting rigs."
**Related:** editor viewport, camera manipulation, panel layout, screenshot and capture tools
**Plain:** Several 3D views are shown at once, each with its own camera. You compare angles, detail levels or lighting side by side.
**Simple:** A security guard watches four screens at once, each showing a different camera in the same building.

### screenshot and capture tools
**Meaning:** Editor tools capturing viewport images, turntables and frame captures for review, docs and marketing.
**Usage:** "The capture tool renders a 4K turnaround of the selected prop."
**Related:** editor viewport, render capture, asset thumbnails, viewport display modes
**Plain:** Editor tools capture images from the 3D view, spinning views of objects, or recordings of a frame, for reviews, documentation and marketing.
**Simple:** You put a toy on a spinning plate and snap photos all the way around for an online shop.

### context menus
**Meaning:** Right-click action lists on objects, assets and panels exposing commands relevant to the click target.
**Usage:** "The context menu on the asset offers rename, duplicate and cook options."
**Related:** selection model, command palette extensions, asset browser, keybinding
**Plain:** Right-clicking an object, file or panel opens a short list of actions that make sense for that thing.
**Simple:** Right-click a photo and see 'Rotate', 'Copy' and 'Delete'; right-click a folder and see 'Open' and 'Rename'.

### editor plugins (tool plugins)
**Meaning:** Extending the editor with custom tools, panels, importers and commands through the plugin or scripting layer.
**Usage:** "An editor plugin adds a batch-rename tool to the asset browser."
**Related:** editor extensibility, plugin architecture, command palette extensions, scripting-plugins
**Plain:** Plugins extend the editor with custom tools, panels, file importers and commands, using the editor's plugin or scripting system.
**Simple:** Adding a new filter pack to a photo app gives you a new menu of effects.

### batch property editing
**Meaning:** Editing shared properties across a whole selection set at once, applying changes to every selected object.
**Usage:** "Batch property editing sets the same material on all twenty selected props."
**Related:** selection sets, property grid, property binding, transactional editing
**Plain:** Shared settings are changed across every selected object at once, so each one receives the same change.
**Simple:** Select ten text boxes, pick blue, and all ten turn blue together.

### engine UI system (runtime UI layer)
**Meaning:** The engine layer that builds, lays out, styles and renders menus and the HUD at runtime, with widgets, input focus, animation and data binding, using a retained-mode or immediate-mode model.
**Usage:** "Build the inventory in the engine UI system, not with debug ImGui; it needs gamepad focus."
**Related:** retained mode UI, immediate mode GUI (IMGUI), HUD (heads-up display)
**Plain:** The part of a game engine used to build and show menus, buttons and on-screen information like health bars.
**Simple:** Like the dashboard of a car, the system that shows speed, fuel and buttons to the driver.

### editor-only code (editor guards)
**Meaning:** Code and data compiled only into editor builds, guarded by preprocessor checks such as WITH_EDITOR or UNITY_EDITOR or placed in editor-only modules, and stripped from shipping builds to save size and avoid tool dependencies.
**Usage:** "Wrap that thumbnail helper in an editor guard; it breaks the shipping build."
**Related:** editor plugins (tool plugins), conditional compilation, build configuration
**Plain:** Parts of the program that are only included in the version used to make the game, and left out of the version players get.
**Simple:** A tailor's chalk marks and pins are removed before the suit leaves the shop.

### distributed compilation (IncrediBuild, FASTBuild, distcc)
**Meaning:** Spreading compilation of source files and shaders across many networked machines and cores, with tools such as IncrediBuild, FASTBuild or distcc, to cut long C++ build times on large engine codebases.
**Usage:** "Full rebuild is two hours locally, twelve minutes with distributed compilation across the build farm."
**Related:** build cache, unity build (jumbo build), build farm
**Plain:** Sharing the job of turning code into a program across many computers at once, so it finishes much faster.
**Simple:** Ten friends each painting one room finish the house far faster than one painter.

### reference viewer (asset dependency viewer)
**Meaning:** An editor tool that shows, as a graph, which assets a selected asset references and which assets reference it, used to trace why something is loaded, packaged or too large.
**Usage:** "The reference viewer shows the main menu pulls in every boss texture."
**Related:** asset dependency graph (asset dependency map), hard and soft asset references, size map
**Plain:** A tool in the game editor that draws a map of which files use which, so you can see why something gets loaded.
**Simple:** A family tree showing who each person is related to, in both directions.

### editor utility scripts (editor utility widgets, editor automation)
**Meaning:** Custom editor tools and batch actions built by designers or technical artists with visual scripts or editor scripting, such as bulk renaming assets or placing props, run inside the editor rather than the game.
**Usage:** "Make an editor utility that fixes the material slots on all selected meshes in one click."
**Related:** editor plugins (tool plugins), Python editor scripting, technical artist
**Plain:** Small home-made tools inside the game editor that automate boring, repeated tasks for the team.
**Simple:** Like a spreadsheet macro that formats a hundred rows with one button press.

### Python editor scripting
**Meaning:** Automating content tools such as game engine editors, Maya, Blender or Houdini through their embedded Python APIs, for batch imports, asset validation, pipeline glue and custom tools.
**Usage:** "Write a Python editor script that reimports every FBX in the folder with the new settings."
**Related:** editor utility scripts, asset pipeline, command-line build tooling (batch mode)
**Plain:** Using the Python programming language to control art and game-making programs automatically instead of clicking by hand.
**Simple:** A player piano plays the song from a paper roll, so nobody has to press each key.

### Dear ImGui (ImGui)
**Meaning:** A widely used open-source C++ immediate-mode GUI library for debug overlays, profilers and in-house tools. It produces vertex buffers that any renderer can draw. It is not aimed at polished player-facing menus.
**Usage:** "Throw a Dear ImGui slider on it so design can tune the jump height live."
**Related:** immediate mode GUI, in-game editor, debug visualizers, panel layout
**Plain:** A free toolkit for quickly adding small tool windows with sliders and buttons to a program. Developers use it for testing, not for the final menus.
**Simple:** Sticky notes on a prototype: quick, practical and never meant for the shop window.

### ImGuizmo (ImGui gizmo library)
**Meaning:** A small open-source add-on for Dear ImGui that draws and handles move, rotate and scale handles on top of a 3D view. It saves custom editors from writing their own manipulators.
**Usage:** "ImGuizmo gives us translate and rotate handles in an afternoon."
**Related:** Dear ImGui, manipulator, gizmo, editor viewport
**Plain:** A free add-on that gives a 3D editor arrows and rings for moving and turning objects.
**Simple:** Clip-on handles for a heavy crate, so you don't have to build your own.

### picking buffer (ID buffer, hit proxies)
**Meaning:** An off-screen image where every object is drawn in a unique color or ID, so reading the pixel under the cursor tells which object was clicked. It is pixel-exact even for thin shapes, but needs a GPU readback.
**Usage:** "Clicking through a gap in the fence still selects the fence, because the picking buffer ignores alpha testing."
**Related:** selection model, editor viewport, readback, manipulator
**Plain:** A hidden picture in which every object has its own color. Looking up the color under the mouse reveals which object was clicked.
**Simple:** Paint by numbers in reverse: you point at a spot, read its number and know the shape.

### selection outline (selection highlight)
**Meaning:** A colored contour around selected objects in an editor viewport, usually made by drawing them into a mask and detecting its edges. Often a dimmer version shows parts hidden behind other objects.
**Usage:** "Draw the selection outline after tonemapping, or it glows with the bloom."
**Related:** selection model, overlay rendering, picking buffer, editor viewport
**Plain:** A colored line around the thing you clicked, so you can see what is selected.
**Simple:** Running a highlighter around one name on a crowded class photo.

### gizmo space (local space vs world space, coordinate space toggle)
**Meaning:** The setting for whether a transform gizmo's axes follow the selected object's rotation, its parent or the fixed world axes. It decides which way an object moves when an arrow is dragged.
**Usage:** "Switch the gizmo space to local, then slide the drawer out along its own axis."
**Related:** manipulator, gizmo, local-to-world transform, snapping
**Plain:** A choice whether "forward" means the object's own forward or a fixed direction in the world.
**Simple:** "Take a step forward" versus "take a step north": it matters which way you're facing.

### editor mode (tool mode)
**Meaning:** A switchable state of an editor that replaces viewport input, toolbars and shortcuts for one task, such as landscape sculpting, foliage painting or mesh editing. Clicks mean something different in each mode.
**Usage:** "You can't select actors because you're still in foliage editor mode."
**Related:** editor extensibility, editor viewport, procedural placement tools, selection model
**Plain:** The editor can switch between jobs such as placing objects or shaping land. The mouse does something different in each.
**Simple:** A sewing machine set to buttonholes: same pedal, very different result.

### node graph editor (graph editor)
**Meaning:** An editor surface where users connect boxes with wires to describe logic, materials, animation or effects. The graph is usually compiled into code, bytecode or a data structure before it runs.
**Usage:** "Expose the noise function in the node graph editor so artists can mix it themselves."
**Related:** animation graph, material system, script bindings, procedural placement tools
**Plain:** People build behavior by connecting boxes with lines instead of typing code. The computer then translates the drawing into something it can run.
**Simple:** Plugging guitar pedals together with cables until the sound is right.

### curve editor (animation curve editor)
**Meaning:** A tool panel for shaping how a value changes over time or over another input by placing keys and adjusting tangents. Used for animation, damage falloff, particle size and camera easing.
**Usage:** "Give design a curve editor for recoil instead of three magic numbers."
**Related:** property grid, curve compression, node graph editor, data-driven design
**Plain:** A small graph you can bend by hand to decide how something grows, slows down or fades.
**Simple:** Drawing the slope of a slide first, and then riding it exactly as drawn.

### multi-user editing (collaborative editing, concurrent level editing)
**Meaning:** Several people working in the same editor session or level at once, with changes sent to everyone live. It needs locking or conflict rules, and a clear moment when the result is saved to version control.
**Usage:** "We dressed the town in one multi-user editing session, with four artists and no merge conflicts."
**Related:** transactional editing, source-control-friendly assets, undo/redo stack, editor state persistence
**Plain:** Several people build the same game world at the same time and see each other's changes immediately.
**Simple:** Four people decorating one Christmas tree together, instead of each decorating a copy.

### editor source control integration (file checkout in editor)
**Meaning:** Built-in version control features in an engine editor: checking out or locking files, showing who edits them, submitting and comparing revisions. It matters most for binary assets that can't be merged.
**Usage:** "The red icon comes from the source control integration: someone else has the map locked."
**Related:** source-control-friendly assets, asset browser, multi-user editing, transactional editing
**Plain:** The editor itself shows who is working on which file and saves versions of it. That prevents two people from overwriting each other.
**Simple:** A sign-out sheet next to the company car keys.

### property override (instance override)
**Meaning:** A value on a placed instance that differs from its prefab, template or class default. Editors mark it, often in bold, and offer revert or apply. A forgotten override blocks later changes to the template.
**Usage:** "The torch didn't get brighter because that instance has a property override on intensity."
**Related:** prefab, property grid, property binding, entity template
**Plain:** One copy has its own setting that differs from the shared original. Later changes to the original no longer reach that setting.
**Simple:** One office employee has a special contract, so the general pay rise doesn't apply to them.

### game editor (engine editor)
**Meaning:** The program that comes with an engine where developers build levels, set up objects, import assets and test the game. It runs engine code with extra tooling that is stripped from the shipped build.
**Usage:** "It works in the editor but not in the packaged build, probably something editor-only."
**Related:** level editor (map editor), play in editor (PIE, play mode), editor-only code (editor guards), asset browser
**Plain:** The workshop program where a game is put together before players ever see it.
**Simple:** A film editing suite: the makers arrange everything there, and the audience only gets the finished film.

### play in editor (PIE, play mode)
**Meaning:** Running the game inside the editor without building a standalone version, usually on a temporary copy of the scene. It shortens testing, but state left in memory between runs and editor-only differences can hide bugs that appear in packaged builds.
**Usage:** "The second time you hit play the score isn't zero, a static variable survives between sessions."
**Related:** simulation modes (edit vs play), iteration time (turnaround time), editor state persistence (session restore)
**Plain:** Pressing play inside the development program to try the game right away.
**Simple:** A cook tasting from the pot in the kitchen instead of plating a full meal and carrying it to the table.

### level editor (map editor)
**Meaning:** A tool for placing geometry, objects, lights and triggers to build the spaces of a game. It saves them as level data that the engine loads at runtime, and may be part of the engine editor or a separate program.
**Usage:** "Designers can move the spawn points themselves in the level editor, no code change needed."
**Related:** scene serialization format, snapping (grid snap), procedural placement tools, gizmo
**Plain:** The program used to build the game's maps: walls, items, enemies and where the player starts.
**Simple:** Arranging furniture in a dollhouse: you pick pieces, put them where you like and move them until it feels right.

### terrain editor (landscape tools)
**Meaning:** Editor tools that shape large ground surfaces with brushes that raise, lower and smooth, and paint material layers and foliage onto them. The ground is typically stored as a height map with weight maps, which limits caves and overhangs.
**Usage:** "A height map can't do overhangs, place a rock mesh there instead of fighting the terrain tool."
**Related:** level editor (map editor), procedural placement tools, Perlin and simplex noise (gradient noise)
**Plain:** Digital sculpting for the ground: you brush hills and valleys into the world and paint grass or sand on top.
**Simple:** Shaping sand in a sandbox with your hands, then sprinkling different colors where you want paths or meadows.

### tilemap editor (tileset)
**Meaning:** A tool for building 2D levels by painting small square or hexagonal images from a tileset onto a grid. Each tile can carry collision or gameplay data, and automatic rules can pick matching edge and corner pieces.
**Usage:** "Add collision to the tile in the tileset once and every painted wall gets it."
**Related:** texture atlas (packing), snapping (grid snap), level editor (map editor)
**Plain:** A painting tool for flat game worlds where you stamp little picture squares next to each other.
**Simple:** Laying bathroom tiles: a few designs, repeated in a grid, make up the whole floor.

### material editor (shader graph)
**Meaning:** A visual tool where artists define how a surface looks by connecting nodes for textures, math and lighting inputs. The engine generates shader code from the graph, so a complex graph costs GPU time and many options multiply shader variants.
**Usage:** "That water material samples far too many textures, simplify the graph before it ships on handheld."
**Related:** node graph editor (graph editor), shader permutation management (perm), shader compilation (DXC, SPIR-V)
**Plain:** A tool where you plug boxes together to decide whether something looks like metal, wood or water, without writing code.
**Simple:** Mixing paint with a flowchart: this color, plus that texture, made shinier by this knob, equals the final surface.

### animation editor (state graph editor)
**Meaning:** A tool for setting up how characters move: arranging states such as idle and run, the transitions and blends between them, and events on the timeline. The engine evaluates this data at runtime to pick and mix clips.
**Usage:** "Add a footstep event on frame twelve in the animation editor and the sound syncs itself."
**Related:** animation graph (anim graph evaluation), curve editor (animation curve editor), curve compression
**Plain:** The tool that tells a game character when to walk, jump or wave, and how to change smoothly from one movement to another.
**Simple:** A dance chart showing which step may follow which, and where to clap along the way.

### particle editor
**Meaning:** A tool for designing effects made of many small sprites or meshes, such as fire, smoke and sparks. Artists tune emission rate, lifetime, forces and color over time and see the result live, along with its performance cost.
**Usage:** "Cut the spawn rate in the particle editor, that explosion is eating the frame."
**Related:** curve editor (animation curve editor), object pooling (entity reuse), debug visualizers (debug draw)
**Plain:** The tool for creating effects like flames or rain out of lots of tiny moving pictures.
**Simple:** Adjusting a garden sprinkler: how much water, how high and how wide, while watching the spray change.

### WYSIWYG editing (what you see is what you get)
**Meaning:** Editing where the viewport shows the level with the same renderer, lighting and materials the game uses, so authors can judge results without a build. Platform differences and baked data can still make the shipped game look different.
**Usage:** "The viewport isn't really WYSIWYG for mobile unless you switch on the device preview."
**Related:** editor viewport (scene viewport), play in editor (PIE, play mode), viewport display modes
**Plain:** What you see while building looks like what players will see. WYSIWYG means what you see is what you get.
**Simple:** Decorating a cake directly, instead of writing instructions and only finding out later how it turned out.

### constructive solid geometry (CSG, brushes)
**Meaning:** Building shapes by adding, subtracting and intersecting simple solids such as boxes and cylinders. Level editors use it to rough out rooms, doorways and stairs quickly, and designers often replace the result with finished meshes later.
**Usage:** "Subtract a box brush from the wall to get a doorway and we can test the route today."
**Related:** greyboxing tools (blockout tools), level editor (map editor), binary space partitioning (BSP)
**Plain:** Making rooms and objects by sticking simple blocks together or cutting one block out of another. CSG stands for constructive solid geometry.
**Simple:** Using a cookie cutter: press a small circle out of a round cookie and you have a ring.

### greyboxing tools (blockout tools)
**Meaning:** Editor features for building a level from plain untextured shapes, so distances, sightlines and pacing can be tested before art exists. They include quick resizing, grid snapping and reference sizes for the player and jumps.
**Usage:** "Block it out with the greybox tools first, no art until the jumps feel right."
**Related:** constructive solid geometry (CSG, brushes), snapping (grid snap), vertical slice (engine side)
**Plain:** Tools for making a rough version of a level out of simple gray boxes, to see whether it is fun before making it pretty.
**Simple:** Marking out a new kitchen with cardboard boxes to check you can walk around, before ordering real cabinets.

### iteration time (turnaround time)
**Meaning:** The wait between changing code or content and seeing the effect in the running game, including compiling, cooking and loading. Engine and tools teams work to shorten it because it decides how many ideas can be tried in a day.
**Usage:** "A one-line change takes eight minutes to test, fixing iteration time is worth more than any new feature."
**Related:** hot reload (live reload), incremental cooking (cook cache), build caching (incremental build)
**Plain:** How long you wait after making a change before you can try it out.
**Simple:** Tuning a guitar where each turn of the peg is heard at once, compared with waiting ten minutes per note.

### editor crash recovery (autosave backup)
**Meaning:** Protection against lost work when the editor crashes: it periodically writes backup copies of unsaved changes and offers to restore them on the next start. Backups are kept apart from the real files so a damaged one doesn't overwrite good data.
**Usage:** "The editor went down after an hour of placing props, thankfully autosave had everything but the last minute."
**Related:** transactional editing, editor state persistence (session restore), crash handler
**Plain:** The tool quietly keeps spare copies of your work, so a crash doesn't wipe out hours of effort.
**Simple:** Photographing a jigsaw puzzle now and then, so if the table gets bumped you can rebuild it up to the last picture.

### tools programmer
**Meaning:** A developer who builds and maintains the software the rest of the team works in: editor features, importers, build pipelines and automation. Their users are the artists and designers in the same studio.
**Usage:** "Ask the tools programmer for a batch rename button before you fix four hundred files by hand."
**Related:** editor plugins (tool plugins), Python editor scripting, asset validation (content validation), engine programmer
**Plain:** A programmer who makes the tools that help other people make the game.
**Simple:** The person who builds jigs in a furniture workshop, so the carpenters can cut every piece faster and the same way.

### technical artist (tech artist)
**Meaning:** A team member who connects art and engineering: writes shaders and tool scripts, sets up rigs and content rules, and keeps assets within performance budgets. They translate what artists want into something the engine can run.
**Usage:** "Have the tech artist look at the foliage shader, it looks great and runs terribly."
**Related:** material editor (shader graph), asset validation (content validation), tools programmer
**Plain:** Someone who understands both drawing and programming, and helps the two sides work together so the game looks good and still runs fast.
**Simple:** A stage technician who knows what the director wants to see and which lamps and wiring can actually do it.

### engine programmer
**Meaning:** A developer who works on the core technology under the game, such as rendering, memory, threading, streaming and platform layers. Gameplay programmers build features on top of what this role provides.
**Usage:** "That hitch is in the streaming code, it's one for an engine programmer."
**Related:** tools programmer, game engine (engine), engine and game code separation (game module)
**Plain:** A programmer who builds the foundation a game runs on, rather than the rules and features players notice directly.
**Simple:** The person who builds the theater's stage and machinery, while others write the play performed on it.
