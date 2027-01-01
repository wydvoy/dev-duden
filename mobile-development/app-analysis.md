# App Analysis

### Static Analysis
**Meaning:** Examining an app's code and resources without running it. Tools decompile bytecode, scan manifests, and search for secrets, dangerous APIs, and weak crypto.
**Usage:** "Static analysis flagged the hard-coded API key in the strings file."
**Related:** Dynamic Analysis, Decompilation, SAST, jadx
**Plain:** Examining an app's code and files without running it. Tools turn the app back into readable code, read its settings files, and look for hidden passwords, risky features and weak encryption.
**Simple:** You read a recipe card closely without cooking, and spot that it calls for a spoiled ingredient.

### Dynamic Analysis
**Meaning:** Observing app behavior while it runs on a device or emulator. Runtime hooks, traffic capture, and filesystem monitoring reveal actual behavior.
**Usage:** "Dynamic analysis shows the exfiltration only happens after login."
**Related:** Static Analysis, Instrumentation, Frida, Traffic Interception
**Plain:** Watching what an app actually does while it runs on a phone or simulated phone, by tracking its function calls, network traffic and saved files.
**Simple:** Instead of reading the recipe, you watch the cook and notice they secretly add salt only after guests arrive.

### Decompilation
**Meaning:** Converting compiled bytecode back into readable source-like code. Android apps decompile from DEX to Java; iOS apps yield disassembly and pseudocode.
**Usage:** "Decompile the APK with jadx and read the login flow in Java."
**Related:** DEX, Disassembly, jadx, APKTool
**Plain:** Turning an app's compiled code (the version computers run) back into something close to readable source code. Android apps come back as Java; iPhone apps give rougher, lower-level listings.
**Simple:** You take a baked cake and work out a rough recipe for it by tasting and picking it apart.

### jadx
**Meaning:** A popular DEX-to-Java decompiler with GUI and search. jadx reconstructs control flow and resources for Android analysis.
**Usage:** "Search the jadx output for the encryption key initialization."
**Related:** Decompilation, APKTool, DEX, Java Decompiler
**Plain:** A popular tool that turns Android app code back into readable Java, with a window to browse and search it. It also rebuilds the app's program flow and resource files.
**Simple:** You open an app file in a viewer and read its login screen's instructions almost like ordinary written code.

### apktool
**Meaning:** A tool decoding APK resources and smali disassembly for inspection and repackaging. apktool rebuilds binary resources after edits.
**Usage:** "Decode with apktool, patch the smali, rebuild, and re-sign."
**Related:** Smali, Repackaging, jadx, Resource Decoding
**Plain:** A tool that unpacks an Android app's resource files and low-level code so people can inspect or edit them, then packs everything back into an app file.
**Simple:** Like unzipping a game's folder, changing a picture, and zipping it back up so it still runs.

### Smali
**Meaning:** The textual assembly language for Dalvik/ART bytecode. Analysts patch smali registers and branches to alter app behavior.
**Usage:** "Patch the smali conditional to skip the root check return."
**Related:** apktool, DEX, Bytecode, Register Machine
**Plain:** A text form of the low-level instructions Android apps run. People studying an app edit these instructions to change how it behaves.
**Simple:** You read a toy robot's step-by-step instruction cards, then swap one card so it turns left instead of right.

### Disassembly
**Meaning:** Translating machine code into assembly listings for native libraries and iOS binaries. Disassemblers like Ghidra and IDA annotate functions and xrefs.
**Usage:** "Open libfoo.so in Ghidra and follow the native check."
**Related:** Decompilation, Ghidra, IDA, Mach-O
**Plain:** Turning raw machine code into assembly, a readable list of the processor's basic steps. It's used for native code parts and iPhone apps; tools like Ghidra label functions and where they're called from.
**Simple:** Translating a music box's punched paper strip back into written notes so you can see each note it plays.

### Ghidra
**Meaning:** The NSA-developed reverse-engineering suite with decompiler, analyzer, and scripting. Ghidra is the standard free tool for native and iOS binary analysis.
**Usage:** "Rename the functions in Ghidra until the protocol handler makes sense."
**Related:** Disassembly, IDA, Decompiler, Triage
**Plain:** A free reverse-engineering toolkit (tools for working out how compiled programs work) released by the US NSA. It can turn machine code into readable code, analyze it, and run scripts.
**Simple:** You load a mystery program and the tool turns it into readable steps, letting you rename parts as you figure them out.

### IDA Pro
**Meaning:** The commercial disassembler/decompiler long standard for binary analysis. IDA's database tracks comments, types, and renaming across sessions.
**Usage:** "IDA's decompiler turned the ARM blob into readable C."
**Related:** Ghidra, Disassembly, Hex-Rays, Database
**Plain:** A paid tool long used to turn machine code into readable form. It saves your notes, types and renamed parts so you can pick up where you left off.
**Simple:** Like annotating a puzzle book: every note and label you scribble stays there next time you open it.

### Frida
**Meaning:** A dynamic instrumentation framework injecting JavaScript into running processes to hook functions. Frida bridges native and managed code at runtime.
**Usage:** "Hook the login function with Frida and dump its arguments."
**Related:** Objection, Instrumentation, Gum, Runtime Hooking
**Plain:** A toolkit that lets you insert small JavaScript snippets into a running app to watch or change what its functions do. It works on both low-level and higher-level code while the app runs.
**Simple:** While a game runs, you clip a tiny note-taker onto its scoring step, and it writes down every score as it happens.

### Frida Server / frida-server
**Meaning:** The native agent binary running on a device that accepts host connections. frida-server enables attaching to spawned or running processes.
**Usage:** "Push frida-server to the rooted device and start it as root."
**Related:** Frida, Gadget, ADB Push, Session
**Plain:** A small program that runs on the phone and accepts connections from a computer, letting the computer attach Frida to apps that are starting or already running.
**Simple:** A walkie-talkie left on the phone lets your laptop call in and listen to any app on it.

### Frida Gadget
**Meaning:** A Frida library embedded into an app binary for instrumentation without root/jailbreak. Gadgets listen for connections or load scripts from files.
**Usage:** "Embed the gadget, re-sign, and script the closed-source app."
**Related:** frida-server, Repackaging, Re-signing, Script Library
**Plain:** A Frida library built into an app file itself, so the app can be studied without full owner control of the phone. It waits for a connection or loads scripts from files.
**Simple:** Instead of bugging the whole house, you sew a tiny microphone into one coat, and it records wherever the coat goes.

### Objection
**Meaning:** An interactive REPL built on Frida exposing common mobile tasks: keychain dumps, memory search, SSL pinning bypass, jailbreak hiding. Objection lowers the scripting boilerplate.
**Usage:** "Use Objection to disable pinning and dump the iOS keychain."
**Related:** Frida, REPL, Memory Search, Pinning Bypass
**Plain:** A command-line tool built on Frida that offers ready-made commands for common mobile security testing tasks, so testers write far less code themselves.
**Simple:** Instead of building tools from scratch, a tester opens a kit with labeled buttons for everyday checks.

