# Debugging Tools

Interactive debuggers, disassemblers and instrumentation frameworks used to reason about binaries.

### IDA Pro
**Meaning:** A commercial interactive disassembler and decompiler with a large plugin and scripting ecosystem.
**Usage:** "Open it in IDA and rename the dispatcher before the decompiler output makes sense."
**Related:** decompiler, Hex-Rays, IDAPython, Ghidra

### Ghidra
**Meaning:** An open-source reverse-engineering suite from the NSA with disassembler, decompiler and collaborative features.
**Usage:** "Ghidra's headless mode scripted the rename pass over the whole firmware image."
**Related:** IDA Pro, decompiler, P-code, headless analysis

### Binary Ninja
**Meaning:** A commercial reversing platform known for its intermediate languages and clean API.
**Usage:** "Binary Ninja lifted the ARM code to its MLIL and the loop structure popped out."
**Related:** lifting, IL, decompiler, API

### x64dbg
**Meaning:** A free open-source debugger for Windows x64 and x86, succeeding OllyDbg workflows.
**Usage:** "x64dbg caught the breakpoint on the unpacked entry point."
**Related:** debugger, WinDbg, OllyDbg, breakpoint

### WinDbg
**Meaning:** Microsoft's debugger family with kernel and user-mode debugging and crash dump analysis.
**Usage:** "Load the crash dump in WinDbg and let the symbolication finish."
**Related:** kernel debugger, crash dump, !analyze, symbol server

### OllyDbg
**Meaning:** A classic 32-bit Windows user-mode debugger historically used for unpacking and cracking exercises.
**Usage:** "OllyDbg's hardware breakpoints got past the integrity check."
**Related:** x64dbg, debugger, unpacking, plugin

### IDAPython
**Meaning:** The Python scripting interface inside IDA Pro for automating analysis and renaming.
**Usage:** "An IDAPython script named every API import from the IAT."
**Related:** IDA Pro, scripting, automation, plugin

### Hex-Rays decompiler (Hex-Rays)
**Meaning:** IDA Pro's decompiler plugin that produces C-like pseudocode.
**Usage:** "Recompile in Hex-Rays after retyping the struct to see the fields."
**Related:** IDA Pro, pseudocode, decompilation

### Ghidra headless analyzer
**Meaning:** Ghidra's command-line mode that analyzes binaries without the GUI.
**Usage:** "Headless analysis ran the import script over four hundred samples overnight."
**Related:** Ghidra, automation, batch analysis

### Frida
**Meaning:** A dynamic instrumentation toolkit that injects a JavaScript/C runtime into a live process for hooking and tracing.
**Usage:** "A Frida script hooked the verify function and printed its arguments."
**Related:** instrumentation, hooking, JavaScript, stalker

### Frida Stalker
**Meaning:** Frida's instruction-level tracer that follows execution (block/loop following) inside a target process.
**Usage:** "Stalker followed the generation of the key inside the obfuscated routine."
**Related:** Frida, tracing, instrumentation

### Frida spawn
**Meaning:** Launching a target with Frida already attached, before its early checks run.
**Usage:** "Spawn-gate the app so Frida hooks `dlopen` before the real library loads."
**Related:** Frida, attach, instrumentation

### debugger plugin
**Meaning:** An extension module that adds features like tracers, unpackers or anti-anti-debug helpers to a debugger.
**Usage:** "The debugger plugin hid the debug registers from the timing check."
**Related:** plugin, ScyllaHide, TitanHide, automation

### ScyllaHide
**Meaning:** An anti-anti-debug plugin for x64dbg/OllyDbg that hides debugger artifacts.
**Usage:** "With ScyllaHide on, the process stopped behaving differently under the debugger."
**Related:** debugger plugin, anti-debug, OllyDbg, x64dbg

### TitanHide
**Meaning:** A kernel-driver anti-anti-debug tool that hides debug objects and registers.
**Usage:** "TitanHide defeated the `NtQueryInformationProcess` checks."
**Related:** anti-debug, kernel driver, debugger plugin

