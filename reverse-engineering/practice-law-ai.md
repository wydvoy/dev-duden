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

### reverse engineering (reversing, RE)
**Meaning:** Working out how software or hardware works without its source or documentation, by reading compiled code, watching behavior and testing ideas. It serves security research, interoperability, preservation and debugging. What is allowed depends on law and license terms.
**Usage:** "The vendor is gone and there are no docs, so we'll have to reverse the file format."
**Related:** static analysis, dynamic analysis, interoperability
**Plain:** Figuring out how something was built by studying the finished product.
**Simple:** Tasting a sauce and experimenting until you can write down a recipe that was never published.

### static analysis
**Meaning:** Studying a binary without running it, by reading headers, strings, imports, disassembly and decompiled code. It covers paths that never execute in a test and is safe with malware, but packing, encryption and indirect calls can hide what happens.
**Usage:** "Do static analysis on the strings and imports first, then decide where to set breakpoints."
**Related:** dynamic analysis, reading disassembly, import analysis
**Plain:** Examining a program by reading it, not by running it.
**Simple:** Studying a building's blueprints: you see every room, including ones nobody visits, but not how people actually move.

### dynamic analysis
**Meaning:** Studying a program while it runs, with debuggers, tracers, hooks and monitoring tools, to see real values, decrypted data and actual behavior. It shows only the paths that were exercised, and unknown or malicious code should run in an isolated environment.
**Usage:** "The string is built at run time, just break after the decryption and read it."
**Related:** static analysis, hooking, emulating a single function
**Plain:** Running a program and watching what it does.
**Simple:** Watching a machine work with the cover off: you see which gears really turn, though only for the buttons you pressed.

### vulnerability research
**Meaning:** Searching software or devices for security flaws by reading code, fuzzing and testing inputs, then confirming the impact. It is done with permission or within legal limits, and findings go to the vendor so they can be fixed.
**Usage:** "We fuzz the file parser in the lab and report anything that crashes to the vendor."
**Related:** attack surface mapping, patch diffing, responsible disclosure (coordinated disclosure)
**Plain:** Looking for weak spots in a program before someone with bad intentions finds them.
**Simple:** A hired inspector tries every window of a house and hands the owner a list of the ones that don't latch.

### patch diffing
**Meaning:** Comparing the binaries from before and after an update to find changed functions, often to learn which flaw was fixed. Diffing tools match functions across versions. It helps defenders judge urgency and check whether a fix is complete.
**Usage:** "Diff the old and new DLL, only three functions changed and one got a length check."
**Related:** code similarity, vulnerability research, symbol porting (symbol transfer)
**Plain:** Placing two versions of a program side by side to see what was repaired.
**Simple:** Comparing two photos of a wall: the fresh patch of paint shows where the hole was.

### CTF reversing challenge (rev challenge)
**Meaning:** A capture the flag puzzle where you get a program and must recover a hidden flag or a valid input by analyzing it. Challenges practice reading assembly, undoing encodings, beating anti-debug tricks and scripting solvers in a legal setting.
**Usage:** "The rev challenge checks the input one byte at a time, so we can script it."
**Related:** CTF flag, crackmes.one, writeup
**Plain:** A game for security learners: take apart a small program to find the secret inside. CTF means capture the flag.
**Simple:** A puzzle box made to be opened: someone hid a note inside on purpose and invites you to work out the latch.

### CTF flag
**Meaning:** The secret string that proves a capture the flag challenge was solved, usually in a recognizable format such as a prefix followed by text in braces. In reversing tasks, searching for the prefix or the code comparing your input is a common first move.
**Usage:** "Strings shows nothing with the flag prefix, so it's probably built at run time."
**Related:** CTF reversing challenge (rev challenge), constant lookup (magic constants), writeup
**Plain:** The secret phrase you submit to show you solved a security puzzle.
**Simple:** The stamp hidden at the end of a treasure hunt: showing it proves you really got there.

### writeup
**Meaning:** An article explaining step by step how a binary, protocol or challenge was analyzed, including dead ends, tools and reasoning. Reversers learn methods from them and use them to document work. Good ones leave out sensitive details that would enable harm.
**Usage:** "Read their writeup on the format, they already worked out the header."
**Related:** analysis report, CTF reversing challenge (rev challenge), protocol specification writing
**Plain:** A story of how someone solved a technical puzzle, told so others can follow it.
**Simple:** A hiker's trip report: which path they took, where they got lost, and what finally led to the summit.

