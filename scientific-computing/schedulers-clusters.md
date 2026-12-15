# Schedulers and Clusters

### job scheduler (batch scheduler, workload manager)
**Meaning:** Software allocating cluster resources to queued jobs, enforcing policies on priority and fair use.
**Usage:** "The job scheduler placed our 512-node run in the overnight window."
**Related:** Slurm, PBS, queue, backfill scheduling

### Slurm
**Meaning:** A widely used open-source HPC workload manager supporting partitions, job arrays, and fair-share scheduling.
**Usage:** "Submit the sweep as a Slurm job array so limits manage the concurrency."
**Related:** job scheduler, partition, sacct accounting, job array

### PBS Pro / Torque (Portable Batch System)
**Meaning:** Batch scheduling systems descending from PBS, managing queues and resource requests on clusters.
**Usage:** "PBS Pro's committable reservations held the maintenance-window jobs."
**Related:** job scheduler, queue, resource request, scheduler directives

### queue / partition (Slurm partition, PBS queue)
**Meaning:** A named pool of nodes with specific limits,_walltimes, and access rules for submitted jobs.
**Usage:** "Route long runs to the batch partition and tests to the debug partition."
**Related:** Slurm, PBS, QAOS/QOS, resource limits

### job submission script (batch script)
**Meaning:** A shell script with scheduler directives, environment setup, and the executable command.
**Usage:** "Keep the job submission script in version control beside the input files."
**Related:** scheduler directive, sbatch, qsub, module load

### sbatch / srun / qsub (submission commands)
**Meaning:** Commands to submit batch jobs (sbatch, qsub) or launch parallel steps within allocations (srun).
**Usage:** "Use srun for the MPI launcher so ranks map cleanly onto the allocation."
**Related:** job submission script, allocation, step, parallel launch

### allocation (job allocation)
**Meaning:** Nodes, cores, GPUs, and memory reserved by the scheduler for a running job.
**Usage:** "The allocation shrank to fewer nodes than requested, so the run degraded."
**Related:** resource request, scheduler, node list, SLURM_JOB_NODELIST

### walltime (wall clock limit)
**Meaning:** Maximum permitted elapsed runtime, after which the scheduler kills the job.
**Usage:** "The walltime killed the run at 95%: checkpoint earlier next time."
**Related:** time limit, checkpointing, scheduler, timeout handling

### time limit / time request
**Meaning:** The walltime requested on submission; overestimation delays scheduling under backfill.
**Usage:** "Request an honest time limit; fair-share punishes chronic overestimates."
**Related:** walltime, backfill scheduling, resource request

### resource request (nodes, tasks, CPUs per task, memory, GPUs)
**Meaning:** Declaring compute resources a job needs: tasks, threads per task, RAM, and accelerators.
**Usage:** "Match the resource request to the scaling study, not the whole machine."
**Related:** allocation, --mem, --gpus, partition

### CPUs per task / threads per task
**Meaning:** Threads assigned to each task/process, typically matching OpenMP thread counts.
**Usage:** "Set CPUs per task to 16 so OpenMP threads equal the cores per rank."
**Related:** resource request, hybrid parallelism, OpenMP, oversubscription

### memory request (--mem, --mem-per-cpu)
**Meaning:** Declaring RAM per job or per CPU, beyond which jobs are killed for exceeding limits.
**Usage:** "Under-requesting memory got the job OOM-killed at the mesh-refinement peak."
**Related:** resource request, cgroup limits, memory footprint, OOM killer

### GPU request (--gpus, --gres=gpu)
**Meaning:** Asking the scheduler to allocate accelerators and expose them to the job.
**Usage:** "Request two GPUs per node and set the visible-device mapping accordingly."
**Related:** resource request, GRES, GPU partitioning, MIG instances

### generic resources (GRES)
**Meaning:** Slurm's mechanism for allocating specialised resources beyond CPUs/memory, such as GPUs.
**Usage:** "GRES tracked our unusual coprocessor cards in the accounting records."
**Related:** GPU request, resource request, scheduler, heterogeneous resources

### job array (job-array parallelism)
**Meaning:** Submitting many related tasks as indexed array elements managed as one job.
**Usage:** "A job array of 1000 elements ran the parameter sweep with throttling."
**Related:** parameter sweep, array throttle, sbatch --array, ensemble runs

