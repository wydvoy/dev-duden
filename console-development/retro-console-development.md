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

### ROM (game ROM)
**Meaning:** Read-only memory chips inside a cartridge that hold a game's program, graphics and sound. The console reads them directly at fixed addresses, so there is no loading from disc, but the size is limited and costs money per unit.
**Usage:** "The level data stays in ROM, and only what changes gets copied into RAM."
**Related:** cartridge, work RAM (WRAM), bank switching (memory mapper), ROM image (ROM file)
**Plain:** ROM is memory that is written once at the factory. It holds the game inside the cartridge and stays there without power.
**Simple:** A printed book: you can read any page as often as you like, but you can't rewrite it.

### ROM image (ROM file)
**Meaning:** A file containing the data copied from a cartridge's ROM chips, sometimes with a small header describing the hardware. Emulators and flash cartridges run it, and homebrew builds produce one as their final output.
**Usage:** "The build spits out a ROM file, so drag it into the emulator and check the title screen."
**Related:** dumping (ROM dump), cartridge header (iNES header), retro console emulator, flash cartridge
**Plain:** A ROM image is a copy of a game cartridge's contents saved as a file on a computer.
**Simple:** Like a scan of a printed booklet: the same content, now in a file you can open elsewhere.

### ROM hack
**Meaning:** A modified version of an existing cartridge game, made by editing its ROM image to change levels, graphics, text or behavior. Hacks are usually shared as patch files so the original game data is not redistributed.
**Usage:** "This ROM hack is just a patch file, and you apply it to your own dump."
**Related:** ROM image (ROM file), patch file, disassembly, translation patch
**Plain:** Fans change an old game to give it new levels or another language, and pass around only their changes.
**Simple:** Sticky notes and pencil edits for a cookbook you own, shared without copying the book itself.

### bank switching (memory mapper)
**Meaning:** Swapping blocks of cartridge ROM or RAM in and out of the fixed address range the processor can see, so a game can be larger than that range. The program writes to a mapper to choose which bank is visible.
**Usage:** "Switch to the music bank before calling the sound routine, and switch back afterwards."
**Related:** mapper chip (NES mapper), address space, ROM (game ROM), fixed bank
**Plain:** The old processor can only see a small part of the game at once. The cartridge swaps which part is in view.
**Simple:** A desk fits only one open binder, so you keep the rest on the shelf and swap them as needed.

### mapper chip (NES mapper)
**Meaning:** Circuitry in a cartridge that decides which ROM and RAM banks the console sees. Some mappers add features such as scanline counters, extra sound channels or finer graphics banking, so emulators must support each one separately.
**Usage:** "The emulator shows a black screen because it doesn't support that mapper."
**Related:** bank switching (memory mapper), cartridge header (iNES header), scanline interrupt (raster interrupt, IRQ split), PRG ROM
**Plain:** A small helper chip in the cartridge that swaps parts of the game into view and sometimes gives the old console new tricks.
**Simple:** A jukebox mechanism that picks which record lands on the single turntable.

### cartridge header (iNES header)
**Meaning:** A small block of data describing a ROM, such as its size, mapper type or title. Game Boy cartridges carry a header inside the ROM, while the 16-byte iNES header exists only in NES ROM files to tell emulators what hardware to imitate.
**Usage:** "Fix the header, it still says no mapper even though the ROM uses banking."
**Related:** ROM image (ROM file), mapper chip (NES mapper), checksum, RGBDS
**Plain:** A short label at the start or a set spot of a game file that says what kind of cartridge it is.
**Simple:** The tag on a parcel listing what's inside and how it has to be handled.

### tile (pattern, character)
**Meaning:** A small block of pixels, often 8 by 8, that old video hardware uses to build backgrounds and sprites. Each tile is stored once and shown wherever its number is placed, which saves a great deal of memory.
**Usage:** "We're out of tiles, so reuse the brick pattern for the ledges too."
**Related:** tileset (pattern table, CHR data), nametable, sprite (hardware sprite), palette (color palette)
**Plain:** A tile is a tiny square picture used again and again to build up a larger screen.
**Simple:** Rubber stamps: carve the brick once, then stamp a whole wall.

### tileset (pattern table, CHR data)
**Meaning:** The collection of tile graphics available to the video hardware at one time. On the NES it sits in pattern tables filled from CHR ROM or CHR RAM, and tilemaps and sprites refer to its tiles by number.
**Usage:** "Swap in the cave tileset while the screen is blanked between levels."
**Related:** tile (pattern, character), nametable, bank switching (memory mapper), VRAM
**Plain:** It is the box of small picture pieces a game can choose from to build what you see.
**Simple:** A tray of printing type: only the letters in the tray can appear on the page.

### sprite (hardware sprite)
**Meaning:** A small movable graphic that the video hardware draws over or behind the background at a given position. Old consoles limit how many fit on screen and on one scanline, which causes flicker or missing pieces when exceeded.
**Usage:** "Too many enemies on one line, so rotate the sprite order each frame."
**Related:** metasprite, DMA transfer (OAM DMA), scanline, tile (pattern, character)
**Plain:** A sprite is a picture that moves on its own, such as a hero or a bullet, without redrawing the background behind it.
**Simple:** A magnet figure you slide across a painted board.

### palette (color palette)
**Meaning:** A short list of colors chosen from what the hardware can produce. Tile and sprite pixels store an index into the list instead of a full color, so memory is saved and changing one entry recolors everything that uses it.
**Usage:** "Each background area only gets one palette, so the red door needs a sprite on top."
**Related:** palette swap, tile (pattern, character), color depth, VRAM
**Plain:** A palette is a small set of colors. The picture only notes which numbered color each dot uses.
**Simple:** Paint by numbers: the sheet holds numbers, and the paint pots decide which color each number means.

