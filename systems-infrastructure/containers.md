# Containers

### Container image
**Meaning:** A read-only, layered filesystem bundle plus metadata (entrypoint, env, ports) from which containers are created. Identified by a digest and referenced by tag.
**Usage:** "The image is content-addressed, so the same tag can point at different bits next deploy."
**Related:** layer, digest, registry, OCI image spec

### Image layer
**Meaning:** One diff of filesystem changes in an image. Layers are cached and shared between images, and are immutable once built.
**Usage:** "Each RUN creates a layer; squashing them shrinks the image but loses cache reuse."
**Related:** image, cache, copy-on-write, multi-stage build

### Content digest
**Meaning:** The SHA-256 hash of an image manifest or blob, the only fully reliable identity for what is running.
**Usage:** "We deploy by digest, never by tag, so rollbacks are exact."
**Related:** image, tag, immutable reference, supply chain

### Image tag
**Meaning:** A human-readable pointer to a manifest, such as 1.4.2 or latest. Tags can be reassigned, so they are convenience, not identity.
**Usage:** "latest was reassigned and every new pod picked up the untested build."
**Related:** digest, registry, mutable reference

### OCI (Open Container Initiative)
**Meaning:** The standards body defining the image format, the runtime spec and the distribution API, so images and runtimes interoperate.
**Usage:** "The image is OCI-compliant, so it runs on the same cluster with either runtime."
**Related:** OCI image spec, runtime-spec, distribution spec, CRI

### OCI image spec
**Meaning:** The specification for image manifests, config JSON, layer tarballs and content-addressed blobs.
**Usage:** "We wrote the manifest by hand to check the OCI image spec fields the registry returns."
**Related:** image layer, manifest, distribution spec, media type

### OCI runtime spec (config.json)
**Meaning:** The specification of a container's execution environment: mounts, namespaces, cgroups, capabilities, seccomp and process arguments.
**Usage:** "runc reads config.json, so the seccomp and caps fields are what actually get applied."
**Related:** runc, seccomp, capabilities, rootfs

### Registry
**Meaning:** The store and API serving images by name, with blob storage, manifests and authentication. Private registries may add scanning and signing.
**Usage:** "The registry proxies upstream pulls and caches them for the cluster."
**Related:** repository, digest, pull policy, registry cache

### Repository (repo)
**Meaning:** A named collection of related images distinguished by tags, e.g. team/service. In a registry it is the namespace before the tag.
**Usage:** "The repo has 200 tags left over from CI; we only keep the last 30."
**Related:** registry, tag, garbage collection, retention policy

### Pull policy
**Meaning:** How a runtime decides whether to fetch an image: Always, IfNotPresent, or Never. On Kubernetes the default for mutable tags is Always.
**Usage:** "With IfNotPresent a local stale copy can win, so we use digests and Never in production."
**Related:** digest, image cache, kubelet, registry

### Dockerfile
**Meaning:** The recipe of instructions producing an image, each creating a layer in order with cache reuse keyed on content and instruction.
**Usage:** "Copy the dependency manifest before the source so the dependency layer stays cached."
**Related:** layer cache, multi-stage build, entrypoint, docker build

### Build cache
**Meaning:** Reuse of previously computed layers or build steps whose inputs are unchanged, keyed by hash. Misordered instructions destroy the hit rate.
**Usage:** "One COPY of the whole repo before install is what killed our cache hits."
**Related:** layer, cache mount, buildkit, CI speed

### Multi-stage build
**Meaning:** A Dockerfile with several FROM stages where earlier stages carry compilers and only the final artifacts reach the last stage. Keeps toolchains out of the runtime image.
**Usage:** "The build stage compiles the binary; the runtime stage is a scratch image with only that file."
**Related:** distroless, layer, image size, build args

### .dockerignore
**Meaning:** A filter excluding paths from the build context, shrinking upload and preventing secrets or local artifacts from entering the image.
**Usage:** "Without the ignore file the local node_modules was copied and overwrote the image's own."
**Related:** build context, image size, cache, secrets

