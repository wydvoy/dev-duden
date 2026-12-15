# App Analysis

### Static Analysis
**Meaning:** Examining an app's code and resources without running it. Tools decompile bytecode, scan manifests, and search for secrets, dangerous APIs, and weak crypto.
**Usage:** "Static analysis flagged the hard-coded API key in the strings file."
**Related:** Dynamic Analysis, Decompilation, SAST, jadx

### Dynamic Analysis
**Meaning:** Observing app behavior while it runs on a device or emulator. Runtime hooks, traffic capture, and filesystem monitoring reveal actual behavior.
**Usage:** "Dynamic analysis shows the exfiltration only happens after login."
**Related:** Static Analysis, Instrumentation, Frida, Traffic Interception

### Decompilation
**Meaning:** Converting compiled bytecode back into readable source-like code. Android apps decompile from DEX to Java; iOS apps yield disassembly and pseudocode.
**Usage:** "Decompile the APK with jadx and read the login flow in Java."
**Related:** DEX, Disassembly, jadx, APKTool

### jadx
**Meaning:** A popular DEX-to-Java decompiler with GUI and search. jadx reconstructs control flow and resources for Android analysis.
**Usage:** "Search the jadx output for the encryption key initialization."
**Related:** Decompilation, APKTool, DEX, Java Decompiler

### apktool
**Meaning:** A tool decoding APK resources and smali disassembly for inspection and repackaging. apktool rebuilds binary resources after edits.
**Usage:** "Decode with apktool, patch the smali, rebuild, and re-sign."
**Related:** Smali, Repackaging, jadx, Resource Decoding

### Smali
**Meaning:** The textual assembly language for Dalvik/ART bytecode. Analysts patch smali registers and branches to alter app behavior.
**Usage:** "Patch the smali conditional to skip the root check return."
**Related:** apktool, DEX, Bytecode, Register Machine

### Disassembly
**Meaning:** Translating machine code into assembly listings for native libraries and iOS binaries. Disassemblers like Ghidra and IDA annotate functions and xrefs.
**Usage:** "Open libfoo.so in Ghidra and follow the native check."
**Related:** Decompilation, Ghidra, IDA, Mach-O

### Ghidra
**Meaning:** The NSA-developed reverse-engineering suite with decompiler, analyzer, and scripting. Ghidra is the standard free tool for native and iOS binary analysis.
**Usage:** "Rename the functions in Ghidra until the protocol handler makes sense."
**Related:** Disassembly, IDA, Decompiler, Triage

### IDA Pro
**Meaning:** The commercial disassembler/decompiler long standard for binary analysis. IDA's database tracks comments, types, and renaming across sessions.
**Usage:** "IDA's decompiler turned the ARM blob into readable C."
**Related:** Ghidra, Disassembly, Hex-Rays, Database

### Frida
**Meaning:** A dynamic instrumentation framework injecting JavaScript into running processes to hook functions. Frida bridges native and managed code at runtime.
**Usage:** "Hook the login function with Frida and dump its arguments."
**Related:** Objection, Instrumentation, Gum, Runtime Hooking

### Frida Server / frida-server
**Meaning:** The native agent binary running on a device that accepts host connections. frida-server enables attaching to spawned or running processes.
**Usage:** "Push frida-server to the rooted device and start it as root."
**Related:** Frida, Gadget, ADB Push, Session

### Frida Gadget
**Meaning:** A Frida library embedded into an app binary for instrumentation without root/jailbreak. Gadgets listen for connections or load scripts from files.
**Usage:** "Embed the gadget, re-sign, and script the closed-source app."
**Related:** frida-server, Repackaging, Re-signing, Script Library

### Objection
**Meaning:** An interactive REPL built on Frida exposing common mobile tasks: keychain dumps, memory search, SSL pinning bypass, jailbreak hiding. Objection lowers the scripting boilerplate.
**Usage:** "Use Objection to disable pinning and dump the iOS keychain."
**Related:** Frida, REPL, Memory Search, Pinning Bypass

