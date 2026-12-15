### editor architecture (editor layer)
**Meaning:** The tooling layer built on the engine that reuses engine systems to author, view and manipulate content, often with its own game-like loop.
**Usage:** "The editor layer boots the same engine headless-with-UI and adds authoring tools."
**Related:** immediate mode GUI, scene viewport, editor viewport, simulation modes

### immediate mode GUI (IMGUI)
**Meaning:** A UI paradigm where panels are redrawn every frame from state, simple and flexible for tool UIs like editors and debug overlays.
**Usage:** "Build the debug panel with immediate mode GUI: no widget lifetime bookkeeping."
**Related:** retained mode UI, property grid, debug visualizers, editor architecture

### retained mode UI
**Meaning:** A UI paradigm with persistent widget objects and event-driven updates, used for polished editor chrome and end-user menus.
**Usage:** "The main menu uses retained mode UI; tool panels stay immediate mode."
**Related:** immediate mode GUI, property grid, panel layout, editor architecture

### property grid (inspector)
**Meaning:** The panel listing an object's properties with type-appropriate editors, driven by reflection or declared metadata.
**Usage:** "The property grid edits every reflected field on the selected entity."
**Related:** reflection-based serialization, property binding, custom attribute, editor architecture

### custom attribute (property metadata)
**Meaning:** Decorators or annotations on fields declaring editor behavior (ranges, sliders, categories) consumed by the property grid.
**Usage:** "Tag the field with a range attribute and the inspector draws a slider."
**Related:** property grid, reflection-based serialization, property binding, editor extensibility

### property binding (live editing)
**Meaning:** Connecting editor controls to live objects so edits apply immediately and changes reflect back into the UI.
**Usage:** "Property binding updates the viewport the moment we drag the slider."
**Related:** property grid, simulation modes, dirty flag, hot reload

### undo/redo stack (command pattern)
**Meaning:** Recording editing actions as invertible commands so users can step backward and forward through their session.
**Usage:** "Every editor action pushes an undo command onto the stack."
**Related:** transactional editing, command pattern, editor architecture, deferred commands

### transactional editing
**Meaning:** Grouping related changes into one atomic undo unit so multi-property edits undo together.
**Usage:** "Transactional editing makes the duplicate-plus-rename a single undo step."
**Related:** undo/redo stack, property binding, editor architecture

### asset browser
**Meaning:** The tool for navigating, previewing and placing content assets, backed by the asset database with filters and thumbnails.
**Usage:** "Drag the texture from the asset browser onto the material slot."
**Related:** asset database, asset thumbnails, content drawer, GUID

### asset thumbnails (preview rendering)
**Meaning:** Small rendered previews generated for assets so browsers show visuals instead of bare filenames.
**Usage:** "Asset thumbnails render offline during import and cache alongside the asset."
**Related:** asset browser, derived data, asset import, content drawer

### content drawer (picker)
**Meaning:** A popup for choosing assets (meshes, materials, sounds) from the database with search and favorites.
**Usage:** "Open the content drawer to pick a replacement material."
**Related:** asset browser, asset database, property grid, drag-and-drop editing

### gizmo
**Meaning:** An on-screen visual handle for manipulating selected objects directly in the viewport: move, rotate, scale widgets.
**Usage:** "The gizmo snaps to the grid while you drag the selected prop."
**Related:** manipulator, snapping, selection model, editor viewport

### manipulator (transform gizmo)
**Meaning:** The interaction logic behind gizmos, translating mouse input into transform deltas with constraints and feedback.
**Usage:** "The manipulator constrains rotation to the selected axis while dragging."
**Related:** gizmo, snapping, selection model, property binding

### snapping (grid snap)
**Meaning:** Constraining manipulated objects to discrete positions, rotations or scales for aligned, tidy placement.
**Usage:** "Hold the snap key and the manipulator locks to 0.25-meter steps."
**Related:** gizmo, manipulator, editor viewport, grid

### selection model
**Meaning:** How selected objects are tracked, queried and rendered (single, multi, hierarchical) feeding gizmos and the property grid.
**Usage:** "The selection model highlights selected nodes in the outliner and viewport."
**Related:** selection sets, gizmo, property grid, scene outliner