### crackmes.one
**Meaning:** A community website collecting crackmes, small programs written so people can practice reverse engineering legally, with difficulty ratings and user solutions. The files come from strangers, so run them in a virtual machine.
**Usage:** "Try an easy one from crackmes.one before you touch the packed stuff."
**Related:** CTF reversing challenge (rev challenge), writeup, static analysis
**Plain:** A website with practice programs that you are invited to take apart.
**Simple:** A book of lock-picking puzzles with practice locks: made to be opened, so nobody's door is involved.

### interoperability
**Meaning:** Making your own software or hardware work with another product's formats, protocols or interfaces, often by reverse engineering undocumented behavior. It is a common legitimate reason for reversing, and some laws protect it under conditions, so check the rules that apply to you.
**Usage:** "We only need enough of the format for interoperability, not their whole application."
**Related:** open client implementation (compatible client), protocol specification writing, undocumented API
**Plain:** Getting things made by different people to work together.
**Simple:** Measuring a brand's battery slot so your own charger fits it.

### responsible disclosure (coordinated disclosure)
**Meaning:** Reporting a discovered flaw privately to the vendor and giving reasonable time for a fix before publishing details, often with an agreed date and a coordinator. It protects users while making sure the problem isn't ignored.
**Usage:** "Send the vendor the crash details now and agree on a publication date."
**Related:** vulnerability research, bug bounty, writeup
**Plain:** Telling the maker about a security hole first, so it can be fixed before everyone hears about it.
**Simple:** You notice a neighbor's broken lock and tell them quietly, not the whole street, until it's repaired.

### bug bounty
**Meaning:** A program where an organization pays people for reporting security flaws within a stated scope and rules. Reversing is often needed to study apps and firmware. Testing outside the scope may be illegal, and some programs restrict reverse engineering.
**Usage:** "Check the bounty scope first, the mobile app is in but the firmware isn't."
**Related:** responsible disclosure (coordinated disclosure), vulnerability research, attack surface mapping
**Plain:** A reward offered by a company to people who find and report weaknesses in its products.
**Simple:** A "finder's reward" poster for holes in the fence, which also says which parts of the fence you may check.

### trade secret
**Meaning:** Valuable company information kept confidential, such as algorithms or processes, and protected by law against improper acquisition. It limits reversing work: analysis of a lawfully obtained product is often treated differently from breaking a contract or using leaked material, depending on jurisdiction.
**Usage:** "Don't touch the leaked source, that could turn clean reversing into a trade secret problem."
**Related:** reverse engineering (reversing, RE), interoperability, closed source
**Plain:** Know-how a company keeps private and that the law may protect from being taken unfairly.
**Simple:** A family recipe: you may experiment in your own kitchen, but not sneak a look at the locked recipe card.

### software license dongle (hardware key)
**Meaning:** A physical device, usually on USB, that a protected program queries before running or unlocking features. Analysts meet them when keeping old software usable or studying protection. Bypassing one may breach the license or law, even when the dongle has failed.
**Usage:** "The old CAD tool won't start without its dongle, ask the vendor for a replacement first."
**Related:** digital rights management (DRM), HID report descriptor, legacy binary without source
**Plain:** A small plug-in key that a program insists on seeing before it will work.
**Simple:** Like a car key fob: the engine asks for it, and without an answer the car stays still.

### digital rights management (DRM)
**Meaning:** Technical measures that control copying and use of software and media, such as license checks, encryption and tamper detection. Reversers encounter it often, but laws in many countries restrict circumventing it, with only narrow exceptions, so legal advice comes before analysis.
**Usage:** "That module is DRM, stay out of it, our task is the file importer."
**Related:** Denuvo, software license dongle (hardware key), trade secret
**Plain:** Locks built into digital products to stop unauthorized copying or use.
**Simple:** A film rental that only plays on approved players until the rental ends.

### Denuvo
**Meaning:** A commercial anti-tamper product that game publishers add to shield their copy protection and license checks from cracking. It obfuscates and virtualizes parts of the code and checks its environment, which makes analysis slow. Circumventing it is restricted by law in many places.
**Usage:** "The startup code is heavily virtualized, this build ships with Denuvo."
**Related:** digital rights management (DRM), anti-cheat software, anti-tamper
**Plain:** A paid protection layer that makes it harder to pirate or tamper with a game.
**Simple:** A tamper-proof casing with many confusing screws around the lock of a game.

