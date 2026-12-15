# Linux Internals

### Namespace (ns)
**Meaning:** A kernel feature that gives a process its own view of a resource class, such as process IDs, network interfaces or mount points. Namespaces are the isolation half of containerization.
**Usage:** "Each container gets its own network namespace, which is why it sees only its own interfaces."
**Related:** cgroup, chroot, container runtime, unshare

### PID namespace
**Meaning:** Isolates the process ID space so processes inside see a private numbering starting at 1. A process in a child PID namespace cannot see or signal processes outside it.
**Usage:** "The entrypoint is PID 1 inside the namespace, so it must reap zombies or the pod hangs."
**Related:** Namespace, init reaping, zombie process, nsenter

### Network namespace
**Meaning:** Gives a process its own interfaces, routing table, firewall rules and sockets. Two namespaces are joined with a veth pair.
**Usage:** "We moved eth1 into the container's netns and gave it a default route."
**Related:** veth pair, Linux bridge, Namespace, ip netns

### Mount namespace
**Meaning:** Isolates the mount table so a process can mount and unmount filesystems without affecting the host. Container root filesystems are built with it.
**Usage:** "The bind mounts are set up inside a private mount namespace and then pivoted."
**Related:** pivot_root, chroot, bind mount, Namespace

### UTS namespace
**Meaning:** Isolates the hostname and NIS domain name. Containers usually get a UTS namespace just to have their own hostname.
**Usage:** "Setting the hostname needs a UTS namespace, otherwise you rename the node."
**Related:** Namespace, hostname, IPC namespace

### IPC namespace
**Meaning:** Isolates System V IPC objects and POSIX message queues. Shared memory segments from one namespace are invisible in another.
**Usage:** "Two containers sharing an IPC namespace can share SysV shared memory."
**Related:** shared memory, /dev/shm, Namespace, POSIX mqueue

### User namespace
**Meaning:** Maps a range of UID/GIDs inside to different UIDs outside, letting an unprivileged user appear as root. Foundation of rootless containers.
**Usage:** "The container thinks it is root, but the user namespace maps it to an unprivileged host user."
**Related:** rootless container, subordinate UID, uid_map, Namespace

### cgroup namespace
**Meaning:** Virtualizes the view of /proc/self/cgroup so a process sees a cgroup rooted at its own node. Prevents leaking host cgroup paths into containers.
**Usage:** "Without the cgroup namespace the container reads the host's full cgroup path."
**Related:** cgroup v2, Namespace, /proc/self/cgroup

### Time namespace
**Meaning:** Lets a container offset its CLOCK_MONOTONIC and CLOCK_BOOTTIME clocks, so restored checkpointed processes see time as frozen.
**Usage:** "The time namespace keeps the monotonic clock consistent after a checkpoint restore."
**Related:** Namespace, CRIU checkpoint, CLOCK_MONOTONIC

### cgroup (control group)
**Meaning:** Kernel mechanism that groups processes and accounts or limits their CPU, memory, I/O and PID usage. Cgroups do the limiting half of containers.
**Usage:** "The container is in its own cgroup, so it cannot use more than 2 cores."
**Related:** Namespace, cgroup v2, resource limit, OOM killer

### cgroup v1
**Meaning:** The original cgroup interface with a separate hierarchy per controller, mounted under /sys/fs/cgroup/<controller>. Prone to inconsistent delegation and conflicting limits.
**Usage:** "On v1 the CPU and memory limits live in two different trees, which makes delegation painful."
**Related:** cgroup v2, cpu.shares, memory.limit_in_bytes

### cgroup v2 (unified hierarchy)
**Meaning:** A single unified hierarchy where every controller is attached to one tree. Modern distros and Kubernetes default to it.
**Usage:** "We moved to cgroup v2 so memory.high and PSI are available in one place."
**Related:** cgroup v1, PSI (pressure stall), systemd slices