### strong debugging (ring -1 / hypervisor debugging)
**Meaning:** Debugging from a heavier privilege level (kernel or hypervisor) that user-mode checks may not see.
**Usage:** "Hypervisor-level debugging saw the code before the packer stub ran."
**Related:** kernel debugger, VM introspection, anti-debug

### kernel debugger (KD)
**Meaning:** A debugger attached to the operating system kernel for drivers and early boot code.
**Usage:** "KD broke in on the driver load and stepped the filter callback."
**Related:** WinDbg, driver, breakpoint, symbol server

### symbol server
**Meaning:** A store that serves debug symbols (PDBs) on demand to debuggers by matching build identity.
**Usage:** "Point WinDbg at the symbol server and the dump names every frame."
**Related:** PDB, public symbols, symbolication, WinDbg

### !analyze extension
**Meaning:** WinDbg's automated crash analysis command that reports the likely faulting frame and cause.
**Usage:** "Run `!analyze -v` first; it usually names the bad pointer."
**Related:** WinDbg, crash dump, backtrace

### time-travel debugging (TTD)
**Meaning:** Recording execution so a debugger can replay and move backwards through history.
**Usage:** "TTD rewound ten seconds to the write that corrupted the object."
**Related:** record and replay, snapshot, tracing

### snapshot debugging
**Meaning:** Capturing full state at a point so the session can be resumed or shared.
**Usage:** "I snapshotted right after unpacking; every session starts there now."
**Related:** time-travel debugging, dump, state

### remote debugging
**Meaning:** Debugging a target on another machine or device over a network or serial link.
**Usage:** "Remote debugging over the stub let us step the embedded target."
**Related:** gdbserver, stub, kernel debugger, JTAG

### gdbserver
**Meaning:** A small server on the target that serves a remote GDB connection for debugging.
**Usage:** "Start gdbserver on the board, then connect GDB from the host."
**Related:** remote debugging, GDB, stub, embedded debugging

### GDB
**Meaning:** The GNU debugger supporting many architectures, local and remote targets, and scripting in Python.
**Usage:** "GDB's Python frames printed the argument struct at every hit."
**Related:** gdbserver, LLDB, remote debugging

### LLDB
**Meaning:** The LLVM project's debugger with a strong scripting and expression evaluation model.
**Usage:** "LLDB's expression parser computed the checksum from the live frame."
**Related:** GDB, breakpoint, scripting

### Python scripting (debugger scripting)
**Meaning:** Automating a debugger from Python to set breakpoints, dump memory and annotate.
**Usage:** "Python scripting renamed two thousand functions from the recovered signature database."
**Related:** IDAPython, GhidraScript, automation, Frida

### GhidraScript
**Meaning:** Ghidra's scripting layer (Java/Python) for analyzer and decompiler extensions.
**Usage:** "A GhidraScript pass applied the struct definitions before decompiling."
**Related:** Ghidra, automation, local types

### analysis database (IDA database / .idb / .i64)
**Meaning:** The saved state of a disassembler's analysis, names, comments and types for one binary.
**Usage:** "Keep the analysis database versioned; the comments are the findings."
**Related:** project file, renaming, comments, bookmarks

### bookmark
**Meaning:** A marked address in an analyzer for quick return to interesting locations.
**Usage:** "Bookmark the decrypt call; there are forty of them."
**Related:** comment, renaming, analysis database

### comment (analysis comment)
**Meaning:** A free-text annotation attached to an address, instruction or function.
**Usage:** "Leave a comment on the branch explaining why the condition must be true."
**Related:** bookmark, renaming, analysis database

### graph view
**Meaning:** The control-flow graph presentation of a function, with basic blocks as nodes.
**Usage:** "Graph view made the loop nest obvious in a way the text listing did not."
**Related:** control-flow graph, basic block, disassembly view

### disassembly view
**Meaning:** The linear assembly listing presentation of a function or address range.
**Usage:** "Switch to disassembly view to check the exact flags the last instruction sets."
**Related:** graph view, listing, pseudocode

### pseudocode view
**Meaning:** The decompiler's C-like presentation of a function.
**Usage:** "Pseudocode view is faster once the prototypes and structs are right."
**Related:** decompiler, disassembly view, graph view

