# Schedulers and Clusters

### job scheduler (batch scheduler, workload manager)
**Meaning:** Software allocating cluster resources to queued jobs, enforcing policies on priority and fair use.
**Usage:** "The job scheduler placed our 512-node run in the overnight window."
**Related:** Slurm, PBS, queue, backfill scheduling
**Plain:** A job scheduler is software that decides when and where queued jobs run on a shared group of computers, following rules about priority and fair use.
**Simple:** A restaurant host seats waiting groups at free tables, giving a turn to everyone fairly.

### Slurm
**Meaning:** A widely used open-source HPC workload manager supporting partitions, job arrays, and fair-share scheduling.
**Usage:** "Submit the sweep as a Slurm job array so limits manage the concurrency."
**Related:** job scheduler, partition, sacct accounting, job array
**Plain:** Slurm is free, open-source software that manages shared supercomputers. It sorts nodes into groups, runs batches of related jobs, and shares time fairly between users.
**Simple:** A busy shared kitchen has a manager handing out stoves and ovens to cooks in a fair order.

### PBS Pro / Torque (Portable Batch System)
**Meaning:** Batch scheduling systems descending from PBS, managing queues and resource requests on clusters.
**Usage:** "PBS Pro's committable reservations held the maintenance-window jobs."
**Related:** job scheduler, queue, resource request, scheduler directives
**Plain:** PBS Pro and Torque are batch scheduling programs that come from an older system called PBS. They manage job queues and requests for computing resources on clusters.
**Simple:** Two branches of the same family-run ticket office both hand out numbered tickets and call customers to free counters.

### queue / partition (Slurm partition, PBS queue)
**Meaning:** A named pool of nodes with specific limits,_walltimes, and access rules for submitted jobs.
**Usage:** "Route long runs to the batch partition and tests to the debug partition."
**Related:** Slurm, PBS, QAOS/QOS, resource limits
**Plain:** A partition or queue is a named group of computers on a cluster with its own rules, such as how long jobs may run and who may use them.
**Simple:** A swimming pool has a fast lane for laps and a kids' lane with different rules about who swims where.

### job submission script (batch script)
**Meaning:** A shell script with scheduler directives, environment setup, and the executable command.
**Usage:** "Keep the job submission script in version control beside the input files."
**Related:** scheduler directive, sbatch, qsub, module load
**Plain:** A job submission script is a small text file of commands. It tells the scheduler what resources are needed, sets up the environment, and starts the program.
**Simple:** A note for the babysitter lists bedtime, which snacks to set out, and which movie to play.

### sbatch / srun / qsub (submission commands)
**Meaning:** Commands to submit batch jobs (sbatch, qsub) or launch parallel steps within allocations (srun).
**Usage:** "Use srun for the MPI launcher so ranks map cleanly onto the allocation."
**Related:** job submission script, allocation, step, parallel launch
**Plain:** Commands for a cluster scheduler: sbatch and qsub send a batch job to wait in the queue, while srun starts a parallel task inside resources already given to you.
**Simple:** One button puts your order in the kitchen queue; another tells the cooks at your reserved station to start a dish.

### allocation (job allocation)
**Meaning:** Nodes, cores, GPUs, and memory reserved by the scheduler for a running job.
**Usage:** "The allocation shrank to fewer nodes than requested, so the run degraded."
**Related:** resource request, scheduler, node list, SLURM_JOB_NODELIST
**Plain:** An allocation is the set of computers, processor cores, graphics processors and memory that the scheduler sets aside for one running job.
**Simple:** A hotel books you three rooms and a parking spot; nobody else can use them during your stay.

### walltime (wall clock limit)
**Meaning:** Maximum permitted elapsed runtime, after which the scheduler kills the job.
**Usage:** "The walltime killed the run at 95%: checkpoint earlier next time."
**Related:** time limit, checkpointing, scheduler, timeout handling
**Plain:** Walltime is the longest real time a job may run. When it runs out, the scheduler stops the job, even if it is not finished.
**Simple:** Your laundromat timer runs out and the machine stops mid-cycle, clothes still soapy.

### time limit / time request
**Meaning:** The walltime requested on submission; overestimation delays scheduling under backfill.
**Usage:** "Request an honest time limit; fair-share punishes chronic overestimates."
**Related:** walltime, backfill scheduling, resource request
**Plain:** The time limit is how long you say your job will run when you submit it. Asking for too much time makes the job wait longer to start.
**Simple:** Booking a meeting room for all day means waiting for a free day; booking one hour fits in sooner.

### resource request (nodes, tasks, CPUs per task, memory, GPUs)
**Meaning:** Declaring compute resources a job needs: tasks, threads per task, RAM, and accelerators.
**Usage:** "Match the resource request to the scaling study, not the whole machine."
**Related:** allocation, --mem, --gpus, partition
**Plain:** A resource request lists what a job needs: how many processes, how many threads each, how much memory, and any extra hardware like graphics processors.
**Simple:** Booking a party venue, you say how many tables, how many chairs per table, and whether you need a projector.