### anti-cheat software
**Meaning:** Protection run alongside online games to block cheating by detecting debuggers, injected code and memory changes, sometimes with a kernel driver. Reversing tools can trigger bans even for harmless research, so analyze games offline or on accounts you can afford to lose.
**Usage:** "Close your debugger before starting the game, the anti-cheat will flag it."
**Related:** kernel driver, hooking, integrity level and UAC
**Plain:** A guard program that watches for players trying to gain an unfair advantage.
**Simple:** An exam supervisor who doesn't ask why you brought a second device, just sends you out.

### analysis report
**Meaning:** The written result of an examination: what the sample or system does, the evidence for each claim, indicators, detection advice and open questions. It starts with a short summary for decision makers and states confidence levels so readers know what is proven.
**Usage:** "Put the verdict and the indicators on the first page of the report, details after."
**Related:** indicator of compromise (IOC), MITRE ATT&CK mapping, writeup
**Plain:** A document that explains what was found and how sure the analyst is.
**Simple:** A home inspection report: the big problems first, photos as proof, and a note on what couldn't be checked.

### renaming and commenting workflow (marking up)
**Meaning:** Gradually making a disassembly readable by renaming functions and variables, setting types and adding comments as understanding grows. Early guesses are marked as such and refined. Each good name makes the callers easier to read.
**Usage:** "Name it even if you're only half sure, prefix it with maybe so we know."
**Related:** variable type setting (set type), reading disassembly, top-down and bottom-up analysis
**Plain:** Writing labels and notes onto unreadable code, little by little, until it makes sense.
**Simple:** Doing a crossword: each word you fill in gives letters that help with the ones around it.

### top-down and bottom-up analysis
**Meaning:** Two ways into an unknown binary. Top-down starts at the entry or main function and follows calls to grasp the structure. Bottom-up starts from interesting strings, imports or constants and walks back through callers. Reversers usually switch between both.
**Usage:** "Main is a mess, go bottom-up from the error string instead."
**Related:** backward tracing (trace to source), import analysis, renaming and commenting workflow (marking up)
**Plain:** You can explore a program from its start downwards, or from an interesting detail backwards.
**Simple:** In a maze you can set off from the entrance, or start at the treasure and trace the path back.

### attack surface mapping
**Meaning:** Listing every way input can reach a program: files it opens, network ports, messages between processes, command line arguments and update channels. It tells a security reviewer which code handles untrusted data and deserves the closest analysis.
**Usage:** "Map the attack surface first: two open ports, a custom file type and a local pipe."
**Related:** vulnerability research, import analysis, named pipe
**Plain:** Making a list of all the doors through which outside data can get into a program.
**Simple:** Before securing a house, you walk around it and count every door, window and mail slot.

### undocumented API
**Meaning:** A function, endpoint or interface that exists and works but has no official description. Reversers recover its parameters by watching callers and reading code. It can change or disappear with any update, so software depending on it needs checks and fallbacks.
**Usage:** "It's an undocumented API, so guard it with a version check."
**Related:** Native API (Nt and Zw functions), version-dependent offset, interoperability
**Plain:** A feature you can use but for which the maker published no instructions and no promises.
**Simple:** An unmarked shortcut through a building: handy today, possibly bricked up tomorrow.

### closed source
**Meaning:** Software distributed only in compiled or otherwise unreadable form, without its source code. Understanding it means working from the binary and its behavior, and the license may restrict reverse engineering.
**Usage:** "The library is closed source, so we read the decompiled output to find the bug."
**Related:** reverse engineering (reversing, RE), legacy binary without source, undocumented API
**Plain:** Programs whose makers keep the original human-readable instructions to themselves.
**Simple:** You can buy the cake and taste it, but the bakery doesn't hand out the recipe.

### legacy binary without source
**Meaning:** An old compiled program that an organization still depends on but whose source is lost or unavailable. Reversing recovers behavior, file formats or a specific bug so it can be patched, wrapped or rewritten, after checking ownership and license.
**Usage:** "The billing tool has no source, so let's document its output format before replacing it."
**Related:** algorithm reimplementation, binary diff patch, interoperability
**Plain:** An old program people still need, with nobody left who has its original code.
**Simple:** A clock that still runs the town hall, with no drawings left: you open it up and sketch how it works.

### ground truth
**Meaning:** Answers you know are correct, used to check an analysis or tool, such as your own test programs compiled with known source, symbols and settings. Comparing decompiler output with them shows what optimization does and where guesses go wrong.
**Usage:** "Compile a tiny program with the same compiler flags so we have ground truth."
**Related:** compiler optimization effects, debug versus release build, signature generation (making FLIRT signatures)
**Plain:** Something you know for sure, which you use to test whether your method gives the right result.
**Simple:** Practicing on a puzzle whose picture is on the box, before trying one without.
