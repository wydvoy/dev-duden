# Debugging Tools

Interactive debuggers, disassemblers and instrumentation frameworks used to reason about binaries.

### IDA Pro
**Meaning:** A commercial interactive disassembler and decompiler with a large plugin and scripting ecosystem.
**Usage:** "Open it in IDA and rename the dispatcher before the decompiler output makes sense."
**Related:** decompiler, Hex-Rays, IDAPython, Ghidra
**Plain:** A paid tool that turns a program's raw machine code into readable listings and rough source code, with many add-ons and scripts.
**Simple:** Like a translator app that turns a page of strange symbols into readable sentences you can mark up.

### Ghidra
**Meaning:** An open-source reverse-engineering suite from the NSA with disassembler, decompiler and collaborative features.
**Usage:** "Ghidra's headless mode scripted the rename pass over the whole firmware image."
**Related:** IDA Pro, decompiler, P-code, headless analysis
**Plain:** A free, open-source toolkit released by the NSA for studying compiled programs. It shows machine code as readable text and supports teamwork.
**Simple:** A free microscope kit several friends share to study the same bug, each adding notes.

### Binary Ninja
**Meaning:** A commercial reversing platform known for its intermediate languages and clean API.
**Usage:** "Binary Ninja lifted the ARM code to its MLIL and the loop structure popped out."
**Related:** lifting, IL, decompiler, API
**Plain:** A paid tool for studying compiled programs, known for converting machine code into simpler in-between forms and offering a clean way to script it.
**Simple:** Turning a messy foreign recipe into simple step-by-step English so the main loop of steps is obvious.

### x64dbg
**Meaning:** A free open-source debugger for Windows x64 and x86, succeeding OllyDbg workflows.
**Usage:** "x64dbg caught the breakpoint on the unpacked entry point."
**Related:** debugger, WinDbg, OllyDbg, breakpoint
**Plain:** A free, open-source debugger (a tool that pauses and inspects running programs) for 32-bit and 64-bit Windows programs, carrying on older OllyDbg habits.
**Simple:** Like pausing a video game mid-jump to look at every number on screen before pressing play.

### WinDbg
**Meaning:** Microsoft's debugger family with kernel and user-mode debugging and crash dump analysis.
**Usage:** "Load the crash dump in WinDbg and let the symbolication finish."
**Related:** kernel debugger, crash dump, !analyze, symbol server
**Plain:** Microsoft's family of debuggers. It can inspect regular programs, the core of Windows itself, and saved snapshots of crashes.
**Simple:** After a game crashes, you open the saved snapshot and see exactly what it was doing.

### OllyDbg
**Meaning:** A classic 32-bit Windows user-mode debugger historically used for unpacking and cracking exercises.
**Usage:** "OllyDbg's hardware breakpoints got past the integrity check."
**Related:** x64dbg, debugger, unpacking, plugin
**Plain:** A classic debugger for 32-bit Windows programs, long used to study how programs unpack and in practice exercises on bypassing copy protection.
**Simple:** An old, well-loved magnifying glass many students still use to learn how toys work inside.

### IDAPython
**Meaning:** The Python scripting interface inside IDA Pro for automating analysis and renaming.
**Usage:** "An IDAPython script named every API import from the IAT."
**Related:** IDA Pro, scripting, automation, plugin
**Plain:** The built-in Python scripting inside IDA Pro. You write small programs to automate analysis, like renaming many functions at once.
**Simple:** Instead of renaming a thousand photos by hand, you write one short rule and every file gets named.

### Hex-Rays decompiler (Hex-Rays)
**Meaning:** IDA Pro's decompiler plugin that produces C-like pseudocode.
**Usage:** "Recompile in Hex-Rays after retyping the struct to see the fields."
**Related:** IDA Pro, pseudocode, decompilation
**Plain:** An add-on for IDA Pro that turns machine code into rough C-like code, which is easier for people to read.
**Simple:** Turning a page of dots and dashes back into plain sentences you can read.

### Ghidra headless analyzer
**Meaning:** Ghidra's command-line mode that analyzes binaries without the GUI.
**Usage:** "Headless analysis ran the import script over four hundred samples overnight."
**Related:** Ghidra, automation, batch analysis
**Plain:** Ghidra running from the command line without its windows, so it can analyze many programs automatically.
**Simple:** A dishwasher cleans a whole stack overnight while you sleep, no one at the sink.