### CPUs per task / threads per task
**Meaning:** Threads assigned to each task/process, typically matching OpenMP thread counts.
**Usage:** "Set CPUs per task to 16 so OpenMP threads equal the cores per rank."
**Related:** resource request, hybrid parallelism, OpenMP, oversubscription
**Plain:** This setting gives each process a number of processor cores for its threads, usually matching how many threads that process will start.
**Simple:** Each team in a relay gets as many lanes as it has runners, so nobody shares a lane.

### memory request (--mem, --mem-per-cpu)
**Meaning:** Declaring RAM per job or per CPU, beyond which jobs are killed for exceeding limits.
**Usage:** "Under-requesting memory got the job OOM-killed at the mesh-refinement peak."
**Related:** resource request, cgroup limits, memory footprint, OOM killer
**Plain:** A job states how much memory it needs, either in total or per processor core. If it uses more, the scheduler kills it.
**Simple:** You rent a storage unit of a set size. Bring more boxes than fit, and the manager closes your rental.

### GPU request (--gpus, --gres=gpu)
**Meaning:** Asking the scheduler to allocate accelerators and expose them to the job.
**Usage:** "Request two GPUs per node and set the visible-device mapping accordingly."
**Related:** resource request, GRES, GPU partitioning, MIG instances
**Plain:** A job asks the scheduler for graphics processors, and the scheduler sets them aside and makes them visible to the job.
**Simple:** You ask the rental shop for two bikes, and they unlock exactly those two for you.

### generic resources (GRES)
**Meaning:** Slurm's mechanism for allocating specialised resources beyond CPUs/memory, such as GPUs.
**Usage:** "GRES tracked our unusual coprocessor cards in the accounting records."
**Related:** GPU request, resource request, scheduler, heterogeneous resources
**Plain:** Generic resources are Slurm's way of handing out special hardware beyond ordinary processors and memory, such as graphics processors.
**Simple:** A gym lends towels and lockers automatically, but you ask separately for the one rowing machine.

### job array (job-array parallelism)
**Meaning:** Submitting many related tasks as indexed array elements managed as one job.
**Usage:** "A job array of 1000 elements ran the parameter sweep with throttling."
**Related:** parameter sweep, array throttle, sbatch --array, ensemble runs
**Plain:** A job array sends many similar tasks as one job, each with its own number, so they can be tracked and managed together.
**Simple:** Ordering 100 numbered raffle tickets in one go, instead of buying each one at a separate counter.

### array throttle (--array=...%N)
**Meaning:** Capping concurrently running array elements to limit load or licence use.
**Usage:** "Throttle the array to 64 concurrent elements to respect the licence seats."
**Related:** job array, resource request, fair-share accounting
**Plain:** An array throttle limits how many tasks from a job array may run at the same time, to avoid overloading the system or using too many software licences.
**Simple:** A theme park lets only ten people on the ride at once, even though a hundred are waiting.

### step (allocation step, srun step)
**Meaning:** A launched sub-job within an allocation, such as separate MPI runs in one batch script.
**Usage:** "Run preprocessing as one step, then the solver as the next step."
**Related:** srun, allocation, job submission script, parallel launch
**Plain:** A step is one program launched inside resources a job already holds, such as running a setup program and then the main solver within one script.
**Simple:** With the community hall booked for the day, you hold a morning meeting, then an afternoon party, in the same room.

### interactive job (salloc / interactive session)
**Meaning:** An allocation granting a shell on compute nodes for development and debugging.
**Usage:** "Grab an interactive job on the debug partition to profile the kernel."
**Related:** allocation, development nodes, queue, session
**Plain:** An interactive job reserves cluster computers and gives you a live command window on them, so you can try things out and fix problems by hand.
**Simple:** Instead of mailing a recipe to the chef, you step into the kitchen and cook yourself.

### debug / development partition (interactive queue)
**Meaning:** Small, short-wait partitions for testing, compiling, and short interactive work.
**Usage:** "Compile only on the debug partition; login nodes are for editing."
**Related:** partition, interactive job, queue, test jobs
**Plain:** A debug partition is a small group of cluster computers with short waits and short time limits, meant for testing, building and quick hands-on work.
**Simple:** The express checkout lane is only for a few items, so you get through fast.

### QoS (quality of service, Slurm QOS)
**Meaning:** Scheduler classes modifying priority, limits, and preemption for categories of jobs.
**Usage:** "The QoS raised urgent production jobs above routine parameter sweeps."
**Related:** partition, priority, fair-share accounting, preemption
**Plain:** Quality of service sets up classes of jobs, each with its own priority, limits, and rules about whether it can bump other jobs.
**Simple:** Airline boarding groups: first class boards early and may take seats held for others.

### priority (scheduling priority, multifactor priority)
**Meaning:** A score ordering queued jobs, combining fair-share, age, size, and partition factors in Slurm.
**Usage:** "Priority climbs while waiting, so small jobs eventually jump the queue."
**Related:** fair-share accounting, backfill scheduling, QoS, multifactor priority
**Plain:** Each waiting job gets a score that decides its place in line. In Slurm the score mixes fair share, waiting time, job size and partition.
**Simple:** A theme park lets in waiting guests by a points score from waiting time, ticket type and past visits.

