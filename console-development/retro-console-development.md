# Retro Console Development

Hardware concepts, homebrew tools and lockout mechanisms of classic consoles that hobby and retro developers still build for.

### homebrew (console homebrew)
**Meaning:** Software made for a console by hobbyists without the platform holder's licence, usually with community toolchains. On older systems it runs from flash carts or emulators; on modern ones it normally needs an official developer mode or a modified console.
**Usage:** "The homebrew build runs fine in the emulator, but it still crashes on real hardware."
**Related:** devkitPro, flash cart, custom firmware on consoles, ROM hacking
**Plain:** Games and programs that hobbyists make for a console without the maker's official approval.
**Simple:** Cooking your own meal in a restaurant's kitchen after teaching yourself how its ovens work.

### flash cart (flash cartridge, EverDrive)
**Meaning:** A cartridge with rewritable memory or a memory card slot that lets a cartridge-based console run ROM images on real hardware. Developers use it to test homebrew where emulator behaviour is not trustworthy.
**Usage:** "Copy the build to the flash cart and check the timing on a real console before we tag it."
**Related:** homebrew, ROM image, bank switching, test ROM
**Plain:** A game cartridge you can rewrite yourself, so you can try your own game on the original console.
**Simple:** A blank cassette you can record over, played in the same old tape deck.

### modchip (modification chip)
**Meaning:** A small circuit added to a console that alters or bypasses hardware checks, for example disc authentication or boot verification, so that unapproved software runs. Installing one can breach laws or service terms and often leads to a console ban.
**Usage:** "This unit has a modchip, so don't use its results as evidence of retail behaviour."
**Related:** console ban, custom firmware on consoles, lockout chip, secure boot
**Plain:** An extra chip fitted inside a console so it accepts software the maker did not approve.
**Simple:** Wiring a small gadget behind a door's card reader so it opens for any card.

### lockout chip (CIC, 10NES)
**Meaning:** An authentication chip pair used in cartridge consoles such as the NES, SNES and Nintendo 64, with one chip in the console and one in the cartridge. If the exchange between them fails, the console resets or refuses to run, which blocked unlicensed cartridges and enforced regions.
**Usage:** "The repro board boots only when the lockout chip matches the console's region."
**Related:** region lock, modchip, bank switching, homebrew
**Plain:** A pair of chips, one in the console and one in the game, that must recognise each other before the game runs.
**Simple:** Two halves of a torn banknote: only the person holding the matching half gets let in.

### devkitPro (devkitARM, devkitPPC, devkitA64)
**Meaning:** A community organisation and set of GCC-based toolchains and libraries for building homebrew on Nintendo and other consoles, including libraries such as libgba, libnds, libogc and libnx. It contains no official SDK code.
**Usage:** "Install devkitPro, pull in libnds, and the sample should build with a plain make."
**Related:** homebrew, cross-compilation, toolchain, SGDK
**Plain:** A free kit of tools made by volunteers for writing your own programs for several older and newer consoles.
**Simple:** A volunteer-built workshop with every tool needed to repair one brand of bicycle.

### SGDK (Sega Genesis Development Kit)
**Meaning:** A free, open-source development kit for writing Mega Drive / Genesis games in C, with some assembly. It provides a compiler setup, a library for sprites, tile planes, DMA and sound, and a resource compiler for assets.
**Usage:** "SGDK's sprite engine handles the VRAM allocation, so we only load the sheet once."
**Related:** video display processor, homebrew, direct memory access, GBDK-2020
**Plain:** A free kit for making new games for the Sega Mega Drive in a modern programming style.
**Simple:** A modern recipe kit for baking in a hundred-year-old oven, with the temperatures already worked out.

### GBDK-2020 (Game Boy Development Kit)
**Meaning:** An updated open-source kit for writing Game Boy and Game Boy Color games in C, based on the SDCC compiler. Newer versions also target related 8-bit systems such as the Game Gear and NES.
**Usage:** "We prototyped it in GBDK-2020 and moved only the inner loop to assembly."
**Related:** bank switching, object attribute memory, homebrew, SGDK
**Plain:** A free kit for making new games for the original Game Boy.
**Simple:** A starter sewing kit for making clothes that fit a forty-year-old doll exactly.

### picture processing unit (PPU)
**Meaning:** The graphics chip of consoles such as the NES, SNES and Game Boy, which builds the image from tiles, sprites and palettes line by line while the screen is drawn. There is usually no full framebuffer, so most video memory updates must fit into blanking periods.
**Usage:** "The PPU is still drawing, so queue that tile update for vertical blank."
**Related:** vertical blank, nametable, object attribute memory, horizontal blank DMA
**Plain:** The chip in older consoles that assembles the picture from small tiles while the screen is being drawn.
**Simple:** A mosaic artist laying each row of tiles just as the audience's eyes reach it.