### Instrumentation (Runtime Instrumentation)
**Meaning:** Runtime hooks observing or altering execution: method calls, syscalls, network. Instrumentation powers Frida, profilers, and test frameworks.
**Usage:** "Instrument the crypto class to log plaintext before encryption."
**Related:** Frida, Hooking, Tracing, Profiling
**Plain:** Adding hooks to a running program so you can watch or change its function calls, system requests or network use. Frida, speed-measuring tools and test tools all rely on it.
**Simple:** Fitting a car with gauges that show speed and fuel while you drive, so you see what it's really doing.

### Hooking (Method Hooking / Interceptor)
**Meaning:** Intercepting function calls to observe inputs/outputs or replace behavior. Frida's Interceptor hooks native exports; Java hooks replace method bodies.
**Usage:** "Hook URL.openConnection so we see every request the app makes."
**Related:** Interceptor, Frida, Swizzling, Proxy
**Plain:** Catching a program's function calls as they happen, to see what goes in and comes out or to swap in different behavior.
**Simple:** Every letter leaving the office passes your desk first, so you read each one and can even swap its contents.

### Traffic Interception (MITM Proxy)
**Meaning:** Routing app traffic through a proxy (mitmproxy, Burp) with a custom CA to inspect TLS. Interception requires trusting the CA or bypassing pinning.
**Usage:** "Route the emulator through mitmproxy and install its CA."
**Related:** MITM, SSL Pinning, Burp Suite, mitmproxy
**Plain:** Sending an app's network traffic through an in-between program with its own trusted certificate, so encrypted messages can be opened and read. It needs the phone to trust that certificate, or pinning switched off.
**Simple:** All your app's mail goes through a sorting room you control, where you can open and read each letter.

### mitmproxy
**Meaning:** The open-source interactive TLS proxy for traffic interception and scripted modification. mitmproxy flows can be dumped, replayed, and edited live.
**Usage:** "Replay the captured request from mitmproxy with a fuzzed parameter."
**Related:** Traffic Interception, Burp, Flow Dump, TLS Proxy
**Plain:** A free tool that sits between an app and the internet, showing and letting you change encrypted traffic. Saved traffic can be replayed and edited as it flows.
**Simple:** You watch every message a game sends online, pause one, tweak a value, and send it on.

### Burp Suite (Mobile Proxying)
**Meaning:** The commercial web security proxy widely used for mobile API testing. Burp's repeater and intruder replay and fuzz captured mobile traffic.
**Usage:** "Send the login request to Burp Repeater and tamper with the token."
**Related:** Traffic Interception, Proxy, Repeater, Intruder
**Plain:** A paid web security tool often used to test mobile apps' servers. Its tools resend captured requests, with or without changes, to see how the server reacts.
**Simple:** A tester grabs the app's login request, changes one detail, and resends it to see whether the server notices.

### Certificate Pinning Bypass
**Meaning:** Defeating an app's certificate validation so a proxy CA is accepted. Bypasses hook TrustManager, SecTrust, or use Frida scripts and Magisk modules.
**Usage:** "Apply the pinning-bypass script, then the proxy sees the traffic."
**Related:** SSL Pinning, Frida, TrustManager, Network Security Config
**Plain:** Making an app accept a stand-in certificate despite its pinning, so testers can read its encrypted traffic. Usually done by hooking the code that checks certificates.
**Simple:** An app only trusts one face. A tester distracts the app's checker so it waves the tester's look-alike through.

### SSLUnpinning (Frida Script)
**Meaning:** Community Frida scripts disabling common pinning implementations (OkHttp, TrustKit, AFNetworking). These scripts cover the major stacks at once.
**Usage:** "Load the SSLUnpinning script before spawning the app."
**Related:** Pinning Bypass, Frida, TrustKit, OkHttp
**Plain:** Shared Frida scripts that switch off the most common certificate pinning methods across many popular networking libraries at once.
**Simple:** A single universal key that opens the most common brands of lock, instead of one key per lock.

### Emulator Detection
**Meaning:** App checks identifying virtualized environments via build props, sensors, files, and performance. Emulators betray themselves through missing hardware and known artifacts.
**Usage:** "Emulator detection reads ro.build.fingerprint and the absent telephony ID."
**Related:** Virtual Device, Integrity Verdict, Fingerprinting, Anti-Analysis
**Plain:** An app checking whether it's running on a simulated phone instead of a real one, by looking for missing hardware, telltale files and unusual settings.
**Simple:** An app notices the "phone" has no motion sensor and no phone number, and realizes it's running inside a computer.

### Root Detection
**Meaning:** App checks for root artifacts: su binaries, Magisk files, dangerous props, writable system. Detection is bypassable with hiding modules and hooks.
**Usage:** "Root detection probes for magisk paths before showing the paywall."
**Related:** Magisk, su, Detection Bypass, Integrity
**Plain:** An app checking whether the phone is rooted (opened up for full control) by looking for the files and tools that come with it. Hiding tools can often fool these checks.
**Simple:** Before opening, a banking app searches the phone for signs it has been opened up for full control, and finds one.

### Anti-Tamper (Integrity Protection)
**Meaning:** Self-checks verifying code, signature, or resources haven't been modified. Anti-tamper compares hashes and signature certificates at runtime.
**Usage:** "Anti-tamper kills the app if the signing certificate changed."
**Related:** Signature Check, Repackaging, RASP, Integrity Verdict
**Plain:** An app checking itself for changes to its code, signature or files, often by comparing fingerprints while running. If something changed, it can react, for example by closing.
**Simple:** A game notices its own seal doesn't match the original and shuts itself down.

### RASP (Runtime Application Self-Protection)
**Meaning:** SDKs embedding runtime security (root detection, hooking detection, code integrity) inside the app. RASP vendors sell mobile app shielding as a service.
**Usage:** "The RASP SDK blocks Frida attach attempts and phones home."
**Related:** Anti-Tamper, App Shielding, Obfuscation, Detection
**Plain:** Ready-made security add-ons built into an app that watch for threats while it runs, such as an unlocked phone, inspection tools hooking in, or altered code.
**Simple:** An app's built-in guard spots a snooping tool attaching to it and blocks it on the spot.

### App Shielding
**Meaning:** Commercial hardening bundling obfuscation, anti-debug, root detection, and encryption into the binary. Shielding raises reverse-engineering cost.
**Usage:** "App shielding obfuscated every class name and encrypted the strings."
**Related:** RASP, Obfuscation, String Encryption, Anti-Debug
**Plain:** Paid protection that bundles scrambled code, anti-inspection tricks, unlocked-phone checks and encryption into an app, making it harder and costlier to pick apart.
**Simple:** A safe with a scrambled dial, a tamper alarm, and a locked inner box, all fitted at the factory.