### Frida
**Meaning:** A dynamic instrumentation toolkit that injects a JavaScript/C runtime into a live process for hooking and tracing.
**Usage:** "A Frida script hooked the verify function and printed its arguments."
**Related:** instrumentation, hooking, JavaScript, stalker
**Plain:** A toolkit that slips a small script engine into a program while it runs, so you can watch or change what its functions do.
**Simple:** Clipping a tiny microphone onto a toy robot while it walks, so you hear every command it gets.

### Frida Stalker
**Meaning:** Frida's instruction-level tracer that follows execution (block/loop following) inside a target process.
**Usage:** "Stalker followed the generation of the key inside the obfuscated routine."
**Related:** Frida, tracing, instrumentation
**Plain:** Frida's tracer that follows a running program instruction by instruction, recording which pieces of code run, including through loops.
**Simple:** A shadow follows a runner step by step and writes down every turn they take.

### Frida spawn
**Meaning:** Launching a target with Frida already attached, before its early checks run.
**Usage:** "Spawn-gate the app so Frida hooks `dlopen` before the real library loads."
**Related:** Frida, attach, instrumentation
**Plain:** Starting a program with Frida already attached, so Frida is watching before the program's earliest checks happen.
**Simple:** You start recording before the guest arrives, so you catch them walking in the door.

### debugger plugin
**Meaning:** An extension module that adds features like tracers, unpackers or anti-anti-debug helpers to a debugger.
**Usage:** "The debugger plugin hid the debug registers from the timing check."
**Related:** plugin, ScyllaHide, TitanHide, automation
**Plain:** An add-on that gives a debugger extra features, like tracing, unpacking helpers, or tools that hide the debugger from the program.
**Simple:** Snapping a flashlight onto your magnifying glass so it can do one more job.

### ScyllaHide
**Meaning:** An anti-anti-debug plugin for x64dbg/OllyDbg that hides debugger artifacts.
**Usage:** "With ScyllaHide on, the process stopped behaving differently under the debugger."
**Related:** debugger plugin, anti-debug, OllyDbg, x64dbg
**Plain:** An add-on for x64dbg and OllyDbg that hides the signs a debugger leaves, so the program being studied acts as it normally would.
**Simple:** A wildlife camera in camouflage, so the deer keep acting naturally instead of running away.

### TitanHide
**Meaning:** A kernel-driver anti-anti-debug tool that hides debug objects and registers.
**Usage:** "TitanHide defeated the `NtQueryInformationProcess` checks."
**Related:** anti-debug, kernel driver, debugger plugin
**Plain:** A tool that runs at the deepest level of Windows (as a driver) to hide the leftover signs that a debugger is attached.
**Simple:** A hidden camera built into the wall itself, so nobody in the room can spot it.

### strong debugging (ring -1 / hypervisor debugging)
**Meaning:** Debugging from a heavier privilege level (kernel or hypervisor) that user-mode checks may not see.
**Usage:** "Hypervisor-level debugging saw the code before the packer stub ran."
**Related:** kernel debugger, VM introspection, anti-debug
**Plain:** Debugging from a more powerful layer, like the operating system's core or a layer beneath it, where checks inside the program may not notice it.
**Simple:** Watching a play from the lighting booth above the stage; actors checking the audience never see you.

### kernel debugger (KD)
**Meaning:** A debugger attached to the operating system kernel for drivers and early boot code.
**Usage:** "KD broke in on the driver load and stepped the filter callback."
**Related:** WinDbg, driver, breakpoint, symbol server
**Plain:** A debugger connected to the core of the operating system (the kernel), used to study drivers and the earliest startup code.
**Simple:** A mechanic plugs into the engine itself, not just the dashboard, while the car starts.

### symbol server
**Meaning:** A store that serves debug symbols (PDBs) on demand to debuggers by matching build identity.
**Usage:** "Point WinDbg at the symbol server and the dump names every frame."
**Related:** PDB, public symbols, symbolication, WinDbg
**Plain:** A storage place that hands out debugging labels for a program on request, picking the ones that match the exact build being examined.
**Simple:** A library hands you the exact name-tag sheet for your class photo, so every face gets a name.

### !analyze extension
**Meaning:** WinDbg's automated crash analysis command that reports the likely faulting frame and cause.
**Usage:** "Run `!analyze -v` first; it usually names the bad pointer."
**Related:** WinDbg, crash dump, backtrace
**Plain:** A WinDbg command that automatically studies a crash and reports the most likely place and cause of the failure.
**Simple:** A car's diagnostic reader plugs in and says: the trouble started at the left rear tire.

