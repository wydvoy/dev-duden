# Asset Format Conversion

Terms for moving game data (textures, models, audio, archives) between original and host formats.

### container formats (archive formats)
**Meaning:** Package formats that bundle many files into one, such as WAD, PAK or proprietary archives. Ports must read the original containers or repack into host-friendly ones.
**Usage:** "Container formats differ per game generation, so the converter handles several."
**Related:** asset package format, archive extraction, asset repacking, file format versioning
**Plain:** Package formats that bundle many files into one big file. Ports either read the original packages or repack them into formats easier for the new platform.
**Simple:** A zip-up suitcase holds dozens of outfits. Moving houses, you either keep the suitcase or unpack into new drawers.

### asset package format (package layout)
**Meaning:** The internal structure of a package: tables of contents, offsets, alignment and naming. Decoding the table is prerequisite to reading anything inside.
**Usage:** "Asset package format uses an offset table we parse before extraction."
**Related:** container formats, asset extraction, endian-aware parsers
**Plain:** The internal organization of a package file: its file index, where each file begins, alignment and names. That index must be decoded before anything inside can be read.
**Simple:** A board game box has a contents card listing each piece's tray. Read the card first, then find any piece.

### table of contents (asset directory table)
**Meaning:** The index inside a package listing names, offsets and sizes of contained files. The table is parsed first and drives every later step.
**Usage:** "The table of contents shows compressed entries we must decompress individually."
**Related:** asset package format, container formats, asset manifest
**Plain:** The index inside a package file listing each contained file's name, starting position and size. It is read first and guides every later step.
**Simple:** A cookbook's contents page lists each recipe with its page number, so you flip straight to pancakes.

### endian-aware parsers (byte-order readers)
**Meaning:** Readers that honour a declared or known byte order rather than the host's. They convert each field at read time and document the format's order.
**Usage:** "Endian-aware parsers refuse to assume host order anywhere in the pipeline."
**Related:** endianness, byte swapping, asset package format
**Plain:** Code that reads files using the byte order the format declares or is known to use, not the order of the machine it runs on. Each field is converted while reading.
**Simple:** Reading a foreign date, you check which country wrote it before deciding which number is the month.

### byte swapping at boundaries (boundary swap policy)
**Meaning:** The rule that byte order conversion happens only at format boundaries. Engine code stays in one order end to end.
**Usage:** "Byte swapping at boundaries keeps the rest of the codebase endian-agnostic."
**Related:** endianness, endian-aware parsers, serialisation
**Plain:** The rule that byte-order conversion happens only where data enters or leaves, at file or network edges. All other code stays in one consistent order.
**Simple:** Foreign coins are exchanged once at the airport, so every shop in town only ever sees local money.

### texture conversion (texture transcoding)
**Meaning:** Converting original texture data into a format the host GPU or pipeline accepts. Conversion covers pixel format, tiling and compression.
**Usage:** "Texture conversion runs offline so the shipping build only loads."
**Related:** texture format conversion, compression translation, asset repacking
**Plain:** Converting original image data used on 3D surfaces into a format the new graphics hardware accepts. It covers pixel format, memory arrangement and compression.
**Simple:** An old game's wall pictures are redrawn into the format the new console's screen can display.

### decompression fallback (decompress-at-runtime)
**Meaning:** Shipping textures uncompressed or transcoded so no runtime decompressor is needed. Fallbacks trade size for compatibility.
**Usage:** "Decompression fallback was dropped once every texture transcoded cleanly."
**Related:** texture compression translation, asset repacking, load-time cost
**Plain:** Shipping images uncompressed, or already converted, so the game needs no decompressing step while running. This uses more space in exchange for working everywhere.
**Simple:** Instead of shipping flat-pack furniture to assemble on site, you send it fully built. Bigger boxes, no tools needed.

