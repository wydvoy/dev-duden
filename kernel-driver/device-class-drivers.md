# Graphics, Audio, Input and Network Drivers

Windows frameworks and terms for drivers of specific device types.

### WDDM (Windows Display Driver Model)
**Meaning:** The driver architecture for graphics cards on Windows. A vendor supplies a user-mode driver that prepares commands and a kernel-mode miniport driver, while Windows schedules the GPU and manages video memory. Its version decides which graphics features are available.
**Usage:** "The feature needs a newer WDDM version, so older drivers have to take the fallback path."
**Related:** GPU crash, port / miniport driver model, user-mode display driver, IddCx
**Plain:** The set of rules by which graphics card drivers work with Windows.
**Simple:** Traffic rules shared by all car makers, so any car can use the same roads.

### user-mode display driver (UMD, KMD split)
**Meaning:** The part of a graphics driver that loads as a DLL into each application and turns API calls into GPU commands, while the kernel-mode driver (KMD) submits work and manages the hardware. A UMD crash usually takes down only one application.
**Usage:** "The stack ends in the vendor's UMD, so it's the game process that crashed, not the kernel."
**Related:** WDDM, GPU crash, UMDF
**Plain:** The half of a graphics driver that runs inside each program. If it fails, usually only that program closes.
**Simple:** A waiter at your table: if they drop a tray, the kitchen keeps cooking.

### IddCx (indirect display driver, IDD, virtual display driver)
**Meaning:** The Windows class extension for user-mode drivers whose monitors are not attached to a graphics card output, such as USB, wireless or virtual displays. Windows renders the desktop and the driver receives finished frames to send or store.
**Usage:** "For the headless streaming box we install an indirect display driver, so the GPU has a monitor to render to."
**Related:** WDDM, UMDF, class driver
**Plain:** A way to give Windows extra screens that are not plugged into the graphics card, even screens that do not really exist.
**Simple:** Handing finished paintings to a courier, who decides which wall they end up on.

### PortCls and WaveRT (Port Class audio driver)
**Meaning:** The classic Windows audio driver model. The system's PortCls library supplies the common logic and the vendor writes a miniport. With WaveRT the audio engine shares a buffer directly with the hardware, which allows low latency.
**Usage:** "Our PortCls miniport reports the wrong position in the WaveRT buffer, so playback crackles."
**Related:** APO, port / miniport driver model, ALSA, DMA Buffer
**Plain:** The usual building blocks for sound card drivers on Windows, including a shared buffer that keeps delays short.
**Simple:** A shared conveyor belt: one person loads sound on it while the speaker takes it off the other end.

### APO (Audio Processing Object, audio effects driver)
**Meaning:** A user-mode component that Windows loads into its audio engine to apply effects such as equalizers, noise reduction or volume limiting to a device's sound. Faulty vendor APOs are a common cause of distorted sound or audio service crashes.
**Usage:** "Turn off audio enhancements first, that bypasses the vendor's APO."
**Related:** PortCls and WaveRT, UMDF, driver package isolation
**Plain:** A small sound effect add-on from the device maker that Windows runs on everything you hear.
**Simple:** A pair of tinted glasses that changes how everything looks, without changing the world.

### WinUSB (Zadig)
**Meaning:** A Microsoft generic USB driver that lets a user-mode program talk to a device's endpoints without a custom kernel driver. Devices can request it through descriptors, and developers often assign it by hand with the tool Zadig so that libusb can open the device.
**Usage:** "Skip the kernel driver, bind the board to WinUSB and do the transfers from the app."
**Related:** USB endpoint, user-space driver, URB, INF
**Plain:** A ready-made Windows driver that lets an ordinary program talk to a USB device directly.
**Simple:** A universal remote: no special one from the maker is needed.

### HID report descriptor (HID usage page)
**Meaning:** A compact byte description in which a keyboard, mouse, gamepad or similar device tells the host what its reports contain: which bits are buttons, axes or keys, and their ranges. The system reads it, so standard input devices need no custom driver.
**Usage:** "The report descriptor says the trigger is 8 bits, but the firmware sends 10, so every axis after it is wrong."
**Related:** USB descriptor, HID minidriver, input subsystem, USB endpoint
**Plain:** A short self-description that tells the computer which data bits mean which button or stick.
**Simple:** The legend on a map: without it the symbols are just marks.

### VHF (Virtual HID Framework)
**Meaning:** A Windows framework that lets a driver create a virtual keyboard, mouse, gamepad or other input device and feed it reports. Windows treats it like real hardware, which is useful for converting inputs that do not arrive as HID.
**Usage:** "The sensor speaks I2C only, so our driver publishes a virtual HID device through VHF."
**Related:** HID report descriptor, HID minidriver, KMDF
**Plain:** A toolkit for drivers to create pretend input devices that Windows treats as real ones.
**Simple:** A ventriloquist's puppet: the audience hears the puppet talk, but someone else supplies the words.

### DDU (Display Driver Uninstaller, clean driver install)
**Meaning:** A third-party Windows tool that removes graphics driver files, registry entries and driver store packages that a normal uninstall leaves behind. It is usually run in safe mode when a driver update fails or after changing the GPU vendor.
**Usage:** "If the crash survives a DDU run and a clean install, it's probably not a leftover driver file."
**Related:** DriverStore, WDDM, pnputil / devcon, GPU crash
**Plain:** A cleaning program that removes every trace of an old graphics driver before a new one is installed.
**Simple:** Scraping off all the old wallpaper before putting up the new one.

### RSS (Receive Side Scaling)
**Meaning:** A network card feature that hashes each packet's addresses and ports to spread incoming traffic over several receive queues and CPU cores. Packets of one connection stay on one core in order, so a single heavy connection does not benefit.
**Usage:** "All interrupts land on core 0 because RSS is disabled in the virtual NIC."
**Related:** interrupt affinity, NAPI, MSI-X
**Plain:** The network card shares incoming data among several processor cores instead of overloading one.
**Simple:** Opening more checkout lanes and sending each family to one lane together.
