# OS Integration

### file association
**Meaning:** Registration mapping a filename extension or MIME type to the application that opens it by default.
**Usage:** "Claim the file association so double-clicking a project opens our editor."
**Related:** protocol handler, default app, MIME type

### default app
**Meaning:** The application the OS launches for a file type or scheme when the user invokes it.
**Usage:** "Becoming the default app starts as an explicit user choice in Settings."
**Related:** file association, chooser prompt, UserChoice

### UserChoice (Windows default app)
**Meaning:** The protected registry record of a user's default-app choice on modern Windows.
**Usage:** "UserChoice is hash-protected; installers cannot silently set it."
**Related:** default app, registry, ProgID

### ProgID (programmatic identifier)
**Meaning:** A Windows registry identifier naming an app's file-type registration and verbs.
**Usage:** "Each extension points at its own ProgID verb open command."
**Related:** file association, registry, verb

### MIME type association
**Meaning:** Mapping an internet media type such as text/plain or application/pdf to a handling application.
**Usage:** "The MIME type association decides which app the browser hands downloads to."
**Related:** file association, content type, handler

### protocol handler (URL scheme handler)
**Meaning:** Registration of a URL scheme such as mailto: or myapp: so links activate the app.
**Usage:** "Register the myapp protocol handler for passwordless sign-in links."
**Related:** deep link, URL scheme, file association

### deep link
**Meaning:** A URL that opens an app at a specific screen or resource, not just its front door.
**Usage:** "The deep link restores the exact document from the shared link preview."
**Related:** protocol handler, URL scheme, activation

### URL scheme
**Meaning:** The prefix before a colon identifying a protocol, such as https: or tel:.
**Usage:** "Pick a URL scheme unlikely to collide with forty other apps."
**Related:** protocol handler, deep link

### custom scheme (app scheme)
**Meaning:** A privately claimed URL scheme invoking one's own application.
**Usage:** "The custom scheme is a public namespace: anyone can squat it."
**Related:** URL scheme, protocol handler, verified links

### verified app links
**Meaning:** OS-checked links (Android App Links, iOS Universal Links, Windows) binding domains to apps cryptographically.
**Usage:** "Verified app links stop any app from intercepting our https links."
**Related:** deep link, universal link, assetlinks

### universal link (iOS/macOS)
**Meaning:** An https link the OS routes to an installed app that proved domain ownership.
**Usage:** "A universal link opens the app to the article, not the browser."
**Related:** verified app links, deep link, AASA

### shell extension
**Meaning:** A DLL or package plugging custom behavior into Explorer/Finder: icons, menus, preview handlers.
**Usage:** "Our shell extension adds status icons to synced files in Explorer."
**Related:** context menu, icon overlay, COM

### context menu (shell context menu)
**Meaning:** The right-click command list an app contributes verbs to for files and folders.
**Usage:** "The context menu entry must appear fast or Explorer feels sluggish."
**Related:** shell extension, verb, IContextMenu

### IContextMenu
**Meaning:** The legacy COM interface a shell extension implements to populate context menus.
**Usage:** "IContextMenu handlers run in Explorer's process, so crashes hang the shell."
**Related:** shell extension, COM, context menu

### context menu handler (modern Windows)
**Meaning:** Packaged app extensions (IExplorerCommand) contributing Windows 11 context-menu entries.
**Usage:** "The modern context menu handler declares sparse-package commands."
**Related:** IExplorerCommand, sparse package, shell extension

### IExplorerCommand
**Meaning:** The modern COM interface for Explorer commands shown in context menus and toolbars.
**Usage:** "IExplorerCommand lets us add one tidy entry instead of a legacy handler."
**Related:** context menu handler, shell extension

### icon overlay handler
**Meaning:** A shell extension drawing badges (sync state, lock) over file icons.
**Usage:** "The icon overlay handler must answer for thousands of files instantly."
**Related:** shell extension, Explorer, thumbnail handler

### thumbnail handler
**Meaning:** A shell extension generating preview thumbnails for custom file formats.
**Usage:** "A crashing thumbnail handler blanks the whole folder view."
**Related:** shell extension, preview handler, Explorer

### preview handler
**Meaning:** A shell extension rendering a file's preview in Explorer's preview pane.
**Usage:** "Our preview handler reuses the document renderer in a surrogate process."
**Related:** thumbnail handler, shell extension, surrogate

### property handler (shell)
**Meaning:** A shell extension supplying extra metadata columns for files in Explorer details views.
**Usage:** "The property handler surfaced duration and dimensions for media files."
**Related:** shell extension, metadata, Explorer

### copy hook / drop handler
**Meaning:** Shell extension points notified on copy/move operations or receiving dropped files.
**Usage:** "The copy hook logs the move but must never block the operation."
**Related:** shell extension, drag-drop, Explorer

### autostart (auto-launch)
**Meaning:** Any mechanism launching an app or helper automatically: login items, Run keys, tasks, LaunchAgents.
**Usage:** "Autostart should launch the tray helper, never the full editor."
**Related:** Run key, login item, scheduled task

### login item (cross-platform)
**Meaning:** The user-facing concept of apps opening at sign-in across macOS, Windows, and Linux desktops.
**Usage:** "Respect the user's login-item toggle; never re-enable it silently."
**Related:** autostart, SMAppService, Run key