### compression translation (codec conversion)
**Meaning:** Converting compressed asset data between the original scheme and a host-supported one. Lossy or exact, per asset class.
**Usage:** "Compression translation keeps audio lossless and textures lossy."
**Related:** compression scheme translation, asset conversion, format tradeoffs
**Plain:** Converting compressed game data from its original compression method to one the new platform supports. Depending on the kind of data, the conversion may lose detail or keep it exactly.
**Simple:** Old zipped music files get repacked into a newer format the new player can open, keeping every note.

### compression scheme translation (codec mapping)
**Meaning:** Mapping original compression (LZ variants, custom Huffman) to host or general codecs. Each scheme needs its own decoder or transcoder.
**Usage:** "Compression scheme translation writes one decoder per game-generation format."
**Related:** compression translation, decompressor implementation, asset package format
**Plain:** Matching each original compression method, including custom ones, to a decoder or a more common method on the new platform. Every method needs its own decoder or converter.
**Simple:** Each old cassette type needs its own player before the songs can be copied onto a modern format.

### decompressor implementation (format decoder)
**Meaning:** Code that reverses a specific compressed format's encoding. Decoders are verified against the original's decompressed output byte for byte.
**Usage:** "Decompressor implementation passed the byte-for-byte check on every archived file."
**Related:** compression scheme translation, asset extraction, golden-output tests
**Plain:** Code that undoes one specific compression format to get the original data back. Its output is checked byte for byte against the original program's unpacked results.
**Simple:** You unfold a folded paper crane and compare the sheet to the original paper, crease by crease.

### asset repacking (rearchive)
**Meaning:** Rebuilding packages in a new format or layout for the port. Repacking preserves names, order and references.
**Usage:** "Asset repacking keeps the original archive boundaries so paths stay valid."
**Related:** container formats, asset extraction, asset manifest
**Plain:** Rebuilding package files in a new format or arrangement for the port, while keeping file names, order and references intact.
**Simple:** You move books from old boxes into new ones, keeping the same labels and order, so the list still matches.

### conversion pipeline (asset pipeline)
**Meaning:** The automated chain (extract, convert, validate, repack) for moving assets between formats. Pipelines are deterministic and rerunnable.
**Usage:** "Conversion pipeline reruns clean on every asset change."
**Related:** asset extraction, asset repacking, pipeline tooling
**Plain:** An automated chain of steps, such as extract, convert, check and repack, that moves game files between formats. It gives the same output every run and can be rerun anytime.
**Simple:** A car wash line: car in, soap, rinse, dry, car out. Every car gets the same steps.

### offline conversion (build-time conversion)
**Meaning:** Doing all asset conversion before shipping, at build time. Offline conversion removes runtime cost and failure modes.
**Usage:** "Offline conversion lets the runtime loader stay simple."
**Related:** asset pipeline, load-time cost, asset repacking
**Plain:** Doing all file conversion before release, while building the game. This removes conversion work and its possible failures from the player's machine.
**Simple:** A bakery slices all the bread before opening, so customers just grab a loaf.

### load-time conversion (runtime conversion)
**Meaning:** Converting assets on the host at load time instead of at build. Runtime conversion saves build time but costs load performance.
**Usage:** "Load-time conversion was acceptable only because level loads are already long."
**Related:** offline conversion, load-time cost, decompression fallback
**Plain:** Converting game files on the player's machine when they load, instead of beforehand. Builds get faster, but loading gets slower.
**Simple:** A sandwich shop slices the bread only when you order, so you wait a bit longer.

### asset verification (conversion validation)
**Meaning:** Checking converted assets against originals: hashes, sizes, visual checks. Verification catches silent corruption.
**Usage:** "Asset verification flags the eleven textures whose hashes drifted."
**Related:** golden-output tests, asset manifest, conversion pipeline
**Plain:** Checking converted game files against the originals, using checksums, sizes and visual comparisons. It catches damage that would otherwise go unnoticed.
**Simple:** After repainting a copy of a poster, you hold it beside the original to spot any wrong colors.

