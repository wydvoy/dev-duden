# Original hardware platforms

The consoles and machines that software is ported from.

### target platform
**Meaning:** The operating system, processor and hardware a port is meant to run on. It decides which graphics and sound interfaces are available, how code is compiled and which assumptions from the original have to be replaced.
**Usage:** "Pick the target platform early, a handheld has very different memory limits from a desktop."
**Related:** source platform (original platform), porting (port), platform-specific code
**Plain:** The machine you are moving a program to. What it can and can't do shapes the whole job.
**Simple:** Before moving furniture, you check the size of the new apartment's rooms and doors.

### source platform (original platform)
**Meaning:** The system a program was first written for. Its processor, memory layout, timing, byte order and vendor libraries are often baked into the code, and a porter must understand them to replace them correctly.
**Usage:** "On the source platform that address is a hardware register, so we can't just read it on PC."
**Related:** target platform, hardware-dependent code (hardware register access), porting (port)
**Plain:** The machine a program was originally made for. Many of its habits are hidden in the program and matter when you move it.
**Simple:** A recipe written for a wood stove assumes things about heat that an electric oven does differently.

### console generation
**Meaning:** A group of game consoles released in the same period with broadly similar abilities. For porting and emulation, the generation hints at the challenge: tile hardware in early ones, unusual 3D pipelines later, then multiple cores and complex graphics chips.
**Usage:** "Recompiling games from that console generation means dealing with several processors at once."
**Related:** source platform (original platform), NES and Famicom, PlayStation 3 (PS3)
**Plain:** Consoles come in waves. Machines from the same wave tend to cause similar difficulties when their games are moved elsewhere.
**Simple:** Houses built in the same decade often share the same kind of wiring and the same repair headaches.

### Nintendo 64 (N64)
**Meaning:** A Nintendo home console of the 1990s built around a 64-bit MIPS processor and a custom graphics and audio coprocessor. It is central to decompilation and static recompilation, with several well-known games fully recovered and ported.
**Usage:** "N64 games are popular recompilation targets because the processor is simple to translate."
**Related:** MIPS R4300i (VR4300), Reality Coprocessor (RCP), Fast3D and F3DEX2, decompilation project (decomp project)
**Plain:** A classic home console whose games many volunteers have studied and brought to modern computers.
**Simple:** Like a famous old car model that has so many enthusiasts that parts diagrams and rebuild guides are everywhere.

### GameCube and Wii
**Meaning:** Two Nintendo consoles with closely related PowerPC processors and graphics hardware, the Wii adding motion controls and more memory. Tools, emulators and decompilation knowledge carry over well between them.
**Usage:** "GameCube and Wii share a compiler family, so the same decomp tooling works for both."
**Related:** Gekko and Broadway, TEV (texture environment unit), GX (GameCube graphics API)
**Plain:** Two related consoles, where the later one is largely a faster version of the earlier one with new controllers. Work on one often helps the other.
**Simple:** Two models of the same car: learn to repair one and you mostly know the other.

### Wii U
**Meaning:** A Nintendo home console with a three-core PowerPC processor, an AMD graphics chip and a controller with its own screen. Ports and emulators have to handle its two-screen output and its GX2 graphics library.
**Usage:** "The Wii U version draws the map on the gamepad, so on PC we need to put it somewhere."
**Related:** GameCube and Wii, unified memory architecture, button prompts
**Plain:** A Nintendo console with a tablet-like controller that shows a second picture. Moving its games means finding room for that second screen.
**Simple:** A show performed on a main stage and a small side stage must be rearranged for a theater with only one.

### Nintendo DS
**Meaning:** A Nintendo handheld with two screens, one of them a touchscreen, driven by two ARM processors, an ARM9 and an ARM7. Emulators and ports must keep both processors in step and rethink the screen layout.
**Usage:** "For the DS port we put the two screens side by side and use the mouse as the stylus."
**Related:** ARM7TDMI, Game Boy Advance (GBA), touch controls (virtual gamepad)
**Plain:** A folding handheld with two screens and a pen for the lower one. Other devices have to imitate both.
**Simple:** Copying a two-page spread onto a single sheet means deciding where each page goes.