### Obfuscation
**Meaning:** Transforming code to obscure semantics: renaming, control-flow flattening, string encryption. Obfuscation slows but does not stop determined analysis.
**Usage:** "Obfuscation renamed everything to a/b/c: jadx output is unreadable."
**Related:** R8, ProGuard, String Encryption, Deobfuscation
**Plain:** Rewriting code so it's hard for people to understand, for example by giving everything meaningless names, tangling its flow and scrambling text. It slows down analysis but doesn't stop a determined person.
**Simple:** Every name in a recipe becomes a, b or c, so it still works but readers struggle to follow it.

### String Encryption
**Meaning:** Encrypting literal strings in the binary and decrypting at runtime. String encryption hides URLs, keys, and SQL from static scans.
**Usage:** "String encryption hid the endpoint until runtime; hook the decryptor."
**Related:** Obfuscation, Static Analysis, Runtime Dump, Deobfuscation
**Plain:** Storing an app's text, like web addresses or keys, in scrambled form and unscrambling it only while the app runs. This hides it from simple scans of the app file.
**Simple:** A secret address is written in code on the note, and only gets decoded when you actually need to go there.

### Anti-Debug
**Meaning:** Techniques detecting debuggers and profilers: ptrace self-attach, timing checks, debugger ports. Anti-debug raises the cost of dynamic analysis.
**Usage:** "Anti-debug checks the TracerPid in /proc/self/status before the license screen."
**Related:** ptrace, Debugger Detection, Timing Attack, RASP
**Plain:** Tricks an app uses to notice when debugging or measuring tools are watching it, such as timing checks. They make live inspection of the app harder.
**Simple:** A magician notices someone filming in slow motion and refuses to perform the trick.

### Debugger Attach (JDWP / LLDB)
**Meaning:** Connecting a debugger to a running app process to inspect and modify state. Android uses JDWP/ADB jdwp; iOS uses LLDB over debugserver.
**Usage:** "Attach LLDB to the stood-still process and dump the heap."
**Related:** JDB, LLDB, Breakpoint, Heap Dump
**Plain:** Connecting a debugger (a tool that pauses and inspects programs) to a running app to look at and change what it's doing. Android and iPhone each use their own debugger connection.
**Simple:** You pause a running game mid-level and peek at every number it's tracking, like your health and score.

### Heap Dump / Memory Search
**Meaning:** Extracting the live object graph or scanning memory for strings, keys, and tokens. Heap dumps often reveal secrets cleared from UI.
**Usage:** "Heap-search with Objection for the session token in memory."
**Related:** Objection, Memory Forensics, Strings, Leaks
**Plain:** Copying out an app's live memory, or searching it, for text, keys and login tokens. Memory often still holds secrets that have already disappeared from the screen.
**Simple:** You close a note on screen, but a copy of the app's memory still shows the password you typed earlier.

### Strings Extraction
**Meaning:** Pulling printable strings from binaries and resources for triage. Strings reveal URLs, SQL, crypto constants, and debug messages.
**Usage:** "Strings on the .so surfaced the flag format and the C2 domain."
**Related:** Triage, FLOSS, Static Analysis, IOC Extraction
**Plain:** Pulling all readable text out of program files to get a quick picture. This often reveals web addresses, database commands, encryption values and debug messages.
**Simple:** You flip through a sealed book's pages just to find any readable words, and spot a website address scribbled inside.

### FLOSS
**Meaning:** A tool extracting obfuscated/stack strings beyond plain `strings`. FLOSS recovers strings built character-by-character at runtime.
**Usage:** "Run FLOSS on the loader to recover the hidden config strings."
**Related:** Strings Extraction, Obfuscation, Stack Strings, Triage
**Plain:** A tool that recovers hidden or scrambled text from programs, beyond what simple text extraction finds, including text assembled one character at a time while the program runs.
**Simple:** A message isn't written anywhere, but someone spells it out one letter at a time; the tool reassembles the whole word.

### IOC Extraction
**Meaning:** Collecting indicators of compromise (domains, IPs, hashes, keys) from a sample. IOCs feed detection rules and threat intelligence.
**Usage:** "Extracted IOCs went straight into the SIEM watchlist."
**Related:** Strings, Network Traffic, Threat Intel, YARA
**Plain:** Collecting telltale signs of an attack, such as web addresses, server numbers and file fingerprints, from a harmful app. These signs feed detection rules and shared threat warnings.
**Simple:** After a break-in, police note the getaway car's plate and the tools left behind, then share them with other stations.

### YARA Rule
**Meaning:** Patterns describing malware families for scanning files in bulk. YARA rules match strings, bytes, and structure heuristics.
**Usage:** "Write a YARA rule for the repackaged clones' injected library."
**Related:** IOC Extraction, Signature, Malware Family, Scanning
**Plain:** A written pattern describing a family of harmful programs, used to scan many files at once. It can match specific text, bytes and file structure.
**Simple:** Like a wanted poster listing a burglar's tattoo and shoes, so guards can spot that burglar in any crowd.

### Manifest Analysis
**Meaning:** Reviewing AndroidManifest entries for exported components, permissions, and debuggable flags. Manifest flaws are the cheapest wins in audits.
**Usage:** "Manifest analysis found an exported receiver with no permission."
**Related:** Manifest, Exported Component, Permissions Audit, Debuggable
**Plain:** Reviewing an Android app's main settings file for parts other apps can reach, the permissions it asks for, and whether debugging is left switched on. Mistakes here are the easiest finds.
**Simple:** Checking a building's floor plan and spotting a back door left open to anyone, with no lock.

### Permission Audit
**Meaning:** Comparing declared/requested permissions against purpose and policy. Excess permissions are a store-review and privacy risk.
**Usage:** "Permission audit flagged QUERY_ALL_PACKAGES with no justification."
**Related:** Manifest, Data Safety, Least Privilege, Dangerous Permissions
**Plain:** Comparing the permissions an app asks for against what it really needs and store rules. Extra permissions raise privacy concerns and can fail store review.
**Simple:** A flashlight app asks to read your contacts. A reviewer asks why, and finds no good reason.

### Entitlements Audit
**Meaning:** Reviewing iOS entitlements in shipped binaries for overprivilege. get-task-allow and broad app groups in release builds are red flags.
**Usage:** "Entitlements audit caught get-task-allow in the production IPA."
**Related:** Entitlements, get-task-allow, Code Signing, Review
**Plain:** Checking the special abilities an iPhone app is granted in its shipped version for anything too broad. Debug-only abilities left in a release version are a warning sign.
**Simple:** A finished store app still carries a "let any debugger in" pass that was meant only for testing.

