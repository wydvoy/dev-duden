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

### lead platform
**Meaning:** The platform a multiplatform game is developed and tuned on first, used as the reference for the other versions. Choosing a weaker console as lead makes later ports easier, while choosing a strong PC often means cutting things afterwards.
**Usage:** "The handheld is the lead platform, so every level has to run there before it counts as done."
**Related:** porting, platform parity (feature parity), downport (impossible port), performance budget
**Plain:** One version of the game is built first and sets the standard. The versions for other machines are adapted from it.
**Simple:** A dressmaker cuts one size first and derives the other sizes from that pattern.

### platform parity (feature parity)
**Meaning:** The goal of giving each platform's version the same content, features and comparable quality, even though the hardware differs. Teams track what is missing or lowered on each console, and some platform rules or publishing agreements set expectations about it.
**Usage:** "Photo mode is missing on one console, which breaks feature parity, so it moves up the list."
**Related:** lead platform, quality preset per platform (device profile), cross-play, certification requirements
**Plain:** Players on every machine should get roughly the same game. Nobody should find whole parts missing because of which console they own.
**Simple:** A film shown in a large and a small cinema has the same scenes, though one screen looks sharper.

### day-and-date port vs late port
**Meaning:** A day-and-date port ships on the same day as the original version, so it is built in parallel while the game is still changing. A late port starts from a finished or nearly finished game and releases months or years later.
**Usage:** "We pushed for a day-and-date port, which means merging the other team's changes every week until launch."
**Related:** lead platform, code freeze, certification, porting studio
**Plain:** Either the new console version comes out together with the others, or it follows later. Releasing together is harder because the game is still moving.
**Simple:** Translating a book while the author is still rewriting chapters, compared with translating it after it's printed.

### downport (impossible port)
**Meaning:** A port that moves a game built for strong hardware onto a much weaker machine, by cutting resolution, frame rate, texture detail, draw distance or crowd density and often rewriting systems. Players call a surprisingly successful one an impossible port.
**Usage:** "For the downport, we halved the crowd size and streamed the city in smaller blocks."
**Related:** asset downscaling (texture downscale), dynamic resolution, locked 30 fps (frame rate cap), memory budget
**Plain:** A demanding game is squeezed onto a smaller machine. Pictures get less detailed and some things are rebuilt so it still runs well.
**Simple:** Moving from a big house into a studio apartment: the same life has to fit, so much is shrunk, stacked or left behind.

### conditional compilation
**Meaning:** Using build switches so that the compiler includes only the code meant for the current platform or configuration. Console projects use it to keep each vendor's confidential API calls, debug tools and platform workarounds out of other builds.
**Usage:** "Wrap that trophy call in a platform define, otherwise the PC build won't compile."
**Related:** preprocessor macro, platform abstraction layer, build configuration, build break
**Plain:** Parts of the program are switched in or out before it is built, so each console gets only the code that belongs to it.
**Simple:** A form letter with optional paragraphs, where only the ones for that reader's country get printed.

### game engine console support
**Meaning:** The parts of a game engine that let it build and run on consoles, such as platform code, graphics back ends and SDK integrations. Because console SDKs are confidential, these parts are usually given only to developers approved by the platform holder.
**Usage:** "The engine has console support, but we can't download it until our developer application is approved."
**Related:** platform SDK, registered developer program, non-disclosure agreement (NDA), development kit
**Plain:** A game engine is the base software a game is built with. The pieces that make it work on consoles are locked away until the console maker approves you.
**Simple:** A workshop lends hand tools to anyone, but opens the special machine room only to people who passed its check.

### Unreal Engine console platform extensions
**Meaning:** Separate folders of Unreal Engine code, configuration and build rules for individual consoles, kept apart from the publicly available engine source. Licensed developers who are approved for a platform get access and drop them into their engine tree.
**Usage:** "Sync the platform extension for that console into the engine, then regenerate the project files."
**Related:** platform SDK, device profile, development kit, source build
**Plain:** The console-specific parts of this game engine come as extra packages. Only studios allowed to make games for that console receive them.
**Simple:** A public recipe book with a sealed extra chapter that is handed only to those who signed for it.

### Unity console modules (Unity build support)
**Meaning:** Add-ons for the Unity editor that let a project be built for a specific console. They are not part of the public download and become available only to developers whom the platform holder has approved.
**Usage:** "The build target is greyed out because this machine doesn't have the console module installed."
**Related:** IL2CPP (console scripting backend), platform SDK, development kit, build target
**Plain:** To export a Unity game to a console, you need an extra piece that you only get after the console maker accepts you.
**Simple:** Your car can tow a trailer only after a hitch is fitted, and this hitch is handed out only to approved drivers.

