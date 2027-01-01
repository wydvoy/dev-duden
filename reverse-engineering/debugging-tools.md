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

### debugger
**Meaning:** A tool that runs or attaches to a program, pauses it at chosen points and shows its registers, memory and call stack. Reversers use it without source code, to confirm what disassembly suggests and to see values that only exist at run time.
**Usage:** "Put it in the debugger and grab the decrypted string right after the function returns."
**Related:** debugging, WinDbg commands (lm, bp, k, dt), Ghidra debugger
**Plain:** A tool that lets you pause a running program and look inside it, one step at a time.
**Simple:** Pausing a video and going frame by frame to see how a magic trick is done.

### IDA Free
**Meaning:** The no-cost edition of the IDA disassembler, limited to x86 and x86-64 programs, with decompilation done through a cloud service and no IDAPython or SDK access. Its license does not allow commercial use.
**Usage:** "For a hobby crackme, IDA Free is enough, just remember decompiling goes to their server."
**Related:** Binary Ninja Python API, CodeBrowser (Ghidra main window), debugger
**Plain:** A free, limited version of a well-known tool for taking programs apart to see how they work.
**Simple:** The free tier of a photo app: the basics work, some tools are only in the paid version.

### CodeBrowser (Ghidra main window)
**Meaning:** Ghidra's main analysis window, combining the disassembly listing, the decompiler view, the symbol tree and other panels. Clicking in one view moves the others to the same place, and renaming or retyping there updates everywhere.
**Usage:** "Open the binary in CodeBrowser and accept the default analysis."
**Related:** Ghidra project, symbol tree, data type manager
**Plain:** The main screen of Ghidra, a free tool for studying programs, where you see the program's insides from several angles.
**Simple:** A map app showing street view and overhead view side by side, both moving together.

### Ghidra project
**Meaning:** The container Ghidra stores on disk with your imported programs, analysis results, names, types and comments. The original file stays unchanged, and a shared project on a server lets several analysts work with versioning.
**Usage:** "Zip up the Ghidra project so the others get all our function names."
**Related:** CodeBrowser (Ghidra main window), data type manager, symbol tree
**Plain:** A saved workspace that holds the programs you're studying and all the notes you made about them.
**Simple:** A detective's case folder: the evidence stays as it is, and your notes collect around it.

### symbol tree
**Meaning:** The panel in Ghidra that lists a program's imports, exports, functions, labels, classes and namespaces. It is the usual starting point: pick an interesting import or export and follow its references into the code.
**Usage:** "Expand the imports in the symbol tree and see who calls the crypto functions."
**Related:** CodeBrowser (Ghidra main window), import table, symbols
**Plain:** A clickable list of all the named parts found inside a program.
**Simple:** The index at the back of a book: find a name, jump to the page.

### data type manager
**Meaning:** Ghidra's window for structures, enums, function signatures and type archives. Applying types from it turns raw offsets in the decompiler into named fields and gives library calls readable parameters.
**Usage:** "Create the struct in the data type manager and apply it to that pointer."
**Related:** CodeBrowser (Ghidra main window), watching a structure change (struct view), symbol tree
**Plain:** The place in Ghidra where you describe the shapes of data, so the program's insides read more clearly.
**Simple:** Adding column headings to a table of bare numbers, so each one suddenly means something.

### Ghidra debugger
**Meaning:** The part of Ghidra that connects to an external debugger such as GDB, LLDB or the Windows debugging engine and shows the running program alongside your static analysis. Names and types you defined appear while you step.
**Usage:** "Use the Ghidra debugger so you see our function names while it runs."
**Related:** debugger, CodeBrowser (Ghidra main window), source-level versus assembly-level debugging
**Plain:** A way to watch a program run inside Ghidra, with all the notes you made while reading it.
**Simple:** Driving a route with your own annotated map, with a dot showing where you are right now.

### Binary Ninja Python API
**Meaning:** The scripting interface of the Binary Ninja disassembler. Scripts can walk functions, basic blocks and its intermediate languages, rename things, patch bytes and run without the graphical window in licenses that allow it.
**Usage:** "I wrote a script with the Binary Ninja Python API to rename all the logging functions."
**Related:** IDA plugin (IDA SDK), r2pipe, IDA Free
**Plain:** A way to give Binary Ninja, a program analysis tool, instructions in the Python programming language so it does repetitive work for you.
**Simple:** Instead of relabeling five hundred folders by hand, you tell an assistant the rule once.