### fair-share accounting (fairshare, usage accounting)
**Meaning:** Tracking historical resource consumption so scheduling favours users/projects below target share.
**Usage:** "Fair-share accounting throttled us after last month's hero run."
**Related:** priority, sacct, accounting database, QoS
**Plain:** The scheduler tracks how much each user or project has used. Those who have used less than their fair share get their jobs moved up.
**Simple:** Siblings share a game console; whoever played least this week gets the next turn.

### sacct / sreport (Slurm accounting)
**Meaning:** Slurm tools querying completed-job and cluster-usage records from the accounting database.
**Usage:** "sacct showed the killed step actually consumed the full allocation."
**Related:** Slurm, fair-share accounting, job history, utilisation reports
**Plain:** Slurm commands that look up records of finished jobs and overall cluster usage from the accounting database.
**Simple:** Checking your bank app to see past purchases and how much you spent this month.

### accounting database (SlurmDBD)
**Meaning:** The database storing job, user, and account records for policy and reporting.
**Usage:** "Accounting database outages pause submissions at strict sites."
**Related:** sacct, fair-share accounting, Slurm
**Plain:** The accounting database stores records of jobs, users and accounts, used to enforce rules and make usage reports.
**Simple:** A library's records show every book each member borrowed, used to enforce borrowing limits.

### backfill scheduling (backfilling)
**Meaning:** Starting smaller later jobs in idle gaps without delaying reserved earlier jobs.
**Usage:** "Backfill scheduling let our test job leapfrog while the big job waited for nodes."
**Related:** priority, scheduler, reservation, walltime estimates
**Plain:** While a big job waits for its reserved start time, the scheduler fits smaller jobs into idle gaps, as long as they do not delay that earlier job.
**Simple:** While a big group waits for a long table, a couple is seated at a small table that frees up in time.

### reservation (scheduler reservation)
**Meaning:** Future guaranteed resources for a job or event, blocking other allocations in that window.
**Usage:** "A reservation guaranteed the benchmark weekend full-machine access."
**Related:** backfill scheduling, partition, maintenance windows
**Plain:** A reservation sets aside certain resources for a future time window for a specific job or event, so nothing else can use them then.
**Simple:** A restaurant ropes off a table for a birthday party at 7 pm; walk-ins can't sit there.

### preemption (job preemption)
**Meaning:** Scheduler termination or suspension of lower-priority jobs to run higher-priority work.
**Usage:** "Enable preemption with checkpointing, or don't enable it at all."
**Related:** QoS, priority, checkpointing, requeue
**Plain:** The scheduler stops or pauses lower-priority jobs to free resources for more important work.
**Simple:** An ambulance arrives, so other cars pull over and wait until it passes.

### requeue (job requeue, --requeue)
**Meaning:** Automatically resubmitting a failed or preempted job into the queue.
**Usage:** "Set --requeue so node failures restart the step instead of losing the night."
**Related:** preemption, fault tolerance, checkpointing, job retry
**Plain:** Requeue means a job that failed or was pushed aside is automatically put back into the waiting line to run again.
**Simple:** Your ride gets cancelled, so the app automatically puts you back in line for the next car.

### dependency (job dependency, --depend)
**Meaning:** Ordering jobs so a job starts only after predecessors complete in specified states.
**Usage:** "Chain post-processing with an afterok dependency on the solver job."
**Related:** workflow, job array, scheduler, pipeline stages
**Plain:** A dependency makes a job wait until other jobs have finished in a chosen way, such as succeeding, before it can start.
**Simple:** You can't ice the cake until it has finished baking and cooled.

### heterogeneous jobs (mixed CPU/GPU steps)
**Meaning:** Slurm allocations combining different resource types across steps in one job.
**Usage:** "A heterogeneous job paired GPU solver steps with CPU preprocessing steps."
**Related:** resource request, partition, GRES, allocation
**Plain:** A heterogeneous job combines different kinds of resources, such as regular processors and graphics processors, in different parts of one Slurm job.
**Simple:** One moving day uses a big truck for furniture and a small car for fragile lamps.

### node features / constraints (--constraint)
**Meaning:** Requesting nodes with specific properties such as GPU model, memory size, or interconnect.
**Usage:** "Constrain the job to nodes with the newer interconnect fabric."
**Related:** partition, resource request, topology, heterogeneous hardware
**Plain:** A job can ask only for computers with certain properties, such as a particular graphics processor model, memory size or network type.
**Simple:** Booking a hotel room you tick boxes: must have a sea view and a bathtub.

### topology-aware scheduling (network-aware placement)
**Meaning:** Placing communicating ranks on nearby nodes/topologically compact sets to cut latency.
**Usage:** "Topology-aware scheduling clustered our ranks on one switch leaf."
**Related:** torus topology, fat-tree, process mapping, interconnect
**Plain:** The scheduler places processes that talk to each other on computers that are close together in the network, so their messages travel shorter distances.
**Simple:** Seating a group project's members at the same table instead of scattering them around the classroom.

### block-cyclic / node list pinning (SLURM_JOB_NODELIST)
**Meaning:** Environment naming allocated nodes, used to map ranks and tasks onto hardware layout.
**Usage:** "Parse SLURM_JOB_NODELIST to build the rank-to-node map."
**Related:** allocation, process grid, topology-aware scheduling, rank mapping
**Plain:** The scheduler gives a job a list naming the computers it was given. The job uses this list to decide which processes run on which machine.
**Simple:** The party host gets a list of which rooms were booked and assigns each guest group a room.

