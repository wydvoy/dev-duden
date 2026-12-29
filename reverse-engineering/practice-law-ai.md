# Reversing Practice, AI and Law

Ways of working, AI assistance and the legal side of reverse engineering.

### clean-room design (Chinese wall technique)
**Meaning:** A way to rebuild a product without copying its code: one team studies the original and writes a specification, and a separate team that never saw the original implements it. The separation helps show that the new code was created independently.
**Usage:** "Whoever reads the disassembly must not write the new driver, we're doing this clean-room."
**Related:** emulator reimplementation, DMCA section 1201, behavioral analysis
**Plain:** One group describes what a product does, and another group builds a new one from that description alone.
**Simple:** A friend describes a cake to you, and you bake it without ever seeing the recipe.

### DMCA section 1201 (anti-circumvention, DMCA exemptions)
**Meaning:** The US law against bypassing technical protection on copyrighted works. It has built-in exceptions, for example for interoperability, encryption research and security testing, and temporary exemptions are decided every three years. These are narrow and do not lift the separate ban on distributing circumvention tools.
**Usage:** "The exemption may cover our own repair work, but ask legal before we publish the tool."
**Related:** EU Software Directive, licence clause on reverse engineering, code signing bypass, DRM
**Plain:** A US law that bans breaking copy protection, with a limited list of permitted cases.
**Simple:** A law against picking locks, with a written list of who may do it and when.

### EU Software Directive (Directive 2009/24/EC, decompilation right)
**Meaning:** The EU law on copyright in computer programs. It lets a lawful user observe, study and test a program, and allows decompilation when it is indispensable for interoperability. Contracts cannot take these two rights away, but other uses of the results are limited.
**Usage:** "In the EU we may decompile that interface for interoperability, but only the parts we need."
**Related:** DMCA section 1201, clean-room design, interoperability
**Plain:** European rules that allow rightful users to study a program and, in some cases, take it apart to make other software work with it.
**Simple:** You may open a radio to see which plug fits, but not to copy the radio.

### licence clause on reverse engineering (EULA no-reverse-engineering clause)
**Meaning:** A contract term that forbids decompiling or disassembling a product. How far it binds depends on the country and the purpose, so teams check it before analysing third-party software, even for security work.
**Usage:** "The EULA forbids disassembly, so clear the test with the vendor in writing first."
**Related:** EU Software Directive, DMCA section 1201, vulnerability disclosure, bug bounty program
**Plain:** A line in the terms of use that says you may not take the software apart.
**Simple:** A "no opening" sticker on a device: whether it holds depends on where you live and why.

### security through obscurity
**Meaning:** Relying on a design or secret staying unknown as the main protection. Reverse engineering usually uncovers it sooner or later, so hiding details can slow an attacker but should never be the only defence.
**Usage:** "A hidden admin command in the firmware is security through obscurity, add real authentication."
**Related:** obfuscation, hidden command, defense in depth
**Plain:** Hoping nobody finds out how something works, instead of protecting it properly.
**Simple:** Hiding the house key under the doormat and calling it a lock.

### LLM-assisted reversing (AI-assisted reverse engineering)
**Meaning:** Using a language model to explain decompiled code, suggest names and types, write scripts or summarise functions. It speeds up routine work, but the answers can sound right and be wrong, and uploading confidential binaries may break agreements.
**Usage:** "Let the model propose the names, then check each one against the cross-references."
**Related:** reversing MCP server, neural decompilation, renaming, hallucination
**Plain:** An AI helps to read machine code and explains what it might do. A person still has to check it.
**Simple:** A keen intern who labels every box fast, but sometimes guesses what is inside.

### reversing MCP server (Ghidra MCP, IDA MCP)
**Meaning:** A bridge that gives an AI agent tools inside a disassembler, such as listing functions, reading pseudocode, following cross-references and renaming symbols. The analysed binary is untrusted input, so strings in it could try to mislead the agent.
**Usage:** "Connect the agent through the Ghidra MCP server and let it rename the parser functions."
**Related:** MCP, LLM-assisted reversing, idalib, PyGhidra
**Plain:** A connection that lets an AI assistant operate a program for analysing software by itself.
**Simple:** Giving a helper the keys to the archive instead of reading files to them over the phone.

### neural decompilation (LLM4Decompile, machine learning decompilation)
**Meaning:** Using a trained model to turn assembly into source code, or to clean up a normal decompiler's output. The result reads more naturally, but may not behave like the original, so research measures whether it compiles and passes tests.
**Usage:** "The neural decompiler output looks great, but it dropped the bounds check."
**Related:** decompilation, LLM-assisted reversing, hallucination, Hex-Rays decompiler
**Plain:** An AI translates machine code back into readable program text. It reads well, but can contain mistakes.
**Simple:** A fluent interpreter who sometimes invents a sentence instead of admitting they missed it.

### analysis VM (isolated analysis machine)
**Meaning:** A virtual machine set aside for examining unknown software, with snapshots to return to a clean state and network access that is cut off or simulated. It limits damage, though malware may notice the VM.
**Usage:** "Take a snapshot, run the sample in the analysis VM, then roll back."
**Related:** FLARE-VM and REMnux, anti-VM, FakeNet-NG / INetSim, sandbox
**Plain:** A separate pretend computer for trying out suspicious programs, which can be reset afterwards.
**Simple:** A test kitchen with fireproof walls that is scrubbed clean after every experiment.
