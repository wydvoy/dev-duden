### asset import
**Meaning:** The first pipeline stage converting source files (FBX, PSD, WAV) into the engine's intermediate representation with per-type importers.
**Usage:** "The asset import stage reads the FBX and writes our intermediate mesh format."
**Related:** asset cook, intermediate format, asset database, derived data
**Plain:** The first step in getting files into a game engine, converting source files like 3D models, images and sounds into the engine's own working format.
**Simple:** An artist drops a 3D model file into the editor, and it's converted into a model the engine can use.

### asset cook (cooking)
**Meaning:** Transforming imported assets into final platform-ready form (compressed textures, baked lightmaps, packed meshes) for packaging.
**Usage:** "Cook runs overnight and produces the shipping texture formats."
**Related:** asset import, asset packaging, build variants, cook cache
**Plain:** Turning imported files into final, ready-to-ship versions for a specific device, such as squeezed-down images, pre-baked lighting and packed models.
**Simple:** A huge artist-made picture is shrunk into a compact version that the game console can load quickly.

### asset packaging (bundling, pak)
**Meaning:** Collecting cooked assets into container files (paks, bundles) with a manifest for fast mounting and selective loading.
**Usage:** "Packaging writes assets.pak plus a manifest the loader mounts at startup."
**Related:** pak layout, asset cook, manifest file, chunking
**Plain:** Gathering finished game files into a few big container files, with a list of contents, so the game can quickly open and load just what it needs.
**Simple:** Like packing a suitcase with a contents list on top, so you can grab your toothbrush without unpacking everything.

### intermediate format
**Meaning:** A engine-neutral representation assets are normalized into before per-platform cooking, isolating importers from platform concerns.
**Usage:** "Every importer targets the intermediate format so cooks stay platform-agnostic."
**Related:** asset import, asset cook, asset database, serialization
**Plain:** A neutral in-between format that all incoming files are converted into before being prepared for each device, so importers don't need to know about devices.
**Simple:** Every recipe is first written in one shared notebook style, then later adapted for an oven or a microwave.

### asset database (asset registry, catalog)
**Meaning:** The indexed store of all assets with metadata, dependencies and versions, enabling query, validation and incremental cook.
**Usage:** "The asset database knows every mesh, its source hash and its dependents."
**Related:** GUID, asset dependency tracking, cook cache, incremental cooking
**Plain:** A searchable list of every game file with its details, what it depends on and its version, so tools can find, check and rebuild only what's needed.
**Simple:** Like a library catalogue: look up any book to see where it is, which series it belongs to, and which edition.

### GUID (globally unique identifier)
**Meaning:** A unique identifier assigned to an asset so references can survive renames and moves. A GUID can remain stable when the asset's content changes, unlike a hash of the content.
**Usage:** "The scene still finds the renamed texture because we kept its GUID."
**Related:** asset database, redirectors, asset dependency tracking, manifest file
**Plain:** A game engine can assign each asset a unique ID so links survive a move or rename. Unlike a code calculated from file contents, this ID can stay the same after edits.
**Simple:** You repaint a character’s jacket and rename its image file. The game still finds it because the image kept its ID.

### asset dependency tracking
**Meaning:** Recording which assets reference which so changes recook only affected derived data and packages.
**Usage:** "Dependency tracking recooks just the material when its texture changes."
**Related:** GUID, incremental cooking, cook cache, asset database
**Plain:** Recording which files use which other files, so when one changes, only the parts that depend on it are rebuilt.
**Simple:** You recolour a brick texture, and only the brick wall material is rebuilt, not the whole game.

### incremental cooking (cook cache)
**Meaning:** Skipping assets whose source hash is unchanged since the last cook, making rebuilds proportional to edits.
**Usage:** "Incremental cooking finished the level rebuild in forty seconds."
**Related:** cook cache, asset dependency tracking, asset cook, build automation
**Plain:** Skipping files whose source hasn't changed since the last build, checked using a fingerprint of their contents, so rebuild time depends on how much you edited.
**Simple:** You change one tree in a huge level. The rebuild redoes just that tree and finishes quickly.

### deterministic cooking
**Meaning:** Producing byte-identical cooked output for identical inputs, enabling caching, diffing and reproducible builds.
**Usage:** "Deterministic cooking lets us cache cooked assets by content hash."
**Related:** incremental cooking, cook cache, build automation, serialization
**Plain:** Always producing exactly the same output for the same input, down to every byte, so results can be reused, compared and rebuilt reliably.
**Simple:** Bake the same recipe with the same ingredients twice and get identical cakes, so you can label one and trust the other matches.

### hot reload (live reload)
**Meaning:** Updating assets or code in a running editor/game without restart, so changes appear immediately.
**Usage:** "Hot reload repainted the material the moment we saved the texture."
**Related:** asset pipeline, cvar, script hot reload, editor tools
**Plain:** Updating files or code inside a running editor or game without restarting, so changes show up right away.
**Simple:** An artist saves a new wall colour, and the wall in the running game changes instantly without reloading.

### asset streaming (async loading)
**Meaning:** Loading assets in the background as they're needed during play, with priority queues so visible content arrives first.
**Usage:** "Asset streaming prefetches the next zone while the current one is on screen."
**Related:** level streaming, streaming memory, async IO, priority loading
**Plain:** Loading game content in the background as it's needed during play, using a waiting line where things you can see are loaded first.
**Simple:** While you explore one town, the next town quietly loads, so walking through its gate needs no loading screen.

### priority loading (loading queue)
**Meaning:** Ordering asset loads by urgency (current scene first, distant content later) to smooth memory and IO during play.
**Usage:** "The loading queue puts visible-zone textures at the head."
**Related:** asset streaming, streaming memory, level streaming, async IO
**Plain:** Ordering content loads by urgency, things in the current scene first and distant content later, to keep memory and disk use smooth during play.
**Simple:** Like a restaurant serving the table that's eating now before prepping tomorrow's orders.

### async IO (background loading)
**Meaning:** Reading asset files on worker threads or with overlapped IO so the frame never blocks on disk.
**Usage:** "Async IO keeps the frame time flat while the level streams in."
**Related:** asset streaming, priority loading, streaming memory, fiber job
**Plain:** Reading game files in the background on separate workers, so drawing each frame never has to wait for the disk.
**Simple:** Like a waiter fetching the next dish from the kitchen while you keep eating, instead of you waiting at an empty table.

