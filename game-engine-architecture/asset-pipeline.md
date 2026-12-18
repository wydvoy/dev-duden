### asset import
**Meaning:** The first pipeline stage converting source files (FBX, PSD, WAV) into the engine's intermediate representation with per-type importers.
**Usage:** "The asset import stage reads the FBX and writes our intermediate mesh format."
**Related:** asset cook, intermediate format, asset database, derived data

### asset cook (cooking)
**Meaning:** Transforming imported assets into final platform-ready form (compressed textures, baked lightmaps, packed meshes) for packaging.
**Usage:** "Cook runs overnight and produces the shipping texture formats."
**Related:** asset import, asset packaging, build variants, cook cache

### asset packaging (bundling, pak)
**Meaning:** Collecting cooked assets into container files (paks, bundles) with a manifest for fast mounting and selective loading.
**Usage:** "Packaging writes assets.pak plus a manifest the loader mounts at startup."
**Related:** pak layout, asset cook, manifest file, chunking

### intermediate format
**Meaning:** A engine-neutral representation assets are normalized into before per-platform cooking, isolating importers from platform concerns.
**Usage:** "Every importer targets the intermediate format so cooks stay platform-agnostic."
**Related:** asset import, asset cook, asset database, serialization

### asset database (asset registry, catalog)
**Meaning:** The indexed store of all assets with metadata, dependencies and versions, enabling query, validation and incremental cook.
**Usage:** "The asset database knows every mesh, its source hash and its dependents."
**Related:** GUID, asset dependency tracking, cook cache, incremental cooking

### GUID (globally unique identifier)
**Meaning:** A unique identifier assigned to an asset so references can survive renames and moves. A GUID can remain stable when the asset's content changes, unlike a hash of the content.
**Usage:** "The scene still finds the renamed texture because we kept its GUID."
**Related:** asset database, redirectors, asset dependency tracking, manifest file

### asset dependency tracking
**Meaning:** Recording which assets reference which so changes recook only affected derived data and packages.
**Usage:** "Dependency tracking recooks just the material when its texture changes."
**Related:** GUID, incremental cooking, cook cache, asset database

### incremental cooking (cook cache)
**Meaning:** Skipping assets whose source hash is unchanged since the last cook, making rebuilds proportional to edits.
**Usage:** "Incremental cooking finished the level rebuild in forty seconds."
**Related:** cook cache, asset dependency tracking, asset cook, build automation

### deterministic cooking
**Meaning:** Producing byte-identical cooked output for identical inputs, enabling caching, diffing and reproducible builds.
**Usage:** "Deterministic cooking lets us cache cooked assets by content hash."
**Related:** incremental cooking, cook cache, build automation, serialization

### hot reload (live reload)
**Meaning:** Updating assets or code in a running editor/game without restart, so changes appear immediately.
**Usage:** "Hot reload repainted the material the moment we saved the texture."
**Related:** asset pipeline, cvar, script hot reload, editor tools

### asset streaming (async loading)
**Meaning:** Loading assets in the background as they're needed during play, with priority queues so visible content arrives first.
**Usage:** "Asset streaming prefetches the next zone while the current one is on screen."
**Related:** level streaming, streaming memory, async IO, priority loading

### priority loading (loading queue)
**Meaning:** Ordering asset loads by urgency (current scene first, distant content later) to smooth memory and IO during play.
**Usage:** "The loading queue puts visible-zone textures at the head."
**Related:** asset streaming, streaming memory, level streaming, async IO

### async IO (background loading)
**Meaning:** Reading asset files on worker threads or with overlapped IO so the frame never blocks on disk.
**Usage:** "Async IO keeps the frame time flat while the level streams in."
**Related:** asset streaming, priority loading, streaming memory, fiber job

### build variants (platform variants)
**Meaning:** Per-target cooked outputs (texture formats, shader models, resolution scales) generated from one set of source assets.
**Usage:** "Build variants give PC the BC formats and mobile the ASTC ones."
**Related:** asset cook, texture formats, build automation, pak layout