### Secrets Scanning (Mobile SAST)
**Meaning:** Searching binaries and bundles for hard-coded keys, tokens, and passwords. Mobile secrets leak via strings, plist files, and bundled configs.
**Usage:** "Secrets scanning found an AWS key in the app's bundled JSON."
**Related:** Static Analysis, Hard-Coded Secrets, Key Management, Rotation
**Plain:** Searching app files for passwords, keys and login tokens written directly into them. On phones, these leak through text inside the app, settings files and bundled files.
**Simple:** A scan of an app's packed files finds a cloud password sitting in a settings file anyone can open.

### Hard-Coded Secret
**Meaning:** A credential embedded in shipped code, extractable by any analyst. Mobile apps must never embed long-lived secrets; use short-lived tokens instead.
**Usage:** "The hard-coded signing key decompiled straight out of the APK."
**Related:** Secrets Scanning, Token, Key Rotation, Backend Auth
**Plain:** A password or key written directly into an app's shipped code, so anyone who takes the app apart can pull it out. Apps should use short-lived tokens instead.
**Simple:** Taping the house key under the welcome mat: anyone who lifts the mat can let themselves in.

### Traffic Analysis (Network Forensics)
**Meaning:** Analyzing captured flows for endpoints, leak patterns, and beaconing without necessarily decrypting. Metadata alone often exposes behavior.
**Usage:** "Traffic analysis showed beaconing every sixty seconds to a new domain."
**Related:** PCAP, Flow Records, DNS Analysis, Exfiltration Detection
**Plain:** Studying recorded network traffic to see which servers an app talks to, what leaks, and regular check-ins, often without unlocking the encrypted contents. Timing and destinations alone often reveal behavior.
**Simple:** Without opening any letters, you notice a neighbor mails one every minute to a new address, which seems suspicious.

### PCAP (Packet Capture)
**Meaning:** A file recording network packets for offline protocol analysis. Mobile PCAPs come from proxies, VPN captures, or rooted tcpdump.
**Usage:** "Open the PCAP in Wireshark and follow the suspicious stream."
**Related:** Wireshark, Traffic Analysis, Flow, tcpdump
**Plain:** A file that records network traffic, packet by packet, so it can be studied later. On phones, these come from in-between proxies, VPN-based capture, or tools on unlocked phones.
**Simple:** Like a security camera recording of a road, you can rewind it later and look at each passing car.

### Wireshark
**Meaning:** The standard packet analyzer dissecting captures protocol by protocol. Mobile analysts filter by host, TLS SNI, and DNS.
**Usage:** "Filter the capture in Wireshark for the exfiltration domain."
**Related:** PCAP, Traffic Analysis, Dissector, tcpdump
**Plain:** The standard tool for opening network recordings and breaking each message into its parts, layer by layer. Analysts filter by server name and web lookups.
**Simple:** You load a traffic recording and show only messages to one website, each opened up to show its parts.

### DNS Analysis
**Meaning:** Inspecting DNS queries for DGA domains, exfiltration encoding, and C2. DNS tunneling encodes data in subdomain labels.
**Usage:** "DNS analysis revealed base32-encoded subdomains: a tunneling channel."
**Related:** DGA, DNS Tunneling, PCAP, Domain Generation
**Plain:** Inspecting the web address lookups a device makes to spot suspicious machine-made names, hidden data and secret control channels. Data can be smuggled inside long, odd address names.
**Simple:** A phone keeps looking up strange addresses like xk7q9.example.com, and the gibberish turns out to be hidden data.

### DGA (Domain Generation Algorithm)
**Meaning:** Malware algorithms generating pseudo-random domains for C2 fallback. DGA domains rotate daily to evade blocklists.
**Usage:** "Reverse the DGA seed so we can pre-register tomorrow's domains."
**Related:** DNS Analysis, C2, Sinkholing, Seed
**Plain:** A method harmful programs use to produce random-looking web addresses on a schedule, so they can find their control server even after some addresses get blocked.
**Simple:** A gang picks a new secret meeting spot each day using a shared rule, so police can't just guard one place.

### Sinkholing
**Meaning:** Redirecting malicious domains to a controlled server to observe infected devices. Sinkholes identify victims and disrupt botnets.
**Usage:** "Sinkholing the DGA domains counted the infected population."
**Related:** DGA, C2, Takedown, DNS
**Plain:** Pointing web addresses used by harmful programs to a server defenders control. Infected devices then report there, revealing who is affected and cutting off the attackers.
**Simple:** Police take over a gang's secret phone number, so every caller reaches the police instead, showing who's involved.

### SSLKEYLOGFILE (TLS Key Log)
**Meaning:** The environment variable causing TLS stacks to write session keys for decryption in Wireshark. Key logs decrypt captures without MITM proxies.
**Usage:** "Set SSLKEYLOGFILE on the test build and decrypt the capture locally."
**Related:** TLS Decryption, Wireshark, Session Keys, NSS Key Log
**Plain:** A setting that tells encryption software to write its session keys to a file, so a recording of encrypted traffic can be unlocked and read later without an in-between proxy.
**Simple:** Your own test app writes down each lock's combination, so later you can open your recorded messages and read them.

### Certificate Transparency Monitoring
**Meaning:** Watching CT logs for certificates issued for your domains to spot phishing and impersonation. CT monitoring feeds brand-protection alerts.
**Usage:** "CT monitoring caught a lookalike login domain within the hour."
**Related:** CT, Phishing, Brand Protection, Domain Monitoring
**Plain:** Watching public certificate logs for any certificate issued for your website names, to catch fake look-alike sites. Matches can trigger brand-protection alerts.
**Simple:** You get a ping when anyone registers a certificate for a site named like yours, and spot a fake login page.

### API Discovery (Endpoint Enumeration)
**Meaning:** Harvesting endpoints from code, traffic, and docs to map the backend surface. Undocumented APIs are the richest mobile-audit targets.
**Usage:** "Endpoint enumeration from the decompiled client found the admin API."
**Related:** Traffic Interception, Static Analysis, API Security, Fuzzing
**Plain:** Gathering all the server addresses an app uses, from its code, traffic and documents, to map what the backend offers. Undocumented ones are often the most interesting to check.
**Simple:** Reading every door sign in an office building, including a hidden staff-only room not on the map.

### Fuzzing (Mobile/API)
**Meaning:** Sending malformed or boundary inputs to inputs and APIs to find crashes and logic flaws. Mobile fuzzing targets parsers, deep links, and IPC.
**Usage:** "Fuzz the deep-link parser; a crafted URI crashed the router."
**Related:** AFL, Input Validation, Crash Analysis, IPC Fuzzing
**Plain:** Sending broken, odd or extreme inputs to an app's entry points and servers to find crashes and logic mistakes. On phones, it often targets file readers, links that open the app, and messages between apps.
**Simple:** You type emojis, huge numbers and gibberish into every box of an app until one makes it crash.