### cgroup controller
**Meaning:** A module that enforces a resource dimension, such as cpu, memory, io, pids, cpuset or hugetlb. A controller must be enabled in the parent to be usable in children.
**Usage:** "The pids controller is not enabled on the root cgroup, so the fork bomb limit is ignored."
**Related:** cgroup v2, delegation, pids.max

### cpu.max (CPU quota)
**Meaning:** cgroup v2 file setting the bandwidth: a quota per period in microseconds, e.g. 50000 100000 for half a core. Results in CFS throttling when the quota is exhausted.
**Usage:** "cpu.max is 100000 100000, so the container gets exactly one core."
**Related:** CFS throttling, CPU request, cpu.weight

### cpu.weight
**Meaning:** Relative CPU share used when the CPU is contended, replacing v1's cpu.shares. Value range 1 to 10000 with 100 as default.
**Usage:** "Bumping cpu.weight only matters when the node is saturated; it does not cap anything."
**Related:** cpu.max, cpu.shares, CFS

### memory.max
**Meaning:** Hard memory limit of a cgroup v2 group. Exceeding it triggers reclaim, then the OOM killer for the group.
**Usage:** "The process got killed at exactly memory.max, which is why the exit code is 137."
**Related:** memory.high, OOM killer, memory.current

### memory.high
**Meaning:** Soft throttle threshold: above it the kernel applies reclaim pressure instead of killing the process. Buys headroom and smooths bursts.
**Usage:** "We set memory.high below memory.max so bursty pods slow down before they get killed."
**Related:** memory.max, reclaim, cgroup v2

### pids.max
**Meaning:** Limits the number of processes and threads in a cgroup. Stops fork bombs from taking the node down.
**Usage:** "pids.max is 512, so the runaway worker hits EAGAIN on fork instead of starving the host."
**Related:** cgroup controller, fork bomb, RLIMIT_NPROC

### io.max
**Meaning:** Per-device bandwidth and IOPS limit on read/write for a cgroup. The v2 replacement for blkio throttling.
**Usage:** "io.max is 8M on the data volume; the backup job was starving the database otherwise."
**Related:** io.weight, block device, throttling

### Capability (cap)
**Meaning:** A fine-grained privilege bit that can be granted instead of full root, such as CAP_NET_BIND_SERVICE or CAP_SYS_TIME. Processes should keep the smallest set that works.
**Usage:** "The binary only needs CAP_NET_BIND_SERVICE to bind port 443, so drop everything else."
**Related:** CAP_SYS_ADMIN, Linux capability, privileged container, setcap

### CAP_SYS_ADMIN
**Meaning:** The catch-all administrative capability covering mount, namespace creation, ioctls and more. Often called the new root.
**Usage:** "They added CAP_SYS_ADMIN for the fuse mount and effectively gave the container root."
**Related:** privileged container, mount, Linux capability, seccomp

### Ambient capability
**Meaning:** A capability preserved across exec of a non-privileged binary, set via the ambient set. Lets you grant a subset without file capabilities.
**Usage:** "We set ambient CAP_NET_RAW on the unit so tcpdump works as a plain user."
**Related:** inheritable set, file capability, Linux capability

### File capability (setcap)
**Meaning:** Privileges attached to an executable rather than a user, read from the security.capability extended attribute.
**Usage:** "setcap cap_net_bind_service=+ep on the binary removes the need to run as root."
**Related:** getcap, extended attribute, Linux capability

### setuid bit
**Meaning:** Marks an executable to run with the file owner's UID. The classic Unix privilege escalation primitive and a frequent audit finding.
**Usage:** "The setuid root helper is a textbook privilege escalation path if it trusts its arguments."
**Related:** Linux capability, privilege escalation, chmod

### seccomp (secure computing mode)
**Meaning:** A Linux facility to filter which system calls a process may make. Filters are compiled and installed once, and a blocked call can return an error, trap or kill.
**Usage:** "The profile blocks unshare and all 32-bit syscalls, so the pod cannot escape that way."
**Related:** seccomp-bpf, syscall filtering, OCI runtime-spec, LSM