### Instrumentation (Runtime Instrumentation)
**Meaning:** Runtime hooks observing or altering execution: method calls, syscalls, network. Instrumentation powers Frida, profilers, and test frameworks.
**Usage:** "Instrument the crypto class to log plaintext before encryption."
**Related:** Frida, Hooking, Tracing, Profiling

### Hooking (Method Hooking / Interceptor)
**Meaning:** Intercepting function calls to observe inputs/outputs or replace behavior. Frida's Interceptor hooks native exports; Java hooks replace method bodies.
**Usage:** "Hook URL.openConnection so we see every request the app makes."
**Related:** Interceptor, Frida, Swizzling, Proxy

### Traffic Interception (MITM Proxy)
**Meaning:** Routing app traffic through a proxy (mitmproxy, Burp) with a custom CA to inspect TLS. Interception requires trusting the CA or bypassing pinning.
**Usage:** "Route the emulator through mitmproxy and install its CA."
**Related:** MITM, SSL Pinning, Burp Suite, mitmproxy

### mitmproxy
**Meaning:** The open-source interactive TLS proxy for traffic interception and scripted modification. mitmproxy flows can be dumped, replayed, and edited live.
**Usage:** "Replay the captured request from mitmproxy with a fuzzed parameter."
**Related:** Traffic Interception, Burp, Flow Dump, TLS Proxy

### Burp Suite (Mobile Proxying)
**Meaning:** The commercial web security proxy widely used for mobile API testing. Burp's repeater and intruder replay and fuzz captured mobile traffic.
**Usage:** "Send the login request to Burp Repeater and tamper with the token."
**Related:** Traffic Interception, Proxy, Repeater, Intruder

### Certificate Pinning Bypass
**Meaning:** Defeating an app's certificate validation so a proxy CA is accepted. Bypasses hook TrustManager, SecTrust, or use Frida scripts and Magisk modules.
**Usage:** "Apply the pinning-bypass script, then the proxy sees the traffic."
**Related:** SSL Pinning, Frida, TrustManager, Network Security Config

### SSLUnpinning (Frida Script)
**Meaning:** Community Frida scripts disabling common pinning implementations (OkHttp, TrustKit, AFNetworking). These scripts cover the major stacks at once.
**Usage:** "Load the SSLUnpinning script before spawning the app."
**Related:** Pinning Bypass, Frida, TrustKit, OkHttp

### Emulator Detection
**Meaning:** App checks identifying virtualized environments via build props, sensors, files, and performance. Emulators betray themselves through missing hardware and known artifacts.
**Usage:** "Emulator detection reads ro.build.fingerprint and the absent telephony ID."
**Related:** Virtual Device, Integrity Verdict, Fingerprinting, Anti-Analysis

### Root Detection
**Meaning:** App checks for root artifacts: su binaries, Magisk files, dangerous props, writable system. Detection is bypassable with hiding modules and hooks.
**Usage:** "Root detection probes for magisk paths before showing the paywall."
**Related:** Magisk, su, Detection Bypass, Integrity

### Jailbreak Detection
**Meaning:** iOS checks for Cydia paths, fork success, suspicious dylibs, and sandbox write escapes. Detection lists are maintained per community signatures.
**Usage:** "Jailbreak detection iterates known paths then tries a sandbox write."
**Related:** Jailbreak, Detection Bypass, Shadow, Environment Check

### Anti-Tamper (Integrity Protection)
**Meaning:** Self-checks verifying code, signature, or resources haven't been modified. Anti-tamper compares hashes and signature certificates at runtime.
**Usage:** "Anti-tamper kills the app if the signing certificate changed."
**Related:** Signature Check, Repackaging, RASP, Integrity Verdict

### RASP (Runtime Application Self-Protection)
**Meaning:** SDKs embedding runtime security (root detection, hooking detection, code integrity) inside the app. RASP vendors sell mobile app shielding as a service.
**Usage:** "The RASP SDK blocks Frida attach attempts and phones home."
**Related:** Anti-Tamper, App Shielding, Obfuscation, Detection