### Deep Link Fuzzing / Intent Fuzzing
**Meaning:** Throwing malformed URIs and Intent extras at exported entry points. Exported components trusting extras are classic crash and bypass sources.
**Usage:** "Intent fuzzing found an exported activity trusting a file path extra."
**Related:** Fuzzing, Exported Component, Deep Link, Validation
**Plain:** Sending malformed links and messages to the parts of an app that other apps can open, to see what breaks. Parts that trust incoming data are common sources of crashes and security gaps.
**Simple:** You feed a shopping app hundreds of garbled links in a row, and one of them makes it freeze.

### IPC Analysis (Android)
**Meaning:** Reviewing exported components, Binder services, and content providers for confused-deputy flaws. IPC surfaces cross every app boundary.
**Usage:** "IPC analysis found the provider leaking other apps' rows unauthenticated."
**Related:** Binder, ContentProvider, Exported Component, Permission Check
**Plain:** A security reviewer checks the doors an Android app opens to other apps, such as shared services and data providers, looking for places where another app can trick it into acting on its behalf.
**Simple:** A shop clerk hands over any customer's order to whoever asks at the side door. A reviewer notices and checks every door.

### WebView Analysis
**Meaning:** Auditing WebView bridges, file access, and mixed content in hybrid apps. JavascriptInterfaces exposed to remote content are critical flaws.
**Usage:** "WebView analysis found addJavascriptInterface reachable from any page."
**Related:** WebView, JavascriptInterface, XSS, Universal XSS
**Plain:** A reviewer checks the built-in web views inside an app, looking at which app features web pages can call, which files they can open, and whether secure and insecure content mix.
**Simple:** An app shows a web page inside it. The reviewer checks whether any page could press buttons meant only for the app itself.

### JavascriptInterface Abuse
**Meaning:** A Java bridge object callable from loaded web content, historically exploitable via reflection. Unannotated bridges on old APIs allowed remote code execution.
**Usage:** "The unannotated JavascriptInterface gave the page reflective Java access."
**Related:** WebView, @JavascriptInterface, Reflection, RCE
**Plain:** Web pages loaded inside an Android app can call an attached app object. On old Android versions, unprotected objects let a remote page reach far beyond what was intended, even running its own code.
**Simple:** An app leaves a remote control on a web page. Any visiting page can grab it and press buttons the app never meant to share.

### Universal XSS (UXSS)
**Meaning:** WebView flaws letting one origin access other origins' data or bridges. UXSS combines file access and scheme handling bugs.
**Usage:** "UXSS via file:// access let a local page read the app's bridge state."
**Related:** WebView, Same-Origin Policy, File Access, XSS
**Plain:** A flaw in a built-in web view lets content from one website or source read data or app features belonging to another, often by mixing file access and link-handling bugs.
**Simple:** A page from one shop can peek into another shop's shopping cart, even though each should only see its own.

### Binary Triage
**Meaning:** Fast first-pass classification: hashes, strings, imports, packer checks. Triage decides where deep analysis time goes.
**Usage:** "Triage said packed and native-heavy: budget a full week."
**Related:** Strings, Packer Detection, Hashing, IOC Extraction
**Plain:** A quick first look at an unknown app file: noting its fingerprint, readable text, the outside code it uses, and whether it is wrapped up. This decides where deeper study time goes.
**Simple:** A mechanic glances under the hood, checks a few gauges, and decides whether the car needs an hour or a week.

### Packer / Protector Detection
**Meaning:** Identifying packers that compress/encrypt the real payload until runtime. Packed samples need memory dumping after unpacking.
**Usage:** "The packer stub decrypts at runtime; dump memory after the jump."
**Related:** Unpacking, Memory Dump, Obfuscation, Anti-Analysis
**Plain:** Spotting when an app's real code is squeezed or scrambled inside a wrapper that only unwraps it while running. Such apps must be studied after they unwrap themselves in memory.
**Simple:** A gift is shrink-wrapped in a locked box that only opens once it reaches the party. You recognize the box style.

### Memory Dumping (Runtime Unpacking)
**Meaning:** Extracting decrypted code from process memory after a packer unpacks it. Dumping defeats most commercial protectors given execution.
**Usage:** "Dump the process heap to recover the unpacked DEX."
**Related:** Packer, Unpacking, Frida, DEX Dump
**Plain:** Copying an app's unscrambled code out of the phone's working memory after its wrapper has unpacked it. This works against most commercial protection, as long as the app can be run.
**Simple:** A sealed letter gets opened at the table. You photograph the page while it lies open, instead of fighting the envelope.

### DEX Dumping (frida-dexdump)
**Meaning:** Reconstructing DEX files from loaded memory classes. DEX dumping recovers code hidden by packers and dynamic loading.
**Usage:** "Run frida-dexdump on the packed app to recover the real classes."
**Related:** Memory Dumping, Packer, Frida, ClassLoader
**Plain:** Rebuilding an Android app's code files (DEX files hold an app's compiled code) from the pieces already loaded in memory, recovering code hidden by wrappers or loaded later.
**Simple:** A puzzle only appears assembled on the table. You photograph it there and reprint the full picture from the photo.

### ClassLoader Analysis
**Meaning:** Tracing dynamic class loading (DexClassLoader, PathClassLoader) that fetches code at runtime. Analysts dump loaded classes to see hidden payloads.
**Usage:** "Hook ClassLoader.loadClass to log the plug-in classes it pulls."
**Related:** DexClassLoader, Dynamic Loading, Hot Patch, Plugin Framework
**Plain:** Watching how an Android app loads extra pieces of code while it runs, sometimes fetched from elsewhere. Reviewers capture those loaded pieces to see hidden behavior.
**Simple:** A game quietly downloads extra levels mid-play. Someone keeps a list of each level as it arrives to see what's inside.

### Dynamic Code Loading
**Meaning:** Downloading and executing code after install, restricted by store policy. Dynamic loading is both a feature mechanism and a malware technique.
**Usage:** "Dynamic code loading pulled the second-stage DEX from the CDN."
**Related:** ClassLoader, Store Policy, HotFix, Plugin
**Plain:** An app downloads and runs new code after it is installed. App stores restrict this, because the same trick serves both legitimate updates and harmful apps.
**Simple:** A board game arrives with blank cards. Later, new rules get mailed in and players follow them without buying a new box.

### HotFix / Hot Patch
**Meaning:** Frameworks patching app code at runtime without a store update: Alibaba Sophix, Tinker. Hot patches are dynamic loading with legitimate purpose.
**Usage:** "The hotfix patched the payment class without a review cycle."
**Related:** Dynamic Code Loading, Tinker, Patch Dex, Policy Risk
**Plain:** Tools that change an app's code while it runs, without publishing a new version through the app store. They use the same download-and-run idea, but for honest fixes.
**Simple:** A game crashes on one level. Next launch, it quietly downloads a fix and plays fine, with no update from the store.