### palette swap
**Meaning:** Showing the same graphic with a different palette to make a variant, such as a stronger enemy or a second player's outfit, without storing new tiles. Fading and flashing effects are also done by changing palettes.
**Usage:** "The ice slime is just a palette swap of the green one."
**Related:** palette (color palette), sprite (hardware sprite), tile (pattern, character), fade effect
**Plain:** The same drawing gets new colors and looks like a different character, at almost no cost in memory.
**Simple:** One shirt pattern sewn in red for one team and blue for the other.

### VRAM
**Meaning:** Memory used by the video hardware for tiles, tilemaps and sometimes framebuffers. On many old consoles the processor may write to it safely only during blanking periods, often through special registers, so updates are queued and timed.
**Usage:** "You're writing to VRAM while the screen is drawing, that's where the garbled tiles come from."
**Related:** vblank (vertical blank, NMI), nametable, DMA transfer (OAM DMA), memory-mapped registers (hardware registers)
**Plain:** VRAM is the memory that holds what will appear on screen. On old machines you may change it only at certain moments.
**Simple:** Stagehands may rearrange the set only while the curtain is down.

### vblank (vertical blank, NMI)
**Meaning:** The short period after the television has drawn the last visible line and before it starts the next frame. Games use it to update video memory safely, and the console signals its start with an interrupt, called NMI on the NES.
**Usage:** "We've got too much to copy for one vblank, so split the update over two frames."
**Related:** VRAM, scanline, interrupt, DMA transfer (OAM DMA)
**Plain:** A brief pause between two pictures. The game uses it to prepare what comes next without disturbing what you see.
**Simple:** Changing the slide in a projector during the dark moment between two pictures.

### scanline
**Meaning:** One horizontal line of the picture, drawn from left to right. Old video hardware builds each frame line by line as the television draws it, so timing, sprite limits and many visual effects are counted in scanlines.
**Usage:** "The status bar ends at that scanline, and scrolling starts right below it."
**Related:** vblank (vertical blank, NMI), scanline interrupt (raster interrupt, IRQ split), CRT television (cathode-ray tube), sprite (hardware sprite)
**Plain:** The screen is painted as many thin rows, one after another from top to bottom.
**Simple:** Mowing a lawn in straight strips, one below the other, until the whole area is done.

### scanline interrupt (raster interrupt, IRQ split)
**Meaning:** A hardware signal fired when drawing reaches a chosen line, letting code change scroll position, palette or graphics bank partway down the screen. It is used for fixed status bars, water effects and fake perspective.
**Usage:** "Set an IRQ at line 32 so the score stays put while the level scrolls."
**Related:** scanline, mapper chip (NES mapper), parallax scrolling, interrupt
**Plain:** The game asks to be tapped on the shoulder when drawing reaches a certain row, then changes the rules for the rows below.
**Simple:** A cue in a play: at a set line, the lighting operator switches the color of the stage.

### parallax scrolling
**Meaning:** Moving background layers at different speeds so distant scenery appears to pass more slowly than nearby objects, which suggests depth in a 2D game. Hardware with several layers does it directly, while simpler consoles fake it with mid-screen scroll changes.
**Usage:** "The NES has one background layer, so the parallax comes from changing scroll between scanlines."
**Related:** scanline interrupt (raster interrupt, IRQ split), nametable, background layer, sprite (hardware sprite)
**Plain:** Far things slide by slowly and near things quickly, which makes a flat picture feel deep.
**Simple:** From a train window the fence rushes past while the mountains barely move.

### metasprite
**Meaning:** A larger character made from several hardware sprites that move together. Code stores each part's offset, tile and attributes, and writes them all relative to one position every frame.
**Usage:** "The boss metasprite is so wide that it hits the per-line sprite limit."
**Related:** sprite (hardware sprite), metatile, DMA transfer (OAM DMA), animation frame
**Plain:** The console can only draw very small moving pictures, so a big hero is pieced together from several of them.
**Simple:** A parade dragon carried by several people who all have to step in the same direction.

### metatile
**Meaning:** A block of several tiles, often 2 by 2 or larger, treated as one unit in level data. Levels store block numbers, which takes far less ROM than listing every tile and makes collision types easy to attach.
**Usage:** "Store the level as metatiles and expand them into the tilemap while scrolling."
**Related:** tile (pattern, character), nametable, metasprite, level compression
**Plain:** Several small picture squares are grouped into one bigger building block, so levels take up less space.
**Simple:** Ordering a ready-made window unit instead of listing every pane and piece of frame.

### OAM DMA (sprite DMA)
**Meaning:** A hardware copy that moves a block of data without the processor handling every byte. On the NES, OAM DMA copies 256 bytes of sprite data into the video chip's sprite memory while the processor waits, usually during vblank.
**Usage:** "Prepare the sprite buffer in RAM, then fire OAM DMA at the start of vblank."
**Related:** vblank (vertical blank, NMI), sprite (hardware sprite), VRAM, memory-mapped registers (hardware registers)
**Plain:** DMA, short for direct memory access, lets the hardware move a pile of data much faster than the processor could one piece at a time.
**Simple:** Emptying a whole box onto the shelf at once instead of carrying the items one by one.

### memory-mapped registers (hardware registers)
**Meaning:** Special addresses that connect to the video, sound, input and timer chips instead of ordinary memory. Writing a value there changes how the hardware behaves, and reading one reports its status.
**Usage:** "Write the scroll value to the hardware register after you've finished the VRAM updates."
**Related:** VRAM, volatile keyword, interrupt, address space
**Plain:** Certain memory locations act as control knobs. Putting a number there tells a chip what to do.
**Simple:** A wall of switches that look like mailboxes: drop in a note and a light somewhere changes.

### zero page
**Meaning:** The first 256 bytes of memory on 6502 processors, reachable with shorter and faster instructions. Programmers keep frequently used variables and pointers there, and the space is scarce enough to plan by hand.
**Usage:** "Put the player position in zero page, the movement code touches it constantly."
**Related:** 6502 (MOS 6502, Ricoh 2A03), addressing mode, work RAM (WRAM), pointer
**Plain:** A tiny fast corner of memory. The most used values live there because reaching them takes less time.
**Simple:** The tool belt, as opposed to the toolbox across the room.

