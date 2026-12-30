# Containers

### Container image
**Meaning:** A read-only, layered filesystem bundle plus metadata (entrypoint, env, ports) from which containers are created. Identified by a digest and referenced by tag.
**Usage:** "The image is content-addressed, so the same tag can point at different bits next deploy."
**Related:** layer, digest, registry, OCI image spec
**Plain:** A container image is a read-only package of files plus start-up settings from which containers are made. It's built in layers, identified exactly by a fingerprint, and usually referred to by a name label.
**Simple:** A frozen ready-meal box: everything sealed inside with heating instructions on the back. Heat as many identical meals as you like.

### Image layer
**Meaning:** One diff of filesystem changes in an image. Layers are cached and shared between images, and are immutable once built.
**Usage:** "Each RUN creates a layer; squashing them shrinks the image but loses cache reuse."
**Related:** image, cache, copy-on-write, multi-stage build
**Plain:** An image layer is one set of file changes in a container image. Layers never change once built, and they're saved and shared between images to save time and space.
**Simple:** A cake built from stacked slices: if two cakes share the same bottom sponge, the bakery bakes it once and uses it for both.

### Content digest
**Meaning:** The SHA-256 hash of an image manifest or blob, the only fully reliable identity for what is running.
**Usage:** "We deploy by digest, never by tag, so rollbacks are exact."
**Related:** image, tag, immutable reference, supply chain
**Plain:** A content digest is a fingerprint calculated from an image's exact contents. It's the only fully reliable way to know exactly which image is running.
**Simple:** Two books share a title, but only the barcode tells you which exact printing you're holding.

### Image tag
**Meaning:** A human-readable pointer to a manifest, such as 1.4.2 or latest. Tags can be reassigned, so they are convenience, not identity.
**Usage:** "latest was reassigned and every new pod picked up the untested build."
**Related:** digest, registry, mutable reference
**Plain:** An image tag is a readable nickname for an image version, like 1.4.2 or latest. It can be moved to a different image, so it's a convenience, not a fixed identity.
**Simple:** A 'Today's special' sign on a café menu: yesterday it meant soup, today it means pasta.

### OCI (Open Container Initiative)
**Meaning:** The standards body defining the image format, the runtime spec and the distribution API, so images and runtimes interoperate.
**Usage:** "The image is OCI-compliant, so it runs on the same cluster with either runtime."
**Related:** OCI image spec, runtime-spec, distribution spec, CRI
**Plain:** The Open Container Initiative is a standards group that defines the container image format, how containers are run, and how images are shared, so different tools work together.
**Simple:** Every phone charger follows the same plug standard, so any charger fits any phone that follows it.

### OCI image spec
**Meaning:** The specification for image manifests, config JSON, layer tarballs and content-addressed blobs.
**Usage:** "We wrote the manifest by hand to check the OCI image spec fields the registry returns."
**Related:** image layer, manifest, distribution spec, media type
**Plain:** The OCI image spec describes exactly how a container image is packaged: its contents list, settings file, layer bundles, and files named by their fingerprints.
**Simple:** Shipping-container rules say exact sizes and where the label goes, so any port's crane can lift any container.

### OCI runtime spec (config.json)
**Meaning:** The specification of a container's execution environment: mounts, namespaces, cgroups, capabilities, seccomp and process arguments.
**Usage:** "runc reads config.json, so the seccomp and caps fields are what actually get applied."
**Related:** runc, seccomp, capabilities, rootfs
**Plain:** The OCI runtime spec describes the settings for running a container, stored in a config.json file: what's mounted, how it's isolated, resource limits, allowed actions and the command to start.
**Simple:** A stage manager's sheet listing which props are on stage, which doors are locked, and the actor's first line.

### Registry
**Meaning:** The store and API serving images by name, with blob storage, manifests and authentication. Private registries may add scanning and signing.
**Usage:** "The registry proxies upstream pulls and caches them for the cluster."
**Related:** repository, digest, pull policy, registry cache
**Plain:** A registry is a server that stores container images and hands them out by name, with login. Private ones may also check images for problems and verify who built them.
**Simple:** An app store for containers: you ask for an app by name and it sends you the right download.

### Repository (repo)
**Meaning:** A named collection of related images distinguished by tags, e.g. team/service. In a registry it is the namespace before the tag.
**Usage:** "The repo has 200 tags left over from CI; we only keep the last 30."
**Related:** registry, tag, garbage collection, retention policy
**Plain:** A repository is a named collection of related container images, like team/service, told apart by their tags. In a registry, it's the name part before the tag.
**Simple:** A photo album labelled 'Summer Trip' holding many photos, each with its own caption.

### Pull policy
**Meaning:** How a runtime decides whether to fetch an image: Always, IfNotPresent, or Never. On Kubernetes the default for mutable tags is Always.
**Usage:** "With IfNotPresent a local stale copy can win, so we use digests and Never in production."
**Related:** digest, image cache, kubelet, registry
**Plain:** A pull policy decides whether a container system downloads an image: always, only if it isn't already present, or never.
**Simple:** Before cooking, you either always buy fresh flour, buy only if the jar's empty, or never shop and use what's there.

### Dockerfile
**Meaning:** The recipe of instructions producing an image, each creating a layer in order with cache reuse keyed on content and instruction.
**Usage:** "Copy the dependency manifest before the source so the dependency layer stays cached."
**Related:** layer cache, multi-stage build, entrypoint, docker build
**Plain:** A Dockerfile is a recipe of steps that builds a container image. Each step adds a layer in order, and unchanged steps are reused from earlier builds.
**Simple:** A recipe card: boil water, add pasta, add sauce. If you already boiled water, you skip straight to the pasta.

