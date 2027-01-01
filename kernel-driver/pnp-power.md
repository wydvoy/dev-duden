### Plug and Play
**Meaning:** The Windows subsystem that detects, configures, and manages hardware devices at runtime.
**Usage:** The PnP manager enumerates devices during boot and assigns system resources.
**Related:** Device Enumeration, Resource Assignment, PnP Manager
**Plain:** Plug and Play is the part of Windows that notices hardware devices, sets them up and manages them while the computer runs, including handing out the resources each device needs.
**Simple:** You plug a new mouse into a laptop, and a moment later it just works without you setting anything up.

### Power State D0
**Meaning:** The fully on state; device is fully operational and consuming full power.
**Usage:** The device returns to D0 when the system exits sleep.
**Related:** D3, Device Power State, Full On
**Plain:** D0 is a device's fully on power state: the device works normally and uses full power.
**Simple:** A desk lamp switched on at full brightness, ready to light the page.

### Power State D1
**Meaning:** A low-power device state; device retains some context but consumes less power than D0.
**Usage:** D1 is rarely used; most devices transition directly between D0 and D3.
**Related:** D0, D3, Low-Power State
**Plain:** D1 is a low-power state for a device. It uses less power than full-on D0 but keeps some of its current settings and work.
**Simple:** A laptop screen dims while you pause, but your open document is still there when you touch the keyboard.

### Power State D2
**Meaning:** A low-power device state; similar to D1 but with slightly higher power savings.
**Usage:** D2 is also rarely used in modern hardware.
**Related:** D1, D3, Low-Power State
**Plain:** D2 is a low-power state for a device, like D1 but saving a bit more power.
**Simple:** A TV goes from dimmed to a darker standby light, using a little less power while still on standby.

### Power State D3
**Meaning:** The device off state; in D3hot the device can still respond on the bus, in D3cold it has no power, and context is lost in both.
**Usage:** The device can wake from D3 using a wake signal.
**Related:** D0, D1, Power Off
**Plain:** D3 is a device's off state: in D3hot it can still answer basic signals, while in D3cold it has no power. Either way, its current settings and work are lost.
**Simple:** A speaker turned off forgets its volume and playlist; whether it's still plugged in or unplugged, you must set it up again.

### Power State S0
**Meaning:** The working state in the ACPI power model; devices can still be in low-power D-states while the system is in S0.
**Usage:** S0 is the global working power state; no power saving.
**Related:** D0, Working State, No Power Saving
**Plain:** S0 is the computer's working state in the standard power model. The system runs, though individual devices may still sit in their own low-power states.
**Simple:** A busy office is open for work, even while the unused printer in the corner sits in sleep mode.

### Power State S1
**Meaning:** The lightest ACPI sleep state: the processor stops executing instructions, but the CPU and memory keep power, so its context is preserved and waking is fast. It saves little and is rare today.
**Usage:** System S1 is rarely used; most systems use S3 or S4.
**Related:** S0, Sleep State, Power Down
**Plain:** S1 is the lightest sleep of a computer: the processor pauses, but it and the memory stay powered, so everything continues at once after waking.
**Simple:** You nap at your desk with everything still laid out, and carry on in the middle of the sentence.

### Power State S2
**Meaning:** An ACPI sleep state deeper than S1: the processor loses power, so its registers and cache contents are lost, while memory stays refreshed. Hardware hardly ever implements it.
**Usage:** S2 is rarely implemented in modern systems.
**Related:** S1, Sleep State, Power Down
**Plain:** S2 is a sleep state in which the processor is switched off, unlike in S1, while the memory keeps its contents. Almost no computer uses it.
**Simple:** A slightly deeper nap than resting at your desk, but your notes still stay laid out where you left them.

### Power State S3
**Meaning:** Suspend to RAM; system state is saved in RAM and powered at minimal level.
**Usage:** The most common sleep state; waking takes 1-3 seconds.
**Related:** S0, Suspend RAM, 1-3 Seconds Wake
**Plain:** S3, suspend to memory, is sleep where the computer keeps its current state in main memory and powers almost everything else down.
**Simple:** You close your laptop lid; open it later and your open tabs and document are right where you left them.

### Power State S4
**Meaning:** Hibernate; system state is saved to disk and system is powered off.
**Usage:** Waking from S4 takes longer; used for extended absences.
**Related:** S0, Disk Hibernate, Extended Absence
**Plain:** S4 is hibernate: the computer saves its current state to disk and then powers off fully.
**Simple:** Before a long trip, you photograph your desk layout, pack everything away, then set it back up from the photo when you return.