### array throttle (--array=...%N)
**Meaning:** Capping concurrently running array elements to limit load or licence use.
**Usage:** "Throttle the array to 64 concurrent elements to respect the licence seats."
**Related:** job array, resource request, fair-share accounting

### step (allocation step, srun step)
**Meaning:** A launched sub-job within an allocation, such as separate MPI runs in one batch script.
**Usage:** "Run preprocessing as one step, then the solver as the next step."
**Related:** srun, allocation, job submission script, parallel launch

### interactive job (salloc / interactive session)
**Meaning:** An allocation granting a shell on compute nodes for development and debugging.
**Usage:** "Grab an interactive job on the debug partition to profile the kernel."
**Related:** allocation, development nodes, queue, session

### debug / development partition (interactive queue)
**Meaning:** Small, short-wait partitions for testing, compiling, and short interactive work.
**Usage:** "Compile only on the debug partition; login nodes are for editing."
**Related:** partition, interactive job, queue, test jobs

### QoS (quality of service, Slurm QOS)
**Meaning:** Scheduler classes modifying priority, limits, and preemption for categories of jobs.
**Usage:** "The QoS raised urgent production jobs above routine parameter sweeps."
**Related:** partition, priority, fair-share accounting, preemption

### priority (scheduling priority, multifactor priority)
**Meaning:** A score ordering queued jobs, combining fair-share, age, size, and partition factors in Slurm.
**Usage:** "Priority climbs while waiting, so small jobs eventually jump the queue."
**Related:** fair-share accounting, backfill scheduling, QoS, multifactor priority

### fair-share accounting (fairshare, usage accounting)
**Meaning:** Tracking historical resource consumption so scheduling favours users/projects below target share.
**Usage:** "Fair-share accounting throttled us after last month's hero run."
**Related:** priority, sacct, accounting database, QoS

### sacct / sreport (Slurm accounting)
**Meaning:** Slurm tools querying completed-job and cluster-usage records from the accounting database.
**Usage:** "sacct showed the killed step actually consumed the full allocation."
**Related:** Slurm, fair-share accounting, job history, utilisation reports

### accounting database (SlurmDBD)
**Meaning:** The database storing job, user, and account records for policy and reporting.
**Usage:** "Accounting database outages pause submissions at strict sites."
**Related:** sacct, fair-share accounting, Slurm

### backfill scheduling (backfilling)
**Meaning:** Starting smaller later jobs in idle gaps without delaying reserved earlier jobs.
**Usage:** "Backfill scheduling let our test job leapfrog while the big job waited for nodes."
**Related:** priority, scheduler, reservation, walltime estimates

### reservation (scheduler reservation)
**Meaning:** Future guaranteed resources for a job or event, blocking other allocations in that window.
**Usage:** "A reservation guaranteed the benchmark weekend full-machine access."
**Related:** backfill scheduling, partition, maintenance windows

### preemption (job preemption)
**Meaning:** Scheduler termination or suspension of lower-priority jobs to run higher-priority work.
**Usage:** "Enable preemption with checkpointing, or don't enable it at all."
**Related:** QoS, priority, checkpointing, requeue

### requeue (job requeue, --requeue)
**Meaning:** Automatically resubmitting a failed or preempted job into the queue.
**Usage:** "Set --requeue so node failures restart the step instead of losing the night."
**Related:** preemption, fault tolerance, checkpointing, job retry

### dependency (job dependency, --depend)
**Meaning:** Ordering jobs so a job starts only after predecessors complete in specified states.
**Usage:** "Chain post-processing with an afterok dependency on the solver job."
**Related:** workflow, job array, scheduler, pipeline stages

### heterogeneous jobs (mixed CPU/GPU steps)
**Meaning:** Slurm allocations combining different resource types across steps in one job.
**Usage:** "A heterogeneous job paired GPU solver steps with CPU preprocessing steps."
**Related:** resource request, partition, GRES, allocation

### node features / constraints (--constraint)
**Meaning:** Requesting nodes with specific properties such as GPU model, memory size, or interconnect.
**Usage:** "Constrain the job to nodes with the newer interconnect fabric."
**Related:** partition, resource request, topology, heterogeneous hardware