### Build cache
**Meaning:** Reuse of previously computed layers or build steps whose inputs are unchanged, keyed by hash. Misordered instructions destroy the hit rate.
**Usage:** "One COPY of the whole repo before install is what killed our cache hits."
**Related:** layer, cache mount, buildkit, CI speed
**Plain:** A build cache reuses results of earlier build steps whose inputs haven't changed. Putting a frequently changing step too early forces every later step to run again.
**Simple:** If you repaint the bottom brick of a tower, every brick on top must be stacked again, even unchanged ones.

### Multi-stage build
**Meaning:** A Dockerfile with several FROM stages where earlier stages carry compilers and only the final artifacts reach the last stage. Keeps toolchains out of the runtime image.
**Usage:** "The build stage compiles the binary; the runtime stage is a scratch image with only that file."
**Related:** distroless, layer, image size, build args
**Plain:** A multi-stage build uses several stages in one Dockerfile. Early stages hold the heavy building tools, and only the finished output is copied into the final, smaller image.
**Simple:** A carpenter builds a chair in the workshop, then delivers just the chair, not the saws and sawdust.

### .dockerignore
**Meaning:** A filter excluding paths from the build context, shrinking upload and preventing secrets or local artifacts from entering the image.
**Usage:** "Without the ignore file the local node_modules was copied and overwrote the image's own."
**Related:** build context, image size, cache, secrets
**Plain:** .dockerignore is a file listing paths to leave out when building an image. It shrinks what gets sent and keeps secrets or local leftovers out of the image.
**Simple:** Packing for a trip with a 'don't pack' list on the door: no dirty laundry, no house keys.

### Build context
**Meaning:** The directory tarred and sent to the builder at the start of a build. Everything in it is potential input, whether or not it is used.
**Usage:** "A 4 GB build context made every CI build spend a minute uploading nothing useful."
**Related:** .dockerignore, buildkit, layer
**Plain:** The build context is the folder bundled up and sent to the builder when a build starts. Everything in it is sent, whether or not the build uses it.
**Simple:** Moving house by shipping your whole garage, junk included, even though the new place only needs the bike.

### Container runtime
**Meaning:** The software that actually creates and runs containers by configuring namespaces, cgroups and mounts. Splits into high-level managers and low-level executors.
**Usage:** "The runtime is chosen per node; the image does not care which one runs it."
**Related:** runc, containerd, CRI-O, OCI runtime spec
**Plain:** A container runtime is the software that actually creates and runs containers, setting up their isolation, limits and files. High-level parts manage things; low-level parts do the actual starting.
**Simple:** A theatre crew: the manager schedules shows and props, while a stagehand actually raises the curtain.

### runc
**Meaning:** The reference low-level OCI runtime. It consumes a bundle and config.json and execs the container process.
**Usage:** "runc is invoked per container and exits once the process is started; the shim holds the pipe."
**Related:** OCI runtime spec, containerd shim, cgroups, namespaces
**Plain:** runc is the standard low-level tool that starts a container. It reads a prepared folder and settings file, launches the container's process, and then exits.
**Simple:** A starter's pistol at a race: it fires once to start the runners, then has no further part.

### containerd
**Meaning:** The high-level daemon managing image pull, snapshotting, container lifecycle and shims, exposing a gRPC API. Kubernetes talks to it through the CRI plugin.
**Usage:** "We debug image pulls from containerd's own namespace with ctr rather than the node's Docker."
**Related:** CRI, runc, shim, ctr
**Plain:** containerd is a background program that downloads images, prepares their files, and starts, stops and tracks containers. Kubernetes talks to it through a standard plug-in.
**Simple:** A warehouse manager who orders boxes, unpacks them and tells workers when to start and stop.

### CRI-O
**Meaning:** A lightweight Kubernetes-native container runtime implementing the Container Runtime Interface directly with OCI runtimes.
**Usage:** "CRI-O is a drop-in for containerd on our nodes and does not bundle Docker tooling."
**Related:** CRI, containerd, runc, kubelet
**Plain:** CRI-O is a lightweight program that runs containers for Kubernetes, built directly to Kubernetes' standard runtime interface and handing the actual starting to standard low-level tools.
**Simple:** A taxi built only for one ride app: no radio or meter, just what the app needs to send rides.

### CRI (Container Runtime Interface)
**Meaning:** The gRPC API between kubelet and a container runtime, covering pod sandbox, image and container calls.
**Usage:** "Image pull errors appear in the CRI layer, before kubelet reports the pod event."
**Related:** kubelet, containerd, CRI-O, pod sandbox
**Plain:** The Container Runtime Interface is the standard way the Kubernetes node agent talks to a container runtime, with calls for pod setup, images and containers.
**Simple:** A universal TV remote's buttons work with any brand of TV, so you can swap TVs without learning new buttons.

### Shim
**Meaning:** A small per-container process that supervises the container, keeps the stdio pipes open and collects the exit status. It survives runtime restarts.
**Usage:** "The shim is what holds the container's stdout after containerd is restarted."
**Related:** containerd, runc, process supervision, PID 1
**Plain:** A shim is a tiny helper process for each container. It watches the container, keeps its input and output open, and records how it ended, even if the main runtime restarts.
**Simple:** A babysitter stays with the kid while parents step out; when they return, the babysitter tells them how the evening went.