### StartupApproved (Windows)
**Meaning:** Registry state recording whether a startup item is enabled in Task Manager.
**Usage:** "Users disabling us in StartupApproved shows as Disabled in Task Manager."
**Related:** autostart, Task Manager, Run key

### desktop entry (.desktop file)
**Meaning:** A Linux freedesktop file describing an app's name, icon, exec line, categories, and MIME associations.
**Usage:** "The .desktop file is how Linux menus and launchers discover us."
**Related:** MIME type, autostart, XDG

### XDG autostart
**Meaning:** The freedesktop autostart spec using .desktop files in ~/.config/autostart.
**Usage:** "XDG autostart launches the helper hidden at session start."
**Related:** desktop entry, autostart, freedesktop

### clipboard
**Meaning:** The shared transient buffer for text, images, and files exchanged between applications.
**Usage:** "Offer text, HTML, and file contents on the clipboard simultaneously."
**Related:** clipboard format, delayed rendering, ownership

### clipboard format
**Meaning:** A typed clipboard payload flavor (plain text, RTF, PNG, file list) an app can offer or accept.
**Usage:** "Paste prefers the richest clipboard format the source offers."
**Related:** clipboard, CF_UNICODETEXT, HTML clipboard

### delayed rendering (clipboard)
**Meaning:** Deferring clipboard data production until a consumer requests that format.
**Usage:** "Delayed rendering lets us copy a huge table without serializing it upfront."
**Related:** clipboard, clipboard format, IDataObject

### clipboard ownership
**Meaning:** The rule that clipboard content lives as long as its source process offers it, lost on exit unless persisted.
**Usage:** "Clipboard ownership ends at exit unless we persist the content."
**Related:** clipboard, delayed rendering, persistence

### clipboard history
**Meaning:** OS-retained sequences of clipboard contents (Windows, GNOME) letting users paste older items.
**Usage:** "Clipboard history excludes content we marked exclude-from-history."
**Related:** clipboard, privacy, exclude flag

### drag and drop (drag-drop)
**Meaning:** Pointer gesture moving data between windows/apps via drag source and drop target protocols.
**Usage:** "Drag and drop must show a valid-copy cursor over the drop target."
**Related:** IDataObject, DnD data formats, NSDragging

### drag source
**Meaning:** The initiating side packaging dragged data and handling drag end/cancel outcomes.
**Usage:** "The drag source offers file paths and text flavors together."
**Related:** drag and drop, drop target, drag image

### drop target
**Meaning:** A control/window accepting dragged data, validating formats, and performing the drop.
**Usage:** "The drop target rejects folders over the size limit during dragenter."
**Related:** drag and drop, drag source, pasteboard

### NSDragging / pasteboard (macOS)
**Meaning:** AppKit's drag protocol using NSPasteboard to carry typed representations between apps.
**Usage:** "Put file URLs on the pasteboard so Finder accepts the drag."
**Related:** drag and drop, drop target, AppKit

### IDataObject (OLE drag-drop)
**Meaning:** The COM data-transfer interface underpinning Windows drag-and-drop and clipboard sharing.
**Usage:** "IDataObject enumerates the formats offered by the drag source."
**Related:** COM, drag and drop, clipboard

### public data formats (drag-drop)
**Meaning:** Standardized drag payload types (file URLs, text, images) recognized across applications.
**Usage:** "Use public data formats so other apps can receive our drags."
**Related:** drag and drop, MIME type, UTI

### UTI (Uniform Type Identifier)
**Meaning:** Apple's reverse-DNS type taxonomy for files and clipboard content, e.g. public.png.
**Usage:** "Declare our documents under a UTI conforming to public.data."
**Related:** MIME type, file association, pasteboard

### accessibility API
**Meaning:** OS interfaces exposing UI structure and actions to assistive technology and automation.
**Usage:** "Every custom control needs an accessibility API implementation."
**Related:** UI Automation, AT-SPI, NSAccessibility

### NSAccessibility
**Meaning:** AppKit's accessibility protocol exposing elements, actions, and notifications to VoiceOver.
**Usage:** "NSAccessibility attributes give VoiceOver the slider's value."
**Related:** accessibility API, AppKit, VoiceOver

### AT-SPI (Assistive Technology Service Provider Interface)
**Meaning:** Linux's D-Bus-based accessibility bus connecting apps to screen readers.
**Usage:** "Missing AT-SPI events left Orca silent on our custom widgets."
**Related:** accessibility API, D-Bus, screen reader

### UI Automation patterns
**Meaning:** UIA capability interfaces (Invoke, Toggle, Value, SelectionItem) describing how elements behave.
**Usage:** "Implement the Toggle pattern so the switch reports its state correctly."
**Related:** UI Automation, accessibility API, test automation

### screen reader support
**Meaning:** Making an app operable and understandable through speech/braille output via accessibility APIs.
**Usage:** "Screen reader support is tested with the real narrator, not just labels."
**Related:** accessibility API, VoiceOver, Narrator

### high contrast mode
**Meaning:** An OS theme replacing colors with system high-contrast palette for low-vision users.
**Usage:** "High contrast mode uses system colors; hardcoded hex breaks it."
**Related:** dark mode, system colors, accessibility