### App Shielding
**Meaning:** Commercial hardening bundling obfuscation, anti-debug, root detection, and encryption into the binary. Shielding raises reverse-engineering cost.
**Usage:** "App shielding obfuscated every class name and encrypted the strings."
**Related:** RASP, Obfuscation, String Encryption, Anti-Debug

### Obfuscation
**Meaning:** Transforming code to obscure semantics: renaming, control-flow flattening, string encryption. Obfuscation slows but does not stop determined analysis.
**Usage:** "Obfuscation renamed everything to a/b/c: jadx output is unreadable."
**Related:** R8, ProGuard, String Encryption, Deobfuscation

### String Encryption
**Meaning:** Encrypting literal strings in the binary and decrypting at runtime. String encryption hides URLs, keys, and SQL from static scans.
**Usage:** "String encryption hid the endpoint until runtime; hook the decryptor."
**Related:** Obfuscation, Static Analysis, Runtime Dump, Deobfuscation

### Anti-Debug
**Meaning:** Techniques detecting debuggers and profilers: ptrace self-attach, timing checks, debugger ports. Anti-debug raises the cost of dynamic analysis.
**Usage:** "Anti-debug checks the TracerPid in /proc/self/status before the license screen."
**Related:** ptrace, Debugger Detection, Timing Attack, RASP

### Debugger Attach (JDWP / LLDB)
**Meaning:** Connecting a debugger to a running app process to inspect and modify state. Android uses JDWP/ADB jdwp; iOS uses LLDB over debugserver.
**Usage:** "Attach LLDB to the stood-still process and dump the heap."
**Related:** JDB, LLDB, Breakpoint, Heap Dump

### Heap Dump / Memory Search
**Meaning:** Extracting the live object graph or scanning memory for strings, keys, and tokens. Heap dumps often reveal secrets cleared from UI.
**Usage:** "Heap-search with Objection for the session token in memory."
**Related:** Objection, Memory Forensics, Strings, Leaks

### Strings Extraction
**Meaning:** Pulling printable strings from binaries and resources for triage. Strings reveal URLs, SQL, crypto constants, and debug messages.
**Usage:** "Strings on the .so surfaced the flag format and the C2 domain."
**Related:** Triage, FLOSS, Static Analysis, IOC Extraction

### FLOSS
**Meaning:** A tool extracting obfuscated/stack strings beyond plain `strings`. FLOSS recovers strings built character-by-character at runtime.
**Usage:** "Run FLOSS on the loader to recover the hidden config strings."
**Related:** Strings Extraction, Obfuscation, Stack Strings, Triage

### IOC Extraction
**Meaning:** Collecting indicators of compromise (domains, IPs, hashes, keys) from a sample. IOCs feed detection rules and threat intelligence.
**Usage:** "Extracted IOCs went straight into the SIEM watchlist."
**Related:** Strings, Network Traffic, Threat Intel, YARA

### YARA Rule
**Meaning:** Patterns describing malware families for scanning files in bulk. YARA rules match strings, bytes, and structure heuristics.
**Usage:** "Write a YARA rule for the repackaged clones' injected library."
**Related:** IOC Extraction, Signature, Malware Family, Scanning

### Manifest Analysis
**Meaning:** Reviewing AndroidManifest entries for exported components, permissions, and debuggable flags. Manifest flaws are the cheapest wins in audits.
**Usage:** "Manifest analysis found an exported receiver with no permission."
**Related:** Manifest, Exported Component, Permissions Audit, Debuggable

### Permission Audit
**Meaning:** Comparing declared/requested permissions against purpose and policy. Excess permissions are a store-review and privacy risk.
**Usage:** "Permission audit flagged QUERY_ALL_PACKAGES with no justification."
**Related:** Manifest, Data Safety, Least Privilege, Dangerous Permissions

