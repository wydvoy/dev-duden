# Asset Format Conversion

Terms for moving game data (textures, models, audio, archives) between original and host formats.

### container formats (archive formats)
**Meaning:** Package formats that bundle many files into one, such as WAD, PAK or proprietary archives. Ports must read the original containers or repack into host-friendly ones.
**Usage:** "Container formats differ per game generation, so the converter handles several."
**Related:** asset package format, archive extraction, asset repacking, file format versioning

### asset package format (package layout)
**Meaning:** The internal structure of a package: tables of contents, offsets, alignment and naming. Decoding the table is prerequisite to reading anything inside.
**Usage:** "Asset package format uses an offset table we parse before extraction."
**Related:** container formats, asset extraction, endian-aware parsers

### table of contents (asset directory table)
**Meaning:** The index inside a package listing names, offsets and sizes of contained files. The table is parsed first and drives every later step.
**Usage:** "The table of contents shows compressed entries we must decompress individually."
**Related:** asset package format, container formats, asset manifest

### asset extraction (asset ripping)
**Meaning:** Pulling files out of original packages into a working directory or intermediate format. Extraction is the entry point of every asset pipeline.
**Usage:** "Asset extraction preserves the original paths in a manifest."
**Related:** container formats, asset manifest, asset repacking

### endian-aware parsers (byte-order readers)
**Meaning:** Readers that honour a declared or known byte order rather than the host's. They convert each field at read time and document the format's order.
**Usage:** "Endian-aware parsers refuse to assume host order anywhere in the pipeline."
**Related:** endianness, byte swapping, asset package format

### byte swapping at boundaries (boundary swap policy)
**Meaning:** The rule that byte order conversion happens only at format boundaries. Engine code stays in one order end to end.
**Usage:** "Byte swapping at boundaries keeps the rest of the codebase endian-agnostic."
**Related:** endianness, endian-aware parsers, serialisation

### texture conversion (texture transcoding)
**Meaning:** Converting original texture data into a format the host GPU or pipeline accepts. Conversion covers pixel format, tiling and compression.
**Usage:** "Texture conversion runs offline so the shipping build only loads."
**Related:** texture format conversion, compression translation, asset repacking

### decompression fallback (decompress-at-runtime)
**Meaning:** Shipping textures uncompressed or transcoded so no runtime decompressor is needed. Fallbacks trade size for compatibility.
**Usage:** "Decompression fallback was dropped once every texture transcoded cleanly."
**Related:** texture compression translation, asset repacking, load-time cost

### compression translation (codec conversion)
**Meaning:** Converting compressed asset data between the original scheme and a host-supported one. Lossy or exact, per asset class.
**Usage:** "Compression translation keeps audio lossless and textures lossy."
**Related:** compression scheme translation, asset conversion, format tradeoffs

### compression scheme translation (codec mapping)
**Meaning:** Mapping original compression (LZ variants, custom Huffman) to host or general codecs. Each scheme needs its own decoder or transcoder.
**Usage:** "Compression scheme translation writes one decoder per game-generation format."
**Related:** compression translation, decompressor implementation, asset package format

### decompressor implementation (format decoder)
**Meaning:** Code that reverses a specific compressed format's encoding. Decoders are verified against the original's decompressed output byte for byte.
**Usage:** "Decompressor implementation passed the byte-for-byte check on every archived file."
**Related:** compression scheme translation, asset extraction, golden-output tests

### asset repacking (rearchive)
**Meaning:** Rebuilding packages in a new format or layout for the port. Repacking preserves names, order and references.
**Usage:** "Asset repacking keeps the original archive boundaries so paths stay valid."
**Related:** container formats, asset extraction, asset manifest

### asset manifest (asset index)
**Meaning:** A generated index of assets, their names, conversions and destinations. Manifests make conversion auditable and reproducible.
**Usage:** "Asset manifest records every converted asset and its target format."
**Related:** asset package format, asset repacking, conversion pipeline

### conversion pipeline (asset pipeline)
**Meaning:** The automated chain (extract, convert, validate, repack) for moving assets between formats. Pipelines are deterministic and rerunnable.
**Usage:** "Conversion pipeline reruns clean on every asset change."
**Related:** asset extraction, asset repacking, pipeline tooling

### offline conversion (build-time conversion)
**Meaning:** Doing all asset conversion before shipping, at build time. Offline conversion removes runtime cost and failure modes.
**Usage:** "Offline conversion lets the runtime loader stay simple."
**Related:** asset pipeline, load-time cost, asset repacking