### Nintendo 3DS
**Meaning:** A Nintendo handheld with ARM processors, a touchscreen and an upper screen that shows 3D without glasses. Porting or emulating its games means handling stereoscopic rendering, which most targets simply flatten, and the two-screen layout.
**Usage:** "The 3DS port renders one eye only and moves the touch menu into a corner."
**Related:** Nintendo DS, aspect ratio, touch controls (virtual gamepad)
**Plain:** A handheld with two screens whose top one gives a sense of depth. On normal screens, that depth effect is usually left out.
**Simple:** A pop-up book reprinted as a flat book keeps the story but loses the standing pictures.

### Game Boy and Game Boy Color
**Meaning:** Nintendo's 8-bit handhelds, with a simple processor, tile graphics and cartridge chips. They are a classic first emulator project, since the hardware is well documented and small, yet accurate timing is still demanding.
**Usage:** "I wrote a Game Boy emulator over the holidays and now I finally understand interrupts."
**Related:** Game Boy CPU (SM83, LR35902), cartridge mapper (memory mapper), Blargg and Mooneye test ROMs
**Plain:** Small, simple handheld consoles from long ago. Many programmers learn how computers work by imitating them in software.
**Simple:** Like a small engine in a mechanics class: every part fits on one table, and it still teaches the real thing.

### Game Boy Advance (GBA)
**Meaning:** A Nintendo handheld with a 32-bit ARM7TDMI processor and 2D tile and sprite hardware. Its games were often compiled from C with a known compiler, which makes many of them good candidates for matching decompilation.
**Usage:** "That GBA decomp builds a byte-identical ROM from C."
**Related:** ARM7TDMI, sprite and tile rendering, byte matching (byte-identical matching)
**Plain:** A later, more powerful Nintendo handheld. Volunteers have managed to rebuild the readable code of a number of its games.
**Simple:** A puzzle whose box still hints at how it was cut, so rebuilding it is more achievable.

### NES and Famicom
**Meaning:** Nintendo's 8-bit console, sold as the Famicom in Japan and the Nintendo Entertainment System elsewhere. Cartridges contain varying mapper chips, so an emulator must implement each one a game uses, along with precise picture timing.
**Usage:** "The CPU core works, but this NES game needs a mapper we haven't written yet."
**Related:** cartridge mapper (memory mapper), PPU (picture processing unit), Super Nintendo (SNES)
**Plain:** An early home console whose game cartridges sometimes carried extra hardware. Imitating it means imitating those extras too.
**Simple:** A toy train set where some wagons bring their own track switches that must also be copied.

### Super Nintendo (SNES)
**Meaning:** Nintendo's 16-bit home console, with a 65816-based processor, flexible tile graphics and a separate sound processor. Some cartridges add their own chips, so emulators and recompilers need extra support for those games.
**Usage:** "Most SNES games run fine, but the ones with extra chips need their own code."
**Related:** enhancement chip (Super FX, SA-1), sprite and tile rendering, NES and Famicom
**Plain:** A popular 16-bit console. Certain games included extra processors in the cartridge, which makes them harder to imitate.
**Simple:** Most board games use the standard dice, but a few ship their own gadget that you also have to recreate.

### Sega Mega Drive (Genesis)
**Meaning:** Sega's 16-bit console, called Genesis in North America, with a Motorola 68000 as main processor and a Zilog Z80 that mostly handles sound. Emulators must keep the two synchronized for music and effects to play correctly.
**Usage:** "The music drifts in our Mega Drive core because the Z80 runs out of step."
**Related:** Motorola 68000 (68k), Zilog Z80, audio synchronization (sync to audio)
**Plain:** A classic Sega console with one chip running the game and a helper often looking after sound. Both must be imitated in time with each other.
**Simple:** A singer and a drummer in one band: each can be copied alone, but they must still keep the same beat.

### Sega Saturn
**Meaning:** A Sega console of the 1990s with two SuperH main processors and several other chips, including two video processors: one draws sprites and four-sided polygons, the other backgrounds. The tightly coupled parts and timing make it known as hard to emulate and port.
**Usage:** "The Saturn version is a nightmare to recompile because both CPUs share memory."
**Related:** SuperH (SH-2, SH-4), console generation, Dreamcast
**Plain:** A console with many processors working together. Copying all their cooperation faithfully is difficult.
**Simple:** Imitating a whole juggling troupe is much harder than imitating one juggler.