### build variants (platform variants)
**Meaning:** Per-target cooked outputs (texture formats, shader models, resolution scales) generated from one set of source assets.
**Usage:** "Build variants give PC the BC formats and mobile the ASTC ones."
**Related:** asset cook, texture formats, build automation, pak layout
**Plain:** Separate finished outputs for each target device, such as different image formats, graphics settings or resolutions, all made from one set of source files.
**Simple:** One photo is saved as a big sharp copy for the TV version and a smaller copy for the phone version.

### texture formats (compressed formats)
**Meaning:** GPU-compressed pixel encodings (BC/DXT for PC, ASTC/ETC for mobile) chosen per platform for size/quality balance.
**Usage:** "Pick BC7 for PC albedo and keep BC1 for the UI atlas."
**Related:** build variants, asset cook, mipmap generation, derived data
**Plain:** Ways of shrinking images so the graphics card can read them directly, with different formats chosen for each platform to balance size and quality.
**Simple:** The same game picture is packed one way for a gaming PC and another way for phones, each suited to that device.

### texture compression blocks (BC, ASTC)
**Meaning:** Fixed-size compressed texture blocks (4x4 or 6x6 pixels) enabling efficient GPU sampling and streaming of mip levels.
**Usage:** "ASTC blocks let us stream mip chains independently."
**Related:** texture formats, mipmap generation, asset packaging, streaming memory
**Plain:** Compressed images stored as fixed-size tiles, such as 4 by 4 or 6 by 6 pixels, which the graphics card can read quickly, and which helps load sharper or blurrier copies separately.
**Simple:** A picture is cut into tiny squares, each squeezed into the same small size, so the card can grab any square instantly.

### mipmap generation (asset side)
**Meaning:** Precomputing downsampled texture chains at cook time so runtime sampling stays cache-friendly and aliasing-free.
**Usage:** "Mipmap generation runs during import, before the texture is packaged."
**Related:** texture formats, derived data, asset cook, spatial culling
**Plain:** Before the game ships, the tools make a series of smaller, blurrier copies of each picture used on 3D surfaces. Far-away objects then use a small copy, which loads faster and avoids flickering patterns.
**Simple:** A poster is saved in big, medium and tiny sizes ahead of time. Across the room, the game shows the tiny one, so it never shimmers.

### mesh compression (quantization)
**Meaning:** Storing vertex data in reduced-precision or encoded form (quantized positions, octahedral normals) to shrink memory and IO.
**Usage:** "Mesh compression quantized positions to 16-bit and cut the mesh pak by half."
**Related:** asset cook, derived data, build variants, asset packaging
**Plain:** 3D shape data, like the position of each corner point, is stored with fewer digits or in a packed form. The model takes less memory and loads faster, at a tiny cost in precision.
**Simple:** Instead of writing a house's corners as 3.14159 meters, you write 3.14. The list gets much shorter, and the house still looks the same.

### curve compression
**Meaning:** Encoding animation curves with error-bounded simplification or codecs so skeletal data stays small without visible drift.
**Usage:** "Curve compression trimmed the animation pak with no visible pose error."
**Related:** asset cook, skeletal hierarchy, derived data, asset packaging
**Plain:** Animation data describing how a character's bones move over time is simplified or packed, while keeping errors under a set limit. Files shrink without the motion visibly drifting from the original.
**Simple:** A dancer's arm path is drawn with a thousand dots. Keeping only fifty well-placed dots still traces the same wave, and nobody notices.

### physics cooking (collision baking)
**Meaning:** Converting source meshes into collision representations (convex hulls, trimeshes, simplification) at cook time.
**Usage:** "Physics cooking hulls the static meshes during the level cook."
**Related:** asset cook, derived data, spatial culling, build variants
**Plain:** While the game is being prepared, the tools turn detailed 3D models into simpler shapes used for collisions, such as wrapped outer hulls. The game then checks bumps against these lighter shapes.
**Simple:** A detailed statue gets an invisible cardboard box fitted around it ahead of time. Players bump into the box, not every carved fingertip.

### derived data
**Meaning:** Assets computed from source assets (mipmaps, tangents, lightmaps, collision) regenerated when their source changes.
**Usage:** "Derived data includes tangents and mipmaps, both rebuilt on import."
**Related:** asset import, mipmap generation, asset dependency tracking, cook cache
**Plain:** Some game files are calculated from original files, like smaller picture copies, baked lighting or collision shapes. When the original changes, these calculated files are rebuilt automatically.
**Simple:** An artist repaints a wall. The tools notice and remake the wall's small copies and its shadows, so nothing shows the old paint.

### asset validation (content validation)
**Meaning:** Rules checking imported assets for errors (missing UVs, bad scales, unsupported formats) reported before packaging.
**Usage:** "Asset validation failed the build on the mesh with inverted normals."
**Related:** asset import, asset database, build automation, error list
**Plain:** When art and other game files are brought in, rules check them for mistakes such as missing texture placement, wrong sizes or unsupported file types. Problems are reported before the game is packaged.
**Simple:** An artist drops in a chair a hundred times too big. A checker flags it before the build, instead of players finding a giant chair.

### manifest file
**Meaning:** A metadata file listing packaged assets, offsets and hashes so the loader can mount and seek without scanning.
**Usage:** "The manifest tells the loader where each asset lives inside the pak."
**Related:** asset packaging, GUID, pak layout, asset database
**Plain:** A small file lists every item packed into a big game archive, with where each one starts and a fingerprint to check it. The loader reads this list instead of searching the whole archive.
**Simple:** A warehouse keeps a sheet saying "lamp: shelf 12, row 3." Workers walk straight there instead of opening every box.

### redirectors (rename handling)
**Meaning:** Mapping records that keep old asset references valid after a file is renamed or moved, resolved at load time.
**Usage:** "The redirector maps the old material path to its new GUID."
**Related:** GUID, asset database, asset dependency tracking, serialization
**Plain:** When a game file is renamed or moved, a small record remembers the old location and points to the new one. Anything still using the old name finds the right file when it loads.
**Simple:** You move to a new house and leave a forwarding note at the old address. Letters sent there still reach you.

### cook on save
**Meaning:** Automatically recooking an asset when its source file is saved, keeping the editor's packaged view current.
**Usage:** "Cook on save rebuilt the texture the instant the artist hit save."
**Related:** hot reload, incremental cooking, asset import, editor tools
**Plain:** When an artist saves a source file, the editor automatically rebuilds the game-ready version of it. The editor's view of the packaged game then stays up to date without a separate step.
**Simple:** An artist saves a recolored sword, and the game view in the editor shows the new color without pressing any build button.

