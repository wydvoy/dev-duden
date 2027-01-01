# Linux Internals

### Namespace (ns)
**Meaning:** A kernel feature that gives a process its own view of a resource class, such as process IDs, network interfaces or mount points. Namespaces are the isolation half of containerization.
**Usage:** "Each container gets its own network namespace, which is why it sees only its own interfaces."
**Related:** cgroup, chroot, container runtime, unshare
**Plain:** An operating system feature giving a running program its own private view of something, like process numbers, network connections or folders. Namespaces provide the separation part of containers (packaged, isolated apps).
**Simple:** Each hotel room has its own phone with extension 1, so guests think they have the only phone.

### PID namespace
**Meaning:** Isolates the process ID space so processes inside see a private numbering starting at 1. A process in a child PID namespace cannot see or signal processes outside it.
**Usage:** "The entrypoint is PID 1 inside the namespace, so it must reap zombies or the pod hangs."
**Related:** Namespace, init reaping, zombie process, nsenter
**Plain:** Gives a group of programs its own numbering of running programs, starting at 1. Programs inside cannot see or signal programs outside it.
**Simple:** In each classroom, roll call starts at number 1, and students can't hand notes to other classrooms.

### Network namespace
**Meaning:** Gives a process its own interfaces, routing table, firewall rules and sockets. Two namespaces are joined with a veth pair.
**Usage:** "We moved eth1 into the container's netns and gave it a default route."
**Related:** veth pair, Linux bridge, Namespace, ip netns
**Plain:** Gives programs their own network connections, routes, firewall rules and open connections. Two of these are linked with a virtual cable pair.
**Simple:** Two apartments each have their own internet router, joined only by a single cable run between them.

### Mount namespace
**Meaning:** Isolates the mount table so a process can mount and unmount filesystems without affecting the host. Container root filesystems are built with it.
**Usage:** "The bind mounts are set up inside a private mount namespace and then pivoted."
**Related:** pivot_root, chroot, bind mount, Namespace
**Plain:** Gives programs their own list of attached drives and folders, so they can attach or detach them without affecting the rest of the computer. Containers build their main folder tree this way.
**Simple:** You rearrange shelves in your own bedroom closet, and nobody else in the house notices any change.

### UTS namespace
**Meaning:** Isolates the hostname and NIS domain name. Containers usually get a UTS namespace just to have their own hostname.
**Usage:** "Setting the hostname needs a UTS namespace, otherwise you rename the node."
**Related:** Namespace, hostname, IPC namespace
**Plain:** Gives programs their own computer name (and an old network domain name). Containers usually get one just to have their own name.
**Simple:** Kids at a sleepover put up their own name sign on the tent, without renaming the whole house.

### IPC namespace
**Meaning:** Isolates System V IPC objects and POSIX message queues. Shared memory segments from one namespace are invisible in another.
**Usage:** "Two containers sharing an IPC namespace can share SysV shared memory."
**Related:** shared memory, /dev/shm, Namespace, POSIX mqueue
**Plain:** Separates the shared message boxes and shared memory programs use to talk to each other, so ones in one group are invisible to another.
**Simple:** Two offices each have a shared whiteboard; notes on one board can't be seen from the other office.

### User namespace
**Meaning:** Maps a range of UID/GIDs inside to different UIDs outside, letting an unprivileged user appear as root. Foundation of rootless containers.
**Usage:** "The container thinks it is root, but the user namespace maps it to an unprivileged host user."
**Related:** rootless container, subordinate UID, uid_map, Namespace
**Plain:** Maps user identities inside to different ones outside, so a normal user can appear as the all-powerful admin inside. This makes containers possible without real admin rights.
**Simple:** A kid is "king" in a pretend castle game, but outside the game they still can't change the house rules.

### cgroup namespace
**Meaning:** Virtualizes the view of /proc/self/cgroup so a process sees a cgroup rooted at its own node. Prevents leaking host cgroup paths into containers.
**Usage:** "Without the cgroup namespace the container reads the host's full cgroup path."
**Related:** cgroup v2, Namespace, /proc/self/cgroup
**Plain:** Changes what a program sees when it looks up its own resource group, so the group appears to be the top. This hides the computer's real group layout from containers.
**Simple:** A store branch's map shows itself as headquarters, so staff never see the company's full office chart.

### Time namespace
**Meaning:** Lets a container offset its CLOCK_MONOTONIC and CLOCK_BOOTTIME clocks, so restored checkpointed processes see time as frozen.
**Usage:** "The time namespace keeps the monotonic clock consistent after a checkpoint restore."
**Related:** Namespace, CRIU checkpoint, CLOCK_MONOTONIC
**Plain:** Lets a container shift certain internal clocks, so programs paused and restored later see time as if it never jumped.
**Simple:** You pause a board game overnight and set the game timer back, so the next morning the turn clock continues smoothly.

### cgroup (control group)
**Meaning:** Kernel mechanism that groups processes and accounts or limits their CPU, memory, I/O and PID usage. Cgroups do the limiting half of containers.
**Usage:** "The container is in its own cgroup, so it cannot use more than 2 cores."
**Related:** Namespace, cgroup v2, resource limit, OOM killer
**Plain:** An operating system feature that groups programs and tracks or caps their processor, memory, disk and process use. These provide the limiting part of containers.
**Simple:** Siblings share one allowance jar, and together they can't spend more than the jar holds.

### cgroup v1
**Meaning:** The original cgroup interface with a separate hierarchy per controller, mounted under /sys/fs/cgroup/<controller>. Prone to inconsistent delegation and conflicting limits.
**Usage:** "On v1 the CPU and memory limits live in two different trees, which makes delegation painful."
**Related:** cgroup v2, cpu.shares, memory.limit_in_bytes
**Plain:** The original version of resource groups, with a separate tree for each kind of resource. This could lead to messy handoffs and clashing limits.
**Simple:** Your family keeps one chore chart for money and a different one for screen time, and the two rarely match.

### cgroup v2 (unified hierarchy)
**Meaning:** A single unified hierarchy where every controller is attached to one tree. Modern distros and Kubernetes default to it.
**Usage:** "We moved to cgroup v2 so memory.high and PSI are available in one place."
**Related:** cgroup v1, PSI (pressure stall), systemd slices
**Plain:** The newer version of resource groups, where all kinds of resource limits hang off one single tree. Current systems use it by default.
**Simple:** One family chart now shows each kid's allowance, screen time and chores in a single place.

### cgroup controller
**Meaning:** A module that enforces a resource dimension, such as cpu, memory, io, pids, cpuset or hugetlb. A controller must be enabled in the parent to be usable in children.
**Usage:** "The pids controller is not enabled on the root cgroup, so the fork bomb limit is ignored."
**Related:** cgroup v2, delegation, pids.max
**Plain:** A module that enforces limits on one kind of resource, such as processor, memory or disk use. It must be switched on in a parent group before child groups can use it.
**Simple:** Parents must turn on the screen-time setting for the family account before any kid's profile can use time limits.

### cpu.max (CPU quota)
**Meaning:** cgroup v2 file setting the bandwidth: a quota per period in microseconds, e.g. 50000 100000 for half a core. Results in CFS throttling when the quota is exhausted.
**Usage:** "cpu.max is 100000 100000, so the container gets exactly one core."
**Related:** CFS throttling, CPU request, cpu.weight
**Plain:** A setting that gives a group of programs a fixed amount of processor time in each short time window. Once that amount is used up, the group is paused until the next window.
**Simple:** A kid gets thirty minutes of game time each hour; once it's used, the console locks until the next hour starts.

### cpu.weight
**Meaning:** Relative CPU share used when the CPU is contended, replacing v1's cpu.shares. Value range 1 to 10000 with 100 as default.
**Usage:** "Bumping cpu.weight only matters when the node is saturated; it does not cap anything."
**Related:** cpu.max, cpu.shares, CFS
**Plain:** A relative share of processor time used only when groups compete for it; a higher number gets a bigger slice. It replaces an older share setting.
**Simple:** Two kids split a pizza only when both are hungry; the one with the bigger ticket gets more slices.

### memory.max
**Meaning:** Hard memory limit of a cgroup v2 group. Exceeding it triggers reclaim, then the OOM killer for the group.
**Usage:** "The process got killed at exactly memory.max, which is why the exit code is 137."
**Related:** memory.high, OOM killer, memory.current
**Plain:** The hard memory cap for a group of programs. Going over first makes the system try to free memory, then a killer stops programs in the group.
**Simple:** A full backpack: first you toss out wrappers to make room; if still over, something important gets thrown out.

### memory.high
**Meaning:** Soft throttle threshold: above it the kernel applies reclaim pressure instead of killing the process. Buys headroom and smooths bursts.
**Usage:** "We set memory.high below memory.max so bursty pods slow down before they get killed."
**Related:** memory.max, reclaim, cgroup v2
**Plain:** A soft memory threshold. Above it, the system pushes the group to free memory and slows it down rather than killing it, which smooths out bursts.
**Simple:** Over the weight line, a delivery van slows down and drops extra boxes rather than being stopped.

### pids.max
**Meaning:** Limits the number of processes and threads in a cgroup. Stops fork bombs from taking the node down.
**Usage:** "pids.max is 512, so the runaway worker hits EAGAIN on fork instead of starving the host."
**Related:** cgroup controller, fork bomb, RLIMIT_NPROC
**Plain:** Caps how many programs and threads (parallel tasks) a group may run, so one runaway program copying itself can't take down the machine.
**Simple:** A party allows fifty guests, so even if each guest calls friends who call more friends, the door closes at fifty.

### io.max
**Meaning:** Per-device bandwidth and IOPS limit on read/write for a cgroup. The v2 replacement for blkio throttling.
**Usage:** "io.max is 8M on the data volume; the backup job was starving the database otherwise."
**Related:** io.weight, block device, throttling
**Plain:** Caps how fast a group of programs may read from and write to each disk, by amount of data and number of operations. It replaces an older disk speed limit.
**Simple:** A water fountain allows each kid a set number of sips and only so much water per minute.

### Capability (cap)
**Meaning:** A fine-grained privilege bit that can be granted instead of full root, such as CAP_NET_BIND_SERVICE or CAP_SYS_TIME. Processes should keep the smallest set that works.
**Usage:** "The binary only needs CAP_NET_BIND_SERVICE to bind port 443, so drop everything else."
**Related:** CAP_SYS_ADMIN, Linux capability, privileged container, setcap
**Plain:** A small, specific privilege that can be given to a program instead of full admin power, such as using low network ports or setting the clock. Programs should keep only the ones they need.
**Simple:** A hotel cleaner gets a key that opens room doors, not the safe or the office.

### CAP_SYS_ADMIN
**Meaning:** The catch-all administrative capability covering mount, namespace creation, ioctls and more. Often called the new root.
**Usage:** "They added CAP_SYS_ADMIN for the fuse mount and effectively gave the container root."
**Related:** privileged container, mount, Linux capability, seccomp
**Plain:** A broad admin privilege covering many tasks, like attaching drives and creating isolated spaces. It grants so much that people call it almost full admin power.
**Simple:** A "miscellaneous" key that turns out to open nearly every door in the building.

### Ambient capability
**Meaning:** A capability preserved across exec of a non-privileged binary, set via the ambient set. Lets you grant a subset without file capabilities.
**Usage:** "We set ambient CAP_NET_RAW on the unit so tcpdump works as a plain user."
**Related:** inheritable set, file capability, Linux capability
**Plain:** A privilege that stays with a program even when it starts another ordinary program. It lets you pass on a few privileges without tagging the program file itself.
**Simple:** A visitor's badge stays clipped on when they walk into the next building, so they keep the same access.

### File capability (setcap)
**Meaning:** Privileges attached to an executable rather than a user, read from the security.capability extended attribute.
**Usage:** "setcap cap_net_bind_service=+ep on the binary removes the need to run as root."
**Related:** getcap, extended attribute, Linux capability
**Plain:** Privileges attached to a program file itself rather than to a user, stored as hidden extra information on the file.
**Simple:** A forklift carries a sticker allowing it into the warehouse, whoever happens to drive it.