### rank mapping / task affinity (bind/mask mapping)
**Meaning:** Binding processes/threads to cores, sockets, or GPUs within an allocation.
**Usage:** "Rank mapping one-to-one with GPUs removed device contention."
**Related:** thread pinning, NUMA awareness, oversubscription, hybrid parallelism
**Plain:** Each process or thread is tied to particular processor cores, chip sockets or graphics processors within the job's resources, so it stays put.
**Simple:** Each student gets an assigned seat for the whole exam instead of moving around.

### cron / batch queue on login nodes misuse (scheduler etiquette)
**Meaning:** The rule that heavy compute belongs in scheduled jobs, not login nodes, to keep them responsive.
**Usage:** "Running the solver on a login node is the fastest way to be unpopular."
**Related:** interactive job, partition, login node policy, resource etiquette
**Plain:** The expected practice is that heavy computing runs as scheduled jobs on compute machines, not on shared login machines, so those stay quick for everyone.
**Simple:** You don't cook a full feast at the office coffee machine; others are waiting for coffee.

### cluster / HPC cluster
**Meaning:** A system of networked compute nodes managed as one resource by scheduler and parallel filesystem.
**Usage:** "The cluster's fat-tree fabric keeps allreduce times flat across nodes."
**Related:** interconnect, scheduler, nodes, rack-scale systems
**Plain:** A cluster is many networked computers managed as one shared resource, with a scheduler handing out work and a shared storage system.
**Simple:** A food court with many stalls, one manager directing customers, and a shared pantry.

### compute node / login node / data-transfer node (DTN)
**Meaning:** Node roles: computation, user sessions/compilation, and high-speed external data movement.
**Usage:** "Stage datasets through the DTN, never through the login node."
**Related:** cluster, shared filesystem, Globus transfer, data staging
**Plain:** Cluster computers have roles: compute nodes do the heavy work, login nodes are where users sign in and build programs, and transfer nodes move data quickly in and out.
**Simple:** At a restaurant, the kitchen cooks, the front counter takes orders, and the loading door handles deliveries.

### head node / management node (scheduler controllers)
**Meaning:** Nodes running scheduler controllers, accounting, and filesystem metadata services.
**Usage:** "A single active head node schedules; the standby takes over on failure."
**Related:** Slurm controller (slurmctld), scheduler, high availability
**Plain:** Head nodes are the cluster computers that run the scheduler's control program, usage records, and the file system's bookkeeping.
**Simple:** A school office runs the timetable, attendance records and room keys, while classrooms do the teaching.

### slurmctld / slurmd (Slurm daemons)
**Meaning:** Controller and per-node daemons implementing scheduling and job execution in Slurm.
**Usage:** "Restarting slurmctld replays the queue without losing allocations."
**Related:** Slurm, job scheduler, controller, node daemons
**Plain:** Slurm runs as background programs: one central controller decides scheduling, and a helper on each computer starts and watches jobs there.
**Simple:** A dispatcher assigns deliveries, and a driver in each van carries them out and reports back.

### interconnect (high-speed interconnect fabric)
**Meaning:** Low-latency high-bandwidth networks (InfiniBand, Slingshot, Ethernet RoCE) connecting compute nodes.
**Usage:** "The interconnect, not the CPUs, limits our allreduce at scale."
**Related:** InfiniBand, RDMA, torus topology, fat-tree topology
**Plain:** The interconnect is the fast, low-delay network that links the computers in a cluster so they can exchange data quickly.
**Simple:** A pneumatic tube system in a hospital zips samples between departments in seconds.

### InfiniBand (IB)
**Meaning:** A high-speed RDMA-capable interconnect standard common in HPC clusters.
**Usage:** "InfiniBand HDR links gave the collectives their flat latency curve."
**Related:** interconnect, RDMA, fat-tree topology, MPI performance
**Plain:** InfiniBand is a fast network standard common in clusters. It lets one computer read or write another's memory directly.
**Simple:** A private express lane between offices that hands papers straight onto the other desk.

### RDMA (remote direct memory access)
**Meaning:** Transferring data directly between node memories, bypassing host CPUs and OS stacks.
**Usage:** "RDMA read the neighbour's halo without involving its CPU."
**Related:** InfiniBand, one-sided communication, zero-copy, latency
**Plain:** Data moves straight from one computer's memory into another's, without the processors or operating systems of either machine handling it.
**Simple:** A conveyor belt carries boxes from one warehouse shelf directly to another, with no worker touching them.

### RoCE (RDMA over converged Ethernet)
**Meaning:** RDMA carried over Ethernet networks, merging HPC-style transport with Ethernet fabrics.
**Usage:** "RoCE v2 gave InfiniBand-like latency on our Ethernet spine."
**Related:** RDMA, Ethernet fabric, lossless networking, DCTCP
**Plain:** RoCE carries direct memory-to-memory transfers over ordinary Ethernet networks, combining that speedy cluster style of transfer with common network gear.
**Simple:** Express delivery trucks drive on regular public roads instead of needing their own private highway.