### seccomp-bpf filter
**Meaning:** A BPF program evaluated per syscall deciding allow, errno, trace or kill. The default Docker profile is a well-known deny list.
**Usage:** "Adding a new syscall for the .NET runtime meant amending the seccomp-bpf filter."
**Related:** seccomp, BPF, syscall, SCMP_ACT_ERRNO

### SELinux
**Meaning:** A mandatory access control system labelling processes and files with types and enforcing an allow policy between them. Even root can be denied.
**Usage:** "The service failed to read the log dir because the file had the wrong SELinux label."
**Related:** AppArmor, LSM, context label, permissive mode

### AppArmor
**Meaning:** A path-based mandatory access control system, simpler than SELinux, configured through per-program profiles. Default on Debian-family systems.
**Usage:** "We shipped an AppArmor profile that lets the daemon touch only its own config and socket."
**Related:** SELinux, LSM, aa-status, profile

### Landlock
**Meaning:** An unprivileged Linux LSM that lets a process restrict its own future file and network access without root.
**Usage:** "The sandbox drops into a Landlock ruleset as a last step before running untrusted input."
**Related:** LSM, seccomp, sandboxing

### LSM (Linux Security Module)
**Meaning:** The kernel framework that security modules hook into to make access decisions. SELinux, AppArmor, Smack and Landlock are all modules on it.
**Usage:** "The kernel stack only allows one major LSM at boot, which is why the profile had no effect."
**Related:** SELinux, AppArmor, security hook, kernel

### systemd
**Meaning:** The PID 1 service manager on most Linux distributions. It manages units, dependencies, cgroups, logging and watchdog supervision.
**Usage:** "systemd restarts the unit after 5 seconds because Restart=on-failure is set."
**Related:** unit file, journald, cgroup, watchdog

### Unit file
**Meaning:** An ini-style description of a managed resource (service, socket, timer, mount, slice) with its dependencies and execution directives.
**Usage:** "The unit file sets MemoryMax and CPUQuota, so systemd enforces them through the cgroup."
**Related:** systemd, drop-in override, systemctl, slice unit

### Service unit (type=service)
**Meaning:** The unit type managing a long-running process or a oneshot job, with ExecStart, restart policy and sandboxing options.
**Usage:** "Type=notify means systemd waits for the daemon's readiness signal before starting dependents."
**Related:** ExecStart, Restart=, socket activation, systemd

### Target unit
**Meaning:** A grouping unit used to order and synchronize startup, replacing old runlevels. multi-user.target is the usual server goal.
**Usage:** "The service is WantedBy=multi-user.target, so it starts with the rest of the normal boot."
**Related:** Wants=, Requires=, systemd, ordering

### Socket activation
**Meaning:** systemd creates the listening socket and passes it to the daemon on first connection. Lets services start lazily and survive restarts without dropping connections.
**Usage:** "With socket activation the daemon can be upgraded without a single refused connection."
**Related:** socket unit, service unit, LISTEN_FDS, systemd

### systemd timer
**Meaning:** A unit that triggers another unit on a monotonic or calendar schedule, replacing cron with logging and dependency support.
**Usage:** "The backup timer runs nightly at 02:15 and the oneshot stays active until it finishes."
**Related:** cron, OnCalendar=, oneshot unit, timer

### Drop-in override
**Meaning:** An extra fragment in the unit's .d directory merging settings into the base unit, without editing the package's file.
**Usage:** "We add a drop-in to raise MemoryMax and keep the distro's unit file untouched."
**Related:** systemctl daemon-reload, unit file, override.conf

### Cron / crontab
**Meaning:** The classic scheduler that runs a command on a minute-hour-day schedule, either per user or system-wide in /etc/cron.d.
**Usage:** "The job was in the user crontab, so nobody saw it in the deployment manifest."
**Related:** systemd timer, at, periodic job

