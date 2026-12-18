### Plug and Play
**Meaning:** The Windows subsystem that detects, configures, and manages hardware devices at runtime.
**Usage:** The PnP manager enumerates devices during boot and assigns system resources.
**Related:** Device Enumeration, Resource Assignment, PnP Manager

### Power State D0
**Meaning:** The fully on state; device is fully operational and consuming full power.
**Usage:** The device returns to D0 when the system exits sleep.
**Related:** D3, Device Power State, Full On

### Power State D1
**Meaning:** A low-power device state; device retains some context but consumes less power than D0.
**Usage:** D1 is rarely used; most devices transition directly between D0 and D3.
**Related:** D0, D3, Low-Power State

### Power State D2
**Meaning:** A low-power device state; similar to D1 but with slightly higher power savings.
**Usage:** D2 is also rarely used in modern hardware.
**Related:** D1, D3, Low-Power State

### Power State D3
**Meaning:** The device off state; in D3hot the device can still respond on the bus, in D3cold it has no power, and context is lost in both.
**Usage:** The device can wake from D3 using a wake signal.
**Related:** D0, D1, Power Off

### Power State S0
**Meaning:** The working state in the ACPI power model; devices can still be in low-power D-states while the system is in S0.
**Usage:** S0 is the global working power state; no power saving.
**Related:** D0, Working State, No Power Saving

### Power State S1
**Meaning:** A low-power sleep state; processor and cache are powered down, but memory is refreshed.
**Usage:** System S1 is rarely used; most systems use S3 or S4.
**Related:** S0, Sleep State, Power Down

### Power State S2
**Meaning:** A low-power sleep state; similar to S1 but with deeper power savings.
**Usage:** S2 is rarely implemented in modern systems.
**Related:** S1, Sleep State, Power Down

### Power State S3
**Meaning:** Suspend to RAM; system state is saved in RAM and powered at minimal level.
**Usage:** The most common sleep state; waking takes 1-3 seconds.
**Related:** S0, Suspend RAM, 1-3 Seconds Wake

### Power State S4
**Meaning:** Hibernate; system state is saved to disk and system is powered off.
**Usage:** Waking from S4 takes longer; used for extended absences.
**Related:** S0, Disk Hibernate, Extended Absence

### Power State S5
**Meaning:** Soft off; system is completely powered down; only a small amount of current is drawn.
**Usage:** S5 is the global soft-off state; power button initiates S0 resume.
**Related:** S0, Soft Off, Power Button

### Power IRP
**Meaning:** An I/O Request Packet with major function IRP_MJ_POWER; used for power state transitions.
**Usage:** The driver must handle Power IRPs in its dispatch routine to support power management.
**Related:** IRP_MJ_POWER, Dispatch Routine, Power Management

### Device Wake
**Meaning:** The ability of a device to signal the system to wake from a low-power state; enabled via power IRPs.
**Usage:** The network card can wake the system from S3 on packet receipt.
**Related:** Power IRP, Wake Signal, S3

### Surprise Removal
**Meaning:** The removal of a device without prior notification; the driver must handle this gracefully.
**Usage:** The PnP manager can surprise-remove a device if the hardware is unexpectedly gone.
**Related:** PnP, Device Removal, Unexpected Gone

### Idle Detection
**Meaning:** The process of determining that a device is idle; used to transition to a lower power state.
**Usage:** PoRegisterDeviceForIdleDetection or the idle settings in WDF move an idle device to D3 while the system stays in S0.
**Related:** Power State, Device Idle, System Query

### Power Context
**Meaning:** The device-specific power state context that must be saved and restored during power transitions.
**Usage:** The driver saves the power context in the device extension during power waits.
**Related:** Device Extension, Power Wait, Context Save

### System Wake
**Meaning:** The ability of the system to wake from a low-power state; enabled via the power policy.
**Usage:** The RTC alarm can wake the system from S4/S5 to a specific time.
**Related:** Power Policy, RTC Alarm, Wake Time

### Wake Signal
**Meaning:** A device-generated signal that requests the system to wake from a low-power state.
**Usage:** The modem uses a ring signal as a wake signal to power on the system.
**Related:** Device Wake, Power IRP, Ring Signal

### Power Policy
**Meaning:** The system-wide power management policy that determines which devices can wake and when.
**Usage:** The power policy is configured in the OS power settings and registry.
**Related:** OS Settings, Registry, Device Wake Capability

### Power Transition
**Meaning:** The steps to change a device's power state: save context, change the state, and restore context when power returns.
**Usage:** The driver must not complete IRP_MN_SET_POWER for D0 until the device is ready.
**Related:** IRP_MN_SET_POWER, Power Wait, Complete Transition

### IRP_MJ_POWER
**Meaning:** The major IRP function code for power management requests; dispatched to the driver's power routine.
**Usage:** DriverEntry sets MajorFunction[IRP_MJ_POWER] to the driver's power dispatch routine.
**Related:** Power Management, Dispatch Table, AddDevice

### IRP_MN_SET_POWER
**Meaning:** The minor function code for setting a device's power state; the most common power IRP minor code.
**Usage:** The driver sets the device power state and saves the context.
**Related:** Power State, Context Save, Set Power

### IRP_MN_QUERY_POWER
**Meaning:** The minor function code that asks whether a device can change to a given system or device power state.
**Usage:** The driver fails it if it cannot change state now, for example during a transfer that cannot be stopped.
**Related:** Power State, Default State, Query Power

### IRP_MN_WAIT_WAKE
**Meaning:** The minor function code that arms a device to wake the system or itself; the IRP stays pending until the wake signal arrives.
**Usage:** The power policy owner sends IRP_MN_WAIT_WAKE before the device enters D3.
**Related:** Power State, Transition, Complete Immediately

### IRP_MN_POWER_SEQUENCE
**Meaning:** The minor function code that returns counters of how often a device entered D1, D2 and D3, so a driver can tell whether it lost context.
**Usage:** A driver that gets unchanged counters can skip restoring the device's registers.
**Related:** Power Sequence, Grouped Devices, Coordinated Transition

### Global Power State
**Meaning:** The system's current power state (S0-S5); determined by the power button and sleep settings.
**Usage:** The global power state affects all devices in the system.
**Related:** S0-S5, Power Button, Sleep Settings

### Device Power State
**Meaning:** The individual device's power state; independent of the global system power state.
**Usage:** A device can be D3 while the system is in S0.
**Related:** Global Power State, S0-S5, Independent State

### System Power State
**Meaning:** The overall power state of the computer; affects all devices globally.
**Usage:** The system power state is managed by the kernel power manager.
**Related:** Global Power State, All Devices, Kernel Manager

### Power Management Callback
**Meaning:** A callback routine that the driver registers to be notified of power state changes.
**Usage:** The driver registers a callback using PoRegisterPowerSettingCallback.
**Related:** PoRegisterPowerSetting, Notification, Power Change

### Power Setting
**Meaning:** A GUID that identifies a specific power management feature or capability.
**Usage:** Power settings are exposed via the registry and WMI.
**Related:** GUID, Registry, WMI

### Power Management Event
**Meaning:** An event generated by the power manager; drivers can register to receive notifications.
**Usage:** Drivers receive them as power IRPs or through power setting callbacks.
**Related:** IRP_MJ_POWER, Registered Drivers, Notification