### work RAM (WRAM)
**Meaning:** The console's general-purpose memory for variables, game state and data being processed, separate from video and sound memory. On 8-bit systems it is only a few kilobytes, so every byte is assigned with care.
**Usage:** "We're nearly out of WRAM, so pack those flags into bits."
**Related:** VRAM, zero page, stack, save RAM (SRAM)
**Plain:** The scratch space where a running game keeps track of things such as lives and positions. It is very small on old consoles.
**Simple:** A small whiteboard where you note the current score, wiped whenever the power goes off.

### 8-bit, 16-bit and 32-bit era
**Meaning:** Popular labels for console generations, named after the main processor's word size. The numbers are a rough guide only, since graphics chips, memory and clock speed shaped what a machine could do at least as much.
**Usage:** "We want an 8-bit look, but with more colors than real hardware of that era allowed."
**Related:** word size, pixel art, chiptune, console generation
**Plain:** Old consoles are grouped by how big a number their processor handled in one go. Bigger usually meant newer and stronger.
**Simple:** Like sorting trucks only by number of wheels: handy as a label, though engines differ too.

### 6502 (MOS 6502, Ricoh 2A03)
**Meaning:** An 8-bit processor with few registers that powered many early computers and consoles. The NES uses the Ricoh 2A03, a 6502 variant without decimal mode and with sound hardware on the same chip.
**Usage:** "On the 6502 there's no multiply instruction, so we use a lookup table."
**Related:** zero page, cc65 and ca65, 65C816 (SNES CPU), assembly language
**Plain:** A small and cheap old processor. NES programmers still write instructions for it today.
**Simple:** A cook with only three bowls, who must constantly put things back on the shelf to free one.

### Z80 and Game Boy CPU (SM83)
**Meaning:** The Z80 is an 8-bit processor used in Sega's 8-bit consoles and as a sound processor in the Mega Drive. The Game Boy's SM83 core is related but different, lacking some Z80 registers and instructions and adding a few instructions of its own.
**Usage:** "Don't paste Z80 code into the Game Boy project, the SM83 doesn't have those index registers."
**Related:** assembly language, RGBDS, Game Boy and Game Boy Color, Mega Drive (Sega Genesis)
**Plain:** Two similar old processors. They look alike, but code for one often does not run on the other.
**Simple:** Two keyboard layouts that share most keys, until your fingers reach for one that has moved.

### Motorola 68000 (68k)
**Meaning:** A processor with 32-bit registers and a 16-bit data bus, used in the Mega Drive, the Neo Geo and several home computers. Its regular instruction set and many registers make it friendly for assembly and C.
**Usage:** "The main loop runs on the 68000, and the Z80 just handles the music."
**Related:** Mega Drive (Sega Genesis), assembly language, endianness (byte order), Z80 and Game Boy CPU (SM83)
**Plain:** A well-liked processor from the 16-bit days that ran the main game program in several machines.
**Simple:** A roomy workbench with many trays, so you rarely have to walk back to the storeroom.

### 65C816 (SNES CPU)
**Meaning:** A 16-bit extension of the 6502 design, used in the SNES inside a Ricoh chip called the 5A22. It can switch register widths between 8 and 16 bits, which programmers and assemblers must keep track of.
**Usage:** "It crashes because the accumulator is still in 8-bit mode after that routine."
**Related:** 6502 (MOS 6502, Ricoh 2A03), SNES (Super Nintendo, Super Famicom), accumulator register, addressing mode
**Plain:** The brain of the Super Nintendo, a bigger relative of the processor in the older NES.
**Simple:** A measuring jug with a switch between small and large scale: forget the setting and the recipe goes wrong.

### MIPS R3000 and VR4300
**Meaning:** MIPS processors in two 3D consoles: an R3000-based chip in the original PlayStation and the NEC VR4300 in the Nintendo 64. Their simple instructions and branch delay slots show up clearly in disassembly and homebrew work.
**Usage:** "Remember that the instruction after a branch still runs on MIPS."
**Related:** original PlayStation (PS1, PSX), Nintendo 64 (N64), delay slot, RISC
**Plain:** The main processors of the first PlayStation and the Nintendo 64, both from the same design family.
**Simple:** Two engines from one manufacturer's line, put into two rival car models.

### ARM7TDMI
**Meaning:** The 32-bit ARM processor in the Game Boy Advance, programmed mostly in C. It supports the full ARM instruction set and the shorter Thumb set, and Thumb code usually runs better from the cartridge's narrow bus.
**Usage:** "Compile the game logic as Thumb and move the hot math routine into fast RAM as ARM code."
**Related:** Thumb instruction set, Game Boy Advance (GBA), IWRAM, Nintendo DS
**Plain:** The processor inside the Game Boy Advance. It can use compact instructions to save space or longer ones for speed.
**Simple:** Writing in shorthand to fit a small notepad, and in full sentences where precision pays off.

### PowerPC consoles (GameCube, Wii, Xbox 360)
**Meaning:** A group of consoles built around PowerPC-based processors, which run big-endian. Ports and modern recreations of their games have to handle byte order, and Xbox 360 code also relies on its particular vector instructions.
**Usage:** "This is a PowerPC title, so every value in the asset files needs swapping on PC."
**Related:** endianness (byte order), static recompilation, decompilation project, SIMD (single instruction, multiple data)
**Plain:** These consoles used a processor family different from today's PCs, including one that stores numbers in the opposite order.
**Simple:** Furniture built with screws that turn the other way: fine at home, confusing with your usual habits.

### SuperH (Saturn, Dreamcast)
**Meaning:** A Hitachi processor family with compact 16-bit instructions. The Sega Saturn uses two SH-2 chips that share work, which is hard to use well, and the Dreamcast uses a faster SH-4 with vector math help.
**Usage:** "On Saturn, give the second SH-2 the geometry work or it just sits there."
**Related:** Sega Dreamcast, assembly language, RISC, cache coherency
**Plain:** The processor family in two Sega consoles. One of them had two working side by side.
**Simple:** A tandem bicycle only helps if the second rider actually pedals in step.