### Power State S5
**Meaning:** Soft off; system is completely powered down; only a small amount of current is drawn.
**Usage:** S5 is the global soft-off state; power button initiates S0 resume.
**Related:** S0, Soft Off, Power Button
**Plain:** S5 is soft off: the computer is fully shut down, drawing only a tiny amount of power, for example so the power button can turn it back on.
**Simple:** A TV that's switched off but plugged in still notices when you press the power button.

### Power IRP
**Meaning:** An I/O Request Packet with major function IRP_MJ_POWER; used for power state transitions.
**Usage:** The driver must handle Power IRPs in its dispatch routine to support power management.
**Related:** IRP_MJ_POWER, Dispatch Routine, Power Management
**Plain:** A power IRP is a request message Windows sends to a driver to handle power changes, marked with the power category code IRP_MJ_POWER.
**Simple:** The building manager slips a note under each office door: "Lights going off soon, prepare."

### Device Wake
**Meaning:** The ability of a device to signal the system to wake from a low-power state; enabled via power IRPs.
**Usage:** The network card can wake the system from S3 on packet receipt.
**Related:** Power IRP, Wake Signal, S3
**Plain:** Device wake is a device's ability to signal the computer to wake from a low-power state. A driver turns this on through power requests.
**Simple:** A sleeping house wakes when the doorbell rings, because the doorbell was set to switch the lights on.

### Surprise Removal
**Meaning:** The removal of a device without prior notification; the driver must handle this gracefully.
**Usage:** The PnP manager can surprise-remove a device if the hardware is unexpectedly gone.
**Related:** PnP, Device Removal, Unexpected Gone
**Plain:** Surprise removal is when a device disappears without warning, such as being yanked out. The driver must cope safely even though it wasn't told in advance.
**Simple:** Someone pulls the USB stick out mid-copy; the computer must handle it without freezing or crashing.

### Idle Detection
**Meaning:** The process of determining that a device is idle; used to transition to a lower power state.
**Usage:** PoRegisterDeviceForIdleDetection or the idle settings in WDF move an idle device to D3 while the system stays in S0.
**Related:** Power State, Device Idle, System Query
**Plain:** Idle detection notices when a device hasn't been used for a while, so the system can move it to a lower power state.
**Simple:** A hallway light switches itself off after nobody walks by for a while.

### Power Context
**Meaning:** The device-specific power state context that must be saved and restored during power transitions.
**Usage:** The driver saves the power context in the device extension during power waits.
**Related:** Device Extension, Power Wait, Context Save
**Plain:** Power context is the device-specific settings and state that must be saved before a power change and restored afterward.
**Simple:** Before unplugging a game console to move it, you save your game so you can continue exactly there later.

### System Wake
**Meaning:** The ability of the system to wake from a low-power state; enabled via the power policy.
**Usage:** The RTC alarm can wake the system from S4/S5 to a specific time.
**Related:** Power Policy, RTC Alarm, Wake Time
**Plain:** System wake is the computer's ability to come back from a low-power state. The power policy decides when it is allowed.
**Simple:** An alarm clock is set to switch the coffee maker on at seven, because the household rules allow it.

### Wake Signal
**Meaning:** A device-generated signal that requests the system to wake from a low-power state.
**Usage:** The modem uses a ring signal as a wake signal to power on the system.
**Related:** Device Wake, Power IRP, Ring Signal
**Plain:** A wake signal is a signal a device sends to ask the computer to wake from a low-power state.
**Simple:** A sleeping guard's pager beeps when someone presses the gate buzzer, so the guard gets up.

### Power Policy
**Meaning:** The system-wide power management policy that determines which devices can wake and when.
**Usage:** The power policy is configured in the OS power settings and registry.
**Related:** OS Settings, Registry, Device Wake Capability
**Plain:** Power policy is the system-wide set of power rules deciding which devices may wake the computer and when.
**Simple:** Household rules say only the doorbell, not the fridge, may wake the parents at night.

### Power Transition
**Meaning:** The steps to change a device's power state: save context, change the state, and restore context when power returns.
**Usage:** The driver must not complete IRP_MN_SET_POWER for D0 until the device is ready.
**Related:** IRP_MN_SET_POWER, Power Wait, Complete Transition
**Plain:** A power transition is the sequence for changing a device's power state: save its settings, change the state, then restore the settings once power returns.
**Simple:** Before a power cut, you note the oven's settings; when power returns, you set them again before cooking.