### setuid bit
**Meaning:** Marks an executable to run with the file owner's UID. The classic Unix privilege escalation primitive and a frequent audit finding.
**Usage:** "The setuid root helper is a textbook privilege escalation path if it trusts its arguments."
**Related:** Linux capability, privilege escalation, chmod
**Plain:** A mark on a program file that makes it run as the file's owner rather than the person starting it. It is a classic way to gain extra powers and is often flagged in security reviews.
**Simple:** Any customer pressing the vending machine's special button gets the manager's keys for that one task.

### seccomp (secure computing mode)
**Meaning:** A Linux facility to filter which system calls a process may make. Filters are compiled and installed once, and a blocked call can return an error, trap or kill.
**Usage:** "The profile blocks unshare and all 32-bit syscalls, so the pod cannot escape that way."
**Related:** seccomp-bpf, syscall filtering, OCI runtime-spec, LSM
**Plain:** A Linux feature that filters which requests (system calls) a program may make to the operating system. A blocked request can return an error, alert the system, or end the program.
**Simple:** A kid's tablet only allows certain apps; tapping a blocked one shows a warning or shuts the tablet down.

### seccomp-bpf filter
**Meaning:** A BPF program evaluated per syscall deciding allow, errno, trace or kill. The default Docker profile is a well-known deny list.
**Usage:** "Adding a new syscall for the .NET runtime meant amending the seccomp-bpf filter."
**Related:** seccomp, BPF, syscall, SCMP_ACT_ERRNO
**Plain:** A small program checked on every request a program makes to the operating system, deciding to allow it, return an error, watch it or kill the program. Docker ships a well-known default list.
**Simple:** A bouncer checks every guest against a list: let in, turn away, follow around, or throw out.

### SELinux
**Meaning:** A mandatory access control system labelling processes and files with types and enforcing an allow policy between them. Even root can be denied.
**Usage:** "The service failed to read the log dir because the file had the wrong SELinux label."
**Related:** AppArmor, LSM, context label, permissive mode
**Plain:** SELinux gives running programs and files security labels. Linux checks rules for those labels before allowing access, even when ordinary file permissions would allow it.
**Simple:** A web server tries to read payroll data. Its web server label lacks permission to read files marked as payroll, so Linux blocks it.

### AppArmor
**Meaning:** A path-based mandatory access control system, simpler than SELinux, configured through per-program profiles. Default on Debian-family systems.
**Usage:** "We shipped an AppArmor profile that lets the daemon touch only its own config and socket."
**Related:** SELinux, LSM, aa-status, profile
**Plain:** A security system that limits what each program can do based on file locations, using a rule profile per program. Simpler than SELinux, and default on Debian-related systems.
**Simple:** A babysitter's note says the kid may open the toy box and fridge, but not the medicine cabinet.

### Landlock
**Meaning:** An unprivileged Linux LSM that lets a process restrict its own future file and network access without root.
**Usage:** "The sandbox drops into a Landlock ruleset as a last step before running untrusted input."
**Related:** LSM, seccomp, sandboxing
**Plain:** A Linux security feature that lets a program limit its own future access to files and network, without needing admin rights.
**Simple:** Before starting homework, a student hands over their phone and locks the game drawer themselves.

### LSM (Linux Security Module)
**Meaning:** The kernel framework that security modules hook into to make access decisions. SELinux, AppArmor, Smack and Landlock are all modules on it.
**Usage:** "The kernel stack only allows one major LSM at boot, which is why the profile had no effect."
**Related:** SELinux, AppArmor, security hook, kernel
**Plain:** The framework inside Linux where security add-ons plug in to approve or deny access. SELinux, AppArmor, Smack and Landlock all build on it.
**Simple:** Every door in a building has the same badge-reader slot, and different security companies can plug in their own readers.

### systemd
**Meaning:** The PID 1 service manager on most Linux distributions. It manages units, dependencies, cgroups, logging and watchdog supervision.
**Usage:** "systemd restarts the unit after 5 seconds because Restart=on-failure is set."
**Related:** unit file, journald, cgroup, watchdog
**Plain:** The first program started on most Linux systems, which manages services, their startup order, resource groups, logs and checks that they keep running.
**Simple:** A stage manager starts each act in order, tracks every actor, keeps a log, and calls for help if someone freezes.

### Unit file
**Meaning:** An ini-style description of a managed resource (service, socket, timer, mount, slice) with its dependencies and execution directives.
**Usage:** "The unit file sets MemoryMax and CPUQuota, so systemd enforces them through the cgroup."
**Related:** systemd, drop-in override, systemctl, slice unit
**Plain:** A simple settings file describing something to manage, like a service, timer or drive, plus what it depends on and how to run it.
**Simple:** A recipe card lists the dish, what must be cooked first, and how to cook it.

### Service unit (type=service)
**Meaning:** The unit type managing a long-running process or a oneshot job, with ExecStart, restart policy and sandboxing options.
**Usage:** "Type=notify means systemd waits for the daemon's readiness signal before starting dependents."
**Related:** ExecStart, Restart=, socket activation, systemd
**Plain:** The kind of settings file that manages a long-running program or a one-time job, saying what to start, when to restart it, and what limits to place on it.
**Simple:** A note for the night guard: start the heater, restart it if it stops, and keep it out of the storage room.

### Target unit
**Meaning:** A grouping unit used to order and synchronize startup, replacing old runlevels. multi-user.target is the usual server goal.
**Usage:** "The service is WantedBy=multi-user.target, so it starts with the rest of the normal boot."
**Related:** Wants=, Requires=, systemd, ordering
**Plain:** A grouping point used to order and coordinate startup, replacing older numbered startup levels. A normal multi-user server mode is the usual goal.
**Simple:** A school's "ready for class" moment arrives only once lights, heating and doors are all done.

### Socket activation
**Meaning:** systemd creates the listening socket and passes it to the daemon on first connection. Lets services start lazily and survive restarts without dropping connections.
**Usage:** "With socket activation the daemon can be upgraded without a single refused connection."
**Related:** socket unit, service unit, LISTEN_FDS, systemd
**Plain:** The service manager opens the listening connection point itself and hands it to the program when the first visitor arrives. Services can start only when needed and restart without losing waiting visitors.
**Simple:** A receptionist answers the door and calls the doctor in only when a patient arrives; patients wait in the lobby during breaks.

### systemd timer
**Meaning:** A unit that triggers another unit on a monotonic or calendar schedule, replacing cron with logging and dependency support.
**Usage:** "The backup timer runs nightly at 02:15 and the oneshot stays active until it finishes."
**Related:** cron, OnCalendar=, oneshot unit, timer
**Plain:** A setting that starts another managed task on a schedule, either a set time after an event or on calendar dates. It replaces the older cron scheduler and adds logging and dependencies.
**Simple:** An alarm turns on the coffee maker at seven every weekday, and notes in a diary whether it worked.

### Drop-in override
**Meaning:** An extra fragment in the unit's .d directory merging settings into the base unit, without editing the package's file.
**Usage:** "We add a drop-in to raise MemoryMax and keep the distro's unit file untouched."
**Related:** systemctl daemon-reload, unit file, override.conf
**Plain:** An extra small settings file placed in a special folder next to a service's settings, merging changes in without editing the original file.
**Simple:** A sticky note on a recipe saying "use oat milk," without rewriting the printed recipe.

### Cron / crontab
**Meaning:** The classic scheduler that runs a command on a minute-hour-day schedule, either per user or system-wide in /etc/cron.d.
**Usage:** "The job was in the user crontab, so nobody saw it in the deployment manifest."
**Related:** systemd timer, at, periodic job
**Plain:** The classic scheduler that runs a command at set minutes, hours or days, either per user or for the whole system.
**Simple:** A garden sprinkler set to water the lawn every morning at six.

### journald
**Meaning:** systemd's logging daemon collecting structured logs from units, the kernel ring buffer and syslog. Messages carry priority, unit, PID and other fields.
**Usage:** "journald rotated the logs out, so we raised SystemMaxUse on the host."
**Related:** journalctl, rsyslog, structured log, SystemMaxUse
**Plain:** The logging program that collects messages from services, the operating system core and older log senders. Each message carries labels like importance, source service and process number.
**Simple:** A school office collects every note from every classroom, stamping each with urgency, room number and sender.

### journalctl
**Meaning:** The journal query tool, filtering by unit, time window, priority or field and printing in short or json format.
**Usage:** "journalctl -u payments -o json --since '10 min ago' piped straight into the log collector."
**Related:** journald, -u unit filter, json log, dmesg
**Plain:** The tool for searching the collected log, filtering by service, time range, importance or other labels, and printing in short or structured form.
**Simple:** Searching a phone's call history for only missed calls from Mom last week.

### sysctl
**Meaning:** The runtime interface for kernel tunables in /proc/sys, set with the sysctl command (sysctl -w) or persisted in sysctl.d files.
**Usage:** "We ship the tuning as a file in /etc/sysctl.d so it survives reboots."
**Related:** /proc/sys, sysctl.d, kernel tuning
**Plain:** The way to view and change operating system core settings while it runs, either with a command or by saving them in settings files so they apply after reboot.
**Simple:** Adjusting a thermostat now, or programming it so the setting comes back after a power cut.

### /proc/sys
**Meaning:** The procfs tree exposing writable kernel parameters, grouped by subsystem: net, vm, fs, kernel.
**Usage:** "The setting is under /proc/sys/vm, not under sys; that is why the watcher missed it."
**Related:** sysctl, procfs, kernel tuning
**Plain:** A special folder of files that show and let you change operating system core settings, grouped into areas like networking, memory, files and the core itself.
**Simple:** A fuse box with labeled switches for kitchen, bedrooms and garage that you can flip directly.

### vm.swappiness
**Meaning:** Kernel tendency to swap out anonymous pages instead of dropping file cache. Typical servers run low single digits or zero when swap is emergency-only.
**Usage:** "We set swappiness to 10 so the database keeps its cache instead of swapping actively used pages."
**Related:** swap, kswapd, page reclaim
**Plain:** A setting for how readily the operating system moves idle program memory to disk instead of discarding cached file copies. Servers often set it very low or zero.
**Simple:** Your desk is full. You can box up old notes or toss spare photocopies. A dial sets which one you do first.

### vm.overcommit_memory
**Meaning:** Policy for allocating virtual memory: 0 heuristic, 1 always overcommit, 2 strict based on overcommit_ratio. Redis needs 1 when forking for snapshots.
**Usage:** "Set vm.overcommit_memory to 1, otherwise the background save fork can fail under memory pressure."
**Related:** commit limit, fork, virtual memory, OOM
**Plain:** A Linux setting that decides whether programs may reserve more memory than the machine has: guess sensibly, always allow, or refuse past a fixed limit. Some databases need "always allow" to copy themselves for backups.
**Simple:** A theater sells more tickets than seats, betting not everyone shows up. One setting says sell freely, another says stop at a strict count.

### vm.dirty_ratio / vm.dirty_background_ratio
**Meaning:** Thresholds, as a percentage of RAM, at which dirty pages are flushed in the background and at which writers block. Tuned for large disk arrays.
**Usage:** "The 40 GB write stalled every few seconds until we lowered dirty_background_ratio."
**Related:** page cache, writeback, pdflush, sysctl
**Plain:** Two Linux limits, set as a share of memory, for changed data not yet saved to disk. Past the first, saving starts quietly in the background; past the second, programs writing must wait.
**Simple:** Dirty dishes pile up. At a small pile, someone starts washing while you keep cooking. At a huge pile, you must stop cooking and wait.

### Transparent huge pages (THP)
**Meaning:** Kernel memory feature that promotes anonymous memory to 2 MB huge pages automatically. Can hurt latency-sensitive workloads through compaction stalls.
**Usage:** "Redis docs say to disable THP, so the node profile writes never to the enabled file."
**Related:** HugeTLB, compaction, defrag, memory latency
**Plain:** A Linux feature that automatically groups a program's memory into much larger chunks so it is tracked with less effort. Rearranging memory to make those chunks can cause sudden pauses that slow apps needing quick replies.
**Simple:** A librarian merges small boxes into big crates to track fewer items, but sometimes stops helping visitors while repacking shelves.