### Entitlements Audit
**Meaning:** Reviewing iOS entitlements in shipped binaries for overprivilege. get-task-allow and broad app groups in release builds are red flags.
**Usage:** "Entitlements audit caught get-task-allow in the production IPA."
**Related:** Entitlements, get-task-allow, Code Signing, Review

### Secrets Scanning (Mobile SAST)
**Meaning:** Searching binaries and bundles for hard-coded keys, tokens, and passwords. Mobile secrets leak via strings, plist files, and bundled configs.
**Usage:** "Secrets scanning found an AWS key in the app's bundled JSON."
**Related:** Static Analysis, Hard-Coded Secrets, Key Management, Rotation

### Hard-Coded Secret
**Meaning:** A credential embedded in shipped code, extractable by any analyst. Mobile apps must never embed long-lived secrets; use short-lived tokens instead.
**Usage:** "The hard-coded signing key decompiled straight out of the APK."
**Related:** Secrets Scanning, Token, Key Rotation, Backend Auth

### Traffic Analysis (Network Forensics)
**Meaning:** Analyzing captured flows for endpoints, leak patterns, and beaconing without necessarily decrypting. Metadata alone often exposes behavior.
**Usage:** "Traffic analysis showed beaconing every sixty seconds to a new domain."
**Related:** PCAP, Flow Records, DNS Analysis, Exfiltration Detection

### PCAP (Packet Capture)
**Meaning:** A file recording network packets for offline protocol analysis. Mobile PCAPs come from proxies, VPN captures, or rooted tcpdump.
**Usage:** "Open the PCAP in Wireshark and follow the suspicious stream."
**Related:** Wireshark, Traffic Analysis, Flow, tcpdump

### Wireshark
**Meaning:** The standard packet analyzer dissecting captures protocol by protocol. Mobile analysts filter by host, TLS SNI, and DNS.
**Usage:** "Filter the capture in Wireshark for the exfiltration domain."
**Related:** PCAP, Traffic Analysis, Dissector, tcpdump

### DNS Analysis
**Meaning:** Inspecting DNS queries for DGA domains, exfiltration encoding, and C2. DNS tunneling encodes data in subdomain labels.
**Usage:** "DNS analysis revealed base32-encoded subdomains: a tunneling channel."
**Related:** DGA, DNS Tunneling, PCAP, Domain Generation

### DGA (Domain Generation Algorithm)
**Meaning:** Malware algorithms generating pseudo-random domains for C2 fallback. DGA domains rotate daily to evade blocklists.
**Usage:** "Reverse the DGA seed so we can pre-register tomorrow's domains."
**Related:** DNS Analysis, C2, Sinkholing, Seed

### Sinkholing
**Meaning:** Redirecting malicious domains to a controlled server to observe infected devices. Sinkholes identify victims and disrupt botnets.
**Usage:** "Sinkholing the DGA domains counted the infected population."
**Related:** DGA, C2, Takedown, DNS

### SSLKEYLOGFILE (TLS Key Log)
**Meaning:** The environment variable causing TLS stacks to write session keys for decryption in Wireshark. Key logs decrypt captures without MITM proxies.
**Usage:** "Set SSLKEYLOGFILE on the test build and decrypt the capture locally."
**Related:** TLS Decryption, Wireshark, Session Keys, NSS Key Log

### Certificate Transparency Monitoring
**Meaning:** Watching CT logs for certificates issued for your domains to spot phishing and impersonation. CT monitoring feeds brand-protection alerts.
**Usage:** "CT monitoring caught a lookalike login domain within the hour."
**Related:** CT, Phishing, Brand Protection, Domain Monitoring

### API Discovery (Endpoint Enumeration)
**Meaning:** Harvesting endpoints from code, traffic, and docs to map the backend surface. Undocumented APIs are the richest mobile-audit targets.
**Usage:** "Endpoint enumeration from the decompiled client found the admin API."
**Related:** Traffic Interception, Static Analysis, API Security, Fuzzing