### journald
**Meaning:** systemd's logging daemon collecting structured logs from units, the kernel ring buffer and syslog. Messages carry priority, unit, PID and other fields.
**Usage:** "journald rotated the logs out, so we raised SystemMaxUse on the host."
**Related:** journalctl, rsyslog, structured log, SystemMaxUse

### journalctl
**Meaning:** The journal query tool, filtering by unit, time window, priority or field and printing in short or json format.
**Usage:** "journalctl -u payments -o json --since '10 min ago' piped straight into the log collector."
**Related:** journald, -u unit filter, json log, dmesg

### sysctl
**Meaning:** The runtime interface for kernel tunables in /proc/sys, set with the sysctl command (sysctl -w) or persisted in sysctl.d files.
**Usage:** "We ship the tuning as a file in /etc/sysctl.d so it survives reboots."
**Related:** /proc/sys, sysctl.d, kernel tuning

### /proc/sys
**Meaning:** The procfs tree exposing writable kernel parameters, grouped by subsystem: net, vm, fs, kernel.
**Usage:** "The setting is under /proc/sys/vm, not under sys; that is why the watcher missed it."
**Related:** sysctl, procfs, kernel tuning

### vm.swappiness
**Meaning:** Kernel tendency to swap out anonymous pages instead of dropping file cache. Typical servers run low single digits or zero when swap is emergency-only.
**Usage:** "We set swappiness to 10 so the database keeps its cache instead of swapping actively used pages."
**Related:** swap, kswapd, page reclaim

### vm.overcommit_memory
**Meaning:** Policy for allocating virtual memory: 0 heuristic, 1 always overcommit, 2 strict based on overcommit_ratio. Redis needs 1 when forking for snapshots.
**Usage:** "Set vm.overcommit_memory to 1, otherwise the background save fork can fail under memory pressure."
**Related:** commit limit, fork, virtual memory, OOM

### vm.dirty_ratio / vm.dirty_background_ratio
**Meaning:** Thresholds, as a percentage of RAM, at which dirty pages are flushed in the background and at which writers block. Tuned for large disk arrays.
**Usage:** "The 40 GB write stalled every few seconds until we lowered dirty_background_ratio."
**Related:** page cache, writeback, pdflush, sysctl

### Transparent huge pages (THP)
**Meaning:** Kernel memory feature that promotes anonymous memory to 2 MB huge pages automatically. Can hurt latency-sensitive workloads through compaction stalls.
**Usage:** "Redis docs say to disable THP, so the node profile writes never to the enabled file."
**Related:** HugeTLB, compaction, defrag, memory latency

### HugeTLB
**Meaning:** Explicitly reserved huge pages configured per node and sized by the hugetlb cgroup controller, used by databases and DPDK.
**Usage:** "The database wouldn't start until we reserved 8 GB of hugepages on the node."
**Related:** THP, hugetlb cgroup, nr_hugepages

### OOM killer
**Meaning:** The kernel routine choosing a process to sacrifice when memory cannot be reclaimed. It scores candidates and kills the worst offender.
**Usage:** "The OOM killer took the stats collector, and the exit code was 137."
**Related:** oom_score, cgroup OOM, exit 137, memory.max

### oom_score_adj
**Meaning:** Per-process bias from -1000 (never kill) to 1000 (kill first). Daemons set it to protect themselves.
**Usage:** "The database sets oom_score_adj to -500 so it outlives the monitoring agent."
**Related:** OOM killer, oom_score, protective bias

### cgroup OOM
**Meaning:** Memory exhaustion inside a limited cgroup, reported as an out-of-memory event with a distinct kernel message. Kubernetes surfaces this as reason OOMKilled.
**Usage:** "The pod was OOMKilled even though the node had free memory, because its limit was hit."
**Related:** memory.max, OOM killer, container memory limit, exit code 137