### texture formats (compressed formats)
**Meaning:** GPU-compressed pixel encodings (BC/DXT for PC, ASTC/ETC for mobile) chosen per platform for size/quality balance.
**Usage:** "Pick BC7 for PC albedo and keep BC1 for the UI atlas."
**Related:** build variants, asset cook, mipmap generation, derived data

### texture compression blocks (BC, ASTC)
**Meaning:** Fixed-size compressed texture blocks (4x4 or 6x6 pixels) enabling efficient GPU sampling and streaming of mip levels.
**Usage:** "ASTC blocks let us stream mip chains independently."
**Related:** texture formats, mipmap generation, asset packaging, streaming memory

### mipmap generation (asset side)
**Meaning:** Precomputing downsampled texture chains at cook time so runtime sampling stays cache-friendly and aliasing-free.
**Usage:** "Mipmap generation runs during import, before the texture is packaged."
**Related:** texture formats, derived data, asset cook, spatial culling

### mesh compression (quantization)
**Meaning:** Storing vertex data in reduced-precision or encoded form (quantized positions, octahedral normals) to shrink memory and IO.
**Usage:** "Mesh compression quantized positions to 16-bit and cut the mesh pak by half."
**Related:** asset cook, derived data, build variants, asset packaging

### curve compression
**Meaning:** Encoding animation curves with error-bounded simplification or codecs so skeletal data stays small without visible drift.
**Usage:** "Curve compression trimmed the animation pak with no visible pose error."
**Related:** asset cook, skeletal hierarchy, derived data, asset packaging

### physics cooking (collision baking)
**Meaning:** Converting source meshes into collision representations (convex hulls, trimeshes, simplification) at cook time.
**Usage:** "Physics cooking hulls the static meshes during the level cook."
**Related:** asset cook, derived data, spatial culling, build variants

### derived data
**Meaning:** Assets computed from source assets (mipmaps, tangents, lightmaps, collision) regenerated when their source changes.
**Usage:** "Derived data includes tangents and mipmaps, both rebuilt on import."
**Related:** asset import, mipmap generation, asset dependency tracking, cook cache

### asset validation (content validation)
**Meaning:** Rules checking imported assets for errors (missing UVs, bad scales, unsupported formats) reported before packaging.
**Usage:** "Asset validation failed the build on the mesh with inverted normals."
**Related:** asset import, asset database, build automation, error list

### manifest file
**Meaning:** A metadata file listing packaged assets, offsets and hashes so the loader can mount and seek without scanning.
**Usage:** "The manifest tells the loader where each asset lives inside the pak."
**Related:** asset packaging, GUID, pak layout, asset database

### redirectors (rename handling)
**Meaning:** Mapping records that keep old asset references valid after a file is renamed or moved, resolved at load time.
**Usage:** "The redirector maps the old material path to its new GUID."
**Related:** GUID, asset database, asset dependency tracking, serialization

### cook on save
**Meaning:** Automatically recooking an asset when its source file is saved, keeping the editor's packaged view current.
**Usage:** "Cook on save rebuilt the texture the instant the artist hit save."
**Related:** hot reload, incremental cooking, asset import, editor tools

### batch cooking (command-line cook)
**Meaning:** Running the cook stage headlessly from the command line for build servers and content pipelines.
**Usage:** "The nightlies run a batch cook over every map before packaging."
**Related:** build automation, asset cook, command-line build tooling, cook cache

### asset serialization format
**Meaning:** The on-disk encoding of assets (binary, tagged, or text) balancing load speed, size and human editability.
**Usage:** "We ship binary assets for speed and keep text for config-ish data."
**Related:** type-tagged serialization, intermediate format, endianness, reflection-based serialization

### type-tagged serialization
**Meaning:** Encoding values with type tags so heterogeneous data (variants, tagged unions) round-trips without a schema per field.
**Usage:** "Type-tagged serialization lets the material editor store mixed property types."
**Related:** asset serialization format, reflection-based serialization, intermediate format, GUID