### Dreamcast
**Meaning:** Sega's last home console, with an SH-4 processor and PowerVR graphics that render the screen in tiles. Games could use Sega's own libraries or an optional Windows CE environment, which affects how much a porter can recognize in the binary.
**Usage:** "This Dreamcast game was built on Windows CE, so a lot of its calls look like DirectX."
**Related:** SuperH (SH-2, SH-4), SDK version, Sega Saturn
**Plain:** A Sega console from the end of the 1990s. Some of its games were built on a small form of Windows, which gives porters familiar clues.
**Simple:** Opening an unknown machine and finding some standard parts you already know from elsewhere.

### PlayStation 1 (PS1, PSX)
**Meaning:** Sony's first console, with a MIPS processor, no floating-point unit and a separate coprocessor for geometry math. Ports and recompilers must reproduce its fixed-point arithmetic and drawing order, or keep their quirks on purpose.
**Usage:** "PS1 code does all its math in fixed point, so don't convert it to floats blindly."
**Related:** MIPS R3000A, GTE (Geometry Transformation Engine), affine texture warping (PS1 wobble)
**Plain:** The first PlayStation did its calculations with whole numbers used cleverly. Moving its games means respecting that.
**Simple:** A shop that counts everything in cents never writes a decimal point, yet still handles fractions of a dollar.

### PlayStation 2 (PS2)
**Meaning:** Sony's second console, combining the Emotion Engine processor, two vector units, an I/O processor and the Graphics Synthesizer. Its unusual parallel design and nonstandard floating-point behavior make emulation, recompilation and porting demanding.
**Usage:** "The PS2 recompiler handles the main CPU, but the vector unit programs are a separate problem."
**Related:** Emotion Engine (EE), vector units (VU0, VU1), GS (Graphics Synthesizer)
**Plain:** A very popular console with several special processors. Each must be imitated, including its odd way of doing arithmetic.
**Simple:** Replacing one band member is easy. Replacing a whole band with unusual instruments takes far more work.

### PlayStation 3 (PS3)
**Meaning:** Sony's console built on the Cell processor, with one PowerPC core and several helper cores that each have private memory, plus an NVIDIA-based graphics chip. Games spread work across the helpers, which makes porting and emulation hard.
**Usage:** "On PS3 half the physics runs on the helper cores, so there's no simple way to move it."
**Related:** Cell SPU (SPE), RSX and Xenos, console generation
**Plain:** A console with an unusual processor: one manager and several helpers with their own small desks. Other computers aren't built that way.
**Simple:** A kitchen with separate sealed booths for each cook is hard to recreate in one open room.

### PlayStation Portable (PSP)
**Meaning:** Sony's MIPS-based handheld with its own graphics engine and a firmware that provides system functions through loadable modules. Emulators and recompilers often replace those module calls with native code on the host.
**Usage:** "The PSP game imports a dozen system modules, and we need a stand-in for each function."
**Related:** high-level emulation, MIPS R3000A, source platform (original platform)
**Plain:** A Sony handheld whose games ask built-in system software for many services. Imitators supply their own versions of those services.
**Simple:** A guest who is used to hotel room service needs someone else to answer those requests at home.

### Xbox (original Xbox)
**Meaning:** Microsoft's first console, close to a Windows PC of its time with an x86 processor, NVIDIA graphics and a Direct3D-like interface. The processor is familiar, but its custom system software and graphics features still require translation.
**Usage:** "The original Xbox runs x86 code, but we still have to replace its kernel calls and graphics."
**Related:** Xbox 360, Direct3D (D3D), platform-specific code
**Plain:** The first Xbox was much like a computer inside. That helps, but its games still expect the console's own system software.
**Simple:** A car from a neighboring country: it looks familiar, yet some parts only fit after adapting.

