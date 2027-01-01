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

### containerization
**Meaning:** Packaging an application with its libraries and configuration defaults into an image that runs as an isolated process sharing the host's kernel. The same image behaves consistently across machines with a compatible CPU and kernel.
**Usage:** "We're containerizing the old service so it stops depending on that one hand-tuned server."
**Related:** docker build, Docker Engine (dockerd), image size (image bloat), non-root container
**Plain:** Putting a program in a sealed package with everything it needs, so it runs the same on different computers.
**Simple:** A lunch box with food and cutlery inside: wherever you open it, you have what you need to eat.

### image size (image bloat)
**Meaning:** How much data a container image adds up to. Extra build tools, caches and files slow pushes, pulls and startup and give vulnerabilities more places to hide. Multi-stage builds and smaller base images reduce it.
**Usage:** "The image is two gigabytes because the compiler and the test data ship with it."
**Related:** dive (image layer explorer), Alpine image (musl base image), docker history
**Plain:** A package that carries things it doesn't need takes longer to move around and has more that can go wrong.
**Simple:** Going on a day trip with your entire wardrobe: slow to carry, and more to lose.

### image digest pinning (pin by digest)
**Meaning:** Referring to an image by its content hash, as in name@sha256:..., instead of only by tag. The exact same content is pulled every time, so updates, including security fixes, must be made deliberately.
**Usage:** "Pin the base image by digest and let Renovate bump it in a pull request."
**Related:** latest tag, Dependabot and Renovate (dependency update bots), image tagging scheme (commit SHA tag), supply chain attack (CI/CD compromise)
**Plain:** You ask for a package by its unique fingerprint, so it can't be swapped for something else under the same name.
**Simple:** Ordering a book by the exact printing rather than just the title, which might get a new edition.

### latest tag
**Meaning:** The tag Docker assumes when none is given. It is an ordinary label that doesn't have to point to the newest version, and it can move, so two machines may run different images under the same name.
**Usage:** "Prod is on latest and nobody knows which build that actually is."
**Related:** image digest pinning (pin by digest), image tagging scheme (commit SHA tag), docker tag
**Plain:** "latest" is just a default name on a package. It doesn't guarantee you get the newest one.
**Simple:** A folder called "final" on a desktop: it says nothing about whether a newer file exists elsewhere.

### image tagging scheme (commit SHA tag)
**Meaning:** A naming convention for image tags, commonly the Git commit hash, sometimes alongside a version number. It lets anyone trace a running container back to its source, provided tags are never reused.
**Usage:** "The tag is the commit SHA, so just check out that commit to see what's running."
**Related:** image digest pinning (pin by digest), latest tag, build number, docker tag
**Plain:** Each package is named after the exact version of the code it was made from.
**Simple:** A batch code on a food package that tells you exactly which production run it came from.

### Docker Hub
**Meaning:** Docker's hosted image registry and the default one used when an image name has no registry host. It holds official and community images, and pull limits depend on whether and how you are signed in.
**Usage:** "Log in to Docker Hub in CI so we don't hit the anonymous pull limit."
**Related:** Docker Official Image, toomanyrequests (Docker Hub rate limit), GitHub Container Registry (GHCR), docker push and docker pull
**Plain:** A big online library of ready-made application packages that the container tool looks in first.
**Simple:** The default app store on a phone: when you name an app, that's where it searches.

### Docker Official Image
**Meaning:** A curated set of images on Docker Hub, such as nginx, postgres and python, maintained through a review process with Docker. Their names have no user or organization prefix, and they are common base images.
**Usage:** "Start from the official python image, not a random one with a similar name."
**Related:** Docker Hub, Alpine image (musl base image), image digest pinning (pin by digest)
**Plain:** A vetted starter package for popular software, kept up to date under a shared set of rules.
**Simple:** The brand's own replacement part, rather than a look-alike from an unknown seller.

### toomanyrequests (Docker Hub rate limit)
**Meaning:** The registry error returned with HTTP status 429 when pull limits are exceeded, often by CI runners pulling anonymously from shared IP addresses. Authenticating, caching or mirroring images fixes it.
**Usage:** "The build failed with toomanyrequests, our runners all share one outgoing address."
**Related:** Docker Hub, docker login, Nexus and Artifactory (repository managers)
**Plain:** The image library refuses more downloads for a while because too many came from you.
**Simple:** A free water station limiting refills per group, so a crowd arriving in one bus runs out quickly.

### docker run
**Meaning:** The command that creates a new container from an image and starts it, pulling the image first if it isn't present. Options set ports, volumes, environment variables and whether it runs in the background.
**Usage:** "docker run --rm -it gives you a throwaway shell in that image."
**Related:** docker ps, docker stop and docker kill, docker logs, port is already allocated (port conflict)
**Plain:** This command starts a fresh running copy of a packaged application.
**Simple:** Using a cake mold to bake a new cake: each run makes another one from the same mold.

### docker build
**Meaning:** The command that creates an image by executing a Dockerfile's instructions with files from the build context. Unchanged layers are reused from cache, and a .dockerignore file keeps unwanted files out of the context.
**Usage:** "docker build is slow because the context includes node_modules, add a .dockerignore."
**Related:** RUN instruction, COPY and ADD, cache mount (RUN --mount=type=cache), Docker Bake (docker buildx bake)
**Plain:** This command follows a written recipe and turns your files into a ready-to-run package.
**Simple:** Packing a meal kit by following the card: gather the ingredients, prepare them, seal the box.

### docker ps
**Meaning:** The command that lists containers with their image, status, ports and names. It shows running ones by default, and -a includes stopped ones, which is where crashed containers turn up.
**Usage:** "It's not in docker ps, try docker ps -a and look at the exit code."
**Related:** docker logs, docker inspect, exit code 0 (container exits immediately)
**Plain:** A command that shows which packaged applications are running right now.
**Simple:** A list of occupied hotel rooms, with an option to also see who has already checked out.

### docker logs
**Meaning:** The command that prints what a container's main process wrote to standard output and standard error, including from stopped containers that still exist. It depends on the logging driver, and files written inside the container don't appear.
**Usage:** "Run docker logs -f while you hit the endpoint."
**Related:** docker ps, docker inspect, exit code 0 (container exits immediately)
**Plain:** A command that shows the messages a packaged application printed while running.
**Simple:** Reading the notes someone called out loud while working. What they only wrote in a private notebook isn't included.