### Godot console port
**Meaning:** A console version of a Godot game. The open source engine cannot ship console code, because platform SDKs are confidential, so teams license a ready-made port from a middleware vendor, hire a porting company or write their own platform layer.
**Usage:** "Budget for the Godot console port now, since we can't just click export for that one."
**Related:** porting studio, platform SDK, non-disclosure agreement (NDA), export template
**Plain:** This free engine cannot publicly include the secret parts consoles need. Getting a game onto a console takes outside help or extra work.
**Simple:** A free public map can't show the inside of a restricted building, so you need a guide who has clearance.

### GameMaker console export
**Meaning:** The option in GameMaker to build a game for consoles. It needs the license tier that includes consoles, approval from the platform holder and the platform's own tools, and it is mostly used by small teams with 2D games.
**Usage:** "The console export works, but we still have to add controller prompts and handle suspend before submitting."
**Related:** platform SDK, certification, development kit, controller support
**Plain:** This game-making tool can turn a game into a console version once you have the right license and the console maker's permission.
**Simple:** A home baker can sell through a shop only after buying a trading license and getting the shop's approval.

### IL2CPP (console scripting backend)
**Meaning:** Unity's tool that converts compiled C# code into C++, which the console's native compiler then turns into machine code. It is used on consoles because they generally do not allow code to be compiled while the game runs.
**Usage:** "It works in the editor but crashes with IL2CPP, probably a type that got stripped from the build."
**Related:** ahead-of-time compilation (AOT on console), managed code stripping, just-in-time compilation restriction (JIT ban), C#
**Plain:** The game's scripts are translated into another programming language before release, so the console only ever runs finished machine instructions.
**Simple:** Instead of bringing a live interpreter to the meeting, you translate the whole speech beforehand and hand out the printed version.

### ahead-of-time compilation (AOT on console)
**Meaning:** Turning scripts or intermediate code into machine code while the game is built, not while it runs. Consoles generally require it, so features that create new code at run time, such as some reflection or generics tricks, can fail there.
**Usage:** "That serializer generates code on the fly, which won't survive AOT on console."
**Related:** IL2CPP (console scripting backend), just-in-time compilation restriction (JIT ban), reflection, code stripping
**Plain:** All the translation into the console's own instructions happens before the game is sold. Nothing new gets translated while you play.
**Simple:** A ready-made meal is cooked at the factory, since the place where you eat it has no stove.

### endianness (byte order)
**Meaning:** The order in which the bytes of a multi-byte number are stored. Ports to or from big-endian PowerPC consoles had to swap bytes in saves, assets and network messages, while current consoles are little-endian.
**Usage:** "The mesh loads as garbage on the old hardware because nobody byte-swapped the vertex data."
**Related:** byte swapping, PowerPC consoles (GameCube, Wii, Xbox 360), serialization, save compatibility across platforms
**Plain:** Machines can store the parts of a number front to back or back to front. Data made for one kind must be flipped for the other.
**Simple:** One country writes dates day first, another month first. Read with the wrong habit, the same digits mean something else.

### x86-64 vs ARM port differences
**Meaning:** Issues that appear when a game moves between x86-64 and ARM processors. ARM allows more memory reordering between threads, vector code written with SSE or AVX needs NEON equivalents, and compiler defaults such as whether plain char is signed can differ.
**Usage:** "That lock-free queue only fails on ARM, because it quietly relied on x86 ordering."
**Related:** memory barrier (memory ordering), SIMD (single instruction, multiple data), NEON, undefined behavior
**Plain:** Two families of processors follow slightly different rules. Code that happens to work on one can misbehave on the other.
**Simple:** A driver used to right-hand traffic has to unlearn habits on the left, even though the car works the same way.

### floating-point determinism
**Meaning:** Getting bit-identical results from decimal-number math on every run and platform. Compilers, optimization settings and math libraries can make results differ slightly, which breaks lockstep multiplayer, replays and cross-play when machines simulate the game separately.
**Usage:** "The replay drifts on one console, so we're hunting a floating-point determinism problem in the physics."
**Related:** lockstep networking, fixed-point math, desync, cross-play
**Plain:** Two machines can do the same sum and differ by a tiny amount. Over thousands of steps the game worlds stop matching.
**Simple:** Two hikers follow the same compass directions with a one-degree difference and end up in different valleys.

### UI scaling for TV and handheld
**Meaning:** Adapting menus and on-screen information so they stay readable both on a television across the room and on a small handheld screen. Layouts use relative anchors, safe areas and an adjustable scale in place of fixed pixel positions.
**Usage:** "Docked looks fine, but in handheld mode the inventory needs a bigger UI scale."
**Related:** safe area, text size requirement (readable font size), docked and handheld mode, resolution independence
**Plain:** The buttons and text are resized to fit where the game is played, so you can read them on a big screen or a small one.
**Simple:** A road sign and a pocket map show the same names at very different sizes.

### text size requirement (readable font size)
**Meaning:** A minimum size for in-game text so it can be read on televisions from the sofa and on portable screens. Platform guidelines and accessibility recommendations address it, and ports from PC often need larger fonts and reflowed layouts.
**Usage:** "QA filed the subtitles as unreadable in handheld, so we need a larger default font size."
**Related:** UI scaling for TV and handheld, accessibility, subtitles, safe area
**Plain:** Words on screen have to be big enough to read from where the player sits. Tiny text that worked on a desk monitor often doesn't.
**Simple:** A menu board in a café uses big letters because guests read it from the back of the queue.