### load-time conversion (runtime conversion)
**Meaning:** Converting assets on the host at load time instead of at build. Runtime conversion saves build time but costs load performance.
**Usage:** "Load-time conversion was acceptable only because level loads are already long."
**Related:** offline conversion, load-time cost, decompression fallback

### asset verification (conversion validation)
**Meaning:** Checking converted assets against originals: hashes, sizes, visual checks. Verification catches silent corruption.
**Usage:** "Asset verification flags the eleven textures whose hashes drifted."
**Related:** golden-output tests, asset manifest, conversion pipeline

### hash verification (checksum validation)
**Meaning:** Using hashes to confirm extracted and converted assets match expectations. Hashes are cheap and decisive.
**Usage:** "Hash verification proves the extraction is byte-faithful."
**Related:** asset verification, golden-output tests, asset extraction

### path sanitisation (asset path normalisation)
**Meaning:** Normalising asset names (case, separators, special characters) for portable loading. Names are case-mangled in original archives.
**Usage:** "Path sanitisation lowercases all asset names into the manifest."
**Related:** asset manifest, filesystem abstraction, case sensitivity handling

### asset case mangling (filename case folding)
**Meaning:** Folding original case-insensitive filenames into a canonical form for case-sensitive hosts. Folding must be consistent and documented.
**Usage:** "Asset case mangling lowercases every entry so lookups match on Linux."
**Related:** path sanitisation, case sensitivity handling, asset manifest

### audio conversion (sound format transcoding)
**Meaning:** Converting original audio data into formats the host audio stack accepts. Conversion preserves loop points and channel layout.
**Usage:** "Audio conversion keeps loop markers intact in every re-encoded sample."
**Related:** audio format conversion, loop point preservation, asset conversion

### audio format conversion (codec re-encode)
**Meaning:** Re-encoding original audio through a host-supported codec, often lossless. Codecs differ in loop metadata support.
**Usage:** "Audio format conversion picks lossless to avoid audible drift."
**Related:** audio conversion, compression translation, loop point preservation

### loop point preservation (cue and loop metadata)
**Meaning:** Preserving loop start, end and crossfade metadata through conversion. Metadata loss breaks music loops silently.
**Usage:** "Loop point preservation is verified after every re-encode."
**Related:** audio format conversion, audio conversion, asset verification

### channel layout mapping (audio channel remap)
**Meaning:** Mapping original channel arrangements to host speaker configurations. Stale layouts sound wrong, not crash.
**Usage:** "Channel layout mapping folds the original surround mix to stereo on the fallback path."
**Related:** audio conversion, audio format conversion, asset conversion

### model conversion (mesh format conversion)
**Meaning:** Converting original geometry data into formats the host engine or renderer accepts. Conversion covers indexing, attributes and coordinate conventions.
**Usage:** "Model conversion bakes the coordinate flip into the vertex data."
**Related:** model format conversion, coordinate-system differences, vertex format translation

### model format conversion (geometry re-export)
**Meaning:** Re-exporting meshes through a neutral interchange format when direct conversion is not possible. Intermediates lose editor metadata but gain tooling.
**Usage:** "Model format conversion routes through a neutral format for the mesh fixes."
**Related:** model conversion, asset conversion, asset pipeline

### skeleton conversion (rig format translation)
**Meaning:** Converting original skeletal rigs, weights and bind poses to host animation formats. Bind-pose differences cause silent deformation bugs.
**Usage:** "Skeleton conversion fixed the bind pose before any skinning."
**Related:** animation format conversion, model conversion, asset conversion

### animation format conversion (anim data translation)
**Meaning:** Converting animation clips, curves and compression into host-supported forms. Compression schemes and keyframe formats rarely match.
**Usage:** "Animation format conversion decompresses and re-exports the clips."
**Related:** animation format conversion, skeleton conversion, asset pipeline

### script format conversion (script data translation)
**Meaning:** Converting original data-driven scripts or configs into host-readable forms. Script formats are often ad-hoc text or custom binaries.
**Usage:** "Script format conversion translates the quest tables to a host format."
**Related:** asset conversion, file format versioning, text encoding conversion

### text encoding conversion (charset conversion)
**Meaning:** Converting original text encodings (shifted JIS, custom code pages) to UTF-8 or a declared encoding. Mislabeled text mojibakes.
**Usage:** "Text encoding conversion recovers the shifted encoding before any strings show."
**Related:** text encoding conversion, localisation, asset format conversion