### Tinker
**Meaning:** Tencent's hot-fix framework applying patch DEXes at launch. Tinker illustrates engineered dynamic loading in production apps.
**Usage:** "Tinker shipped the crash fix as a patch while review ran."
**Related:** HotFix, Dynamic Loading, DEX Patch, Gray Release
**Plain:** Tencent's tool for fixing apps after release: it applies patch files containing replacement code when the app starts. It shows download-and-run code used on purpose in real apps.
**Simple:** A shopping app opens, grabs a small fix file, and the checkout crash is gone before you even tap a button.

### Behavior Monitoring (Sandbox Analysis)
**Meaning:** Detonating a sample in an instrumented environment recording files, network, and API calls. Mobile sandboxes use emulators with syscall tracing.
**Usage:** "Sandbox analysis logged the SMS sends the static scan missed."
**Related:** Dynamic Analysis, Emulator, Syscall Trace, Behavioral IOC
**Plain:** Running a suspicious app inside a closely watched, isolated test setup that records files touched, network traffic and actions. Mobile versions often use emulated phones (software pretending to be a phone).
**Simple:** A strange package is opened inside a glass box with cameras, so everyone sees what pops out without touching it.

### Syscall Tracing (strace / Frida Stalker)
**Meaning:** Recording system calls to observe file, network, and process behavior. Frida Stalker follows instruction-level execution for coverage.
**Usage:** "Strace the native library to see which syscalls gate the check."
**Related:** Frida Stalker, Tracing, Native Analysis, Coverage
**Plain:** Recording each request a program makes to the operating system, like opening files or network connections, to see what it really does. Some tools go further and follow every single instruction.
**Simple:** A building's front desk logs every room key a visitor asks for, so you know where they went.

### Frida Stalker
**Meaning:** Frida's instruction-level tracer following executed blocks in a thread. Stalker reveals actually-taken paths through obfuscated code.
**Usage:** "Stalk the check function to uncover the comparison branch."
**Related:** Syscall Tracing, Coverage, Instrumentation, Tracing
**Plain:** Frida's tool that follows a program step by step on one thread, recording which blocks of code actually ran. It shows the real path taken through deliberately confusing code.
**Simple:** A maze is full of fake corridors. You trail a runner with chalk and see the one route they actually took.

### Coverage (Code Coverage in Analysis)
**Meaning:** Measuring which code paths executed during a run. Coverage guides fuzzing and shows untested anti-analysis branches.
**Usage:** "Coverage showed the fallback login path never ran in the emulator."
**Related:** Fuzzing, Instrumentation, Dynamic Analysis, Path Exploration
**Plain:** Measuring which parts of a program actually ran during a test. It guides automated input-testing and reveals branches, like hidden checks against inspection, that never ran.
**Simple:** You color each room of a house as you walk through it. Uncolored rooms show places you never visited.

### Frida Detection
**Meaning:** App checks for Frida artifacts: ports 27042, agent maps, named threads, D-Bus strings. Detection hooks and renames evade most checks.
**Usage:** "Frida detection probed localhost:27042 before the login screen."
**Related:** Anti-Analysis, Port Scan, Gadget, Bypass
**Plain:** An app looks for signs that Frida, a tool for inspecting running apps, is attached, such as its usual network port or thread names, and reacts if it finds them.
**Simple:** A shop looks for a hidden camera by its usual blinking light and brand label, and locks the safe if it spots one.

### Integrity Check (Self-Checksum)
**Meaning:** Runtime hash comparisons of code segments and signatures. Self-checksums detect patched binaries mid-flight.
**Usage:** "The self-checksum flagged our patched method and exited."
**Related:** Anti-Tamper, Hash Comparison, RASP, Signature Check
**Plain:** While running, an app compares fingerprints of its own code and signature against expected values. A mismatch means someone changed the app, and it can react immediately.
**Simple:** A cake has a known weight. If it suddenly weighs less, someone took a bite, and the baker notices.

### Environment Fingerprinting
**Meaning:** Collecting device signals (model, locale, sensors, battery) to identify automation. Fingerprints feed emulator and bot detection.
**Usage:** "Environment fingerprinting spotted the missing battery sensor."
**Related:** Emulator Detection, Device Fingerprint, Bot Detection, Signals
**Plain:** An app gathers details about the device it runs on, like model, language, sensors and battery, to tell real phones from automated or fake ones.
**Simple:** A doorman sees a visitor with no shadow and no footsteps, and decides it's probably a hologram, not a person.

### Timing Checks (Anti-Analysis)
**Meaning:** Measuring execution time to detect single-stepping, emulation, and breakpoints. Debuggers distort timings measurably.
**Usage:** "Timing checks caught the breakpoint in the license validator."
**Related:** Anti-Debug, RDTSC, Emulator Detection, Frida Stalker
**Plain:** An app times how long its own steps take. Inspection tools that pause or slow the code make those steps take noticeably longer, which reveals them.
**Simple:** A quiz show times each answer. Someone who keeps pausing to look things up takes suspiciously long, and gets caught.

### Triangulation (Analysis Methodology)
**Meaning:** Confirming findings across static, dynamic, and traffic evidence before reporting. Triangulation separates real bugs from tool noise.
**Usage:** "Triangulate the jadx finding with a Frida trace and a capture."
**Related:** Static Analysis, Dynamic Analysis, Verification, Reporting
**Plain:** Confirming a suspected problem with several kinds of evidence, such as reading the code, watching it run and capturing its traffic, before reporting it. This separates real bugs from tool mistakes.
**Simple:** Three friends with different maps all point to the same spot. Only then do you dig for treasure.

### Report Writing (Finding / Evidence)
**Meaning:** Documenting a confirmed issue with reproduction steps, evidence, impact, and remediation. Mobile reports include build hashes and device details.
**Usage:** "Write the finding with the exact build, steps, and captured request."
**Related:** Evidence, Reproduction, Severity, Remediation
**Plain:** Writing up a confirmed problem with steps to reproduce it, evidence, its impact and how to fix it. Mobile reports also list the exact app build and device used.
**Simple:** A note to the landlord: which tap leaks, when, a photo of the puddle, and how to fix it.

### reverse engineering an app
**Meaning:** Studying a finished mobile app, without its source code, by unpacking it, decompiling code, reading resources and watching its behavior and traffic. Developers and security testers use it to find leaked secrets and weaknesses, within legal limits.
**Usage:** "Reverse engineering our own app took ten minutes to reveal the hardcoded API key."
**Related:** decompiler, obfuscation, app security test (mobile pentest), APK
**Plain:** Taking a finished app apart to figure out how it works inside.
**Simple:** Tasting a sauce and examining it to work out the ingredients when you don't have the recipe.

### app security test (mobile pentest)
**Meaning:** An authorized check of a mobile app and its backend for weaknesses, covering stored data, network traffic, authentication and platform use. The scope is agreed in writing, and findings are reported with fixes, often measured against OWASP MASVS.
**Usage:** "Book a mobile pentest before launch and give the testers a build and test accounts."
**Related:** OWASP MASVS, reverse engineering an app, MobSF (Mobile Security Framework), penetration testing
**Plain:** Hired experts try, with permission, to find the weak points in an app before criminals do.
**Simple:** Asking a locksmith to try your doors and windows and tell you which ones give way.