### selection sets (multi-select)
**Meaning:** Grouping multiple selected objects so operations and property edits apply to all of them at once.
**Usage:** "Selection sets let us move fifty props as one group."
**Related:** selection model, gizmo, property binding, scene outliner

### debug visualizers (debug draw)
**Meaning:** Lightweight overlays drawing engine internals (bounds, rays, paths, timings) over the viewport for inspection.
**Usage:** "Enable debug visualizers to see the physics bounds as wireframes."
**Related:** overlay rendering, debug rendering layer, editor viewport, profiling

### overlay rendering (editor overlay pass)
**Meaning:** A render pass drawn after the scene pass for editor-only graphics (gizmos, selection outlines, grids) without affecting the frame.
**Usage:** "The overlay pass draws gizmos depth-tested but unlit."
**Related:** render pass, debug visualizers, editor viewport, gizmo

### in-game editor (runtime editing)
**Meaning:** Editing content while the game runs, using the same systems as the offline editor for immediate feedback.
**Usage:** "The in-game editor lets us tweak lighting during a live playtest."
**Related:** simulation modes, editor architecture, property binding, hot reload

### editor viewport (scene viewport)
**Meaning:** The interactive 3D window showing the scene with its own camera, lighting and gizmo overlays.
**Usage:** "The editor viewport renders the level with real-time shadows."
**Related:** camera manipulation, overlay rendering, gizmo, editor architecture

### camera manipulation (fly camera)
**Meaning:** Editor camera controls (orbit, pan, fly, look-at-selection) for navigating large scenes.
**Usage:** "Double-click a node and the camera manipulator frames it."
**Related:** editor viewport, selection model, gizmo, simulation modes

### scene serialization format
**Meaning:** The on-disk representation of scenes and levels (object graphs, transforms, component data) editable both by tools and by hand.
**Usage:** "The scene serialization format keeps hierarchy paths stable for diffing."
**Related:** type-tagged serialization, reflection-based serialization, GUID, scene outliner

### editor state persistence (session restore)
**Meaning:** Saving layout, open panels, camera and selection so the editor reopens as the user left it.
**Usage:** "Editor state persistence restores my four-panel layout on relaunch."
**Related:** panel layout, keybinding, engine configuration, graceful shutdown

### command-line build tooling (batch mode)
**Meaning:** Running editor/engine functions headlessly from the CLI (cook, package, validate) for automation and build servers.
**Usage:** "The nightly runs command-line build tooling to cook and package every map."
**Related:** build automation, asset cook, batch cooking, headless build

### headless build
**Meaning:** Executing engine functionality without a window or user interface, driven purely by scripts and arguments.
**Usage:** "A headless build validates all assets before the packaging step."
**Related:** command-line build tooling, build automation, asset validation, batch cooking

### build automation (build graphs)
**Meaning:** Orchestrating build steps (compile, cook, package, sign) as a dependency graph run locally or on CI.
**Usage:** "Build automation runs cook and package in parallel where dependencies allow."
**Related:** command-line build tooling, incremental cooking, task graph, build variants

### build caching (incremental build)
**Meaning:** Reusing previous build outputs when inputs are unchanged, skipping recompiles and recooks for untouched areas.
**Usage:** "Build caching turned the full rebuild into a ninety-second incremental."
**Related:** incremental cooking, cook cache, build automation, deterministic cooking

### error list (diagnostics)
**Meaning:** A panel aggregating warnings and errors from compile, cook and validation with source links for one-click navigation.
**Usage:** "The error list jumps straight to the mesh failing validation."
**Related:** asset validation, logging, build automation, editor architecture

### logging sinks (log capture)
**Meaning:** Configurable output targets for engine logs (console, file, remote, on-screen) with levels and filters.
**Usage:** "Add a logging sink that mirrors editor logs to the build server."
**Related:** error list, crash handler, profiling, engine configuration

### scene outliner (hierarchy view)
**Meaning:** A tree view of scene objects showing hierarchy, names and components, driving selection and organization.
**Usage:** "Drag the light under the room node in the scene outliner."
**Related:** selection model, scene serialization format, scene graph, property grid