### NES (Nintendo Entertainment System, Famicom)
**Meaning:** Nintendo's 8-bit cartridge console, with very little RAM, one scrolling background layer and tight sprite limits. Homebrew developers still write for it in 6502 assembly or C, often targeting emulators and flash cartridges.
**Usage:** "Our NES game has to fit the level, the music and the code into one small cartridge."
**Related:** 6502 (MOS 6502, Ricoh 2A03), mapper chip (NES mapper), metasprite, cc65 and ca65
**Plain:** A classic home console from the 1980s. People still make new games for it as a hobby and a challenge.
**Simple:** Writing a poem with a strict syllable count: the limits are what make it a craft.

### SNES (Super Nintendo, Super Famicom)
**Meaning:** Nintendo's 16-bit console with several background modes, larger palettes, sampled sound and Mode 7, which rotates and scales a background layer. Developers choose a mode that trades the number of layers against color depth.
**Usage:** "Use Mode 7 for the overworld map and switch back to layered tiles for towns."
**Related:** 65C816 (SNES CPU), SPC700 (SNES sound processor), nametable, scanline interrupt (raster interrupt, IRQ split)
**Plain:** The successor to the NES, with richer colors, better sound and tricks for turning and zooming the background.
**Simple:** A paint set offering either many transparent sheets to stack or fewer sheets with more colors.

### Game Boy and Game Boy Color
**Meaning:** Nintendo's 8-bit handhelds, with tile-based graphics and a small screen, the Color adding color palettes and more memory. Their well-documented hardware and friendly tools make them a common first retro target.
**Usage:** "Start with a Game Boy project, there's great documentation and you can test in any emulator."
**Related:** Z80 and Game Boy CPU (SM83), RGBDS, GB Studio, mGBA and BGB
**Plain:** Small handheld consoles that many people use to learn how old games were programmed.
**Simple:** A small practice garden where a beginner can see every plant at once.

### Game Boy Advance (GBA)
**Meaning:** Nintendo's 32-bit handheld, offering tiled modes, affine backgrounds and sprites that can rotate and scale, and bitmap modes for drawing individual pixels. Homebrew usually uses C with direct access to hardware registers.
**Usage:** "Use a tiled mode for the platformer, the bitmap modes are too slow to redraw every frame."
**Related:** ARM7TDMI, memory-mapped registers (hardware registers), DMA transfer (OAM DMA), mGBA and BGB
**Plain:** A handheld stronger than the original Game Boy, popular with hobby programmers who want to use the C language.
**Simple:** A bicycle with gears: still you doing the pedaling, but much more ground is within reach.

### Mega Drive (Sega Genesis)
**Meaning:** Sega's 16-bit console, known as Genesis in North America, with a 68000 main processor, a Z80 for sound, two scrolling background planes and fast DMA. Homebrew often uses the SGDK C library.
**Usage:** "On the Mega Drive, queue tile uploads through DMA during vblank."
**Related:** Motorola 68000 (68k), DMA transfer (OAM DMA), parallax scrolling, sound chip (PSG, FM synthesis, APU)
**Plain:** Sega's rival to the Super Nintendo, liked for quick-moving games and its distinctive music.
**Simple:** A sporty hatchback: fewer luxuries than its rival, but quick off the mark.

### original PlayStation (PS1, PSX)
**Meaning:** Sony's first console, which loads from CD and draws 3D with a geometry coprocessor but no depth buffer, perspective-correct textures or subpixel vertex precision. Programmers sort polygons themselves and work within small memory.
**Usage:** "There's no depth buffer on PS1, so insert each triangle into the ordering table."
**Related:** affine texture warping (PS1 wobble), vertex jitter (PS1 vertex snapping), ordering table, PSn00bSDK and PSXSDK
**Plain:** An early 3D console whose shortcuts give its games a wobbly, shaky look that many people now imitate on purpose.
**Simple:** A stage set built from painted cardboard: impressive, as long as you don't look too closely at the joints.

### Nintendo 64 (N64)
**Meaning:** Nintendo's 3D cartridge console with a VR4300 processor and a Reality Coprocessor, part of which runs loadable microcode for geometry and audio. A small texture cache and slow memory access shape how games are built.
**Usage:** "The texture doesn't fit in the N64's cache, so split it across two quads."
**Related:** MIPS R3000 and VR4300, microcode, texture cache, decompilation project
**Plain:** A 3D console with a special helper chip that programmers could partly teach new tricks.
**Simple:** A strong painter with a tiny palette, who has to keep going back to mix more.

### PlayStation 2 (PS2)
**Meaning:** Sony's console built around the Emotion Engine, with two vector units for geometry and a graphics chip with a small but very fast embedded video memory. Performance depends on feeding them with well-timed DMA transfers.
**Usage:** "The frame dies when textures thrash the PS2's video memory, so batch draws by texture."
**Related:** DMA transfer (OAM DMA), SIMD (single instruction, multiple data), PSP and PS Vita, cycle-accurate emulator
**Plain:** A hugely popular console with unusual inner parts that were powerful but hard to program.
**Simple:** A tiny loading dock served by very fast forklifts: it works if deliveries keep coming on schedule.

### Nintendo DS
**Meaning:** Nintendo's handheld with two screens, one a touchscreen, and two ARM processors, an ARM9 for the game and an ARM7 that handles things such as sound, touch and wireless. Homebrew code runs on both and passes messages between them.
**Usage:** "The touch reading happens on the ARM7, so send it across to the ARM9."
**Related:** ARM7TDMI, Game Boy Advance (GBA), inter-processor communication, homebrew launcher
**Plain:** A folding handheld with two screens, one you can tap, and two processors that divide the work.
**Simple:** A shop with one person at the counter and another in the back, calling orders to each other.

