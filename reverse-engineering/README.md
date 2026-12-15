# Reverse Engineering

Developer vocabulary for understanding binaries and firmware without source code: static and dynamic analysis, the tools used for it, the countermeasures encountered, hooking and patching, executable formats, protocols, and embedded targets.

Total entries: 670

| File | Entries | Covers |
|---|---|---|
| [static-analysis.md](static-analysis.md) | 99 | Disassembly, decompilation, xrefs, control-flow graphs, calling conventions, imports/exports, signatures, symbols and structure recovery |
| [dynamic-analysis.md](dynamic-analysis.md) | 80 | Breakpoints and watchpoints, stepping and tracing, API monitoring, sandboxing, taint analysis, coverage and symbolic execution |
| [debugging-tools.md](debugging-tools.md) | 51 | IDA Pro, Ghidra, Binary Ninja, x64dbg, WinDbg, OllyDbg, Frida, debugger plugins and time-travel/snapshot debugging |
| [anti-analysis.md](anti-analysis.md) | 71 | Anti-debug and anti-VM checks, timing and exception tricks, packers/crypters/protectors, obfuscation, virtualization and integrity checks |
| [hooking-patching.md](hooking-patching.md) | 82 | Inline, IAT/EAT, GOT and vtable hooks, trampolines and detours, binary patching, NOP sleds, DLL injection and reflective loading |
| [file-formats.md](file-formats.md) | 97 | PE, ELF and Mach-O structure, sections and headers, relocations, TLS callbacks, overlay and resources, loaders and signed binaries |
| [protocol-re.md](protocol-re.md) | 71 | Protocol reverse engineering, message formats and framing, fuzzing, traffic replay, handshakes and crypto identification |
| [firmware-re.md](firmware-re.md) | 119 | Firmware extraction with binwalk, bootloaders and secure boot, embedded debugging (JTAG/SWD/UART), RTOS and memory layout |

Each entry gives a term, a 1-2 sentence meaning, a short realistic usage sentence, and related terms.