### dark mode integration
**Meaning:** Following the OS light/dark appearance across windows, icons, and web content.
**Usage:** "Dark mode integration includes the title bar and scrollbars, not just background."
**Related:** nativeTheme, system appearance, theme

### system tray / notification area
**Meaning:** The persistent status-icons region (Windows tray, GNOME top bar, macOS menu bar) for background apps.
**Usage:** "The system tray icon exists on Windows; Linux needs appindicator."
**Related:** Tray, NSStatusItem, appindicator

### notification area overflow
**Meaning:** Windows' hidden-icons overflow holding tray icons not pinned to the visible tray.
**Usage:** "Most users never find us in the notification area overflow."
**Related:** system tray, tray icon, discoverability

### badge (app badge)
**Meaning:** A count or dot shown on Dock/taskbar/launcher icons indicating pending items.
**Usage:** "Clear the badge only after the underlying count is actually read."
**Related:** Dock tile, taskbar overlay, notification

### taskbar thumbnail toolbar
**Meaning:** Windows taskbar thumbnail buttons offering quick play/pause or mail actions.
**Usage:** "The taskbar thumbnail toolbar controls playback without focusing the window."
**Related:** taskbar, jump list, overlay icon

### jump list (Windows)
**Meaning:** Taskbar right-click recents and pinned tasks for an app.
**Usage:** "Add jump list destinations for recent documents."
**Related:** taskbar, recent documents, pinned items

### recent documents (OS integration)
**Meaning:** OS-maintained lists (Windows jump lists, macOS recent apps/docs, GNOME recent files) of opened files.
**Usage:** "Register opened files with recent documents so Start shows them."
**Related:** jump list, launcher recents, privacy

### thumbnail toolbar / taskbar progress
**Meaning:** Progress bar and state flags drawn on a Windows taskbar button during long work.
**Usage:** "Taskbar progress makes long exports visible without opening the app."
**Related:** jump list, badge, progress

### share target / share extension
**Meaning:** OS-provided sharing pickers ("Share..." sheets/menus) letting apps receive content from others.
**Usage:** "Register as a share target so other apps can send us links."
**Related:** NSSharingService, share intent, Services

### print-to-app / printer driver integration
**Meaning:** Registering an app or virtual printer path so OS print flows can send jobs to it.
**Usage:** "Print-to-app integration renders the PDF via the standard print pipeline."
**Related:** printing, shell extension, virtual printer

### shell open verb
**Meaning:** The registry or manifest command the shell runs ("open", "edit", "print") for a file type.
**Usage:** "Point the shell open verb at the single-instance launcher."
**Related:** ProgID, file association, verb

### verb (shell verb)
**Meaning:** A named action on a file type invoked from context menus or double-click.
**Usage:** "Add an Edit verb beside Open in the file's context menu."
**Related:** shell open verb, context menu

### default browser / default handler competition
**Meaning:** The OS-mediated contest among apps claiming a handler role, resolved by user choice prompts.
**Usage:** "Default handler competition is why we show a friendly in-app prompt."
**Related:** default app, protocol handler, chooser

### handler chooser prompt
**Meaning:** The OS dialog asking the user which app should handle a type/scheme.
**Usage:** "Trigger the handler chooser prompt only from a user gesture."
**Related:** default app, file association

### app registration (launchers)
**Meaning:** Making an app discoverable: Start menu, Dock, .desktop entries, LaunchServices registration.
**Usage:** "App registration is half install, half discoverability plumbing."
**Related:** desktop entry, Start menu, LaunchServices

### LaunchServices (macOS)
**Meaning:** macOS's registry of installed apps, URL schemes, and document types queried by the OS.
**Usage:** "LaunchServices caches handler mappings; stale entries confuse users."
**Related:** file association, LSRegister, bundle

### LSRegister
**Meaning:** The tool forcibly re-registering app bundles with LaunchServices.
**Usage:** "Run LSRegister after moving the dev bundle so Finder sees updates."
**Related:** LaunchServices, registration

### Start menu entry
**Meaning:** The shortcut/documentation registration making a Windows app findable in Start.
**Usage:** "A clean Start menu entry plus uninstall link is table stakes."
**Related:** app registration, shortcut, Programs and Features

### desktop shortcut
**Meaning:** A user-visible shell link to an app or file, placed on the desktop.
**Usage:** "Offer a desktop shortcut opt-in during install, never force it."
**Related:** Start menu entry, shell link, symlink

### shell link (.lnk)
**Meaning:** Windows' binary shortcut format (IShellLink) resolving targets, arguments, and icons.
**Usage:** "Create the shell link with working directory set so relative paths resolve."
**Related:** desktop shortcut, shortcut resolution, .lnk

### symlink / alias integration
**Meaning:** Filesystem references (POSIX symlink, macOS alias) the OS follows for paths and apps.
**Usage:** "Alias integration preserves the target even after the bundle moves."
**Related:** shell link, Finder alias, bookmark

### Finder / Explorer integration
**Meaning:** Appearing naturally in the native file manager: open-with, previews, columns, context actions.
**Usage:** "Finder integration means our files show Quick Look previews."
**Related:** shell extension, Quick Look, preview handler