### PSP and PS Vita
**Meaning:** Sony's two handhelds, the PSP with MIPS processors and the Vita with ARM. Both have active homebrew communities and open toolchains, which run on consoles their owners have modified.
**Usage:** "The port runs on PSP, but Vita needs a separate build with its own toolchain."
**Related:** homebrew launcher, softmod, PlayStation 2 (PS2), jailbreak (console jailbreak)
**Plain:** Portable PlayStation machines that hobbyists still like to write their own programs for.
**Simple:** Two older camper vans that enthusiasts keep refitting long after the factory stopped making them.

### affine texture warping (PS1 wobble)
**Meaning:** The bending and swimming of textures on hardware that interpolates texture coordinates in screen space without perspective correction. It is worst on large polygons seen at an angle, and developers reduced it by splitting surfaces into smaller ones.
**Usage:** "Subdivide that floor, the PS1 wobble is terrible near the camera."
**Related:** original PlayStation (PS1, PSX), perspective correction, vertex jitter (PS1 vertex snapping), tessellation
**Plain:** Pictures on 3D surfaces bend strangely because the old hardware ignores how far away each part is.
**Simple:** A patterned tablecloth stretched from its corners only, with the lines kinking along the fold.

### vertex jitter (PS1 vertex snapping)
**Meaning:** The shaking of 3D models caused by vertex positions being rounded to whole pixels, without subpixel precision. As the camera or model moves, each corner jumps from pixel to pixel at different moments. Modern retro-style shaders imitate it.
**Usage:** "Add vertex snapping in the shader if you want that shaky PS1 feel."
**Related:** affine texture warping (PS1 wobble), fixed-point math, vertex shader, original PlayStation (PS1, PSX)
**Plain:** The corners of 3D shapes can only sit on whole screen dots, so objects seem to tremble when they move slowly.
**Simple:** Moving pieces on a pegboard: each peg can only jump from one hole to the next.

### fixed-point math
**Meaning:** Storing fractions as integers with an agreed number of bits after the point, used on processors without fast floating point. Additions are ordinary integer operations, while multiplication and division need shifts and care with overflow.
**Usage:** "Positions are 8.8 fixed point, so the high byte is the screen pixel."
**Related:** bit shifting, integer overflow, precomputed sine table, floating-point determinism
**Plain:** A way to handle fractions using only whole numbers, by agreeing where the decimal point sits.
**Simple:** Counting money in cents: 250 means two and a half dollars, and no fractions are ever written.

### cycle counting
**Meaning:** Adding up how many processor or machine cycles each instruction takes, so that code fits exact hardware windows. It matters for writes during blanking, mid-line effects and sound timing on old consoles.
**Usage:** "I counted the cycles and the copy loop overruns vblank by a few lines."
**Related:** vblank (vertical blank, NMI), scanline, frame budget in CPU cycles, loop unrolling
**Plain:** Programmers work out exactly how long each instruction takes, because some things must happen at a precise moment.
**Simple:** Counting beats in a dance so every step lands exactly on the music.

### frame budget in CPU cycles
**Meaning:** The number of processor cycles available between two screen refreshes, which all game logic, sound and graphics updates must share. On 8-bit consoles it is tens of thousands of cycles, and video updates get only the blanking part.
**Usage:** "Collision checks eat half the frame budget, so only test nearby enemies."
**Related:** cycle counting, vblank (vertical blank, NMI), slowdown (lag frame), profiling
**Plain:** The game has a fixed amount of processor time before the next picture is due, and everything has to fit into it.
**Simple:** A phone card with one minute left: everything you want to say has to fit before the call cuts off.

### slowdown (lag frame)
**Meaning:** What happens when game logic does not finish before the next refresh, so the same picture is shown again and the game runs slower than normal. Crowded scenes are the usual cause on old consoles.
**Usage:** "Spawn six enemies and you'll see slowdown, that's a lag frame every other tick."
**Related:** frame budget in CPU cycles, vblank (vertical blank, NMI), sprite (hardware sprite), frame rate
**Plain:** When too much is going on, the old console can't keep up and the action turns sluggish.
**Simple:** A cashier with a long line: everyone is still served, just at a crawl.

### cycle-accurate emulator
**Meaning:** An emulator that reproduces the timing of processor, video and sound hardware step by step, not only the results. Games and demos with tight timing behave correctly in it, at a much higher cost in host processing power.
**Usage:** "It works in the fast emulator, but check it in a cycle-accurate one before trusting the timing."
**Related:** test ROM, high-level vs low-level emulation (HLE, LLE), cycle counting, retro console emulator
**Plain:** A program that copies an old console so faithfully that even the timing of its inner parts matches.
**Simple:** A cover band that copies not just the notes but every pause and breath.

### high-level vs low-level emulation (HLE, LLE)
**Meaning:** High-level emulation replaces a console's system functions or firmware tasks with new code that produces the same effect. Low-level emulation imitates the chips and runs the original code, which is usually more accurate but slower and may need firmware files.
**Usage:** "With HLE audio it runs fast, but this game's music only sounds right with LLE."
**Related:** BIOS (console BIOS), cycle-accurate emulator, dynamic recompilation (dynarec), retro console emulator
**Plain:** An emulator can either fake what a part of the console achieves, or copy how that part actually works.
**Simple:** Buying bread to get the same sandwich, compared with following grandma's recipe and baking it yourself.

### dynamic recompilation (dynarec)
**Meaning:** An emulator technique that translates blocks of the console's machine code into the host processor's code while running and reuses the results. It is much faster than interpreting one instruction at a time, but needs permission to create executable memory.
**Usage:** "The dynarec is crashing on self-modifying code, so switch to the interpreter and compare."
**Related:** static recompilation, interpreter, just-in-time compilation restriction (JIT ban), code cache
**Plain:** The emulator translates chunks of an old game into the language of your machine as you play, and keeps the translations.
**Simple:** A guide translates each sign once, writes it down and reads from the notes next time.