### batch cooking (command-line cook)
**Meaning:** Running the cook stage headlessly from the command line for build servers and content pipelines.
**Usage:** "The nightlies run a batch cook over every map before packaging."
**Related:** build automation, asset cook, command-line build tooling, cook cache
**Plain:** The step that turns raw game files into game-ready ones runs from a typed command, with no editor window open. Build computers use it to process content automatically.
**Simple:** Every night an office computer, with nobody watching, converts all the game's levels into playable files and has them ready by morning.

### asset serialization format
**Meaning:** The on-disk encoding of assets (binary, tagged, or text) balancing load speed, size and human editability.
**Usage:** "We ship binary assets for speed and keep text for config-ish data."
**Related:** type-tagged serialization, intermediate format, endianness, reflection-based serialization
**Plain:** This is how game files are written to disk: as compact binary data, labeled pieces or readable text. Each choice trades off loading speed, file size and how easily people can edit it.
**Simple:** A recipe can be a tidy card anyone can read and edit, or a tiny code only the kitchen machine reads quickly. Teams pick per file.

### type-tagged serialization
**Meaning:** Encoding values with type tags so heterogeneous data (variants, tagged unions) round-trips without a schema per field.
**Usage:** "Type-tagged serialization lets the material editor store mixed property types."
**Related:** asset serialization format, reflection-based serialization, intermediate format, GUID
**Plain:** Each saved value carries a small label naming its kind, like number, color or text. Mixed collections can be saved and read back correctly without describing a separate layout for every field.
**Simple:** A moving box holds books, plates and a lamp, each wrapped with a sticker saying what it is. Unpacking, you know exactly where each belongs.

### reflection-based serialization
**Meaning:** Deriving serialization from reflected type metadata so adding a field needs no manual pack/unpack code.
**Usage:** "Reflection-based serialization auto-saves every marked property."
**Related:** type-tagged serialization, property grid, asset database, scripting-plugins
**Plain:** The program can look up which fields each of its data types has. Saving and loading use that list automatically, so adding a new field needs no hand-written save or load code.
**Simple:** You add a "favorite color" box to a sign-up form, and the filing cabinet automatically gets a matching slot. Nobody rebuilds the cabinet.

### endianness and portable formats
**Meaning:** Choosing byte order and fixed-width encodings so assets read identically on any PC architecture.
**Usage:** "Store everything little-endian; the loader byteswaps if it ever matters."
**Related:** asset serialization format, intermediate format, build variants
**Plain:** Computers can store the bytes of a number in different orders. Game files pick one fixed byte order and fixed number sizes, so every computer reads the same values.
**Simple:** Writing a date as 03/04 confuses people: March fourth or April third? Agreeing on one order means everyone reads the same day.

### texture atlas (packing)
**Meaning:** Combining several small textures into one larger image at cook time to reduce bind count and improve cache use.
**Usage:** "Texture atlas packing merged the UI icons into a single page."
**Related:** asset packaging, build variants, bindless rendering, derived data
**Plain:** Many small pictures are combined into one big image before the game ships. The graphics hardware switches between images less often and reads memory more efficiently.
**Simple:** Instead of fifty separate sticker sheets, all the game's menu icons are printed on one big sheet, so the painter never has to swap sheets.

### asset lifecycle states
**Meaning:** The stages an asset passes through (source, imported, intermediate, cooked, packaged) each with its own validity rules.
**Usage:** "The asset lifecycle state machine blocks packaging until cook finishes."
**Related:** asset import, asset cook, asset packaging, asset database
**Plain:** A game file passes through stages: original source, brought into the tools, partly processed, made game-ready, and finally packed. Each stage has its own rules about whether the file is valid.
**Simple:** A cake goes from recipe, to mixed batter, to baked, to boxed. You can't box it until it has finished baking.

### asset hooks (import hooks)
**Meaning:** User-supplied callbacks that run during import to customize processing per asset type or folder.
**Usage:** "An import hook auto-generates LODs for every FBX in the props folder."
**Related:** asset import, batch cooking, editor tools, derived data
**Plain:** Developers can add their own small pieces of code that run automatically while files are brought into the project. They customize the processing for a particular file type or folder.
**Simple:** Every photo dropped into the "Props" folder automatically gets three smaller copies made, because someone set up that rule for that folder.

### chunking (asset chunks)
**Meaning:** Grouping assets into loadable units aligned with streaming boundaries so zones load together efficiently.
**Usage:** "Chunking aligns pak entries with level zones for sequential reads."
**Related:** pak layout, level streaming, asset packaging, async IO
**Plain:** Game files are grouped into bundles that load as one piece, matching the areas of the game world. When a player reaches a zone, its whole bundle loads together efficiently.
**Simple:** Walking into a castle loads one box containing the castle's walls, music and enemies, instead of fetching each item separately.

### content versioning
**Meaning:** Tracking versions or revisions of assets so cooks, caches and compatibility checks know what changed and when.
**Usage:** "Content versioning invalidates only the cooked assets whose source bumped."
**Related:** asset database, incremental cooking, GUID, cook cache
**Plain:** Each game file has its revisions tracked, so build steps, saved results and compatibility checks know exactly what changed and when. Only the parts affected by a change need rebuilding.
**Simple:** An artist updates one tree. The tools see only the tree's version went up, so they rebuild just the tree, not the whole forest.

### source-control-friendly assets
**Meaning:** Choosing asset formats and layouts (deterministic binaries, text sidecars) that diff, merge and review well in version control.
**Usage:** "Source-control-friendly assets keep merge conflicts to real content edits."
**Related:** asset serialization format, type-tagged serialization, deterministic cooking, asset metadata
**Plain:** Game files are stored in formats that change-tracking tools can compare, combine and review well, such as files that save identically every time or text notes beside binary data.
**Simple:** Two artists edit a level. Because the file is saved neatly, the change tracker shows only the moved lamp, not a page of scrambled differences.

### cook progress reporting
**Meaning:** Reporting progress, counts and ETA during cooking so editors and CI surfaces can show status and catch stalls.
**Usage:** "Cook progress reporting streams per-map status to the build dashboard."
**Related:** asset cook, batch cooking, build automation, error list
**Plain:** While game files are being processed, the tools report progress, counts and estimated time left. Editors and automated build systems can show status and spot a step that has stopped moving.
**Simple:** A progress bar reads "Level 7 of 20 done." When it freezes on level 8 for too long, the team sees the step is stuck.