### docker inspect
**Meaning:** The command that returns detailed JSON about a container, image, volume or network, such as mounts, environment variables, IP address, exit code and health status. A format template extracts single fields.
**Usage:** "docker inspect shows it was killed for running out of memory."
**Related:** docker logs, docker ps, docker history
**Plain:** A command that prints every technical detail about one package or running copy.
**Simple:** A car's full service record, with every setting and the note on why it last stopped.

### docker stop and docker kill
**Meaning:** docker stop sends the main process a termination signal, SIGTERM by default, and forces it with SIGKILL after a grace period. docker kill sends SIGKILL immediately unless another signal is given, so the process can't clean up.
**Usage:** "Use stop, not kill, so the database can flush to disk."
**Related:** docker run, docker ps, connection draining (deregistration delay)
**Plain:** Stop asks a running application to finish up and quit. Kill ends it on the spot.
**Simple:** Telling guests the party is ending in ten seconds versus switching off the power.

### docker cp
**Meaning:** The command that copies files or directories between the host and a container's filesystem, even if the container is stopped. Changes made this way are lost when the container is replaced, so it suits debugging, not delivery.
**Usage:** "Grab the crash dump with docker cp before you remove the container."
**Related:** VOLUME instruction, docker commit, docker inspect
**Plain:** A command that moves files into or out of a packaged application's private space.
**Simple:** Passing a document through a hatch into a sealed room, or getting one handed back out.

### docker stats
**Meaning:** The command that shows a live view of CPU, memory, network and disk input and output per running container. It helps spot a container near its memory limit, but keeps no history.
**Usage:** "Watch docker stats while the import runs and see which container grows."
**Related:** docker ps, docker inspect, Docker disk usage (docker system df, /var/lib/docker)
**Plain:** A live meter showing how much of the computer each running application is using.
**Simple:** The household power meter per appliance: you see who is drawing right now, not last week.

### docker login
**Meaning:** The command that authenticates to a registry and saves the credentials for later push and pull. Without a credential helper they may be stored only base64 encoded in the config file, and CI should pass secrets with --password-stdin.
**Usage:** "The push says denied, did you docker login to the right registry?"
**Related:** docker push and docker pull, Docker Hub, GitHub Container Registry (GHCR)
**Plain:** Signing in to an online package store so you're allowed to download and upload.
**Simple:** Showing your library card once at the desk, after which you can borrow and return.

### docker push and docker pull
**Meaning:** docker push uploads a tagged image to a registry, and docker pull downloads one. Only layers the other side lacks are transferred, and the registry is determined by the image name.
**Usage:** "Push it from your machine and pull it on the server."
**Related:** docker tag, docker login, Docker Hub, docker save and docker load
**Plain:** Commands for sending a packaged application to an online store and fetching it from there.
**Simple:** Updating a shared photo album: only the pictures the other side doesn't already have get sent.

### docker tag
**Meaning:** The command that gives an existing image an additional name without copying it. Adding a registry host and repository to the name determines where a later push will send it.
**Usage:** "Tag it with the registry path first, otherwise push tries Docker Hub."
**Related:** docker push and docker pull, image tagging scheme (commit SHA tag), latest tag
**Plain:** Adding another label to a package you already have.
**Simple:** Sticking a shipping label on a box: the contents stay the same, but now it knows where to go.

### docker save and docker load
**Meaning:** docker save writes one or more images, with their layers and tags, to a tar archive, and docker load imports it. Used to move images to machines without registry access. It differs from export, which flattens a container's filesystem.
**Usage:** "The customer network is offline, so we docker save the images onto a drive."
**Related:** docker push and docker pull, docker commit, docker tag
**Plain:** Packing application packages into a single file you can carry, then unpacking them on another computer.
**Simple:** Copying music onto a USB stick for a car that has no internet.

### docker commit
**Meaning:** The command that creates an image from a container's current filesystem changes. The result has no record of how it was made and can't be rebuilt reliably, so a Dockerfile is preferred except for quick debugging snapshots.
**Usage:** "Someone docker committed the fix, and now nobody knows what's in that image."
**Related:** docker build, docker history, reproducible build
**Plain:** Saving a changed running application as a new package. It is quick, but nobody can see how it was put together.
**Simple:** Freezing a soup you kept adjusting by taste: you have the soup, but no recipe to make it again.

### docker history
**Meaning:** The command that lists an image's layers with the instruction that created each one and its size. It helps find bloat, and it can also reveal secrets passed as build arguments.
**Usage:** "docker history shows a single COPY adding eight hundred megabytes."
**Related:** dive (image layer explorer), image size (image bloat), RUN instruction
**Plain:** A command that shows the steps that built a package and how big each step made it.
**Simple:** An itemized receipt showing which purchase made the total so high.

### Docker context
**Meaning:** A saved set of connection settings that tells the Docker CLI which engine to talk to, such as the local one or a remote host over SSH. Commands affect whichever context is active.
**Usage:** "Check docker context ls, you might be removing containers on the server."
**Related:** Docker Engine (dockerd), Docker Desktop, OrbStack and Colima (Docker Desktop alternatives)
**Plain:** A named setting for which computer your container commands are sent to.
**Simple:** The input button on a TV remote: same buttons, but they act on whichever device is selected.

### Docker Desktop
**Meaning:** Docker's application for Mac, Windows and Linux that bundles the engine, CLI, build tools and Compose with a graphical interface, running containers in a lightweight virtual machine. Professional use in larger organizations needs a paid subscription.
**Usage:** "Give Docker Desktop more memory, the VM is what's running out."
**Related:** OrbStack and Colima (Docker Desktop alternatives), Docker Engine (dockerd), Docker context
**Plain:** An app that lets you run containers on an everyday computer, with a window to manage them.
**Simple:** A game console emulator on a laptop: a pretend machine inside so that software meant for another system can run.

### OrbStack and Colima (Docker Desktop alternatives)
**Meaning:** Tools that run Linux containers on a Mac in a lightweight virtual machine and work with the usual Docker CLI. OrbStack is a commercial app, while Colima is an open source command-line tool.
**Usage:** "I switched to Colima, my docker commands work the same."
**Related:** Docker Desktop, Docker context, Docker Engine (dockerd)
**Plain:** Other programs that do the job of Docker's desktop app, letting a Mac run containers.
**Simple:** Two other brands of travel adapter: different boxes, but your plug fits and works the same.