### Build context
**Meaning:** The directory tarred and sent to the builder at the start of a build. Everything in it is potential input, whether or not it is used.
**Usage:** "A 4 GB build context made every CI build spend a minute uploading nothing useful."
**Related:** .dockerignore, buildkit, layer

### Container runtime
**Meaning:** The software that actually creates and runs containers by configuring namespaces, cgroups and mounts. Splits into high-level managers and low-level executors.
**Usage:** "The runtime is chosen per node; the image does not care which one runs it."
**Related:** runc, containerd, CRI-O, OCI runtime spec

### runc
**Meaning:** The reference low-level OCI runtime. It consumes a bundle and config.json and execs the container process.
**Usage:** "runc is invoked per container and exits once the process is started; the shim holds the pipe."
**Related:** OCI runtime spec, containerd shim, cgroups, namespaces

### containerd
**Meaning:** The high-level daemon managing image pull, snapshotting, container lifecycle and shims, exposing a gRPC API. Kubernetes talks to it through the CRI plugin.
**Usage:** "We debug image pulls from containerd's own namespace with ctr rather than the node's Docker."
**Related:** CRI, runc, shim, ctr, snapshotter

### CRI-O
**Meaning:** A lightweight Kubernetes-native container runtime implementing the Container Runtime Interface directly with OCI runtimes.
**Usage:** "CRI-O is a drop-in for containerd on our nodes and does not bundle Docker tooling."
**Related:** CRI, containerd, runc, kubelet

### CRI (Container Runtime Interface)
**Meaning:** The gRPC API between kubelet and a container runtime, covering pod sandbox, image and container calls.
**Usage:** "Image pull errors appear in the CRI layer, before kubelet reports the pod event."
**Related:** kubelet, containerd, CRI-O, pod sandbox

### Shim
**Meaning:** A small per-container process that supervises the container, keeps the stdio pipes open and collects the exit status. It survives runtime restarts.
**Usage:** "The shim is what holds the container's stdout after containerd is restarted."
**Related:** containerd, runc, process supervision, PID 1

### Container
**Meaning:** An isolated process tree launched from an image with its own filesystem view, namespaces and resource limits. Not a virtual machine: it shares the host kernel.
**Usage:** "One container is one main process plus its children and nothing more."
**Related:** image, namespace, cgroup, pod

### Copy-on-write (CoW) filesystem
**Meaning:** A filesystem that shares unchanged blocks and writes modified ones elsewhere. Container image layers exploit it for cheap instantiation.
**Usage:** "The container write layer is copy-on-write, so a fresh instance costs no disk until it writes."
**Related:** overlayfs, snapshotter, layer, image

### overlayfs
**Meaning:** A union filesystem stacking read-only lower directories with a writable upper directory into one merged view. The usual container root filesystem.
**Usage:** "Deleting a file in the container creates a whiteout in the upper layer."
**Related:** container layer, CoW, snapshot, whiteout

### Whiteout file
**Meaning:** A marker in an upper layer recording that a file from a lower layer was deleted. Needed because layers are immutable.
**Usage:** "The whiteout explains why the package is gone from the merged view but still in the base image."
**Related:** overlayfs, image layer, union mount

### Container filesystem write layer
**Meaning:** The per-container writable layer on top of the image. Discarding the container discards this data.
**Usage:** "Anything written to the write layer dies with the container, so state must go to a volume."
**Related:** overlayfs, ephemeral storage, volume, image

### Named volume
**Meaning:** Persistent storage managed by the runtime and mounted into a container path, surviving container replacement.
**Usage:** "The database uses a named volume so a redeploy does not wipe the data."
**Related:** bind mount, tmpfs mount, persistent volume, docker volume

### Bind mount
**Meaning:** Mounting a host directory into a container. Simple and fast, but couples the container to host paths and permissions.
**Usage:** "We bind-mounted the config read-only so a host edit takes effect on reload."
**Related:** volume, hostPath, read-only mount, SELinux label