### Fuzzing (Mobile/API)
**Meaning:** Sending malformed or boundary inputs to inputs and APIs to find crashes and logic flaws. Mobile fuzzing targets parsers, deep links, and IPC.
**Usage:** "Fuzz the deep-link parser; a crafted URI crashed the router."
**Related:** AFL, Input Validation, Crash Analysis, IPC Fuzzing

### Deep Link Fuzzing / Intent Fuzzing
**Meaning:** Throwing malformed URIs and Intent extras at exported entry points. Exported components trusting extras are classic crash and bypass sources.
**Usage:** "Intent fuzzing found an exported activity trusting a file path extra."
**Related:** Fuzzing, Exported Component, Deep Link, Validation

### IPC Analysis (Android)
**Meaning:** Reviewing exported components, Binder services, and content providers for confused-deputy flaws. IPC surfaces cross every app boundary.
**Usage:** "IPC analysis found the provider leaking other apps' rows unauthenticated."
**Related:** Binder, ContentProvider, Exported Component, Permission Check

### WebView Analysis
**Meaning:** Auditing WebView bridges, file access, and mixed content in hybrid apps. JavascriptInterfaces exposed to remote content are critical flaws.
**Usage:** "WebView analysis found addJavascriptInterface reachable from any page."
**Related:** WebView, JavascriptInterface, XSS, Universal XSS

### JavascriptInterface Abuse
**Meaning:** A Java bridge object callable from loaded web content, historically exploitable via reflection. Unannotated bridges on old APIs allowed remote code execution.
**Usage:** "The unannotated JavascriptInterface gave the page reflective Java access."
**Related:** WebView, @JavascriptInterface, Reflection, RCE

### Universal XSS (UXSS)
**Meaning:** WebView flaws letting one origin access other origins' data or bridges. UXSS combines file access and scheme handling bugs.
**Usage:** "UXSS via file:// access let a local page read the app's bridge state."
**Related:** WebView, Same-Origin Policy, File Access, XSS

### Binary Triage
**Meaning:** Fast first-pass classification: hashes, strings, imports, packer checks. Triage decides where deep analysis time goes.
**Usage:** "Triage said packed and native-heavy: budget a full week."
**Related:** Strings, Packer Detection, Hashing, IOC Extraction

### Packer / Protector Detection
**Meaning:** Identifying packers that compress/encrypt the real payload until runtime. Packed samples need memory dumping after unpacking.
**Usage:** "The packer stub decrypts at runtime; dump memory after the jump."
**Related:** Unpacking, Memory Dump, Obfuscation, Anti-Analysis

### Memory Dumping (Runtime Unpacking)
**Meaning:** Extracting decrypted code from process memory after a packer unpacks it. Dumping defeats most commercial protectors given execution.
**Usage:** "Dump the process heap to recover the unpacked DEX."
**Related:** Packer, Unpacking, Frida, DEX Dump

### DEX Dumping (frida-dexdump)
**Meaning:** Reconstructing DEX files from loaded memory classes. DEX dumping recovers code hidden by packers and dynamic loading.
**Usage:** "Run frida-dexdump on the packed app to recover the real classes."
**Related:** Memory Dumping, Packer, Frida, ClassLoader

### ClassLoader Analysis
**Meaning:** Tracing dynamic class loading (DexClassLoader, PathClassLoader) that fetches code at runtime. Analysts dump loaded classes to see hidden payloads.
**Usage:** "Hook ClassLoader.loadClass to log the plug-in classes it pulls."
**Related:** DexClassLoader, Dynamic Loading, Hot Patch, Plugin Framework

### Dynamic Code Loading
**Meaning:** Downloading and executing code after install, restricted by store policy. Dynamic loading is both a feature mechanism and a malware technique.
**Usage:** "Dynamic code loading pulled the second-stage DEX from the CDN."
**Related:** ClassLoader, Store Policy, HotFix, Plugin