### Quick Look (macOS preview extension)
**Meaning:** macOS's spacebar preview system powered by app-provided preview extensions.
**Usage:** "Ship a Quick Look extension so culled documents preview in Finder."
**Related:** preview handler, Finder integration, extension

### Spotlight importer (macOS)
**Meaning:** An MDImporter plugin extracting searchable text/metadata from custom files for Spotlight.
**Usage:** "The Spotlight importer makes our binary documents findable by content."
**Related:** indexing, metadata, file association

### search indexing integration
**Meaning:** Feeding file content/metadata to OS indexers (Windows Search, Spotlight, Tracker) for fast find.
**Usage:** "Search indexing integration respects the user's excluded folders."
**Related:** Spotlight importer, Windows Search, metadata

### Windows Search protocol handler
**Meaning:** A shell extension (IProtocolHandler) letting Windows Search index custom file formats.
**Usage:** "The protocol handler indexes our project files for Start search."
**Related:** search indexing, shell extension, IFilTer

### IFilter
**Meaning:** The COM filter interface extracting text from documents for Windows Search indexing.
**Usage:** "An IFilter is still how legacy formats become searchable."
**Related:** Windows Search protocol handler, indexing

### default terminal / terminal integration
**Meaning:** Registering as a terminal emulator option in OS settings and "Open in Terminal" menus.
**Usage:** "Terminal integration adds us to the Windows Terminal defaults list."
**Related:** protocol handler, shell extension, profile

### fonts integration
**Meaning:** Installing fonts machine-wide versus per-user so other apps can use them, with OS registration.
**Usage:** "Per-user font install avoids elevation on Windows 10+."
**Related:** per-user install, font registration, HKLM

### keyboard layout / input method integration
**Meaning:** Registering an input method editor (IME) or keyboard layout with the OS text services.
**Usage:** "Input method integration must handle composition events correctly."
**Related:** IME, TSF, text services

### IME (Input Method Editor)
**Meaning:** The OS framework letting users input text beyond the physical keyboard, e.g. CJK composition.
**Usage:** "Our canvas editor needs full IME composition support."
**Related:** keyboard layout, TSF, composition

### speech / dictation integration
**Meaning:** Handing text input to OS dictation, or exposing app commands to voice-control systems.
**Usage:** "Voice Control integration names every button for speech navigation."
**Related:** accessibility API, dictation, voice control

### window snapping / tiling integration
**Meaning:** Behaving well with OS window managers: Snap Assist, Aero Snap, tiling WMs, virtual desktops.
**Usage:** "Tiling integration means honoring size hints instead of fighting the WM."
**Related:** window manager, virtual desktops, geometry hints

### virtual desktops (workspaces)
**Meaning:** OS multi-workspace systems letting apps place windows on specific desktops/spaces.
**Usage:** "Virtual desktops broke activation because we hardcoded the current space."
**Related:** window management, spaces, activation

### Spaces (macOS virtual desktops)
**Meaning:** macOS full-screen virtual desktop workspaces windows belong to.
**Usage:** "Spaces delayed window activation until the space switch finished."
**Related:** virtual desktops, NSWindow, collection behavior

### full-screen handling
**Meaning:** Joining/Leaving OS full-screen mode, including title-bar reveal and secondary displays.
**Usage:** "Full-screen handling hides chrome until the pointer hits the top edge."
**Related:** Spaces, window modes, presentation options

### multi-monitor handling
**Meaning:** Correct window placement, DPI, and full-screen behavior across heterogeneous displays.
**Usage:** "Multi-monitor handling remembered which display the window closed on."
**Related:** DPI awareness, WM_DPICHANGED, display affinity

### display affinity (Windows)
**Meaning:** Restricting a window's capture visibility per monitor for DRM/secure-content scenarios.
**Usage:** "Display affinity excluded the video window from screen recordings."
**Related:** multi-monitor, capture protection, SetWindowDisplayAffinity

### screen capture exclusion
**Meaning:** Opting windows out of screenshots/recordings to protect sensitive content.
**Usage:** "Screen capture exclusion blurs the password field in shared screenshots."
**Related:** display affinity, privacy, content protection

### wallpaper / desktop widget integration
**Meaning:** Placing live content on the desktop surface itself: widgets, live wallpapers, desk accessories.
**Usage:** "Desktop widget integration kept memory use invisible to the task manager."
**Related:** widgets, shell extension, background window

### widgets (OS widgets)
**Meaning:** Small glanceable OS-hosted surfaces (Windows Widgets, macOS Notification Center widgets) fed by apps.
**Usage:** "The widget refreshes every fifteen minutes via a background task."
**Related:** dashboard, background tasks, timeline

### ambient / always-on-top window
**Meaning:** A floating utility window staying above others, used for mini-players and palettes.
**Usage:** "Always-on-top mini-player respects full-screen apps by backing off."
**Related:** window levels, floating palette, picture-in-picture

### picture-in-picture (PiP)
**Meaning:** A compact floating video window managed by the OS (macOS PiP, Android PiP, browser PiP).
**Usage:** "Picture-in-picture kept the call visible over the document editor."
**Related:** floating window, video, OS window management

### notification permission integration
**Meaning:** Requesting, checking, and deep-linking to OS notification authorization per platform rules.
**Usage:** "Notification permission integration sends users to Settings when denied."
**Related:** UserNotifications, TCC, toast notifications