### asset metadata (sidecar metadata)
**Meaning:** Metadata stored alongside assets (import settings, tags, thumbnails) separating descriptive data from payload.
**Usage:** "Asset metadata carries the thumbnail and import options next to the mesh."
**Related:** asset database, asset thumbnails, GUID, asset browser
**Plain:** Information about a game file, like its import settings, tags and preview image, is stored beside the file. This keeps the describing details separate from the actual content.
**Simple:** A photo sits in a folder with a little note card beside it: "crop square, tag: forest." The photo itself stays untouched.

### texture streaming pool
**Meaning:** A bounded pool of mip levels streamed in and out by demand and distance, keeping texture residency within budget.
**Usage:** "The texture streaming pool evicts far mip chains when the zone changes."
**Related:** streaming memory, mipmap generation, memory budget, level streaming
**Plain:** A fixed-size memory area holds surface pictures at different detail levels. Detail is loaded or dropped based on need and distance, so picture memory stays within its limit.
**Simple:** A backpack fits only so much. As you walk toward a mountain, its sharp photos go in, and the blurry far-off village's photos come out.

### audio compression formats
**Meaning:** Codec choices for audio assets (ADPCM for cheap decoding, Vorbis or Opus for density) picked per platform and use.
**Usage:** "Audio compression formats use Opus for music and ADPCM for short SFX."
**Related:** asset cook, build variants, streaming memory, asset packaging
**Plain:** Game sounds are packed using different formats chosen per device and use. Some are cheap for the computer to unpack, while others make files much smaller.
**Simple:** Short gunshot sounds use a quick-to-open format. Long background music uses a tighter one that saves lots of space.

### asset LODs
**Meaning:** Pre-generated detail levels for meshes and textures selected at runtime by distance or importance.
**Usage:** "Asset LODs swap the hero prop to a cheaper mesh beyond thirty meters."
**Related:** level of detail, mipmap generation, derived data, spatial culling
**Plain:** Game tools prepare several versions of models and pictures at different detail levels. While playing, the game picks one based on distance or importance, using simpler versions for far-away things.
**Simple:** A tree up close shows every leaf. Far away, the game swaps in a simple green blob that looks the same from there.

### dependency cycles
**Meaning:** Circular asset references that block ordering and cooking, detected and broken with redirectors or explicit splits.
**Usage:** "Dependency cycle detection flagged the material that references its own texture."
**Related:** asset dependency tracking, GUID, redirectors, asset database
**Plain:** Game files can refer to each other in a loop, so no file can be processed first. Tools detect these loops and break them by splitting files apart or adding redirect records.
**Simple:** Recipe A says "make B first," and recipe B says "make A first." The cook is stuck until someone rewrites one recipe.

### asset manager (runtime resource cache)
**Meaning:** The runtime engine system that loads assets on request, caches them, tracks references or handles, and unloads them when unused. It prevents duplicate loads and controls memory and loading behaviour.
**Usage:** "Request the texture through the asset manager so it's loaded once and freed when the last handle goes away."
**Related:** asset streaming (async loading), reference counting, asset database (asset registry, catalog)
**Plain:** The part of a game engine that loads pictures, sounds and models when needed, shares them, and removes them from memory when nothing uses them.
**Simple:** A library desk that fetches a book once, lends it to everyone who asks, and reshelves it when all have returned it.

### virtual file system (VFS)
**Meaning:** An abstraction layer that presents loose files, archives and platform storage as one path namespace through mount points. Engines use it so code loads content the same way from disk, packed files or mod folders.
**Usage:** "Mount the patch archive on top in the virtual file system so its files override the base package."
**Related:** asset packaging (bundling, pak), asset overrides (mod overrides), file system model (console file system)
**Plain:** A layer that makes files from many places, like zip-style packs and normal folders, look like one single folder to the program.
**Simple:** Like a playlist that mixes songs from your phone, an SD card and the cloud, but you just press play.

### loading screen
**Meaning:** A screen shown while the game blocks on loading levels or assets, typically showing progress, tips or art, and often driven by asynchronous loads so it stays animated rather than freezing.
**Usage:** "The loading screen froze because the level load ran on the game thread; move it to async."
**Related:** loading screen optimization (preload vs stream-in), asset streaming (async loading), level streaming
**Plain:** The screen you see while the game gets the next area ready, often with a progress bar or hints.
**Simple:** A theatre curtain stays closed with music playing while the stage crew changes the set.

### hard and soft asset references
**Meaning:** Two ways for one asset to point at another: a hard reference loads the target automatically together with the owner, while a soft reference stores only a path or ID and loads the target later on demand, controlling memory and load times.
**Usage:** "That widget hard-references every skin in the game; make them soft references and load on hover."
**Related:** asset dependency graph (asset dependency map), asset streaming (async loading), reference viewer
**Plain:** Either a link that always brings the other file along, or a note saying where to find it later only if needed.
**Simple:** Carrying a book in your bag versus just writing down its library shelf number.

### pak file mounting (archive mounting)
**Meaning:** Attaching a packed archive of assets to the engine's virtual file system at runtime, so its files become loadable as if installed, which is used for DLC, patches and mods with priority rules for overriding files.
**Usage:** "Mount the DLC pak at a higher priority so its patched textures override the base ones."
**Related:** virtual file system (VFS), asset packaging (bundling, pak), DLC
**Plain:** Plugging a bundle of game files into the game while it runs, so the game can use them as if they had always been there.
**Simple:** Like slotting a new cartridge into a console; its contents just appear in the menu.

### GPU decompression (GDeflate, GPU Zstandard)
**Meaning:** Unpacking compressed asset data with compute shaders on the graphics card instead of on CPU cores. DirectStorage supports it with the GDeflate format and, since version 1.4, Zstandard. It frees the CPU, but competes with rendering for GPU time.
**Usage:** "Move texture streaming to GPU decompression, the CPU is pegged at 90 percent while we cross a zone border."
**Related:** asset streaming, async IO, async compute, asset packaging
**Plain:** Letting the graphics card unpack compressed game files instead of the main processor. That speeds up loading but uses some of the power needed for drawing.
**Simple:** The kitchen is swamped, so the big team in the dining hall unpacks the delivery crates.

### Oodle (Kraken, Oodle Texture)
**Meaning:** A family of commercial compression libraries for games, made by RAD Game Tools, now part of Epic Games. Kraken is its general codec with very fast decoding, and Oodle Texture encodes textures so that they compress better afterwards.
**Usage:** "Switching the pak files from zlib to Oodle Kraken cut both the download and the load time."
**Related:** asset packaging, texture compression blocks, GPU decompression, pak file mounting
**Plain:** A set of tools that shrinks game files and unpacks them again very quickly. Many games use it to reduce downloads and loading times.
**Simple:** A vacuum bag for winter clothes that also pops open instantly when you need the coat.