### IPA decryption
**Meaning:** Obtaining an unencrypted copy of an iOS app binary. App Store downloads are encrypted with FairPlay and only decrypted in memory on a device, so static analysis needs a decrypted copy or, for your own app, the original build.
**Usage:** "No need for IPA decryption on our own app, analyze the archive from Xcode."
**Related:** IPA, FairPlay DRM, class-dump, jailbreak
**Plain:** Store apps for iPhone are scrambled. Analysts need the unscrambled version before they can read it.
**Simple:** A book sold in a locked cover that only opens on the buyer's desk. To study it, you need the pages out.

### class-dump
**Meaning:** A command-line tool that reads the Objective-C runtime information in an iOS or Mac binary and prints class, method and property declarations. Pure Swift types largely don't show, and encrypted App Store binaries must be decrypted first.
**Usage:** "Run class-dump on the build and see how much our method names give away."
**Related:** IPA decryption, Objective-C runtime, Hopper, obfuscation
**Plain:** A tool that lists the names of the parts inside an Apple app, like a table of contents.
**Simple:** Reading the labels on every drawer in a cabinet without opening any of them.

### otool and nm
**Meaning:** Apple command-line tools for inspecting Mach-O binaries. otool shows headers, load commands, linked libraries and disassembly, while nm lists symbols. Mobile developers use them to check architectures, dependencies and what a release build exposes.
**Usage:** "Use otool -L to see which frameworks the binary links, and nm to check the symbols were stripped."
**Related:** Mach-O, symbol stripping, Hopper, dynamic linking
**Plain:** Two small text-based tools that tell you what an Apple program is built from.
**Simple:** One reads the ingredients and packaging label, the other prints the index of names used inside.

### Hopper
**Meaning:** A commercial disassembler and decompiler for macOS and Linux that is popular for iOS and Mac binaries. It shows assembly, control flow graphs and rough pseudocode, and understands Objective-C metadata.
**Usage:** "Open the crashing framework in Hopper and see what runs before the failing call."
**Related:** disassembler, class-dump, radare2 and Cutter, Mach-O
**Plain:** A program that turns an app's machine code back into something a person can read with effort.
**Simple:** A translator working from a language with no dictionary, producing a rough but followable version.

### radare2 and Cutter
**Meaning:** radare2 is an open-source command-line framework for disassembling, debugging and patching binaries. Cutter is a graphical reverse engineering tool built on Rizin, a fork of radare2. Both can examine native code in Android and iOS apps.
**Usage:** "Load the .so into Cutter and follow the cross-references to that string."
**Related:** disassembler, Hopper, Ghidra, native library (.so file)
**Plain:** Free tools for looking inside compiled programs, one typed by command and one with windows and buttons.
**Simple:** A microscope for software: one with manual knobs, the other with a screen and menus.

### MobSF (Mobile Security Framework)
**Meaning:** An open-source tool that automatically analyzes Android and iOS apps and produces a report on permissions, configuration, code patterns and trackers. It also offers dynamic analysis. Findings need human review, since some are false positives.
**Usage:** "Run MobSF on the release APK in CI and triage anything marked high."
**Related:** static analysis, app security test (mobile pentest), OWASP MASVS, third-party tracker detection (Exodus Privacy)
**Plain:** An automatic checker that scans an app and lists possible security problems.
**Simple:** A spell checker for security. It underlines suspicious spots, but you still decide which ones are real mistakes.

### Androguard
**Meaning:** A Python toolkit for analyzing Android packages. It parses the manifest, resources and DEX code, so you can script questions such as which apps request a permission or call a certain method.
**Usage:** "I wrote a short Androguard script to list every exported component across our builds."
**Related:** Dex, AndroidManifest decoding (binary XML), static analysis, dex2jar and JD-GUI
**Plain:** A set of ready-made tools, used from the Python programming language, for looking inside Android apps.
**Simple:** Instead of opening a hundred boxes by hand, you send a helper with a checklist to report what's in each.

### dex2jar and JD-GUI
**Meaning:** An older pair of tools for reading Android code: dex2jar converts DEX files to a JAR, and JD-GUI decompiles the classes into Java. Newer tools such as jadx do both steps and usually cope better.
**Usage:** "Skip dex2jar and JD-GUI, jadx opens the APK directly."
**Related:** jadx, Dex, decompiler, obfuscation
**Plain:** Two tools used together to turn a packed Android app back into roughly readable code.
**Simple:** First you copy a faded tape to a CD, then you play the CD to hear what was on it.

### blutter and reFlutter
**Meaning:** Tools for examining release Flutter apps, whose Dart code is compiled to native machine code. blutter recovers class and function information from the compiled library, and reFlutter patches the Flutter engine to help dynamic analysis and traffic inspection.
**Usage:** "jadx shows almost nothing for a Flutter app, try blutter on libapp.so."
**Related:** libapp.so and index.android.bundle, AOT compilation, Frida, reverse engineering an app
**Plain:** Special tools for looking inside apps made with Flutter, which normal Android tools can't read well.
**Simple:** A letter written in shorthand needs someone who knows that particular shorthand, not an ordinary reader.

### hermes-dec
**Meaning:** An open-source tool that disassembles and partly decompiles Hermes bytecode, the compiled format many React Native apps ship instead of plain JavaScript. It helps review what an app's bundle exposes.
**Usage:** "The bundle isn't plain text, run hermes-dec to search it for hardcoded secrets."
**Related:** Hermes, libapp.so and index.android.bundle, JS bundle, reverse engineering an app
**Plain:** A tool that turns the packed code of some phone apps back into something people can read.
**Simple:** Turning shorthand notes back into full sentences. Not word perfect, but the key phrases come through.

### libapp.so and index.android.bundle
**Meaning:** Where cross-platform app logic usually sits in an Android package. Flutter release builds compile Dart into libapp.so, while React Native ships JavaScript or Hermes bytecode as index.android.bundle in assets.
**Usage:** "Check the APK contents: libapp.so means Flutter, index.android.bundle means React Native."
**Related:** native library (.so file), JS bundle, blutter and reFlutter, hermes-dec
**Plain:** The files that hold the actual behavior of apps built with Flutter or React Native, two popular app tool kits.
**Simple:** Knowing which drawer the recipe is in tells you which cookbook the chef used.

### native library (.so file)
**Meaning:** Compiled C, C++ or similar code packaged in an Android app under a folder for each CPU architecture and loaded at runtime. It is harder to read than DEX code and can contain memory bugs.
**Usage:** "The install fails on the emulator because the APK has no .so file for x86_64."
**Related:** NDK, JNI, ABI, radare2 and Cutter
**Plain:** A chunk of ready-to-run code inside an app, written for a particular kind of phone processor.
**Simple:** A pre-built engine dropped into a car. It needs to match the car's size, and you can't easily see inside.

