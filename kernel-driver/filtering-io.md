### Minifilter Driver
**Meaning:** A file system filter driver that intercepts I/O operations; built on the FltMgr framework.
**Usage:** The minifilter can filter file create, read, write, and delete operations.
**Related:** FltMgr, FLT_REGISTRATION, Volume Device Object
**Plain:** A file system filter driver that sits in the path of file operations, such as create, read, write and delete, and can watch or filter them. It is built on Windows' Filter Manager.
**Simple:** A mailroom clerk opens every package passing through, checks it, and can stop one before it reaches the desk.

### WFP Callout
**Meaning:** A Windows Filtering Platform callout that registers to inspect and modify network packets.
**Usage:** Each callout registers a classifyFn, a notifyFn and an optional flowDeleteFn.
**Related:** NDIS Filter, ETW Provider, Callout ID
**Plain:** Driver code registered with the Windows Filtering Platform (Windows' network filtering system) to inspect and change network packets.
**Simple:** A border guard checks each car crossing and can wave it on, turn it back or change its route.

### NDIS Filter
**Meaning:** A Network Driver Interface Specification filter that intercepts and modifies network traffic.
**Usage:** NDIS filter drivers sit between a miniport and the protocol drivers above it and can inspect, drop or change packets.
**Related:** WFP Callout, Network Traffic, Packet Inspection
**Plain:** A driver that sits between the network card's driver and the networking code above it, so it can see, drop or change traffic passing through.
**Simple:** A sieve between the tap and your glass catches or changes what flows through.

### ETW Provider
**Meaning:** An Event Tracing for Windows provider that emits tracing events; used for diagnostics and monitoring.
**Usage:** ETW providers emit events that can be consumed by tools like Windows Performance Analyzer.
**Related:** WMI, Performance Analysis, Event Logging
**Plain:** A component that sends tracing events (short notes about what it is doing) to Windows' built-in tracing system, used for diagnosing problems and monitoring.
**Simple:** A delivery van radios 'picked up', 'on the road', 'delivered' to the office, so anyone can follow along.

### ObRegisterCallbacks
**Meaning:** A kernel function that registers callbacks for handle operations on process, thread and desktop objects.
**Usage:** Security drivers use it to strip access rights from handles to protected processes; process creation is watched with PsSetCreateProcessNotifyRoutineEx.
**Related:** Process Creation, Image Load, Object Manager
**Plain:** A Windows core function that lets a driver be called whenever a handle (an access key) to a process, thread or desktop is opened or copied.
**Simple:** Building security gets a ping each time someone asks for a key to the vault, and can hand out a weaker key.

### FLT_REGISTRATION
**Meaning:** A structure used to register a minifilter driver; specifies callbacks and flags.
**Usage:** The registration structure includes flags for context configuration and operation registration.
**Related:** Filter Driver, Registration, FltMgr
**Plain:** A structure a minifilter driver fills in to register itself, listing the functions it wants called and its settings.
**Simple:** A club sign-up form where you tick which events you want to hear about and list how to reach you.

### FLT_OPERATION_REGISTRATION
**Meaning:** A structure that specifies which I/O operations a minifilter wants to observe or filter.
**Usage:** Each entry names an IRP major function and its pre- and post-operation callbacks, with flags such as FLTFL_OPERATION_REGISTRATION_SKIP_PAGING_IO.
**Related:** PreOperation Callback, PostOperation Callback, Operations
**Plain:** A structure listing which file operations a minifilter wants to watch or filter, and which of its functions handle each one.
**Simple:** A checklist tells a doorman to watch only deliveries and departures, with a separate note for each.

### FLT_CONTEXT_REGISTRATION
**Meaning:** A structure that specifies the context types a minifilter will use; attached to objects.
**Usage:** Context registration defines the size and tag for each context type.
**Related:** Context, Tag, Object Attachment
**Plain:** A structure listing the kinds of extra data (contexts) a minifilter will attach to objects such as files and drives, including each kind's size.
**Simple:** Before labeling boxes, you decide which sticky-note colors you'll use and how big each note is.

### PreOperation Callback
**Meaning:** A minifilter callback called before the specified I/O operation is performed; can filter the operation.
**Usage:** A preoperation callback can block an operation by setting the status and returning FLT_PREOP_COMPLETE.
**Related:** I/O Operation, Filter, IRP
**Plain:** A minifilter function that runs before a file operation happens. It can let the operation go ahead, change it or stop it.
**Simple:** A bouncer checks your ticket before you walk in and can turn you away at the door.

### PostOperation Callback
**Meaning:** A minifilter callback called after the specified I/O operation has completed; can inspect the result.
**Usage:** PostOperation callbacks receive the completion status and can modify it.
**Related:** Completion Status, IRP, Result Modification
**Plain:** A minifilter function that runs after a file operation has finished, so it can look at the result.
**Simple:** After a parcel is delivered, a clerk checks the signed receipt to see whether it arrived safely.

### Instance Setup
**Meaning:** The callback that decides whether a minifilter attaches to a newly found volume.
**Usage:** The InstanceSetupCallback returns STATUS_FLT_DO_NOT_ATTACH to skip network volumes.
**Related:** FilterAttach, Volume, File Name Pattern
**Plain:** The function that decides whether a minifilter attaches to a newly found volume (a disk or drive).
**Simple:** A new shop opens in the mall, and the security company decides whether to post a guard at its door.

### File Object
**Meaning:** A kernel object representing an open file; minifilters can intercept file create, read, write, and close.
**Usage:** A minifilter can deny a file create by returning FLT_PREOP_COMPLETE with STATUS_ACCESS_DENIED.
**Related:** Create, Read, Write, Close
**Plain:** A record in the core of Windows that stands for one open file. Minifilters can step in when such files are created, read, written or closed.
**Simple:** A library checkout slip stands for one borrowed book while it's out, and staff can check it at each step.

### Filter Unloading
**Meaning:** The process of removing a minifilter from the system; must clean up all instances and contexts.
**Usage:** The FilterUnloadCallback calls FltUnregisterFilter, which tears down all instances and contexts.
**Related:** FltUnregisterFilter, Instance Cleanup, Context Removal
**Plain:** Removing a minifilter from the system. Before it goes, it must clean up everything it attached to drives and files.
**Simple:** A tenant moving out takes down every sign they hung around the building before handing back the keys.

### Registry Callback
**Meaning:** A callback registered with CmRegisterCallbackEx that sees registry operations before and after they happen.
**Usage:** Security drivers use registry callbacks to block writes to protected keys.
**Related:** Registry Changes, Policy, ObRegisterCallbacks
**Plain:** A function a driver registers so it is told about changes to the registry (Windows' settings database), both before and after they happen.
**Simple:** A house-sitter gets a message every time someone reaches for the thermostat, and again after the setting changes.

### Network Packet Filter
**Meaning:** A WFP callout that filters network packets based on conditions; can accept, drop, or redirect.
**Usage:** Network packet filters can inspect headers, payload, and metadata.
**Related:** WFP, Headers, Payload, Metadata
**Plain:** A WFP callout (driver code plugged into Windows' network filtering) that checks packets against conditions and lets them through, drops them or redirects them.
**Simple:** A mail sorter reads each envelope and either sends it on, throws it out or forwards it to a new address.

### Flow State
**Meaning:** A WFP concept that represents the state of a network flow; used for per-flow tracking and statistics.
**Usage:** Flow states allow callouts to maintain state across multiple packets in a flow.
**Related:** Packet Flow, State, Per-Flow Tracking
**Plain:** Information a WFP (Windows network filtering) driver keeps about one ongoing network connection, so it can track it and count things across many packets.
**Simple:** A waiter keeps a running tab for each table, adding up every order across the whole meal.

### Classification Criteria
**Meaning:** The conditions used by a WFP callout to classify a network packet; can include protocol, port, and address.
**Usage:** Classification criteria determine whether the packet is accepted, dropped, or passed to the next callout.
**Related:** Protocol, Port, Address, Accept/Drop
**Plain:** The conditions a WFP (Windows network filtering) callout uses to sort a network packet, such as its protocol (message type), port number or address.
**Simple:** A sorting machine checks each parcel's size and destination label to decide which bin it drops into.

### Filter Layer
**Meaning:** A point in the network stack, such as FWPM_LAYER_ALE_AUTH_CONNECT_V4, where WFP evaluates the filters added to it.
**Usage:** Each filter and callout belongs to one layer; sublayers and weights decide the order inside it.
**Related:** Layer Order, Packet Processing, Lower Layers
**Plain:** A specific point in the network path, such as when a program starts an outgoing connection, where Windows' filtering platform checks the filters attached there.
**Simple:** An airport has checkpoints at check-in, security and the gate, each with its own list of rules.

### Callout ID
**Meaning:** A unique identifier for a WFP callout; used to reference the callout in filter decisions.
**Usage:** Each callout is assigned a callout ID during registration.
**Related:** Registration, Filter Decisions, Unique ID
**Plain:** A unique identifier given to a WFP (Windows network filtering) callout, so filters can point to it when deciding what to do with traffic.
**Simple:** Each referee wears a number, so the schedule can say 'referee 7 handles this match'.

### Filter ID
**Meaning:** A unique identifier for a WFP filter; used to reference the filter in the filter engine.
**Usage:** Each filter is assigned a filter ID during creation.
**Related:** Creation, Filter Engine, Unique ID
**Plain:** A unique identifier for one WFP (Windows network filtering) filter, so the filter engine can refer to that exact filter.
**Simple:** Every rule in a club's rulebook has its own number, so people say 'rule 12' instead of reading it out.

### Flow Deletion
**Meaning:** The removal of a flow state; occurs when the flow is no longer active.
**Usage:** Flow deletion frees resources associated with the flow state.
**Related:** Flow State, Resource Free, No Longer Active
**Plain:** Removing the stored information about a network connection once that connection is no longer active.
**Simple:** When a table leaves, the waiter tears up their tab and clears the spot.

### Persistent Filter
**Meaning:** A WFP filter added with FWPM_FILTER_FLAG_PERSISTENT, so it survives a restart.
**Usage:** Persistent filters are useful for permanent packet filtering rules.
**Related:** Boot Time, Permanent Rules, Static
**Plain:** A WFP (Windows network filtering) filter added with a special flag so it stays in place after the computer restarts.
**Simple:** A sign painted on the wall stays after a power cut, unlike a message on a screen.

### Dynamic Filter
**Meaning:** A WFP filter added in a dynamic session, which deletes it automatically when the session ends.
**Usage:** Dynamic sessions keep test filters from staying behind after a crash.
**Related:** Runtime, Adaptive, Changing Conditions
**Plain:** A WFP (Windows network filtering) filter added in a temporary session, which deletes it automatically when that session ends.
**Simple:** Festival wristbands stop working the moment the festival ends, so nobody can use them later.

### Filter Condition
**Meaning:** A condition that a WFP filter evaluates; can match on protocol, port, IP address, and more.
**Usage:** Conditions on different fields must all match; several conditions on the same field match if any of them does.
**Related:** Protocol, Port, IP, AND/OR Logic
**Plain:** One test a WFP (Windows network filtering) filter checks, such as matching a protocol (message type), port number or network address.
**Simple:** A door rule says: only let in people wearing red and holding a ticket.

### Filter Weight
**Meaning:** A number that orders WFP filters within a sublayer; the filter with the higher weight is evaluated first.
**Usage:** Give the block filter a higher weight than the broad permit filter.
**Related:** Condition, Priority, Significance
**Plain:** A number that sets the order of WFP (Windows network filtering) filters within the same group. The filter with the higher number is checked first.
**Simple:** At the door, the banned list is checked before the guest list, so a banned name gets caught first.

### Filter Engine
**Meaning:** The WFP component that evaluates filters and calls callouts, with a user-mode part in the Base Filtering Engine service and a kernel-mode part.
**Usage:** The filter engine processes packets and applies registered filters and callouts.
**Related:** Kernel Mode, Packet Processing, Evaluation
**Plain:** The part of Windows' filtering platform that checks filters and calls callouts. One half runs as a background service, the other inside the core of the system.
**Simple:** A referee team with one person at the sideline desk and one on the field, applying every rule together.

### Filter Statistics
**Meaning:** Counters and statistics maintained by the filter engine; used for monitoring and debugging.
**Usage:** netsh wfp show state and netsh wfp show filters help to find out which filter matched.
**Related:** Counters, Monitoring, Debugging
**Plain:** Counters kept by the filter engine, used to monitor it and track down problems.
**Simple:** A counter on each turnstile shows how many people every gate let in, so you can spot the busiest gate.

### Filter Context
**Meaning:** A driver-defined data structure associated with a filter; used to store state.
**Usage:** Filter context is allocated from pool and persists for the filter's lifetime.
**Related:** Pool, Lifetime, Driver-Defined
**Plain:** A block of data a driver defines and attaches to a filter to store its own information.
**Simple:** A sticky note fixed to one rule card, holding the notes that go with that rule.

### Callout Context
**Meaning:** A driver-defined data structure associated with a callout; used to store per-callout state.
**Usage:** Callout context persists for the callout's registration lifetime.
**Related:** Registration, Lifetime, Per-Callout
**Plain:** A block of data a driver defines and attaches to a callout to store information belonging to that callout.
**Simple:** A guard's own clipboard that stays with them the whole shift.

### Callout notifyFn
**Meaning:** The WFP callout function that is called when a filter using the callout is added or deleted; it does not see packets.
**Usage:** The notifyFn usually just tracks how many filters use the callout.
**Related:** Logging, Telemetry, No Decision
**Plain:** The WFP (Windows network filtering) callout function that runs when a filter using the callout is added or deleted. It never sees network packets.
**Simple:** A coach gets a text whenever a player joins or leaves the team, but never watches the games.

### Callout classifyFn
**Meaning:** The WFP callout function that sees each packet or event at its layer and returns permit, block or continue.
**Usage:** Inspection drivers do their work in classifyFn.
**Related:** Packet Filtering, Accept/Drop, Modification
**Plain:** The WFP (Windows network filtering) callout function that sees each packet or event at its layer and answers permit, block or continue.
**Simple:** A ticket checker looks at every passenger and says board, stay off, or go ask the next checker.

### Flow Setup
**Meaning:** Attaching a callout's own context to a network flow so that later packets of that flow can use it.
**Usage:** The callout associates a context with the flow using FwpsFlowAssociateContext0.
**Related:** Flow Parameters, Callouts, Per-Flow
**Plain:** A callout attaches its own data to a network connection, so later packets in that same connection can use it.
**Simple:** At your first visit, a nurse clips a chart to your bed, and every later nurse reads and adds to it.

### Filter Transform
**Meaning:** A WFP operation that transforms a packet; can modify headers or redirect the packet.
**Usage:** Transforms are used for packet modification and connection redirection.
**Related:** Packet, Header Modification, Redirection
**Plain:** A WFP (Windows network filtering) operation that changes a packet, such as editing its header (address label) or redirecting it.
**Simple:** The post office restamps a letter with a new address and sends it to a different house.