### Zen Storage Server (Zenserver, Unreal Zen)
**Meaning:** Unreal Engine's storage service for derived data and cooked output. It can run locally or as a shared server for a team, and can stream cooked data to a target device instead of copying loose files.
**Usage:** "Point the team at the shared Zen Storage Server so nobody recompiles the same shaders."
**Related:** derived data, asset cook, incremental cooking, cook on the fly
**Plain:** A storage service that keeps prepared game data ready for the whole team. Work that one computer has already done does not need to be repeated.
**Simple:** One colleague chops the vegetables once, and everyone cooks from the same fridge.

### virtual assets (content virtualization, asset virtualization)
**Meaning:** Keeping only the small metadata part of an asset in the synced file while its large source data stays in shared storage and is fetched on demand. Syncs get much faster, but the editor depends on that storage being reachable.
**Usage:** "With virtual assets a fresh sync takes minutes, because the raw texture data stays on the server until someone needs it."
**Related:** asset metadata, bulk data, derived data, asset database
**Plain:** Team members download only small descriptions of large files. The heavy content is fetched later, and only if someone really needs it.
**Simple:** A library catalogue at home; the actual book is brought from the archive when you request it.

### cook on the fly (cook by the book)
**Meaning:** Converting assets for the target platform only when the running game asks for them, served from a development machine. The opposite, cooking by the book, prepares everything before launch and is used for shipping builds.
**Usage:** "Use cook on the fly while you tune this level, a full cook takes an hour."
**Related:** asset cook, incremental cooking, Zen Storage Server, build variants
**Plain:** Preparing game files at the moment the game asks for them, instead of preparing all of them first. It is handy for testing but not for the finished product.
**Simple:** A sandwich shop making each order fresh, compared with a caterer who prepares every tray the night before.

### load-in-place (in-place loading, memory-ready format)
**Meaning:** Storing cooked data in exactly the layout the game uses in memory, so loading is one large read plus some pointer fixing. It is very fast, but the files are tied to one platform and one version of the code.
**Usage:** "The mesh format is load-in-place, so there is no per-vertex parsing at runtime."
**Related:** asset serialization format, pointer fixup, asset cook, endianness and portable formats
**Plain:** Files are saved in the same form the running game needs. They can be used almost immediately after reading, without translation.
**Simple:** A ready-assembled wardrobe carried into the room, instead of a flat pack you must build.

### pointer fixup (pointer patching, offset-to-pointer conversion)
**Meaning:** Converting offsets stored in a loaded data blob into real memory addresses once the blob's location is known. Using relative pointers instead avoids this step.
**Usage:** "The crash is in pointer fixup: the material table offset is stale because we changed the struct."
**Related:** load-in-place, asset serialization format, virtual memory, alignment
**Plain:** Saved data cannot know where it will end up in memory, so it stores distances instead of addresses. After loading, those are turned into real locations.
**Simple:** A note says "three doors to the left"; only when you stand in the street do you know the house number.

### bulk data (bulk payload)
**Meaning:** The large raw part of an asset, such as texture mips, vertex buffers or audio samples, stored apart from its small header. The engine can load the header at once and stream the payload later.
**Usage:** "Keep the top mips in separate bulk data so opening the menu doesn't pull 200 MB."
**Related:** asset metadata, texture streaming pool, asset streaming, virtual assets
**Plain:** The big, heavy part of a game file, kept separate from its short description. The game can read the description first and fetch the rest when needed.
**Simple:** The label on a moving box can be read in a second, while the heavy contents stay in the van.

### import settings (import presets, import rules)
**Meaning:** Per-asset or per-folder options that control how a source file is converted, such as compression, scale, color space or mesh LODs. Presets and automatic rules keep them consistent across thousands of files.
**Usage:** "The normal maps look wrong because the import settings still treat them as sRGB."
**Related:** asset import, asset hooks, asset metadata, asset validation
**Plain:** Options that tell the game editor how to convert a file when it comes in. Shared rules make sure similar files are treated the same way.
**Simple:** Washing instructions on a label: the same machine, but wool and towels need different programs.

### source asset vs runtime asset (source data, runtime data)
**Meaning:** The distinction between the editable file an artist works in and the optimized version the game loads. Only the source must be kept safe, because runtime data can always be rebuilt from it.
**Usage:** "Don't edit the runtime asset, change the source file and reimport."
**Related:** asset import, asset cook, intermediate format, derived data
**Plain:** Artists edit one version of a file, and the game uses another, smaller version made from it. The second can be recreated at any time from the first.
**Simple:** The film negative and the printed photo: you can reprint the photo, but not the negative.

### asset stripping (unused asset stripping)
**Meaning:** Leaving assets and code out of a build when nothing reachable from the shipped levels references them. Content loaded only by a name built at runtime can be stripped by mistake.
**Usage:** "The boss music is missing on device because asset stripping saw no reference to it."
**Related:** asset dependency tracking, asset packaging, hard and soft asset references, reference viewer
**Plain:** Files that the finished game never uses are left out to save space. Something loaded in an unusual way can be left out by accident.
**Simple:** Packing a suitcase from a list: whatever isn't on the list stays home, even if you forgot to write it down.

### size map (asset size audit)
**Meaning:** A breakdown of how much disk space or memory each asset and its dependencies take, often drawn as nested boxes. It quickly shows a small object that drags in hundreds of megabytes.
**Usage:** "The size map shows the main menu keeps three full character sets loaded."
**Related:** asset dependency tracking, memory budget, reference viewer, hard and soft asset references
**Plain:** A report that shows which game files use the most space, including everything they pull in with them.
**Simple:** Checking a phone bill line by line and finding one forgotten subscription that costs more than all calls.

### serialization version upgrade (custom version, asset upgrade path)
**Meaning:** Writing a format version into saved assets and keeping code that converts older versions when they are loaded. Without it, changing a data structure breaks every file saved before.
**Usage:** "Bump the version and add an upgrade path, otherwise all old prefabs lose their damage values."
**Related:** asset serialization format, content versioning, type-tagged serialization, reflection-based serialization
**Plain:** Files carry a number that says which version of the format they use. New software can then translate old files instead of failing on them.
**Simple:** A bank that still accepts old notes and swaps them for new ones at the counter.