### HotFix / Hot Patch
**Meaning:** Frameworks patching app code at runtime without a store update: Alibaba Sophix, Tinker. Hot patches are dynamic loading with legitimate purpose.
**Usage:** "The hotfix patched the payment class without a review cycle."
**Related:** Dynamic Code Loading, Tinker, Patch Dex, Policy Risk

### Tinker
**Meaning:** Tencent's hot-fix framework applying patch DEXes at launch. Tinker illustrates engineered dynamic loading in production apps.
**Usage:** "Tinker shipped the crash fix as a patch while review ran."
**Related:** HotFix, Dynamic Loading, DEX Patch, Gray Release

### Behavior Monitoring (Sandbox Analysis)
**Meaning:** Detonating a sample in an instrumented environment recording files, network, and API calls. Mobile sandboxes use emulators with syscall tracing.
**Usage:** "Sandbox analysis logged the SMS sends the static scan missed."
**Related:** Dynamic Analysis, Emulator, Syscall Trace, Behavioral IOC

### Syscall Tracing (strace / Frida Stalker)
**Meaning:** Recording system calls to observe file, network, and process behavior. Frida Stalker follows instruction-level execution for coverage.
**Usage:** "Strace the native library to see which syscalls gate the check."
**Related:** Frida Stalker, Tracing, Native Analysis, Coverage

### Frida Stalker
**Meaning:** Frida's instruction-level tracer following executed blocks in a thread. Stalker reveals actually-taken paths through obfuscated code.
**Usage:** "Stalk the check function to uncover the comparison branch."
**Related:** Syscall Tracing, Coverage, Instrumentation, Tracing

### Coverage (Code Coverage in Analysis)
**Meaning:** Measuring which code paths executed during a run. Coverage guides fuzzing and shows untested anti-analysis branches.
**Usage:** "Coverage showed the fallback login path never ran in the emulator."
**Related:** Fuzzing, Instrumentation, Dynamic Analysis, Path Exploration

### Frida Detection
**Meaning:** App checks for Frida artifacts: ports 27042, agent maps, named threads, D-Bus strings. Detection hooks and renames evade most checks.
**Usage:** "Frida detection probed localhost:27042 before the login screen."
**Related:** Anti-Analysis, Port Scan, Gadget, Bypass

### Integrity Check (Self-Checksum)
**Meaning:** Runtime hash comparisons of code segments and signatures. Self-checksums detect patched binaries mid-flight.
**Usage:** "The self-checksum flagged our patched method and exited."
**Related:** Anti-Tamper, Hash Comparison, RASP, Signature Check

### Environment Fingerprinting
**Meaning:** Collecting device signals (model, locale, sensors, battery) to identify automation. Fingerprints feed emulator and bot detection.
**Usage:** "Environment fingerprinting spotted the missing battery sensor."
**Related:** Emulator Detection, Device Fingerprint, Bot Detection, Signals

### Timing Checks (Anti-Analysis)
**Meaning:** Measuring execution time to detect single-stepping, emulation, and breakpoints. Debuggers distort timings measurably.
**Usage:** "Timing checks caught the breakpoint in the license validator."
**Related:** Anti-Debug, RDTSC, Emulator Detection, Frida Stalker

### Comparison / Judgment Terms
**Meaning:** Placeholder entry to keep counting explicit: see neighboring analysis terms.
**Usage:** "Compare static findings against a dynamic trace before escalating."
**Related:** Static Analysis, Dynamic Analysis, Triangulation

### Triangulation (Analysis Methodology)
**Meaning:** Confirming findings across static, dynamic, and traffic evidence before reporting. Triangulation separates real bugs from tool noise.
**Usage:** "Triangulate the jadx finding with a Frida trace and a capture."
**Related:** Static Analysis, Dynamic Analysis, Verification, Reporting

### Report Writing (Finding / Evidence)
**Meaning:** Documenting a confirmed issue with reproduction steps, evidence, impact, and remediation. Mobile reports include build hashes and device details.
**Usage:** "Write the finding with the exact build, steps, and captured request."
**Related:** Evidence, Reproduction, Severity, Remediation