### time-travel debugging (TTD)
**Meaning:** Recording execution so a debugger can replay and move backwards through history.
**Usage:** "TTD rewound ten seconds to the write that corrupted the object."
**Related:** record and replay, snapshot, tracing
**Plain:** Recording a program's run so a debugger can replay it and move backward to earlier moments.
**Simple:** Rewinding a recorded game match to see the exact moment your character lost health.

### remote debugging
**Meaning:** Debugging a target on another machine or device over a network or serial link.
**Usage:** "Remote debugging over the stub let us step the embedded target."
**Related:** gdbserver, stub, kernel debugger, JTAG
**Plain:** Debugging a program running on another machine or device, connected by a network or a cable.
**Simple:** Guiding a friend's phone repair over a video call, telling them which button to press next.

### gdbserver
**Meaning:** A small server on the target that serves a remote GDB connection for debugging.
**Usage:** "Start gdbserver on the board, then connect GDB from the host."
**Related:** remote debugging, GDB, stub, embedded debugging
**Plain:** A small program on the device being studied that lets GDB on another computer connect and debug it.
**Simple:** A walkie-talkie left beside a robot so you can give it orders from the next room.

### GDB
**Meaning:** The GNU debugger supporting many architectures, local and remote targets, and scripting in Python.
**Usage:** "GDB's Python frames printed the argument struct at every hit."
**Related:** gdbserver, LLDB, remote debugging
**Plain:** The GNU debugger. It can pause and inspect programs on many kinds of processors, locally or on other machines, and can be scripted with Python.
**Simple:** Pausing a running toy train at any station to check what each car carries.

### LLDB
**Meaning:** The LLVM project's debugger with a strong scripting and expression evaluation model.
**Usage:** "LLDB's expression parser computed the checksum from the live frame."
**Related:** GDB, breakpoint, scripting
**Plain:** The debugger from the LLVM project, known for strong scripting and for working out calculations using values from the paused program.
**Simple:** While the game is paused, you ask a calculator to add up your current coins and score.

### Python scripting (debugger scripting)
**Meaning:** Automating a debugger from Python to set breakpoints, dump memory and annotate.
**Usage:** "Python scripting renamed two thousand functions from the recovered signature database."
**Related:** IDAPython, GhidraScript, automation, Frida
**Plain:** Controlling a debugger with Python code, so it can set pause points, save memory and add notes automatically.
**Simple:** Instead of pressing pause on every scene, you set the remote to stop and snapshot whenever a car appears.

### GhidraScript
**Meaning:** Ghidra's scripting layer (Java/Python) for analyzer and decompiler extensions.
**Usage:** "A GhidraScript pass applied the struct definitions before decompiling."
**Related:** Ghidra, automation, local types
**Plain:** Ghidra's scripting layer, written in Java or Python, used to automate or extend its analysis and code-reading features.
**Simple:** Writing a small rule that labels every red block in a huge model, instead of tagging each by hand.

### analysis database (IDA database / .idb / .i64)
**Meaning:** The saved state of a disassembler's analysis, names, comments and types for one binary.
**Usage:** "Keep the analysis database versioned; the comments are the findings."
**Related:** project file, renaming, comments, bookmarks
**Plain:** The saved file holding everything learned about one program in a disassembler: names, comments and data types.
**Simple:** A notebook of all your notes about one puzzle, so you can pick up exactly where you stopped.

### bookmark
**Meaning:** A marked address in an analyzer for quick return to interesting locations.
**Usage:** "Bookmark the decrypt call; there are forty of them."
**Related:** comment, renaming, analysis database
**Plain:** A saved marker on a location in a program, inside an analysis tool, so you can jump back to it quickly.
**Simple:** Sticking a sticky note on page 52 of a thick book so you can flip back instantly.

### comment (analysis comment)
**Meaning:** A free-text annotation attached to an address, instruction or function.
**Usage:** "Leave a comment on the branch explaining why the condition must be true."
**Related:** bookmark, renaming, analysis database
**Plain:** A free-text note attached to a specific spot, instruction or function inside an analysis tool.
**Simple:** A pencil note in a recipe margin beside step four: why this step needs cold butter.