### reflection-based serialization
**Meaning:** Deriving serialization from reflected type metadata so adding a field needs no manual pack/unpack code.
**Usage:** "Reflection-based serialization auto-saves every marked property."
**Related:** type-tagged serialization, property grid, asset database, scripting-plugins

### endianness and portable formats
**Meaning:** Choosing byte order and fixed-width encodings so assets read identically on any PC architecture.
**Usage:** "Store everything little-endian; the loader byteswaps if it ever matters."
**Related:** asset serialization format, intermediate format, build variants

### texture atlas (packing)
**Meaning:** Combining several small textures into one larger image at cook time to reduce bind count and improve cache use.
**Usage:** "Texture atlas packing merged the UI icons into a single page."
**Related:** asset packaging, build variants, bindless rendering, derived data

### asset lifecycle states
**Meaning:** The stages an asset passes through (source, imported, intermediate, cooked, packaged) each with its own validity rules.
**Usage:** "The asset lifecycle state machine blocks packaging until cook finishes."
**Related:** asset import, asset cook, asset packaging, asset database

### asset hooks (import hooks)
**Meaning:** User-supplied callbacks that run during import to customize processing per asset type or folder.
**Usage:** "An import hook auto-generates LODs for every FBX in the props folder."
**Related:** asset import, batch cooking, editor tools, derived data

### chunking (asset chunks)
**Meaning:** Grouping assets into loadable units aligned with streaming boundaries so zones load together efficiently.
**Usage:** "Chunking aligns pak entries with level zones for sequential reads."
**Related:** pak layout, level streaming, asset packaging, async IO

### content versioning
**Meaning:** Tracking versions or revisions of assets so cooks, caches and compatibility checks know what changed and when.
**Usage:** "Content versioning invalidates only the cooked assets whose source bumped."
**Related:** asset database, incremental cooking, GUID, cook cache

### source-control-friendly assets
**Meaning:** Choosing asset formats and layouts (deterministic binaries, text sidecars) that diff, merge and review well in version control.
**Usage:** "Source-control-friendly assets keep merge conflicts to real content edits."
**Related:** asset serialization format, type-tagged serialization, deterministic cooking, asset metadata

### cook progress reporting
**Meaning:** Reporting progress, counts and ETA during cooking so editors and CI surfaces can show status and catch stalls.
**Usage:** "Cook progress reporting streams per-map status to the build dashboard."
**Related:** asset cook, batch cooking, build automation, error list

### asset metadata (sidecar metadata)
**Meaning:** Metadata stored alongside assets (import settings, tags, thumbnails) separating descriptive data from payload.
**Usage:** "Asset metadata carries the thumbnail and import options next to the mesh."
**Related:** asset database, asset thumbnails, GUID, asset browser

### texture streaming pool
**Meaning:** A bounded pool of mip levels streamed in and out by demand and distance, keeping texture residency within budget.
**Usage:** "The texture streaming pool evicts far mip chains when the zone changes."
**Related:** streaming memory, mipmap generation, memory budget, level streaming

### audio compression formats
**Meaning:** Codec choices for audio assets (ADPCM for cheap decoding, Vorbis or Opus for density) picked per platform and use.
**Usage:** "Audio compression formats use Opus for music and ADPCM for short SFX."
**Related:** asset cook, build variants, streaming memory, asset packaging

### asset LODs
**Meaning:** Pre-generated detail levels for meshes and textures selected at runtime by distance or importance.
**Usage:** "Asset LODs swap the hero prop to a cheaper mesh beyond thirty meters."
**Related:** level of detail, mipmap generation, derived data, spatial culling

### dependency cycles
**Meaning:** Circular asset references that block ordering and cooking, detected and broken with redirectors or explicit splits.
**Usage:** "Dependency cycle detection flagged the material that references its own texture."
**Related:** asset dependency tracking, GUID, redirectors, asset database