### Xbox 360
**Meaning:** Microsoft's console with a three-core, big-endian PowerPC processor, unified memory and an ATI graphics chip with embedded fast memory. Recompilation projects translate its code to x86 or ARM and must handle byte order and graphics behavior.
**Usage:** "Everything from the Xbox 360 binary is big-endian, so every load needs a byte swap."
**Related:** Xenon CPU, eDRAM, unified memory architecture, RSX and Xenos
**Plain:** A console whose processor stores numbers in the opposite byte order from most PCs. Moving its games means flipping them correctly.
**Simple:** Dates written day first must be rewritten month first before someone used to that order reads them.

### PICO-8 (fantasy console)
**Meaning:** A console that exists only as software, with deliberate limits on screen size, colors, sound and code size, programmed in Lua. Porting its games is usually easy because they run on any platform that has a player for them.
**Usage:** "It started as a PICO-8 prototype, and we rewrote it in C# once it outgrew the limits."
**Related:** portability, WebAssembly port (browser port), source platform (original platform)
**Plain:** An imaginary old-style game machine that lives inside a program. Its tight limits keep projects small and easy to share.
**Simple:** A toy kitchen with a few set utensils that people choose on purpose, and that can be set up in any room.

### Game Boy CPU (SM83, LR35902)
**Meaning:** The Sharp 8-bit processor core inside the Game Boy's main chip, often described as a mix of the Intel 8080 and Zilog Z80. Its small instruction set makes it a favorite for first emulators, provided timing and flags are handled exactly.
**Usage:** "Don't copy Z80 behavior blindly, the SM83 sets some flags differently."
**Related:** Zilog Z80, Game Boy and Game Boy Color, single-step tests (SingleStepTests)
**Plain:** The tiny brain of the Game Boy. It is simple enough that one person can imitate all its instructions in software.
**Simple:** A pocket calculator compared with a laptop: few buttons, so you can learn what every one does.

### Zilog Z80
**Meaning:** A classic 8-bit processor used in home computers, arcade machines and consoles, either as main processor or for sound. Emulating it well includes its undocumented instructions and flag behavior, which some software depends on.
**Usage:** "One game relies on an undocumented Z80 flag, and our core got it wrong."
**Related:** Game Boy CPU (SM83, LR35902), Sega Mega Drive (Genesis), arcade board
**Plain:** A very widespread old processor. Some programs used hidden behaviors of it, so imitations must copy those too.
**Simple:** Learning someone's handwriting includes the odd little habits they never meant to have.

### Motorola 68000 (68k)
**Meaning:** A big-endian processor with 32-bit registers and a 16-bit data bus, used in the Amiga, early Macintosh, the Mega Drive and many arcade boards. Ports of its software must handle byte order and hand-written assembly.
**Usage:** "The 68k routines are all hand-written, so the decompiler output is pretty rough."
**Related:** Sega Mega Drive (Genesis), arcade board, assembly language
**Plain:** A famous processor behind many computers and game machines of the 1980s. It stores numbers in the opposite order from most PCs.
**Simple:** A filing system that reads labels back to front compared with yours, so you must flip each one when copying.

### SuperH (SH-2, SH-4)
**Meaning:** A family of Japanese-designed RISC processors with compact 16-bit instructions. SH-2 chips drive the Sega Saturn and SH-4 the Dreamcast, so decompilers and recompilers for those systems must handle its delay slots and literal pools.
**Usage:** "Watch the delay slot on SH-4, the instruction after the branch runs too."
**Related:** Sega Saturn, Dreamcast, assembly language
**Plain:** A processor family used in two Sega consoles. Its instructions are short and have some unusual rules a translator must follow.
**Simple:** A game where your move still counts after you have called "turn over". A referee must know that rule.

### MIPS R4300i (VR4300)
**Meaning:** The 64-bit MIPS processor variant used in the Nintendo 64. Its regular instruction set makes static recompilation into C fairly direct, although delay slots, the floating-point register modes and unaligned loads need care.
**Usage:** "The recompiler turns each VR4300 instruction into a line or two of C."
**Related:** Nintendo 64 (N64), Reality Coprocessor (RCP), static recompilation, MIPS R3000A
**Plain:** The main processor of the Nintendo 64. Its instructions are orderly, so tools can convert them automatically for other computers.
**Simple:** A neatly numbered instruction booklet is much easier to translate than scribbled notes.