### Container
**Meaning:** An isolated process tree launched from an image with its own filesystem view, namespaces and resource limits. Not a virtual machine: it shares the host kernel.
**Usage:** "One container is one main process plus its children and nothing more."
**Related:** image, namespace, cgroup, pod
**Plain:** A container is an isolated group of processes started from an image, with its own view of files and its own limits. Unlike a virtual machine, it shares the host's operating system core.
**Simple:** Apartments in one building: separate rooms and locked doors, but they all share the same foundation and plumbing.

### Copy-on-write (CoW) filesystem
**Meaning:** A filesystem that shares unchanged blocks and writes modified ones elsewhere. Container image layers exploit it for cheap instantiation.
**Usage:** "The container write layer is copy-on-write, so a fresh instance costs no disk until it writes."
**Related:** overlayfs, snapshotter, layer, image
**Plain:** A copy-on-write filesystem shares unchanged data between copies and only writes a separate copy of a piece when it's changed. Containers use this to start cheaply from shared image layers.
**Simple:** Classmates share one printed worksheet. Only the student who scribbles on a page gets a private photocopy of that page.

### overlayfs
**Meaning:** A union filesystem stacking read-only lower directories with a writable upper directory into one merged view. The usual container root filesystem.
**Usage:** "Deleting a file in the container creates a whiteout in the upper layer."
**Related:** container layer, CoW, snapshot, whiteout
**Plain:** overlayfs stacks read-only folders under one writable folder and shows them as a single merged folder. It's the usual way a container's files are put together.
**Simple:** Clear plastic sheets laid over a printed map; you draw on the top sheet, and you see everything combined.

### Whiteout file
**Meaning:** A marker in an upper layer recording that a file from a lower layer was deleted. Needed because layers are immutable.
**Usage:** "The whiteout explains why the package is gone from the merged view but still in the base image."
**Related:** overlayfs, image layer, union mount
**Plain:** A whiteout file is a marker in an upper layer saying a file from a lower layer was deleted. It's needed because lower layers can't be changed.
**Simple:** A sticky note over a recipe line saying 'skip this'. The line is still printed underneath, but you no longer follow it.

### Container filesystem write layer
**Meaning:** The per-container writable layer on top of the image. Discarding the container discards this data.
**Usage:** "Anything written to the write layer dies with the container, so state must go to a volume."
**Related:** overlayfs, ephemeral storage, volume, image
**Plain:** The write layer is a container's own writable space on top of its image. When the container is removed, everything written there is thrown away.
**Simple:** Writing on a hotel room whiteboard: the next guest finds it wiped clean.

### Named volume
**Meaning:** Persistent storage managed by the runtime and mounted into a container path, surviving container replacement.
**Usage:** "The database uses a named volume so a redeploy does not wipe the data."
**Related:** bind mount, tmpfs mount, persistent volume, docker volume
**Plain:** A named volume is storage managed by the container system and attached to a path inside a container. Its data stays when the container is replaced.
**Simple:** A gym locker you keep renting: change clothes, leave, come back tomorrow, and your stuff is still there.

### Bind mount
**Meaning:** Mounting a host directory into a container. Simple and fast, but couples the container to host paths and permissions.
**Usage:** "We bind-mounted the config read-only so a host edit takes effect on reload."
**Related:** volume, hostPath, read-only mount, SELinux label
**Plain:** A bind mount shares a folder from the host machine directly into a container. It's simple and fast, but the container then depends on that host's folder layout and permissions.
**Simple:** A shared shelf sits in the hallway between two flats. Whatever you put on it, your neighbour sees instantly, and you both rely on the hallway.

### tmpfs mount
**Meaning:** An in-memory mount for a container path, used for scratch, sockets or secrets that should never hit disk.
**Usage:** "The runtime socket goes in a tmpfs so credentials do not persist on the host."
**Related:** emptyDir memory, shared memory, volume
**Plain:** A tmpfs mount gives a container a folder that lives only in memory. It's used for scratch files or secrets that should never be saved to disk.
**Simple:** Writing a note on a steamy mirror: you can read it now, and it disappears when the room cools.

### Volume driver / CSI
**Meaning:** The plugin interface by which a container platform attaches and mounts external storage. Kubernetes implements it as the Container Storage Interface.
**Usage:** "The storage vendor ships a CSI driver so volumes attach from their array."
**Related:** CSI, persistent volume, storage class, mount
**Plain:** A plugin that lets a container platform connect outside storage and make it appear inside a container. Kubernetes uses a shared standard for these plugins called the Container Storage Interface.
**Simple:** A game console has a standard slot. Any brand of memory card that fits the slot can plug in and save games.

### Bridge networking
**Meaning:** The default container network: containers attach to a host virtual bridge, get private addresses and reach the outside via NAT.
**Usage:** "On bridge networking, reaching another container requires a published port."
**Related:** veth pair, NAT, port publishing, macvlan
**Plain:** The default way containers get online: each joins a virtual switch on the host computer and gets a private address. Outgoing traffic is translated to the host's address to reach the outside.
**Simple:** Hotel rooms have their own room numbers, but every letter mailed out leaves through the front desk with the hotel's address on it.

### Host networking
**Meaning:** Giving the container the host's network namespace directly, sharing its interfaces and port space with no NAT.
**Usage:** "The proxy runs with host networking because it needs the node's real source addresses."
**Related:** network namespace, port conflict, bridge networking, macvlan
**Plain:** A container uses the host computer's network directly instead of getting its own. It shares the host's network connections and port numbers, with no address translation in between.
**Simple:** A guest stays in your house and answers your own phone line, using your number instead of getting a separate one.