### HugeTLB
**Meaning:** Explicitly reserved huge pages configured per node and sized by the hugetlb cgroup controller, used by databases and DPDK.
**Usage:** "The database wouldn't start until we reserved 8 GB of hugepages on the node."
**Related:** THP, hugetlb cgroup, nr_hugepages
**Plain:** Large memory chunks that an administrator sets aside on purpose ahead of time, rather than ones the system creates automatically. Databases and fast networking tools use them, and limits control how much each group of programs gets.
**Simple:** Before a party, you reserve a whole long table for your group, instead of hoping enough small tables happen to be free together.

### OOM killer
**Meaning:** The kernel routine choosing a process to sacrifice when memory cannot be reclaimed. It scores candidates and kills the worst offender.
**Usage:** "The OOM killer took the stats collector, and the exit code was 137."
**Related:** oom_score, cgroup OOM, exit 137, memory.max
**Plain:** When a Linux machine runs out of memory and cannot free any up, the system scores running programs and forcibly stops the one judged the worst offender to save the rest.
**Simple:** A lifeboat is too heavy and sinking. The captain picks the heaviest crate hogging space and throws it overboard so the boat stays afloat.

### oom_score_adj
**Meaning:** Per-process bias from -1000 (never kill) to 1000 (kill first). Daemons set it to protect themselves.
**Usage:** "The database sets oom_score_adj to -500 so it outlives the monitoring agent."
**Related:** OOM killer, oom_score, protective bias
**Plain:** A per-program number from -1000 to 1000 that nudges which program Linux stops first when memory runs out. -1000 means never stop it, 1000 means stop it first.
**Simple:** Before a game of musical chairs, one player gets a pass to never sit out, and another agrees to leave first if chairs run short.

### cgroup OOM
**Meaning:** Memory exhaustion inside a limited cgroup, reported as an out-of-memory event with a distinct kernel message. Kubernetes surfaces this as reason OOMKilled.
**Usage:** "The pod was OOMKilled even though the node had free memory, because its limit was hit."
**Related:** memory.max, OOM killer, container memory limit, exit code 137
**Plain:** Linux can limit how much memory a group of programs uses. When the group needs more and cannot free enough, it can run out of memory even with space elsewhere on the machine.
**Simple:** Your app’s group hits its memory limit. Linux reports an out-of-memory event for that group while other apps still have room.

### File descriptor (fd)
**Meaning:** A small integer handle to an open file, socket, pipe or event object. There is a per-process and a system-wide limit.
**Usage:** "The service leaked a socket per request until it hit the fd limit and stopped accepting connections."
**Related:** RLIMIT_NOFILE, close-on-exec, /proc/<pid>/fd, ulimit
**Plain:** A small number a program receives when it opens a file, network connection or similar channel, then uses to refer to it. Each program and the whole system can only have so many open at once.
**Simple:** At a coat check you get ticket 7 and show it, not the jacket. When tickets run out, nobody else can check coats.

### RLIMIT_NOFILE (ulimit -n)
**Meaning:** The per-process cap on open file descriptors. Modern services usually need a raise well above the old 1024 default.
**Usage:** "We raised ulimit -n to 65535 in the unit because the proxy alone needs 20k connections."
**Related:** file descriptor, limits.conf, systemd LimitNOFILE, EMFILE
**Plain:** The limit on how many files and connections one program may have open at once. Busy modern services usually need it raised far above the old default of 1024.
**Simple:** A diner lets each waiter carry only a few order tickets. On a packed night, the manager lets them carry many more.

### epoll
**Meaning:** Linux's scalable event notification interface: one fd holds interest sets and readiness for many sockets. The basis of most high-concurrency network servers.
**Usage:** "The server is a single thread with epoll waiting on ten thousand sockets."
**Related:** select, kqueue, io_uring, event loop
**Plain:** A Linux feature letting one program watch many network connections at once and get told which ones are ready, instead of checking each in turn. Most servers handling huge numbers of users rely on it.
**Simple:** A receptionist watches a board where lights blink only for phone lines with callers waiting, instead of picking up every phone to check.

### io_uring
**Meaning:** A submission and completion ring pair for asynchronous syscalls without per-operation context switches, covering reads, writes, sockets and more.
**Usage:** "Switching the storage engine to io_uring cut syscall overhead noticeably at high queue depth."
**Related:** epoll, asynchronous I/O, submission queue, kernel versions
**Plain:** A Linux feature where a program drops requests like reading, writing or networking into a shared queue, and finished results appear in a second queue. This avoids costly back-and-forth with the system for every single request.
**Simple:** You fill a tray with orders and slide it to the kitchen. Finished dishes come back on another tray, instead of walking over for each plate.

### inotify
**Meaning:** Kernel file change notification for directories and files. Watch descriptors are limited, so large trees scale badly.
**Usage:** "The dev watcher ran out of inotify watches and silently stopped reloading."
**Related:** fsnotify, fanotify, watch descriptor, file watcher
**Plain:** A Linux feature that tells a program when watched files or folders change. Each watched item uses up one of a limited number of watch slots, so huge folder trees can run out.
**Simple:** You put a bell on each drawer so it rings when opened. With thousands of drawers, you run out of bells and some open silently.

### Page cache
**Meaning:** The kernel's memory of file contents, making repeated reads come from RAM. Occupied cache is reclaimable memory, not a leak.
**Usage:** "Free memory looks low but it is all page cache and can be reclaimed on demand."
**Related:** buffer cache, reclaim, vm.dirty_ratio, OOM killer
**Plain:** Linux keeps copies of recently read files in spare memory so reading them again is fast. This memory looks used but is handed back whenever programs need it, so it is not a leak.
**Simple:** You leave your favorite book on the desk instead of reshelving it. When you need desk space, you simply put it back.

### Writeback
**Meaning:** The background flushing of dirty pages to storage, driven by thresholds and a periodic flusher. It is where unexplained write latency spikes usually come from.
**Usage:** "The 300 ms latency spikes correlate with writeback starting on that volume."
**Related:** dirty pages, vm.dirty_ratio, fsync, kswapd
**Plain:** Linux saving changed data from memory to disk in the background, triggered by limits or regular timers. When it kicks in, writes can suddenly slow down, which often explains mysterious delays.
**Simple:** You jot notes on sticky notes, then periodically copy them into a notebook. While copying a big stack, you pause before writing new ones.

### I/O scheduler (mq-deadline, kyber, none)
**Meaning:** Kernel block-layer policy ordering and merging requests per device. almost all NVMe and virtio devices are best served by none.
**Usage:** "We set the database volume's scheduler to none because it does its own ordering."
**Related:** blk-mq, queue depth, block device, iostat
**Plain:** The rule Linux uses to order and combine requests to read from or write to a disk. Fast modern drives usually work best with "none", passing requests straight through without reordering.
**Simple:** A mail carrier sorts letters by street before delivering. With a teleporter, sorting only wastes time, so letters go out as they arrive.

### SLUB allocator
**Meaning:** The kernel's slab allocator for frequently used fixed-size objects, tunable for debugging red zones and poisoning.
**Usage:** "slabtop showed dentry caches growing until we lowered vfs_cache_pressure."
**Related:** slabtop, kmem, dentry cache, memory footprint
**Plain:** The part of Linux that hands out and reuses many small memory pieces of the same size for common internal objects. It can be set to add extra checks that help find memory bugs.
**Simple:** A kitchen keeps stacks of identical cups ready. Grabbing one is instant, and washed cups go right back on the stack.

### NUMA
**Meaning:** Non-uniform memory access topology: memory is faster for a CPU on the same node. Pinning workloads cross-node gives unpredictable latency.
**Usage:** "The NUMA-aware scheduler cut cross-node traffic, and numactl confirmed the pinning."
**Related:** numactl, memory node, locality, cpuset
**Plain:** A computer design where each processor has memory close to it that it reaches faster than memory near another processor. Programs placed far from their memory get slower, less predictable speed.
**Simple:** Two chefs share a kitchen. Grabbing spices from your own shelf is quick, but walking to the other chef's shelf takes longer.

### zram
**Meaning:** A compressed RAM-backed swap device. Common on memory-tight machines to get more effective swap without a disk.
**Usage:** "zram swap absorbed the spike instead of triggering the OOM killer."
**Related:** swap, swapiness, compressed memory, zswap
**Plain:** A Linux feature that squeezes rarely used memory into a compressed area inside memory itself, instead of moving it to disk. Machines with little memory use it to stretch what they have.
**Simple:** Your closet is full, so you vacuum-pack winter sweaters into flat bags and keep them in the same closet.

### swap
**Meaning:** Paged-out anonymous memory stored on disk or a swap device. On servers it is often kept small as a pressure buffer.
**Usage:** "Without any swap the kernel cannot page out cold pages and OOMs early."
**Related:** vm.swappiness, zram, kswapd, memory pressure
**Plain:** Space on disk where Linux moves memory that programs are not actively using, freeing real memory. Servers often keep only a small amount, as a cushion when memory gets tight.
**Simple:** Your desk is crowded, so you move papers you are not using into a drawer and pull them out again when needed.

### dmesg
**Meaning:** The kernel ring buffer display. OOM kills, hardware errors, dropped packets and filesystem errors are recorded there.
**Usage:** "dmesg showed a soft lockup on CPU 3 right before the node stopped responding."
**Related:** journald, ring buffer, OOM killer, log level
**Plain:** A command that shows the Linux core's own recent messages. Running out of memory, hardware errors, dropped network data and disk problems are recorded there.
**Simple:** A ship's logbook where the captain notes engine troubles and leaks. After something breaks, you read the latest pages to see what happened.

### Kernel module
**Meaning:** Loadable kernel code adding a driver or subsystem at runtime, managed with modprobe and lsmod.
**Usage:** "The nf_conntrack module wasn't loaded, so the firewall rule did nothing."
**Related:** modprobe, lsmod, module dependency, parameters
**Plain:** A piece of code that can be loaded into the core of Linux while it runs, adding support for a device or feature without restarting the machine.
**Simple:** You snap a new lens onto a camera without turning it off, and suddenly it can take wide-angle photos.

### DKMS (Dynamic Kernel Module Support)
**Meaning:** A framework that rebuilds out-of-tree modules automatically whenever the kernel is upgraded.
**Usage:** "The NIC driver is built by DKMS, so a kernel bump does not break the interface."
**Related:** out-of-tree driver, module, kernel upgrade
**Plain:** A tool that automatically rebuilds add-on drivers not included with Linux each time Linux itself is upgraded, so they keep working.
**Simple:** Every time your phone updates, a helper quietly reinstalls your favorite custom keyboard so it still works afterward.

### kexec / livepatch
**Meaning:** kexec boots a replacement kernel directly, skipping firmware; livepatch fixes running kernels without rebooting the node.
**Usage:** "A livepatch covers the security fix now and we reboot everyone at the maintenance window."
**Related:** kernel hotfix, reboot, kernel module, uptime
**Plain:** Two ways to update the core of Linux faster. kexec starts a new version directly, skipping the firmware startup steps; livepatch fixes the running version without restarting the machine at all.
**Simple:** A game restarts straight into its new version, skipping the console's logo and startup checks. Another fix patches a bug while you keep playing.

### Memory overcommit
**Meaning:** The kernel's policy for allocating more virtual memory than available physical RAM, relying on workloads not using their full allocation simultaneously.
**Usage:** "We set vm.overcommit_memory to 1 so Redis can fork for snapshots without running out of memory."
**Related:** vm.overcommit_memory, OOM killer, overcommit ratio
**Plain:** Linux promising programs more memory than the machine physically has, betting they will not all use their full share at the same time.
**Simple:** An airline sells a few more tickets than seats, expecting some passengers not to show up.

### initramfs (dracut)
**Meaning:** The temporary root filesystem used early at boot to load the modules and storage needed to mount the real root.
**Usage:** "We had to rebuild the initramfs after adding the storage driver or the server would not boot."
**Related:** boot, kernel parameters, root filesystem, mkinitcpio
**Plain:** A small temporary set of files loaded first when a Linux machine starts. It brings in the drivers needed to reach the main disk, then hands over to the real system.
**Simple:** A small key box by the door holds the key to the garage, where all the real tools are kept.