### Docker Engine (dockerd)
**Meaning:** The client-server core of Docker: the dockerd daemon exposes an API, manages images, containers, networks and volumes, and uses containerd and a low-level runtime to start containers. The docker command is only a client of it.
**Usage:** "The CLI is installed, but dockerd isn't running."
**Related:** Cannot connect to the Docker daemon, nerdctl and ctr, crun and youki (alternative OCI runtimes), Docker context
**Plain:** The background program that does the actual work of running containers when you type commands.
**Simple:** A waiter takes your order, but the kitchen cooks it. The engine is the kitchen.

### nerdctl and ctr
**Meaning:** Command-line clients for containerd. nerdctl offers a Docker-like interface, including Compose support, while ctr ships with containerd as a low-level debugging tool with a less friendly interface.
**Usage:** "There's no Docker on that node, use nerdctl to look at the containers."
**Related:** crictl, Docker Engine (dockerd), crun and youki (alternative OCI runtimes)
**Plain:** Two tools for controlling containers without Docker, one comfortable and one bare-bones.
**Simple:** A proper TV remote versus the tiny buttons on the back of the set, both controlling the same screen.

### crictl
**Meaning:** A command-line tool for inspecting and debugging runtimes that implement Kubernetes' Container Runtime Interface, used on a node to list pods, containers and images and read logs. Containers created with it by hand may be removed by the kubelet.
**Usage:** "The API server is down, so SSH in and check with crictl ps."
**Related:** nerdctl and ctr, Docker Engine (dockerd), docker ps
**Plain:** A repair tool for looking at the containers on one machine of a Kubernetes cluster.
**Simple:** A mechanic's diagnostic reader plugged straight into one car when the fleet dashboard is offline.

### crun and youki (alternative OCI runtimes)
**Meaning:** Low-level runtimes that follow the Open Container Initiative (OCI) specification and can replace runc, the component that sets up namespaces and cgroups and starts the process. crun is written in C and youki in Rust.
**Usage:** "Podman on this host uses crun instead of runc."
**Related:** Docker Engine (dockerd), nerdctl and ctr, containerization
**Plain:** Different versions of the small engine part that actually starts a container, all following the same standard.
**Simple:** Several brands of spark plug that fit the same socket and do the same job.

### Cannot connect to the Docker daemon
**Meaning:** The error the Docker CLI prints when it can't reach the engine. Common causes are a stopped daemon, no permission on its socket, or a wrong DOCKER_HOST or context.
**Usage:** "Cannot connect to the Docker daemon in CI usually means the job has no engine available."
**Related:** Docker Engine (dockerd), Docker context, Docker-in-Docker (DinD)
**Plain:** The command you typed couldn't reach the background program that does the work.
**Simple:** Pressing a doorbell with nobody home, or being at the wrong house altogether.

### port is already allocated (port conflict)
**Meaning:** A start failure because the requested host port is already taken, by another container or a program on the host. Stop the other listener or map a different host port. The port inside the container can stay the same.
**Usage:** "Port is already allocated, my local Postgres is still running on 5432."
**Related:** docker run, EXPOSE, docker ps, container name conflict
**Plain:** Two programs want the same numbered entrance on the computer, and only one can have it.
**Simple:** Two shops can't share one street number. The second one has to take another.

### Docker disk usage (docker system df, /var/lib/docker)
**Meaning:** Docker keeps images, containers, volumes and build cache on the host, traditionally under /var/lib/docker on Linux, while newer installs keep image data in containerd's own directory. docker system df shows what uses space, and prune commands free it. Pruning volumes deletes data.
**Usage:** "The disk is full, run docker system df before you prune anything."
**Related:** image size (image bloat), VOLUME instruction, docker history
**Plain:** Old packages, leftovers and logs pile up and can fill the computer's storage.
**Simple:** A garage filling with empty boxes and spare parts: check the shelves before throwing things out, or you may toss something you need.

### exec format error
**Meaning:** The kernel's error when it can't execute a file in its format. With containers it usually means the image was built for another CPU architecture, such as arm64 run on amd64, or an entry script lacks a shebang line.
**Usage:** "Exec format error on the server because I built the image on my ARM laptop."
**Related:** QEMU emulation builds (binfmt), exit code 127 and 126, static binary in scratch image
**Plain:** The computer was handed a program it can't understand, often one made for a different kind of processor.
**Simple:** Trying to play a vinyl record in a CD player.

### exit code 127 and 126
**Meaning:** Shell conventions also used by Docker: 127 means the command wasn't found, and 126 means it was found but couldn't be executed, for example because the execute permission is missing.
**Usage:** "Exit 127, that base image doesn't have bash, use sh."
**Related:** exec format error, exit code 0 (container exits immediately), Alpine image (musl base image)
**Plain:** Number codes saying the program either isn't there or is there but isn't allowed or able to run.
**Simple:** 127: the tool isn't in the drawer. 126: it's in the drawer, but locked in its case.

### exit code 0 (container exits immediately)
**Meaning:** A container lives only as long as its main process. If that process finishes successfully, for instance a script that ends or a server that forks into the background, the container stops with exit code 0.
**Usage:** "It exits with 0 right away because the web server daemonizes, run it in the foreground."
**Related:** docker ps, docker logs, docker run
**Plain:** The application finished its job without errors, so its container closed. That's a problem only if it was meant to keep running.
**Simple:** A taxi meter that stops when the ride ends: nothing broke, there's just nothing left to do.

### container name conflict
**Meaning:** The error when docker run or create asks for a name another container already has, even a stopped one. Remove or rename the old container, or use --rm for throwaway runs.
**Usage:** "The name is still taken by yesterday's stopped container, remove it and rerun."
**Related:** docker ps, docker run, port is already allocated (port conflict)
**Plain:** You can't have two containers with the same name, even if one of them is switched off.
**Simple:** A seat with a coat left on it is still taken, although nobody is sitting there.

### COPY and ADD
**Meaning:** Dockerfile instructions that put files into the image. COPY copies from the build context or another stage. ADD can also fetch URLs and unpacks local tar archives, so COPY is preferred unless you need that behavior.
**Usage:** "Copy the lock file first, so the dependency layer stays cached."
**Related:** docker build, WORKDIR, RUN instruction
**Plain:** Instructions that place your files inside the package being built.
**Simple:** COPY puts items into the suitcase as they are. ADD may also unzip a bundle on the way in.