### font conversion (font format porting)
**Meaning:** Converting original font assets and glyph atlases into host font formats. Bitmap glyphs may need vector substitutes.
**Usage:** "Font conversion rasterises the original bitmap atlas as a fallback."
**Related:** asset conversion, texture conversion, localisation

### localisation asset port (language data migration)
**Meaning:** Porting text, font and voice assets across languages with encoding fixes. Language assets often use platform-specific encodings.
**Usage:** "Localisation asset port converts every language bundle together."
**Related:** text encoding conversion, asset conversion, localisation

### archive versioning (format version tags)
**Meaning:** Marking archive and asset formats with versions so converters can route correctly. Versioning prevents silent misreads.
**Usage:** "Archive versioning routes old packages through the legacy decoder."
**Related:** file format versioning, asset manifest, compression scheme translation

### file format versioning (format revision handling)
**Meaning:** Handling multiple revisions of a format in one pipeline. Each revision needs its own reader or migration step.
**Usage:** "File format versioning keeps the legacy reader alive for launch assets."
**Related:** archive versioning, endian-aware parsers, asset extraction

### asset integrity check (asset checksum audit)
**Meaning:** Verifying extracted and converted assets against known hashes or sizes. Audits gate releases.
**Usage:** "Asset integrity check runs before every packaging step."
**Related:** hash verification, asset verification, golden-output tests

### pipeline tooling (asset toolchain)
**Meaning:** The command-line tools that run extraction, conversion, validation and repacking. Tooling is built once and reused per asset class.
**Usage:** "Pipeline tooling covers every asset class with one command."
**Related:** asset pipeline, conversion pipeline, offline conversion

### conversion audit trail (conversion log)
**Meaning:** A log of every conversion step with inputs, outputs and results. Audit trails make failures reproducible.
**Usage:** "Conversion audit trail points at the exact file and step that failed."
**Related:** asset verification, pipeline tooling, golden-output tests

### round-trip validation (round-trip test)
**Meaning:** Converting an asset out and back, then comparing to the original. Round-trips prove the converter is reversible.
**Usage:** "Round-trip validation proves the texture converter is lossless where it claims."
**Related:** asset verification, golden-output tests, decompressor implementation

### lossless versus lossy conversion (exactness tradeoff)
**Meaning:** Choosing per asset class whether conversion must be exact or may degrade. Lossless is required for hashes; lossy is accepted for textures.
**Usage:** "Lossless versus lossy conversion: textures accept lossy, audio demands exact."
**Related:** asset verification, texture conversion, audio format conversion

### format deprecation (legacy format retirement)
**Meaning:** Removing support for obsolete formats once all assets are converted. Deprecation needs a migration gate first.
**Usage:** "Format deprecation waits until every archive is converted."
**Related:** archive versioning, asset repacking, conversion pipeline

### asset migration script (one-time asset conversion)
**Meaning:** A scripted, one-time migration of original assets into the port's format. Migration is deterministic and rerunnable.
**Usage:** "Asset migration script runs once per game, not per build."
**Related:** conversion pipeline, asset repacking, offline conversion

### asset dependency graph (asset dependency map)
**Meaning:** Tracking which assets reference which, so conversion order and repacking are correct. Dependencies drive the pipeline order.
**Usage:** "Asset dependency graph orders the repack so references resolve."
**Related:** asset pipeline, asset manifest, conversion audit trail

### asset reference fixup (reference rewriting)
**Meaning:** Rewriting asset-to-asset references after names, paths or formats change. Fixups are generated, never hand-edited.
**Usage:** "Asset reference fixup rewrote every texture reference in the repacked bundles."
**Related:** asset repacking, path sanitisation, asset manifest

### asset path remapping (path translation table)
**Meaning:** Mapping original asset paths to new ones through a table. Remapping keeps lookups working without rewriting references.
**Usage:** "Asset path remapping resolves every original path through the table."
**Related:** path sanitisation, asset manifest, filesystem abstraction

### asset compression ratios (compression budget)
**Meaning:** Tracking size ratios after conversion to stay within package budgets. Ratios vary per asset class and target.
**Usage:** "Asset compression ratios blew the budget after the texture re-encode."
**Related:** compression translation, asset repacking, asset verification

### asset load order (asset load sequencing)
**Meaning:** Preserving or redefining the order assets are loaded in the port. Load order affects dependencies and failure modes.
**Usage:** "Asset load order follows the manifest, not the original directory order."
**Related:** asset pipeline, asset dependency graph, load-time cost
