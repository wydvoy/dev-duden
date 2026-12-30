# Porting & Multiplatform

Terms for shipping one game across several consoles and PC.

### multiplatform development (multiplatform release)
**Meaning:** Building and shipping one game on several consoles and PC from a shared codebase, with platform abstraction layers, per-platform builds and certification. Lowest-common-denominator hardware often sets the content budget.
**Usage:** "Being multiplatform means the Switch build sets our memory budget for everyone."
**Related:** porting (console port), console porting budgets (port budgets), platform abstraction layer
**Plain:** Multiplatform development means making one game that comes out on several consoles and PC at once, sharing most of the work.
**Simple:** Like publishing one book in hardback, paperback and e-book, each needing its own small adjustments.

### porting (console port)
**Meaning:** Adapting a game built for one platform to run on another console or PC, rewriting platform code, rendering and input, and fitting content into the target's memory and performance budgets. Often done by a separate studio.
**Usage:** "The port runs, but textures need another pass to fit the handheld's memory."
**Related:** multiplatform development, console porting budgets (port budgets), platform certification
**Plain:** Porting means adapting a game made for one machine so it runs properly on another, often weaker or different, machine.
**Simple:** Like adapting a stage play to a smaller theatre: same story, but sets and lighting must change.

### Proton (Steam Play)
**Meaning:** Valve's compatibility layer that runs Windows games on Linux, built on Wine and translation from DirectX to Vulkan with DXVK and VKD3D-Proton. It powers SteamOS devices such as Steam Deck, and together with the FEX emulator it runs x86 games on Arm hardware such as Steam Frame.
**Usage:** "It runs fine under Proton; the only crash was the anti-cheat until we enabled its Proton support."
**Related:** Wine (Wine Is Not an Emulator), compatibility layer, Vulkan, Steam Deck Verified (Deck compatibility rating)
**Plain:** Software from Valve that lets games made for Windows run on Linux computers, including the Steam Deck, without being rewritten.
**Simple:** Like a live interpreter who lets a Windows game talk to a Linux machine as if they spoke the same language.

### cross-gen development (last-gen and current-gen)
**Meaning:** Shipping one game on two console generations at once, such as PS4 and PS5, which forces content and systems to fit the older hardware's CPU, memory and storage speed while scaling features up on newer machines.
**Usage:** "Because we're cross-gen, the streaming design has to survive a hard drive, not just an SSD."
**Related:** console porting budgets (port budgets), hardware budgets (performance budgets), quality presets and scalability groups (low/medium/high scaling), performance mode vs quality mode (graphics modes)
**Plain:** Making one game that runs on both an older and a newer console, so it must fit the old machine while looking better on the new one.
**Simple:** Like writing a play that must work in a small village hall and a big modern theatre.

### porting studio (porting partner, co-development partner)
**Meaning:** An external studio contracted to bring an existing game to additional platforms or to co-develop a version, typically handling engine adaptation, performance work and certification while the original team keeps creative ownership.
**Usage:** "The handheld version goes to a porting studio; we'll give them source access and a weekly build."
**Related:** porting, outsourcing (art outsourcing, co-development), certification, cross-gen development (last-gen and current-gen)
**Plain:** An outside game company hired to adapt an existing game so it runs on other consoles or devices.
**Simple:** Like a publisher hiring a translator to turn a finished book into another language, while the author keeps control of the story.