### video display processor (VDP)
**Meaning:** The name Sega and some home computers used for their tile and sprite graphics chip, accessed through control and data ports instead of directly mapped memory. On the Mega Drive it also performs DMA transfers into video memory.
**Usage:** "Turn the display off before the big upload so the VDP accepts data at full speed."
**Related:** picture processing unit, SGDK, direct memory access, vertical blank
**Plain:** The graphics chip in Sega consoles, which receives its instructions and images through a small opening.
**Simple:** Passing parcels to a clerk through a post office window, because you may not enter the storeroom.

### object attribute memory (OAM)
**Meaning:** A small dedicated memory holding the position, tile number, palette and flip flags of every hardware sprite. Games usually prepare a shadow copy in normal RAM and transfer it by DMA during vertical blank to avoid visible glitches.
**Usage:** "Sprites flicker because we write OAM in the middle of the frame instead of using the shadow copy."
**Related:** picture processing unit, sprites-per-scanline limit, vertical blank, direct memory access
**Plain:** A short list inside the console that says where each moving figure is and what it looks like.
**Simple:** A stage manager's sheet listing every actor's position and costume for the next scene.

### nametable (background map, tile map memory)
**Meaning:** The area of video memory that stores which tile appears in each cell of a background layer. Changing one entry swaps a whole tile, and scrolling moves the visible window over the map while new rows or columns are written just outside it.
**Usage:** "Write the next column into the nametable before the scroll reaches it."
**Related:** tilemap, picture processing unit, hardware scrolling, vertical blank
**Plain:** A grid that tells an old console which small picture to put in each square of the background.
**Simple:** A seating plan: change one name on the chart and a different guest sits there.

### sprites-per-scanline limit (sprite flicker, sprite dropout)
**Meaning:** The maximum number of hardware sprites the graphics chip can draw on one screen line, for example eight on the NES. Extra sprites disappear, so games rotate the drawing order each frame, which turns missing sprites into flicker.
**Usage:** "Nine enemies in a row break the sprites-per-scanline limit, so stagger their heights."
**Related:** object attribute memory, picture processing unit, scanline timing
**Plain:** Old consoles can only show a few moving figures side by side. Extra ones vanish or flicker.
**Simple:** Ten children share a bench for eight, so they swap places so quickly that everyone seems to sit.

### Mode 7 (SNES affine background)
**Meaning:** A SNES graphics mode that rotates and scales one background layer with a 2x2 matrix. Changing the matrix on every scanline creates the well-known perspective floor of racing games and world maps, although no real 3D geometry is drawn.
**Usage:** "The track is one Mode 7 layer; the karts are pre-scaled sprites on top."
**Related:** horizontal blank DMA, affine transformation, picture processing unit
**Plain:** A Super Nintendo trick that spins and stretches one flat picture so it looks like ground stretching to the horizon.
**Simple:** Tilting a printed road map away from you until it looks like a landscape.

### horizontal blank DMA (HDMA, HBlank DMA)
**Meaning:** A hardware feature that copies a small amount of data in the short pause after each screen line without CPU work. On the SNES it updates video registers per line, which enables gradients, wavy distortion and perspective effects.
**Usage:** "Drive the sky gradient with HDMA so the CPU stays free for game logic."
**Related:** scanline timing, Mode 7, direct memory access, vertical blank
**Plain:** An automatic helper that changes picture settings in the tiny pause between two screen lines.
**Simple:** A stagehand swapping one prop every time the spotlight sweeps past, without the director saying a word.

### hardware scrolling (scroll registers)
**Meaning:** Moving a background by writing offsets to graphics chip registers instead of redrawing pixels. It made smooth side-scrolling cheap on consoles, and per-line offsets give parallax or split status bars.
**Usage:** "Use hardware scrolling for the playfield and split the screen for the status bar."
**Related:** nametable, scanline timing, parallax scrolling
**Plain:** Moving the whole background by changing two numbers instead of drawing the picture again.
**Simple:** Sliding a long painted scroll behind a window frame instead of repainting the view.

### racing the beam (beam racing)
**Meaning:** Generating or changing graphics just ahead of the display's scan position, as on the Atari 2600, which has no framebuffer. The program must count cycles per scanline, and a late write shows up as a visual glitch.
**Usage:** "We're racing the beam here, so one extra branch shifts the playfield by a few pixels."
**Related:** scanline timing, cycle-accurate emulation, vertical blank
**Plain:** Preparing each strip of the picture just before the television draws it, because there is no room to store the whole image.
**Simple:** Laying railway track directly in front of a moving train.

### enhancement chip (cartridge coprocessor, Super FX)
**Meaning:** A processor or special-purpose chip built into a game cartridge to extend the console, such as the Super FX for polygon rendering or the SA-1 as a faster CPU. Emulators and flash carts must support each chip separately.
**Usage:** "That game won't boot because the core doesn't emulate its enhancement chip."
**Related:** bank switching, flash cart, cycle-accurate emulation
**Plain:** An extra chip inside the game cartridge that gives the console abilities it does not have itself.
**Simple:** A caravan with its own engine that helps a small car climb the mountain.