### File descriptor (fd)
**Meaning:** A small integer handle to an open file, socket, pipe or event object. There is a per-process and a system-wide limit.
**Usage:** "The service leaked a socket per request until it hit the fd limit and stopped accepting connections."
**Related:** RLIMIT_NOFILE, close-on-exec, /proc/<pid>/fd, ulimit

### RLIMIT_NOFILE (ulimit -n)
**Meaning:** The per-process cap on open file descriptors. Modern services usually need a raise well above the old 1024 default.
**Usage:** "We raised ulimit -n to 65535 in the unit because the proxy alone needs 20k connections."
**Related:** file descriptor, limits.conf, systemd LimitNOFILE, EMFILE

### epoll
**Meaning:** Linux's scalable event notification interface: one fd holds interest sets and readiness for many sockets. The basis of most high-concurrency network servers.
**Usage:** "The server is a single thread with epoll waiting on ten thousand sockets."
**Related:** select, kqueue, io_uring, event loop

### io_uring
**Meaning:** A submission and completion ring pair for asynchronous syscalls without per-operation context switches, covering reads, writes, sockets and more.
**Usage:** "Switching the storage engine to io_uring cut syscall overhead noticeably at high queue depth."
**Related:** epoll, asynchronous I/O, submission queue, kernel versions

### inotify
**Meaning:** Kernel file change notification for directories and files. Watch descriptors are limited, so large trees scale badly.
**Usage:** "The dev watcher ran out of inotify watches and silently stopped reloading."
**Related:** fsnotify, fanotify, watch descriptor, file watcher

### Page cache
**Meaning:** The kernel's memory of file contents, making repeated reads come from RAM. Occupied cache is reclaimable memory, not a leak.
**Usage:** "Free memory looks low but it is all page cache and can be reclaimed on demand."
**Related:** buffer cache, reclaim, vm.dirty_ratio, OOM killer

### Writeback
**Meaning:** The background flushing of dirty pages to storage, driven by thresholds and a periodic flusher. It is where unexplained write latency spikes usually come from.
**Usage:** "The 300 ms latency spikes correlate with writeback starting on that volume."
**Related:** dirty pages, vm.dirty_ratio, fsync, kswapd

### I/O scheduler (mq-deadline, kyber, none)
**Meaning:** Kernel block-layer policy ordering and merging requests per device. almost all NVMe and virtio devices are best served by none.
**Usage:** "We set the database volume's scheduler to none because it does its own ordering."
**Related:** blk-mq, queue depth, block device, iostat

### SLUB allocator
**Meaning:** The kernel's slab allocator for frequently used fixed-size objects, tunable for debugging red zones and poisoning.
**Usage:** "slabtop showed dentry caches growing until we lowered vfs_cache_pressure."
**Related:** slabtop, kmem, dentry cache, memory footprint

### NUMA
**Meaning:** Non-uniform memory access topology: memory is faster for a CPU on the same node. Pinning workloads cross-node gives unpredictable latency.
**Usage:** "The NUMA-aware scheduler cut cross-node traffic, and numactl confirmed the pinning."
**Related:** numactl, memory node, locality, cpuset

### zram
**Meaning:** A compressed RAM-backed swap device. Common on memory-tight machines to get more effective swap without a disk.
**Usage:** "zram swap absorbed the spike instead of triggering the OOM killer."
**Related:** swap, swapiness, compressed memory, zswap

### swap
**Meaning:** Paged-out anonymous memory stored on disk or a swap device. On servers it is often kept small as a pressure buffer.
**Usage:** "Without any swap the kernel cannot page out cold pages and OOMs early."
**Related:** vm.swappiness, zram, kswapd, memory pressure

### dmesg
**Meaning:** The kernel ring buffer display. OOM kills, hardware errors, dropped packets and filesystem errors are recorded there.
**Usage:** "dmesg showed a soft lockup on CPU 3 right before the node stopped responding."
**Related:** journald, ring buffer, OOM killer, log level