### Package manager (apt, dnf, apk)
**Meaning:** The distro tool resolving dependencies, signing trust and installing, upgrading and removing software packages.
**Usage:** "We pin the version in the package manager and let unattended-upgrades apply security fixes."
**Related:** repository, dependency resolution, dpkg, rpm
**Plain:** The tool on a Linux system that installs, upgrades and removes software. It fetches anything else the software needs and checks that each download comes from a trusted source.
**Simple:** Like an app store: tap install on a photo editor, and it also grabs the extra pieces the editor needs.

### Package repository
**Meaning:** A hosted index of packages with metadata and signatures that a package manager trusts and reads.
**Usage:** "The install failed because the internal mirror was missing the newest metadata."
**Related:** mirror, metadata index, GPG signing, package manager
**Plain:** An online collection of software packages with a list describing them and signatures proving where they came from. A package manager reads it to find and install software.
**Simple:** A store catalog lists every product with a seal of approval. You order only from the catalog, and items arrive with that seal.

### GPG signing / keyring
**Meaning:** Repository metadata and packages are signed and verified against local trusted keys, guarding against tampering and typosquatting.
**Usage:** "The repo add failed until we imported its signing key."
**Related:** package repository, trust, apt-key, rpm --import
**Plain:** Software and its listings are digitally signed, and your machine checks the signatures against a stored set of trusted keys. This catches downloads that were altered or that come from impostors.
**Simple:** A letter arrives with a wax seal. You compare it with the seal you know is real, and refuse letters whose seal does not match.

### Version pinning (apt pinning)
**Meaning:** Rules that force a package or dependency to a specific version, preventing an upgrade to a version with known breakage.
**Usage:** "We pinned the runtime to the current minor because the next feature release breaks the plugin API."
**Related:** dependency, held package, reproducible builds, upgrade risk
**Plain:** Rules that keep a package at one chosen version, so upgrades skip a newer version known to break things.
**Simple:** You turn off updates for one game because the newest version broke your saved levels, while other apps keep updating.

### Immutable OS (ostree, image-based)
**Meaning:** A host filesystem delivered as versioned read-only images with atomic switches, instead of in-place package updates. Configuration moves to overlay or cloud-init.
**Usage:** "The nodes run an image-based OS so rollback is just selecting the previous deployment."
**Related:** southboot, atomic upgrade, cloud-init, container-Optimized OS
**Plain:** An operating system installed as complete read-only snapshots that are swapped in one step, rather than updating individual programs in place. Going back means picking the previous snapshot; settings are kept separately.
**Simple:** Instead of repainting a room piece by piece, you swap in a whole new ready-made room. Don't like it? Swap the old room back.

### KSM (Kernel Samepage Merging)
**Meaning:** Deduplicates identical anonymous pages across processes, commonly used with many similar VMs. Costs CPU to scan.
**Usage:** "KSM was enabled to squeeze more guests onto the host at the price of scanning overhead."
**Related:** deduplication, memory overcommit, virtio, page merging
**Plain:** Linux scans memory for identical chunks used by different programs and keeps one shared copy to free space, at the cost of processor time. Common with many similar virtual machines.
**Simple:** Ten kids bring the same picture book. The teacher keeps one copy on a shared shelf and sends the rest home.

### cpuset / CPU pinning
**Meaning:** Cgroup attribute restricting processes to specific CPUs and memory nodes, used for latency-sensitive workloads.
**Usage:** "We pinned the telemetry collector to a dedicated cpuset so the busy loop cannot preempt it."
**Related:** NUMA, cpuaffinity, taskset, isolation
**Plain:** A setting that restricts certain programs to chosen processors and memory areas, so time-sensitive work is not pushed aside by other programs.
**Simple:** A gym reserves one treadmill only for a runner training for a race, so nobody else can take it.

### nice / ionice
**Meaning:** Priority hints for CPU scheduling and I/O scheduling. Neither is a hard limit; both only matter under contention.
**Usage:** "Lowest ionice keeps the indexer from starving the backup stream."
**Related:** CFS, priority, blk-iocost, scheduler
**Plain:** Settings that tell Linux which programs should get less processor time or disk access when several compete. They are hints, not hard limits, and only matter when things are busy.
**Simple:** At a busy crossing, a polite driver waves others ahead. On an empty road, being polite changes nothing.

### daemon (background service)
**Meaning:** A long-running background process on Unix-like systems that runs without an interactive terminal, typically started at boot and supervised by an init system like systemd, providing services such as sshd, cron or logging.
**Usage:** "The daemon died after the config change; check systemctl status and the journal."
**Related:** systemd, init system, process, Windows service
**Plain:** A program that runs quietly in the background all the time, doing a job like handling logins or scheduling tasks, without anyone opening it.
**Simple:** Like a building's caretaker who works behind the scenes all day, unseen until something needs doing.

### file permissions (chmod, rwx)
**Meaning:** Unix access control on files and directories using read, write and execute bits for the owner, group and others, often written in octal like 755. Changed with chmod and chown; on directories, execute means permission to enter.
**Usage:** "The script isn't executable; chmod +x it, and make the key file 600 so only the owner can read it."
**Related:** chmod, user and group (Unix), umask, access control list (ACL)
**Plain:** Settings on each file that decide who may read it, change it, or run it: the owner, a group of users, or everyone else.
**Simple:** A diary that only you may write in, your family may read, and visitors may not even open.

### fork and exec (fork(), execve())
**Meaning:** The Unix process-creation pair: fork() creates a child process as a near-copy of the parent, and exec (execve) replaces the current process image with a new program. Shells run commands by forking, then exec-ing in the child.
**Usage:** "The shell forks, the child execs ls, and the parent waits for it to exit."
**Related:** process, PID (process ID), copy-on-write, posix_spawn
**Plain:** How a Unix computer starts a new program: first it copies a running program, then the copy swaps itself out for the new program.
**Simple:** Photocopying a filled-in form, then erasing the copy and writing an entirely different form on it.

### load average
**Meaning:** On Linux, the exponentially averaged number of tasks that are runnable or in uninterruptible sleep, usually waiting on disk I/O, over 1, 5 and 15 minutes, shown by uptime and top. Compare it against the CPU count; high values can also mean I/O waits.
**Usage:** "Load average is 40 on an 8-core box, but CPU is idle, so it's processes stuck in disk I/O."
**Related:** CPU utilization, run queue, top, I/O wait
**Plain:** Three numbers showing how busy a computer has been over the last 1, 5 and 15 minutes, counting tasks running or waiting to run.
**Simple:** The average length of the checkout queue at a supermarket, compared with how many tills are open.

### mount (fstab)
**Meaning:** Attaching a filesystem, from a disk partition, network share or virtual filesystem, to a directory in the single Unix directory tree, done with the mount command. /etc/fstab lists filesystems to mount automatically at boot with their options.
**Usage:** "The data disk didn't come back after reboot because it was never added to fstab."
**Related:** filesystem, bind mount, mount namespace, block device
**Plain:** Connecting a disk or storage device so its files show up inside a folder on the computer. A settings file lists which ones to connect automatically at startup.
**Simple:** Plugging an extra bookshelf onto the end of your library, so its books appear as one more aisle.

### page fault (major page fault, minor page fault)
**Meaning:** A processor exception raised when a program touches a virtual memory page that is not currently mapped. The kernel resolves a minor fault by mapping a page already in RAM, and a major fault by reading it from disk or swap, which is far slower.
**Usage:** "Latency spikes line up with major page faults; the box is swapping under memory pressure."
**Related:** virtual memory, swap, page table, page faults / first-touch costs
**Plain:** What happens when a program needs a piece of memory that isn't ready, so the system stops briefly to fetch it, sometimes slowly from disk.
**Simple:** Reaching for a book on your desk and finding it's in the basement, so you must go fetch it first.

### PID (process ID)
**Meaning:** The numeric identifier the operating system assigns to each running process, used to signal, inspect or wait for it with tools like kill, ps and top. PIDs are reused after processes exit; PID 1 is the init process.
**Usage:** "Grab the PID from ps and kill -TERM it so it can shut down cleanly."
**Related:** process, fork and exec (fork(), execve()), PID namespace, signal
**Plain:** A number the computer gives to each running program so it can be identified, checked on or stopped.
**Simple:** Like a ticket number at a deli counter that identifies each customer until they leave.

### top and htop (process monitor)
**Meaning:** Terminal tools that show a live, sorted view of running processes with their CPU, memory, load average and state. htop adds colour, scrolling, tree view and interactive kill or renice.
**Usage:** "Run htop on the box and sort by memory, something is eating all the RAM."
**Related:** load average, process, CPU usage, memory
**Plain:** Programs that show, in real time, which tasks on a computer are running and how much processing power and memory each one uses.
**Simple:** Like a stadium scoreboard that keeps updating which players are running hardest right now.

### zombie process (defunct process)
**Meaning:** A child process that has exited but still has an entry in the process table because its parent has not yet read its exit status with wait(). Many zombies point to a parent that never reaps its children.
**Usage:** "The container's PID 1 never reaps children, so we're piling up zombie processes."
**Related:** process, PID 1, orphan process, signal
**Plain:** A finished program that still takes up a slot in the system's list because the program that started it never checked how it ended.
**Simple:** A returned rental car still listed as out because nobody at the desk has signed the return form yet.

### Linux boot process (boot sequence)
**Meaning:** The sequence that starts a Linux system: firmware (BIOS or UEFI) initializes hardware, a bootloader such as GRUB loads the kernel and initramfs, the kernel mounts the root filesystem and starts init (usually systemd) as PID 1.
**Usage:** "It hangs after the bootloader, so check the kernel command line and initramfs."
**Related:** UEFI (Unified Extensible Firmware Interface), Bootloader, initramfs (dracut), systemd
**Plain:** The steps a Linux computer goes through when switched on, from basic hardware checks to loading the main system and starting services.
**Simple:** Opening a shop: unlock the door, switch on lights, start the till, then let customers in.

### CFS and EEVDF (Linux CPU scheduler)
**Meaning:** The Linux kernel's fair-share CPU schedulers: CFS (Completely Fair Scheduler) gave runnable tasks CPU time weighted by nice values; since kernel 6.6 EEVDF (Earliest Eligible Virtual Deadline First) replaced it, improving latency fairness.
**Usage:** "Raise the batch job's nice value so the scheduler gives the API threads a bigger share."
**Related:** system scheduler (sched), nice / ionice, context switch
**Plain:** The part of Linux that decides which program gets to use the processor next, sharing time fairly according to each program's priority.
**Simple:** A teacher handing the microphone around so everyone gets fair turns, more often for those with priority.

### bpftrace and BCC (eBPF tracing tools)
**Meaning:** Toolkits for writing eBPF programs that trace kernel and user-space events on live systems: bpftrace offers a concise one-liner language, BCC provides ready-made tools and Python bindings.
**Usage:** "A bpftrace one-liner showed which process was hammering open() calls."
**Related:** eBPF (Extended Berkeley Packet Filter), tracing tool (strace, ltrace, dtrace, eBPF), Kprobes (Kernel Probes)
**Plain:** Tools that let engineers safely watch what's happening deep inside a running Linux computer, without restarting or changing it.
**Simple:** Placing small sensors in a running factory to count what passes, without stopping the machines.

### ext4 and XFS (Linux filesystems)
**Meaning:** The two mainstream journaling filesystems on Linux: ext4 is the long-standing general-purpose default, while XFS excels with large files and parallel I/O and is the default on Red Hat-family distributions.
**Usage:** "Format the data volume as XFS; it handles these huge parallel writes better than ext4."
**Related:** file system (filesystem), Journaling / copy-on-write, Inode
**Plain:** The two most common ways Linux organizes files on a disk. Both keep a log of changes to recover safely after a crash.
**Simple:** Two filing systems for an office: both keep records safe, one suits huge folders better.