### None networking
**Meaning:** A networking mode with only a loopback interface, used for fully isolated batch jobs or sidecars wired in by other means.
**Usage:** "The offline job uses none networking so nothing can call out."
**Related:** loopback, network namespace, isolation
**Plain:** A network setting where a container can only talk to itself. It is used for fully cut-off batch jobs, or helpers connected some other way.
**Simple:** A writer works in a cabin with no phone or internet, so nothing can come in or go out while the book gets written.

### macvlan / ipvlan
**Meaning:** Container network drivers giving each container its own MAC or IP address on the parent interface, appearing as a separate host on the LAN.
**Usage:** "MAC addresses are leased per container, on macvlan kids stay on the segment."
**Related:** bridge networking, VLAN, DHCP, L2
**Plain:** Network drivers that give each container its own hardware or network address on the host's network card. Each container then looks like a separate computer on the local network.
**Simple:** Three kids share one bedroom, but each gets their own mailbox at the front gate, so mail carriers treat them as separate houses.

### Port publishing (-p)
**Meaning:** Mapping a host port to a container port, usually implemented by a NAT rule for the bridge network.
**Usage:** "-p 127.0.0.1:5432:5432 kept the database off the public interface."
**Related:** NAT, bridge networking, hostPort, port conflict
**Plain:** Connecting a port (a numbered entry point) on the host computer to a port inside a container. Traffic arriving at the host port is forwarded into the container, usually by an address-translation rule.
**Simple:** An apartment building's buzzer number 12 rings straight through to the tenant in room 5 upstairs.

### Container resource limit
**Meaning:** CPU and memory bounds applied through cgroups. CPU limits cause throttling; memory limits cause OOM kills.
**Usage:** "Setting a CPU limit lower than the request's burst need throttled every request."
**Related:** CFS throttling, OOMKilled, requests, cgroup v2
**Plain:** Caps on how much processor time and memory a container may use, enforced by the operating system. Hitting the processor cap slows the container down; going over the memory cap gets it killed.
**Simple:** A kid gets one hour of screen time and one shelf for toys. Use the hour slowly; overfill the shelf and toys get thrown out.

### CPU shares / CPU shares weight
**Meaning:** Relative CPU weight for contention, not a cap. Two containers with weights 1024 and 512 split spare CPU two to one.
**Usage:** "The batch container has low shares so it only uses idle cycles."
**Related:** cpu.weight, cpu.max, quality of service
**Plain:** A relative priority for processor time that only matters when containers compete, not a hard cap. A container with twice the weight gets twice as much of the spare processor time.
**Simple:** Two kids share leftover pizza. The older one gets two slices for every one the younger gets, but alone, either can eat it all.

### Memory limit / OOMKilled
**Meaning:** A hard memory ceiling whose overflow gets the container SIGKILLed, typically reported as exit code 137 with reason OOMKilled.
**Usage:** "The pod restarted with exit 137 and reason OOMKilled on the previous attempt."
**Related:** memory.max, exit code 137, memory limit, restart backoff
**Plain:** A hard ceiling on a container's memory. If the container goes over it, the system kills it immediately, usually reporting exit code 137 and the reason OOMKilled (out of memory).
**Simple:** A suitcase has a weight limit at the airport. Go over it and the bag is pulled off the plane, not just delayed.

### Privileged container
**Meaning:** A container granted all capabilities, device access and all LSM paths, effectively root on the node. A common and quiet security hole.
**Usage:** "The privileged debug pod can mount the host filesystem, so only use it for break-glass."
**Related:** CAP_SYS_ADMIN, device mapping, sandbox escape, seccomp
**Plain:** A container given every permission and full access to the host's devices, so it effectively acts as the host's top administrator. This is a common, easily missed security hole.
**Simple:** A hotel guest is handed the master key that opens every room, the safe and the staff office.

### Distroless image
**Meaning:** An image containing only the application and its runtime libraries, no shell, package manager or coreutils. Smaller and with less to patch and exploit.
**Usage:** "Distroless means no shell in the container, so debugging relies on ephemeral debug containers."
**Related:** image size, slim image, attack surface, multi-stage build
**Plain:** A container image holding only the app and the libraries it needs to run, with no command shell or package installer. It is smaller and has less to update or attack.
**Simple:** A lunchbox packed with just the sandwich and a napkin, no cutlery drawer or spare tools thrown in.

### Slim / scratch image
**Meaning:** A deliberately minimal base: scratch is completely empty, slim trims a distro to essentials. Both reduce CVEs and pull time but remove tooling.
**Usage:** "The scratch image has only the static binary, so it depends on nothing."
**Related:** distroless, static binary, image size, supply chain
**Plain:** A deliberately minimal starting image: scratch is completely empty, while slim is a trimmed operating system. Both mean fewer known security flaws and faster downloads, but fewer built-in tools.
**Simple:** Moving into an empty apartment versus one with only a bed and fridge. Less to clean, but you bring your own screwdriver.

### Rootless container
**Meaning:** A container run entirely by an unprivileged user using user namespaces, without a root daemon on the host. Reduces the impact of a runtime escape.
**Usage:** "Our CI runners use rootless containers so a breakout lands as an unprivileged user."
**Related:** user namespace, uid mapping, daemonless, security
**Plain:** A container run entirely by an ordinary user account, with no all-powerful background service on the host. If something breaks out of the container, it only gets that user's limited rights.
**Simple:** A guest who escapes the guest room still only holds a guest key, so the owner's locked rooms stay locked.

### Daemonless runtime
**Meaning:** A runtime that spawns containers directly from the CLI without a long-running central daemon, as Podman does.
**Usage:** "With a daemonless runtime the container can be managed by a systemd unit directly."
**Related:** rootless container, Podman, systemd, OCI runtime spec
**Plain:** A container tool that starts containers straight from the command you type, without a central background service always running. Podman works this way.
**Simple:** Ordering takeout by calling each restaurant directly, instead of going through one delivery app that must stay running.