### FlatBuffers (schema-based binary format)
**Meaning:** An open-source serialization library where a schema generates code that reads fields directly from the binary buffer, with no separate parsing step. It suits game data that must load fast and still allow new fields.
**Usage:** "Item definitions are FlatBuffers, so we just map the file and read."
**Related:** asset serialization format, load-in-place, reflection-based serialization, memory-mapped file
**Plain:** A way to store data so a program can read single values straight from the file, without converting the whole file first.
**Simple:** A phone book you can open at the right page, instead of having to retype it before use.

### Assimp (Open Asset Import Library)
**Meaning:** An open-source C++ library that reads many 3D file formats into one common scene structure. Popular in custom engines and tools, while shipped games usually load their own cooked format instead.
**Usage:** "Use Assimp in the converter only, the runtime should never see an FBX file."
**Related:** asset import, intermediate format, source asset vs runtime asset, asset cook
**Plain:** A free building block that lets programs open many kinds of 3D model files in the same way.
**Simple:** A universal travel adapter: many plug shapes go in, one familiar socket comes out.

### asset
**Meaning:** Any piece of content the engine loads as a unit, such as a mesh, texture, sound, material, animation or level. It has an identity that other data references, and usually an editable source file plus a processed runtime form.
**Usage:** "The build is failing because one asset still points at a texture we deleted."
**Related:** asset pipeline (content pipeline), asset database (asset registry, catalog), GUID (globally unique identifier), source asset vs runtime asset (source data, runtime data)
**Plain:** Any file of content used in a game, such as a picture, a sound or a 3D model.
**Simple:** Like the props, costumes and recordings of a theater show, each stored separately and fetched when a scene needs it.

### asset pipeline (content pipeline)
**Meaning:** The chain of tools that turns files from artists and designers into data the engine can load quickly: import, validation, conversion, cooking per platform and packaging. It tracks dependencies so only changed content is processed again.
**Usage:** "The pipeline takes an hour because one shader change recooks every material."
**Related:** asset import, asset cook (cooking), asset packaging (bundling, pak), incremental cooking (cook cache)
**Plain:** The automatic steps that turn what artists make into files the game can use.
**Simple:** Like turning handwritten manuscripts into printed books: check, format, print and box them, the same way every time.

### serialization
**Meaning:** Turning engine objects into a stream of data, binary or text, that can be stored or sent and later rebuilt. Levels, assets, saves and network messages rely on it, so formats need versioning as classes change.
**Usage:** "Bump the version in the serialization code, or old saves will read the new field as garbage."
**Related:** deserialization (loading objects), asset serialization format, serialization version upgrade (custom version, asset upgrade path)
**Plain:** Writing things from the game's memory into a form that can be saved to a file or sent to another computer.
**Simple:** Taking a built model apart and writing assembly instructions so it can be rebuilt exactly somewhere else.

### deserialization (loading objects)
**Meaning:** Rebuilding live objects from stored data: reading fields, creating instances and reconnecting references. It is often a large part of load time, so engines use compact layouts, batch allocation and in-place loading to cut the work.
**Usage:** "Most of the level load is deserialization on one thread, not disk reads."
**Related:** serialization, load-in-place (in-place loading, memory-ready format), pointer fixup (pointer patching, offset-to-pointer conversion), load time
**Plain:** Reading a saved file and turning it back into the working things inside the game.
**Simple:** Using your packing list and photos to set up a room again after a move. With many boxes, this takes a while.

### reimport
**Meaning:** Running import again on an existing asset after its source file or import settings changed. The asset keeps its identity so references survive, while derived data is rebuilt.
**Usage:** "I fixed the UVs in Blender, just reimport the model."
**Related:** asset import, import settings (import presets, import rules), hot reload (live reload), GUID (globally unique identifier)
**Plain:** Bringing a changed file into the game's tools again so the game shows the new version.
**Simple:** Replacing the photo inside a frame: the frame stays on the same spot on the wall.

### glTF (GL Transmission Format, .glb)
**Meaning:** An open 3D asset format from the Khronos Group for meshes, materials, skeletons, animations and scenes. The .gltf form is JSON with external or embedded data, and .glb packs it into one binary file that engines and tools import.
**Usage:** "Export as glb so the textures travel inside the file."
**Related:** FBX (Filmbox), OBJ file (Wavefront OBJ), OpenUSD (Universal Scene Description, USD), asset import
**Plain:** A widely supported, openly documented file type for 3D models, including their colors and movements.
**Simple:** Like PDF for documents: one common format that many different programs can read.

### FBX (Filmbox)
**Meaning:** A proprietary 3D exchange format owned by Autodesk, widely used to move meshes, skeletons and animation from modeling tools into engines. Differences in units, axis direction and exporter versions often need fixing at import.
**Usage:** "The FBX came in a hundred times too big, check the export units."
**Related:** glTF (GL Transmission Format, .glb), asset import, digital content creation tool (DCC, Blender, Maya)
**Plain:** A common file type for moving 3D characters and their animations from art programs into a game.
**Simple:** A shipping crate for a model and its moves, though sender and receiver sometimes disagree on which way is up.

### OpenUSD (Universal Scene Description, USD)
**Meaning:** An open framework and file format for describing large 3D scenes in composable layers, with references, variants and overrides. Engines import it so several tools and artists can contribute to one world without overwriting each other.
**Usage:** "Lighting works in its own USD layer on top of the layout file."
**Related:** glTF (GL Transmission Format, .glb), scene graph, digital content creation tool (DCC, Blender, Maya)
**Plain:** A shared way to describe big 3D scenes so different programs and people can work on the same one.
**Simple:** Stacked transparent sheets: one person draws the buildings, another adds lights on top without touching the drawing below.

### OBJ file (Wavefront OBJ)
**Meaning:** A simple text format for static geometry, listing vertex positions, texture coordinates, normals and faces, with materials in a companion MTL file. It has no skeletons or animation, so engines use it for basic meshes and tests.
**Usage:** "For the renderer demo an OBJ loader is enough, we don't need animation yet."
**Related:** glTF (GL Transmission Format, .glb), FBX (Filmbox), buffer object (vertex/index buffers)
**Plain:** An old and very simple file type for the shape of a 3D object. It cannot store movement.
**Simple:** A list of dots in space and which dots to connect into surfaces, readable in any text editor.

### digital content creation tool (DCC, Blender, Maya)
**Meaning:** A program such as Blender or Maya where artists build models, rigs and animations before they reach the engine. Pipelines often add export scripts and live links to it so the handover stays consistent.
**Usage:** "Fix it in the DCC, otherwise the next reimport wipes your change."
**Related:** asset pipeline (content pipeline), asset import, source asset vs runtime asset (source data, runtime data)
**Plain:** The art program where 3D characters and objects are made before being put into a game.
**Simple:** The workshop where furniture is built, as opposed to the room where it is later arranged.