### hard link
**Meaning:** An additional directory entry pointing to the same inode as an existing file, so both names share identical data and metadata; the data remains until every link is removed, and links cannot cross filesystems.
**Usage:** "The backups use hard links, so unchanged files take no extra space."
**Related:** Inode, Symlink (Symbolic Link), file system (filesystem)
**Plain:** A second name for the same file on a disk. Both names lead to the same contents, which stay until every name is deleted.
**Simple:** One house with two front doors on different streets: same rooms whichever door you use.

### iowait (I/O wait)
**Meaning:** CPU time reported as idle while at least one task is waiting for disk or other block I/O to complete; high iowait signals a storage bottleneck rather than CPU saturation.
**Usage:** "Load is high but iowait is at 60%, so it's the disk, not the CPU."
**Related:** load average, CPU time (user time, system time), I/O scheduler (mq-deadline, kyber, none)
**Plain:** Time the processor spends doing nothing because it is waiting for the disk. A lot of it means the disk is slowing things down.
**Simple:** A chef standing idle because the delivery of ingredients hasn't arrived.

### kernel command line (boot parameters)
**Meaning:** Parameters passed to the Linux kernel by the bootloader at startup, such as root device, console and feature switches, readable at /proc/cmdline.
**Usage:** "Add a boot parameter to the kernel command line to disable that driver."
**Related:** Linux boot process (boot sequence), Bootloader, sysctl
**Plain:** Settings handed to the core of Linux at the moment it starts, which change how it behaves from the very beginning.
**Simple:** Instructions given to a pilot before take-off that shape the whole flight.

### orphan process
**Meaning:** A process whose parent exited while it kept running; the kernel reparents it to init (PID 1) or a designated subreaper, which then waits on it so it does not become a lasting zombie.
**Usage:** "The worker became an orphan when the shell died, and systemd adopted it."
**Related:** zombie process (defunct process), PID 1 behaviour in containers, systemd
**Plain:** A running program whose starting program has ended. The system hands it to a caretaker process that looks after it.
**Simple:** A child whose guardian leaves; a foster carer steps in to look after them.

### process states (R, S, D, Z, T)
**Meaning:** Linux task states shown by ps and top: R running or runnable, S interruptible sleep, D uninterruptible sleep usually waiting on I/O, Z zombie, and T stopped or traced.
**Usage:** "Those threads are stuck in D state, so the NFS mount is hung."
**Related:** zombie process (defunct process), load average, iowait (I/O wait)
**Plain:** Single-letter labels showing what each running program is doing: working, resting, stuck waiting for the disk, finished but not cleaned up, or paused.
**Simple:** Status lights on taxis: driving, parked, waiting in traffic, off duty, or stopped by police.

### PSI (pressure stall information)
**Meaning:** Linux kernel metrics under /proc/pressure and cgroups that report the share of time tasks were stalled waiting for CPU, memory or I/O, giving a direct measure of resource contention.
**Usage:** "Memory PSI hit 30% before the OOM, so it was thrashing long before it died."
**Related:** cgroup v2 (unified hierarchy), memory pressure (OOM policy), load average
**Plain:** Numbers from Linux that show how much time programs spent stuck waiting for processor, memory or disk. Higher numbers mean more struggle.
**Simple:** Measuring how long shoppers queue at the tills, rather than just counting customers.

### RSS and VSZ (resident set size, virtual size)
**Meaning:** Process memory measures: RSS is the physical RAM currently mapped by the process including shared pages, while VSZ is its total virtual address space, mostly reserved and not actually in use.
**Usage:** "VSZ is 30 GB but RSS is 800 MB, so the app isn't really using that much memory."
**Related:** footprint (memory footprint), Page cache, OOM killer
**Plain:** Two ways of measuring a program's memory: how much real memory it is actually holding, and how much it has reserved on paper.
**Simple:** Flat space you're living in, versus all the rooms your lease lets you use.

### sshd hardening
**Meaning:** Configuring the SSH server to reduce attack surface: key-only authentication, no root login, limited users and ciphers, modern key exchange, rate limiting and, often, access only via a bastion or VPN.
**Usage:** "sshd hardening is in the base image: no passwords, no root, keys only."
**Related:** SSH (Secure Shell), Bastion host, Security group (SG)
**Plain:** Tightening the settings of the remote login service on a server so attackers have fewer ways in, such as banning passwords and root login.
**Simple:** Replacing a door's simple latch with a key-only lock and removing the spare under the mat.

### steal time (CPU steal)
**Meaning:** CPU time a virtual machine wanted to run but the hypervisor gave to other guests on the same host; high steal shows up as %st in top and indicates noisy neighbors or overcommitted hosts.
**Usage:** "Latency spiked with 25% steal time, so a noisy neighbor took our CPU."
**Related:** vCPU (virtual CPU), burstable instance (CPU credits), Hypervisor Type 1 (bare-metal)
**Plain:** Processor time a rented cloud computer wanted but didn't get, because the shared physical machine was busy serving others.
**Simple:** Waiting for the shared office printer because colleagues keep sending jobs ahead of you.

### systemctl
**Meaning:** The command-line tool for controlling systemd: starting, stopping, enabling and inspecting units such as services, timers and mounts. It talks to the systemd manager over D-Bus and reports unit state and recent logs.
**Usage:** "Run systemctl status nginx to see why it failed, then systemctl enable it so it starts on boot."
**Related:** systemd, unit file, journalctl, daemon
**Plain:** A command that lets an administrator start, stop and check the background programs a Linux computer runs, and choose which ones start automatically.
**Simple:** Like a building's control panel where you switch the lifts, lights and heating on or off and see which ones are broken.

### udev (device manager)
**Meaning:** The Linux user-space device manager that receives kernel events when hardware appears or disappears, creates and names device nodes under /dev, and runs matching rules to set permissions, symlinks or scripts.
**Usage:** "Add a udev rule so the USB serial adapter always shows up as /dev/gps instead of a random ttyUSB number."
**Related:** device file, kernel module, systemd, hotplug
**Plain:** The part of Linux that notices when you plug in or remove hardware and sets it up, giving it a name and the right access settings.
**Simple:** When you plug in a USB stick, a helper spots it, labels it and puts it where your programs can find it.

### umask (file mode creation mask)
**Meaning:** A per-process bit mask that removes permission bits from newly created files and directories. With the common umask 022, new files get 644 and directories 755, so group and others cannot write.
**Usage:** "The deploy user had umask 077, so the web server couldn't read the files it uploaded."
**Related:** file permissions, chmod, POSIX, process
**Plain:** A setting that decides which access rights are automatically taken away from every new file a program creates, so files are not too open by default.
**Simple:** Like a stamp that crosses out "others may edit" on every new form before anyone fills it in.

### uninterruptible sleep (D state)
**Meaning:** A Linux process state in which a task waits inside the kernel, usually for disk or network file system I/O, and does not respond to signals, including SIGKILL. Many D-state tasks raise load average and often point to stuck storage.
**Usage:** "Half the workers are in D state on the NFS mount, so kill -9 won't help until the storage comes back."
**Related:** load average, process state, NFS, I/O wait
**Plain:** A state where a program is stuck waiting deep inside the system, usually for a slow disk, and cannot even be forced to quit until the wait ends.
**Simple:** Like a customer frozen at a counter waiting for a slow clerk; security can't escort them out until the paperwork arrives.

### vmstat, iostat and sar (sysstat tools)
**Meaning:** Classic Unix command-line tools for system performance: vmstat shows memory, swapping, run queue and CPU, iostat shows per-disk throughput, latency and utilization, and sar records these counters over time for later analysis.
**Usage:** "Run iostat -x 1 while the job is going; if await is high and util is near 100%, the disk is the bottleneck."
**Related:** load average, I/O wait, swap, USE method
**Plain:** Simple text tools that show how busy a server's processor, memory and disks are, either live or as a history of the past hours.
**Simple:** Like a car dashboard showing speed, fuel and engine heat, plus a trip recorder you can replay later.

### Linux distribution (distro: Debian, Ubuntu, RHEL, Alpine)
**Meaning:** A complete operating system made of the Linux kernel, a package manager, an init system and selected software. Distributions differ in release rhythm, support period, package format and C library, which is why binaries do not always run on another one.
**Usage:** "Pick the distro by support period, we don't want to migrate the servers again next year."
**Related:** Package manager, kernel, systemd, musl / uClibc
**Plain:** A ready-to-use package of the Linux core plus tools. There are many, each with its own habits.
**Simple:** Different bakeries selling bread from the same flour.

### inode exhaustion (no free inodes)
**Meaning:** A state where a file system cannot create files although space is free, because all inodes are used up, typically by millions of tiny files. The error says no space left on device, and only df -i reveals the cause.
**Usage:** "The disk is 40 percent full but writes fail, run df -i, it's inode exhaustion from the session files."
**Related:** Inode, ext4 and XFS, disk quota, file system
**Plain:** There is still room on the disk, but the table of contents has no free lines left.
**Simple:** A car park with plenty of space but no tickets left in the machine.

### systemd slice and scope (systemd cgroup tree)
**Meaning:** Unit types that group processes in the cgroup tree. A slice is a branch with shared limits for CPU, memory and I/O, and a scope wraps processes started by something other than systemd, such as a login session or container.
**Usage:** "Put the batch jobs into their own slice with a memory cap so they can't starve the database."
**Related:** cgroup v2, systemd, cpu.weight, memory.max
**Plain:** Programs are sorted into groups, and each group gets a joint limit for computing power and memory.
**Simple:** Family data plans: everybody in the plan shares one allowance.

### systemd sandboxing (ProtectSystem, NoNewPrivileges)
**Meaning:** Unit file options that restrict a service, for example by making the system read-only, hiding home directories or filtering system calls. The command systemd-analyze security scores each unit. It is a cheap win for services that do not run in containers.
**Usage:** "Add ProtectSystem=strict and see what breaks, the exporter only needs to write to one folder."
**Related:** Unit file, seccomp, Capability, Least privilege
**Plain:** A few extra lines lock a background program into its own area, so a break-in does less harm.
**Simple:** Giving the plumber access to the bathroom only and locking the other rooms.

### PAM (Pluggable Authentication Modules)
**Meaning:** The Linux framework that programs such as login, sudo and sshd use for authentication, with stacked modules for passwords, directories or second factors. A mistake in its files can lock everyone out, so keep a root session open while editing.
**Usage:** "Add the one-time code module to the PAM stack for sshd, and keep a second root shell open."
**Related:** sudo, sshd hardening, LDAP, multi-factor authentication
**Plain:** An interchangeable set of checks that decides whether someone may log in.
**Simple:** A nightclub with several doormen in a row, whom the owner can swap or reorder.

### GRUB and systemd-boot (Linux bootloaders)
**Meaning:** Programs started by the firmware that load the kernel and initramfs and pass on boot parameters. GRUB supports old BIOS machines, many file systems and a scriptable menu, while systemd-boot is a simple menu for UEFI only.
**Usage:** "Pick the previous kernel in the GRUB menu, the new one doesn't find the disk."
**Related:** Linux boot process, kernel command line, initramfs, unified kernel image
**Plain:** The small program that starts the operating system when the computer is switched on.
**Simple:** The conductor who raises the baton: brief, but without it the orchestra stays silent.

### unified kernel image (UKI)
**Meaning:** A single UEFI executable that contains the Linux kernel, initramfs and command line. Because it is signed as a whole, Secure Boot also covers the initramfs and parameters, which are normally left unverified. Changing a boot parameter means building a new image or using a signed add-on.
**Usage:** "With a UKI nobody can slip in a modified initramfs while the disk is encrypted."
**Related:** initramfs, Secure Boot, GRUB and systemd-boot, kernel command line
**Plain:** Everything needed to start the system is packed into one sealed file.
**Simple:** A sealed ready meal instead of loose ingredients someone could tamper with.

### chroot and pivot_root (changing the root directory)
**Meaning:** Ways to give a process a different root directory. A chroot affects only path lookup and is no security boundary for a root process, while container runtimes use pivot_root in a mount namespace to swap the whole root file system. Chroot remains useful for repairing an unbootable system.
**Usage:** "Boot the live USB, mount the disk, chroot into it and reinstall the bootloader."
**Related:** Mount namespace, Container, rootfs, GRUB and systemd-boot
**Plain:** A program is made to see one folder as if it were the entire disk.
**Simple:** A film set that looks like a whole street until someone walks round the back.