### MIPS R3000A
**Meaning:** The 32-bit MIPS processor design at the heart of the first PlayStation. Translating its code means respecting branch delay slots and load delays and passing geometry instructions to an emulated coprocessor.
**Usage:** "The R3000A has a load delay slot, and a few hand-tuned routines actually use it."
**Related:** PlayStation 1 (PS1, PSX), GTE (Geometry Transformation Engine), MIPS R4300i (VR4300)
**Plain:** The main processor of the first PlayStation. It has small timing habits that a translation must keep.
**Simple:** A clerk who receives a file one step late, and clever colleagues who planned their work around that.

### Emotion Engine (EE)
**Meaning:** The PlayStation 2's main processor, a MIPS-based design with 128-bit registers, extra multimedia instructions and a floating-point unit that does not follow the usual standard. Recompilers must mimic that arithmetic or games misbehave.
**Usage:** "Characters fall through the floor because the host floats don't round like the Emotion Engine."
**Related:** PlayStation 2 (PS2), vector units (VU0, VU1), tolerance (epsilon)
**Plain:** The PlayStation 2's main chip. It does math slightly differently from modern computers, and tiny differences can cause visible bugs.
**Simple:** Two scales that round weights differently: a recipe balanced on one comes out slightly off on the other.

### vector units (VU0, VU1)
**Meaning:** Two PlayStation 2 processors for fast vector math that run their own small programs, called microprograms. VU0 assists the main processor and VU1 typically prepares geometry for the graphics chip, so ports must translate or rewrite this code.
**Usage:** "All the skinning happens in VU1 microcode, and that has to be rewritten as a shader."
**Related:** Emotion Engine (EE), GS (Graphics Synthesizer), PlayStation 2 (PS2)
**Plain:** Two helper chips that crunch the numbers for 3D shapes using their own instructions. A new machine needs replacements for their work.
**Simple:** Two specialist assistants with private checklists. If they leave, someone has to learn what was on those lists.

### Cell SPU (SPE)
**Meaning:** A helper core of the PlayStation 3's Cell processor that works in its own small local memory and moves data with explicit transfers. Porting or recompiling its programs means recreating that model on ordinary threads or compute shaders.
**Usage:** "Each SPU job gets its own thread in the recompiled build, with a fake local store."
**Related:** PlayStation 3 (PS3), scratchpad memory, multithreading
**Plain:** One of the small assistant processors in the PlayStation 3. It can only work on what has first been copied onto its own little desk.
**Simple:** A worker in a side room who needs every document carried in and the results carried back out.

### Xenon CPU
**Meaning:** The Xbox 360's processor, with three PowerPC cores, two hardware threads each, and extended vector instructions. Recompilers must translate those instructions for the host and preserve the code's memory ordering needs, which takes particular care on ARM.
**Usage:** "Most of the recompiler work was mapping Xenon vector instructions to SSE."
**Related:** Xbox 360, multithreading, RSX and Xenos
**Plain:** The three-part main processor of the Xbox 360. Its special instructions need equivalents on the new computer.
**Simple:** A toolbox with its own special wrenches: each one needs a matching tool from the other box.

### Gekko and Broadway
**Meaning:** The PowerPC processors of the GameCube and Wii, closely related, with an added paired-single mode that computes two floating-point values at once. Decompilers and ports meet these instructions in math code and must rewrite them in portable form.
**Usage:** "That matrix multiply uses Gekko paired singles, so we replaced it with plain C for the port."
**Related:** GameCube and Wii, assembly language, Emotion Engine (EE)
**Plain:** The main chips of two Nintendo consoles. They have a shortcut for doing two calculations together that other computers do differently.
**Simple:** Scissors that cut two sheets in one snip. With other scissors you get the same pieces, just another way.

### ARM7TDMI
**Meaning:** A 32-bit ARM processor core with two instruction sets, full ARM and the compact 16-bit Thumb. It runs Game Boy Advance games, so a disassembler or recompiler must track which mode each piece of code uses.
**Usage:** "The disassembly looks like garbage because that ARM7TDMI function is actually Thumb."
**Related:** Game Boy Advance (GBA), Nintendo DS, disassembly (asm dump)
**Plain:** The processor in the Game Boy Advance. It reads two styles of instructions, and tools must know which one they're looking at.
**Simple:** A book that switches between two alphabets: read a page with the wrong one and it's nonsense.