### KTX2 and Basis Universal
**Meaning:** KTX2 is a Khronos texture container. Basis Universal is a supercompressed texture codec, often stored in KTX2, that is transcoded on the device into a block format its GPU supports, so one file serves different hardware.
**Usage:** "Ship the textures as KTX2 with Basis and transcode to BC or ASTC at load."
**Related:** texture compression blocks (BC, ASTC), texture formats (compressed formats), glTF (GL Transmission Format, .glb)
**Plain:** A way to store game images in one small file that can be quickly converted into whatever the device's graphics chip understands.
**Simple:** Frozen dough that any local bakery can finish into the bread shape its oven handles best.

### downloadable content packaging (DLC pak)
**Meaning:** Building added content into separate archives that the engine mounts when present. The pack may reference base game assets but the base must run without it, and versions and ownership checks decide what gets loaded.
**Usage:** "The DLC pak accidentally contains copies of base textures, which doubles its size."
**Related:** pak file mounting (archive mounting), chunking (asset chunks), duplicate asset in bundles (asset duplication), patching (delta patch, binary diff)
**Plain:** Putting extra levels or items into their own file that players add to the game later. DLC means downloadable content.
**Simple:** An expansion box for a board game: it plugs into the original, which still plays fine alone.

### patching (delta patch, binary diff)
**Meaning:** Updating installed games by sending only what changed. Tools compare old and new builds at file or block level, and the client rebuilds the new files from its old data plus the differences.
**Usage:** "The patch should be 200 MB, check why the delta tool thinks every pak changed."
**Related:** patch size blowup (patch-friendly layout), CRC and checksum for assets (content hash), deterministic cooking
**Plain:** An update that downloads only the changed parts instead of the whole game again.
**Simple:** Correcting a printed manual by mailing replacement pages rather than a new book.

### patch size blowup (patch-friendly layout)
**Meaning:** A small content change producing a huge update because data moved, was reordered or was compressed as one block. A patch-friendly layout keeps stable order, compresses in independent blocks and groups files that change together.
**Usage:** "One renamed asset reshuffled the whole pak, classic patch size blowup."
**Related:** patching (delta patch, binary diff), deterministic cooking, chunking (asset chunks)
**Plain:** A tiny fix turns into an enormous download because the game files got rearranged.
**Simple:** Adding one line at the start of a book shifts every later page, so all of them need reprinting.

### install size (disk footprint)
**Meaning:** The storage the game occupies once installed, plus any temporary room patching needs. Textures, audio, video and duplicated data usually dominate, and teams reduce it through compression, stripping unused content and optional packs.
**Usage:** "Moving the voice-overs to optional packs cut the install size a lot."
**Related:** size map (asset size audit), asset stripping (unused asset stripping), lossless compression in packs (LZ4, zstd)
**Plain:** How much space the game takes up on your drive.
**Simple:** A suitcase fills mostly with bulky coats, not socks. In games the bulky items are images and sound.

### load time
**Meaning:** The wait from requesting a level or the game until it is playable. It adds up disk reads, decompression, object creation, initialization and shader setup, so you profile it before deciding what to speed up.
**Usage:** "We halved load time by doing decompression on worker threads."
**Related:** loading screen, asset streaming (async loading), deserialization (loading objects), preloading (asset warmup)
**Plain:** How long you wait before you can play.
**Simple:** Opening a shop in the morning: unlock, unpack deliveries, set up shelves. Any of these can be the slow step.

### synchronous load (blocking load)
**Meaning:** Loading an asset right away on the calling thread, which waits until it's finished. During gameplay it often causes a visible hitch, so engines prefer asynchronous requests and warn about blocking loads.
**Usage:** "Opening the inventory does a synchronous load of every icon, that's your stutter."
**Related:** asset streaming (async loading), preloading (asset warmup), frame hitch (stutter, spike), hard and soft asset references
**Plain:** The game stops everything until a file has been fetched, which can make the picture freeze briefly.
**Simple:** A cashier who leaves to get an item from the storeroom while the whole line stands still.

### preloading (asset warmup)
**Meaning:** Loading and preparing content before it is first needed, including disk reads, GPU uploads and compiling pipeline states. It trades longer load screens and more memory for smoother play.
**Usage:** "Preload the boss effects in the corridor before the arena."
**Related:** synchronous load (blocking load), priority loading (loading queue), pipeline cache, object pooling (entity reuse)
**Plain:** Getting things ready ahead of time so the game doesn't stutter when they first appear.
**Simple:** Laying out all ingredients before you start cooking, so you don't search the cupboard while the pan burns.

### asset reference counting (asset handle)
**Meaning:** Keeping a count of the users of each loaded asset, usually through handles. Taking a handle raises the count and releasing it lowers it, and at zero the asset may be unloaded or kept in a cache.
**Usage:** "That texture never unloads because something forgot to release its handle."
**Related:** asset manager (runtime resource cache), asset lifecycle states, leak detection, eviction (LRU eviction)
**Plain:** The game keeps track of how many things are using a file and only throws it out of memory when nothing needs it.
**Simple:** The last person to leave a room turns off the light.

### missing asset fallback (pink material, error model)
**Meaning:** A deliberately obvious substitute the engine shows when content fails to load or compile, such as a bright pink material or an error model. It keeps the game running and makes the problem easy to spot.
**Usage:** "Half the level is pink, the shaders didn't make it into the build."
**Related:** broken reference (missing script, missing asset), placeholder asset (greybox, dev texture), engine error handling (error policy)
**Plain:** When the game can't find something, it shows a loud stand-in so people notice instead of crashing.
**Simple:** A bright sticker on an empty shop shelf saying an item is missing is hard to overlook.

### placeholder asset (greybox, dev texture)
**Meaning:** Temporary content used while the real art or sound isn't ready, such as plain boxes, grid textures or rough voice lines. It lets gameplay, scale and memory paths be tested early and should be marked so it doesn't ship.
**Usage:** "Greybox the whole arena first, art comes after the layout plays well."
**Related:** missing asset fallback (pink material, error model), asset validation (content validation), asset naming convention (prefixes)
**Plain:** Rough stand-in pictures, shapes or sounds used until the finished ones exist.
**Simple:** Arranging cardboard boxes where the furniture will go to check that the room works.