### device mapper (dm)
**Meaning:** The kernel framework that builds virtual block devices on top of others. LVM, disk encryption with LUKS, multipath and integrity checks all use it, so they can be stacked. A block device named dm-0 is one of these layers.
**Usage:** "iostat only shows dm-3, check with lsblk which logical volume that is."
**Related:** LVM, disk encryption, multipath I/O, Block storage
**Plain:** A layer that combines, encrypts or divides real disks and presents the result as a new disk.
**Simple:** A wardrobe door in front of several shelves: you see one piece, not what holds it up.

### zswap
**Meaning:** A compressed cache in memory for pages on their way to swap. Pages that fit stay compressed in RAM, and only the oldest go to disk. Unlike zram, which acts as a swap device of its own, it sits in front of an existing swap device.
**Usage:** "Use zswap on the servers with a swap disk and zram on the boards without one."
**Related:** zram, swap, vm.swappiness, Page cache
**Plain:** Rarely used memory is squeezed together first, before it has to move to the slow disk.
**Simple:** Vacuum-packing winter clothes in the wardrobe before renting a storage unit.

### tmux (terminal multiplexer, screen)
**Meaning:** A program that keeps terminal sessions running on a machine independently of your connection, split into windows and panes. After a dropped SSH connection you simply attach again. For permanent services, systemd is the right tool.
**Usage:** "Start the migration inside tmux, so a dropped VPN doesn't kill it halfway."
**Related:** SSH, systemd, shell, daemon
**Plain:** Text sessions keep running on the remote computer even if your connection breaks.
**Simple:** A slow cooker that keeps simmering after you leave the house, so you can come back and check on it any time.

### Linux kernel
**Meaning:** The core of the operating system that schedules processes, manages memory, drives hardware and enforces permissions. On servers its version and configuration decide which features, such as cgroups or eBPF programs, are available to you.
**Usage:** "That feature needs a newer Linux kernel than the nodes are running."
**Related:** kernel space and user space, system call (syscall), kernel module, LTS kernel (long-term support kernel)
**Plain:** The central program of the system that controls the hardware and shares it among all other programs. Containers on a machine all share it.
**Simple:** A building's caretaker who controls power, water and keys, so tenants never touch the fuse box themselves.

### kernel space and user space
**Meaning:** The two privilege levels of a running system. The kernel runs in protected memory with full hardware access, and ordinary programs run in user space, where they must ask the kernel through system calls. A crash there usually affects only that process.
**Usage:** "The agent runs in user space, so if it crashes the node stays up."
**Related:** system call (syscall), Linux kernel, context switch, kernel module
**Plain:** A restricted area where the system core works, and an open area where everyday programs run and must ask for help.
**Simple:** In a bank, customers stay in front of the counter and staff handle the vault for them.

### process
**Meaning:** A running program as the kernel manages it, with a process ID, its own address space, open files, an owning user and a state. Admins watch, limit, signal and restart processes, and containers are processes with extra isolation.
**Usage:** "The web server process is gone, check why it exited."
**Related:** thread (Linux thread, LWP), parent and child process (PPID), ps, signal (SIGTERM, SIGHUP, SIGINT)
**Plain:** A program that is currently running, with its own share of memory and an ID number.
**Simple:** A recipe is the program. Each time someone actually cooks it, with their own pots, that is a process.

### thread (Linux thread, LWP)
**Meaning:** A path of execution inside a process that shares its memory and open files. Linux schedules each thread separately and gives it its own thread ID, which is why tools such as top -H can show threads individually. LWP means lightweight process.
**Usage:** "One thread is pinned at full CPU, find its ID with top -H."
**Related:** process, multithreading (server threads, thread pool), context switch, CPU pinning
**Plain:** One line of work inside a running program. Several can run at once and use the same data.
**Simple:** Several cooks in one kitchen sharing the same fridge, each following their own steps.

### multithreading (server threads, thread pool)
**Meaning:** A service running many threads so it can handle several requests at once across CPU cores. Servers usually keep a fixed pool of worker threads; too few leave requests queuing, too many waste memory and cause heavy context switching.
**Usage:** "All worker threads in the pool are blocked on the database, so new requests just queue up."
**Related:** thread (Linux thread, LWP), context switch, run queue (CPU saturation), connection pool
**Plain:** A server handles many visitors at once by having several workers inside one program. A thread pool is a fixed team of such workers.
**Simple:** A bank with several open counters and one queue. If every teller is stuck on a long call, the line grows.

### context switch
**Meaning:** The kernel saving one task's CPU state and loading another's. Voluntary switches happen when a task waits, involuntary ones when it is preempted. Very high rates, often from too many busy threads or tight CPU limits, waste time and hurt caches.
**Usage:** "vmstat shows a huge number of context switches since we raised the thread count."
**Related:** run queue (CPU saturation), thread (Linux thread, LWP), vmstat, CPU pinning
**Plain:** The processor putting one job aside and picking up another. Doing it constantly costs time that could go into real work.
**Simple:** Answering chats while writing a report: each switch means finding your place again.

### system call (syscall)
**Meaning:** The way a program asks the kernel to do something it can't do itself, such as opening files, creating processes or using the network. Admins trace them to debug failures and filter them with seccomp to restrict services and containers.
**Usage:** "The container dies because seccomp blocks that system call."
**Related:** strace, kernel space and user space, seccomp, Linux kernel
**Plain:** A formal request from a program to the operating system's core, for example to read a file.
**Simple:** Filling out a request slip at an archive: you don't walk into the stacks, staff fetch the item.

### signal (SIGTERM, SIGHUP, SIGINT)
**Meaning:** A small asynchronous notification sent to a process. SIGTERM asks it to shut down cleanly, SIGINT is what Ctrl+C sends, and SIGHUP originally meant a lost terminal but many daemons use it to reload configuration.
**Usage:** "Handle SIGTERM and finish open requests, or every deploy drops connections."
**Related:** kill -9 (forced kill), graceful shutdown, kill command (pkill, killall), exit status ($?)
**Plain:** A short message the system delivers to a running program, such as "please stop" or "reread your settings".
**Simple:** A bell in a shop: one ring means closing time, another means check the new price list.

### kill -9 (forced kill)
**Meaning:** Sending SIGKILL, which the kernel carries out without letting the process react, so no cleanup, flushing or shutdown code runs. Use it as a last resort. A process stuck in uninterruptible sleep won't die until its wait ends.
**Usage:** "Try a normal kill first, kill -9 can leave a stale lock file behind."
**Related:** signal (SIGTERM, SIGHUP, SIGINT), kill command (pkill, killall), graceful shutdown, zombie process
**Plain:** Ending a program instantly, with no chance to save or tidy up.
**Simple:** Pulling the power plug instead of pressing the off button.

### SIGSEGV (segmentation fault)
**Meaning:** The signal the kernel sends when a process accesses memory it isn't allowed to, which by default ends it and may write a core dump. On servers it usually points to a bug in native code, a bad library mix or faulty hardware.
**Usage:** "The worker dies with SIGSEGV after the upgrade, probably an incompatible extension."
**Related:** core dump (coredumpctl), virtual memory, exit status ($?), shared library (.so, ldd)
**Plain:** The system stops a program because it tried to touch memory that isn't its own. The result is a sudden crash.
**Simple:** Someone opens a door marked for another tenant, and security removes them from the building at once.

### core dump (coredumpctl)
**Meaning:** A file with a crashed process's memory and registers, used to debug it afterwards. Size limits and the kernel's core pattern decide where it goes; on systemd systems coredumpctl lists and opens them. Dumps can contain secrets.
**Usage:** "Grab the core with coredumpctl and open it in gdb to get the backtrace."
**Related:** SIGSEGV (segmentation fault), gdb, debug symbols, ulimit
**Plain:** A snapshot of everything a program had in memory when it crashed, so someone can investigate.
**Simple:** A photo of the accident scene, taken before anything is moved.

### exit status ($?)
**Meaning:** The number from 0 to 255 a process returns when it ends: 0 means success, anything else failure. The shell keeps the last one in $?, and values above 128 there usually mean death by a signal, such as 137 for SIGKILL.
**Usage:** "The exit status is 137, something killed it, probably for memory."
**Related:** set -euo pipefail, signal (SIGTERM, SIGHUP, SIGINT), OOM killer, Bash script (shell script)
**Plain:** A number a program leaves behind to say whether it worked. Zero means all went well.
**Simple:** A thumbs up is one gesture, but a failed job comes with a code number saying what kind of trouble.

### parent and child process (PPID)
**Meaning:** Every process is started by another, whose ID it records as its PPID. Children inherit environment and open files, and a parent should collect a finished child's status. Orphans are adopted by PID 1 or a designated subreaper.
**Usage:** "Check the PPID to see which script keeps spawning those processes."
**Related:** process, fork, zombie process, ps
**Plain:** Programs start other programs, forming a family tree. PPID is the ID number of the parent.
**Simple:** A manager who hands out tasks and should sign them off when done. If the manager leaves, someone else takes over.

### session and controlling terminal (TTY, PTY)
**Meaning:** Linux groups processes into process groups and sessions, and a session may have a controlling terminal that delivers Ctrl+C and hangup signals. A TTY is a terminal device, and a PTY is the software pair used by SSH and terminal windows.
**Usage:** "It dies when you disconnect because it's still attached to the session's terminal."
**Related:** job control (&, nohup, disown), signal (SIGTERM, SIGHUP, SIGINT), tmux, daemon
**Plain:** Programs you start are tied to the window you started them from. Closing it can stop them.
**Simple:** Toy boats tied to one pier: when the pier is removed, they all get the tug.

### virtual memory
**Meaning:** Each process sees its own address space, which the kernel maps page by page onto RAM, files or swap. Memory is assigned when first touched, so a service's virtual size can be far larger than what it really uses.
**Usage:** "Don't panic about the virtual size, look at RSS."
**Related:** memory leak (growing RSS), page cache, swap, mmap (memory-mapped file)
**Plain:** Every program gets its own private map of memory, and the system fills in real memory only where needed.
**Simple:** A hotel that accepts many bookings and assigns an actual room only when the guest arrives.

### shared memory (/dev/shm)
**Meaning:** Memory mapped into several processes so they exchange data without copying. /dev/shm is a RAM-backed filesystem used for it, and containers often get a small one, which makes some databases and browsers fail until it is enlarged.
**Usage:** "The container crashes because /dev/shm is tiny, increase its size."
**Related:** tmpfs, mmap (memory-mapped file), Unix domain socket, semaphore
**Plain:** A patch of memory that several programs can all read and write, which is very fast.
**Simple:** A whiteboard between two desks: both see it instantly, but they must agree who writes when.

### memory leak (growing RSS)
**Meaning:** A process that keeps allocating memory it never releases, seen as resident set size (RSS) climbing without leveling off until the OOM killer or a limit stops it. Caches can look similar but eventually plateau. Restarts only buy time.
**Usage:** "RSS climbs all day and drops only on restart, we've got a memory leak."
**Related:** OOM killer, virtual memory, profiling, memory limit
**Plain:** A program slowly hoards memory and never gives it back, until the system has to shut it down.
**Simple:** A desk where papers pile up because nothing is ever thrown away, until there's no room to work.

### memory fragmentation
**Meaning:** Free memory split into small scattered pieces. In the kernel this can make large contiguous allocations fail or force compaction; inside long-running services, allocator fragmentation keeps RSS high although much of it is unused.
**Usage:** "The heap is mostly empty but RSS stays high, that's fragmentation in the allocator."
**Related:** huge pages, memory compaction, jemalloc, memory leak (growing RSS)
**Plain:** There is enough free memory in total, but it is scattered in small gaps that can't hold something large.
**Simple:** A parking lot with ten free half-spaces has room on paper, but a bus still can't park.