### Reality Coprocessor (RCP)
**Meaning:** The Nintendo 64's custom chip containing the signal processor and display processor, together with memory and input/output control. Emulators and ports have to replace its graphics and audio work, which accounts for much of their complexity.
**Usage:** "Translating the CPU code was easy, the hard part is everything the RCP does."
**Related:** RSP (Reality Signal Processor), RDP (Reality Display Processor), Nintendo 64 (N64)
**Plain:** The Nintendo 64's second big chip, which handles pictures and sound. Imitating it is a large part of bringing those games elsewhere.
**Simple:** The art and sound department of a studio: the director's script is easy to copy, their craft is not.

### RDP (Reality Display Processor)
**Meaning:** The Nintendo 64 hardware that rasterizes triangles and produces pixels, handling texturing, color combining, blending and antialiasing. Accurate emulators reproduce its behavior pixel for pixel, while many ports approximate it with shaders.
**Usage:** "The transparency is wrong because our shader doesn't copy that RDP blend mode."
**Related:** RSP (Reality Signal Processor), Reality Coprocessor (RCP), texture filtering differences (three-point filtering)
**Plain:** RDP stands for Reality Display Processor, the part of the Nintendo 64 that paints the actual dots on screen.
**Simple:** The painter who fills in colors after someone else has drawn the outlines.

### RSP (Reality Signal Processor)
**Meaning:** A programmable MIPS-based vector processor in the Nintendo 64 that runs small microcode programs for geometry and audio. Ports either emulate the microcode at a low level or recognize its tasks and perform them natively.
**Usage:** "The audio goes through custom RSP microcode, so the generic sound path produces noise."
**Related:** RDP (Reality Display Processor), Fast3D and F3DEX2, high-level emulation
**Plain:** RSP stands for Reality Signal Processor, a helper chip that prepares shapes and sound using its own little programs.
**Simple:** A prep cook whose instructions change with the menu, handing prepared ingredients to the others.

### PPU (picture processing unit)
**Meaning:** The video chip of consoles such as the NES, SNES and Game Boy, which assembles the picture from tiles and sprites line by line. Games change its settings mid-frame, so an emulator or port must get the timing right.
**Usage:** "The scrolling status bar breaks because our PPU renders the whole frame in one go."
**Related:** sprite and tile rendering, NES and Famicom, Game Boy and Game Boy Color
**Plain:** PPU means picture processing unit, the chip that builds the image on older consoles, one thin line at a time.
**Simple:** A weaver making a cloth row by row. Swap the thread halfway down and the lower part looks different.

### GTE (Geometry Transformation Engine)
**Meaning:** The PlayStation's math coprocessor for rotating, projecting and lighting 3D points using fixed-point arithmetic. Recompilers and ports must reproduce its results, and some tap into it to recover the precision lost to rounding.
**Usage:** "The GTE returns screen coordinates as integers, which is where the vertex jitter comes from."
**Related:** subpixel precision (PGXP), PlayStation 1 (PS1, PSX), MIPS R3000A
**Plain:** A helper in the first PlayStation that works out where 3D points appear on the flat screen.
**Simple:** A draftsman who turns a model into a flat sketch but only marks whole grid points.

### GS (Graphics Synthesizer)
**Meaning:** The PlayStation 2's drawing chip, with very fast embedded memory and its own blending formula and texture formats. Games use tricks such as reading the framebuffer as a texture, which emulators find costly to reproduce on PC graphics hardware.
**Usage:** "That heat haze effect abuses the GS, and reproducing it on the GPU takes a lot of extra passes."
**Related:** PlayStation 2 (PS2), eDRAM, framebuffer emulation
**Plain:** The PlayStation 2's drawing chip. It could repaint the screen many times very quickly, in ways modern chips handle differently.
**Simple:** A painter who can glaze a canvas dozens of times in a blink. Another painter needs much longer for each layer.

### TEV (texture environment unit)
**Meaning:** The configurable color pipeline of the GameCube and Wii graphics chip, which combines textures and colors over a series of stages. Emulators and ports generate shaders that reproduce each stage setup, including its exact integer math.
**Usage:** "The port builds one shader per unique TEV setup the game uses."
**Related:** GX (GameCube graphics API), GameCube and Wii, shader
**Plain:** A part of the graphics chip that mixes colors in set steps, like a configurable mixer. Newer machines imitate it with small programs.
**Simple:** A sound mixing desk with fixed knobs, recreated as software that follows the same knob positions.