### tmpfs mount
**Meaning:** An in-memory mount for a container path, used for scratch, sockets or secrets that should never hit disk.
**Usage:** "The runtime socket goes in a tmpfs so credentials do not persist on the host."
**Related:** emptyDir memory, shared memory, volume

### Volume driver / CSI
**Meaning:** The plugin interface by which a container platform attaches and mounts external storage. Kubernetes implements it as the Container Storage Interface.
**Usage:** "The storage vendor ships a CSI driver so volumes attach from their array."
**Related:** CSI, persistent volume, storage class, mount

### Bridge networking
**Meaning:** The default container network: containers attach to a host virtual bridge, get private addresses and reach the outside via NAT.
**Usage:** "On bridge networking, reaching another container requires a published port."
**Related:** veth pair, NAT, port publishing, macvlan

### Host networking
**Meaning:** Giving the container the host's network namespace directly, sharing its interfaces and port space with no NAT.
**Usage:** "The proxy runs with host networking because it needs the node's real source addresses."
**Related:** network namespace, port conflict, bridge networking, macvlan

### None networking
**Meaning:** A networking mode with only a loopback interface, used for fully isolated batch jobs or sidecars wired in by other means.
**Usage:** "The offline job uses none networking so nothing can call out."
**Related:** loopback, network namespace, isolation

### macvlan / ipvlan
**Meaning:** Container network drivers giving each container its own MAC or IP address on the parent interface, appearing as a separate host on the LAN.
**Usage:** "MAC addresses are leased per container, on macvlan kids stay on the segment."
**Related:** bridge networking, VLAN, DHCP, L2

### Port publishing (-p)
**Meaning:** Mapping a host port to a container port, usually implemented by a NAT rule for the bridge network.
**Usage:** "-p 127.0.0.1:5432:5432 kept the database off the public interface."
**Related:** NAT, bridge networking, hostPort, port conflict

### Container resource limit
**Meaning:** CPU and memory bounds applied through cgroups. CPU limits cause throttling; memory limits cause OOM kills.
**Usage:** "Setting a CPU limit lower than the request's burst need throttled every request."
**Related:** CFS throttling, OOMKilled, requests, cgroup v2

### CPU shares / CPU shares weight
**Meaning:** Relative CPU weight for contention, not a cap. Two containers with weights 1024 and 512 split spare CPU two to one.
**Usage:** "The batch container has low shares so it only uses idle cycles."
**Related:** cpu.weight, cpu.max, quality of service

### Memory limit / OOMKilled
**Meaning:** A hard memory ceiling whose overflow gets the container SIGKILLed, typically reported as exit code 137 with reason OOMKilled.
**Usage:** "The pod restarted with exit 137 and reason OOMKilled on the previous attempt."
**Related:** memory.max, exit code 137, memory limit, restart backoff

### Privileged container
**Meaning:** A container granted all capabilities, device access and all LSM paths, effectively root on the node. A common and quiet security hole.
**Usage:** "The privileged debug pod can mount the host filesystem, so only use it for break-glass."
**Related:** CAP_SYS_ADMIN, device mapping, sandbox escape, seccomp

### Distroless image
**Meaning:** An image containing only the application and its runtime libraries, no shell, package manager or coreutils. Smaller and with less to patch and exploit.
**Usage:** "Distroless means no shell in the container, so debugging relies on ephemeral debug containers."
**Related:** image size, slim image, attack surface, multi-stage build

### Slim / scratch image
**Meaning:** A deliberately minimal base: scratch is completely empty, slim trims a distro to essentials. Both reduce CVEs and pull time but remove tooling.
**Usage:** "The scratch image has only the static binary, so it depends on nothing."
**Related:** distroless, static binary, image size, supply chain

### Rootless container
**Meaning:** A container run entirely by an unprivileged user using user namespaces, without a root daemon on the host. Reduces the impact of a runtime escape.
**Usage:** "Our CI runners use rootless containers so a breakout lands as an unprivileged user."
**Related:** user namespace, uid mapping, daemonless, security