### resources.arsc
**Meaning:** The binary resource table inside an APK that maps resource IDs to values or file paths for each configuration, such as language and screen density. Tools like apktool and jadx decode it back into readable XML.
**Usage:** "The translated strings aren't in res/values, they're compiled into resources.arsc."
**Related:** R class (R.id, R.string), APK, apktool, resource qualifier (values-night, layout-land)
**Plain:** The app's packed lookup table of texts, colors and other values in every language it supports.
**Simple:** A phrasebook index: find the phrase number, then pick the column for your language.

### META-INF folder
**Meaning:** A folder inside an APK that holds the JAR-style (v1) signature files along with library metadata. Newer APK signature schemes keep the signature in a separate signing block, so META-INF alone doesn't prove how an app is signed.
**Usage:** "Duplicate files in META-INF break the build, exclude them in the packaging options."
**Related:** APK signature, APK signing block, apksigner, packaging options
**Plain:** A bookkeeping folder inside an app package, including older-style proof of who made it.
**Simple:** The envelope of paperwork in a parcel: lists, notes and an old-fashioned signature slip.

### AndroidManifest decoding (binary XML)
**Meaning:** Converting the compiled binary XML manifest inside an APK back into readable text. Tools such as apktool, jadx or aapt2 do it, and it reveals permissions, components and settings like debuggable.
**Usage:** "Decode the AndroidManifest from the release APK and check nothing is exported by mistake."
**Related:** AndroidManifest.xml, apktool, exported component, resources.arsc
**Plain:** Unpacking the app's ID card, a file listing what it contains and asks for, so you can read it.
**Simple:** Running a barcode through a scanner to see the product details it stands for.

### app repackaging check
**Meaning:** A runtime or server-side test that the installed app hasn't been modified and re-signed, for example by comparing the signing certificate or asking Play Integrity. Local checks can be patched out, so the server should verify the result.
**Usage:** "The repackaging check only runs on the device, anyone can just delete it."
**Related:** APK signature, Play Integrity API, obfuscation, fake app (app clone)
**Plain:** A way for an app to tell whether someone has tampered with it and passed it on.
**Simple:** Checking the seal on a medicine bottle, ideally by a pharmacist, not by the label itself.

### Corellium
**Meaning:** A commercial platform that runs virtual iPhones and Android devices on Arm servers for security research and testing. It gives deep access, such as root, without physical hardware, which helps analyze apps on many system versions.
**Usage:** "We reproduced the crash on an older iOS version in Corellium instead of hunting for a phone."
**Related:** iOS Simulator, jailbreak, dynamic analysis, Genymotion
**Plain:** A service that provides pretend phones on a server, so researchers can examine apps without real devices.
**Simple:** A flight simulator for phones: you can break things and reset without risking a real aircraft.

### Genymotion
**Meaning:** A commercial Android emulator offering virtual devices on a desktop or in the cloud. Testers and analysts use it for quick device configurations with root access, though it isn't identical to real hardware.
**Usage:** "Spin up a rooted Genymotion device to capture the traffic."
**Related:** Android Emulator, virtual device, dynamic analysis, Corellium
**Plain:** A program that imitates an Android phone on your computer.
**Simple:** A practice kitchen set up to look like the real one. Great for trying things, though the oven behaves a bit differently.

### LSPosed and Xposed
**Meaning:** Frameworks for rooted Android that let modules hook Java methods at runtime and change app or system behavior without editing APKs. Xposed is the original, and LSPosed is a later implementation based on Zygisk or Riru.
**Usage:** "Some users bypass our checks with an LSPosed module, so don't trust the client."
**Related:** method hooking, Magisk, Frida, Zygisk
**Plain:** Add-on systems that change how apps behave on a phone where the owner has unlocked full control.
**Simple:** Slipping a translator between two people, who can quietly change what is said, while neither rewrites their own script.

### proxy settings on a phone
**Meaning:** The Wi-Fi network option that sends a phone's HTTP traffic through an inspection tool on a computer, such as mitmproxy or Burp Suite. Some apps ignore the system proxy, and HTTPS needs a trusted test certificate.
**Usage:** "Set the proxy settings on the phone to my laptop's IP and watch the requests."
**Related:** mitmproxy, user CA certificate (trusted certificate install), certificate pinning, HTTPS
**Plain:** A phone setting that routes internet traffic through another computer first, so a developer can see it.
**Simple:** Having all your mail delivered to an office that logs each envelope before forwarding it.

### user CA certificate (trusted certificate install)
**Meaning:** A certificate authority the user adds to a phone so tools can decrypt test HTTPS traffic. Android apps don't trust user CAs by default since Android 7, and iOS needs full trust enabled manually. Remove it after testing.
**Usage:** "Add a debug-only network security config so the app trusts the user CA certificate."
**Related:** Proxy settings on a phone, Network Security Configuration, certificate pinning, mitmproxy
**Plain:** A certificate you install yourself that lets a test tool read the app's protected traffic.
**Simple:** Telling your office to accept badges from a new issuer. Handy for a test, risky if left in place.

### third-party tracker detection (Exodus Privacy)
**Meaning:** Finding known advertising and analytics libraries inside an app by matching code signatures or network domains. Exodus Privacy is a nonprofit service that reports trackers and permissions in Android apps. A match shows presence, not necessarily data collection.
**Usage:** "Exodus lists a tracker in our app that nobody on the team remembers adding."
**Related:** third-party SDK, software bill of materials for apps (mobile SBOM), data safety form, MobSF (Mobile Security Framework)
**Plain:** Checking an app for hidden helpers that may report what you do to other companies.
**Simple:** Reading a food label to spot added ingredients you didn't expect in the jar.

### software bill of materials for apps (mobile SBOM)
**Meaning:** A machine-readable inventory of the libraries and SDKs, with versions, that ship in a mobile app, including transitive dependencies. It lets a team find quickly which releases contain a vulnerable or disallowed component.
**Usage:** "Generate the SBOM from Gradle and CocoaPods for every release, so we can answer the next advisory fast."
**Related:** transitive dependency, CycloneDX, SPDX, dependency scanning
**Plain:** A full parts list of the ready-made code inside an app.
**Simple:** When a car maker recalls one faulty part, the parts list shows at once which models used it.

### taint analysis (source to sink)
**Meaning:** Tracing whether data from a sensitive or untrusted source in an app, such as an incoming intent or the contacts list, can reach a risky sink such as a log, a network call or a WebView without proper checks.
**Usage:** "Taint analysis shows the deep link parameter flowing straight into the WebView's loadUrl."
**Related:** static analysis, intent, deep link, WebView security settings
**Plain:** Following a piece of data through the app to see whether it ends up somewhere it shouldn't.
**Simple:** Putting dye in a pipe at the entrance and watching which taps turn colored.
