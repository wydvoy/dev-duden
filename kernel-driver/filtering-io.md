### Minifilter Driver
**Meaning:** A file system filter driver that intercepts I/O operations; built on the FltMgr framework.
**Usage:** The minifilter can filter file create, read, write, and delete operations.
**Related:** FltMgr, FLT_REGISTRATION, Volume Device Object

### WFP Callout
**Meaning:** A Windows Filtering Platform callout that registers to inspect and modify network packets.
**Usage:** Each callout registers a classifyFn, a notifyFn and an optional flowDeleteFn.
**Related:** NDIS Filter, ETW Provider, Callout ID

### NDIS Filter
**Meaning:** A Network Driver Interface Specification filter that intercepts and modifies network traffic.
**Usage:** NDIS filter drivers sit between a miniport and the protocol drivers above it and can inspect, drop or change packets.
**Related:** WFP Callout, Network Traffic, Packet Inspection

### ETW Provider
**Meaning:** An Event Tracing for Windows provider that emits tracing events; used for diagnostics and monitoring.
**Usage:** ETW providers emit events that can be consumed by tools like Windows Performance Analyzer.
**Related:** WMI, Performance Analysis, Event Logging

### ObRegisterCallbacks
**Meaning:** A kernel function that registers callbacks for handle operations on process, thread and desktop objects.
**Usage:** Security drivers use it to strip access rights from handles to protected processes; process creation is watched with PsSetCreateProcessNotifyRoutineEx.
**Related:** Process Creation, Image Load, Object Manager

### FLT_REGISTRATION
**Meaning:** A structure used to register a minifilter driver; specifies callbacks and flags.
**Usage:** The registration structure includes flags for context configuration and operation registration.
**Related:** Filter Driver, Registration, FltMgr

### FLT_OPERATION_REGISTRATION
**Meaning:** A structure that specifies which I/O operations a minifilter wants to observe or filter.
**Usage:** Each entry names an IRP major function and its pre- and post-operation callbacks, with flags such as FLTFL_OPERATION_REGISTRATION_SKIP_PAGING_IO.
**Related:** PreOperation Callback, PostOperation Callback, Operations

### FLT_CONTEXT_REGISTRATION
**Meaning:** A structure that specifies the context types a minifilter will use; attached to objects.
**Usage:** Context registration defines the size and tag for each context type.
**Related:** Context, Tag, Object Attachment

### PreOperation Callback
**Meaning:** A minifilter callback called before the specified I/O operation is performed; can filter the operation.
**Usage:** A preoperation callback can block an operation by setting the status and returning FLT_PREOP_COMPLETE.
**Related:** I/O Operation, Filter, IRP

### PostOperation Callback
**Meaning:** A minifilter callback called after the specified I/O operation has completed; can inspect the result.
**Usage:** PostOperation callbacks receive the completion status and can modify it.
**Related:** Completion Status, IRP, Result Modification

### Instance Setup
**Meaning:** The callback that decides whether a minifilter attaches to a newly found volume.
**Usage:** The InstanceSetupCallback returns STATUS_FLT_DO_NOT_ATTACH to skip network volumes.
**Related:** FilterAttach, Volume, File Name Pattern

### File Object
**Meaning:** A kernel object representing an open file; minifilters can intercept file create, read, write, and close.
**Usage:** A minifilter can deny a file create by returning FLT_PREOP_COMPLETE with STATUS_ACCESS_DENIED.
**Related:** Create, Read, Write, Close

### Filter Unloading
**Meaning:** The process of removing a minifilter from the system; must clean up all instances and contexts.
**Usage:** The FilterUnloadCallback calls FltUnregisterFilter, which tears down all instances and contexts.
**Related:** FltUnregisterFilter, Instance Cleanup, Context Removal

### Registry Callback
**Meaning:** A callback registered with CmRegisterCallbackEx that sees registry operations before and after they happen.
**Usage:** Security drivers use registry callbacks to block writes to protected keys.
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
**Meaning:** A point in the network stack, such as FWPM_LAYER_ALE_AUTH_CONNECT_V4, where WFP evaluates the filters added to it.
**Usage:** Each filter and callout belongs to one layer; sublayers and weights decide the order inside it.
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

### Persistent Filter
**Meaning:** A WFP filter added with FWPM_FILTER_FLAG_PERSISTENT, so it survives a restart.
**Usage:** Persistent filters are useful for permanent packet filtering rules.
**Related:** Boot Time, Permanent Rules, Static

### Dynamic Filter
**Meaning:** A WFP filter added in a dynamic session, which deletes it automatically when the session ends.
**Usage:** Dynamic sessions keep test filters from staying behind after a crash.
**Related:** Runtime, Adaptive, Changing Conditions

### Filter Condition
**Meaning:** A condition that a WFP filter evaluates; can match on protocol, port, IP address, and more.
**Usage:** Conditions on different fields must all match; several conditions on the same field match if any of them does.
**Related:** Protocol, Port, IP, AND/OR Logic

### Filter Weight
**Meaning:** A number that orders WFP filters within a sublayer; the filter with the higher weight is evaluated first.
**Usage:** Give the block filter a higher weight than the broad permit filter.
**Related:** Condition, Priority, Significance

### Filter Engine
**Meaning:** The WFP component that evaluates filters and calls callouts, with a user-mode part in the Base Filtering Engine service and a kernel-mode part.
**Usage:** The filter engine processes packets and applies registered filters and callouts.
**Related:** Kernel Mode, Packet Processing, Evaluation

### Filter Statistics
**Meaning:** Counters and statistics maintained by the filter engine; used for monitoring and debugging.
**Usage:** netsh wfp show state and netsh wfp show filters help to find out which filter matched.
**Related:** Counters, Monitoring, Debugging

### Filter Context
**Meaning:** A driver-defined data structure associated with a filter; used to store state.
**Usage:** Filter context is allocated from pool and persists for the filter's lifetime.
**Related:** Pool, Lifetime, Driver-Defined

### Callout Context
**Meaning:** A driver-defined data structure associated with a callout; used to store per-callout state.
**Usage:** Callout context persists for the callout's registration lifetime.
**Related:** Registration, Lifetime, Per-Callout

### Callout notifyFn
**Meaning:** The WFP callout function that is called when a filter using the callout is added or deleted; it does not see packets.
**Usage:** The notifyFn usually just tracks how many filters use the callout.
**Related:** Logging, Telemetry, No Decision

### Callout classifyFn
**Meaning:** The WFP callout function that sees each packet or event at its layer and returns permit, block or continue.
**Usage:** Inspection drivers do their work in classifyFn.
**Related:** Packet Filtering, Accept/Drop, Modification

### Flow Setup
**Meaning:** Attaching a callout's own context to a network flow so that later packets of that flow can use it.
**Usage:** The callout associates a context with the flow using FwpsFlowAssociateContext0.
**Related:** Flow Parameters, Callouts, Per-Flow

### Filter Transform
**Meaning:** A WFP operation that transforms a packet; can modify headers or redirect the packet.
**Usage:** Transforms are used for packet modification and connection redirection.
**Related:** Packet, Header Modification, Redirection