### Image scanning
**Meaning:** Checking an image's packages and layers for known CVEs and misconfiguration, either at build, on push or continuously in the cluster.
**Usage:** "Admission rejects images that scanning flags with any critical fixable CVE."
**Related:** SBOM, vulnerability database, admission control, supply chain
**Plain:** Checking a container image's packages and layers for known security flaws and bad settings. This can happen when the image is built, when it is uploaded, or continuously while it runs.
**Simple:** Airport staff check each suitcase against a list of banned items before it can board.

### Image signing / attestation
**Meaning:** Cryptographically signing image digests and recording provenance attestations so consumers can verify who built what from which source.
**Usage:** "The admission policy only runs images whose signature matches our CI identity."
**Related:** digest, SBOM, Sigstore, trust policy
**Plain:** Attaching a cryptographic signature (a tamper-proof seal) to an image and recording how it was built. Users can then check who built it and from which source code.
**Simple:** A wine bottle has a sealed cork and a label naming the vineyard, so a buyer knows who made it and from which grapes.

### SBOM (software bill of materials)
**Meaning:** A machine-readable inventory of the components and versions inside an image or binary, used for vulnerability triage after a new CVE.
**Usage:** "The SBOM told us which running images contained the affected library within minutes."
**Related:** image scanning, provenance, supply chain, dependency inventory
**Plain:** A machine-readable list of every component and version inside an image or program. When a new security flaw is announced, teams search these lists to find what is affected.
**Simple:** A food label lists every ingredient, so when peanuts are recalled, you can quickly see which snacks contain them.

### Container garbage collection
**Meaning:** Reclaiming disk used by stopped containers, unused images and dangling layers according to a retention policy.
**Usage:** "The node hit disk pressure because nothing was garbage collecting the old images."
**Related:** image cache, disk pressure, kubelet eviction, registry GC
**Plain:** Freeing disk space by removing stopped containers, unused images and leftover image pieces, following rules about what to keep.
**Simple:** Clearing out old phone photos and apps you no longer use, keeping only the last month's, so the phone has space again.

### Container checkpoint/restore (CRIU)
**Meaning:** Freezing a running container's state to disk and restoring it later, possibly elsewhere. Used for live migration and fast pre-warm.
**Usage:** "We restore from a checkpoint so the JIT is already warm when the pod starts."
**Related:** time namespace, snapshot, migration, memory image
**Plain:** Saving a running container's full state to disk so it can be resumed later, possibly on another machine. It is used to move running work or start pre-warmed copies quickly.
**Simple:** You save a game mid-level, copy the save to a friend's console, and continue right where you stopped.

### Seccomp profile (container)
**Meaning:** The syscall allowlist applied to a container, shipped as a JSON file in the runtime spec and enforced by the kernel.
**Usage:** "The runtime default seccomp profile blocks mount, so we added exactly what the app needs."
**Related:** seccomp, capabilities, runtime default profile, hardening
**Plain:** A list of which low-level requests to the operating system (system calls) a container may make. The list ships as a file, and the operating system blocks anything not on it.
**Simple:** A kid's tablet only allows apps from a parent's approved list; tapping anything else does nothing.

### Container escape
**Meaning:** A breakout from container isolation to host privilege, usually via an exposed kernel interface, a privileged container or a mounted host path.
**Usage:** "The escape used a writable host socket mount rather than a kernel exploit."
**Related:** privileged container, CAP_SYS_ADMIN, kernel CVE, sandbox
**Plain:** Breaking out of a container's isolation to gain control of the host computer. It usually happens through an exposed operating system feature, a privileged container, or a host folder mounted inside.
**Simple:** A guest locked in one hotel room finds a connecting door left open and wanders into the manager's office.

### Namespace sharing between containers (pod)
**Meaning:** Co-located containers in one pod share network and optionally IPC namespaces, communicating over localhost and shared volumes.
**Usage:** "The sidecar and app share a network namespace, so the proxy is just localhost:8080."
**Related:** pod, sidecar, emptyDir, loopback
**Plain:** Containers grouped in one pod share a network and can optionally share other communication channels. They talk to each other as if on the same machine, and can share folders.
**Simple:** Roommates share one apartment and one front door, so they just call across the hallway instead of mailing letters.

### Sidecar container
**Meaning:** An auxiliary container running alongside the main one in the same pod to add functionality: proxy, log shipper, credential helper.
**Usage:** "The logging sidecar tails the shared volume and ships to the collector."
**Related:** pod, adapter, init container, shared volume
**Plain:** A helper container running next to the main app container in the same pod. It adds a feature such as forwarding traffic, shipping logs or fetching credentials.
**Simple:** A motorcycle with a sidecar: the rider drives, while the passenger reads the map and handles the tolls.

### Init container
**Meaning:** A container that runs to completion before the app containers start, used for setup such as migrations, permission fixes or fetching secrets.
**Usage:** "The init container waits for the database to accept connections before the app starts."
**Related:** pod, ordering, sidecar, entrypoint
**Plain:** A container that runs and finishes before the main app containers start. It handles setup jobs such as updating the database layout, fixing file permissions or fetching secrets.
**Simple:** Before a restaurant opens, a prep cook chops all the vegetables. Only when that's done do the chefs start cooking orders.