### RSX and Xenos
**Meaning:** The graphics chips of the PlayStation 3 (RSX, NVIDIA-based) and Xbox 360 (Xenos, designed by ATI). Emulators and recompilation runtimes translate their command streams and shader code to modern interfaces, and their memory designs differ a lot from PC cards.
**Usage:** "RSX and Xenos shaders ship precompiled, so we have to translate the microcode itself."
**Related:** PlayStation 3 (PS3), Xbox 360, eDRAM, SPIR-V
**Plain:** The picture chips of two rival consoles. Games carry instructions made just for them, which must be converted for other hardware.
**Simple:** Two music boxes with differently shaped cylinders: to play their tunes on a piano, someone reads the pins and writes notes.

### eDRAM
**Meaning:** Embedded DRAM, a small amount of very fast memory built into or beside a graphics chip, as in the Xbox 360 and PlayStation 2. Games rely on its cheap blending and overwriting, which is hard to imitate efficiently on PC graphics cards.
**Usage:** "The game reuses the same eDRAM region for two buffers, so the emulator has to track what's in it."
**Related:** framebuffer emulation, GS (Graphics Synthesizer), scratchpad memory
**Plain:** A small, extremely quick workspace inside a graphics chip. Games used it in clever ways that ordinary computers can't copy easily.
**Simple:** A tiny whiteboard right by your hand, wiped and reused constantly, compared with walking to the big one across the room.

### unified memory architecture
**Meaning:** A design where processor and graphics chip share one pool of memory. Console games exploit this by writing data that the graphics chip reads directly, so a port to a PC with separate video memory must add explicit copies and synchronization.
**Usage:** "The original just pokes the vertices in place, which unified memory architecture allows and our PC backend doesn't."
**Related:** framebuffer readback, eDRAM, hardware-dependent code (hardware register access)
**Plain:** The main processor and the graphics chip use the same memory. On many PCs they have separate ones, so data must be carried across.
**Simple:** Two roommates sharing one fridge, versus two households who have to deliver food to each other.

### scratchpad memory
**Meaning:** A small, very fast block of memory that a program manages by hand, present on the PlayStation, PlayStation 2 and others. A port usually turns it into ordinary memory and checks for code that depends on its address or size.
**Usage:** "That routine copies the matrices to scratchpad memory first, on PC it's just a normal array."
**Related:** eDRAM, Cell SPU (SPE), PlayStation 1 (PS1, PSX)
**Plain:** A little high-speed corner of memory where old games kept what they needed right away. New computers handle this by themselves.
**Simple:** The few tools you keep in your apron pocket instead of the toolbox.

### cartridge mapper (memory mapper)
**Meaning:** A chip in a cartridge that switches banks of program, graphics or save memory into the console's limited address range. Designs differ between games, and emulators and recompilers have to implement each one and know which bank is active.
**Usage:** "The recompiler can't tell which function that call hits until it knows the mapper's current bank."
**Related:** NES and Famicom, Game Boy and Game Boy Color, enhancement chip (Super FX, SA-1)
**Plain:** The console can only see a small part of a large game at once. This chip swaps parts in and out.
**Simple:** A slide projector with several trays: the screen shows one tray's slides until you switch.

### enhancement chip (Super FX, SA-1)
**Meaning:** An extra processor inside certain cartridges that added abilities the console lacked, such as 3D drawing or faster computation. Emulators and ports must emulate or recompile its code as well, or the games using it don't run.
**Usage:** "It needs Super FX support, the main CPU code alone draws nothing."
**Related:** Super Nintendo (SNES), cartridge mapper (memory mapper), source platform (original platform)
**Plain:** Some game cartridges carried their own extra brain. Imitating the console isn't enough for these games.
**Simple:** A birthday card with a built-in music chip: copying the paper alone leaves it silent.