### IRP_MJ_POWER
**Meaning:** The major IRP function code for power management requests; dispatched to the driver's power routine.
**Usage:** DriverEntry sets MajorFunction[IRP_MJ_POWER] to the driver's power dispatch routine.
**Related:** Power Management, Dispatch Table, AddDevice
**Plain:** IRP_MJ_POWER is the code marking a request as a power management request in Windows. Requests with it go to the driver's power-handling routine.
**Simple:** Mail stamped "POWER" goes straight to the building's electrician instead of the front desk.

### IRP_MN_SET_POWER
**Meaning:** The minor function code for setting a device's power state; the most common power IRP minor code.
**Usage:** The driver sets the device power state and saves the context.
**Related:** Power State, Context Save, Set Power
**Plain:** IRP_MN_SET_POWER is the most common power request code. It tells a driver to change its device's power state.
**Simple:** The building manager's note says "Turn your lights off now," and you do it.

### IRP_MN_QUERY_POWER
**Meaning:** The minor function code that asks whether a device can change to a given system or device power state.
**Usage:** The driver fails it if it cannot change state now, for example during a transfer that cannot be stopped.
**Related:** Power State, Default State, Query Power
**Plain:** IRP_MN_QUERY_POWER asks a driver whether its device could change to a given power state. The driver may refuse, for example during a transfer that can't stop.
**Simple:** The manager asks, "Can we cut the power now?" and you say "Not yet, I'm mid-print."

### IRP_MN_WAIT_WAKE
**Meaning:** The minor function code that arms a device to wake the system or itself; the IRP stays pending until the wake signal arrives.
**Usage:** The power policy owner sends IRP_MN_WAIT_WAKE before the device enters D3.
**Related:** Power State, Transition, Complete Immediately
**Plain:** IRP_MN_WAIT_WAKE prepares a device so it can wake the computer or itself. The request stays open until the wake signal arrives.
**Simple:** You leave a note with the night guard: "Wake me when the delivery truck arrives," and the note stays until it does.

### IRP_MN_POWER_SEQUENCE
**Meaning:** The minor function code that returns counters of how often a device entered D1, D2 and D3, so a driver can tell whether it lost context.
**Usage:** A driver that gets unchanged counters can skip restoring the device's registers.
**Related:** Power Sequence, Grouped Devices, Coordinated Transition
**Plain:** IRP_MN_POWER_SEQUENCE returns counts of how often a device entered the D1, D2 and D3 low-power states, so a driver can tell whether the device lost its settings.
**Simple:** You check a door's open counter; if it hasn't changed since you left, nobody touched your room and you needn't recheck anything.

### Global Power State
**Meaning:** The system's current power state (S0-S5); determined by the power button and sleep settings.
**Usage:** The global power state affects all devices in the system.
**Related:** S0-S5, Power Button, Sleep Settings
**Plain:** The global power state is the whole computer's current power state, from S0 (working) to S5 (off), set by things like the power button and sleep settings.
**Simple:** Whether the whole house is awake, napping or shut down for the night affects every room.

### Device Power State
**Meaning:** The individual device's power state; independent of the global system power state.
**Usage:** A device can be D3 while the system is in S0.
**Related:** Global Power State, S0-S5, Independent State
**Plain:** A device power state is the power state of one device on its own. It can differ from the whole computer's state, such as a device off while the computer runs.
**Simple:** The office printer sleeps in the corner while everyone else in the office keeps working.

### System Power State
**Meaning:** The overall power state of the computer; affects all devices globally.
**Usage:** The system power state is managed by the kernel power manager.
**Related:** Global Power State, All Devices, Kernel Manager
**Plain:** The system power state is the overall power state of the whole computer, and it affects all devices.
**Simple:** When the whole house goes to sleep for the night, every room's lights and gadgets follow.

### Power Management Callback
**Meaning:** A callback routine that the driver registers to be notified of power state changes.
**Usage:** The driver registers a callback using PoRegisterPowerSettingCallback.
**Related:** PoRegisterPowerSetting, Notification, Power Change
**Plain:** A power management callback is a routine a driver registers so the system calls it to report power state changes.
**Simple:** You sign up for a text alert, and the power company messages you whenever the electricity status changes.