### Kernel module
**Meaning:** Loadable kernel code adding a driver or subsystem at runtime, managed with modprobe and lsmod.
**Usage:** "The nf_conntrack module wasn't loaded, so the firewall rule did nothing."
**Related:** modprobe, lsmod, module dependency, parameters

### DKMS (Dynamic Kernel Module Support)
**Meaning:** A framework that rebuilds out-of-tree modules automatically whenever the kernel is upgraded.
**Usage:** "The NIC driver is built by DKMS, so a kernel bump does not break the interface."
**Related:** out-of-tree driver, module, kernel upgrade

### kexec / livepatch
**Meaning:** kexec boots a replacement kernel directly, skipping firmware; livepatch fixes running kernels without rebooting the node.
**Usage:** "A livepatch covers the security fix now and we reboot everyone at the maintenance window."
**Related:** kernel hotfix, reboot, kernel module, uptime

### Memory overcommit
**Meaning:** The kernel's policy for allocating more virtual memory than available physical RAM, relying on workloads not using their full allocation simultaneously.
**Usage:** "We set vm.overcommit_memory to 1 so Redis can fork for snapshots without running out of memory."
**Related:** vm.overcommit_memory, OOM killer, overcommit ratio

### initramfs (dracut)
**Meaning:** The temporary root filesystem used early at boot to load the modules and storage needed to mount the real root.
**Usage:** "We had to rebuild the initramfs after adding the storage driver or the server would not boot."
**Related:** boot, kernel parameters, root filesystem, mkinitcpio

### Package manager (apt, dnf, apk)
**Meaning:** The distro tool resolving dependencies, signing trust and installing, upgrading and removing software packages.
**Usage:** "We pin the version in the package manager and let unattended-upgrades apply security fixes."
**Related:** repository, dependency resolution, dpkg, rpm

### Package repository
**Meaning:** A hosted index of packages with metadata and signatures that a package manager trusts and reads.
**Usage:** "The install failed because the internal mirror was missing the newest metadata."
**Related:** mirror, metadata index, GPG signing, package manager

### GPG signing / keyring
**Meaning:** Repository metadata and packages are signed and verified against local trusted keys, guarding against tampering and typosquatting.
**Usage:** "The repo add failed until we imported its signing key."
**Related:** package repository, trust, apt-key, rpm --import

### Version pinning (apt pinning)
**Meaning:** Rules that force a package or dependency to a specific version, preventing an upgrade to a version with known breakage.
**Usage:** "We pinned the runtime to the current minor because the next feature release breaks the plugin API."
**Related:** dependency, held package, reproducible builds, upgrade risk

### Immutable OS (ostree, image-based)
**Meaning:** A host filesystem delivered as versioned read-only images with atomic switches, instead of in-place package updates. Configuration moves to overlay or cloud-init.
**Usage:** "The nodes run an image-based OS so rollback is just selecting the previous deployment."
**Related:** southboot, atomic upgrade, cloud-init, container-Optimized OS

### KSM (Kernel Samepage Merging)
**Meaning:** Deduplicates identical anonymous pages across processes, commonly used with many similar VMs. Costs CPU to scan.
**Usage:** "KSM was enabled to squeeze more guests onto the host at the price of scanning overhead."
**Related:** deduplication, memory overcommit, virtio, page merging

### cpuset / CPU pinning
**Meaning:** Cgroup attribute restricting processes to specific CPUs and memory nodes, used for latency-sensitive workloads.
**Usage:** "We pinned the telemetry collector to a dedicated cpuset so the busy loop cannot preempt it."
**Related:** NUMA, cpuaffinity, taskset, isolation

### nice / ionice
**Meaning:** Priority hints for CPU scheduling and I/O scheduling. Neither is a hard limit; both only matter under contention.
**Usage:** "Lowest ionice keeps the indexer from starving the backup stream."
**Related:** CFS, priority, blk-iocost, scheduler