### graph view
**Meaning:** The control-flow graph presentation of a function, with basic blocks as nodes.
**Usage:** "Graph view made the loop nest obvious in a way the text listing did not."
**Related:** control-flow graph, basic block, disassembly view
**Plain:** Showing a function as a map of boxes and arrows: each box is a run of instructions, and arrows show where the code can jump next.
**Simple:** A choose-your-own-adventure book drawn as a map, with arrows from each page to the next choices.

### disassembly view
**Meaning:** The linear assembly listing presentation of a function or address range.
**Usage:** "Switch to disassembly view to check the exact flags the last instruction sets."
**Related:** graph view, listing, pseudocode
**Plain:** Showing a function or memory range as a straight top-to-bottom list of low-level machine instructions.
**Simple:** Reading a recipe as one long numbered list of steps, top to bottom.

### pseudocode view
**Meaning:** The decompiler's C-like presentation of a function.
**Usage:** "Pseudocode view is faster once the prototypes and structs are right."
**Related:** decompiler, disassembly view, graph view
**Plain:** Showing a function as rough C-like code produced by a decompiler, which reads more like normal programming.
**Simple:** Reading a short summary of a long legal contract written in everyday sentences.

### hex view
**Meaning:** A raw byte-oriented view of file or memory regions.
**Usage:** "The hex view showed the overlay starts right after the last section."
**Related:** hexdump, overlay, section, raw data
**Plain:** Showing a file or piece of memory as raw byte values, one after another.
**Simple:** Looking at a picture as a grid of raw color numbers instead of the image itself.

### memory map (memory map view)
**Meaning:** A display of loaded regions with addresses, permissions and module ownership.
**Usage:** "The memory map showed a private executable region with no module: that's the unpacked payload."
**Related:** section, allocation, dump, introspection
**Plain:** A list of a running program's loaded memory areas, showing their addresses, what each may do (read, write, run) and which part owns it.
**Simple:** A mall map showing each store's spot, its owner, and which doors are staff-only.

### watch window
**Meaning:** A debugger pane listing monitored expressions, addresses or registers.
**Usage:** "Add the counter to the watch window and run to the next tick."
**Related:** watchpoint, watch list, expression
**Plain:** A debugger panel listing values, memory spots or processor slots you want to keep an eye on as the program runs.
**Simple:** A scoreboard you set up to show only the numbers you care about during the match.

### registers window
**Meaning:** The debugger pane showing general-purpose and status registers of the stopped thread.
**Usage:** "The registers window proves RCX still holds the object pointer."
**Related:** context, register dump, breakpoint
**Plain:** A debugger panel showing the processor's tiny built-in storage slots (registers) for the paused thread.
**Simple:** Pausing a calculator mid-sum and reading what is currently on its display and memory button.

### stack window
**Meaning:** The debugger pane showing stack contents around the current frame.
**Usage:** "The stack window shows the saved return address and the spill slots."
**Related:** call stack, stack frame, frame pointer
**Plain:** A debugger panel showing the area of memory around the current function, including saved return spots and temporary values.
**Simple:** Looking at a stack of plates to see what's on top and what's just underneath.

### threads window
**Meaning:** The debugger pane enumerating threads, their state and current frame.
**Usage:** "Switch in the threads window to the worker that owns the lock."
**Related:** thread enumeration, call stack, context
**Plain:** A debugger panel listing a program's threads (tasks running side by side), their state and where each one is right now.
**Simple:** A kitchen board showing each cook, whether they're busy or waiting, and which dish they're on.

### expression evaluator
**Meaning:** The debugger feature that evaluates C-like expressions against the stopped process.
**Usage:** "Evaluate `*(int*)(rcx+0x10)` to read the field without stepping."
**Related:** watch window, scripting, context
**Plain:** A debugger feature that works out C-like formulas using values from the paused program.
**Simple:** Pausing a game and asking: what is my gold plus my bank balance right now?

### conditional execution logging
**Meaning:** Recording state at a breakpoint only when other conditions hold (see logging breakpoints).
**Usage:** "Log conditionally on the thread id so the trace stays readable."
**Related:** logging breakpoint, conditional breakpoint, tracing
**Plain:** Recording a program's state at a pause point only when extra conditions are true, keeping the log short and relevant.
**Simple:** A doorbell camera that only saves clips when someone in a red coat walks up.

### dumpbin
**Meaning:** Microsoft's command-line tool for inspecting PE headers, imports and exports.
**Usage:** "dumpbin /headers confirmed the subsystem and the large-address-aware flag."
**Related:** PE header, imports, tooling
**Plain:** Microsoft's command-line tool that shows a Windows program file's header details and the functions it uses or offers.
**Simple:** Reading the label on a box: what's inside, what it needs, and what it provides.