### free memory vs available memory
**Meaning:** In free and /proc/meminfo, free is memory used for nothing at all, while available estimates what programs could get without swapping, including reclaimable cache. Linux uses spare RAM for caching, so low free memory is normal.
**Usage:** "Free is nearly zero but available is fine, the rest is page cache."
**Related:** page cache, swap, kswapd, OOM killer
**Plain:** "Free" memory is completely unused. "Available" also counts memory the system is borrowing and can hand back at once.
**Simple:** Your kitchen table is covered with magazines. It isn't empty, but you can clear it in seconds for dinner.

### kswapd
**Meaning:** A kernel thread that reclaims memory in the background when free pages fall below a watermark, dropping cache and swapping out pages. Constant high CPU use by it signals sustained memory pressure.
**Usage:** "kswapd is busy all the time, the node is simply short on RAM."
**Related:** free memory vs available memory, thrashing (swap storm), page cache, swap
**Plain:** A built-in cleaner that frees up memory before it runs out. If it never rests, there isn't enough memory.
**Simple:** A busser clearing tables before guests arrive. If they're running nonstop, the place is too small.

### thrashing (swap storm)
**Meaning:** A state where active memory doesn't fit in RAM, so the system keeps evicting pages it needs again right away. Disk I/O soars, load rises and useful work nearly stops. Reduce memory use or add RAM.
**Usage:** "The box isn't frozen, it's thrashing, check the swap-in and swap-out rates."
**Related:** swap, OOM killer, kswapd, load average
**Plain:** The computer is so short of memory that it spends its time shuffling data to disk and back instead of working.
**Simple:** Cooking on a tiny counter: you keep putting ingredients away and fetching them again, and dinner never gets made.

### dirty page
**Meaning:** A page in the page cache that has been changed but not yet written to its file on disk. The kernel writes it back later, so a power loss can lose it, and large amounts of dirty data can cause write stalls.
**Usage:** "Latency spikes every time the kernel flushes a big pile of dirty pages."
**Related:** page cache, fsync, writeback, buffered and direct I/O (O_DIRECT)
**Plain:** Changed data that is still only in memory and hasn't been saved to the disk yet.
**Simple:** Edits penciled on your desk copy that haven't been entered into the official file.

### fsync
**Meaning:** A system call that forces a file's buffered data and metadata to stable storage and returns when the device reports it done. It is needed for durability, is often slow, and a new file may also require syncing its directory.
**Usage:** "Write latency is all fsync, that network disk is slow at flushing."
**Related:** dirty page, page cache, write-ahead log, durability
**Plain:** An order to save something to disk now and to confirm it, so a crash can't lose it.
**Simple:** Not just putting the letter in your out tray but taking it to the post office and getting a receipt.

### buffered and direct I/O (O_DIRECT)
**Meaning:** Buffered I/O goes through the kernel's page cache, which gives read-ahead and delayed writes. Opening with O_DIRECT bypasses the cache with aligned buffers, which databases use to manage caching themselves. It does not by itself guarantee durability.
**Usage:** "Benchmark with direct I/O, or you're just measuring the page cache."
**Related:** page cache, fsync, fio, dirty page
**Plain:** Reading and writing either through the system's temporary memory store, or straight to the disk.
**Simple:** Keeping groceries in the kitchen for quick reuse, versus fetching from the warehouse yourself every time.

### mmap (memory-mapped file)
**Meaning:** A system call that maps a file or anonymous memory into a process's address space. Pages of a file are loaded when first touched and cached by the kernel, so large files can be read without copying, but page faults can add surprising latency.
**Usage:** "The search engine mmaps its index files, so leave RAM free for the page cache."
**Related:** page cache, virtual memory, page fault, shared memory (/dev/shm)
**Plain:** Treating a file as if it were already in memory, while the system quietly loads only the parts you touch.
**Simple:** An atlas open on the table: you turn only to the pages you need instead of copying the whole book.

### inode
**Meaning:** The filesystem record holding a file's metadata, such as owner, mode, size, timestamps and data block locations, but not its name. Directory entries map names to inodes, and a filesystem can run out of inodes with space left.
**Usage:** "The disk has free space but no inodes, millions of tiny session files."
**Related:** df and du, hard link, dentry cache, No space left on device (ENOSPC, disk full)
**Plain:** The system's index card for a file: everything about it except its name.
**Simple:** A library catalog card tells where a book is and who may borrow it. Several labels can point to the same card.

### dentry cache
**Meaning:** The kernel's in-memory cache of directory entries, linking path names to inodes, including names that don't exist. It makes repeated path lookups fast, counts as reclaimable slab memory and can grow large on servers touching millions of files.
**Usage:** "The memory isn't leaking, it's mostly dentry cache from scanning all those files."
**Related:** inode, VFS (virtual file system layer), slab allocator, page cache
**Plain:** The system remembers where it recently found files, so it doesn't have to search folder by folder again.
**Simple:** After finding the stapler once, you remember which drawer it's in.

### VFS (virtual file system layer)
**Meaning:** The kernel layer that gives programs one set of file operations and passes them to the actual filesystem, such as ext4, XFS, NFS or procfs. That is why the same tools work on local disks, network shares and virtual files.
**Usage:** "Thanks to the VFS, your script doesn't care whether that path is NFS or local."
**Related:** system call (syscall), inode, dentry cache, mount point
**Plain:** A common translator between programs and the many different ways of storing files.
**Simple:** A universal remote: the same buttons work for devices from different makers.

### procfs and sysfs (/proc, /sys)
**Meaning:** Virtual filesystems generated by the kernel. /proc shows processes and system information and, under /proc/sys, tunable settings; /sys exposes devices, drivers and cgroups. Reading is how many monitoring tools get data, and writing changes live behavior.
**Usage:** "Read /proc/meminfo directly, that's where the tool gets its numbers."
**Related:** sysctl, cgroups, VFS (virtual file system layer), device file (/dev)
**Plain:** Folders that aren't stored on any disk: they are live windows into what the system core is doing.
**Simple:** A car dashboard made of files: some gauges you only read, some knobs you can turn.

### device file (/dev)
**Meaning:** A special file under /dev that stands for a device, such as a disk, terminal or random source. Opening and reading it talks to a driver, and major and minor numbers identify which one. udev creates most of them.
**Usage:** "Double-check the device file, writing to the wrong one wipes the disk."
**Related:** udev, lsblk and blkid, loop device (losetup), procfs and sysfs (/proc, /sys)
**Plain:** Hardware shows up as if it were a file, so programs can use it with ordinary file operations.
**Simple:** A labeled hatch in the wall: put something in or take it out, and a machine behind it does the work.

### loop device (losetup)
**Meaning:** A virtual block device backed by a file, so a disk image can be partitioned, formatted or mounted like a real disk. losetup manages them, and mount often sets one up automatically. Snap packages use them too.
**Usage:** "Attach the image with losetup and mount it to check what's inside."
**Related:** device file (/dev), mount point, disk image, Snap and Flatpak
**Plain:** A way to make the computer treat an ordinary file as if it were a whole disk.
**Simple:** A suitcase you open and use as a small chest of drawers.

### Unix domain socket
**Meaning:** A socket for communication between processes on the same machine, usually addressed by a file path instead of an IP and port. It skips the network stack, and file permissions control who may connect.
**Usage:** "Connect to the database over the Unix domain socket, it doesn't need to listen on TCP."
**Related:** socket, pipe and FIFO, ss and netstat, Permission denied
**Plain:** A private channel between programs on one computer, found through a special file.
**Simple:** An intercom inside one building: no outside phone line needed, and only those with access can use it.

### pipe and FIFO
**Meaning:** Kernel buffers that carry a one-way byte stream between processes. An unnamed pipe connects related processes, and a FIFO, or named pipe, has a file path so unrelated ones can use it. A full buffer makes the writer wait.
**Usage:** "The script hangs because nothing is reading from the FIFO."
**Related:** pipe operator (command pipeline), Unix domain socket, mkfifo, SIGPIPE
**Plain:** A one-way tube that moves data from one running program into another.
**Simple:** A kitchen hatch with a narrow shelf: the cook must wait if nobody takes the plates away.

### symbolic link (symlink, soft link)
**Meaning:** A small special file that holds the path of another file or directory, which most operations follow. It can cross filesystems but dangles if the target moves. Deployments often switch a "current" link to a new release directory.
**Usage:** "Point the current symlink at the new release, and point it back if anything breaks."
**Related:** hard link, inode, update-alternatives, atomic deployment
**Plain:** A shortcut that points to another file or folder. If that one moves away, the shortcut leads nowhere.
**Simple:** A sign reading "reception this way": handy until reception moves and nobody updates the sign.

### deleted but open file
**Meaning:** A removed file whose data stays on disk because a process still holds it open. df keeps counting the space while du can't see it. lsof +L1 finds it, and restarting or signaling the process frees it.
**Usage:** "You deleted the huge log, but the service still has it open, so no space came back."
**Related:** lsof, df and du, log rotation, inode
**Plain:** A file can be deleted yet still take up room, because a program is still using it.
**Simple:** You strike a book from the catalog while someone is still reading it. The shelf space isn't free until they return it.

### Too many open files (EMFILE)
**Meaning:** The error when a process reaches its limit of open file descriptors, which includes sockets. Check the limit in /proc for that process, look for leaks, and raise it in the shell's ulimit or the unit's LimitNOFILE.
**Usage:** "The proxy logs Too many open files under load, raise LimitNOFILE in the unit."
**Related:** file descriptor, ulimit, lsof, systemd unit
**Plain:** A program is allowed only so many files and network connections at once, and it has used them all up.
**Simple:** A waiter can carry only so many order slips. With hands full, no new table can be served.

### file locking (flock, lock file)
**Meaning:** Preventing two processes from doing the same work or editing the same data at once. flock takes a kernel lock that is released when the process ends, while a bare lock file can be left behind after a crash.
**Usage:** "Wrap the cron job in flock so a slow run doesn't overlap the next one."
**Related:** cron job, race condition, mutex, concurrencyPolicy
**Plain:** A way for a program to put up an "occupied" sign, so another copy doesn't start on the same task.
**Simple:** The latch on a fitting room releases when you leave. A handwritten "busy" note may stay after you've gone.

### entropy (/dev/urandom)
**Meaning:** Unpredictability the kernel gathers from hardware events and random sources to seed its random generator, read through getrandom or /dev/urandom. On fresh virtual machines, getrandom could stall at early boot until enough was collected; newer kernels and virtio-rng largely avoid that.
**Usage:** "Read from /dev/urandom for the token, that's the right source on a server."
**Related:** random number generator, getrandom, virtio-rng, SSH key pair (ssh-keygen, authorized_keys)
**Plain:** Genuine unpredictability the computer collects so that secret keys can't be guessed.
**Simple:** Shuffling a deck well before dealing. A brand-new, unshuffled deck is easy to predict.

### interrupt (IRQ, softirq)
**Meaning:** A signal from hardware that makes a CPU stop and handle an event, such as a network packet. Linux does the urgent part at once and defers the rest to softirqs. Heavy traffic can keep one core busy with them.
**Usage:** "One core sits at full softirq time, spread the network card's IRQs across cores."
**Related:** user, system and idle CPU time, irqbalance, CPU pinning, receive side scaling
**Plain:** Hardware tapping the processor on the shoulder to say something needs attention now.
**Simple:** A doorbell while you're cooking: you take the parcel right away and unpack it later.

### run queue (CPU saturation)
**Meaning:** The set of tasks on each CPU that are ready to run but waiting their turn. Persistently more runnable tasks than cores means saturation, which shows as latency even before usage graphs look alarming.
**Usage:** "vmstat's r column is far above the core count, the CPUs are saturated."
**Related:** load average, context switch, CPU throttling, vmstat
**Plain:** The line of jobs waiting for a free processor core. A long line means everything gets slower.
**Simple:** Shoppers ready to pay with every checkout busy: the length of the line shows the shortage.

### CPU governor (frequency scaling)
**Meaning:** The kernel policy that chooses processor clock speeds, such as performance, which favors high speed, or schedutil, which follows the load. What powersave does depends on the CPU driver. The choice can affect latency and benchmarks.
**Usage:** "Set the governor to performance before benchmarking, or the numbers jump around."
**Related:** benchmarking, latency, turbo boost, cpupower
**Plain:** A setting that decides whether the processor favors speed or saving electricity.
**Simple:** A car's eco and sport modes: same engine, different eagerness.