### r2pipe
**Meaning:** A small library that lets a script in Python or another language send commands to radare2 and read back the results, many of them as JSON. It is the usual way to automate radare2 analysis.
**Usage:** "Loop over the samples with r2pipe and dump the strings from each."
**Related:** Binary Ninja Python API, IDA plugin (IDA SDK), string encoding in binaries (ASCII, UTF-8, UTF-16)
**Plain:** A connector that lets your own script operate radare2, a free tool for taking programs apart.
**Simple:** A remote control for the tool: your script presses the buttons and reads the screen.

### WinDbg commands (lm, bp, k, dt)
**Meaning:** Short typed commands of the Windows debugger. lm lists loaded modules, bp sets a breakpoint, k shows the call stack and dt displays a data type or structure using symbols.
**Usage:** "Type k when it breaks and paste me the stack."
**Related:** symbol path (loading symbols, .sympath), debugger, kernel debugging over network (KDNET)
**Plain:** Brief keywords you type to tell a Windows inspection tool what to show or where to pause.
**Simple:** Like keyboard shortcuts: a couple of letters instead of hunting through menus.

### Immunity Debugger
**Meaning:** An older 32-bit Windows user-mode debugger, based on an OllyDbg-style interface, with built-in Python scripting. It still appears in exploit development courses and old write-ups, while newer work mostly uses actively maintained debuggers.
**Usage:** "The tutorial uses Immunity Debugger, but x64dbg can do the same steps."
**Related:** debugger, edb (Evan's Debugger), IDA plugin (IDA SDK)
**Plain:** An older tool for pausing and inspecting Windows programs that can be automated with Python scripts.
**Simple:** An old but familiar toolbox that still shows up in many how-to videos.

### edb (Evan's Debugger)
**Meaning:** A graphical debugger for Linux whose layout resembles OllyDbg, with disassembly, registers, stack and memory in one window and support for plugins. It is aimed at working on binaries without source code.
**Usage:** "If you miss the OllyDbg layout on Linux, try edb."
**Related:** debugger, Immunity Debugger, ptrace_scope
**Plain:** A point-and-click tool for inspecting running programs on Linux.
**Simple:** A car's diagnostic screen that shows all the gauges at once.

### Visual Studio debugger without source
**Meaning:** Using Visual Studio to attach to a program you have no code for and step through it in the disassembly window, with register and memory views. It works for quick checks, but dedicated tools offer far more for analysis.
**Usage:** "You can check that crash with the Visual Studio debugger without source, just open the disassembly view."
**Related:** source-level versus assembly-level debugging, symbol path (loading symbols, .sympath), debugger
**Plain:** A programmer's everyday tool can also pause and inspect programs whose original code you don't have.
**Simple:** Using a kitchen knife to open a box: it works, though a box cutter would be better.

### Process Monitor filter
**Meaning:** Rules in the Windows Process Monitor tool that show only matching events, for example by process name, operation or path. Without them the millions of file, registry and process events bury what the target actually does.
**Usage:** "Add a Process Monitor filter for the sample's process name before you run it."
**Related:** Sysinternals, file system activity, process tree
**Plain:** A setting that hides everything except the activity of the program you care about.
**Simple:** Searching your bank statement for one shop instead of reading every line.

### Autoruns
**Meaning:** A Sysinternals tool that lists programs, services, drivers, scheduled tasks and other entries that start automatically on Windows. Analysts compare its output before and after running a sample to find how it persists.
**Usage:** "Save an Autoruns snapshot first, then we can see what the installer added."
**Related:** Sysinternals, clean snapshot (revert the VM), registry hive
**Plain:** A tool that shows everything that starts by itself when a Windows computer is switched on or a user signs in.
**Simple:** Checking which alarms are set on your phone, including ones you didn't set yourself.

### Sysinternals
**Meaning:** Microsoft's free collection of Windows inspection tools, including Process Monitor, Process Explorer, Autoruns and Strings. Reversers use them to observe what a program does before and alongside reading its code.
**Usage:** "Grab the Sysinternals tools and watch what it touches before opening it in a disassembler."
**Related:** Autoruns, Process Monitor filter, process handles (handle list)
**Plain:** A free toolbox from Microsoft for seeing what is really going on inside a Windows computer.
**Simple:** A mechanic's set of gauges: plug them in and watch what the engine does.

### Resource Hacker
**Meaning:** A Windows tool for viewing, extracting and editing the resources stored in programs and DLLs, such as icons, dialogs, menus, strings and version information. It helps with triage and shows embedded data that may hide a second file.
**Usage:** "Open it in Resource Hacker, there's a suspiciously large blob in the resources."
**Related:** executable file (EXE), self-extracting archive (SFX), binary file
**Plain:** A tool for looking at and changing the pictures, texts and windows packed inside a Windows program.
**Simple:** Opening the back of a photo frame to see what else was tucked in behind the picture.

### nm
**Meaning:** A command-line tool that lists the symbols of object files, libraries and executables with their addresses and types. On a stripped binary the normal list is empty, but the dynamic symbols may still be shown with the -D option.
**Usage:** "Run nm -D on the library to see which functions it exports."
**Related:** symbols, c++filt and undname, ldd
**Plain:** A command that prints the list of named parts inside a program file.
**Simple:** Reading the labels on a fuse box to learn which circuits it has.

### ldd
**Meaning:** A Linux command that prints which shared libraries a program needs and where they would be loaded from. Some implementations may run code from the file while doing so, so for untrusted samples read the ELF headers instead.
**Usage:** "Don't run ldd on the sample, check its needed libraries with readelf."
**Related:** static versus dynamic linking, RPATH and RUNPATH, LD_DEBUG
**Plain:** A command that shows which other code files a Linux program depends on. It shouldn't be used on files you don't trust.
**Simple:** A recipe's shopping list, showing what else must be in the house before you can cook.

### c++filt and undname
**Meaning:** Tools that turn mangled C++ symbol names back into readable signatures, c++filt for the GCC and Clang style and undname for the Microsoft style. The result reveals class names and parameter types.
**Usage:** "Pipe that symbol through c++filt and you'll get the class and argument types."
**Related:** symbols, nm, import table
**Plain:** Tools that decode the cryptic names C++ programs use internally into names a person can read.
**Simple:** Expanding a parcel tracking code back into sender, receiver and contents.

### symbol path (loading symbols, .sympath)
**Meaning:** The list of local folders and symbol servers where a Windows debugger looks for PDB files, set in WinDbg with .sympath. With correct symbols, stacks and structures of system libraries show real names.
**Usage:** "Your stack is just offsets, fix the symbol path and reload."
**Related:** WinDbg commands (lm, bp, k, dt), GUID and age, debug information
**Plain:** A setting that tells the inspection tool where to find the files that translate raw locations into readable names.
**Simple:** Telling your phone where your contacts are stored, so calls show names instead of numbers.

### source-level versus assembly-level debugging
**Meaning:** Source-level debugging steps through lines of the original code using debug information, while assembly-level debugging steps through individual processor instructions. Reversers usually only have the second, sometimes helped by a decompiler view.
**Usage:** "No source here, so it's assembly-level debugging with the decompiler next to it."
**Related:** debugger, debug information, Visual Studio debugger without source
**Plain:** You can follow a program in the words its author wrote, or, without those, in the tiny steps the processor takes.
**Simple:** Following a dance from the choreographer's notes, or by watching each single foot movement.

### WinAppDbg and pykd
**Meaning:** Two separate Python tools for scripting Windows debugging. WinAppDbg is a library for attaching to processes, setting breakpoints and reading memory, while pykd connects Python to the WinDbg engine, as a module or as a debugger extension.
**Usage:** "Script it with pykd so we don't click through every breakpoint hit."
**Related:** WinDbg commands (lm, bp, k, dt), debugger, Binary Ninja Python API
**Plain:** Add-ons that let a Python script control the inspection of Windows programs automatically.
**Simple:** Setting up a robot to press "pause, note, continue" for you a thousand times.

### Volatility
**Meaning:** An open-source framework that analyzes memory images of a computer, listing processes, loaded modules, network connections and signs of injected code. Reversers use it to recover unpacked or injected code that never existed as a file.
**Usage:** "Run Volatility on the memory image and dump the injected region for analysis."
**Related:** memory scanning (value scan), packer, core dump
**Plain:** A tool that studies a saved copy of a computer's working memory to see what was running at that moment.
**Simple:** Examining a photo of a busy desk to work out what someone was doing.

### mitmproxy
**Meaning:** An open-source intercepting proxy that shows and can modify HTTP and HTTPS traffic of a test device that trusts its certificate. It is scriptable in Python and helps reverse an app's private API.
**Usage:** "Point the test phone at mitmproxy and record what the app sends at login."
**Related:** Burp Suite, certificate pinning, SSL key log (SSLKEYLOGFILE)
**Plain:** A go-between that lets you read what your own test device sends over the internet, even though it is normally encrypted.
**Simple:** You route your test letters through your own desk and open them before sending them on.

### Burp Suite
**Meaning:** A web testing toolkit built around an intercepting proxy, in which you can view, change and replay requests. Reversers use it to learn how an app talks to its server and what the server accepts, on systems they are allowed to test.
**Usage:** "Catch the request in Burp Suite and replay it with a different item ID on the test server."
**Related:** mitmproxy, certificate pinning, network activity
**Plain:** A tool that sits between an app and the internet so a tester can see and edit the messages passing through.
**Simple:** Proofreading and editing a form at the counter before the clerk receives it.

### objection
**Meaning:** A command-line toolkit built on Frida for exploring mobile apps at run time, with ready commands for listing classes, browsing app storage and turning off certificate pinning on test devices.
**Usage:** "Use objection to poke around the app's classes before writing your own script."
**Related:** Frida script (Interceptor), frida-trace, certificate pinning
**Plain:** A ready-made toolbox for looking inside a running phone app without writing your own code first.
**Simple:** A starter kit with the common tools already assembled, so you don't have to forge your own.

### apktool
**Meaning:** A tool that decodes Android APK files into readable resources, the manifest and smali code, and can rebuild them after changes. A rebuilt app must be signed again before a device will install it.
**Usage:** "Decode it with apktool and check the manifest for exported components."
**Related:** APK, DEX file, root and jailbreak detection
**Plain:** A tool that unpacks an Android app so you can read it, and can pack it back together.
**Simple:** Taking apart a toy kit, reading the parts list, then putting it back in the box.

### Compiler Explorer (Godbolt)
**Meaning:** A website that shows the assembly a chosen compiler produces for source code you type in, with lines color-matched. Reversers use it to learn how loops, switches, divisions and classes look after compilation.
**Usage:** "Type that switch into Compiler Explorer and see if it produces the same jump table."
**Related:** assembly language (ASM), bytecode versus machine code, pattern-based deobfuscation (peephole cleanup)
**Plain:** A website where you write a bit of code and instantly see the low-level steps it turns into.
**Simple:** A translator showing your sentence and the foreign one side by side, so you learn the patterns.

### dotPeek
**Meaning:** A free .NET decompiler and assembly browser that turns DLLs and EXEs back into C# code and lets you navigate usages. It can also export the result as a project.
**Usage:** "Open the DLL in dotPeek, it's .NET so you'll get almost the original C#."
**Related:** .NET assembly, CLR header (COR20 header), .NET Reactor and Dotfuscator
**Plain:** A free tool that turns programs built with Microsoft's .NET platform back into readable code.
**Simple:** Turning a recording of a song back into sheet music you can read.

### Recaf and Bytecode Viewer
**Meaning:** Open-source tools for inspecting and editing Java bytecode. They open JAR and class files, show several decompilers' output or the raw instructions, and let you change a class and save it again.
**Usage:** "Patch that method in Recaf and repackage the JAR for a test."
**Related:** Java class file (CAFEBABE), constant pool, bytecode versus machine code
**Plain:** Tools for reading and changing programs written for Java when you don't have their original code.
**Simple:** An editor that opens a sealed document, lets you fix one line and seals it again.

### process handles (handle list)
**Meaning:** The table of operating system objects a process currently has open, such as files, registry keys, mutexes and other processes. Listing them with tools like Process Explorer shows what a program is working with, and a distinctive mutex name can identify malware.
**Usage:** "Check the handle list, it has a strange named mutex and an open handle to another process."
**Related:** Sysinternals, process tree, file system activity
**Plain:** A list of all the things a running program is currently holding open.
**Simple:** The keys on a janitor's belt show which rooms they can get into right now.

### kernel debugging over network (KDNET)
**Meaning:** Windows support for debugging a target machine's kernel from a second computer over a network connection, used with WinDbg. It is the common setup for analyzing drivers inside a virtual machine, since pausing the kernel freezes the whole target.
**Usage:** "Set up KDNET on the test VM so we can step through the driver from the host."
**Related:** debugger, debug object and debug port, WinDbg commands (lm, bp, k, dt)
**Plain:** Inspecting the core of one Windows computer from another one through a network connection.
**Simple:** A surgeon can't operate on themselves, so a second person stands outside and does the work.