### toast notification (Windows)
**Meaning:** Windows' transient banner notifications delivered via the notification system with actions.
**Usage:** "The toast notification carries Undo so mistakes are fixable from the banner."
**Related:** notification permission, balloons, action buttons

### background task registration
**Meaning:** Declaring periodic/deferred work (Windows background tasks, BGAppRefreshTask) with the OS scheduler.
**Usage:** "Background task registration must survive battery saver restrictions."
**Related:** scheduled task, launch agent, power policies

### power throttling awareness
**Meaning:** Adapting work to OS efficiency modes (EcoQoS, App Nap, battery saver) that deprioritize background work.
**Usage:** "Power throttling awareness backsoff sync when the OS marks us eco."
**Related:** background tasks, App Nap, battery

### App Nap (macOS)
**Meaning:** macOS automatically throttling timers, threads, and timers for backgrounded invisible apps.
**Usage:** "App Nap froze our timers; we opted the encoder out explicitly."
**Related:** power throttling, NSProcessInfo, background

### focus assist / Do Not Disturb integration
**Meaning:** Respecting OS quiet modes that suppress banners, badges, and sounds.
**Usage:** "Focus mode integration silences us like every other well-behaved app."
**Related:** notifications, quiet hours, system focus

### system appearance change observation
**Meaning:** Listening for OS theme, accent color, contrast, or locale changes and repainting accordingly.
**Usage:** "System appearance change observation re-skins us without a restart."
**Related:** dark mode, WM_SETTINGCHANGE, locale change

### locale / region integration
**Meaning:** Honoring OS language, date/number formats, calendars, and first-weekday conventions.
**Usage:** "Locale integration means dates and sorting follow the user's region."
**Related:** i18n, system appearance, formatting

### accent color (system accent)
**Meaning:** The OS-chosen highlight color apps can adopt for controls and selections.
**Usage:** "Paint selections with the system accent color, not a brand hex."
**Related:** theming, system colors, dark mode

### cursor themes integration
**Meaning:** Respecting OS cursor shapes/sizes and offering custom cursors only contextually.
**Usage:** "Cursor themes integration returns to the system arrow outside handles."
**Related:** accessibility, custom cursors, pointer

### touch / pen integration
**Meaning:** Supporting multi-touch gestures, palm rejection, pressure/tilt pen input, and haptics via OS APIs.
**Usage:** "Pen integration uses pressure curves so strokes taper naturally."
**Related:** pointer input, gestures, haptics

### gesture (OS gesture)
**Meaning:** Standardized touchpad/trackpad gestures (swipe between spaces, pinch zoom, rotate) provided by the OS.
**Usage:** "Honor the OS gesture for back navigation instead of inventing one."
**Related:** touch integration, trackpad, magnify event

### haptics integration
**Meaning:** Triggering system haptic patterns (trackpad taps, phone buzz) for confirmations.
**Usage:** "Haptics integration confirms snaps of the slider with a light tap."
**Related:** touch, feedback, force touch

### media transport controls (SMTC)
**Meaning:** Windows' System Media Transport Controls surfacing playback state and buttons system-wide.
**Usage:** "SMTC shows our play/pause in the volume flyout."
**Related:** media keys, now playing, background audio

### media keys handling
**Meaning:** Responding to hardware play/pause/next keys routed by the OS to the active media session.
**Usage:** "Media keys handling picks the audible session, nobody else's."
**Related:** SMTC, now playing integration, media transport controls

### now playing integration (macOS/Linux)
**Meaning:** Publishing playback metadata to the OS media overlay (macOS widgets, GNOME MPRIS).
**Usage:** "Now playing integration exposes title and artwork to the lock screen."
**Related:** MPRIS, media keys, SMTC

### MPRIS (Linux media player interface)
**Meaning:** The D-Bus spec Linux players implement for desktop media controls.
**Usage:** "Implement MPRIS or GNOME shows no controls for our player."
**Related:** now playing integration, D-Bus, media keys

### volume / audio session integration
**Meaning:** Participating in OS audio mixing: per-app volume, ducking, communications mode.
**Usage:** "Audio session integration ducks our alerts during calls."
**Related:** media keys, WASAPI, CoreAudio

### microphone / camera indicator respect
**Meaning:** Honoring OS privacy indicators and revocation when capturing audio/video devices.
**Usage:** "Camera indicator respect stops capture instantly on revocation."
**Related:** TCC, permissions, device access

### device enumeration integration
**Meaning:** Using OS device APIs (camera, mic, MIDI, HID) with hot-plug events and friendly names.
**Usage:** "Device enumeration integration survives unplug mid-recording."
**Related:** hot plug, device notifications, permissions

### Bluetooth / USB device integration
**Meaning:** Declaring device-class interests so the OS routes matching hardware to the app.
**Usage:** "USB device integration claims only our controller's VID/PID."
**Related:** device enumeration, driver, permissions

### printing integration
**Meaning:** Using the OS print pipeline (Page Setup, spooler, PDF workflow) rather than drawing pages directly.
**Usage:** "Printing integration via the OS spooler supports every office printer."
**Related:** GDI printing, CUPS, PDF workflow