### lossless Ethernet / priority flow control (PFC, ECN)
**Meaning:** Ethernet features (pause frames, congestion marking) preserving RDMA's no-drop requirements.
**Usage:** "Misconfigured PFC paused the whole fabric during the benchmark."
**Related:** RoCE, RDMA, congestion control, fabric tuning
**Plain:** Ethernet features that pause senders or mark busy traffic so data is not dropped, which direct memory-to-memory transfers require.
**Simple:** A traffic light holds cars at the on-ramp so the highway never overflows and no car gets turned away.

### fat-tree topology
**Meaning:** A multi-level tree network giving equal bandwidth paths from any node to any other.
**Usage:** "A full-bisection fat-tree kept allreduce costs uniform cluster-wide."
**Related:** interconnect, topology-aware scheduling, torus topology, bisection bandwidth
**Plain:** A fat-tree is a layered network shaped like a tree, with more links near the top, so any computer can reach any other with equal speed.
**Simple:** A mall where every shop is the same number of escalators away, with wider escalators near the top floor.

### torus / dragonfly / hypercube topology
**Meaning:** Regular node interconnection topologies (3D torus, dragonfly groups) with diameter/bandwidth trade-offs.
**Usage:** "The 3D torus rewarded rank layouts matching the physical neighbours."
**Related:** fat-tree topology, topology-aware scheduling, process grid, interconnect
**Plain:** These are regular patterns for wiring cluster computers together, such as a 3D grid that wraps around or linked groups. Each trades distance between machines against bandwidth.
**Simple:** Towns linked by a ring road, by direct highways between town groups, or by a grid of streets.

### bisection bandwidth
**Meaning:** Bandwidth across a network's narrowest cut, bounding global communication throughput.
**Usage:** "Bisection bandwidth, not link speed, capped the transpose-heavy solver."
**Related:** fat-tree topology, interconnect, alltoall, communication overhead
**Plain:** Split a network into two halves at its weakest point and measure how much data can cross. That amount limits communication across the whole system.
**Simple:** A city split by a river can only move as many cars between halves as its bridges carry.

### shared filesystem (parallel filesystem)
**Meaning:** Filesystems (Lustre, GPFS/Spectrum Scale, BeeGFS) aggregating node storage for concurrent cluster access.
**Usage:** "The shared filesystem lets every rank read the same mesh file."
**Related:** Lustre, GPFS, POSIX semantics, metadata server
**Plain:** A shared file system spreads storage across many servers and lets all cluster computers read and write the same files at the same time.
**Simple:** A shared online folder that a whole class can open and edit together, its files kept on many drives.

### Lustre (parallel filesystem concepts)
**Meaning:** An open parallel filesystem scaling via object storage targets (OSTs) and metadata servers (MDS).
**Usage:** "Lustre striping tuned to four OSTs fixed our checkpoint write stalls."
**Related:** shared filesystem, stripe size/count, MDS/OST, parallel I/O
**Plain:** Lustre is an open file system for large computer clusters. File contents are spread across many storage servers, while separate servers track names and locations, so many machines can read and write together.
**Simple:** A huge library splits each book's pages across many shelves, and one front desk tells readers where every page sits.

### striping (file striping, OST striping)
**Meaning:** Splitting file blocks across storage targets to aggregate bandwidth and distribute load.
**Usage:** "Stripe the checkpoint over all OSTs; a single stripe bottlenecked the write."
**Related:** Lustre, parallel I/O, collective I/O, metadata server
**Plain:** A file is cut into blocks that are spread across several storage devices. Reading or writing then uses all devices at once, adding up their speed and sharing the work.
**Simple:** Four friends each copy one quarter of a long essay at the same time, finishing far sooner than one person alone.

### GPFS / IBM Spectrum Scale (parallel filesystem concepts)
**Meaning:** Commercial parallel filesystems with integrated policy, snapshots, and tiering for HPC data.
**Usage:** "Spectrum Scale tiering migrated cold runs totape transparently."
**Related:** shared filesystem, storage tiering, parallel I/O, snapshots
**Plain:** Commercial file systems that let many machines in a large cluster share files at once. They include built-in rules, saved snapshots of files, and automatic moving of data between faster and cheaper storage.
**Simple:** A warehouse automatically shifts boxes nobody touched in months to a cheap back room, and photographs every shelf each night.

### BeeGFS / Ceph concepts for HPC storage
**Meaning:** Distributed filesystems offering scalable metadata/data services for cluster storage.
**Usage:** "BeeGFS gave us a second parallel namespace for scratch ensembles."
**Related:** shared filesystem, metadata server, object storage, scratch space
**Plain:** File systems spread across many servers that store a cluster's files. Separate services track file names and locations and hold the contents, and each part can grow by adding servers.
**Simple:** A school adds more lockers and more hall monitors as students arrive, so everyone still finds their stuff quickly.

### scratch space (burst buffer / node-local scratch)
**Meaning:** Fast temporary storage, on shared scratch or node-local devices, for staging run data.
**Usage:** "Write checkpoints to node-local scratch, then stage out at the end."
**Related:** burst buffer, data staging, shared filesystem, checkpointing
**Plain:** Fast, temporary storage where a running job keeps its working files. It may be shared across the cluster or sit on each computer itself, and files are moved elsewhere when the work is done.
**Simple:** You work out a math problem on scrap paper, then copy only the final answer into your notebook.