### Daemonless runtime
**Meaning:** A runtime that spawns containers directly from the CLI without a long-running central daemon, as Podman does.
**Usage:** "With a daemonless runtime the container can be managed by a systemd unit directly."
**Related:** rootless container, Podman, systemd, OCI runtime spec

### Image scanning
**Meaning:** Checking an image's packages and layers for known CVEs and misconfiguration, either at build, on push or continuously in the cluster.
**Usage:** "Admission rejects images that scanning flags with any critical fixable CVE."
**Related:** SBOM, vulnerability database, admission control, supply chain

### Image signing / attestation
**Meaning:** Cryptographically signing image digests and recording provenance attestations so consumers can verify who built what from which source.
**Usage:** "The admission policy only runs images whose signature matches our CI identity."
**Related:** digest, SBOM, Sigstore, trust policy

### SBOM (software bill of materials)
**Meaning:** A machine-readable inventory of the components and versions inside an image or binary, used for vulnerability triage after a new CVE.
**Usage:** "The SBOM told us which running images contained the affected library within minutes."
**Related:** image scanning, provenance, supply chain, dependency inventory

### Container garbage collection
**Meaning:** Reclaiming disk used by stopped containers, unused images and dangling layers according to a retention policy.
**Usage:** "The node hit disk pressure because nothing was garbage collecting the old images."
**Related:** image cache, disk pressure, kubelet eviction, registry GC

### Container checkpoint/restore (CRIU)
**Meaning:** Freezing a running container's state to disk and restoring it later, possibly elsewhere. Used for live migration and fast pre-warm.
**Usage:** "We restore from a checkpoint so the JIT is already warm when the pod starts."
**Related:** time namespace, snapshot, migration, memory image

### Seccomp profile (container)
**Meaning:** The syscall allowlist applied to a container, shipped as a JSON file in the runtime spec and enforced by the kernel.
**Usage:** "The runtime default seccomp profile blocks mount, so we added exactly what the app needs."
**Related:** seccomp, capabilities, runtime default profile, hardening

### Container escape
**Meaning:** A breakout from container isolation to host privilege, usually via an exposed kernel interface, a privileged container or a mounted host path.
**Usage:** "The escape used a writable host socket mount rather than a kernel exploit."
**Related:** privileged container, CAP_SYS_ADMIN, kernel CVE, sandbox

### Namespace sharing between containers (pod)
**Meaning:** Co-located containers in one pod share network and optionally IPC namespaces, communicating over localhost and shared volumes.
**Usage:** "The sidecar and app share a network namespace, so the proxy is just localhost:8080."
**Related:** pod, sidecar, emptyDir, loopback

### Sidecar container
**Meaning:** An auxiliary container running alongside the main one in the same pod to add functionality: proxy, log shipper, credential helper.
**Usage:** "The logging sidecar tails the shared volume and ships to the collector."
**Related:** pod, adapter, init container, shared volume

### Init container
**Meaning:** A container that runs to completion before the app containers start, used for setup such as migrations, permission fixes or fetching secrets.
**Usage:** "The init container waits for the database to accept connections before the app starts."
**Related:** pod, ordering, sidecar, entrypoint

### Entrypoint vs command
**Meaning:** Entrypoint is the executable the image defines; command is the arguments that can be overridden at run time. Confusing the two produces silent no-ops.
**Usage:** "Their Dockerfile used CMD instead of ENTRYPOINT, so the override dropped the wrapper script."
**Related:** Dockerfile, Cmd, args, shell form

### PID 1 behaviour in containers
**Meaning:** The container's first process must reap orphaned zombies and forward signals. Without an init shim, SIGTERM is not handled and shutdown stalls.
**Usage:** "We run a tiny init as PID 1 so SIGTERM actually reaches the app."
**Related:** zombie process, signal handling, tini, graceful shutdown