### BIOS (console BIOS)
**Meaning:** Software stored in a console's ROM that starts the machine and may provide routines games call, for example for disc access or memory cards. Some emulators need a copy dumped from real hardware, while others replace it with their own code.
**Usage:** "The emulator won't boot the disc until you point it to your own BIOS dump."
**Related:** high-level vs low-level emulation (HLE, LLE), dumping (ROM dump), boot ROM, original PlayStation (PS1, PSX)
**Plain:** The built-in program that wakes a console up when you switch it on. The letters stand for basic input/output system.
**Simple:** The doorman who unlocks the building and switches on the lights before anyone starts work.

### Mesen and FCEUX
**Meaning:** Emulators popular for NES development because they include debugging tools such as breakpoints, memory viewers and tile and tilemap viewers. Developers use them to step through 6502 code and watch what the video hardware holds.
**Usage:** "Open it in Mesen and set a breakpoint on writes to that address."
**Related:** breakpoint, tileset (pattern table, CHR data), cc65 and ca65, cycle-accurate emulator
**Plain:** Two programs that run NES games on a computer and let you pause them to look inside.
**Simple:** A clock with a glass case, so you can stop it and watch which gear is stuck.

### mGBA and BGB
**Meaning:** Emulators that developers use for handheld homebrew. BGB is known for its detailed Game Boy debugger, and mGBA runs Game Boy Advance and Game Boy games and offers logging and debugging features.
**Usage:** "Step through the interrupt handler in BGB and watch the registers."
**Related:** Game Boy and Game Boy Color, Game Boy Advance (GBA), breakpoint, RGBDS
**Plain:** Programs that play handheld games on a computer and help find mistakes in your own game.
**Simple:** A flight simulator with an instructor's screen showing every dial while you practice.

### Dolphin, PCSX2 and RPCS3
**Meaning:** Open source emulators for particular home consoles: Dolphin for GameCube and Wii, PCSX2 for PlayStation 2 and RPCS3 for PlayStation 3. Homebrew developers, modders and preservationists use them to run and inspect software without the original hardware.
**Usage:** "Test the homebrew build in Dolphin first, then try it on a real Wii."
**Related:** retro console emulator, high-level vs low-level emulation (HLE, LLE), dynamic recompilation (dynarec), BIOS (console BIOS)
**Plain:** Three free programs that let a computer run games made for certain Nintendo and Sony consoles.
**Simple:** Three different plug adapters, each made for one country's sockets.

### cc65 and ca65
**Meaning:** cc65 is an open source toolchain for 6502 systems with a C compiler, and ca65 is its assembler, used with the ld65 linker. NES projects often write game logic in C and time-critical parts in assembly.
**Usage:** "Write the menu in C with cc65 and keep the NMI handler in ca65."
**Related:** 6502 (MOS 6502, Ricoh 2A03), linker configuration, assembly language, NESmaker and NESFab
**Plain:** Tools that turn code written by a programmer into instructions the old 6502 processor understands.
**Simple:** One translator for everyday sentences and one for exact legal wording, both producing the same language.

### RGBDS
**Meaning:** An open source toolchain for Game Boy development, consisting of an assembler, a linker, a header fixer and a graphics converter. It builds a playable ROM file from assembly source and images.
**Usage:** "Run the header fixer after linking, or real hardware refuses to boot the ROM."
**Related:** Game Boy and Game Boy Color, cartridge header (iNES header), assembly language, mGBA and BGB
**Plain:** A set of tools that turns your written code and drawings into a Game Boy game file.
**Simple:** A small bookbinding kit: it sets the pages, stitches them and stamps the cover.

### GB Studio
**Meaning:** A visual tool for building Game Boy games with scenes, sprites and event scripts instead of code. It exports ROM files and web builds that run in emulators or on real hardware through a flash cartridge.
**Usage:** "Prototype the story in GB Studio before anyone writes assembly."
**Related:** Game Boy and Game Boy Color, ROM image (ROM file), nametable, tracker (chiptune tracker)
**Plain:** A program that lets you make a Game Boy game by arranging pictures and actions, with no programming needed.
**Simple:** Building with snap-together blocks instead of cutting every piece of wood yourself.

### NESmaker and NESFab
**Meaning:** Tools that make NES game creation easier. NESmaker offers a graphical editor built around prepared game engines, while NESFab is a programming language and compiler designed for the console's hardware.
**Usage:** "Try NESmaker for the adventure prototype, or NESFab if you want to write the logic yourself."
**Related:** cc65 and ca65, NES (Nintendo Entertainment System, Famicom), mapper chip (NES mapper), homebrew
**Plain:** Two helpers for making new NES games without writing everything in raw processor instructions.
**Simple:** A bread machine and a pre-mixed flour: both spare you work, in different ways.

### PSn00bSDK and PSXSDK
**Meaning:** Open source development kits for writing original PlayStation homebrew in C without Sony's proprietary libraries. They provide graphics, input and disc routines and tools that produce runnable executables and disc images.
**Usage:** "Use PSn00bSDK so the project contains no leaked vendor code."
**Related:** original PlayStation (PS1, PSX), toolchain, homebrew, disc image
**Plain:** Free toolboxes made by hobbyists, so anyone can write programs for the first PlayStation without using Sony's own code.
**Simple:** A community-built set of spare parts for a car whose maker no longer sells any.

### Tiled (tile map editor)
**Meaning:** A free, general-purpose map editor for arranging tiles and objects in layers. Retro developers draw levels in it and convert the exported file into the compact format their console code expects.
**Usage:** "Export the map from Tiled and let the build script pack it into metatiles."
**Related:** nametable, tileset (pattern table, CHR data), metatile, asset pipeline
**Plain:** A drawing program where you build game levels by placing small square pieces on a grid.
**Simple:** Laying out a mosaic on paper first, then handing the plan to the person who sets the stones.

### tracker (chiptune tracker)
**Meaning:** A music editor that arranges notes, instruments and effects in scrolling rows and patterns, one column per sound channel. It maps closely to how old sound chips work, and its output is played by a small driver inside the game.
**Usage:** "The composer sends tracker files, and our sound driver plays them on the console."
**Related:** chiptune, sound chip (PSG, FM synthesis, APU), sound driver, sample
**Plain:** A music program that looks like a spreadsheet of notes, used to write tunes for old game machines.
**Simple:** A music box cylinder: rows of pins pass by, and each row says which teeth to pluck.