### Power Setting
**Meaning:** A GUID that identifies a specific power management feature or capability.
**Usage:** Power settings are exposed via the registry and WMI.
**Related:** GUID, Registry, WMI
**Plain:** A power setting is a unique ID (a GUID) that names one specific power management feature or capability.
**Simple:** Each switch on a control panel has its own serial label, so you always know exactly which feature it controls.

### Power Management Event
**Meaning:** An event generated by the power manager; drivers can register to receive notifications.
**Usage:** Drivers receive them as power IRPs or through power setting callbacks.
**Related:** IRP_MJ_POWER, Registered Drivers, Notification
**Plain:** A power management event is a notice from the power manager about a power change. Drivers learn of it through power requests or registered callbacks.
**Simple:** The building announces over speakers that it's switching to backup power, and offices that signed up get the message.

### ACPI tables (DSDT, SSDT, AML)
**Meaning:** Firmware-provided tables describing hardware to the OS; the DSDT and SSDTs contain AML bytecode that the OS interprets to enumerate devices and run methods for power, thermal and configuration control.
**Usage:** "The touchpad isn't enumerated because the DSDT declares it under the wrong I2C controller."
**Related:** ACPI (Advanced Configuration and Power Interface), UEFI (Unified Extensible Firmware Interface), Device Enumeration
**Plain:** Descriptions built into the computer's firmware that tell the operating system which devices exist and how to power them up and down.
**Simple:** The house's wiring plan left by the builder, read by each new owner.

### CPU P-states / C-states
**Meaning:** Processor power states: P-states are active performance levels of frequency and voltage, while C-states are idle states, deeper ones saving more power but taking longer to wake.
**Usage:** "The latency spikes came from deep C-states; cap them at C1 on the trading boxes."
**Related:** Power Policy, Idle Detection, turbo boost
**Plain:** Settings for how fast a processor runs while working, and how deeply it sleeps when idle. Deeper sleep saves more power but takes longer to wake.
**Simple:** A car's gears for speed, and engine stop-start when waiting at lights.

### Modern Standby (S0ix, connected standby)
**Meaning:** A low-power idle model where the system stays in S0 with the SoC in deep idle states (S0ix) instead of entering S3 sleep, allowing background network activity and instant resume; drivers must support runtime idle well.
**Usage:** "Battery drains overnight in Modern Standby because our driver keeps the device out of D3."
**Related:** Power State S3, D3 Device Power State, Idle Detection
**Plain:** A sleep mode where a laptop seems off but quietly stays slightly awake, like a phone, so it can fetch messages and wake instantly.
**Simple:** A phone with its screen off that still receives messages.

### PnP minor IRPs (IRP_MN_START_DEVICE, IRP_MN_REMOVE_DEVICE)
**Meaning:** Minor function codes of IRP_MJ_PNP that the PnP manager sends to a device stack to start, query, stop, surprise-remove or remove a device. Each driver in the stack must handle or pass them down in the right order.
**Usage:** "We freed the DMA buffers in surprise removal but forgot IRP_MN_REMOVE_DEVICE still comes afterwards."
**Related:** Driver Stack, IRP, PnP, AddDevice routine
**Plain:** Messages Windows sends to device drivers when a device is started, unplugged or removed. Each driver must react to them in the right order.
**Simple:** Like a building manager sending notes: 'tenant moving in', 'tenant leaving', 'room now empty'. Each office must act on every note.

### PoFx (Power Management Framework, runtime power framework)
**Meaning:** A Windows kernel framework that lets a driver register device components and their power states, so the system can power individual components down while the device stays in use. It coordinates idle states with the device's overall power policy.
**Usage:** "Register the GPU's display engine as a separate PoFx component so it can idle while video decode keeps running."
**Related:** runtime power management (runtime PM), IRP_MJ_POWER, KMDF
**Plain:** A Windows system that lets a driver switch off parts of a device that are not being used, while the rest keeps working. This saves battery.
**Simple:** Like turning off the lights in empty rooms of a house while people are still at home in the kitchen.

### runtime power management (runtime PM)
**Meaning:** Putting individual devices into low-power states while the system is running, when they have been idle for a while, and waking them on demand. In Linux it is driven by usage counters and autosuspend delays per device.
**Usage:** "The USB controller never autosuspends because something still holds a runtime PM reference."
**Related:** suspend / resume (system sleep), PoFx (Power Management Framework, runtime power framework), wake lock (wakeup source)
**Plain:** Switching off individual parts of a computer when they are not used, even while the computer itself stays on. They wake up again when needed.
**Simple:** Like a printer that goes to sleep after a few idle minutes but wakes as soon as you send a page.