### simulation modes (edit vs play)
**Meaning:** Distinct editor states (edit mode for authoring, play mode for simulating) with separate state and transitions between them.
**Usage:** "Switching to play mode snapshots the scene so edit changes don't leak in."
**Related:** in-game editor, property binding, editor architecture, hot reload

### panel layout (docking)
**Meaning:** Arranging editor panels (viewport, outliner, property grid) in dockable, resumable regions.
**Usage:** "Save the panel layout with the viewport docked left and tools right."
**Related:** editor state persistence, immediate mode GUI, retained mode UI, editor architecture

### keybinding (shortcut system)
**Meaning:** Configurable keyboard/mouse shortcuts mapping commands to editor actions, per user or context.
**Usage:** "Rebind the keybinding for duplicate to Ctrl+D in our preset."
**Related:** panel layout, command palette extensions, editor state persistence, editor extensibility

### command palette extensions
**Meaning:** Extensible command lists invoked by name, letting plugins and scripts add editor commands discoverably.
**Usage:** "The plugin adds a command palette extension for batch renaming."
**Related:** editor extensibility, keybinding, plugin architecture, command-line build tooling

### drag-and-drop editing
**Meaning:** Dropping assets, objects or panels onto editors and viewports to create or assign content directly.
**Usage:** "Drag-and-drop editing places the prefab where you release it."
**Related:** content drawer, asset browser, gizmo, selection model

### procedural placement tools
**Meaning:** Tools generating content by rules (scatter, spline-based placement, rule-driven layouts) instead of manual placement.
**Usage:** "Procedural placement tools scattered the foliage along the spline."
**Related:** asset pipeline, scene outliner, gizmo, data-driven design

### editor profiling hooks (timing markers)
**Meaning:** Instrumenting editor operations with timing marks so slow panels and commands are measurable.
**Usage:** "Editor profiling hooks show the outliner rebuild takes 30 ms on big scenes."
**Related:** profiling, job profiling, frame timing budget, error list

### grid (editor grid)
**Meaning:** A visual reference grid in the viewport supporting alignment, snapping and spatial understanding during placement.
**Usage:** "Toggle the grid to align the props on half-meter spacing."
**Related:** snapping, gizmo, editor viewport, camera manipulation

### viewport display modes
**Meaning:** Viewport shading options (lit, unlit, wireframe, depth, lightmap-only) for inspecting content under different conditions.
**Usage:** "Switch the viewport display mode to wireframe to check the topology."
**Related:** editor viewport, overlay rendering, camera manipulation, editor architecture

### editor scalability
**Meaning:** Keeping the editor responsive on large scenes through LODs, culling, async loading and deferred panel updates.
**Usage:** "Editor scalability keeps a million-object scene navigable at interactive framerates."
**Related:** spatial culling, level streaming, editor viewport, scene outliner

### multi-viewport
**Meaning:** Multiple simultaneous viewports with independent cameras for comparing angles, LODs or lighting setups side by side.
**Usage:** "Open a multi-viewport layout to compare the day and night lighting rigs."
**Related:** editor viewport, camera manipulation, panel layout, screenshot and capture tools

### screenshot and capture tools
**Meaning:** Editor tools capturing viewport images, turntables and frame captures for review, docs and marketing.
**Usage:** "The capture tool renders a 4K turnaround of the selected prop."
**Related:** editor viewport, render capture, asset thumbnails, viewport display modes

### context menus
**Meaning:** Right-click action lists on objects, assets and panels exposing commands relevant to the click target.
**Usage:** "The context menu on the asset offers rename, duplicate and cook options."
**Related:** selection model, command palette extensions, asset browser, keybinding

### editor plugins (tool plugins)
**Meaning:** Extending the editor with custom tools, panels, importers and commands through the plugin or scripting layer.
**Usage:** "An editor plugin adds a batch-rename tool to the asset browser."
**Related:** editor extensibility, plugin architecture, command palette extensions, scripting-plugins

### batch property editing
**Meaning:** Editing shared properties across a whole selection set at once, applying changes to every selected object.
**Usage:** "Batch property editing sets the same material on all twenty selected props."
**Related:** selection sets, property grid, property binding, transactional editing