### Entrypoint vs command
**Meaning:** Entrypoint is the executable the image defines; command is the arguments that can be overridden at run time. Confusing the two produces silent no-ops.
**Usage:** "Their Dockerfile used CMD instead of ENTRYPOINT, so the override dropped the wrapper script."
**Related:** Dockerfile, Cmd, args, shell form
**Plain:** The entrypoint is the program an image always runs; the command is the arguments passed to it, which can be swapped at run time. Mixing them up can make changes silently do nothing.
**Simple:** A coffee machine always brews (entrypoint); the button you press picks espresso or latte (command).

### PID 1 behaviour in containers
**Meaning:** The container's first process must reap orphaned zombies and forward signals. Without an init shim, SIGTERM is not handled and shutdown stalls.
**Usage:** "We run a tiny init as PID 1 so SIGTERM actually reaches the app."
**Related:** zombie process, signal handling, tini, graceful shutdown
**Plain:** The first program in a container must clean up finished child programs and pass along signals like the shutdown request. Without a small helper doing this, shutdown can hang.
**Simple:** A building's front desk must relay the fire alarm to every office. If nobody's at the desk, workers never hear it and stay put.

### base image (FROM instruction)
**Meaning:** The parent container image a Dockerfile starts from, named in its FROM instruction, such as a minimal OS or language runtime image. Every later layer builds on it, so its size, updates and vulnerabilities carry into the final image.
**Usage:** "Switch the base image to the slim variant; the full one pulls in a compiler we don't need."
**Related:** Dockerfile, Container image, image layer, multi-stage build
**Plain:** The ready-made starting package a software container is built on top of, such as a basic operating system, before your own program is added.
**Simple:** Like buying a plain pizza base and adding your own toppings, instead of making the dough yourself.

### Docker
**Meaning:** The widely used toolchain for building, shipping and running containers: a CLI and daemon that build images from Dockerfiles, run them as isolated containers and push them to registries. It popularised containers and its image format led to the OCI standards.
**Usage:** "Just docker run the image locally and you'll get the exact same environment as CI."
**Related:** Container image, Dockerfile, Docker Compose (docker-compose.yml), container registry
**Plain:** A popular tool that packages a program together with everything it needs to run, so it works the same way on any computer.
**Simple:** Like a shipping container: whatever is inside, any ship, train or truck can carry it the same way.

### Docker Compose (docker-compose.yml, compose.yaml)
**Meaning:** A tool that defines a multi-container application, its services, networks and volumes, in one YAML file and starts or stops them together with docker compose up and down. Common for local development and small deployments.
**Usage:** "Run docker compose up and you get the app, Postgres and Redis wired together locally."
**Related:** Docker, Container image, YAML, Kubernetes
**Plain:** A tool that starts several connected software containers together, like an app plus its database, using one settings file.
**Simple:** A recipe card that lists every dish for a dinner and cooks them all together at the push of one button.

### BuildKit (docker buildx)
**Meaning:** The modern Docker image build engine, the default for docker build since Docker Engine 23 and extended by docker buildx; it runs independent build steps in parallel and supports advanced caching, build secrets and multi-platform images.
**Usage:** "Use buildx with a registry cache so CI builds reuse layers between runners."
**Related:** Dockerfile, Multi-stage build, multi-arch image (manifest list, image index)
**Plain:** The newer engine Docker uses to build container images. It does several steps at once and reuses earlier work to finish faster.
**Simple:** A kitchen where several cooks prepare dishes at once and reuse prepped ingredients instead of starting from scratch.

### container healthcheck (HEALTHCHECK)
**Meaning:** A command the container runtime runs periodically inside a container, defined in the Dockerfile or compose file, whose exit code marks the container healthy or unhealthy for restarts and dependency ordering.
**Usage:** "Add a HEALTHCHECK that curls /health so compose waits for the DB before starting the API."
**Related:** Health Check, Liveness probe, Docker Compose (docker-compose.yml, compose.yaml)
**Plain:** A small test that runs regularly inside a container to check the app is really working, not just switched on.
**Simple:** A nurse checking a patient's pulse every few minutes, not just seeing they're in bed.

### container orchestration
**Meaning:** Automating the deployment, scheduling, scaling, networking and self-healing of containers across a cluster of machines, with Kubernetes as the dominant system.
**Usage:** "Once we hit forty services, we needed container orchestration instead of SSH and scripts."
**Related:** Kubernetes cluster, Docker Swarm (swarm mode), Container
**Plain:** Software that manages many containers across many machines: starting them, spreading them out, adding more when busy and replacing ones that fail.
**Simple:** An air-traffic controller deciding which plane uses which runway, and rerouting when one is closed.

### container restart policy
**Meaning:** A rule telling the container runtime what to do when a container exits: never restart, restart only on failure, always restart, or restart unless explicitly stopped.
**Usage:** "Set restart: unless-stopped so the worker comes back after a host reboot."
**Related:** Container runtime, container healthcheck (HEALTHCHECK), systemd
**Plain:** A setting that decides whether a stopped container should automatically start again, and in which situations.
**Simple:** A lamp on a timer that switches itself back on after a power cut, unless you turned it off yourself.

### Docker socket (docker.sock)
**Meaning:** The Unix socket, usually /var/run/docker.sock, through which clients talk to the Docker daemon; any container with it mounted can control the daemon and effectively gain root on the host.
**Usage:** "Don't mount docker.sock into the CI container; that's root on the build host."
**Related:** Container escape, Docker, Rootless container
**Plain:** The private doorway programs use to give orders to Docker. Anything that can reach it can effectively take full control of the computer.
**Simple:** Handing someone the master key to the building just so they can open the mailroom.

