# HPC and Parallel Computing

### MPI (Message Passing Interface)
**Meaning:** A standard for distributed-memory parallelism in which processes communicate by explicitly sending and receiving messages.
**Usage:** "We rewrote the solver in MPI so it can span a thousand ranks."
**Related:** rank, collective operation, communicator, domain decomposition

### rank (MPI process rank, global rank)
**Meaning:** The integer identifier of a process within an MPI communicator, usually from 0 to size minus one.
**Usage:** "Rank zero writes the checkpoint while the other ranks keep computing."
**Related:** MPI, communicator, SPMD, process grid

### communicator
**Meaning:** An MPI context that defines a group of processes that can communicate with each other.
**Usage:** "Create a separate communicator for the I/O ranks so the collectives don't block the compute ranks."
**Related:** MPI, rank, sub-communicator, collective operation

### collective operation (collective)
**Meaning:** An MPI communication involving all processes in a communicator, such as broadcast, reduce, or allreduce.
**Usage:** "Replace the hand-rolled reduction with one allreduce collective."
**Related:** MPI, broadcast, allreduce, barrier

### point-to-point communication (p2p)
**Meaning:** MPI messaging between one sending rank and one receiving rank, as opposed to a collective involving the whole group.
**Usage:** "Use point-to-point sends for the halo exchange with each neighbour."
**Related:** MPI, send/recv, halo exchange, blocking communication

### blocking communication
**Meaning:** An MPI send or receive that does not return until buffering or matching makes completion safe.
**Usage:** "The blocking receive hid a deadlock that only appeared at full scale."
**Related:** non-blocking communication, MPI_Send, MPI_Recv, deadlock

### non-blocking communication
**Meaning:** An MPI operation that initiates communication and returns immediately, with completion checked later.
**Usage:** "Post the non-blocking halo exchange early so we can pack the interior meanwhile."
**Related:** blocking communication, Isend, request, overlap

### broadcast (Bcast)
**Meaning:** A collective in which one root rank sends the same data to every rank in the communicator.
**Usage:** "Broadcast the material properties once at startup instead of reading the file on every rank."
**Related:** collective operation, reduction, scatter, gather

### reduction (Reduce, Allreduce)
**Meaning:** A collective that combines values from many ranks with an operation such as sum, minimum, or maximum.
**Usage:** "One allreduce gives every rank the global residual norm."
**Related:** collective operation, broadcast, dot product, convergence

### scatter / gather (Scatter, Gather, Allgather, Alltoall)
**Meaning:** Collectives that distribute partitioned data to ranks or collect partitioned results back to one or all ranks.
**Usage:** "Scatter the initial mesh blocks, then gather the residuals for the convergence check."
**Related:** collective operation, broadcast, domain decomposition, partitioning

### barrier (MPI_Barrier)
**Meaning:** A collective that blocks every rank until all ranks in the communicator arrive.
**Usage:** "Put a barrier before timing so no rank starts the benchmark early."
**Related:** collective operation, synchronization, synchronisation, load imbalance

### SPMD (single program, multiple data)
**Meaning:** A parallel style where all processes run the same program but operate on different data partitions.
**Usage:** "The code follows SPMD: every rank runs the same loop over its own subdomain."
**Related:** MPI, rank, domain decomposition, MPMD

### MPMD (multiple program, multiple data)
**Meaning:** A parallel style where different processes run different programs or roles, such as compute ranks and I/O ranks.
**Usage:** "Use MPMD so dedicated writer ranks handle output while compute ranks keep stepping."
**Related:** SPMD, communicator, asynchronous I/O, coupling

### domain decomposition
**Meaning:** Splitting a spatial domain or problem into subdomains, each owned by one process or thread.
**Usage:** "Domain decomposition by slabs keeps each rank's halo exchange to two neighbours."
**Related:** partitioning, halo exchange, submeshing, load balancing

### partitioning (mesh partitioning, load partitioning)
**Meaning:** Assigning work elements such as mesh cells or particles to processes in balanced chunks.
**Usage:** "Repartition the mesh after refinement so no rank owns twice the cells of another."
**Related:** domain decomposition, load balancing, graph partitioning, METIS

### halo exchange (ghost-cell exchange)
**Meaning:** Sharing boundary-layer values with neighbouring subdomains so each process can compute stencil updates at its edges.
**Usage:** "The halo exchange costs more than the update once subdomains get small."
**Related:** domain decomposition, ghost cell, point-to-point communication, stencil

### ghost cell / ghost zone
**Meaning:** A layer of copied boundary data around a subdomain representing values owned by a neighbour.
**Usage:** "Fill two ghost cells because the stencil reaches second neighbours."
**Related:** halo exchange, stencil, padding, domain decomposition