### RUN instruction
**Meaning:** A Dockerfile instruction that executes a command while the image is built and saves the filesystem changes as a new layer. Files deleted in a later instruction still take up space in the earlier layer.
**Usage:** "Clean the package lists in the same RUN, or they stay in the image."
**Related:** heredoc in Dockerfile, cache mount (RUN --mount=type=cache), docker history
**Plain:** A step in the recipe that performs a command during building and keeps the result.
**Simple:** Layers of paint: painting over a color hides it, but the wall is still carrying it.

### WORKDIR
**Meaning:** A Dockerfile instruction that sets the working directory for the following instructions and for the container's process, creating it if needed. It is clearer than chaining cd commands, which don't carry over between RUN steps.
**Usage:** "Set WORKDIR /app once instead of cd-ing in every step."
**Related:** RUN instruction, COPY and ADD, USER instruction
**Plain:** It picks the folder in which the following steps and the application do their work.
**Simple:** Choosing which desk you'll sit at, so every later paper lands there unless you say otherwise.

### EXPOSE
**Meaning:** A Dockerfile instruction that records which port the application is expected to listen on. It publishes nothing. To reach the port from outside, map it with -p or the Compose ports setting.
**Usage:** "EXPOSE 8080 alone won't help, you still need -p."
**Related:** docker run, port is already allocated (port conflict), docker inspect
**Plain:** A note saying which numbered entrance the application uses. It doesn't open that entrance.
**Simple:** A sign reading "entrance at the side" tells you where the door is, but doesn't unlock it.

### USER instruction
**Meaning:** A Dockerfile instruction that sets the user, and optionally the group, for the following build steps and for the container's process. Switching from root limits what a compromised application can do, and file ownership must match.
**Usage:** "After adding USER app we got permission errors, chown the data directory."
**Related:** non-root container, WORKDIR, COPY and ADD
**Plain:** It chooses which account the application runs as, ideally one without full powers.
**Simple:** Giving a temp worker their own limited login instead of the manager's.

### VOLUME instruction
**Meaning:** A Dockerfile instruction that marks a path as a mount point, so Docker creates a volume for it when a container starts without one. This can leave anonymous volumes behind, so many teams declare volumes at run time instead.
**Usage:** "All those random volumes come from the VOLUME line in the base image."
**Related:** docker cp, Docker disk usage (docker system df, /var/lib/docker), docker run
**Plain:** It says that data in a certain folder should be stored outside the disposable part of the container.
**Simple:** A rented food stall with its own locker: the stall gets torn down, the locker's contents stay.

### LABEL (image label, OCI annotations)
**Meaning:** The Dockerfile instruction that attaches key-value metadata to an image, such as source repository, revision and license. The Open Container Initiative defines standard keys under org.opencontainers.image, which tools and registries can read.
**Usage:** "Add the source label so the registry links the image back to the repo."
**Related:** image tagging scheme (commit SHA tag), docker inspect, GitHub Container Registry (GHCR)
**Plain:** Notes stuck on a package that say things like where it came from.
**Simple:** The tag sewn into a shirt listing who made it and what it's made of.

### ONBUILD and SHELL (rare Dockerfile instructions)
**Meaning:** ONBUILD stores an instruction in an image that runs later, when another build uses it as a base. SHELL changes the default shell for shell-form instructions, for example to PowerShell on Windows images.
**Usage:** "That base image has an ONBUILD COPY, which is why our build grabs files we never asked for."
**Related:** RUN instruction, COPY and ADD, docker history
**Plain:** Two seldom used recipe lines: one sets up a step for whoever builds on top, the other picks which command interpreter to use.
**Simple:** A cake base with a note inside, "add frosting when used", and a choice of which spoon to stir with.

### cache mount (RUN --mount=type=cache)
**Meaning:** A BuildKit option that mounts a persistent directory, such as a package manager cache, during one RUN step. It speeds up rebuilds without ending up in the image, though its contents aren't guaranteed to be there.
**Usage:** "Add a cache mount for the npm cache, so a lock file change doesn't download everything again."
**Related:** RUN instruction, registry cache (cache-to, cache-from), incremental build
**Plain:** A scratch shelf that survives between builds to save downloading, without being packed into the final product.
**Simple:** A pantry in the workshop: ingredients stay there for next time, but aren't shipped with the meal.

### registry cache (cache-to, cache-from)
**Meaning:** Exporting the BuildKit build cache to a registry with --cache-to and importing it with --cache-from, so fresh CI runners can reuse layers. The mode setting controls whether intermediate stages are cached too.
**Usage:** "Use mode=max for the registry cache, or the builder stage is rebuilt every time."
**Related:** remote build cache, cache mount (RUN --mount=type=cache), hosted runner (cloud runner)
**Plain:** Build leftovers are saved online, so the next computer doesn't start from scratch.
**Simple:** A shared folder of finished puzzle sections that the next person can drop straight into place.

### heredoc in Dockerfile
**Meaning:** Syntax such as <<EOF that lets a RUN or COPY instruction contain a multi-line script or file body directly in the Dockerfile. It avoids long chains of && and backslashes, and scripts should still stop on errors.
**Usage:** "Use a heredoc with set -e instead of that twelve-line && chain."
**Related:** RUN instruction, COPY and ADD, docker build
**Plain:** A way to write several lines of commands or text as one block inside the recipe.
**Simple:** Writing a note as a normal list instead of cramming everything into one run-on sentence.

### hadolint (Dockerfile linter)
**Meaning:** An open source linter that checks Dockerfiles against best practice rules, such as unpinned packages or running as root, and uses ShellCheck on the commands inside RUN. It is often a CI step.
**Usage:** "hadolint complains that the apt packages have no pinned versions."
**Related:** lint stage, RUN instruction, USER instruction, latest tag
**Plain:** A tool that reads a container recipe and points out common mistakes before you build.
**Simple:** A spell checker, but for the instructions that build a container.

### dive (image layer explorer)
**Meaning:** An open source terminal tool that shows an image layer by layer, which files each one added, changed or removed, and estimates wasted space. It can fail a CI job if efficiency is too low.
**Usage:** "dive shows the cache was deleted in a later layer, so we still ship it."
**Related:** docker history, image size (image bloat), RUN instruction
**Plain:** A tool for looking inside a package to see what takes up room.
**Simple:** Unpacking a suitcase one layer at a time to find what makes it so heavy.