### CUPS (Linux/macOS printing)
**Meaning:** The Common Unix Printing System spooler behind macOS and Linux print dialogs.
**Usage:** "CUPS queues the job; the app only renders PDF pages."
**Related:** printing integration, spooler, IPP

### scanner integration (TWAIN/SANE/WIA)
**Meaning:** Acquiring images through OS scanner frameworks and device drivers.
**Usage:** "Scanner integration tries WIA first, then falls back to TWAIN."
**Related:** TWAIN, SANE, device access

### color management integration
**Meaning:** Honoring ICC profiles and OS color spaces so colors match across apps and displays.
**Usage:** "Color management integration tagged the canvas with the display profile."
**Related:** ICC profile, wide gamut, rendering intent

### ICC profile
**Meaning:** A color profile describing a device's color behavior for correct transforms.
**Usage:** "Embed the ICC profile so the print shop sees the intended colors."
**Related:** color management, display profile

### HDR integration
**Meaning:** Detecting HDR displays/content and signaling bit depth for tone-mapped presentation.
**Usage:** "HDR integration lifts highlights only on capable displays."
**Related:** color management, tone mapping, display modes

### font fallback integration
**Meaning:** Letting the OS text stack substitute missing glyphs via system fallback fonts.
**Usage:** "Font fallback integration showed emoji instead of tofu boxes."
**Related:** text shaping, system fonts, HarfBuzz

### text services integration
**Meaning:** Participating in OS text input frameworks (TSF, NSTextInputClient, IBus) for IME and dictation.
**Usage:** "Text services integration made dead keys work in the editor."
**Related:** IME, input method, composition

### spelling / grammar integration
**Meaning:** Using OS spellcheckers and suggestion surfaces rather than shipping a dictionary alone.
**Usage:** "Spelling integration underlines in the user's language automatically."
**Related:** NSSpellChecker, Windows spellcheck, proofing

### autofill integration
**Meaning:** Cooperating with OS/browser autofill for addresses and credentials via metadata hints.
**Usage:** "Autofill integration labels fields so the OS fills them correctly."
**Related:** credentials, forms, accessibility

### passkey / WebAuthn integration (desktop)
**Meaning:** Platform authenticator flows letting desktop apps sign in with passkeys.
**Usage:** "Passkey integration delegates ceremony to the OS authenticator UI."
**Related:** credentials, FIDO2, CTAP

### credential manager integration
**Meaning:** Storing/retrieving secrets via OS vaults (Credential Manager, Keychain, Secret Service).
**Usage:** "Credential manager integration keeps tokens out of plaintext files."
**Related:** DPAPI, Keychain, Secret Service

### single sign-on integration (OS SSO)
**Meaning:** Using OS enterprise SSO brokers (Windows Hello for Business, Kerberos, config profiles) for auth.
**Usage:** "SSO integration inherits the domain login with zero password prompts."
**Related:** Kerberos, enterprise auth, token broker

### enterprise roaming integration
**Meaning:** Syncing settings/preferences across managed devices via OS roaming (enterprise state roaming, iCloud KVS).
**Usage:** "Enterprise roaming integration keeps settings under the size quota."
**Related:** RoamingAppData, preferences sync, managed apps

### managed app policies (MDM)
**Meaning:** Mobile/desktop management policies (Intune, Jamf, Workspace ONE) constraining app behavior.
**Usage:** "MDM policies can pin the update URL to the company mirror."
**Related:** enterprise update control, configuration profiles

### configuration profile (macOS managed prefs)
**Meaning:** Administrator-delivered preference payloads that managed apps must honor.
**Usage:** "The configuration profile set our proxy before first launch."
**Related:** managed app policies, defaults domain, MDM

### accessibility shortcut integration
**Meaning:** Respecting OS toggles (sticky keys, zoom, reduce motion) without app-specific overrides.
**Usage:** "Reduce-motion settings disable our parallax animations automatically."
**Related:** accessibility API, reduce motion, system toggles

### reduce motion (OS setting)
**Meaning:** A user preference minimizing animation, honored by well-behaved apps.
**Usage:** "Reduce motion swaps slide transitions for simple fades."
**Related:** accessibility, animations, preferences

### magnifier / screen zoom integration
**Meaning:** Behaving under OS magnification so localized regions stay sharp and navigable.
**Usage:** "Magnifier integration keeps text crisp at 400 percent zoom."
**Related:** accessibility, DPI, scaling

### narrator / VoiceOver testing integration
**Meaning:** Validating the app end-to-end with platform screen readers as a release gate.
**Usage:** "Narrator testing caught unlabeled icon buttons before release."
**Related:** screen reader support, accessibility API, QA

### switch control / alternative input integration
**Meaning:** Supporting switch devices and scanning interfaces exposed through OS accessibility.
**Usage:** "Switch control integration grouped actions into scannable sets."
**Related:** accessibility API, input methods, scanning

### eye-tracking / gaze integration
**Meaning:** Using OS gaze APIs for dwell activation and hands-free navigation where available.
**Usage:** "Gaze integration pairs dwell timing with the accessibility settings."
**Related:** accessibility, alternative input, dwell