### hex view
**Meaning:** A raw byte-oriented view of file or memory regions.
**Usage:** "The hex view showed the overlay starts right after the last section."
**Related:** hexdump, overlay, section, raw data

### memory map (memory map view)
**Meaning:** A display of loaded regions with addresses, permissions and module ownership.
**Usage:** "The memory map showed a private executable region with no module: that's the unpacked payload."
**Related:** section, allocation, dump, introspection

### watch window
**Meaning:** A debugger pane listing monitored expressions, addresses or registers.
**Usage:** "Add the counter to the watch window and run to the next tick."
**Related:** watchpoint, watch list, expression

### registers window
**Meaning:** The debugger pane showing general-purpose and status registers of the stopped thread.
**Usage:** "The registers window proves RCX still holds the object pointer."
**Related:** context, register dump, breakpoint

### stack window
**Meaning:** The debugger pane showing stack contents around the current frame.
**Usage:** "The stack window shows the saved return address and the spill slots."
**Related:** call stack, stack frame, frame pointer

### threads window
**Meaning:** The debugger pane enumerating threads, their state and current frame.
**Usage:** "Switch in the threads window to the worker that owns the lock."
**Related:** thread enumeration, call stack, context

### expression evaluator
**Meaning:** The debugger feature that evaluates C-like expressions against the stopped process.
**Usage:** "Evaluate `*(int*)(rcx+0x10)` to read the field without stepping."
**Related:** watch window, scripting, context

### conditional execution logging
**Meaning:** Recording state at a breakpoint only when other conditions hold (see logging breakpoints).
**Usage:** "Log conditionally on the thread id so the trace stays readable."
**Related:** logging breakpoint, conditional breakpoint, tracing

### dumpbin
**Meaning:** Microsoft's command-line tool for inspecting PE headers, imports and exports.
**Usage:** "dumpbin /headers confirmed the subsystem and the large-address-aware flag."
**Related:** PE header, imports, tooling

### Dependency Walker / Dependencies
**Meaning:** Tools that list a binary's DLL dependencies and forwarded exports.
**Usage:** "Dependencies flagged the missing runtime DLL before first launch."
**Related:** import table, DLL, load error

### Procmon (Process Monitor)
**Meaning:** A Windows tool that traces file, registry and process activity of running programs.
**Usage:** "Procmon caught the program reading a config file we had not seen in strings."
**Related:** API monitoring, tracing, behavioral analysis

### Process Explorer
**Meaning:** A Windows tool showing process trees, threads, handles, DLLs and signatures.
**Usage:** "Process Explorer showed the injected module in the target's module list."
**Related:** module enumeration, handles, threads

### API Monitor
**Meaning:** A tool that hooks and logs WinAPI calls with arguments and return values.
**Usage:** "API Monitor confirmed the key went to the BCrypt hash, not the wire."
**Related:** API monitoring, hooking, tracing

### scylla (IAT fixer)
**Meaning:** A tool that rebuilds an unpacked binary's import table from the dumped image.
**Usage:** "Scylla rebuilt the IAT so the dump loads in a debugger as a normal executable."
**Related:** unpacking, IAT, dump, OEP

### ImpRec (Import REConstructor)
**Meaning:** The classic tool that reconstructs the import table of a dumped, unpacked process.
**Usage:** "ImpRec fixed the imports, then the dump ran standalone."
**Related:** scylla, IAT, unpacking

### LordPE / PE tools
**Meaning:** Utilities for viewing and editing PE headers and sections during unpacking.
**Usage:** "LordPE let me change the entry point to the original entry point in the dump."
**Related:** PE header, section, OEP, dumping

### snapshot comparison
**Meaning:** Diffing debugger or VM state before and after an action to spot created data.
**Usage:** "Snapshot comparison showed the license response the server alone creates."
**Related:** memory diff, VM snapshot, state

### worklist
**Meaning:** An analyst's queue of open questions, targeted functions or unexplored branches.
**Usage:** "Keep a worklist so two analysts do not re-reverse the same dispatcher."
**Related:** triage, bookmark, comment