### burst buffer (node-local or PCIe scratch tier)
**Meaning:** High-speed intermediate storage absorbing I/O bursts between memory and parallel filesystem.
**Usage:** "The burst buffer absorbed the simultaneous checkpoint burst."
**Related:** scratch space, data staging, I/O forwarding, shared filesystem
**Plain:** A layer of very fast storage between a computer's memory and the large shared file system. It quickly soaks up sudden floods of saved data, then passes them on more slowly.
**Simple:** A sink catches a sudden bucket of water, then drains it slowly down the narrow pipe without overflowing.

### data staging (stage-in / stage-out)
**Meaning:** Moving input datasets onto and results off the cluster around job execution.
**Usage:** "Data staging through the DTN overlapped with the queue wait."
**Related:** DTN, workflow, transfer services, burst buffer
**Plain:** Before a job runs, its input files are copied onto the cluster; after it finishes, the results are copied off to longer-term storage.
**Simple:** Before baking, you set all ingredients on the counter; afterward, you box the cookies and carry them away.

### parallel I/O (collective I/O, MPI-IO)
**Meaning:** Coordinated multi-rank file access through MPI-IO/HDF5 parallel interfaces for aggregate bandwidth.
**Usage:** "Parallel I/O with collective buffering cut checkpoint time tenfold."
**Related:** MPI, HDF5, collective buffering, striping
**Plain:** Many processes of one program read or write the same file together in a coordinated way, through special shared code libraries. Their combined speed is much higher than one process working alone.
**Simple:** A whole class paints one big mural together, each student filling their assigned square at the same time.

### I/O forwarding (dedicated I/O nodes/aggregators)
**Meaning:** Routing compute-rank I/O through aggregator processes/nodes to the parallel filesystem.
**Usage:** "I/O forwarding shielded ten thousand ranks from metadata-modifying syscalls."
**Related:** parallel I/O, aggregators, MPMD, metadata server
**Plain:** Instead of every computing process talking to the shared file system directly, their file requests are passed to a few helper processes or machines, which send them on to the file system.
**Simple:** Instead of every student phoning the principal, each class sends its questions through one class rep who visits the office.

### metadata storm (metadata bottleneck)
**Meaning:** Overload of filesystem metadata servers by many small creates/stats from parallel jobs.
**Usage:** "Thirty thousand ranks statting one-per-rank files caused a metadata storm."
**Related:** shared filesystem, MDS, parallel I/O, single-file-per-job patterns
**Plain:** Many parallel processes create or check huge numbers of small files at once. The servers that track file names and details (metadata servers) get overloaded, slowing everyone using the file system.
**Simple:** Thousands of people all ask one librarian "where's my book?" at the same moment, and the whole library grinds to a halt.

### utilisation / idle nodes (cluster utilisation)
**Meaning:** Fraction of resources productively allocated, watched alongside queue wait times.
**Usage:** "Utilisation hit 92%, but wait times tell the real user story."
**Related:** fair-share accounting, backfill scheduling, scheduler metrics
**Plain:** The share of a cluster's machines doing useful assigned work rather than sitting idle. It is watched together with how long jobs wait in line.
**Simple:** A restaurant counts how many tables are full while also checking how long people stand waiting at the door.

### queue wait time / turnaround time
**Meaning:** Elapsed time from submission to completion, combining queue delay and runtime.
**Usage:** "Turnaround time, not raw utilisation, is what users judge us by."
**Related:** priority, backfill scheduling, walltime, scheduler metrics
**Plain:** The total time from submitting a job until it finishes. It adds the time spent waiting in line to the time the job actually runs.
**Simple:** Your pizza waits in line behind other orders, then bakes; the wait until it reaches your hands counts both parts.

### node health / drain state (slurm drain/down)
**Meaning:** Scheduler node states (drain, down, maint) removing nodes from allocation while jobs finish.
**Usage:** "Drain the node so running jobs finish before the firmware upgrade."
**Related:** scheduler, node maintenance, requeue, failover
**Plain:** The scheduler marks a machine as drained, down or in maintenance so it gets no new jobs. When draining, jobs already running there are allowed to finish first.
**Simple:** A cashier flips the sign to "lane closed" but still serves the customers already standing in line.

### maintenance window (scheduled downtime)
**Meaning:** Planned periods withdrawing a cluster or partition for upgrades and repairs.
**Usage:** "The maintenance window cleared the queue's longest jobs first."
**Related:** reservation, drain state, scheduler policy
**Plain:** A planned period when a cluster, or part of it, is taken out of service so staff can upgrade or repair it.
**Simple:** A swimming pool posts that it closes every Monday morning for cleaning, so swimmers plan their visits around it.

### software modules / environments (module load, Lmod concepts)
**Meaning:** Systems managing compiler/library stacks per job, loading compatible versions into the environment.
**Usage:** "Load the MPI and HDF5 modules matching the build, every submission."
**Related:** job submission script, environment modules, toolchains, reproducibility
**Plain:** A tool that lets each job switch on chosen versions of programming tools and code libraries that fit together. Loading a module sets up the job's surroundings so those exact versions are used.
**Simple:** Before cooking, you take one matching set of pots and utensils from the cupboard, so nothing from another set gets mixed in.

