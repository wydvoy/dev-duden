### Minifilter Driver
**Meaning:** A file system filter driver that intercepts I/O operations; built on the FltMgr framework.
**Usage:** The minifilter can filter file create, read, write, and delete operations.
**Related:** FltMgr, FLT_REGISTRATION, Volume Device Object

### WFP Callout
**Meaning:** A Windows Filtering Platform callout that registers to inspect and modify network packets.
**Usage:** WFP callouts can be classified as classify, flow, or notify callouts.
**Related:** NDIS Filter, ETW Provider, Callout ID

### NDIS Filter
**Meaning:** A Network Driver Interface Specification filter that intercepts and modifies network traffic.
**Usage:** NDIS filters operate at the NDIS intermediate driver level; can inspect packets in NDIS forwarding.
**Related:** WFP Callout, Network Traffic, Packet Inspection

### ETW Provider
**Meaning:** A Windows Tracing for Events provider that emits tracing events; used for diagnostics and monitoring.
**Usage:** ETW providers emit events that can be consumed by tools like Windows Performance Analyzer.
**Related:** WMI, Performance Analysis, Event Logging

### ObRegisterCallbacks
**Meaning:** A kernel callback registration function; registers for object management events (process, thread, image load).
**Usage:** ObRegisterCallbacks allows drivers to monitor process creation and image loading.
**Related:** Process Creation, Image Load, Object Manager

### FLT_REGISTRATION
**Meaning:** A structure used to register a minifilter driver; specifies callbacks and flags.
**Usage:** The registration structure includes flags for context configuration and operation registration.
**Related:** Filter Driver, Registration, FltMgr

### FLT_OPERATION_REGISTRATION
**Meaning:** A structure that specifies which I/O operations a minifilter wants to observe or filter.
**Usage:** Operations include FLT_OPERATION_REGISTRATION_FLAGS for pre and post operation callbacks.
**Related:** PreOperation Callback, PostOperation Callback, Operations

### FLT_CONTEXT_REGISTRATION
**Meaning:** A structure that specifies the context types a minifilter will use; attached to objects.
**Usage:** Context registration defines the size and tag for each context type.
**Related:** Context, Tag, Object Attachment

### PreOperation Callback
**Meaning:** A minifilter callback called before the specified I/O operation is performed; can filter the operation.
**Usage:** PreOperation callbacks can complete the IRP immediately or return FLT_PREOP_COMPLETE.
**Related:** I/O Operation, Filter, IRP

### PostOperation Callback
**Meaning:** A minifilter callback called after the specified I/O operation has completed; can inspect the result.
**Usage:** PostOperation callbacks receive the completion status and can modify it.
**Related:** Completion Status, IRP, Result Modification

### Instance Setup
**Meaning:** The configuration of a minifilter instance; associated with a volume or file name pattern.
**Usage:** Instance setup is performed in the FilterAttach or instance setup callback.
**Related:** FilterAttach, Volume, File Name Pattern

### Volume Device Object
**Meaning:** The device object representing a volume; minifilters can attach to the volume device object.
**Usage:** The FilterAttach routine attaches the minifilter to the target volume.
**Related:** Device Object, Instance Setup, Target Volume

### File Object
**Meaning:** A kernel object representing an open file; minifilters can intercept file create, read, write, and close.
**Usage:** The minifilter can prevent file creation by returning FLT_PREOP_SUCCESS_WITH_CALLBACK.
**Related:** Create, Read, Write, Close

### Completion Routine
**Meaning:** A callback called when an I/O operation completes; used in minifilters to process the final result.
**Usage:** Completion routines receive the I/O status and can adjust the final status.
**Related:** I/O Status, Final Status, IRP

### Data Callback
**Meaning:** A minifilter callback for data-related operations; can inspect and modify data buffers.
**Usage:** Data callbacks are used for content inspection and filtering.
**Related:** Content Inspection, Data Buffer, Filtering

### Filter Database
**Meaning:** A persistent store for filter configuration and state; maintained by the FltMgr.
**Usage:** The filter database stores instance configurations and context data.
**Related:** FltMgr, Instance Config, Context Data

### Filter Unloading
**Meaning:** The process of removing a minifilter from the system; must clean up all instances and contexts.
**Usage:** The driver must call FltUnregisterFilter and remove all instances before unloading.
**Related:** FltUnregisterFilter, Instance Cleanup, Context Removal

### Registry Callback
**Meaning:** A callback that registers for registry configuration changes; used by minifilters to respond to policy changes.
**Usage:** ObRegisterCallbacks can register for registry callback notifications.
**Related:** Registry Changes, Policy, ObRegisterCallbacks