### Dependency Walker / Dependencies
**Meaning:** Tools that list a binary's DLL dependencies and forwarded exports.
**Usage:** "Dependencies flagged the missing runtime DLL before first launch."
**Related:** import table, DLL, load error
**Plain:** Tools that list which shared library files (DLLs) a Windows program needs, including functions passed along from other libraries.
**Simple:** Checking a recipe's ingredient list before cooking and noticing you're out of eggs.

### Procmon (Process Monitor)
**Meaning:** A Windows tool that traces file, registry and process activity of running programs.
**Usage:** "Procmon caught the program reading a config file we had not seen in strings."
**Related:** API monitoring, tracing, behavioral analysis
**Plain:** A Windows tool that records which files, settings and other programs a running program touches.
**Simple:** A security camera log showing every drawer a guest opened while visiting your house.

### Process Explorer
**Meaning:** A Windows tool showing process trees, threads, handles, DLLs and signatures.
**Usage:** "Process Explorer showed the injected module in the target's module list."
**Related:** module enumeration, handles, threads
**Plain:** A Windows tool showing which programs started which, plus each one's threads, open files, loaded libraries and digital signatures.
**Simple:** A family tree of apps on your computer, with notes on what each is holding.

### API Monitor
**Meaning:** A tool that hooks and logs WinAPI calls with arguments and return values.
**Usage:** "API Monitor confirmed the key went to the BCrypt hash, not the wire."
**Related:** API monitoring, hooking, tracing
**Plain:** A tool that records the Windows functions a program calls, with the values sent in and the results returned.
**Simple:** A phone log listing every call made, what was said, and what answer came back.

### scylla (IAT fixer)
**Meaning:** A tool that rebuilds an unpacked binary's import table from the dumped image.
**Usage:** "Scylla rebuilt the IAT so the dump loads in a debugger as a normal executable."
**Related:** unpacking, IAT, dump, OEP
**Plain:** A tool that rebuilds the list of outside functions (the import table) in a program saved from memory after unpacking, so it can load normally.
**Simple:** Rewriting a torn contact list so your phone can call everyone again.

### ImpRec (Import REConstructor)
**Meaning:** The classic tool that reconstructs the import table of a dumped, unpacked process.
**Usage:** "ImpRec fixed the imports, then the dump ran standalone."
**Related:** scylla, IAT, unpacking
**Plain:** A classic tool that rebuilds the list of outside functions a program needs, for a program that was saved from memory after unpacking.
**Simple:** Reprinting the missing ingredient list on a recipe card so anyone can cook it again.

### LordPE / PE tools
**Meaning:** Utilities for viewing and editing PE headers and sections during unpacking.
**Usage:** "LordPE let me change the entry point to the original entry point in the dump."
**Related:** PE header, section, OEP, dumping
**Plain:** Tools for viewing and editing the header and sections of Windows program files, often used while unpacking.
**Simple:** Editing a book's table of contents so it points to where the story truly begins.

### snapshot comparison
**Meaning:** Diffing debugger or VM state before and after an action to spot created data.
**Usage:** "Snapshot comparison showed the license response the server alone creates."
**Related:** memory diff, VM snapshot, state
**Plain:** Comparing a debugger or virtual machine's state before and after an action, to spot data that the action created.
**Simple:** Photographing your desk before and after a visit, then spotting the new note left behind.

### worklist
**Meaning:** An analyst's queue of open questions, targeted functions or unexplored branches.
**Usage:** "Keep a worklist so two analysts do not re-reverse the same dispatcher."
**Related:** triage, bookmark, comment
**Plain:** An analyst's running list of open questions, functions to study and unexplored paths through the code.
**Simple:** A to-do list of unexplored rooms in a game map, crossed off as you check each one.

### dnSpy / ILSpy (.NET decompilers)
**Meaning:** Tools for inspecting .NET assemblies: ILSpy is an open-source decompiler that turns IL back into C#, and dnSpy (now community forks) adds a debugger and in-place editing of compiled assemblies.
**Usage:** "Open the DLL in dnSpy, set a breakpoint in the license method and watch the return value."
**Related:** .NET decompilation, decompiler, debugger, obfuscation
**Plain:** Free programs that turn finished .NET apps back into readable source code and let you step through them while they run.
**Simple:** Like a tool that turns a baked cake back into a readable recipe card.