### topology-aware scheduling (network-aware placement)
**Meaning:** Placing communicating ranks on nearby nodes/topologically compact sets to cut latency.
**Usage:** "Topology-aware scheduling clustered our ranks on one switch leaf."
**Related:** torus topology, fat-tree, process mapping, interconnect

### block-cyclic / node list pinning (SLURM_JOB_NODELIST)
**Meaning:** Environment naming allocated nodes, used to map ranks and tasks onto hardware layout.
**Usage:** "Parse SLURM_JOB_NODELIST to build the rank-to-node map."
**Related:** allocation, process grid, topology-aware scheduling, rank mapping

### rank mapping / task affinity (bind/mask mapping)
**Meaning:** Binding processes/threads to cores, sockets, or GPUs within an allocation.
**Usage:** "Rank mapping one-to-one with GPUs removed device contention."
**Related:** thread pinning, NUMA awareness, oversubscription, hybrid parallelism

### cron / batch queue on login nodes misuse (scheduler etiquette)
**Meaning:** The rule that heavy compute belongs in scheduled jobs, not login nodes, to keep them responsive.
**Usage:** "Running the solver on a login node is the fastest way to be unpopular."
**Related:** interactive job, partition, login node policy, resource etiquette

### cluster / HPC cluster
**Meaning:** A system of networked compute nodes managed as one resource by scheduler and parallel filesystem.
**Usage:** "The cluster's fat-tree fabric keeps allreduce times flat across nodes."
**Related:** interconnect, scheduler, nodes, rack-scale systems

### compute node / login node / data-transfer node (DTN)
**Meaning:** Node roles: computation, user sessions/compilation, and high-speed external data movement.
**Usage:** "Stage datasets through the DTN, never through the login node."
**Related:** cluster, shared filesystem, Globus transfer, data staging

### head node / management node (scheduler controllers)
**Meaning:** Nodes running scheduler controllers, accounting, and filesystem metadata services.
**Usage:** "A single active head node schedules; the standby takes over on failure."
**Related:** Slurm controller (slurmctld), scheduler, high availability

### slurmctld / slurmd (Slurm daemons)
**Meaning:** Controller and per-node daemons implementing scheduling and job execution in Slurm.
**Usage:** "Restarting slurmctld replays the queue without losing allocations."
**Related:** Slurm, job scheduler, controller, node daemons

### interconnect (high-speed interconnect fabric)
**Meaning:** Low-latency high-bandwidth networks (InfiniBand, Slingshot, Ethernet RoCE) connecting compute nodes.
**Usage:** "The interconnect, not the CPUs, limits our allreduce at scale."
**Related:** InfiniBand, RDMA, torus topology, fat-tree topology

### InfiniBand (IB)
**Meaning:** A high-speed RDMA-capable interconnect standard common in HPC clusters.
**Usage:** "InfiniBand HDR links gave the collectives their flat latency curve."
**Related:** interconnect, RDMA, fat-tree topology, MPI performance

### RDMA (remote direct memory access)
**Meaning:** Transferring data directly between node memories, bypassing host CPUs and OS stacks.
**Usage:** "RDMA read the neighbour's halo without involving its CPU."
**Related:** InfiniBand, one-sided communication, zero-copy, latency

### RoCE (RDMA over converged Ethernet)
**Meaning:** RDMA carried over Ethernet networks, merging HPC-style transport with Ethernet fabrics.
**Usage:** "RoCE v2 gave InfiniBand-like latency on our Ethernet spine."
**Related:** RDMA, Ethernet fabric, lossless networking, DCTCP

### lossless Ethernet / priority flow control (PFC, ECN)
**Meaning:** Ethernet features (pause frames, congestion marking) preserving RDMA's no-drop requirements.
**Usage:** "Misconfigured PFC paused the whole fabric during the benchmark."
**Related:** RoCE, RDMA, congestion control, fabric tuning

### fat-tree topology
**Meaning:** A multi-level tree network giving equal bandwidth paths from any node to any other.
**Usage:** "A full-bisection fat-tree kept allreduce costs uniform cluster-wide."
**Related:** interconnect, topology-aware scheduling, torus topology, bisection bandwidth

### torus / dragonfly / hypercube topology
**Meaning:** Regular node interconnection topologies (3D torus, dragonfly groups) with diameter/bandwidth trade-offs.
**Usage:** "The 3D torus rewarded rank layouts matching the physical neighbours."
**Related:** fat-tree topology, topology-aware scheduling, process grid, interconnect