### mouse-to-controller redesign
**Meaning:** Reworking an interface and controls made for a pointer so they work with sticks and buttons. It typically means focus-based menu navigation, radial menus, button shortcuts and aim assistance, not just moving a virtual cursor around.
**Usage:** "A virtual cursor feels awful in that skill tree, so the port needs a proper mouse-to-controller redesign."
**Related:** focus navigation, radial menu, aim assist, input prompts
**Plain:** A game made for a computer mouse is reorganized so it feels natural with a gamepad.
**Simple:** A TV remote works best stepping from button to button, not steering an arrow across the screen.

### save compatibility across platforms
**Meaning:** Writing save data so another platform's build can read it, which matters for cross-save. The format must not depend on compiler struct layout, byte order, pointer values or platform types, and should carry a version number.
**Usage:** "We can't dump the struct straight to disk if we want save compatibility across platforms."
**Related:** serialization, cross-save, endianness (byte order), save data versioning
**Plain:** A saved game made on one machine should open correctly on another. That works only if both agree exactly on how it is written.
**Simple:** A recipe written with standard units can be cooked in any kitchen, while "use my blue cup" cannot.

### asset downscaling (texture downscale)
**Meaning:** Producing smaller versions of textures, models, audio and other content so a game fits the memory, storage and bandwidth of weaker hardware. It is usually automated per platform in the build pipeline, with hand fixes where quality suffers.
**Usage:** "Downscale those textures one step for the handheld, but leave the UI atlas at full size."
**Related:** texture compression, mipmap, level of detail (LOD), memory budget
**Plain:** Pictures and sounds are made smaller for weaker machines, so everything still fits.
**Simple:** Printing holiday photos in a smaller format so they all fit into a slim album.

### quality preset per platform (device profile)
**Meaning:** A named set of graphics and performance settings applied automatically on a given console model or mode, covering things such as resolution, shadow quality and level-of-detail distances. Players may see a choice like performance or quality mode.
**Usage:** "The base model gets its own device profile with shorter shadow distance and a lower resolution cap."
**Related:** dynamic resolution, performance mode, level of detail (LOD), platform parity (feature parity)
**Plain:** The game knows which machine it is on and picks settings that suit its strength.
**Simple:** A washing machine program chosen for the fabric: one button sets temperature, spin and time together.

### locked 30 fps (frame rate cap)
**Meaning:** Holding the game at a steady 30 frames per second when 60 cannot be reached reliably. Each frame gets about 33 milliseconds, and even pacing matters, since an uneven 30 feels like stutter.
**Usage:** "We'd rather ship a locked 30 than a rate that jumps between 40 and 60."
**Related:** frame pacing, frame budget, vertical sync (VSync), performance mode
**Plain:** The game shows 30 pictures each second, every time. A steady slower pace looks better than a fast one that keeps stumbling.
**Simple:** Walking to an even drumbeat is more comfortable than sprinting and stopping in turns.

### Wine
**Meaning:** Compatibility software that lets Windows programs run on Linux by implementing the Windows APIs there, without emulating a processor. Proton builds on it, so a Windows game on Steam Deck depends on how well Wine covers what it calls.
**Usage:** "The launcher fails under Wine, which is why the game won't start on the Deck."
**Related:** Proton, DXVK and VKD3D-Proton, Steam Deck, compatibility layer
**Plain:** Wine lets a program made for Windows run on Linux by answering its requests the way Windows would.
**Simple:** A travel plug adapter lets your charger work in a foreign socket without changing the charger.

### DXVK and VKD3D-Proton
**Meaning:** Translation layers that turn Direct3D graphics calls into Vulkan calls. DXVK covers the older Direct3D versions up to 11 and VKD3D-Proton covers Direct3D 12, and Proton uses both to run Windows games on Steam Deck.
**Usage:** "The flicker only happens through VKD3D-Proton, so test that render pass on the Deck."
**Related:** Proton, Vulkan, Direct3D, shader cache, Wine
**Plain:** Many games give drawing orders in Windows' graphics language. These two tools translate the orders into one that Linux graphics drivers understand.
**Simple:** An interpreter standing between a chef who gives orders in French and a kitchen that only understands Italian.

### Steam Linux Runtime
**Meaning:** A fixed set of Linux libraries, run in a container, that Steam provides so games meet the same environment across distributions. Developers of native Linux builds target it, and it keeps system updates from breaking older titles.
**Usage:** "Build against the Steam Linux Runtime, not whatever libraries happen to be on your desktop."
**Related:** Proton, container, shared library, Steam Deck
**Plain:** Linux systems differ from each other. Steam brings its own standard set of building blocks so a game behaves the same on all of them.
**Simple:** A touring band brings its own instruments so the show sounds alike in every hall.