### readelf
**Meaning:** A command-line tool from GNU binutils that prints the structure of ELF files, including headers, sections, program segments, symbols, relocations and dynamic tags, without disassembling code.
**Usage:** "Run readelf -d to see which shared libraries it actually needs."
**Related:** ELF format (Executable and Linkable Format), objdump, section header (ELF), symtab (ELF symbol table section)
**Plain:** A command that lists what's inside a Linux program file: its parts, labels and the libraries it depends on.
**Simple:** Like reading the table of contents and index of a book without reading the chapters.

### xxd / hexdump (hex dump)
**Meaning:** Command-line tools that print a file's bytes as hexadecimal alongside an ASCII view; xxd can also turn a hex dump back into binary. They are a quick way to inspect headers, magic numbers and raw data.
**Usage:** "Pipe the first 64 bytes through xxd and check the magic number."
**Related:** hex editor (hex editing), hex view, file type detection (magic / file command), endianness
**Plain:** Commands that show the raw contents of a file as numbers, so you can see exactly what bytes are stored inside.
**Simple:** Like looking at a photo's individual pixel values instead of the picture itself.

### Capstone
**Meaning:** An open-source, lightweight disassembly framework supporting many architectures, including x86, ARM, AArch64, MIPS, PowerPC and RISC-V, with bindings for many languages. Numerous reverse-engineering, debugging and binary analysis tools use it as their disassembly engine.
**Usage:** "We use Capstone to disassemble the shellcode in the triage script instead of shelling out to objdump."
**Related:** disassembler, Unicorn engine, objdump, instruction encoding
**Plain:** A free building block that turns raw machine instructions into readable text, used inside many other analysis tools.
**Simple:** Like a translation engine that many different apps quietly use behind the scenes.

### IDA plugin (IDA SDK)
**Meaning:** An extension for the IDA disassembler written in C++ against the IDA SDK or in Python via IDAPython, adding features such as new processor modules, loaders, analysis passes or UI views. Plugins automate repetitive reversing work.
**Usage:** "Write it as an IDA plugin so it adds a menu item that renames every handler in one go."
**Related:** IDA Pro, IDAPython, Ghidra extension, Hex-Rays decompiler (Hex-Rays)
**Plain:** An add-on for a popular commercial tool that studies compiled programs, giving it new features or automating repeated tasks.
**Simple:** Like adding an attachment to a kitchen mixer so it can also knead dough.

### otool
**Meaning:** A macOS command-line tool for inspecting Mach-O binaries, showing headers, load commands, linked libraries, Objective-C metadata and disassembly. Newer Xcode versions implement it on top of llvm-objdump.
**Usage:** "otool -L shows the dylib still links against the old framework path."
**Related:** Mach-O, load command (Mach-O), objdump, Hopper Disassembler
**Plain:** A built-in Mac command that shows what is inside an app's program file, such as which other code libraries it needs.
**Simple:** Like reading the ingredients label on a packaged food to see what went into it.

### PE-bear / CFF Explorer / PEStudio
**Meaning:** Free Windows tools for inspecting Portable Executable files during triage: PE-bear and CFF Explorer view and edit headers, sections, imports and resources, while PEStudio flags suspicious indicators like unusual imports, entropy and embedded strings.
**Usage:** "Open it in PEStudio first; the high-entropy section and tiny import table scream packer."
**Related:** PE format (Portable Executable), import table, Packer / Protector Detection, hex editor (hex editing)
**Plain:** Free tools that show what is inside a Windows program file, such as its sections and the system features it uses, to quickly judge if it looks suspicious.
**Simple:** Like an X-ray scanner at an airport giving a quick look inside a suitcase before deciding to open it.

### System Informer (Process Hacker)
**Meaning:** An open-source Windows tool, formerly Process Hacker, for viewing and managing processes, threads, handles, loaded modules, memory regions, services and network connections in detail. Reverse engineers use it to inspect and dump process memory.
**Usage:** "Use System Informer to find which process holds the file handle and dump that memory region."
**Related:** Process Explorer, x64dbg, Memory Dumping (Runtime Unpacking), WinDbg
**Plain:** A free, detailed alternative to Windows Task Manager that shows everything each running program is doing and using.
**Simple:** Like a building manager's master panel showing every room's lights, doors and water use at once.