### stencil computation (stencil)
**Meaning:** A local update rule that combines a grid point with nearby neighbours following a fixed pattern.
**Usage:** "The five-point stencil is simple but memory-bound on this mesh."
**Related:** finite differences, finite volume, halo exchange, cache blocking

### OpenMP
**Meaning:** A shared-memory parallelism standard using compiler directives and runtime functions to fork threads.
**Usage:** "Add OpenMP pragmas around the assembly loop and let the compiler fork the threads."
**Related:** thread, pragma, shared memory, hybrid parallelism

### `#pragma omp parallel`
**Meaning:** An OpenMP directive that starts a parallel region executed concurrently by a team of threads.
**Usage:** "Wrap the whole time step in one parallel region to avoid repeated fork overhead."
**Related:** OpenMP, thread team, parallel for, barrier

### `#pragma omp for`
**Meaning:** An OpenMP directive that distributes loop iterations among threads in the enclosing parallel team.
**Usage:** "Use a collapse clause on the double loop so threads share rows evenly."
**Related:** OpenMP, worksharing, scheduling clause, loop collapse

### `#pragma omp simd`
**Meaning:** A directive instructing the compiler to vectorise a loop using SIMD instructions.
**Usage:** "Add pragma omp simd to the inner kernel so it packs eight doubles per vector."
**Related:** vectorisation, SIMD, OpenMP, auto-vectorisation

### reduction clause (OpenMP reduction)
**Meaning:** An OpenMP clause that combines each thread's private accumulator into a shared result at the end of a region.
**Usage:** "Use a reduction(+:sum) clause instead of a critical section for the energy total."
**Related:** OpenMP, critical section, atomic, race condition

### critical section
**Meaning:** An OpenMP construct allowing only one thread at a time to execute a block of code.
**Usage:** "Guard the linked-list insert with a critical section, but keep it off the hot path."
**Related:** OpenMP, race condition, mutex, atomic

### atomic update (OpenMP atomic)
**Meaning:** An OpenMP directive guaranteeing an update such as increment or capture happens without race corruption.
**Usage:** "Make the particle counter an atomic update so threads don't lose increments."
**Related:** OpenMP, race condition, critical section, data race

### thread scheduling (OpenMP schedule clause)
**Meaning:** The policy by which OpenMP distributes loop iterations, such as static, dynamic, or guided scheduling.
**Usage:** "Static scheduling is fastest here because every iteration costs the same."
**Related:** OpenMP, worksharing, load balancing, dynamic scheduling

### shared / private variables (OpenMP data sharing)
**Meaning:** Clauses in OpenMP declaring variables shared among threads or private to each thread.
**Usage:** "Declare the loop index private; leaving it shared caused the race."
**Related:** OpenMP, firstprivate, lastprivate, data race

### NUMA awareness / NUMA topology
**Meaning:** Accounting for non-uniform memory access, where threads run fastest on memory local to their socket.
**Usage:** "Pin threads to cores and first-touch the arrays so NUMA placement stays local."
**Related:** first-touch policy, thread pinning, memory bandwidth, OpenMP

### thread pinning (affinity binding)
**Meaning:** Binding each thread or process to a specific core to improve cache locality and reduce migration.
**Usage:** "Pin one MPI rank per NUMA domain so it never migrates across sockets."
**Related:** NUMA awareness, affinity, oversubscription, hybrid parallelism

### oversubscription
**Meaning:** Running more compute threads or processes than available cores, causing contention and context switching.
**Usage:** "We were oversubscribed two-to-one, so halving the thread count sped it up."
**Related:** thread pinning, hybrid parallelism, process count, contention

### hybrid parallelism (MPI + OpenMP)
**Meaning:** Combining MPI across nodes with multithreading inside each node.
**Usage:** "Hybrid parallelism with two ranks per node and sixteen threads each beat pure MPI."
**Related:** MPI, OpenMP, NUMA awareness, domain decomposition

### strong scaling
**Meaning:** How runtime improves when the problem size is fixed and more processors are added.
**Usage:** "Strong scaling flattened after 512 ranks because communication dominated."
**Related:** weak scaling, parallel efficiency, speedup, Amdahl's law

### weak scaling
**Meaning:** How runtime changes when problem size and processor count grow proportionally.
**Usage:** "Weak scaling held to 95% efficiency, so the larger mesh costs no extra time per step."
**Related:** strong scaling, parallel efficiency, speedup, scalability

### parallel efficiency
**Meaning:** The ratio of achieved speedup to ideal speedup for a given processor count.
**Usage:** "Parallel efficiency dropped below 60% past 1024 ranks."
**Related:** strong scaling, weak scaling, speedup, Amdahl's law

### speedup
**Meaning:** The factor by which parallel execution is faster than the best serial execution.
**Usage:** "A speedup of 180 on 256 cores means efficiency is only about 70%."
**Related:** parallel efficiency, strong scaling, Amdahl's law, Gustafson's law