### chiptune
**Meaning:** Music made with the tone, noise and sample channels of old sound chips, or written to imitate them. In homebrew it must share the channels with sound effects and fit in little ROM and processor time.
**Usage:** "The jump sound cuts out the chiptune melody because they use the same channel."
**Related:** tracker (chiptune tracker), sound chip (PSG, FM synthesis, APU), sound effects, sound driver
**Plain:** The beeping, catchy style of music from old video games, made with very few voices.
**Simple:** A band with only three singers and a drummer, who have to make it sound like more.

### sound chip (PSG, FM synthesis, APU)
**Meaning:** The console hardware that produces audio. A programmable sound generator makes simple waves and noise, FM synthesis shapes tones by modulating one wave with another, and an APU is the audio processing unit, such as the one in the NES.
**Usage:** "The bass goes on the FM channels and the hi-hat on the PSG noise."
**Related:** chiptune, tracker (chiptune tracker), sample, SPC700 (SNES sound processor)
**Plain:** The part of a console that makes its sounds and music.
**Simple:** A small organ with a few fixed keys and stops, which the game plays by pressing them.

### SPC700 (SNES sound processor)
**Meaning:** The 8-bit processor in the SNES audio system, with its own 64 kilobytes of memory and a companion chip that plays compressed samples on eight voices. The main processor uploads code and sounds to it through a few communication ports.
**Usage:** "The sound driver and samples both have to fit in the SPC700's audio RAM."
**Related:** SNES (Super Nintendo, Super Famicom), sample, sound driver, 65C816 (SNES CPU)
**Plain:** The Super Nintendo has a separate small computer just for sound, which receives its music from the main processor.
**Simple:** A DJ in a separate booth who gets the records passed through a small hatch.

### region-free and region-locked hardware
**Meaning:** A region-locked console refuses games from other markets, checked by hardware or software, while a region-free one runs them all. Differences in television standards and game speed could remain even without a lock.
**Usage:** "That old console is region-locked, so the imported disc won't start without a mod."
**Related:** region modification (50/60 Hz switch), softmod, age rating, NTSC and PAL
**Plain:** Some consoles only accept games sold in their own part of the world, and others accept any.
**Simple:** Some movie discs play only on players bought in the same part of the world.

### region modification (50/60 Hz switch)
**Meaning:** A hardware or software change that lets an old console run games from other regions or switch between the 50 hertz and 60 hertz television standards. Speed, music tempo and picture borders can change with the setting.
**Usage:** "Flip to 60 Hz and the game runs at the speed its developers tuned it for."
**Related:** region-free and region-locked hardware, NTSC and PAL, softmod, CRT television (cathode-ray tube)
**Plain:** A change to an old console so it accepts foreign games and draws the picture at the matching rate, measured in hertz, times per second.
**Simple:** A record player with a speed switch: the wrong setting makes the song drag or hurry.

### CRT television (cathode-ray tube)
**Meaning:** The old tube television that draws the picture with an electron beam, line by line. Its timing dictates when games update graphics, and its soft, glowing pixels blended colors in ways that artists used and that modern filters imitate.
**Usage:** "Those checkerboard shadows look like transparency on a CRT, but like dots on a flat panel."
**Related:** scanline, vblank (vertical blank, NMI), upscaler, interlacing (240p, 480i)
**Plain:** The bulky old TV. Retro games were designed for how it draws and softens the picture.
**Simple:** Chalk art seen from a distance: the rough edges melt together into smooth shapes.

### composite, S-Video, RGB and component video
**Meaning:** Analog ways to carry a console's picture to a screen. Composite mixes everything into one signal, S-Video separates brightness from color, and RGB and component split the signal further, generally giving a cleaner image.
**Usage:** "The dithering blends over composite, but through RGB you see every dot."
**Related:** CRT television (cathode-ray tube), dithering, interlacing (240p, 480i), upscaler
**Plain:** Different kinds of old video cables. The more the picture information is kept apart, the sharper it usually looks.
**Simple:** Sending fruit blended into one smoothie or packed in separate boxes: the separate ones arrive clearer.

### interlacing (240p, 480i)
**Meaning:** In 480i the picture is drawn as two alternating sets of lines, which gives more vertical detail but can flicker. Many retro games use 240p instead, drawing the same lines every pass for a steady image.
**Usage:** "The upscaler treats our 240p output as 480i and smears the sprites."
**Related:** scanline, CRT television (cathode-ray tube), upscaler, deinterlacing
**Plain:** Old TVs could draw every other line on one pass and fill the gaps on the next. Many games skipped this and kept a simpler, steadier picture.
**Simple:** Painting every second fence board on the first walk past and the rest on the way back.

### FPGA console (hardware recreation, MiSTer)
**Meaning:** A device using a field-programmable gate array, a chip whose circuits can be configured, to recreate an old console's hardware behavior. It runs in parallel like the original and can have very low latency. MiSTer is a well-known open project.
**Usage:** "Test the ROM on the FPGA console too, it catches timing mistakes that the emulator forgave."
**Related:** cycle-accurate emulator, hardware description language, retro console emulator, input latency
**Plain:** A reprogrammable chip is set up to act like the old machine's own circuits, instead of a program pretending to be it.
**Simple:** Rebuilding a model of the old engine that really turns, rather than showing a video of one.

### optical disc streaming (seek time)
**Meaning:** Reading game data from a disc while playing, limited by transfer speed and by seek time, the delay while the laser moves. Developers ordered files on the disc, duplicated common assets and hid loading behind corridors or elevators.
**Usage:** "Put the music and level chunks next to each other on the disc to cut seek time."
**Related:** asset streaming, loading screen, file size optimization (duplicate asset removal), disc layout
**Plain:** Discs are slow to jump from one spot to another, so games arranged their data to keep the reader from hunting around.
**Simple:** Shopping is quicker when the items on your list sit in the same aisle.