### containerised HPC jobs (Apptainer/Singularity, Shifter concepts)
**Meaning:** Running reproducible container images on clusters without privileged daemons.
**Usage:** "Apptainer containers pinned the exact library stack for the rerun."
**Related:** reproducibility, module systems, job submission, software stacks
**Plain:** A program is packed with everything it needs into a container image (a sealed bundle) and run on a cluster. No special administrator-level background service is needed, and the same bundle runs repeatably.
**Simple:** You pack a lunchbox with every ingredient already inside, so it tastes the same at whichever cafeteria table you open it.

### heterogeneous cluster (mixed node types)
**Meaning:** Clusters combining CPU generations, GPU models, and memory sizes managed by one scheduler.
**Usage:** "A heterogeneous cluster needs constraints so jobs land on compatible nodes."
**Related:** node features, partition, GPU request, scheduling
**Plain:** A cluster that mixes different machines, such as older and newer processors, different graphics chips and different memory sizes, all handed out by one scheduler.
**Simple:** A rental shop offers bikes, scooters and cargo bikes from one counter; you ask for the kind your trip needs.

### oversubscribed fabric / contention (network contention)
**Meaning:** Performance collapse when many jobs' traffic shares links beyond design ratios.
**Usage:** "Network contention from a neighbouring job doubled our allreduce time."
**Related:** interconnect, bisection bandwidth, topology-aware scheduling, QoS
**Plain:** When many jobs send traffic over the same network links beyond what those links were built to carry, the links get crowded and every job's communication slows sharply.
**Simple:** Everyone in the house streams video at once, and your game starts lagging because the home internet is crowded.

### job epilog / prolog (scheduler hooks)
**Meaning:** Scripts run at job start/end on nodes for setup, cleanup, and accounting hooks.
**Usage:** "The prolog staged the input; the epilog purged node-local scratch."
**Related:** scheduler, hooks, data staging, cleanup
**Plain:** Scripts the scheduler runs on each machine just before a job starts and right after it ends. They handle setup, cleanup and recording what resources the job used.
**Simple:** Before a party, someone sets out chairs; after it ends, someone stacks them and notes how many guests came.

### sacctmgr / accounts and associations (Slurm accounts)
**Meaning:** Administrative records binding users to accounts/projects with limits and fair-share targets.
**Usage:** "Associations mapped each student to the course account's QoS."
**Related:** fair-share accounting, QoS, accounting database
**Plain:** Admin records that link each user to a project account. Each link sets limits and a fair-share target, controlling how much of the cluster that user can get.
**Simple:** Each student's library card is tied to their class, which decides how many books they can borrow at once.

### partitioned GPU / MIG (multi-instance GPU)
**Meaning:** Splitting one GPU into hardware-isolated instances for smaller jobs.
**Usage:** "MIG partitions let eight small inference jobs share one accelerator card."
**Related:** GPU request, GRES, heterogeneous resources, GPU sharing
**Plain:** One graphics processor (GPU) is split into several separate pieces, each walled off in the hardware. Smaller jobs each get their own piece and can't disturb one another.
**Simple:** A big pizza is cut into slices on separate plates, so each friend eats theirs without touching anyone else's.

### time-slicing / GPU sharing (MPS concepts)
**Meaning:** Software sharing of GPUs among processes via oversubscription mechanisms like MPS.
**Usage:** "MPS sharing doubled throughput for our small-batch kernels."
**Related:** MIG, GPU request, occupancy, CUDA MPS
**Plain:** Software lets several processes share one graphics processor (GPU), giving it more work than it has dedicated room for. Tools like MPS let their small tasks run on it together.
**Simple:** Several kids share one game console, taking turns or playing together, instead of each needing their own console.

### CPU oversubscription by scheduler (thin/thick jobs)
**Meaning:** Allocating fewer cores than threads requested ("thin" jobs) to pack interactive work densely.
**Usage:** "Thin interactive jobs oversubscribe cores deliberately for responsiveness."
**Related:** oversubscription, resource request, interactive job, QoS
**Plain:** The scheduler gives a job fewer processor cores than the threads (parallel tasks) it asks for. These "thin" jobs let more interactive work fit tightly onto each machine.
**Simple:** A café seats six people at a four-person table because most just sip coffee and rarely need the full space.

### array of arrays / workflow managers on clusters (job DAG managers)
**Meaning:** External workflow engines (e.g. pipeline managers) turning steps into dependent scheduler jobs.
**Usage:** "The workflow manager expressed the whole campaign as a job DAG."
**Related:** dependency, DAG scheduling, parameter sweep, ensemble runs
**Plain:** A separate workflow tool takes the steps of a pipeline and submits each one as a scheduler job. Each job waits until the jobs it depends on have finished.
**Simple:** A recipe app starts the oven timer only after chopping is marked done, then starts frosting only after baking ends.