### optical drive behavior (seek time)
**Meaning:** The delays of reading from disc, including moving the read head and streaming speed. Some games silently depend on them, so loading data instantly in an emulator or port can expose race conditions or break music and cutscene timing.
**Usage:** "It hangs only with instant loading, the code assumes seek time gives the sound thread a head start."
**Related:** race condition, PlayStation 1 (PS1, PSX), speed versus original (slowdown preservation)
**Plain:** Old disc drives were slow, and some games got used to that. When loading becomes instant, things can happen in the wrong order.
**Simple:** A host who sets the table while guests climb slow stairs is caught out when an elevator is installed.

### Transfer Pak and Rumble Pak (controller accessories)
**Meaning:** Nintendo 64 add-ons that plugged into the controller, the Rumble Pak for vibration and the Transfer Pak for reading Game Boy cartridges. Ports map rumble to modern controllers, and must emulate Transfer Pak features with a file or leave them out.
**Usage:** "Rumble Pak support is done, but the Transfer Pak unlocks need a different solution."
**Related:** Nintendo 64 (N64), XInput and DirectInput, Expansion Pak (N64 memory expansion)
**Plain:** Old plug-in extras for the controller. A new version of the game has to imitate them somehow or do without.
**Simple:** Moving into a new home and deciding whether an old gadget gets a modern stand-in or stays behind.

### region lock (region coding, NTSC and PAL versions)
**Meaning:** Checks that limit software to consoles from one region, alongside real differences between NTSC and PAL releases in language, frame rate and resolution. Port projects note which release they are based on, since addresses, assets and timing differ.
**Usage:** "We only support the NTSC release for now, the PAL one has different offsets."
**Related:** PAL speed difference (50 Hz vs 60 Hz), region and revision differences (version differences), source platform (original platform)
**Plain:** Games were sold in different versions for different parts of the world. NTSC and PAL were the two main old television standards.
**Simple:** The same appliance sold with different plugs in different countries, and it only fits the sockets at home.

### PAL speed difference (50 Hz vs 60 Hz)
**Meaning:** The slowdown in many PAL releases, whose games ran on 50 Hz televisions without adjusting logic written for 60 Hz. Gameplay and music can be about a sixth slower, and ports choose whether to keep that or correct it.
**Usage:** "Speedrunners notice the PAL speed difference right away, so the port lets you pick."
**Related:** frame rate dependent logic (physics tied to frame rate), vsync and refresh rate, region lock (region coding, NTSC and PAL versions)
**Plain:** European televisions redrew the picture less often, and many games simply ran slower there as a result.
**Simple:** The same record played on a turntable that spins a bit too slowly: every song drags.

### devkit (development kit)
**Meaning:** A version of a console, with matching software, that makers give developers for building and debugging games. For porting and decompilation, devkit builds and debug libraries can contain symbols or messages missing from retail versions.
**Usage:** "That prototype only boots on a devkit, but its debug text explains a lot of the code."
**Related:** SDK version, debug build leak (unstripped build), original hardware testing
**Plain:** A special console for game makers with extra tools for finding bugs. Programs built for it often reveal more about themselves.
**Simple:** A car fitted with a glass hood for the test drivers, so you can watch the engine work.

### SDK version
**Meaning:** The release of the vendor's software development kit that a program was built with. It determines the compiler and library code inside the binary, so decomp projects identify it to pick the right compiler and recognize library functions.
**Usage:** "Check the SDK version strings first, then we know which compiler to match against."
**Related:** devkit (development kit), byte matching (byte-identical matching), code generation quirk (codegen quirk)
**Plain:** SDK means software development kit, the toolbox a console maker hands out. Knowing which edition was used helps rebuild a program accurately.
**Simple:** To recreate a dish, it helps to know which edition of the cookbook the chef used.

### arcade board
**Meaning:** The circuit board inside an arcade machine, often designed around particular games with its own processors, sound chips and protection. Emulating or porting an arcade title means recreating that specific hardware, and many boards differ substantially.
**Usage:** "The arcade board has a second CPU just for sound, which the home port never had."
**Related:** Zilog Z80, Motorola 68000 (68k), source platform (original platform)
**Plain:** The electronics inside an arcade cabinet. Unlike home consoles, they vary from machine to machine.
**Simple:** Custom-built kitchens rather than one standard model: each must be studied on its own.