### Network Packet Filter
**Meaning:** A WFP callout that filters network packets based on conditions; can accept, drop, or redirect.
**Usage:** Network packet filters can inspect headers, payload, and metadata.
**Related:** WFP, Headers, Payload, Metadata

### Flow State
**Meaning:** A WFP concept that represents the state of a network flow; used for per-flow tracking and statistics.
**Usage:** Flow states allow callouts to maintain state across multiple packets in a flow.
**Related:** Packet Flow, State, Per-Flow Tracking

### Classification Criteria
**Meaning:** The conditions used by a WFP callout to classify a network packet; can include protocol, port, and address.
**Usage:** Classification criteria determine whether the packet is accepted, dropped, or passed to the next callout.
**Related:** Protocol, Port, Address, Accept/Drop

### Filter Layer
**Meaning:** A WFP concept that organizes callouts into layers; layers are processed in order.
**Usage:** Callouts in lower layers see packets before those in higher layers.
**Related:** Layer Order, Packet Processing, Lower Layers

### Callout ID
**Meaning:** A unique identifier for a WFP callout; used to reference the callout in filter decisions.
**Usage:** Each callout is assigned a callout ID during registration.
**Related:** Registration, Filter Decisions, Unique ID

### Filter ID
**Meaning:** A unique identifier for a WFP filter; used to reference the filter in the filter engine.
**Usage:** Each filter is assigned a filter ID during creation.
**Related:** Creation, Filter Engine, Unique ID

### Flow Deletion
**Meaning:** The removal of a flow state; occurs when the flow is no longer active.
**Usage:** Flow deletion frees resources associated with the flow state.
**Related:** Flow State, Resource Free, No Longer Active

### Static Filter
**Meaning:** A WFP filter that is defined at system boot and does not change at runtime.
**Usage:** Static filters are useful for permanent packet filtering rules.
**Related:** Boot Time, Permanent Rules, Static

### Dynamic Filter
**Meaning:** A WFP filter that can be created, modified, or deleted at runtime.
**Usage:** Dynamic filters allow adaptive filtering based on changing conditions.
**Related:** Runtime, Adaptive, Changing Conditions

### Filter Condition
**Meaning:** A condition that a WFP filter evaluates; can match on protocol, port, IP address, and more.
**Usage:** Filter conditions are combined using AND/OR logic.
**Related:** Protocol, Port, IP, AND/OR Logic

### Weighted Filter
**Meaning:** A WFP filter that assigns a weight to each condition; used for prioritization.
**Usage:** Weighted filters allow some conditions to be more significant than others.
**Related:** Condition, Priority, Significance

### Filter Engine
**Meaning:** The core WFP component that evaluates filters and callouts; runs in kernel mode.
**Usage:** The filter engine processes packets and applies registered filters and callouts.
**Related:** Kernel Mode, Packet Processing, Evaluation

### Filter Statistics
**Meaning:** Counters and statistics maintained by the filter engine; used for monitoring and debugging.
**Usage:** Filter statistics can be retrieved via FwpsGetFilterStatistics.
**Related:** Counters, Monitoring, Debugging

### Callout Statistics
**Meaning:** Counters and statistics maintained for a specific callout; used for monitoring.
**Usage:** Callout statistics include the number of packets classified, accepted, and dropped.
**Related:** Packets, Classified, Accepted, Dropped

### Filter Context
**Meaning:** A driver-defined data structure associated with a filter; used to store state.
**Usage:** Filter context is allocated from pool and persists for the filter's lifetime.
**Related:** Pool, Lifetime, Driver-Defined

### Callout Context
**Meaning:** A driver-defined data structure associated with a callout; used to store per-callout state.
**Usage:** Callout context persists for the callout's registration lifetime.
**Related:** Registration, Lifetime, Per-Callout

### Notify Callout
**Meaning:** A WFP callout type that is notified of packet events; does not make accept/drop decisions.
**Usage:** Notify callouts are useful for logging and telemetry.
**Related:** Logging, Telemetry, No Decision

### Classify Callout
**Meaning:** A WFP callout type that makes accept/drop decisions for packets; can modify the packet.
**Usage:** Classify callouts are the most common; used for packet filtering.
**Related:** Packet Filtering, Accept/Drop, Modification

### Flow Setup
**Meaning:** The configuration of a WFP flow; used for per-flow tracking and statistics.
**Usage:** Flow setup defines the flow parameters and associated callouts.
**Related:** Flow Parameters, Callouts, Per-Flow

### Filter Transform
**Meaning:** A WFP operation that transforms a packet; can modify headers or redirect the packet.
**Usage:** Filter transforms are used for packet redirection and redirection.
**Related:** Packet, Header Modification, Redirection