### ephemeral container (debug container)
**Meaning:** A temporary container added to a running Kubernetes pod, for example with kubectl debug, to troubleshoot it with tools the original minimal image lacks; it shares the pod's namespaces and is never restarted.
**Usage:** "The image is distroless, so attach an ephemeral container with busybox to poke around."
**Related:** kubectl, Distroless image, Pod sandbox
**Plain:** A short-lived helper container slipped into a running app to inspect it, bringing tools the app itself doesn't include.
**Simple:** A mechanic plugging a diagnostic device into a running car instead of taking the engine apart.

### exit code 137 (SIGKILL)
**Meaning:** A process exit status of 128 plus signal 9, meaning it was forcibly killed with SIGKILL; in containers it most often indicates the out-of-memory killer hit the memory limit.
**Usage:** "Exit code 137 again, so the worker is blowing past its 512 MiB limit."
**Related:** exit code, OOM killer, Memory limit / OOMKilled
**Plain:** A number a program reports when it was forced to stop without warning. In containers it usually means the program used more memory than allowed.
**Simple:** A referee's red card: the player didn't leave on their own, they were sent off.

### layer caching (Docker build cache)
**Meaning:** Reusing unchanged image layers from earlier builds; since a changed instruction invalidates all layers after it, Dockerfiles copy dependency manifests and install packages before copying frequently changing source code.
**Usage:** "Copy package.json first so editing a source file doesn't invalidate the npm install layer."
**Related:** Image layer, Dockerfile, Build cache
**Plain:** Saving finished build steps so the next build can skip them. Steps that rarely change go first, so small edits don't force everything to rebuild.
**Simple:** Baking: if only the icing changes, keep yesterday's cake layers and just redo the top.

### image pull secret
**Meaning:** Stored registry credentials that a container runtime or Kubernetes uses to authenticate when pulling images from a private registry, referenced from a pod or service account.
**Usage:** "The pod's stuck in ImagePullBackOff because the namespace has no image pull secret."
**Related:** ImagePullBackOff (ErrImagePull), Artifact Registry, Service Account / Workload Identity
**Plain:** A saved login that lets the system download app packages from a private storage place.
**Simple:** A members' card you show at a private warehouse before they hand you the goods.

### daemonless image build (Kaniko, Buildah)
**Meaning:** Building container images without a privileged Docker daemon, by running the Dockerfile steps in user space inside a normal container. It is common in Kubernetes-based CI. Google archived the original Kaniko project in 2025, so Buildah and rootless BuildKit are the usual choices.
**Usage:** "Our CI runs on Kubernetes, so we build images with a daemonless builder instead of Docker-in-Docker."
**Related:** Docker socket (docker.sock), Rootless container, Dockerfile
**Plain:** Making container packages without needing the powerful background Docker service, so builds can run safely inside ordinary, locked-down containers.
**Simple:** Baking bread with a portable oven instead of needing access to the restaurant's main kitchen.

### multi-arch image (manifest list, image index)
**Meaning:** A single image tag pointing to an index of platform-specific images, such as amd64 and arm64, from which the runtime automatically pulls the variant matching the host.
**Usage:** "Publish a multi-arch image so the same tag runs on Graviton nodes and developer Macs."
**Related:** Image tag, BuildKit (docker buildx), Container image
**Plain:** One name for a container package that actually holds versions for different kinds of processors. Each computer automatically gets the version that fits it.
**Simple:** One shoe order that delivers the right size to each family member automatically.

### Podman
**Meaning:** A daemonless, Docker-compatible container engine that runs containers as ordinary child processes, supports rootless operation by default and can group containers into pods.
**Usage:** "Podman takes the same CLI flags, so alias docker=podman mostly just works."
**Related:** Docker, Rootless container, Container runtime
**Plain:** A free tool for running containers, much like Docker, but without a background service and able to run safely without administrator rights.
**Simple:** A cordless drill: does the same job as the corded one, without being plugged into the wall.

### Docker Swarm (swarm mode)
**Meaning:** Docker's built-in clustering and orchestration mode that joins hosts into a swarm and runs declared services with replicas, rolling updates and an overlay network; simpler but far less used than Kubernetes.
**Usage:** "For three hosts, Swarm was enough; we'll move to Kubernetes when we outgrow it."
**Related:** container orchestration, Docker Compose (docker-compose.yml, compose.yaml), Kubernetes cluster
**Plain:** Docker's simple built-in way to run containers across several computers as one group, keeping the right number running.
**Simple:** A small team captain coordinating a few players, versus a full coaching staff running a league.

### ARG vs ENV (Dockerfile build and runtime variables)
**Meaning:** Two Dockerfile instructions for variables. ARG exists only during the build, while ENV stays in the image and is visible to the running container. Neither is safe for secrets, because values can be read from the image or its history.
**Usage:** "The API URL is empty at runtime because it was declared as ARG, not ENV."
**Related:** Dockerfile, build secret, environment variable, Image layer
**Plain:** One setting applies only while the package is being built, the other also when the program runs.
**Simple:** ARG is a note to the builder, ENV is a sign screwed to the finished house.

### exec form vs shell form (ENTRYPOINT and CMD syntax)
**Meaning:** The two ways to write a container's start command. The exec form is a JSON array and runs the program directly, while the shell form wraps it in a shell that becomes PID 1 and often does not pass on stop signals. The app is then killed after the grace period.
**Usage:** "Every deploy hangs ten seconds because CMD uses shell form and SIGTERM never reaches the app."
**Related:** Entrypoint vs command, PID 1 behaviour in containers, Graceful termination, tini
**Plain:** Two spellings for starting a program. With one of them the program may never hear the request to stop.
**Simple:** Telling the cook directly to close up, versus telling a doorman who forgets to pass it on.