### system suspend and resume (system sleep, S3, suspend-to-idle)
**Meaning:** Moving the whole system into a sleep state and back: drivers save device state and power hardware down on suspend, then restore it on resume. Bugs here often show up as devices that fail after waking.
**Usage:** "Wi-Fi is dead after resume because the driver never reprograms the firmware in its resume callback."
**Related:** runtime power management (runtime PM), wake lock (wakeup source), IRP_MJ_POWER
**Plain:** Putting the whole computer to sleep and waking it again. Each device must save what it was doing and pick it up again afterwards.
**Simple:** Like closing a laptop lid: everything pauses, and when you open it your windows are where you left them.

### wake lock (wakeup source)
**Meaning:** A kernel or OS mechanism that a driver or app holds to stop the system from entering sleep while work is pending. In Linux, wakeup sources also record why the system woke or stayed awake.
**Usage:** "The battery drain was a modem driver leaking a wakeup source, so the phone never suspended."
**Related:** system suspend and resume (system sleep, S3, suspend-to-idle), runtime power management (runtime PM)
**Plain:** A signal that tells the device not to go to sleep yet because something important is still happening. Forgetting to release it drains the battery.
**Simple:** Like hanging a 'do not turn off the lights' sign while you finish working, then forgetting to take it down.

### power management
**Meaning:** The coordinated switching of devices and the whole system into lower power states and back. A driver must save state, stop I/O and restore everything reliably, and can power its device down while idle.
**Usage:** "The driver works until the laptop sleeps, we never implemented power management properly."
**Related:** D-state vs S-state vs C-state, suspend and resume callbacks (dev_pm_ops), idle timeout (autosuspend), power policy owner
**Plain:** Putting hardware to rest to save energy and waking it again without losing anything.
**Simple:** Switching lights off in empty rooms, and remembering how bright each was set.

### D-state vs S-state vs C-state
**Meaning:** Three kinds of power state. D-states describe one device, from D0 fully on to D3 off. S-states describe the whole system, such as sleep or hibernation. C-states describe how deeply an idle processor core sleeps.
**Usage:** "The system is in S0, but our card can still drop to D3 while idle."
**Related:** D3hot and D3cold, ACPI, Modern Standby, power management
**Plain:** One label is for a single device, one for the whole computer and one for a resting processor.
**Simple:** One lamp dimmed, the whole house locked for the night, and one person dozing in a chair.

### D3hot and D3cold
**Meaning:** Two forms of the deepest device power state. In D3hot the device still has main power and can be reached for configuration. In D3cold main power is removed, so the device loses its context and must be fully reinitialized, with only auxiliary power possible for wake.
**Usage:** "It resumes fine from D3hot but not D3cold, we're not reloading the firmware."
**Related:** D-state vs S-state vs C-state, PCIe, wake signal, ACPI
**Plain:** A device can be asleep but still plugged in, or asleep with its main power cut.
**Simple:** A TV on standby versus a TV unplugged at the wall, which has to start from scratch.

### sleep battery drain
**Meaning:** A laptop losing noticeably more charge than expected while asleep, often because a device never reaches its low power state, a driver keeps waking the system or a wake source fires repeatedly. It is a typical concern on Modern Standby machines.
**Usage:** "The sleep study blames our adapter for the drain, it never left D0."
**Related:** powercfg (sleep study, energy report), Modern Standby, wake source, D-state vs S-state vs C-state
**Plain:** The battery runs down while the computer is supposedly asleep, usually because something stays awake.
**Simple:** A car left with one interior light on, found flat the next morning.

### powercfg (sleep study, energy report)
**Meaning:** The Windows command line tool for power settings and diagnostics. powercfg /sleepstudy reports activity during Modern Standby, /energy analyzes problems while the system runs, and /requests shows what is currently preventing sleep.
**Usage:** "Run powercfg /sleepstudy after an overnight sleep and look for our device in the offenders."
**Related:** sleep battery drain, Modern Standby, Windows Performance Analyzer (WPA, xperf)
**Plain:** A built-in command that reports what is using power and what keeps the computer from sleeping.
**Simple:** An electricity bill broken down by appliance, so you see which one ran all night.