### Amdahl's law
**Meaning:** The limit on speedup from the serial fraction of a program, however many processors are added.
**Usage:** "Amdahl's law caps us near 20x unless the serial setup phase is parallelised."
**Related:** speedup, strong scaling, Gustafson's law, serial fraction

### Gustafson's law (scaled speedup)
**Meaning:** The observation that larger problems allow parallel speedup to keep growing despite a serial fraction.
**Usage:** "By Gustafson's law, weak scaling stays healthy even with a fixed serial fraction."
**Related:** Amdahl's law, weak scaling, speedup, scalability

### scalability
**Meaning:** How effectively a code maintains performance as problem size and machine size grow together.
**Usage:** "Scalability testing showed the preconditioner, not the stencil, broke first."
**Related:** strong scaling, weak scaling, parallel efficiency, communication overhead

### communication overhead
**Meaning:** Time spent in message passing, synchronisation, and waiting rather than useful computation.
**Usage:** "Communication overhead ate a third of the runtime at full machine size."
**Related:** collective operation, halo exchange, latency, load imbalance

### load imbalance
**Meaning:** Uneven work distribution causing some processes or threads to wait for others at synchronisation points.
**Usage:** "Load imbalance from adaptive refinement left half the ranks idle at the barrier."
**Related:** partitioning, dynamic load balancing, barrier, work stealing

### dynamic load balancing
**Meaning:** Reassigning work during a run to correct imbalance caused by evolving meshes or particle distributions.
**Usage:** "Turn on dynamic load balancing after each remesh to even out the cell counts."
**Related:** load imbalance, partitioning, particle methods, work stealing

### race condition (data race)
**Meaning:** A bug where concurrent unsynchronised accesses to shared data make results depend on timing.
**Usage:** "A race condition on the energy accumulator made the answer change between runs."
**Related:** critical section, atomic update, ThreadSanitizer, synchronisation

### deadlock
**Meaning:** A state where processes or threads each wait for a resource or message that will never arrive.
**Usage:** "Mixed blocking sends and receives deadlocked the halo exchange at 64 ranks."
**Related:** blocking communication, barrier, collective operation, matching sends

### synchronisation (synchronization)
**Meaning:** Coordinating concurrent threads or processes so ordering assumptions hold at specified points.
**Usage:** "Synchronisation at every step costs more than the physics on this small mesh."
**Related:** barrier, critical section, race condition, collective operation

### GPU offloading
**Meaning:** Moving compute kernels from the CPU to a GPU accelerator while data transfers over the bus.
**Usage:** "Offloading the stencil to the GPU tripled throughput once transfers were overlapped."
**Related:** CUDA, OpenACC, host-device transfer, kernel launch

### CUDA
**Meaning:** A platform and language for programming GPU-accelerated kernels from C++ and related languages.
**Usage:** "Rewrite the kernel in CUDA and move the main loop into device memory."
**Related:** GPU offloading, kernel, thread block, unified memory

### kernel launch (GPU kernel)
**Meaning:** Starting a GPU function that executes in parallel across many threads on the device.
**Usage:** "Launch one kernel per grid block so occupancy stays high."
**Related:** CUDA, thread block, grid, GPU offloading

### OpenACC
**Meaning:** A directive-based standard for GPU offloading, where pragmas describe loops to run on accelerators.
**Usage:** "Annotate the hot loops with OpenACC directives before attempting a CUDA rewrite."
**Related:** GPU offloading, OpenMP target, pragma, host-device transfer

### OpenMP target offload
**Meaning:** OpenMP directives (`target teams distribute`) that offload regions to GPU accelerators.
**Usage:** "Use OpenMP target maps so the same source runs on CPU or GPU."
**Related:** OpenMP, OpenACC, GPU offloading, data mapping

### host-device transfer
**Meaning:** Copying data between CPU memory and GPU device memory, often a major performance cost.
**Usage:** "Half the runtime was host-device transfer until we kept the fields resident on the GPU."
**Related:** GPU offloading, unified memory, pinned memory, data movement

### unified memory (managed memory)
**Meaning:** GPU memory programming where a single address space is automatically migrated between host and device.
**Usage:** "Unified memory simplified the port, though explicit transfers were still faster."
**Related:** host-device transfer, CUDA, page migration, GPU offloading

### thread block / warp (GPU, warp)
**Meaning:** Groups of GPU threads scheduled together; a warp executes in lockstep on NVIDIA-style hardware.
**Usage:** "Keep each thread block to 256 threads for good occupancy and register use."
**Related:** CUDA, kernel launch, occupancy, SIMD