### docker init
**Meaning:** A Docker CLI command that asks about your project and generates a starter Dockerfile, Compose file and .dockerignore. Treat the output as a starting point and review it.
**Usage:** "Run docker init and then trim what we don't need."
**Related:** docker build, Docker Desktop, Docker Bake (docker buildx bake)
**Plain:** A helper that writes the first version of the files needed to put your app in a container.
**Simple:** A form letter generator: answer a few questions, get a draft, then edit it.

### Docker Bake (docker buildx bake)
**Meaning:** A Buildx feature that builds one or many image targets from a definition file in HCL, JSON or Compose format, running them in parallel with shared settings. It replaces long sets of build flags.
**Usage:** "docker buildx bake builds all five services with the same platforms and cache settings."
**Related:** docker build, registry cache (cache-to, cache-from), monorepo CI
**Plain:** One file describes several packages to build, and a single command builds them all.
**Simple:** One baking plan for the whole party menu instead of reading out each recipe's oven settings every time.

### QEMU emulation builds (binfmt)
**Meaning:** Building images for a different CPU architecture by running its binaries through the QEMU emulator, registered with the Linux kernel's binfmt_misc. It needs no extra hardware but can be far slower than native builds or cross-compilation.
**Usage:** "The arm64 build takes forty minutes under QEMU, get a native ARM runner."
**Related:** exec format error, runner label (runner tag), docker build
**Plain:** One kind of processor imitates another to build software for it, which works but slowly.
**Simple:** Reading a foreign cookbook with a dictionary: you can follow it, but every line takes longer.

### Alpine image (musl base image)
**Meaning:** A very small Linux base image that uses the musl C library and BusyBox instead of glibc and the GNU tools. Binaries and packages built for glibc may fail or need compiling from source.
**Usage:** "The Python build takes ages on Alpine because there's no prebuilt wheel for that package."
**Related:** static binary in scratch image, image size (image bloat), exit code 127 and 126
**Plain:** A tiny starting package for containers. It saves space but doesn't get along with every program.
**Simple:** A compact car parks anywhere, but some of your usual luggage won't fit.

### static binary in scratch image
**Meaning:** A self-contained executable copied into the empty scratch base, with no shell, libraries or package manager. The image is tiny, but you must add what the program needs, such as CA certificates or time zone data.
**Usage:** "HTTPS calls fail in the scratch image because we forgot the CA certificates."
**Related:** Alpine image (musl base image), non-root container, image size (image bloat)
**Plain:** A package holding just one program that carries everything it needs, with no operating system files around it.
**Simple:** A wind-up music box: one self-contained thing on an empty table, needing nothing else to play.

### non-root container
**Meaning:** A container whose process runs as an unprivileged user instead of root. This reduces what an attacker can do after exploiting the application, though it is one layer among others such as dropped capabilities.
**Usage:** "The cluster policy rejects the pod because the image isn't built to run as non-root."
**Related:** USER instruction, containerization, Docker-in-Docker (DinD)
**Plain:** The application inside runs without administrator powers, so a break-in can do less damage.
**Simple:** A delivery driver gets a code for the lobby only, not the master key to every flat.

### read-only root filesystem
**Meaning:** A container setting that mounts the image's filesystem without write access, so the process can only change mounted volumes and temporary filesystems. It stops attackers and bugs from altering program files at runtime.
**Usage:** "We turned on the read-only root filesystem and had to mount a tmpfs for /tmp before the app would start."
**Related:** tmpfs mount, volume, security context, drop capabilities (cap-drop ALL)
**Plain:** The program in the container cannot change its own files. It can only write into the few folders you open up on purpose.
**Simple:** A museum display case: visitors can look at everything, but they can only write in the guest book set out for them.

### drop capabilities (cap-drop ALL)
**Meaning:** Removing Linux capabilities, the separate pieces of root power, from a container so it keeps only what it needs. A common pattern is to drop all of them and add back single ones such as NET_BIND_SERVICE.
**Usage:** "Run it with cap-drop ALL and only add NET_BIND_SERVICE, it just needs to listen on port 80."
**Related:** Linux capabilities, privileged container, no-new-privileges, seccomp
**Plain:** You take away the special powers a container gets by default and hand back only the ones the program really uses.
**Simple:** A visiting plumber gets the key to the bathroom, not the whole ring of keys to every room in the building.

### no-new-privileges
**Meaning:** A kernel flag, set through the container's security options, that stops a process and its children from gaining more rights than they started with. Setuid binaries such as sudo then no longer raise privileges.
**Usage:** "Add no-new-privileges to the service so a stray setuid binary in the image can't get anyone to root."
**Related:** setuid, drop capabilities (cap-drop ALL), seccomp, rootless container
**Plain:** Whatever powers a program has at the start is the most it will ever have. It cannot promote itself later.
**Simple:** A day pass that cannot be upgraded at any desk inside the building, even if someone there usually hands out upgrades.

### container user ID mismatch (volume permission denied)
**Meaning:** A write error that happens when the user ID inside a container differs from the owner of a mounted host folder or volume. The kernel compares the numbers, not the user names.
**Usage:** "The permission denied is a UID mismatch: the app runs as 1001 but the folder on the host belongs to 1000."
**Related:** bind mount, volume, user namespace remapping (userns-remap), chown
**Plain:** Every user on Linux is really a number. If the number in the container doesn't match the number that owns the folder, saving files fails.
**Simple:** Your locker is registered to badge 1000. You arrive with badge 1001 and the same name, and the door stays shut.

### user namespace remapping (userns-remap)
**Meaning:** A Docker daemon setting that maps user IDs inside containers to a different, unprivileged range on the host. Root in the container then has no root rights on the host if something escapes.
**Usage:** "With userns-remap on, container root shows up on the host as UID 100000, so the old volume files need new ownership."
**Related:** user namespace, rootless container, subuid, container escape
**Plain:** The container believes its user is the all-powerful administrator, but to the real machine it is just an ordinary account.
**Simple:** A child is "the boss" in a play kitchen. Outside the playroom, that title opens no doors.

### anonymous volume
**Meaning:** A volume Docker creates without a name you chose, usually because an image declares a VOLUME or a mount lists only the container path. It gets a random ID, can be left behind when containers are removed, and slowly fills the disk.
**Usage:** "There are forty anonymous volumes on the build server, prune them before the disk runs full."
**Related:** named volume, volume, docker system prune
**Plain:** A storage space that Docker creates by itself and labels with a random code. It is easy to forget and hard to recognize later.
**Simple:** Unlabeled moving boxes piling up in the basement. Nobody knows what is inside, so nobody dares to throw them out.