### battery-backed save (SRAM save, battery save)
**Meaning:** Save data kept in cartridge RAM that a small battery powers while the console is off. When the battery dies the saves are lost, and code should validate the data with a checksum before trusting it.
**Usage:** "Add a checksum to the battery-backed save, because an empty battery returns garbage."
**Related:** save corruption, bank switching, memory card save
**Plain:** An old cartridge remembers your progress with the help of a tiny battery. When the battery is empty, the progress is gone.
**Simple:** An old alarm clock with a backup battery: it keeps the time when unplugged, until the battery dies and it blinks 00:00.

### memory card save (removable save media)
**Meaning:** Save data on a small removable card, as on the PlayStation, PlayStation 2 and GameCube. Games had to handle missing, full, unformatted or removed cards during a write, which shaped many later save data rules.
**Usage:** "The emulator reports an unformatted memory card, and the port never handled that save path."
**Related:** save data requirements, save corruption, battery-backed save
**Plain:** Progress is stored on a small card you plug in and can take to a friend's console.
**Simple:** A library card that remembers your page, whichever branch you visit.

### NTSC and PAL timing (60 Hz and 50 Hz versions)
**Meaning:** The two main analogue television timings, about 60 and 50 fields per second. Games that tied logic to the refresh ran roughly 17 percent slower in unadapted PAL versions, and emulators and ports must know which timing a build expects.
**Usage:** "The music drags because we run the NTSC ROM with PAL timing."
**Related:** vertical blank, update-rate preservation, frame-rate independence
**Plain:** Televisions in different regions refreshed at different speeds, so the same old game could run slower in Europe.
**Simple:** A music box cranked at five turns instead of six: same tune, noticeably slower.

### Cell SPU (Synergistic Processing Unit, SPE)
**Meaning:** One of the specialised vector cores in the PlayStation 3's Cell processor. Each has 256 KB of local memory and reaches main memory only through explicit DMA, so games had to split work into small self-contained jobs. This makes PS3 code hard to emulate and port.
**Usage:** "That skinning job was written for the Cell SPU, so its data already comes in small batches."
**Related:** direct memory access, job graph, RPCS3, vector instruction translation
**Plain:** A fast helper processor in the PlayStation 3 that can only work on data brought to its own small desk.
**Simple:** A chef with a tiny counter: every ingredient must be carried over and every dish carried away.

### Emotion Engine (PS2 EE, vector units)
**Meaning:** The PlayStation 2's main processor chip, combining a MIPS-based R5900 core with two vector units, VU0 and VU1, that transform geometry. Its 128-bit registers and non-standard floating-point behaviour are typical trouble spots for emulators and recompilers.
**Usage:** "The physics bug comes from Emotion Engine float behaviour, not from our translation."
**Related:** PCSX2, PS2Recomp, vector instruction translation, floating-point determinism
**Plain:** The main chip of the PlayStation 2, with two extra units for calculating 3D shapes.
**Simple:** A conductor with two specialist drummers who handle all the difficult rhythms.

### Geometry Transformation Engine (GTE)
**Meaning:** The original PlayStation's fixed-point coprocessor for rotating, projecting and lighting vertices. It outputs whole-pixel screen coordinates, which cause the console's typical polygon wobble; the warped textures come from the GPU's missing perspective correction.
**Usage:** "Keep more precision in the GTE results and the wobble in the port disappears."
**Related:** PS1-style rendering, fixed-point shader emulation, ordering table
**Plain:** The part of the first PlayStation that calculates where 3D shapes appear on screen, using whole-number positions.
**Simple:** Drawing a circle on graph paper when you may only place dots on the grid corners.

### ordering table (OT)
**Meaning:** A PlayStation-era array of linked lists into which drawing commands are sorted by approximate depth, then drawn back to front. It replaces a depth buffer, so polygons of similar depth can pop in front of each other.
**Usage:** "Give the shadow its own slot in the ordering table so it stops fighting with the floor."
**Related:** Geometry Transformation Engine, display list, depth buffer
**Plain:** A sorted stack of drawing jobs, so that distant things are painted first and near things last.
**Simple:** Sorting paper cut-outs into numbered drawers and gluing them down from the farthest drawer to the nearest.

### libdragon (Nintendo 64 homebrew SDK)
**Meaning:** An open-source development kit for Nintendo 64 homebrew that provides a modern GCC toolchain and libraries for graphics, audio, input and the RSP coprocessor, without Nintendo's original libultra library.
**Usage:** "New N64 projects can start on libdragon, but the decomp still needs libultra."
**Related:** libultra, RSP microcode, homebrew, flash cart
**Plain:** A free community kit for making new Nintendo 64 games without the original official tools.
**Simple:** Learning a language from a book written by fans because the official course is no longer sold.