### pwndbg / GEF
**Meaning:** Plugins for the GDB debugger that add a rich context display of registers, stack, code and memory, plus commands for heap inspection, searching memory and exploit development. They make GDB much more practical for reverse engineering and CTF work.
**Usage:** "With pwndbg the heap bins show up in one command instead of walking the arena by hand."
**Related:** GDB, heap exploitation, CTF (capture the flag), x64dbg
**Plain:** Free add-ons that make a standard Linux debugging tool show much more useful information at once, especially for security work.
**Simple:** Like adding a full dashboard to a car that only had a speedometer.

### radare2 / rizin (Cutter)
**Meaning:** Open-source reverse-engineering frameworks: radare2 is a scriptable command-line suite for disassembly, debugging, patching and binary analysis, rizin is a fork of it with a cleaner API, and Cutter is the graphical interface built on rizin.
**Usage:** "On the headless box I just use radare2: aaa, then pdf on the function."
**Related:** Ghidra, IDA Pro, disassembler, hex editor (hex editing)
**Plain:** Free toolkits for taking apart and studying compiled programs, with a text command version and a point-and-click version.
**Simple:** Like a mechanic's full toolkit, available both as loose tools and as a neatly organised workbench.

### Ghidra extension
**Meaning:** A packaged module that adds analyzers, loaders, processor definitions, scripts or UI features to Ghidra, typically written in Java and built with Gradle against a specific Ghidra version. Extensions are installed through Ghidra's extension manager.
**Usage:** "Install the loader as a Ghidra extension so the console ROM format opens with the right memory map."
**Related:** Ghidra, GhidraScript, IDA plugin (IDA SDK), Ghidra headless analyzer
**Plain:** An add-on for a free program-analysis tool, giving it new abilities such as understanding a new file type.
**Simple:** Like installing an app on a phone to teach it a new trick.

### Hopper Disassembler
**Meaning:** A commercial disassembler and decompiler for macOS and Linux that analyses Mach-O, ELF and PE binaries for x86-64 and ARM, with good Objective-C and Swift support. It is a popular lower-cost option for reversing Apple binaries.
**Usage:** "Hopper reconstructs the Objective-C method names nicely, so start there for the macOS app."
**Related:** IDA Pro, Ghidra, Mach-O format, decompiler
**Plain:** A paid program, popular on Macs, that turns finished apps back into readable instruction listings and rough code.
**Simple:** Like a magnifying glass made especially for reading the fine print in Apple apps.

### ImHex
**Meaning:** An open-source hex editor for reverse engineering with a pattern language that parses binary data into structured, highlighted fields, plus data inspection, diffing, disassembly and many visualisations. It is used for file format and firmware analysis.
**Usage:** "Write an ImHex pattern for the header and every field gets coloured and named."
**Related:** hex editor (hex editing), binary diffing (binary comparison), firmware
**Plain:** A free tool for viewing and editing a file's raw bytes, which can colour and label the parts once you describe the file's layout.
**Simple:** Like a highlighter set that marks each section of a dense contract once you tell it what to look for.

### Keystone (Keystone Engine)
**Meaning:** An open-source assembler framework that turns assembly text into machine code for many architectures, including x86, ARM, ARM64, MIPS and PowerPC, with bindings for Python and other languages. It is commonly paired with a disassembler and an emulator in scripts.
**Usage:** "I used Keystone to assemble the patch bytes so I didn't have to hand-encode the ARM branch."
**Related:** assembler, disassembler, Unicorn engine, binary patching
**Plain:** A free toolkit that turns human-readable assembly commands into the raw number codes a processor runs, for many types of processors.
**Simple:** Like typing a sentence and getting it back in Morse code, ready to send.

### idalib (IDA as a library, headless IDA)
**Meaning:** Hex-Rays' library that runs IDA's analysis engine and decompiler inside your own Python or C++ program, without the graphical interface. It arrived with IDA 9.0 and suits batch jobs, pipelines and AI agents.
**Usage:** "Use idalib in the nightly job instead of scripting the GUI."
**Related:** IDAPython, Ghidra headless analyzer, PyGhidra, reversing MCP server
**Plain:** It lets your own program use the analysis tool IDA without opening its windows.
**Simple:** Using the engine of a car to drive a pump, without the car around it.