### elastic scaling / cloud bursting (HPC cloud bursting)
**Meaning:** Extending on-premise allocations into cloud capacity when queues grow.
**Usage:** "Cloud bursting absorbed the conference-deadline submission spike."
**Related:** scheduler, heterogeneous resources, cost models, hybrid clusters
**Plain:** When the local cluster's waiting line grows too long, extra jobs are sent to rented cloud computers, extending the cluster's capacity.
**Simple:** A bakery swamped before a holiday rents a neighbor's oven to bake the extra orders.

### scheduler plugins (priority/select/license plugins)
**Meaning:** Pluggable scheduler components for priority computation, node selection, and licence accounting.
**Usage:** "A licence plugin kept solver jobs under the floating-licence ceiling."
**Related:** Slurm, priority, licensing, node selection
**Plain:** Swappable add-on parts of a scheduler that work out job priority, pick which machines a job gets, and count software licences in use.
**Simple:** A board game comes with swappable rule cards: one decides who goes first, another decides which square you land on.

### license-aware scheduling (floating licence limits)
**Meaning:** Constraining concurrent jobs by available commercial solver licences.
**Usage:** "License-aware scheduling queued runs instead of crashing on seat exhaustion."
**Related:** scheduler plugins, QoS, resource constraints, job arrays
**Plain:** The scheduler limits how many jobs run at once based on how many paid software licences are free. Extra jobs wait until a licence frees up.
**Simple:** A library owns three copies of a game; the fourth borrower waits until someone returns one.

### supercomputer
**Meaning:** A computer system at the top tier of computing performance, typically thousands of nodes with CPUs and GPUs joined by a fast interconnect, used for large simulations and AI training. Performance is measured in FLOPS and ranked on lists such as the TOP500.
**Usage:** "The climate run needs a few million core-hours, so we applied for time on the national supercomputer."
**Related:** high-performance computing (HPC), FLOPS, interconnect, cluster / HPC cluster
**Plain:** An extremely powerful computer, really many thousands of computers linked together, used for huge calculations like weather forecasting or simulating the universe.
**Simple:** Like a stadium full of people solving one giant puzzle together, each working on their own piece at the same time.

### exascale computing
**Meaning:** Computing systems capable of at least 10^18 floating-point operations per second (one exaflop), first reached in 2022. Exascale brings challenges in power, parallelism, accelerators, resilience and data movement.
**Usage:** "The code has to scale to tens of thousands of GPUs to be ready for exascale."
**Related:** supercomputer, heterogeneous computing, performance portability, HPL / HPCG benchmarks (LINPACK vs conjugate gradient)
**Plain:** The newest class of supercomputers, able to do a billion billion calculations every second.
**Simple:** Like every person on Earth doing one calculation per second for nearly four years, all squeezed into a single second.

### node / socket / core (HPC hardware hierarchy)
**Meaning:** The physical levels of a cluster: a node is one server, containing one or more sockets each holding a CPU package, which has many cores. Job placement and binding across these levels affect memory locality and performance.
**Usage:** "Bind one MPI rank per socket and use OpenMP threads across that socket's cores."
**Related:** compute node / login node / data-transfer node (DTN), NUMA (non-uniform memory access), process binding (affinity), MPI (Message Passing Interface)
**Plain:** The building blocks of a supercomputer: many separate computers, each with a few processor chips, each chip with many workers inside.
**Simple:** Like an office park: buildings, floors in each building, and desks on each floor.

### Spack / EasyBuild (HPC package managers)
**Meaning:** Package managers that build scientific software from source with many variants of compilers, MPI and options, side by side on clusters. Spack uses a spec syntax and environments; EasyBuild uses easyconfig recipes and generates environment modules.
**Usage:** "spack install petsc +cuda ^openmpi gives us a consistent stack without asking the admins."
**Related:** software modules / environments (module load, Lmod concepts), Conda (environment and package manager), compiler toolchain, lockfile (reproducible deps)
**Plain:** Tools that download and build scientific programs on supercomputers in many versions side by side, with all their needed parts.
**Simple:** Like a meal kit service that can prepare the same dish with different ingredients for each customer's diet.

### NVLink (GPU interconnect)
**Meaning:** A high-bandwidth, low-latency point-to-point interconnect between NVIDIA GPUs, and to some CPUs, much faster than PCIe; NVSwitch extends it to all-to-all links. It speeds multi-GPU training and simulation communication.
**Usage:** "The all-reduce is fast inside the node thanks to NVLink, but slows across InfiniBand."
**Related:** GPU-aware MPI (CUDA-aware MPI), PCI Express (PCIe, PCI), InfiniBand (IB), collective communication
**Plain:** A very fast direct cable connection between graphics chips so they can share data much quicker than over the usual path.
**Simple:** Like a private hallway between two offices instead of going through the crowded main lobby.

### Open OnDemand (HPC web portal)
**Meaning:** An open-source web portal for HPC clusters where users manage files, submit jobs and start Jupyter, RStudio or remote desktops in the browser. It lowers the entry barrier for people without command line experience.
**Usage:** "Tell new users to start with Open OnDemand, they don't need SSH for a notebook."
**Related:** job scheduler, interactive job, compute node / login node / data-transfer node, JupyterHub
**Plain:** A website through which people use a supercomputer without typing commands.
**Simple:** A hotel lobby with a friendly desk, instead of having to find the staff entrance yourself.