### real-time scheduling (SCHED_FIFO, chrt)
**Meaning:** Scheduling policies such as SCHED_FIFO and SCHED_RR whose tasks run ahead of all normal ones, set with chrt. They reduce latency for time-critical work, but a runaway task can starve the system, and they don't make Linux hard real-time by themselves.
**Usage:** "Give the audio relay SCHED_FIFO with chrt, but watch that it can't spin forever."
**Related:** PREEMPT_RT, latency, nice value, CPU pinning
**Plain:** A special priority that lets certain programs jump ahead of everything else.
**Simple:** An ambulance gets through traffic first. If it circled the block forever, nobody else would move.

### user, system and idle CPU time
**Meaning:** The breakdown of processor time shown by top and similar tools: user for program code, system for kernel work, idle for nothing to do, plus iowait for waiting on I/O and steal for time taken by the hypervisor.
**Usage:** "Mostly system time here, something is hammering the kernel with calls."
**Related:** iowait, CPU steal time, load average, top
**Plain:** A report of how the processor spent its time: on programs, on the system's own chores, or doing nothing.
**Simple:** A shift log split into serving customers, restocking and standing around.

### kernel panic
**Meaning:** The kernel's response to an error it can't safely recover from, such as a fatal memory fault or no usable root filesystem at boot. It stops the machine, or reboots if configured, and the message appears on the console.
**Usage:** "The node rebooted from a kernel panic, grab the serial console output."
**Related:** kdump, kernel oops and soft lockup, serial console, dmesg
**Plain:** The core of the system hits a problem so serious that the whole computer stops or restarts.
**Simple:** A factory's main safety system trips and halts every line rather than risk more damage.

### kernel oops and soft lockup
**Meaning:** An oops is a logged kernel error after which the system may keep running, possibly in a bad state. A soft lockup warning means a CPU stayed in kernel code too long without letting other tasks run.
**Usage:** "dmesg is full of soft lockup messages, that hypervisor is badly overloaded."
**Related:** kernel panic, dmesg, kernel taint, node problem detector
**Plain:** Warnings that the system core made a mistake or got stuck, without necessarily stopping the computer.
**Simple:** An engine warning light: you can still drive, but you shouldn't ignore it.

### hung task (blocked for more than 120 seconds)
**Meaning:** A kernel warning that a task has been in uninterruptible sleep longer than the configured timeout, usually 120 seconds. It typically points to stuck storage, such as a failing disk or unreachable network share.
**Usage:** "Blocked for more than 120 seconds on every writer, the storage backend has stalled."
**Related:** load average, dmesg, NFS, kill -9 (forced kill)
**Plain:** The system reports that a program has been stuck waiting, usually for a disk, for far too long.
**Simple:** A customer still standing at the counter because the storeroom never answers.

### kdump
**Meaning:** A mechanism that, on a kernel panic, boots a small second kernel from reserved memory to save the crashed kernel's memory to disk or over the network. The crash utility analyzes the resulting dump.
**Usage:** "Enable kdump on those hosts, otherwise the next panic leaves us nothing to analyze."
**Related:** kernel panic, core dump (coredumpctl), crash utility, kexec
**Plain:** An emergency recorder that saves what the system core had in memory at the moment it failed.
**Simple:** A backup camera with its own battery that films the room after the main power fails.

### kernel taint
**Meaning:** Flags the kernel sets when something happened that affects supportability, such as loading a proprietary, out-of-tree or unsigned module, or hitting an earlier oops or warning. The value is in /proc/sys/kernel/tainted and appears in crash reports.
**Usage:** "The kernel is tainted by a proprietary module, the maintainers may ask us to reproduce without it."
**Related:** kernel module, kernel oops and soft lockup, dmesg, DKMS
**Plain:** A mark saying the system core has been modified or has had an error, which matters when asking for help.
**Simple:** A broken seal on a device tells the repair shop that someone has been inside.

### LTS kernel (long-term support kernel)
**Meaning:** An upstream kernel release series that keeps receiving bug and security fixes for years. Server distributions build on such lines or maintain their own, often backporting features, so the version number alone doesn't show what is fixed.
**Usage:** "Stay on the distribution's LTS kernel unless you need a newer driver."
**Related:** Linux kernel, backport, LTS release (long-term support distribution), reboot required
**Plain:** A version of the system core that gets fixes for a long time, so servers can stay on it safely.
**Simple:** A phone model that keeps getting repairs and safety fixes for years after newer ones appear.

### glibc and musl
**Meaning:** Two implementations of the C standard library that most Linux programs rely on. glibc is used by most distributions, musl is smaller and used by Alpine. Binaries built for one generally don't run on the other without extra work.
**Usage:** "That prebuilt wheel is for glibc, on musl it compiles from source."
**Related:** Alpine Linux, shared library (.so, ldd), static linking, GLIBC_2.xx not found
**Plain:** The basic toolbox of functions that programs borrow from the system. There are two common, slightly different toolboxes.
**Simple:** Two socket sets, metric and imperial: a job designed around one doesn't fit the other.

### shared library (.so, ldd)
**Meaning:** Compiled code in .so files that the dynamic loader maps into programs at start, so many programs share one copy. ldd lists what a binary needs, though it shouldn't be run on untrusted files.
**Usage:** "ldd shows one library as not found, install the package that provides it."
**Related:** dynamic linker, ldconfig, glibc and musl, LD_LIBRARY_PATH
**Plain:** A bundle of ready-made functions that several programs use together. If it's missing, they won't start.
**Simple:** A shared toolbox in the hallway: no toolbox, no repairs for anyone who counts on it.

### GLIBC_2.xx not found
**Meaning:** A loader error saying a binary needs symbol versions from a newer glibc than the system has, typically because it was built on a newer distribution. Build on the oldest target system, use a matching base image or link statically.
**Usage:** "GLIBC version not found, the build runner is newer than the production server."
**Related:** glibc and musl, shared library (.so, ldd), base image, static linking
**Plain:** The program was built on a newer system than the one trying to run it.
**Simple:** A recipe written for an oven with a setting yours doesn't have.

### POSIX
**Meaning:** A family of standards describing a common interface for Unix-like systems, including system functions, the shell language and basic utilities. Scripts limited to POSIX features run on more systems than ones using Bash or GNU extensions.
**Usage:** "Keep the entrypoint POSIX, the image has no Bash."
**Related:** shell (Bash, Zsh), Bash script (shell script), BusyBox, system call (syscall)
**Plain:** A shared rulebook so that programs and commands behave much the same on Unix-like systems.
**Simple:** Standard road signs: a driver from elsewhere can still understand them.

### systemd-resolved and systemd-networkd
**Meaning:** Two optional systemd services. systemd-resolved handles name lookups with caching and per-interface DNS servers, queried with resolvectl. systemd-networkd configures interfaces from .network files and suits servers.
**Usage:** "Check resolvectl status, systemd-resolved is using the wrong DNS server on that interface."
**Related:** /etc/resolv.conf, ip command (ifconfig), systemd, NetworkManager
**Plain:** Two built-in helpers: one looks up addresses behind names, the other sets up the network connections.
**Simple:** One colleague answers "what's their number?", the other installs and configures the phones.

### systemd unit dependencies (Wants, Requires, After)
**Meaning:** Unit settings that declare relationships. Wants and Requires pull in another unit, softly or strictly, while After and Before only set the order. You often need both, and starting after a service doesn't mean it is ready for requests.
**Usage:** "You have Requires but no After, so both start at the same time."
**Related:** systemd unit, systemd target, systemd Restart= policy, readiness
**Plain:** Rules saying which services need each other and which must start first. These are two separate questions.
**Simple:** "Invite the drummer too" and "the drummer sets up first" are different instructions.

### systemd Restart= policy
**Meaning:** A service unit setting that says when systemd restarts the process, for example on-failure or always, with RestartSec as the pause in between. A manual systemctl stop doesn't trigger a restart.
**Usage:** "Set Restart=on-failure with a few seconds of RestartSec."
**Related:** systemd unit, start-limit-hit (Start request repeated too quickly), restartPolicy, watchdog
**Plain:** The rule for whether the system starts a service again after it crashes.
**Simple:** A stage manager told to send the performer back out after a stumble, but not after the show is called off.

### start-limit-hit (Start request repeated too quickly)
**Meaning:** systemd stops starting a unit that was started too often within a set interval and marks it failed. Fix the underlying crash, then run systemctl reset-failed and start it again.
**Usage:** "It says start request repeated too quickly, read the journal for the first crash."
**Related:** systemd Restart= policy, journalctl, systemd unit, CrashLoopBackOff
**Plain:** The system gave up on a service that kept failing right after every start.
**Simple:** A fuse that blows again and again: at some point you stop resetting it and look for the fault.

### systemd-analyze
**Meaning:** A tool for inspecting systemd itself: time shows boot duration, blame lists slow units, critical-chain shows what the boot waited for, and verify checks unit files. It also checks calendar expressions.
**Usage:** "Run systemd-analyze critical-chain, something delays the boot by a minute."
**Related:** systemd unit dependencies (Wants, Requires, After), journalctl, systemd timer, boot process
**Plain:** A diagnostic tool showing what made the computer start slowly and whether service files are written correctly.
**Simple:** A race timer with split times, showing which leg of the morning routine took longest.

### systemd-tmpfiles
**Meaning:** A systemd component that creates, sets permissions on and cleans up files and directories according to rules in tmpfiles.d, at boot and on a timer. It is used for runtime folders and age-based cleanup.
**Usage:** "Add a tmpfiles.d rule so the socket directory exists after every boot."
**Related:** /tmp directory, systemd timer, Unix domain socket, tmpfs
**Plain:** A built-in housekeeper that sets up temporary folders and throws out old temporary files by written rules.
**Simple:** A cleaner with a note: "set out fresh bins each morning, remove anything older than a week".

### user service (systemctl --user, lingering)
**Meaning:** A service managed by a per-user systemd instance and defined in the user's config directory, so no root is needed. It normally stops when the user's last session ends, unless lingering is enabled with loginctl enable-linger.
**Usage:** "The user service dies on logout, enable lingering for that account."
**Related:** systemd unit, systemctl, system user (service account), journalctl
**Plain:** A background program that belongs to one person's account, and can be allowed to keep running after they log out.
**Simple:** Your own alarm clock rather than the building's: you set it, and you decide whether it runs while you're away.

### runlevel
**Meaning:** A numbered operating mode from SysVinit, such as single-user, multi-user or graphical. systemd replaced runlevels with targets such as multi-user.target and graphical.target and keeps some compatibility names.
**Usage:** "Old docs say runlevel 3, on systemd that's the multi-user target."
**Related:** systemd target, OpenRC and SysVinit (other init systems), rescue mode (single-user mode), boot process
**Plain:** An older way of saying which mode a computer starts in, for example with or without a graphical screen.
**Simple:** The numbered settings on an old washing machine that newer ones replaced with named programs.

### OpenRC and SysVinit (other init systems)
**Meaning:** Alternatives to systemd as init system. SysVinit runs shell scripts by runlevel, and OpenRC adds dependency handling to script-based services; Alpine Linux and Gentoo use it. Commands and logging differ from systemd.
**Usage:** "No systemctl on that box, it's OpenRC, use rc-service."
**Related:** systemd, runlevel, Alpine Linux, PID 1
**Plain:** Other programs that can start a computer's services, simpler or older than the most common one today.
**Simple:** Different kinds of ignition: the car still starts, but you don't turn the same thing.

### ftrace and kprobes
**Meaning:** Kernel tracing facilities. ftrace records function calls and events through tracefs, and kprobes attach probes at almost any kernel instruction. perf and eBPF tools build on them to follow what the kernel does on a live system.
**Usage:** "Put a kprobe on that function and see who calls it."
**Related:** eBPF, perf (Linux perf), tracepoint, strace
**Plain:** Tools that let you watch what is happening inside the system core while it runs.
**Simple:** Temporary sensors clipped onto pipes inside a working building, to see when water flows where.