### volume backup (Docker volume backup)
**Meaning:** Copying the data of a container volume to safe storage, typically by starting a short-lived helper container that mounts the volume and writes an archive. Databases should be stopped or dumped with their own tools first to get a consistent copy.
**Usage:** "The volume backup is a tar from a throwaway container, but for Postgres we take a dump instead."
**Related:** named volume, database dump, bind mount, restore test
**Plain:** Removing a container doesn't save its data anywhere else, so you copy the storage it uses to another place.
**Simple:** Before replacing a phone you copy the photos off it. The phone is replaceable, the photos are not.

### Compose profile
**Meaning:** A label on Compose services that keeps them switched off unless that profile is activated, for example with --profile or COMPOSE_PROFILES. It lets one file hold optional tools such as a debugger or a seed job.
**Usage:** "The mail catcher sits behind the dev profile, so it never starts on the server."
**Related:** Compose service, Compose override file, docker compose up and down
**Plain:** A way to mark extra parts of your setup so they only start when you ask for them.
**Simple:** The guest bed stays folded in the closet and only comes out on nights when someone actually stays over.

### depends_on
**Meaning:** A Compose setting that declares which services must start before another. With the condition service_healthy, Compose also waits until the dependency passes its health check, not only until its container has started.
**Usage:** "Add depends_on with service_healthy, the API keeps crashing because Postgres isn't ready yet."
**Related:** health check, Compose service, restart policy
**Plain:** It tells the tool what to start first, and can make it wait until that first part is actually ready.
**Simple:** You wait for the water to boil before adding pasta. Merely having switched on the stove is not enough.

### Compose override file
**Meaning:** A second Compose file whose settings are merged over the base file. A file named compose.override.yaml is picked up automatically, and others are added with -f, which keeps local and production differences out of the main file.
**Usage:** "Put the source code mount in the override file so production doesn't get it."
**Related:** Compose profile, Compose service, env file (.env, env_file)
**Plain:** An add-on file that changes or adds a few settings without copying the whole configuration.
**Simple:** The printed timetable stays the same, and a sticky note on top lists this week's changes.

### Compose service
**Meaning:** One entry under services in a Compose file, describing the image, ports, volumes and settings for a part of an application. Compose can run several identical containers from one service.
**Usage:** "Scale the worker service to three, the queue is backing up."
**Related:** Compose project name, depends_on, replica
**Plain:** A description of one building block of your application, such as the website or the database, from which containers are started.
**Simple:** A job description for "cashier". The shop can hire one person or three against the same description.

### env file (.env, env_file)
**Meaning:** A text file of KEY=value lines. In Compose, a .env file fills in variables inside the Compose file itself, while env_file hands the listed values to the container's environment.
**Usage:** "The password is in .env but the app can't see it, you still need env_file or an environment entry."
**Related:** environment variable (env var in deployments), hardcoded secret, Compose override file
**Plain:** A small file holding settings and passwords separately from the code, so each machine can have its own values.
**Simple:** The recipe stays the same in every household, but each one keeps its own note with the oven's quirks.

### Compose project name
**Meaning:** The prefix Compose puts on the containers, networks and volumes of one stack. It defaults to the folder name and can be set with -p, so two copies of the same file can run side by side.
**Usage:** "My volume looks empty because I renamed the folder and got a new project name."
**Related:** Compose service, named volume, docker compose up and down
**Plain:** A name tag on everything that belongs to one setup, so different setups don't get mixed up.
**Simple:** Two school classes use the same worksheet, but every sheet is marked 5a or 5b.

### docker compose up and down
**Meaning:** The two everyday Compose commands: up creates and starts the services, networks and volumes a file describes, and down stops and removes the containers and networks. Named volumes survive down unless you add -v.
**Usage:** "Just do a compose down and up -d again, and leave off -v or you lose the database."
**Related:** Compose service, named volume, detached and interactive mode (-d, -it)
**Plain:** One command builds the whole set of containers and one command takes it apart again. Saved data normally stays.
**Simple:** Pitching and packing up a tent. The photos you took on the trip don't vanish when the tent comes down.

### Compose watch (develop: watch)
**Meaning:** A Compose feature that watches source files and reacts to changes, by syncing them into the running container, rebuilding the image or restarting the service. The rules live under develop: watch.
**Usage:** "Set up Compose watch to sync the src folder and rebuild only when package.json changes."
**Related:** bind mount, hot reload, Compose service
**Plain:** While you write code, the running application picks up your changes automatically instead of you restarting it by hand.
**Simple:** A shared online notebook that updates on your partner's screen as you type, without you sending it again.

### user-defined bridge network
**Meaning:** A Docker network you create yourself on one host. Containers attached to it reach each other by name through built-in DNS and are separated from containers on other networks, unlike on the default bridge, which has no name lookup.
**Usage:** "Put both containers on the same user-defined network and connect to db by name instead of an IP."
**Related:** container DNS (embedded DNS server), overlay network (Swarm network), published port
**Plain:** A private network for selected containers on one machine, where they can call each other by name.
**Simple:** An office phone system where you dial a colleague by name, and people from the other company next door aren't in it.

### overlay network (Swarm network)
**Meaning:** A virtual network that spans several Docker hosts, used by Swarm so containers on different machines talk as if they shared one network. Traffic is wrapped in VXLAN packets between hosts and can optionally be encrypted.
**Usage:** "The services can't reach each other across nodes, check that the overlay ports are open in the firewall."
**Related:** Docker Swarm, VXLAN, user-defined bridge network
**Plain:** A network laid on top of the real one, so containers on separate computers act like neighbors.
**Simple:** Two offices in different cities share one internal extension list, and calls between them travel over the public phone lines.

### host.docker.internal
**Meaning:** A special hostname containers use to reach services running on the host machine. Docker Desktop provides it automatically, while on Linux you usually add it yourself with an extra host entry pointing to host-gateway.
**Usage:** "The database runs on your laptop, so use host.docker.internal instead of localhost."
**Related:** localhost in a container, extra_hosts, user-defined bridge network
**Plain:** A ready-made name that means "the computer this container is running on".
**Simple:** A tenant dials "reception" to reach the building's front desk, without knowing its actual phone number.