### occupancy (GPU occupancy)
**Meaning:** The ratio of active warps to the maximum a GPU multiprocessor can hold, limiting latency hiding.
**Usage:** "Occupancy fell to 30% because each thread used too many registers."
**Related:** thread block, warp, register pressure, kernel launch

### vectorisation (vectorization)
**Meaning:** Rewriting loops so the CPU processes multiple values per instruction using SIMD registers.
**Usage:** "Vectorisation-friendly layout, contiguous inner loops, doubled the kernel speed."
**Related:** SIMD, `#pragma omp simd`, auto-vectorisation, memory bandwidth

### SIMD (single instruction, multiple data)
**Meaning:** Hardware parallelism where one instruction operates on a vector of several values simultaneously.
**Usage:** "The compiler emitted AVX-512 SIMD for the inner loop, eight doubles at a time."
**Related:** vectorisation, kernel, FLOPS, cache blocking

### shared memory (multithreading)
**Meaning:** Memory accessible by all threads of a process or node, enabling cheap sharing without messages.
**Usage:** "Threads share the mesh through shared memory, so only boundary threads need MPI."
**Related:** OpenMP, NUMA awareness, distributed memory, thread

### distributed memory
**Meaning:** A model where each process has private memory and data moves only by explicit communication.
**Usage:** "Distributed memory forces us to be explicit about every halo exchange."
**Related:** shared memory, MPI, message passing, domain decomposition

### message passing
**Meaning:** Parallel communication by sending data buffers between processes with disjoint memory.
**Usage:** "Message passing latency sets the floor on how small a subdomain can be."
**Related:** MPI, point-to-point communication, latency, bandwidth

### latency (network latency)
**Meaning:** The delay before a message transaction begins moving data, dominating for small messages.
**Usage:** "Latency, not bandwidth, killed the small-message reductions at scale."
**Related:** message passing, interconnect, communication overhead, bandwidth

### process grid (Cartesian topology)
**Meaning:** Arranging MPI ranks into a multidimensional grid matching the geometry of the domain decomposition.
**Usage:** "Lay the process grid out as 8 by 8 ranks to match the two-dimensional mesh."
**Related:** MPI, domain decomposition, communicator, topology-aware mapping

### derived datatype (MPI datatype)
**Meaning:** An MPI type describing non-contiguous memory layouts so buffers need not be packed manually.
**Usage:** "Build a derived datatype for the column slice instead of packing it by hand."
**Related:** MPI, halo exchange, packing, strided access

### one-sided communication (MPI RMA)
**Meaning:** Remote memory access where a rank reads or writes another rank's memory without the target's explicit call.
**Usage:** "One-sided communication let ranks fetch halo data without matching receives."
**Related:** MPI, RDMA, passive target, fence

### asynchronous progress
**Meaning:** MPI making communication progress in the background while the application computes.
**Usage:** "Without asynchronous progress the non-blocking sends stalled until the wait."
**Related:** non-blocking communication, overlap, MPI_THREAD_MULTIPLE

### overlap (communication-computation overlap)
**Meaning:** Performing communication concurrently with computation so latency is hidden.
**Usage:** "Split interior and boundary updates to overlap communication with computation."
**Related:** non-blocking communication, halo exchange, latency hiding

### thread safety (MPI_THREAD_MULTIPLE)
**Meaning:** Whether library calls may be invoked concurrently from multiple threads without corruption.
**Usage:** "MPI_THREAD_MULTIPLE lets each OpenMP thread post its own sends."
**Related:** OpenMP, race condition, hybrid parallelism, asynchronous progress

### domain decomposition vs functional decomposition
**Meaning:** Splitting by data region versus splitting by distinct tasks or physics components.
**Usage:** "Electromagnetics and hydrodynamics use functional decomposition, coupled per step."
**Related:** domain decomposition, multiphysics coupling, partitioning, MPMD

### task parallelism
**Meaning:** Parallelism from executing independent tasks concurrently rather than splitting one loop.
**Usage:** "Task parallelism overlaps the chemistry solve with the transport update."
**Related:** functional decomposition, OpenMP tasks, DAG scheduling, data parallelism

### data parallelism
**Meaning:** Parallelism from applying the same operation to many data elements simultaneously.
**Usage:** "The stencil kernel is pure data parallelism over grid points."
**Related:** task parallelism, SIMD, SPMD, GPU offloading

### false sharing
**Meaning:** Slowdown when threads repeatedly modify different variables that share one cache line.
**Usage:** "False sharing on the counters halved the throughput until we padded them."
**Related:** cache line, cache blocking, OpenMP, race condition

### NUMA first-touch
**Meaning:** Allocating memory pages on the node of the thread that first touches them.
**Usage:** "Initialise the arrays in parallel so the first-touch policy places pages locally."
**Related:** NUMA awareness, thread pinning, shared memory, memory bandwidth