### remote desktop integration
**Meaning:** Behaving correctly under RDP/VNC: clipboard redirection, drive mapping, session reconnect.
**Usage:** "Remote desktop integration handled clipboard redirection across tunnels."
**Related:** RDP, virtual channels, session

### virtual channel (RDP)
**Meaning:** A plugin data path inside Remote Desktop Protocol sessions for clipboard/devices.
**Usage:** "The virtual channel carries our clipboard formats over RDP."
**Related:** remote desktop integration, clipboard

### session lock / unlock handling
**Meaning:** Reacting to OS session lock, fast user switching, and unlock events gracefully.
**Usage:** "Session lock handling paused capture and wiped sensitive panes."
**Related:** powerMonitor, screen lock, privacy

### fast user switching awareness
**Meaning:** Coping with multiple concurrent user sessions sharing one machine.
**Usage:** "Fast user switching sharing broke our single-instance file lock."
**Related:** multi-session, locks, per-user data

### multi-user machine handling
**Meaning:** Per-user isolation of config, caches, ports, and temp files on shared machines.
**Usage:** "Multi-user handling namespaces IPC endpoints per user."
**Related:** per-user install, temp files, IPC names

### temp file conventions
**Meaning:** Using OS temp directories with unique names, correct cleanup, and no predictable paths.
**Usage:** "Temp file conventions saved us from the symlink attack in /tmp."
**Related:** secure temp, cleanup, predictable filenames

### secure temp directory
**Meaning:** A private per-user temp location (0700) safe for sensitive scratch files.
**Usage:** "Write secrets only in the secure temp directory, deleted on exit."
**Related:** temp file conventions, permissions, privacy

### XDG directories (Linux)
**Meaning:** Freedesktop basedirs for config, data, cache, and state separating user files by lifetime.
**Usage:** "XDG directories put config in ~/.config and cache in ~/.cache."
**Related:** AppData, desktop entry, freedesktop

### freedesktop standards
**Meaning:** The shared Linux desktop specs (.desktop, MIME, icons, autostart, notifications) apps follow.
**Usage:** "Freedesktop standards compliance is our Linux integration checklist."
**Related:** XDG directories, desktop entry, DBus services

### D-Bus service activation
**Meaning:** Linux services started on demand when another app calls their D-Bus name.
**Usage:** "D-Bus service activation starts our helper only when needed."
**Related:** freedesktop, IPC, systemd user services

### systemd user service
**Meaning:** A per-user Linux service unit managing autostart and lifecycle under the user manager.
**Usage:** "The systemd user service restarts the sync helper on failure."
**Related:** D-Bus service activation, autostart, user manager

### notification server (Linux)
**Meaning:** The freedesktop Notifications spec daemon (org.freedesktop.Notifications) rendering app notifications.
**Usage:** "The notification server ignored our action buttons: fallback to plain text."
**Related:** toast notification, freedesktop standards

### icon theme integration
**Meaning:** Following the user's icon theme and naming spec so apps blend into the desktop.
**Usage:** "Icon theme integration means symbolic icons in the panel."
**Related:** freedesktop, symbolic icons, theming

### cursor theme integration
**Meaning:** Following desktop cursor themes and sizes across toolkits.
**Usage:** "Cursor theme integration scaled pointers on the hidpi display."
**Related:** cursor themes, Linux desktop, accessibility

### portal integration (Flatpak portals)
**Meaning:** Using host portals for files, notifications, camera, and settings instead of direct host access.
**Usage:** "Portal integration is the only file access a Flatpak sandbox needs."
**Related:** Flatpak, permission, host services

### permission prompts (desktop)
**Meaning:** OS-mediated consent dialogs for camera, mic, location, notifications, and files.
**Usage:** "Permission prompts must explain why before the OS dialog appears."
**Related:** TCC, capability prompts, privacy

### capability prompt (Windows packaged apps)
**Meaning:** Consent UI for packaged-app capabilities such as webcam or microphone access.
**Usage:** "The capability prompt appears on first use, not at install."
**Related:** AppContainer, capabilities, privacy

### location services integration
**Meaning:** Requesting coarse/fine location through OS services with accuracy and privacy controls.
**Usage:** "Location integration asks for approximate position by default."
**Related:** permission prompts, privacy, geolocation

### sensors integration (desktop)
**Meaning:** Ambient light, orientation, and motion sensors exposed by tablets/convertibles via OS APIs.
**Usage:** "Sensors integration auto-rotates the canvas on convertible laptops."
**Related:** device sensors, orientation, tablets

### battery status integration
**Meaning:** Reading OS battery level/source to throttle work and warn before shutdown.
**Usage:** "Battery status integration defers the big sync until charging."
**Related:** powerMonitor, power throttling, background tasks

### network status integration
**Meaning:** Reacting to online/offline, metered, and captive-portal states from OS network APIs.
**Usage:** "Network status integration pauses downloads on metered links."
**Related:** connectivity changes, metered connection, offline

### connectivity change notification
**Meaning:** OS events announcing network transitions clients must adapt transfers to.
**Usage:** "Connectivity change notification resumed the queue on the new route."
**Related:** network status, offline handling, retry

### captive portal awareness
**Meaning:** Detecting hotel/airport sign-in interstitials intercepting connections.
**Usage:** "Captive portal awareness explains why updates stall at airports."
**Related:** network status, connectivity, TLS errors