### bisection bandwidth
**Meaning:** Bandwidth across a network's narrowest cut, bounding global communication throughput.
**Usage:** "Bisection bandwidth, not link speed, capped the transpose-heavy solver."
**Related:** fat-tree topology, interconnect, alltoall, communication overhead

### shared filesystem (parallel filesystem)
**Meaning:** Filesystems (Lustre, GPFS/Spectrum Scale, BeeGFS) aggregating node storage for concurrent cluster access.
**Usage:** "The shared filesystem lets every rank read the same mesh file."
**Related:** Lustre, GPFS, POSIX semantics, metadata server

### Lustre (parallel filesystem concepts)
**Meaning:** An open parallel filesystem scaling via object storage targets (OSTs) and metadata servers (MDS).
**Usage:** "Lustre striping tuned to four OSTs fixed our checkpoint write stalls."
**Related:** shared filesystem, stripe size/count, MDS/OST, parallel I/O

### striping (file striping, OST striping)
**Meaning:** Splitting file blocks across storage targets to aggregate bandwidth and distribute load.
**Usage:** "Stripe the checkpoint over all OSTs; a single stripe bottlenecked the write."
**Related:** Lustre, parallel I/O, collective I/O, metadata server

### GPFS / IBM Spectrum Scale (parallel filesystem concepts)
**Meaning:** Commercial parallel filesystems with integrated policy, snapshots, and tiering for HPC data.
**Usage:** "Spectrum Scale tiering migrated cold runs totape transparently."
**Related:** shared filesystem, storage tiering, parallel I/O, snapshots

### BeeGFS / Ceph concepts for HPC storage
**Meaning:** Distributed filesystems offering scalable metadata/data services for cluster storage.
**Usage:** "BeeGFS gave us a second parallel namespace for scratch ensembles."
**Related:** shared filesystem, metadata server, object storage, scratch space

### scratch space (burst buffer / node-local scratch)
**Meaning:** Fast temporary storage, on shared scratch or node-local devices, for staging run data.
**Usage:** "Write checkpoints to node-local scratch, then stage out at the end."
**Related:** burst buffer, data staging, shared filesystem, checkpointing

### burst buffer (node-local or PCIe scratch tier)
**Meaning:** High-speed intermediate storage absorbing I/O bursts between memory and parallel filesystem.
**Usage:** "The burst buffer absorbed the simultaneous checkpoint burst."
**Related:** scratch space, data staging, I/O forwarding, shared filesystem

### data staging (stage-in / stage-out)
**Meaning:** Moving input datasets onto and results off the cluster around job execution.
**Usage:** "Data staging through the DTN overlapped with the queue wait."
**Related:** DTN, workflow, transfer services, burst buffer

### parallel I/O (collective I/O, MPI-IO)
**Meaning:** Coordinated multi-rank file access through MPI-IO/HDF5 parallel interfaces for aggregate bandwidth.
**Usage:** "Parallel I/O with collective buffering cut checkpoint time tenfold."
**Related:** MPI, HDF5, collective buffering, striping

### I/O forwarding (dedicated I/O nodes/aggregators)
**Meaning:** Routing compute-rank I/O through aggregator processes/nodes to the parallel filesystem.
**Usage:** "I/O forwarding shielded ten thousand ranks from metadata-modifying syscalls."
**Related:** parallel I/O, aggregators, MPMD, metadata server

### metadata storm (metadata bottleneck)
**Meaning:** Overload of filesystem metadata servers by many small creates/stats from parallel jobs.
**Usage:** "Thirty thousand ranks statting one-per-rank files caused a metadata storm."
**Related:** shared filesystem, MDS, parallel I/O, single-file-per-job patterns

### utilisation / idle nodes (cluster utilisation)
**Meaning:** Fraction of resources productively allocated, watched alongside queue wait times.
**Usage:** "Utilisation hit 92%, but wait times tell the real user story."
**Related:** fair-share accounting, backfill scheduling, scheduler metrics

### queue wait time / turnaround time
**Meaning:** Elapsed time from submission to completion, combining queue delay and runtime.
**Usage:** "Turnaround time, not raw utilisation, is what users judge us by."
**Related:** priority, backfill scheduling, walltime, scheduler metrics

