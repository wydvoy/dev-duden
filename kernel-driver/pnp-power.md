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
**Meaning:** A low-power sleep state; processor and cache are powered down, but memory is refreshed.
**Usage:** System S1 is rarely used; most systems use S3 or S4.
**Related:** S0, Sleep State, Power Down
**Plain:** S1 is a light sleep for the whole computer: the processor and its quick-access memory shut down, but main memory stays powered so its contents survive.
**Simple:** You nap at your desk; your thinking stops, but the notes spread out in front of you stay exactly where they are.

### Power State S2
**Meaning:** A low-power sleep state; similar to S1 but with deeper power savings.
**Usage:** S2 is rarely implemented in modern systems.
**Related:** S1, Sleep State, Power Down
**Plain:** S2 is a sleep state like S1 but saving a bit more power.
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