### password save
**Meaning:** A code shown to the player that encodes progress, typed in later to restore it. Cartridges used it when save memory and a battery were too costly, often packing flags into characters with a check value against typos.
**Usage:** "The password save only has room for the level number, lives and a checksum."
**Related:** save RAM (SRAM), checksum, bit packing, save data
**Plain:** The game gives you a code to write down. Enter it next time and you continue where you were.
**Simple:** A cloakroom ticket: the little number is enough to get your things back.

### jailbreak (console jailbreak)
**Meaning:** Using a flaw in a console's software or hardware to get past its protections and run unsigned code. It breaks the platform's terms and can lead to bans, and platform holders counter it with firmware updates and integrity checks.
**Usage:** "We never develop on a jailbroken unit, only on official kits."
**Related:** softmod, homebrew launcher, secure boot (chain of trust), unsigned code
**Plain:** Breaking a console's built-in locks so it runs programs its maker did not approve. It carries real risks for the owner.
**Simple:** Picking the lock on a cabinet in a rented flat: you get in, but you've broken the agreement.

### homebrew launcher
**Meaning:** A menu program on a modified console that lists and starts unofficial applications from storage. It is the usual way hobbyists run their own builds on real hardware.
**Usage:** "Copy the build to the card and start it from the homebrew launcher."
**Related:** softmod, homebrew, jailbreak (console jailbreak), flash cartridge
**Plain:** A start menu for programs that hobbyists made themselves, on a console that has been opened up to allow them.
**Simple:** A community noticeboard where anyone's flyer can be picked up, beside the official shop window.

### softmod
**Meaning:** A console modification done purely with software, using a flaw or a special save file, with no soldering or extra chip. A system update can often remove it or block the method.
**Usage:** "It's only a softmod, so don't update the firmware or you'll lose it."
**Related:** jailbreak (console jailbreak), homebrew launcher, firmware update, modchip
**Plain:** Changing what a console will run without opening the case.
**Simple:** Giving a phone new abilities by installing something, not by opening it with a screwdriver.

### dumping (ROM dump)
**Meaning:** Reading the contents of your own cartridge, disc or firmware chip into a file with suitable hardware or software. Dumpers compare checksums against known good values to confirm the copy is complete.
**Usage:** "The dump's hash doesn't match, so clean the contacts and read the cartridge again."
**Related:** ROM image (ROM file), checksum, BIOS (console BIOS), cartridge reader
**Plain:** Copying what is on a game or chip into a computer file. Laws about doing this differ between countries.
**Simple:** Scanning your own old photo prints so you still have them if the paper fades.

### decompilation project
**Meaning:** A community effort to rewrite an old game's source code by hand, guided by decompiler output, until compiling it reproduces the original program byte for byte. The result aids study, modding and ports, while game assets still come from the player's own copy.
**Usage:** "The function compiles to different registers, so it doesn't match yet in the decomp."
**Related:** matching decompilation, disassembly, static recompilation, dumping (ROM dump)
**Plain:** Fans reconstruct the readable code of an old game so precisely that it builds the very same program again.
**Simple:** Writing down a recipe from tasting, and adjusting until your cake is indistinguishable from the original.

### static recompilation
**Meaning:** Translating a console game's machine code ahead of time into source or native code for another platform, combined with new code replacing graphics, audio and system functions. It produces a native program without hand-rewriting the whole game.
**Usage:** "Static recompilation got it running natively, now we're fixing the indirect jumps it missed."
**Related:** dynamic recompilation (dynarec), decompilation project, indirect jump, endianness (byte order)
**Plain:** The whole old game is translated once, in advance, so it can run directly on a modern machine.
**Simple:** Translating an entire book before publishing it, instead of interpreting it page by page while someone listens.

### test ROM
**Meaning:** A small program written to check one piece of console behavior, such as instruction results or interrupt timing, and report pass or fail. Emulator and FPGA developers run test ROMs to find where they differ from real hardware.
**Usage:** "The timing test ROM fails on subtest three, so our interrupt fires a cycle early."
**Related:** cycle-accurate emulator, regression test, FPGA console (hardware recreation, MiSTer), retro console emulator
**Plain:** A little program whose only job is to check whether a console, or a copy of one, behaves correctly.
**Simple:** A test print with known colors that shows at once if a printer is off.

### precomputed sine table
**Meaning:** A list of sine values calculated at build time and stored in ROM, indexed by an angle, often with 256 steps per full turn. Old processors look up movement and wave effects in it instead of computing them.
**Usage:** "Use the sine table for the bobbing coins, and offset the index by a quarter turn for cosine."
**Related:** lookup table, fixed-point math, cycle counting, ROM (game ROM)
**Plain:** The answers to a slow calculation are worked out once and saved, so the game can just look them up.
**Simple:** A printed multiplication table on the wall instead of working each sum out again.

### retro console emulator
**Meaning:** Software that imitates an old console's processor, graphics and sound so its games run on another device. Homebrew developers use it as a fast test target, though accuracy varies and real hardware may behave differently.
**Usage:** "It runs in the emulator, but try the flash cartridge before calling it done."
**Related:** cycle-accurate emulator, ROM image (ROM file), test ROM, save state
**Plain:** A program that pretends to be an old game console on your computer or phone.
**Simple:** A piano app on a tablet: you can play the tune without owning the instrument.

### Sega Dreamcast
**Meaning:** Sega's last home console, with an SH-4 processor and a PowerVR graphics chip that renders the screen tile by tile and skips hidden pixels before texturing. Homebrew developers commonly use the KallistiOS library.
**Usage:** "Submit opaque polygons first on Dreamcast, then the transparent list."
**Related:** SuperH (Saturn, Dreamcast), tile-based rendering, homebrew, GD-ROM
**Plain:** A console from Sega with a clever graphics chip that avoids painting things you would never see.
**Simple:** A painter who checks what will be covered by furniture before bothering to paint that patch of wall.