### asset naming convention (prefixes)
**Meaning:** Agreed rules for asset names and folders, such as a prefix for the type (T_ for textures, SM_ for static meshes). Consistent names help people search and let pipeline scripts apply settings and checks automatically.
**Usage:** "Rename it with the T_ prefix or the validator will reject the commit."
**Related:** asset validation (content validation), import settings (import presets, import rules), asset browser, redirectors (rename handling)
**Plain:** A shared rule for naming files so everyone, including the tools, knows what each one is.
**Simple:** Labeling kitchen jars the same way so anyone can find the flour without opening each one.

### broken reference (missing script, missing asset)
**Meaning:** A link in a scene or asset whose target can't be resolved because it was deleted, moved without updating IDs or left out of the build. It shows up as missing components, empty fields or fallback content.
**Usage:** "Someone moved the file outside the editor and now every prefab has a broken reference."
**Related:** redirectors (rename handling), GUID (globally unique identifier), asset dependency tracking, missing asset fallback (pink material, error model)
**Plain:** Something in the game points to a file that is no longer where it expects it.
**Simple:** A contact in your phone with an old number: the name is there, but the call goes nowhere.

### duplicate asset in bundles (asset duplication)
**Meaning:** The same asset being copied into several bundles because each depends on it and it isn't assigned to a shared one. It inflates download size and can load two copies into memory.
**Usage:** "The build report shows this font in six bundles, move it into a shared one."
**Related:** asset packaging (bundling, pak), asset dependency tracking, install size (disk footprint), size map (asset size audit)
**Plain:** One picture or sound gets packed more than once by accident, wasting space.
**Simple:** Every family member packs their own big tube of toothpaste for the same holiday.

### DirectStorage (Microsoft DirectStorage)
**Meaning:** A Microsoft API for reading many game files quickly from fast drives, with batched requests and low CPU overhead. It can also decompress data on the GPU, which suits streaming textures and geometry.
**Usage:** "With DirectStorage we queue thousands of small reads without drowning the CPU."
**Related:** NVMe SSD streaming, GPU decompression (GDeflate, GPU Zstandard), async IO (background loading)
**Plain:** A Windows and Xbox feature that lets games load data from fast drives with much less work for the main processor.
**Simple:** Sending one truck with a full order list instead of making a separate trip for every parcel.

### NVMe SSD streaming
**Meaning:** Designing asset loading around fast solid-state drives: many parallel reads of small compressed pieces, pulled in just before they're needed. It allows larger, denser worlds with less memory spent on data kept just in case.
**Usage:** "This design assumes NVMe streaming, on a hard drive the textures pop in late."
**Related:** DirectStorage (Microsoft DirectStorage), asset streaming (async loading), texture streaming pool, level streaming
**Plain:** Using very fast storage to fetch parts of the game world while you move, instead of loading it all up front.
**Simple:** With a bookshelf right beside your desk, you grab books as you need them and keep the desk clear.

### lossless compression in packs (LZ4, zstd)
**Meaning:** Compressing packaged data in blocks so it restores exactly. LZ4 decompresses very fast with a modest ratio, while zstd usually shrinks more at a higher CPU cost, so the choice weighs drive speed against processor time.
**Usage:** "Use LZ4 for stuff we stream mid-game and zstd for the rest of the pak."
**Related:** Oodle (Kraken, Oodle Texture), asset packaging (bundling, pak), load time, install size (disk footprint)
**Plain:** Squeezing game files smaller without losing anything, then unsqueezing them when needed.
**Simple:** A vacuum bag shrinks your duvet, and when you open it you get the same duvet back.

### sRGB texture flag (linear data texture)
**Meaning:** A per-texture setting that tells the GPU whether to convert sampled values from sRGB to linear. Color images usually need it on, while data such as normal maps and roughness must stay off, or lighting comes out wrong.
**Usage:** "The metal looks off because sRGB is still ticked on the roughness map."
**Related:** color space (gamma, scRGB), import settings (import presets, import rules), texture formats (compressed formats)
**Plain:** A switch that says whether an image holds colors or plain numbers. The wrong choice makes things look washed out or too dark.
**Simple:** Reading a temperature as Fahrenheit when it was written in Celsius: same number, wrong result.

### Git LFS and Perforce for assets (large file versioning)
**Meaning:** Ways to version big binary game files. Git LFS keeps small pointers in the repository and the content on a separate server, while Perforce is a centralized system often chosen for huge projects. Both can lock files.
**Usage:** "Add the psd files to LFS before anyone commits them straight into history."
**Related:** file locking (exclusive checkout), source-control-friendly assets, editor source control integration (file checkout in editor)
**Plain:** Tools for keeping the history of large art and sound files without making the project painfully slow.
**Simple:** A coat check: you carry a small ticket, and the heavy coat waits in the back until you ask.

### file locking (exclusive checkout)
**Meaning:** Reserving a binary asset such as a level or model so only one person can change it until they submit or release it. It prevents conflicting edits that version control can't merge.
**Usage:** "Check out the map before editing, or you'll lose your work when someone else submits first."
**Related:** Git LFS and Perforce for assets (large file versioning), multi-user editing (collaborative editing, concurrent level editing), source-control-friendly assets
**Plain:** Marking a file as taken so two people don't change it at the same time and overwrite each other.
**Simple:** Putting your name on the only copy of a costume so nobody else alters it meanwhile.

### CRC and checksum for assets (content hash)
**Meaning:** A number computed from a file's bytes, used to detect damage and changes. A CRC is cheap and catches accidental corruption, while stronger hashes identify content for caching and patching.
**Usage:** "The loader says the checksum doesn't match, that download got corrupted."
**Related:** manifest file, patching (delta patch, binary diff), derived data, pak encryption and signing
**Plain:** A short fingerprint calculated from a file. If the fingerprint differs, the file has changed or is damaged. CRC means cyclic redundancy check.
**Simple:** Counting the puzzle pieces and getting 999 instead of 1000 tells you something is wrong.

### pak encryption and signing
**Meaning:** Protecting packaged content by encrypting it against casual extraction and signing it so the game detects tampering. The key to read the data must be on the player's machine, so this raises effort but can't guarantee secrecy.
**Usage:** "Signing stops modified paks from loading, but don't count on encryption to hide the ending."
**Related:** pak file mounting (archive mounting), CRC and checksum for assets (content hash), asset packaging (bundling, pak)
**Plain:** Scrambling and sealing game files so they are harder to peek into or change unnoticed.
**Simple:** A sealed envelope slows down snoopers and shows if someone opened it, but a determined reader can still get in.