### tini (container init process, docker run --init)
**Meaning:** A tiny init program that runs as PID 1 in a container, forwards signals to the application and cleans up zombie processes. It is needed when the application starts child processes but was not written to act as init.
**Usage:** "The container collects zombie processes from the headless browser, start it with --init."
**Related:** PID 1 behaviour in containers, zombie process, exec form vs shell form, orphan process
**Plain:** A small helper that starts first in the container, passes messages on and tidies up finished processes.
**Simple:** A school caretaker who relays the fire bell and locks up after the last pupil.

### build secret (RUN --mount=type=secret)
**Meaning:** A BuildKit feature that makes a token or key available to one build step without storing it in any image layer. Copying a secret in and deleting it later does not help, because the earlier layer still contains it.
**Usage:** "Pass the registry token as a build secret, it's readable in the image history right now."
**Related:** BuildKit, Image layer, ARG vs ENV, Secret Scanning
**Plain:** A password is lent to one building step and never ends up in the finished package.
**Simple:** Lending the painter your key for the morning instead of cementing it into the wall.

### pull-through cache (registry mirror)
**Meaning:** A registry that fetches images from an upstream registry on first request and serves later pulls from its own copy. It speeds up builds, avoids upstream rate limits and keeps deployments working when the upstream is down.
**Usage:** "CI keeps hitting the Docker Hub limit, so point the runners at a pull-through cache."
**Related:** Registry, Pull policy, Artifact Registry, 429 Too Many Requests
**Plain:** A local store keeps a copy of each package after its first download, so later downloads are quick.
**Simple:** The corner shop orders a rare tea once and from then on has it on the shelf.

### dangling image (docker image prune, docker system prune)
**Meaning:** An image without a tag, typically left over when a rebuild gives the tag to a new image. Dangling images and build cache slowly fill the disk of build hosts until pruned. Pruning volumes as well can delete real data.
**Usage:** "The runner's disk is full of dangling images, so schedule a prune, but leave the volumes alone."
**Related:** Container garbage collection, Image tag, Build cache, Named volume
**Plain:** Old, nameless leftovers of earlier versions that take up storage space.
**Simple:** Empty paint tins piling up in the shed because each new coat got a fresh tin.

### hardened image (minimal secure base image)
**Meaning:** A base image stripped of unneeded packages, rebuilt often to fix known vulnerabilities and usually shipped with an SBOM and signature. The lack of a shell or package manager shrinks the attack surface but makes debugging inside the container harder.
**Usage:** "Moving to a hardened image cut the scanner report from two hundred findings to three."
**Related:** Distroless image, SBOM, Image scanning, ephemeral container
**Plain:** A starting package with only the bare essentials, kept up to date so there is little to attack.
**Simple:** A tent with one zip instead of a house with twenty windows to check.

### Trivy and Grype (vulnerability scanners)
**Meaning:** Open-source scanners that compare the packages in container images, file systems or repositories with databases of known vulnerabilities. They report what is present, not what is exploitable, so results need triage.
**Usage:** "Fail the build on fixable criticals from Trivy only, otherwise nobody reads the report."
**Related:** Image scanning, SBOM, CVE, hardened image
**Plain:** Programs that check software packages for known security holes.
**Simple:** Checking your kitchen cupboards against the official list of recalled products.

### Cosign (Sigstore, keyless signing)
**Meaning:** A tool for signing and verifying container images and other artifacts. In keyless mode it uses a short-lived certificate tied to an identity such as a CI workflow and logs the signature publicly, so no long-lived key must be guarded. Signing helps only if deployment verifies it.
**Usage:** "The cluster rejects anything that isn't signed by our release workflow with Cosign."
**Related:** Image signing / attestation, SLSA, Artifact Provenance, Kyverno and Gatekeeper
**Plain:** It puts a verifiable seal on software packages, so you can check who built them.
**Simple:** A notary's stamp that names who signed and when, entered in a public register.

### Cloud Native Buildpacks (buildpacks, pack)
**Meaning:** A way to turn source code into a container image without a Dockerfile. Buildpacks detect the language, install the runtime and dependencies, and can swap the base image later without a full rebuild. Unusual setups are harder to fit in.
**Usage:** "Forty services, forty slightly wrong Dockerfiles. Let's try buildpacks."
**Related:** Dockerfile, Container image, base image, IaaS / PaaS / SaaS
**Plain:** A tool looks at your program and packs it by itself, without step-by-step instructions.
**Simple:** A removal firm that sees your furniture and brings the right boxes unasked.

### Quadlet (Podman systemd units)
**Meaning:** A Podman feature that describes containers, volumes and networks in small unit-like files, from which systemd services are generated. Containers on a single host then start at boot, restart and log like any other service, with no extra daemon.
**Usage:** "For one box, a Quadlet file is enough: systemd restarts the container and journald has the logs."
**Related:** Podman, systemd, Docker Compose, Unit file
**Plain:** A short file tells the operating system to run a container like any ordinary background service.
**Simple:** Adding the new machine to the caretaker's existing daily round instead of hiring someone for it.

### docker exec (shell into a container)
**Meaning:** A command that starts an additional process, often a shell, inside a running container. It is meant for inspection only: changes made there vanish when the container is replaced and exist in no image or repository.
**Usage:** "Use docker exec to look at the config, but make the fix in the image."
**Related:** Container, ephemeral container, Container filesystem write layer, immutable infrastructure
**Plain:** It lets you step into a running package to look around. Changes made there do not last.
**Simple:** Rearranging the furniture in a hotel room: by the next guest it is all back.