### Fast Startup (hybrid shutdown)
**Meaning:** A Windows feature where shutdown logs users off but hibernates the kernel session, so the next boot restores it. Drivers stay loaded with their state, so DriverEntry doesn't run again. A restart does a full boot instead.
**Usage:** "Your new driver didn't load because Fast Startup resumed the old kernel, restart instead of shutting down."
**Related:** hibernation, DriverEntry, boot-start driver, power management
**Plain:** "Shut down" on Windows can secretly keep the core of the system saved, so it starts quicker.
**Simple:** Closing a shop with the till still counted and set up, so opening next morning skips that step.

### idle timeout (autosuspend)
**Meaning:** A driver's setting for how long a device must be unused before it is put into a low power state. Linux runtime PM calls this autosuspend, and KMDF offers idle settings. A timeout that is too short causes constant wake-up delays.
**Usage:** "Raise the autosuspend delay, the sensor wakes and sleeps between every two reads."
**Related:** runtime power management, WdfDeviceAssignS0IdleSettings, selective suspend, power management
**Plain:** After a quiet period the device dozes off to save power, and wakes when needed.
**Simple:** A screen that dims after a minute. Set it too short and it keeps going dark while you read.

### suspend and resume callbacks (dev_pm_ops)
**Meaning:** The functions in a Linux driver's dev_pm_ops structure that the power management core calls around system sleep and runtime suspend. Suspend stops I/O and saves state, resume restores registers, interrupts and queues.
**Usage:** "Add dev_pm_ops with a resume that reprograms the registers, the chip forgets them."
**Related:** runtime power management, probe, D-state vs S-state vs C-state, wake source
**Plain:** The two routines a driver uses to pack up before sleep and set up again after waking.
**Simple:** A street vendor who covers the stall at night and lays everything out again in the morning.

### resume failure (device missing after sleep)
**Meaning:** A bug where a device doesn't work or vanishes after the system wakes. Typical causes are state the driver didn't restore, firmware that needs reloading, timing too short for the hardware or I/O started before the device is ready.
**Usage:** "Wi-Fi is gone after resume, check the log for a firmware timeout."
**Related:** suspend and resume callbacks (dev_pm_ops), firmware reload, hibernation, dmesg
**Plain:** After waking up, a piece of hardware no longer responds until you restart.
**Simple:** A coffee machine that lost its settings during a power cut and sits blinking until someone sets it up.

### safe removal (eject)
**Meaning:** The user's request to remove a device before pulling it out. Windows sends a query-remove so drivers and programs can refuse or finish, then stops the device. Drivers still have to survive surprise removal, since people skip the step.
**Usage:** "Safe removal fails because our service keeps a handle open and vetoes it."
**Related:** surprise removal, PnP Manager, query-remove, write caching
**Plain:** Telling the computer first, so it can finish writing before you unplug something.
**Simple:** Telling a colleague you're about to end the call, so they can finish their sentence.

### device rebalancing (resource rebalance)
**Meaning:** A Windows PnP operation in which devices are temporarily stopped so hardware resources such as memory ranges can be reassigned, for example when a new device needs room, and then restarted. Drivers must handle query-stop, stop and a new start.
**Usage:** "The driver crashes on rebalance because it keeps the old BAR mapping after the restart."
**Related:** PnP Manager, query-stop, BAR (base address register), EvtDevicePrepareHardware
**Plain:** Windows briefly pauses devices to redistribute addresses among them, then starts them again.
**Simple:** Reshuffling assigned seats to fit a newcomer: everyone stands up, gets a new number and sits down.

### device problem code (CM_PROB codes)
**Meaning:** A number Windows assigns to a device that isn't working properly, shown in Device Manager as a code with a short explanation. Examples are missing driver, failed start and unsigned driver. Device properties often add a problem status from the driver.
**Usage:** "Device Manager says code 10, look at the problem status to see what our start callback returned."
**Related:** Device Manager, unsigned driver error (Code 52), setupapi.dev.log, PnP Manager
**Plain:** An error number that hints at why a piece of hardware doesn't work.
**Simple:** The blink code on an appliance: each number points to a different kind of fault.

### devcoredump
**Meaning:** A Linux facility where a driver hands over a snapshot of a failed device's firmware or register state. It appears under /sys/class/devcoredump for user space to save, and is discarded after a while or once written to.
**Usage:** "Grab the devcoredump right after the firmware crash, it disappears if nobody saves it."
**Related:** firmware, dev_coredumpv, crash dump, dmesg
**Plain:** When a device fails, the system keeps a record of its condition for a while so someone can investigate.
**Simple:** Photos taken at the scene of a fender bender, kept briefly until someone files them.