### hash verification (checksum validation)
**Meaning:** Using hashes to confirm extracted and converted assets match expectations. Hashes are cheap and decisive.
**Usage:** "Hash verification proves the extraction is byte-faithful."
**Related:** asset verification, golden-output tests, asset extraction
**Plain:** Using hashes (short fingerprints calculated from a file's contents) to confirm extracted or converted files match what's expected. They are quick to compute and give a clear yes-or-no answer.
**Simple:** A jar's label code is worked out from what is inside it. A copy with the same code must hold exactly the same contents.

### asset case mangling (filename case folding)
**Meaning:** Folding original case-insensitive filenames into a canonical form for case-sensitive hosts. Folding must be consistent and documented.
**Usage:** "Asset case mangling lowercases every entry so lookups match on Linux."
**Related:** path sanitisation, case sensitivity handling, asset manifest
**Plain:** Converting original file names, where capital letters didn't matter, into one consistent form for systems where they do. The rule must be applied the same way everywhere and written down.
**Simple:** A library relabels every book title in lowercase so "Cat" and "cat" always find the same shelf.

### audio conversion (sound format transcoding)
**Meaning:** Converting original audio data into formats the host audio stack accepts. Conversion preserves loop points and channel layout.
**Usage:** "Audio conversion keeps loop markers intact in every re-encoded sample."
**Related:** audio format conversion, loop point preservation, asset conversion
**Plain:** Converting original sound data into formats the new platform's audio system accepts, while keeping loop points and speaker channel arrangement intact.
**Simple:** An old game's songs are copied onto a new music player, still looping at the same moment.

### audio format conversion (codec re-encode)
**Meaning:** Re-encoding original audio through a host-supported codec, often lossless. Codecs differ in loop metadata support.
**Usage:** "Audio format conversion picks lossless to avoid audible drift."
**Related:** audio conversion, compression translation, loop point preservation
**Plain:** Re-encoding original sound through a format the new platform supports, often one that keeps full quality. Formats differ in whether they can store loop information.
**Simple:** You re-record a song from tape onto a modern file without losing any sound quality.

### loop point preservation (cue and loop metadata)
**Meaning:** Preserving loop start, end and crossfade metadata through conversion. Metadata loss breaks music loops silently.
**Usage:** "Loop point preservation is verified after every re-encode."
**Related:** audio format conversion, audio conversion, asset verification
**Plain:** Keeping the markers that say where music should start and end its loop, and how it blends back, intact during conversion. Losing them breaks music loops without any error.
**Simple:** A background tune should repeat smoothly. Lose its loop markers and it stops abruptly, leaving silence.

### channel layout mapping (audio channel remap)
**Meaning:** Mapping original channel arrangements to host speaker configurations. Stale layouts sound wrong, not crash.
**Usage:** "Channel layout mapping folds the original surround mix to stereo on the fallback path."
**Related:** audio conversion, audio format conversion, asset conversion
**Plain:** Matching the original arrangement of sound channels to the new platform's speakers. A wrong arrangement makes sound come from the wrong places rather than crashing.
**Simple:** A movie's surround sound gets folded into two headphone sides, so footsteps still come from the left.

### model conversion (mesh format conversion)
**Meaning:** Converting original geometry data into formats the host engine or renderer accepts. Conversion covers indexing, attributes and coordinate conventions.
**Usage:** "Model conversion bakes the coordinate flip into the vertex data."
**Related:** model format conversion, coordinate-system differences, vertex format translation
**Plain:** Converting original 3D shape data into formats the new engine accepts. This covers how points are listed, their extra details, and which direction counts as up or forward.
**Simple:** Building plans in feet get redrawn in meters, with north flipped to match the new map.

### model format conversion (geometry re-export)
**Meaning:** Re-exporting meshes through a neutral interchange format when direct conversion is not possible. Intermediates lose editor metadata but gain tooling.
**Usage:** "Model format conversion routes through a neutral format for the mesh fixes."
**Related:** model conversion, asset conversion, asset pipeline
**Plain:** Re-exporting 3D shapes through a neutral, widely supported format when direct conversion isn't possible. Editor-specific details get lost, but more tools can then work with the shapes.
**Simple:** You can't open a friend's drawing app file, so they export a common picture format you can edit.

### skeleton conversion (rig format translation)
**Meaning:** Converting original skeletal rigs, weights and bind poses to host animation formats. Bind-pose differences cause silent deformation bugs.
**Usage:** "Skeleton conversion fixed the bind pose before any skinning."
**Related:** animation format conversion, model conversion, asset conversion
**Plain:** Converting original character skeletons, how strongly each bone moves the surface, and their starting poses, into the new animation format. Mismatched starting poses quietly distort characters.
**Simple:** A puppet's strings are rewired to a new frame. Wrong starting positions make its arm bend oddly.

### animation format conversion (anim data translation)
**Meaning:** Converting animation clips, curves and compression into host-supported forms. Compression schemes and keyframe formats rarely match.
**Usage:** "Animation format conversion decompresses and re-exports the clips."
**Related:** animation format conversion, skeleton conversion, asset pipeline
**Plain:** Animations from an old game are unpacked and rewritten in a form the new machine can play. The old way of storing poses and squeezing data rarely matches the new one.
**Simple:** A character's wave was saved in an old shorthand. The team unpacks it and saves it again so the new console can play it.

### script format conversion (script data translation)
**Meaning:** Converting original data-driven scripts or configs into host-readable forms. Script formats are often ad-hoc text or custom binaries.
**Usage:** "Script format conversion translates the quest tables to a host format."
**Related:** asset conversion, file format versioning, text encoding conversion
**Plain:** A game's quest lists, settings and simple rule files are rewritten in a form the new machine can read. The old files are often homemade text or custom data layouts.
**Simple:** A game stores its quests in a strange homemade list. The team rewrites the list so the new version can read every quest.

### text encoding conversion (charset conversion)
**Meaning:** Converting original text encodings (shifted JIS, custom code pages) to UTF-8 or a declared encoding. Mislabeled text mojibakes.
**Usage:** "Text encoding conversion recovers the shifted encoding before any strings show."
**Related:** text encoding conversion, localisation, asset format conversion
**Plain:** Text stored with an old letter-coding scheme is converted to a modern, clearly labeled one. If the scheme is guessed wrong, words show up as garbled symbols.
**Simple:** Japanese menu text shows as random squiggles. After converting it with the right letter code, the proper words appear on screen.

### font conversion (font format porting)
**Meaning:** Converting original font assets and glyph atlases into host font formats. Bitmap glyphs may need vector substitutes.
**Usage:** "Font conversion rasterises the original bitmap atlas as a fallback."
**Related:** asset conversion, texture conversion, localisation
**Plain:** An old game's fonts, often stored as small pictures of each letter, are converted into a font form the new machine uses. Pixel letters may need smooth, scalable replacements.
**Simple:** Letters were drawn as tiny pixel pictures on one sheet. The team turns them into a font the new console can show at any size.

### localisation asset port (language data migration)
**Meaning:** Porting text, font and voice assets across languages with encoding fixes. Language assets often use platform-specific encodings.
**Usage:** "Localisation asset port converts every language bundle together."
**Related:** text encoding conversion, asset conversion, localisation
**Plain:** An old game's text, fonts and voice recordings for every language are moved to the new version, fixing how letters are stored. Each language's files often used machine-specific letter codes.
**Simple:** The French, German and Japanese versions all move to the new console together, and accented letters still show up correctly.

### archive versioning (format version tags)
**Meaning:** Marking archive and asset formats with versions so converters can route correctly. Versioning prevents silent misreads.
**Usage:** "Archive versioning routes old packages through the legacy decoder."
**Related:** file format versioning, asset manifest, compression scheme translation
**Plain:** Packed game files are labeled with a version number, so conversion tools know which reader to use. Without the label, an old file might be read wrongly without any warning.
**Simple:** One file says version 1, another says version 2. The converter sends each to the matching reader, so neither gets scrambled.

### file format versioning (format revision handling)
**Meaning:** Handling multiple revisions of a format in one pipeline. Each revision needs its own reader or migration step.
**Usage:** "File format versioning keeps the legacy reader alive for launch assets."
**Related:** archive versioning, endian-aware parsers, asset extraction
**Plain:** One conversion process handles several versions of the same file type. Each version gets its own reader or its own step to upgrade it.
**Simple:** Old saves use layout A, newer ones layout B. The tool keeps a reader for each, so both kinds still open.

### asset integrity check (asset checksum audit)
**Meaning:** Verifying extracted and converted assets against known hashes or sizes. Audits gate releases.
**Usage:** "Asset integrity check runs before every packaging step."
**Related:** hash verification, asset verification, golden-output tests
**Plain:** Unpacked and converted game files are checked against known fingerprints or sizes. A release only goes ahead once these checks pass.
**Simple:** Before packing the game, every picture's fingerprint is compared with a list. One mismatch stops the release until it is fixed.

### pipeline tooling (asset toolchain)
**Meaning:** The command-line tools that run extraction, conversion, validation and repacking. Tooling is built once and reused per asset class.
**Usage:** "Pipeline tooling covers every asset class with one command."
**Related:** asset pipeline, conversion pipeline, offline conversion
**Plain:** A set of typed-command tools that unpack, convert, check and repack a game's files. They are built once and reused for every file of the same kind.
**Simple:** One command turns all of a game's pictures, sounds and maps into new files, the same way each time.

### conversion audit trail (conversion log)
**Meaning:** A log of every conversion step with inputs, outputs and results. Audit trails make failures reproducible.
**Usage:** "Conversion audit trail points at the exact file and step that failed."
**Related:** asset verification, pipeline tooling, golden-output tests
**Plain:** A record of every conversion step, listing what went in, what came out and whether it worked. The record lets someone repeat a failure exactly.
**Simple:** A converted level looks broken. The record shows which file and which step failed, so the team can rerun just that step.

### round-trip validation (round-trip test)
**Meaning:** Converting an asset out and back, then comparing to the original. Round-trips prove the converter is reversible.
**Usage:** "Round-trip validation proves the texture converter is lossless where it claims."
**Related:** asset verification, golden-output tests, decompressor implementation
**Plain:** A file is converted to a new form and then back again, and the result is compared with the original. A match shows nothing was lost along the way.
**Simple:** Turn a picture into the new format, then back. If it matches the original pixel for pixel, the converter lost nothing.

### lossless versus lossy conversion (exactness tradeoff)
**Meaning:** Choosing per asset class whether conversion must be exact or may degrade. Lossless is required for hashes; lossy is accepted for textures.
**Usage:** "Lossless versus lossy conversion: textures accept lossy, audio demands exact."
**Related:** asset verification, texture conversion, audio format conversion
**Plain:** For each kind of file, the team decides whether conversion must keep every detail or may lose a little. Files checked by fingerprint must stay exact; pictures may lose slight detail.
**Simple:** Background pictures can get slightly blurrier to save space, but data checked by fingerprint must come out exactly the same.

### format deprecation (legacy format retirement)
**Meaning:** Removing support for obsolete formats once all assets are converted. Deprecation needs a migration gate first.
**Usage:** "Format deprecation waits until every archive is converted."
**Related:** archive versioning, asset repacking, conversion pipeline
**Plain:** Support for an outdated file type is removed only after every file has been converted. A check confirming nothing old remains must come first.
**Simple:** The old reader stays until the last old map is converted. Only then is it deleted from the tools.

### asset migration script (one-time asset conversion)
**Meaning:** A scripted, one-time migration of original assets into the port's format. Migration is deterministic and rerunnable.
**Usage:** "Asset migration script runs once per game, not per build."
**Related:** conversion pipeline, asset repacking, offline conversion
**Plain:** A script that converts a game's original files into the new version's format in one go. Running it again on the same input gives the same result.
**Simple:** Run the converter on the original game files today or next month, and you get the same new files both times.

### asset dependency graph (asset dependency map)
**Meaning:** Tracking which assets reference which, so conversion order and repacking are correct. Dependencies drive the pipeline order.
**Usage:** "Asset dependency graph orders the repack so references resolve."
**Related:** asset pipeline, asset manifest, conversion audit trail
**Plain:** A map of which game files use which other files. It decides the order files are converted and repacked in.
**Simple:** A level uses a tree picture, which uses a leaf picture. The map says convert the leaf first, then the tree, then the level.

### asset reference fixup (reference rewriting)
**Meaning:** Rewriting asset-to-asset references after names, paths or formats change. Fixups are generated, never hand-edited.
**Usage:** "Asset reference fixup rewrote every texture reference in the repacked bundles."
**Related:** asset repacking, path sanitisation, asset manifest
**Plain:** After files are renamed, moved or converted, the links between them are rewritten automatically by a tool, never by hand.
**Simple:** A level points to grass.old, now renamed grass.new. A tool updates every level that mentions it, so nothing goes missing.

### asset path remapping (path translation table)
**Meaning:** Mapping original asset paths to new ones through a table. Remapping keeps lookups working without rewriting references.
**Usage:** "Asset path remapping resolves every original path through the table."
**Related:** path sanitisation, asset manifest, filesystem abstraction
**Plain:** A lookup table translates old file locations into new ones. Programs keep asking for old locations and still find the right file, without editing those requests.
**Simple:** The game asks for the old forest picture location. A table quietly sends it to the new folder, and the forest still appears.

### asset compression ratios (compression budget)
**Meaning:** Tracking size ratios after conversion to stay within package budgets. Ratios vary per asset class and target.
**Usage:** "Asset compression ratios blew the budget after the texture re-encode."
**Related:** compression translation, asset repacking, asset verification
**Plain:** After conversion, how much each kind of file shrank or grew is tracked, to stay within the game's size limit. The amount differs by file type and target machine.
**Simple:** After re-saving all pictures, the game no longer fits on the download size limit. The size check catches it before release.

### asset load order (asset load sequencing)
**Meaning:** Preserving or redefining the order assets are loaded in the port. Load order affects dependencies and failure modes.
**Usage:** "Asset load order follows the manifest, not the original directory order."
**Related:** asset pipeline, asset dependency graph, load-time cost
**Plain:** The order in which game files are loaded is kept or deliberately changed in the new version. Order decides what is ready when needed and how things fail.
**Simple:** If the level loads before its pictures, walls appear blank. Loading pictures first makes the level look right.

### HD texture pack (texture replacement)
**Meaning:** A set of higher-resolution images that an emulator or port loads in place of a game's original textures, usually matched by a hash of the original texture data. It improves visuals without modifying the original game files.
**Usage:** "The emulator hashes each texture on upload and swaps in the HD texture pack version if one matches."
**Related:** emulator (embedded sense, e.g. QEMU), emulator upscaling (internal resolution scaling), ROM hacking, asset pipeline (import pipeline)
**Plain:** A bundle of sharper replacement pictures for an old game. The emulator recognises each original picture and quietly shows the sharper version instead.
**Simple:** Like swapping a faded old poster for a crisp new print of the same image, without touching the frame or the wall.

### ROM image (ROM dump, disc image, ISO)
**Meaning:** A file containing a byte-for-byte copy of a game's original cartridge memory or optical disc. Emulators run it directly, and decompilation and recompilation projects extract code and assets from it, typically verifying it against a known checksum.
**Usage:** "The build script checks the ROM image SHA-1 before splitting, so a bad dump fails fast."
**Related:** ROM hacking, splat (binary splitter), checksum, emulation
**Plain:** A single file holding an exact copy of everything stored on an old game cartridge or disc. Emulators can play it, and tools can pull the game's code and pictures out of it.
**Simple:** Like photocopying every page of a book exactly, so you can read it, study it, or reprint it without the original.

### LZSS compression (Lempel-Ziv-Storer-Szymanski)
**Meaning:** A simple dictionary compression that mixes literal bytes with back-references, using flag bits to tell them apart. Console games use many variants with different offset and length encodings, so an extractor must match the game's exact format.
**Usage:** "It's LZSS with a 12-bit offset, so the standard tool only needs a different header."
**Related:** decompressor implementation, Yaz0, compression translation, asset extraction
**Plain:** A way to make data smaller by pointing to earlier repetitions instead of storing them again.
**Simple:** Writing "as in verse one" in a songbook instead of printing the chorus again.

### Yaz0 (Nintendo LZ compression, SZS)
**Meaning:** A compression format used in many Nintendo games, recognisable by the four bytes "Yaz0" at the start followed by the unpacked size. To rebuild an identical ROM, the project's compressor must make the same choices as the original one.
**Usage:** "The unpacked file matches, but our Yaz0 encoder picks a different back-reference."
**Related:** LZSS compression, byte matching, asset repacking
**Plain:** A packing method for data in many Nintendo games, marked by a short label at the start.
**Simple:** Folding a map along exactly the same creases as before, not just making it small.

### IPS and BPS patches (ROM patch formats)
**Meaning:** File formats that contain only the differences between an original ROM and a changed version. IPS is simple but has no checksums and is limited to about 16 MB; BPS verifies source and result, so a wrong base file is detected.
**Usage:** "Publish it as a BPS patch so that people with the wrong revision get an error, not a crash."
**Related:** ROM hacking, ROM image, xdelta
**Plain:** Small files containing only the changes to a game, not the game itself.
**Simple:** A sheet of corrections for a book: useful only if you own the right edition.

### xdelta (VCDIFF binary diff tool)
**Meaning:** A tool that computes compact binary differences between large files, using the VCDIFF format. The ROM hacking scene uses it for disc-based games, and it suits any distribution of changes where the receiver already has the original.
**Usage:** "The disc image is too big for IPS, so ship an xdelta patch with the source hash."
**Related:** IPS and BPS patches, delta patch, binary diffing, ROM hacking
**Plain:** A program that saves only the differences between two large files.
**Simple:** Sending a friend only the pages you rewrote, since they already have the manuscript.

### bring your own assets (user-supplied ROM, asset-free distribution)
**Meaning:** A distribution model for ports in which the project ships only its own code and tools, and extracts graphics, sound and levels from a copy the user provides. It avoids distributing copyrighted assets, though it does not settle every legal question.
**Usage:** "The port is bring your own assets: it checks the ROM hash and extracts everything on first launch."
**Related:** asset extraction, ROM image, hash verification, source port
**Plain:** The new program is free, but you must supply the original game yourself.
**Simple:** A frame shop that sells the frame: you bring the picture.

### ROM set verification (No-Intro, Redump, known good dump)
**Meaning:** Comparing a dump's hashes with community databases of confirmed copies, such as No-Intro for cartridges and Redump for discs. It distinguishes good dumps from damaged, modified or differently headered files before work starts.
**Usage:** "The hash isn't in No-Intro, so check for a copier header or a bad dump first."
**Related:** hash verification, ROM image, asset integrity check, ROM byte order
**Plain:** Checking whether a game copy is identical to copies confirmed by many other people.
**Simple:** Comparing a banknote with the official specimen before accepting it.

### ROM byte order (z64, n64 and v64 formats)
**Meaning:** The arrangement of bytes in a Nintendo 64 dump: z64 is big-endian like the cartridge, v64 has swapped byte pairs and n64 is little-endian. The first bytes reveal the format, and tools should convert before hashing or splitting.
**Usage:** "The hash differs only because of the ROM byte order; convert the file to z64 first."
**Related:** endianness, byte swapping, ROM image, ROM set verification
**Plain:** The same game copy can be stored with its bytes in a different order, depending on the device that read it.
**Simple:** The same book bound from the front, or with every two pages swapped.