### PyGhidra
**Meaning:** The Python 3 interface to Ghidra, included since version 11.3. It opens Ghidra's programming interface to normal Python scripts and packages, inside the program or from outside. Older Ghidra scripts used Jython, which stops at Python 2.7.
**Usage:** "Rewrite the script for PyGhidra, then we can use the normal Python packages."
**Related:** GhidraScript, Ghidra headless analyzer, idalib, Ghidra
**Plain:** A way to control the analysis tool Ghidra with ordinary, modern Python.
**Simple:** Giving an old machine a standard plug so all your new tools fit.

### Ghidra Server (shared project, multi-user Ghidra)
**Meaning:** A server component that lets several people work on the same Ghidra project with user accounts, check-out, check-in and version history. Changes to names, types and comments are merged on check-in.
**Usage:** "Check in your types to the Ghidra Server so the rest of the team sees them."
**Related:** Ghidra, version control, analysis database, Lumina
**Plain:** A shared store where several people can analyse the same program and combine their notes.
**Simple:** A shared family recipe book that records who changed which page.

### Ghidra Version Tracking
**Meaning:** A Ghidra tool that matches functions and data between two versions of a program and carries over names, comments and types. It saves redoing the work after an update.
**Usage:** "Run Version Tracking against the new build before you rename anything by hand."
**Related:** BinDiff, Diaphora, Function ID, binary diffing
**Plain:** After a program is updated, this tool transfers your earlier notes to the new version.
**Simple:** Moving your handwritten notes into the new edition of a textbook.

### ret-sync (debugger and disassembler sync)
**Meaning:** An open source set of plugins that links a debugger such as WinDbg, GDB or x64dbg with IDA, Ghidra or Binary Ninja. The disassembly follows the current instruction, so notes and live state stay side by side.
**Usage:** "Start ret-sync, then stepping in WinDbg moves the cursor in Ghidra too."
**Related:** WinDbg, x64dbg, rebasing, debugger plugin
**Plain:** A link that keeps two tools at the same spot: one runs the program, the other shows its code.
**Simple:** Karaoke: the highlighted text follows the music.

### GDB remote serial protocol (RSP, gdbstub)
**Meaning:** The simple text protocol GDB uses to control a target through a serial line or network connection: read registers, read memory, set breakpoints, continue. Emulators, debug probes and consoles implement it, so many tools can attach the same way.
**Usage:** "The emulator speaks RSP, so point GDB or Ghidra at its port."
**Related:** gdbserver, QEMU gdbstub kernel debugging, OpenOCD, remote debugging
**Plain:** A common language by which a debugger controls a program on another device.
**Simple:** The hand signals between a crane driver and the person on the ground.

### Decompiler Explorer (Dogbolt)
**Meaning:** A website that runs an uploaded binary through several decompilers and shows the results side by side. It is good for comparing output on small samples, but uploaded files leave your control.
**Usage:** "Throw the test binary into Dogbolt and see which decompiler gets the loop right."
**Related:** decompiler, Compiler Explorer, RetDec, Hex-Rays decompiler
**Plain:** A website that shows how different tools translate the same program back into readable code.
**Simple:** Asking several translators for the same sentence and comparing their versions.

### CyberChef
**Meaning:** A free browser tool for chaining data operations such as Base64, XOR, decompression, hashing and decryption into a recipe. Analysts use it to try decodings quickly without writing a script.
**Usage:** "Paste the blob into CyberChef, From Base64 and then Gunzip should do it."
**Related:** XOR encryption, string decryption, ImHex
**Plain:** A web toolbox where you line up steps to decode or convert data.
**Simple:** A kitchen assembly line: peel, cut, fry, and you can swap the steps around.

### patchelf
**Meaning:** A small tool that changes the loader path, library search path or needed libraries of an existing ELF binary without recompiling. It helps to run a program with a specific libc or to repair moved libraries.
**Usage:** "Use patchelf to point the binary at the libc from the target system."
**Related:** ELF format, dynamic linker, DT_NEEDED, rpath
**Plain:** A tool that changes where a finished Linux program looks for its libraries.
**Simple:** Correcting the address on a letter without rewriting the letter.

### strings (strings tool)
**Meaning:** A command-line tool that prints runs of readable characters found in any file. It is often the first look at an unknown binary, but it misses encrypted and stack-built text, and the GNU version skips UTF-16 unless told otherwise.
**Usage:** "Run strings on it first, there may be a version number or a URL in there."
**Related:** string reference, stack strings, FLOSS, xxd / hexdump
**Plain:** A tool that fishes readable words out of any file.
**Simple:** Shining a torch into a dark box to read whatever labels happen to show.