### node health / drain state (slurm drain/down)
**Meaning:** Scheduler node states (drain, down, maint) removing nodes from allocation while jobs finish.
**Usage:** "Drain the node so running jobs finish before the firmware upgrade."
**Related:** scheduler, node maintenance, requeue, failover

### maintenance window (scheduled downtime)
**Meaning:** Planned periods withdrawing a cluster or partition for upgrades and repairs.
**Usage:** "The maintenance window cleared the queue's longest jobs first."
**Related:** reservation, drain state, scheduler policy

### software modules / environments (module load, Lmod concepts)
**Meaning:** Systems managing compiler/library stacks per job, loading compatible versions into the environment.
**Usage:** "Load the MPI and HDF5 modules matching the build, every submission."
**Related:** job submission script, environment modules, toolchains, reproducibility

### containerised HPC jobs (Apptainer/Singularity, Shifter concepts)
**Meaning:** Running reproducible container images on clusters without privileged daemons.
**Usage:** "Apptainer containers pinned the exact library stack for the rerun."
**Related:** reproducibility, module systems, job submission, software stacks

### heterogeneous cluster (mixed node types)
**Meaning:** Clusters combining CPU generations, GPU models, and memory sizes managed by one scheduler.
**Usage:** "A heterogeneous cluster needs constraints so jobs land on compatible nodes."
**Related:** node features, partition, GPU request, scheduling

### oversubscribed fabric / contention (network contention)
**Meaning:** Performance collapse when many jobs' traffic shares links beyond design ratios.
**Usage:** "Network contention from a neighbouring job doubled our allreduce time."
**Related:** interconnect, bisection bandwidth, topology-aware scheduling, QoS

### job epilog / prolog (scheduler hooks)
**Meaning:** Scripts run at job start/end on nodes for setup, cleanup, and accounting hooks.
**Usage:** "The prolog staged the input; the epilog purged node-local scratch."
**Related:** scheduler, hooks, data staging, cleanup

### sacctmgr / accounts and associations (Slurm accounts)
**Meaning:** Administrative records binding users to accounts/projects with limits and fair-share targets.
**Usage:** "Associations mapped each student to the course account's QoS."
**Related:** fair-share accounting, QoS, accounting database

### partitioned GPU / MIG (multi-instance GPU)
**Meaning:** Splitting one GPU into hardware-isolated instances for smaller jobs.
**Usage:** "MIG partitions let eight small inference jobs share one accelerator card."
**Related:** GPU request, GRES, heterogeneous resources, GPU sharing

### time-slicing / GPU sharing (MPS concepts)
**Meaning:** Software sharing of GPUs among processes via oversubscription mechanisms like MPS.
**Usage:** "MPS sharing doubled throughput for our small-batch kernels."
**Related:** MIG, GPU request, occupancy, CUDA MPS

### CPU oversubscription by scheduler (thin/thick jobs)
**Meaning:** Allocating fewer cores than threads requested ("thin" jobs) to pack interactive work densely.
**Usage:** "Thin interactive jobs oversubscribe cores deliberately for responsiveness."
**Related:** oversubscription, resource request, interactive job, QoS

### array of arrays / workflow managers on clusters (job DAG managers)
**Meaning:** External workflow engines (e.g. pipeline managers) turning steps into dependent scheduler jobs.
**Usage:** "The workflow manager expressed the whole campaign as a job DAG."
**Related:** dependency, DAG scheduling, parameter sweep, ensemble runs

### elastic scaling / cloud bursting (HPC cloud bursting)
**Meaning:** Extending on-premise allocations into cloud capacity when queues grow.
**Usage:** "Cloud bursting absorbed the conference-deadline submission spike."
**Related:** scheduler, heterogeneous resources, cost models, hybrid clusters

### scheduler plugins (priority/select/license plugins)
**Meaning:** Pluggable scheduler components for priority computation, node selection, and licence accounting.
**Usage:** "A licence plugin kept solver jobs under the floating-licence ceiling."
**Related:** Slurm, priority, licensing, node selection

### license-aware scheduling (floating licence limits)
**Meaning:** Constraining concurrent jobs by available commercial solver licences.
**Usage:** "License-aware scheduling queued runs instead of crashing on seat exhaustion."
**Related:** scheduler plugins, QoS, resource constraints, job arrays