### container DNS (embedded DNS server)
**Meaning:** The small DNS server Docker runs for containers on user-defined networks, reachable inside them at 127.0.0.11. It resolves container and service names to current addresses and forwards other lookups to outside resolvers.
**Usage:** "The name lookup fails because the container is on the default bridge, the embedded DNS doesn't serve names there."
**Related:** user-defined bridge network, service discovery, Compose service
**Plain:** A built-in address book that lets containers find each other by name, even when their network addresses change.
**Simple:** Colleagues swap desks often, but the office directory always shows where each name sits today.

### localhost in a container
**Meaning:** Inside a container, localhost means the container's own network namespace, not the host or a neighboring container. Connecting to a database in another container through localhost therefore fails.
**Usage:** "Classic mistake: the app connects to localhost:5432, but Postgres is in a different container."
**Related:** host.docker.internal, network namespace, connection refused, user-defined bridge network
**Plain:** When a program in a container says "myself", it means only that container, not the computer around it.
**Simple:** "Check the fridge" said in your flat means your fridge, not the neighbor's, even though you share a building.

### veth pair (virtual Ethernet pair)
**Meaning:** Two linked virtual network interfaces where anything sent into one comes out of the other. Container runtimes put one end inside the container's network namespace and attach the other to a bridge on the host.
**Usage:** "Run ip link on the host and you'll see one veth interface for every running container."
**Related:** network namespace, bridge network, CNI
**Plain:** A pretend network cable made in software that plugs an isolated container into the machine's network.
**Simple:** A speaking tube between two rooms: whatever you say into one end comes out at the other.

### Docker and iptables (published ports bypassing firewall)
**Meaning:** Docker adds its own packet filtering and NAT rules for published ports, and these take effect before tools like ufw see the traffic. A port can be reachable from outside although the firewall appears to block it.
**Usage:** "Bind the database to 127.0.0.1 when you publish it, ufw won't protect it from Docker's rules."
**Related:** published port, iptables, DOCKER-USER chain, localhost and 0.0.0.0 (bind address)
**Plain:** When you open a container to the network, Docker changes the firewall itself, so your own blocking rule may not apply.
**Simple:** You locked the front gate, but the delivery company built its own side door straight to the parcel room.

### logging driver (json-file, local, journald)
**Meaning:** The Docker setting that decides where a container's standard output and error go. The default json-file does not rotate unless configured, local rotates by default, and journald sends lines to the system journal.
**Usage:** "Switch the logging driver to local, the json files are eating the whole disk."
**Related:** container log rotation (max-size, max-file), stdout, journald
**Plain:** It chooses where everything a container prints gets saved.
**Simple:** Choosing whether incoming mail goes into a drawer, a filing system that clears itself, or the building's central archive.

### container log rotation (max-size, max-file)
**Meaning:** Limits that cap the size of each container log file and how many old files are kept. Without them a chatty service can fill the host's disk. Changed daemon defaults only apply to newly created containers.
**Usage:** "We set max-size to 10m and max-file to 3, then recreated the containers so it actually applies."
**Related:** logging driver (json-file, local, journald), log rotation, disk usage
**Plain:** You tell Docker to keep only a limited amount of log text and throw away the oldest.
**Simple:** A security camera that records over last week's footage once the memory card is full.

### docker events
**Meaning:** A command that streams what the Docker engine is doing in real time, such as containers being created, started, killed for running out of memory or dying with an exit code. Filters narrow it to one container or event type.
**Usage:** "Leave docker events running, I want to see what keeps killing that container."
**Related:** exit code, OOM kill, restart policy, health check
**Plain:** A live news feed of everything happening to your containers.
**Simple:** The departures board at a station, showing each train as it arrives, leaves or gets cancelled.

### Portainer
**Meaning:** A web interface for managing containers, images, volumes and stacks on Docker, Swarm and Kubernetes. Teams use it to inspect logs, restart services and deploy Compose files without working on the command line.
**Usage:** "Open Portainer and restart the stack, you don't need SSH access for that."
**Related:** Docker Swarm, Compose service, Harbor
**Plain:** A website you run yourself that shows your containers and lets you control them with buttons.
**Simple:** A TV remote with labeled buttons, compared with opening the set and flipping switches inside.

### Watchtower (automatic container updates)
**Meaning:** A tool that checks whether newer versions of running images exist, pulls them and recreates the containers with the same settings. The original project is archived, and unattended updates can bring breaking changes overnight.
**Usage:** "Watchtower updated the database to a new major version at night, so pin your tags."
**Related:** image tag, image digest, rolling update
**Plain:** A helper that swaps your containers for newer versions on its own, which is handy until a new version breaks something.
**Simple:** A phone that installs every app update overnight. Convenient, until one morning an app looks different and stops working.

### Harbor
**Meaning:** An open-source container registry you host yourself, with access control per project, vulnerability scanning, image signing support and replication to other registries. It is a Cloud Native Computing Foundation project.
**Usage:** "Push it to Harbor, the cluster isn't allowed to pull from public registries."
**Related:** container registry, image scanning, image signing, OCI artifact (ORAS)
**Plain:** Your own private warehouse for container images that checks them for known security problems and controls who may take them.
**Simple:** A company tool store where every item is inspected on arrival and only signed-in staff can borrow it.

### Dev container (devcontainer.json)
**Meaning:** A development environment described in a devcontainer.json file and run as a container that the editor connects to. Everyone on a project gets the same tools, runtimes and extensions.
**Usage:** "Just reopen the repo in the dev container, you don't need to install Go on your machine."
**Related:** Dockerfile, bind mount, cloud development environment
**Plain:** A ready-equipped workspace for programmers, written down in a file so each person gets an identical one.
**Simple:** A toolbox packed the same way for every new mechanic, so nobody spends the first day hunting for a wrench.

### Testcontainers
**Meaning:** A family of libraries that start real dependencies such as databases or message brokers in throwaway containers from test code and remove them afterwards. CI runners need access to a container runtime for it.
**Usage:** "We dropped the mocked database and run the integration tests against a real Postgres with Testcontainers."
**Related:** integration test, ephemeral environment, CI runner
**Plain:** Your automated tests get a fresh, real database just for the test, which is thrown away when they finish.
**Simple:** A fire drill with a practice building that is set up for the exercise and dismantled right after.

### Skopeo and crane (registry tools)
**Meaning:** Command-line tools that work directly with container registries: inspecting manifests, reading tags and digests, and copying images between registries. Neither needs a running Docker daemon.
**Usage:** "Use crane to copy the image to our registry, no need to pull it onto the runner first."
**Related:** container registry, image digest, image manifest
**Plain:** Small tools that look at or move container images stored online without downloading and running them.
**Simple:** A forwarding service sends your parcel from one warehouse to another, so it never has to pass through your home.