### metered connection handling
**Meaning:** Respecting OS data-cost flags by deferring large/background transfers.
**Usage:** "Metered connection handling postpones the model download."
**Related:** background download, network status

### offline handling (desktop)
**Meaning:** Graceful degradation, queuing, and conflict resolution when disconnected.
**Usage:** "Offline handling queues edits and syncs on reconnect."
**Related:** sync conflicts, connectivity, queueing

### sync conflict handling
**Meaning:** Resolving divergent local/remote copies with user-visible, reversible choices.
**Usage:** "Sync conflict handling never silently overwrites the newer edit."
**Related:** offline handling, versioning, merging

### file sync integration
**Meaning:** Cooperating with OS/cloud sync folders: placeholders, selective sync, conflict copies.
**Usage:** "File sync integration marks online-only files instead of downloading folders."
**Related:** cloud files, placeholder files, sync providers

### Cloud Files API (Windows CFAPI)
**Meaning:** Windows' placeholder-file API letting apps present cloud content in Explorer without local copies.
**Usage:** "Cloud Files API hydrates placeholders on open and dehydrates on eviction."
**Related:** file sync integration, placeholder, Explorer

### placeholder file
**Meaning:** A synced file's lightweight local stub that materializes content on demand.
**Usage:** "A placeholder file shows size zero until the user pins it offline."
**Related:** Cloud Files API, selective sync, hydration

### file lock integration
**Meaning:** Cooperating with OS/cloud locking signals (open-file locks, .~lock, sync locks).
**Usage:** "File lock integration warns when the synced copy is open elsewhere."
**Related:** sync conflicts, locking, placeholders

### open-with menu integration
**Meaning:** Appearing in "Open with" lists with a correct icon and capability declaration.
**Usage:** "Open-with menu integration needs the file types declared at install."
**Related:** file association, default app, handler

### recent apps / launcher recents
**Meaning:** OS launcher history (GNOME, Windows Start recommended) surfacing recently used apps/files.
**Usage:** "Launcher recents surface our project without a pinned shortcut."
**Related:** recent documents, jump list, app registration

### search provider integration
**Meaning:** Becoming a launcher/Start search provider returning in-app results.
**Usage:** "Search provider integration indexes notes right in Start."
**Related:** search indexing, launcher extensions, Spotlight

### launcher extension (desktop search)
**Meaning:** Pluggable search actions (GNOME Shell providers, Windows-per-app search) inside the OS launcher.
**Usage:** "The launcher extension returns documents before the app even launches."
**Related:** search provider integration, Spotlight, Start

### Spotlight extension / Core Spotlight integration
**Meaning:** Indexing app content into macOS Spotlight with custom attributes and result types.
**Usage:** "Core Spotlight integration makes in-app items system-searchable."
**Related:** search indexing, Spotlight importer, CSSearchableItem

### CSSearchableItem
**Meaning:** AppKit/CoreSpotlight's indexable unit with attributes, thumbnail, and deep-link identifier.
**Usage:** "Each CSSearchableItem carries the identifier that reopens its document."
**Related:** Core Spotlight, indexing, deep link

### notification actions (rich notifications)
**Meaning:** Inline buttons in system notifications (Reply, Snooze, Archive) executing without opening the app.
**Usage:** "Notification actions let users snooze reminders from the banner."
**Related:** toast notification, UNNotificationCategory, activation

### UNNotificationCategory
**Meaning:** macOS/iOS notification action grouping defining buttons and text-input replies.
**Usage:** "Define a UNNotificationCategory per action set the server can trigger."
**Related:** notification actions, UserNotifications framework

### activation (app activation)
**Meaning:** The OS bringing an app forward: reopening, focusing window, delivering launch arguments.
**Usage:** "Activation with file arguments opens documents in the running instance."
**Related:** single-instance, second-instance, deep link

### launch arguments (activation args)
**Meaning:** Command-line/activation payload distinguishing open-file, protocol, and startup launches.
**Usage:** "Parse launch arguments before showing any window."
**Related:** activation, argv, single-instance lock

### argv handling (desktop)
**Meaning:** Parsing process command-line arguments for files, URLs, flags, and second-instance forwarding.
**Usage:** "argv handling stops flags being mistaken for filenames."
**Related:** second-instance event, activation, deep link

### window activation / focus policies
**Meaning:** OS rules governing which window may steal focus and how apps request attention.
**Usage:** "Window activation policies flash the taskbar instead of stealing focus."
**Related:** attention APIs, focus, activation

### attention APIs (request attention)
**Meaning:** OS mechanisms (bounce Dock icon, flash taskbar, urgent flag) asking for user attention politely.
**Usage:** "Attention APIs bounce the Dock icon until the download finishes."
**Related:** window activation, Dock tile, badge

### Dock bounce / taskbar flash
**Meaning:** The visible attention signals each OS provides instead of forcible focus theft.
**Usage:** "Dock bounce is charming once and annoying forever."
**Related:** attention APIs, NSApp, taskbar

### taskbar progress integration
**Meaning:** Showing progress and state on the taskbar button so long work is visible without focusing the window.
**Usage:** "Taskbar progress integration mirrors the export percentage on the icon."
**Related:** jump list, badge, thumbnail toolbar