### OCI artifact (ORAS)
**Meaning:** A file other than a container image, such as a Helm chart, signature or software bill of materials, stored in a registry using the Open Container Initiative formats. ORAS is a tool for pushing and pulling such artifacts.
**Usage:** "We publish the charts as OCI artifacts, so one registry handles images and charts."
**Related:** container registry, Helm chart, SBOM, Harbor
**Plain:** Registries built for container images can also store other kinds of files, with the same logins and version labels.
**Simple:** A wine cellar's shelving and catalog turn out to work just as well for storing olive oil.

### WebAssembly containers (Wasm runtime, runwasi)
**Meaning:** Running WebAssembly modules through container tooling in place of Linux processes built from an image filesystem. Projects such as runwasi plug Wasm runtimes into containerd, giving small artifacts and fast startup with limited system access.
**Usage:** "The edge functions run as Wasm through containerd, they start much faster than the Linux containers."
**Related:** containerd, OCI runtime, WASI, sandbox
**Plain:** A lighter kind of package that runs in a tightly controlled sandbox and is started by the same tools that start containers.
**Simple:** A pocket card game next to a full board game: it unpacks in seconds on the same table, but does fewer things.

### Windows container
**Meaning:** A container that runs Windows programs and shares a Windows kernel. With process isolation the image version generally has to match the host's Windows version, while Hyper-V isolation runs each container in a lightweight virtual machine.
**Usage:** "The Windows container won't start on that node, the base image is newer than the host."
**Related:** Hyper-V isolation, base image, container host, node pool
**Plain:** A container for Windows software. It needs a Windows machine underneath, and their versions must fit together.
**Simple:** A spare part made for one car model year: fit it to a different one and it may simply not go on.

### GPU container (NVIDIA Container Toolkit)
**Meaning:** A container given access to the host's graphics processors. With NVIDIA cards, the driver stays on the host and the Container Toolkit exposes the devices and driver libraries inside the container.
**Usage:** "nvidia-smi fails inside the container, did anyone install the Container Toolkit on that host?"
**Related:** GPU server (accelerator node), device plugin, CUDA
**Plain:** A way to let a program in a container use the machine's graphics card, which is much faster for AI and rendering.
**Simple:** A hobby club member can't take the big workshop machine home, but gets a pass to use it from their own bench.

### containerd snapshotter
**Meaning:** The containerd plugin that turns image layers into the filesystem a container runs on, commonly with overlayfs. Other snapshotters use filesystem features or fetch layer contents on demand.
**Usage:** "Disk usage looks odd because the overlayfs snapshotter keeps unpacked layers next to the compressed ones."
**Related:** containerd, image layer, overlayfs, lazy image pulling (stargz, SOCI)
**Plain:** The part of the container software that stacks the pieces of an image into the folder tree a container sees.
**Simple:** Stacking transparent sheets on a projector: each adds details, and you see one complete picture.

### lazy image pulling (stargz, SOCI)
**Meaning:** Starting a container before its image has fully downloaded and fetching files only when they are read. eStargz images and SOCI indexes make single files inside compressed layers retrievable.
**Usage:** "The model image is huge, with lazy pulling the pod starts long before the download finishes."
**Related:** containerd snapshotter, image layer, cold start
**Plain:** The application starts right away and downloads the rest of its files as it needs them.
**Simple:** Streaming a film: you start watching at once instead of waiting for the whole file.

### container lifecycle (created, running, paused, exited)
**Meaning:** The states a container moves through: created but not started, running, paused with its processes frozen, and exited once the main process ends. An exited container keeps its filesystem and logs until removed.
**Usage:** "It's not gone, it's just exited, run docker ps -a and read the logs."
**Related:** exit code, restart policy, docker events, stop_grace_period (stop timeout)
**Plain:** The stages in a container's life, from set up, to working, to stopped, to deleted.
**Simple:** A board game is set out, played, paused for dinner, finished, and only later put back in the box.

### detached and interactive mode (-d, -it)
**Meaning:** Two ways of running a container. With -d it runs in the background and prints its ID. With -it your keyboard is connected to a terminal inside it, which is what you want for a shell.
**Usage:** "Start it with -d, and if you need a shell later use exec -it."
**Related:** docker exec, docker logs, TTY
**Plain:** You can either let a container work quietly in the background or sit inside it and type commands.
**Simple:** Putting a washing machine on and walking away, versus standing at the stove and stirring.

### container ID
**Meaning:** The long hexadecimal identifier the engine gives each container, usually shown shortened to twelve characters. Commands accept the ID, a unique prefix of it, or the container's name.
**Usage:** "Paste me the container ID from docker ps, the first few characters are enough."
**Related:** docker ps, image digest, container lifecycle (created, running, paused, exited)
**Plain:** A unique code that tells one container apart from all others.
**Simple:** The tracking number of a parcel: two boxes may look identical, but their numbers differ.

### container host
**Meaning:** The physical or virtual machine that runs the container engine and whose kernel all its containers share. Its kernel version, disk space and memory set limits for every container on it.
**Usage:** "All containers restarted because the container host ran out of memory."
**Related:** container runtime, node, kernel, resource limits
**Plain:** The computer that the containers actually run on. If it has trouble, all of them do.
**Simple:** Flats in one house share the same boiler. When it breaks, every flat goes cold.

### one process per container
**Meaning:** The common practice of giving each container a single job, so it can be scaled, updated, restarted and logged on its own. It means one concern rather than strictly one operating system process.
**Usage:** "Don't cram cron and the web server together, one process per container."
**Related:** sidecar, init process, Compose service, microservices
**Plain:** Each container does one thing, so you can fix or copy that thing without touching the rest.
**Simple:** Separate lamps instead of one fused light fitting: a broken bulb doesn't leave the whole house dark.

### stop_grace_period (stop timeout)
**Meaning:** The time a container gets to shut down after receiving its stop signal, normally SIGTERM, before it is killed with SIGKILL. Docker defaults to ten seconds, and Compose changes it per service with stop_grace_period.
**Usage:** "Raise stop_grace_period to a minute, the worker gets killed in the middle of a job."
**Related:** graceful shutdown, SIGTERM, SIGKILL, exit code
**Plain:** How long a program has to finish up politely before it is forced to stop.
**Simple:** The shop announces closing time, gives customers a few minutes to pay, then switches off the lights.
