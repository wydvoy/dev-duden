# HPC and Parallel Computing

### MPI (Message Passing Interface)
**Meaning:** A standard for distributed-memory parallelism in which processes communicate by explicitly sending and receiving messages.
**Usage:** "We rewrote the solver in MPI so it can span a thousand ranks."
**Related:** rank, collective operation, communicator, domain decomposition
**Plain:** A standard way for many separate programs, each with its own memory, to work on one job together by explicitly sending and receiving messages.
**Simple:** A thousand computers each solve a piece of a weather map and mail their edge numbers to each other to finish it.

### rank (MPI process rank, global rank)
**Meaning:** The integer identifier of a process within an MPI communicator, usually from 0 to size minus one.
**Usage:** "Rank zero writes the checkpoint while the other ranks keep computing."
**Related:** MPI, communicator, SPMD, process grid
**Plain:** The whole number that identifies each process within an MPI group, usually counting from 0 up to the group size minus one.
**Simple:** Ten workers wear numbered shirts, 0 to 9; worker 0 collects the results while the others keep working.

### communicator
**Meaning:** An MPI context that defines a group of processes that can communicate with each other.
**Usage:** "Create a separate communicator for the I/O ranks so the collectives don't block the compute ranks."
**Related:** MPI, rank, sub-communicator, collective operation
**Plain:** In MPI, a defined group of processes that are allowed to talk to each other, so messages stay within that group.
**Simple:** A big team splits into chat groups; the writers' group messages among itself without interrupting the calculators.

### collective operation (collective)
**Meaning:** An MPI communication involving all processes in a communicator, such as broadcast, reduce, or allreduce.
**Usage:** "Replace the hand-rolled reduction with one allreduce collective."
**Related:** MPI, broadcast, allreduce, barrier
**Plain:** An MPI communication step that every process in a group takes part in together, such as sending data to all or combining everyone's values.
**Simple:** Everyone in a classroom passes their score up at once, and the teacher announces the total to the whole class.

### point-to-point communication (p2p)
**Meaning:** MPI messaging between one sending rank and one receiving rank, as opposed to a collective involving the whole group.
**Usage:** "Use point-to-point sends for the halo exchange with each neighbour."
**Related:** MPI, send/recv, halo exchange, blocking communication
**Plain:** An MPI message sent from exactly one process to exactly one other, rather than involving the whole group.
**Simple:** One worker passes a note directly to the worker sitting next to them, nobody else involved.

### blocking communication
**Meaning:** An MPI send or receive that does not return until buffering or matching makes completion safe.
**Usage:** "The blocking receive hid a deadlock that only appeared at full scale."
**Related:** non-blocking communication, MPI_Send, MPI_Recv, deadlock
**Plain:** An MPI send or receive that does not let the program continue until it is safe to do so, for example until the data is copied or a matching message arrives.
**Simple:** You stand at the mailbox and refuse to leave until the letter you're waiting for shows up.

### non-blocking communication
**Meaning:** An MPI operation that initiates communication and returns immediately, with completion checked later.
**Usage:** "Post the non-blocking halo exchange early so we can pack the interior meanwhile."
**Related:** blocking communication, Isend, request, overlap
**Plain:** An MPI send or receive that starts the transfer and returns right away, so the program can do other work and check later whether it finished.
**Simple:** You drop a letter in the mailbox and go cook dinner, checking later whether the reply came.

### broadcast (Bcast)
**Meaning:** A collective in which one root rank sends the same data to every rank in the communicator.
**Usage:** "Broadcast the material properties once at startup instead of reading the file on every rank."
**Related:** collective operation, reduction, scatter, gather
**Plain:** An MPI group operation where one chosen process (the root) sends the same data to every process in the group.
**Simple:** A coach reads out the game plan once, and every player on the team hears the same instructions.

### reduction (Reduce, Allreduce)
**Meaning:** A collective that combines values from many ranks with an operation such as sum, minimum, or maximum.
**Usage:** "One allreduce gives every rank the global residual norm."
**Related:** collective operation, broadcast, dot product, convergence
**Plain:** An MPI group operation that combines a value from every process using an operation such as sum, minimum or maximum. With Allreduce, every process gets the combined result.
**Simple:** Each cashier counts their drawer; the totals are added up and everyone learns the store's total.

### scatter / gather (Scatter, Gather, Allgather, Alltoall)
**Meaning:** Collectives that distribute partitioned data to ranks or collect partitioned results back to one or all ranks.
**Usage:** "Scatter the initial mesh blocks, then gather the residuals for the convergence check."
**Related:** collective operation, broadcast, domain decomposition, partitioning
**Plain:** MPI group operations that split data into pieces and hand one to each process (scatter), or collect each process's piece back to one or to all (gather).
**Simple:** A teacher hands each student one page of a test, then collects every finished page back into one stack.

### barrier (MPI_Barrier)
**Meaning:** A collective that blocks every rank until all ranks in the communicator arrive.
**Usage:** "Put a barrier before timing so no rank starts the benchmark early."
**Related:** collective operation, synchronization, synchronisation, load imbalance
**Plain:** An MPI group operation that makes every process wait until all processes in the group reach that same point.
**Simple:** Hikers stop at the bridge and nobody crosses until the whole group has arrived.

### SPMD (single program, multiple data)
**Meaning:** A parallel style where all processes run the same program but operate on different data partitions.
**Usage:** "The code follows SPMD: every rank runs the same loop over its own subdomain."
**Related:** MPI, rank, domain decomposition, MPMD
**Plain:** A parallel style in which every process runs the same program, but each works on its own slice of the data.
**Simple:** Ten friends use the same recipe card, but each bakes cookies from their own bowl of dough.

### MPMD (multiple program, multiple data)
**Meaning:** A parallel style where different processes run different programs or roles, such as compute ranks and I/O ranks.
**Usage:** "Use MPMD so dedicated writer ranks handle output while compute ranks keep stepping."
**Related:** SPMD, communicator, asynchronous I/O, coupling
**Plain:** A parallel style in which different processes run different programs or play different roles, such as some computing while others save results.
**Simple:** In a kitchen, some cooks chop and fry while one person only plates and serves the finished dishes.

### domain decomposition
**Meaning:** Splitting a spatial domain or problem into subdomains, each owned by one process or thread.
**Usage:** "Domain decomposition by slabs keeps each rank's halo exchange to two neighbours."
**Related:** partitioning, halo exchange, submeshing, load balancing
**Plain:** A large problem or area is split into smaller regions, and each process or thread takes charge of one region.
**Simple:** A big jigsaw puzzle is split into four corners, and each friend assembles one corner.

### partitioning (mesh partitioning, load partitioning)
**Meaning:** Assigning work elements such as mesh cells or particles to processes in balanced chunks.
**Usage:** "Repartition the mesh after refinement so no rank owns twice the cells of another."
**Related:** domain decomposition, load balancing, graph partitioning, METIS
**Plain:** Pieces of work, such as grid cells or particles, are divided among processes in chunks of roughly equal effort.
**Simple:** Party chores are divided so each person gets about the same amount of work, not one person doing all the dishes.

### halo exchange (ghost-cell exchange)
**Meaning:** Sharing boundary-layer values with neighbouring subdomains so each process can compute stencil updates at its edges.
**Usage:** "The halo exchange costs more than the update once subdomains get small."
**Related:** domain decomposition, ghost cell, point-to-point communication, stencil
**Plain:** Each process sends the values along the edges of its region to its neighbors, so each can update the cells at its border, which depend on values just outside it.
**Simple:** Neighbors painting adjoining walls tell each other the color at the shared corner so the edges blend.

### ghost cell / ghost zone
**Meaning:** A layer of copied boundary data around a subdomain representing values owned by a neighbour.
**Usage:** "Fill two ghost cells because the stencil reaches second neighbours."
**Related:** halo exchange, stencil, padding, domain decomposition
**Plain:** An extra border layer around a process's region that holds copies of values owned by a neighboring process.
**Simple:** Each friend's puzzle corner includes a thin strip copied from the next corner so the edges line up.

### stencil computation (stencil)
**Meaning:** A local update rule that combines a grid point with nearby neighbours following a fixed pattern.
**Usage:** "The five-point stencil is simple but memory-bound on this mesh."
**Related:** finite differences, finite volume, halo exchange, cache blocking
**Plain:** Each point on a grid is updated by combining its own value with nearby neighbors in a fixed pattern, repeated across the grid.
**Simple:** Each square of a heat map becomes the average of itself and its four neighbors, smoothing hot spots.

### OpenMP
**Meaning:** A shared-memory parallelism standard using compiler directives and runtime functions to fork threads.
**Usage:** "Add OpenMP pragmas around the assembly loop and let the compiler fork the threads."
**Related:** thread, pragma, shared memory, hybrid parallelism
**Plain:** A standard for running parts of a program on several threads that share the same memory. Programmers add special hints in the code, and the compiler and runtime split the work across threads.
**Simple:** You add one hint above a loop, and suddenly four cores each work through part of it at once.

### `#pragma omp parallel`
**Meaning:** An OpenMP directive that starts a parallel region executed concurrently by a team of threads.
**Usage:** "Wrap the whole time step in one parallel region to avoid repeated fork overhead."
**Related:** OpenMP, thread team, parallel for, barrier
**Plain:** An OpenMP instruction that marks a block of code to be run at the same time by a team of threads.
**Simple:** A coach shouts 'Everyone, go!' and the whole team runs the same drill side by side.

### `#pragma omp for`
**Meaning:** An OpenMP directive that distributes loop iterations among threads in the enclosing parallel team.
**Usage:** "Use a collapse clause on the double loop so threads share rows evenly."
**Related:** OpenMP, worksharing, scheduling clause, loop collapse
**Plain:** An OpenMP instruction that splits the repetitions of a loop among the threads already running in a parallel team.
**Simple:** A stack of 100 envelopes is split so each of four helpers stuffs 25.

### `#pragma omp simd`
**Meaning:** A directive instructing the compiler to vectorise a loop using SIMD instructions.
**Usage:** "Add pragma omp simd to the inner kernel so it packs eight doubles per vector."
**Related:** vectorisation, SIMD, OpenMP, auto-vectorisation
**Plain:** An instruction telling the compiler to turn a loop into vector operations, where one processor instruction handles several data values at once (SIMD).
**Simple:** Instead of stamping letters one by one, you use a stamp that marks eight letters in one press.

### reduction clause (OpenMP reduction)
**Meaning:** An OpenMP clause that combines each thread's private accumulator into a shared result at the end of a region.
**Usage:** "Use a reduction(+:sum) clause instead of a critical section for the energy total."
**Related:** OpenMP, critical section, atomic, race condition
**Plain:** An OpenMP instruction that gives each thread its own private running total, then combines all of them into one shared result when the parallel section ends.
**Simple:** Four friends each count coins in their own jar, then add their four counts together at the end.

### critical section
**Meaning:** An OpenMP construct allowing only one thread at a time to execute a block of code.
**Usage:** "Guard the linked-list insert with a critical section, but keep it off the hot path."
**Related:** OpenMP, race condition, mutex, atomic
**Plain:** An OpenMP block of code that only one thread is allowed to run at a time; others wait their turn.
**Simple:** Only one person at a time may write on the shared whiteboard; everyone else waits until the marker is free.

### atomic update (OpenMP atomic)
**Meaning:** An OpenMP directive guaranteeing an update such as increment or capture happens without race corruption.
**Usage:** "Make the particle counter an atomic update so threads don't lose increments."
**Related:** OpenMP, race condition, critical section, data race
**Plain:** An OpenMP instruction ensuring a simple update, such as adding one to a counter, completes as one step so threads running at once can't mix up the value.
**Simple:** Two people tap a shared tally counter at the same instant, and both taps still count.

### thread scheduling (OpenMP schedule clause)
**Meaning:** The policy by which OpenMP distributes loop iterations, such as static, dynamic, or guided scheduling.
**Usage:** "Static scheduling is fastest here because every iteration costs the same."
**Related:** OpenMP, worksharing, load balancing, dynamic scheduling
**Plain:** The rule OpenMP uses to hand loop repetitions to threads: fixed equal shares up front (static), handed out as threads become free (dynamic), or in shrinking chunks (guided).
**Simple:** Pizza slices: everyone gets two up front, or each person grabs the next slice whenever they finish one.

### shared / private variables (OpenMP data sharing)
**Meaning:** Clauses in OpenMP declaring variables shared among threads or private to each thread.
**Usage:** "Declare the loop index private; leaving it shared caused the race."
**Related:** OpenMP, firstprivate, lastprivate, data race
**Plain:** OpenMP settings that declare whether a value is one copy shared by all threads or a separate copy for each thread.
**Simple:** Roommates share one fridge, but each has a private notebook nobody else writes in.

### NUMA awareness / NUMA topology
**Meaning:** Accounting for non-uniform memory access, where threads run fastest on memory local to their socket.
**Usage:** "Pin threads to cores and first-touch the arrays so NUMA placement stays local."
**Related:** first-touch policy, thread pinning, memory bandwidth, OpenMP
**Plain:** Taking into account that, on machines with several processor chips, each chip reaches its own nearby memory faster than memory attached to another chip (non-uniform memory access).
**Simple:** A cook works faster using the spice rack beside their own stove than walking across the kitchen to another rack.

### thread pinning (affinity binding)
**Meaning:** Binding each thread or process to a specific core to improve cache locality and reduce migration.
**Usage:** "Pin one MPI rank per NUMA domain so it never migrates across sockets."
**Related:** NUMA awareness, affinity, oversubscription, hybrid parallelism
**Plain:** Each thread or process is fixed to one specific processor core, so it isn't moved around and can keep reusing data already cached nearby.
**Simple:** Each office worker keeps the same desk all day instead of switching, so their papers are always within reach.

### oversubscription
**Meaning:** Running more compute threads or processes than available cores, causing contention and context switching.
**Usage:** "We were oversubscribed two-to-one, so halving the thread count sped it up."
**Related:** thread pinning, hybrid parallelism, process count, contention
**Plain:** Running more busy threads or processes than there are processor cores, so they fight for time and the computer keeps switching between them.
**Simple:** Eight cooks share four stoves, constantly swapping pans, so dinner takes longer than with four cooks.

### hybrid parallelism (MPI + OpenMP)
**Meaning:** Combining MPI across nodes with multithreading inside each node.
**Usage:** "Hybrid parallelism with two ranks per node and sixteen threads each beat pure MPI."
**Related:** MPI, OpenMP, NUMA awareness, domain decomposition
**Plain:** A big program splits work across many separate computers that pass messages, and inside each computer several threads (parallel workers sharing that computer's memory) split the work again.
**Simple:** A company sends teams to different cities. They phone each other, while inside each office, coworkers share one whiteboard.

### strong scaling
**Meaning:** How runtime improves when the problem size is fixed and more processors are added.
**Usage:** "Strong scaling flattened after 512 ranks because communication dominated."
**Related:** weak scaling, parallel efficiency, speedup, Amdahl's law
**Plain:** Strong scaling measures how much faster a fixed-size job finishes as more processors are added. The job never grows; only the number of workers does.
**Simple:** One puzzle with a thousand pieces. Two friends finish faster than one, but ten friends start bumping elbows.

### weak scaling
**Meaning:** How runtime changes when problem size and processor count grow proportionally.
**Usage:** "Weak scaling held to 95% efficiency, so the larger mesh costs no extra time per step."
**Related:** strong scaling, parallel efficiency, speedup, scalability
**Plain:** Weak scaling measures run time when the job and the number of processors grow together, so each processor keeps the same share. Ideally the time stays flat.
**Simple:** Each friend always gets one hundred puzzle pieces. Double the friends and double the puzzle; finishing time should stay about the same.

### parallel efficiency
**Meaning:** The ratio of achieved speedup to ideal speedup for a given processor count.
**Usage:** "Parallel efficiency dropped below 60% past 1024 ranks."
**Related:** strong scaling, weak scaling, speedup, Amdahl's law
**Plain:** Parallel efficiency compares the actual speedup from adding processors with the perfect speedup you would get if every processor helped fully. Lower values mean processors are wasting time.
**Simple:** Four painters should paint a fence four times faster. They only manage three times faster because they keep waiting for the single ladder.

### speedup
**Meaning:** The factor by which parallel execution is faster than the best serial execution.
**Usage:** "A speedup of 180 on 256 cores means efficiency is only about 70%."
**Related:** parallel efficiency, strong scaling, Amdahl's law, Gustafson's law
**Plain:** Speedup is how many times faster a job runs in parallel compared with the best version running on a single processor.
**Simple:** Washing dishes alone takes an hour. With a friend drying, it takes half an hour, so you finished twice as fast.

### Amdahl's law
**Meaning:** The limit on speedup from the serial fraction of a program, however many processors are added.
**Usage:** "Amdahl's law caps us near 20x unless the serial setup phase is parallelised."
**Related:** speedup, strong scaling, Gustafson's law, serial fraction
**Plain:** Amdahl's law says the part of a program that must run one step at a time limits the total speedup, no matter how many processors you add.
**Simple:** Ten cooks chop vegetables in seconds, but the soup still simmers for an hour. More cooks can't shorten the simmering.

### Gustafson's law (scaled speedup)
**Meaning:** The observation that larger problems allow parallel speedup to keep growing despite a serial fraction.
**Usage:** "By Gustafson's law, weak scaling stays healthy even with a fixed serial fraction."
**Related:** Amdahl's law, weak scaling, speedup, scalability
**Plain:** Gustafson's law says that when a bigger problem comes with more processors, the parallel part grows, so speedup keeps rising even though some work must still run one step at a time.
**Simple:** Setting the table is one person's fixed chore. For a huge feast with many cooks, that chore is tiny, so extra cooks still speed up dinner.

### scalability
**Meaning:** How effectively a code maintains performance as problem size and machine size grow together.
**Usage:** "Scalability testing showed the preconditioner, not the stencil, broke first."
**Related:** strong scaling, weak scaling, parallel efficiency, communication overhead
**Plain:** Scalability is how well a program keeps its performance when both the problem and the computer grow bigger together.
**Simple:** A lemonade stand doubles its lemons and its helpers. If lemonade still flows just as smoothly, the setup handles growth well.

### communication overhead
**Meaning:** Time spent in message passing, synchronisation, and waiting rather than useful computation.
**Usage:** "Communication overhead ate a third of the runtime at full machine size."
**Related:** collective operation, halo exchange, latency, load imbalance
**Plain:** Communication overhead is the time parallel workers spend sending data, coordinating and waiting for each other instead of doing useful calculations.
**Simple:** A group project where everyone spends more time in chat messages agreeing on things than actually writing the report.

### load imbalance
**Meaning:** Uneven work distribution causing some processes or threads to wait for others at synchronisation points.
**Usage:** "Load imbalance from adaptive refinement left half the ranks idle at the barrier."
**Related:** partitioning, dynamic load balancing, barrier, work stealing
**Plain:** Load imbalance happens when work is split unevenly, so workers who finish early sit idle at a meeting point until the slowest one catches up.
**Simple:** Three friends split chores. One gets the whole messy garage, so the other two wait on the couch before going out.

### dynamic load balancing
**Meaning:** Reassigning work during a run to correct imbalance caused by evolving meshes or particle distributions.
**Usage:** "Turn on dynamic load balancing after each remesh to even out the cell counts."
**Related:** load imbalance, partitioning, particle methods, work stealing
**Plain:** Dynamic load balancing moves work between processors while a program runs, fixing unevenness that appears as the problem changes shape over time.
**Simple:** At a checkout, one line suddenly grows long. A manager waves shoppers to the empty lanes so every cashier stays busy.

### race condition (data race)
**Meaning:** A bug where concurrent unsynchronised accesses to shared data make results depend on timing.
**Usage:** "A race condition on the energy accumulator made the answer change between runs."
**Related:** critical section, atomic update, ThreadSanitizer, synchronisation
**Plain:** A race condition is a bug where several workers read and change the same data at once without coordinating, so the result depends on who happens to go first.
**Simple:** Two roommates update the shared grocery list at the same moment. Whoever saves last wins, and the other's milk disappears.

### deadlock
**Meaning:** A state where processes or threads each wait for a resource or message that will never arrive.
**Usage:** "Mixed blocking sends and receives deadlocked the halo exchange at 64 ranks."
**Related:** blocking communication, barrier, collective operation, matching sends
**Plain:** A deadlock is when two or more processes each wait for something that another will hand over only after its own wait ends, so nobody can continue.
**Simple:** Two cars meet on a one-lane bridge. Each driver waits for the other to back up, and neither ever moves.

### synchronisation (synchronization)
**Meaning:** Coordinating concurrent threads or processes so ordering assumptions hold at specified points.
**Usage:** "Synchronisation at every step costs more than the physics on this small mesh."
**Related:** barrier, critical section, race condition, collective operation
**Plain:** Synchronisation is coordinating parallel workers so they reach certain checkpoints in an agreed order, making sure one step finishes before another depends on it.
**Simple:** Relay runners: the next runner can't start until the baton lands in their hand.

### GPU offloading
**Meaning:** Moving compute kernels from the CPU to a GPU accelerator while data transfers over the bus.
**Usage:** "Offloading the stencil to the GPU tripled throughput once transfers were overlapped."
**Related:** CUDA, OpenACC, host-device transfer, kernel launch
**Plain:** GPU offloading moves heavy number-crunching from the main processor to a graphics card (a chip with thousands of small cores), copying the needed data across first.
**Simple:** A chef hands a mountain of potatoes to a kitchen crew with many peelers, then waits for the peeled pile to come back.

### CUDA
**Meaning:** A platform and language for programming GPU-accelerated kernels from C++ and related languages.
**Usage:** "Rewrite the kernel in CUDA and move the main loop into device memory."
**Related:** GPU offloading, kernel, thread block, unified memory
**Plain:** CUDA is a platform and programming language from NVIDIA for writing code that runs in parallel on graphics cards, usually from C++ and similar languages.
**Simple:** You write special instructions so a game's graphics card, instead of drawing pictures, crunches thousands of math problems at once.

### kernel launch (GPU kernel)
**Meaning:** Starting a GPU function that executes in parallel across many threads on the device.
**Usage:** "Launch one kernel per grid block so occupancy stays high."
**Related:** CUDA, thread block, grid, GPU offloading
**Plain:** A kernel launch starts a function on the graphics card, which then runs that same function at once across many threads (small parallel workers).
**Simple:** A coach blows one whistle and the whole stadium of players does the same push-up at once.

### OpenACC
**Meaning:** A directive-based standard for GPU offloading, where pragmas describe loops to run on accelerators.
**Usage:** "Annotate the hot loops with OpenACC directives before attempting a CUDA rewrite."
**Related:** GPU offloading, OpenMP target, pragma, host-device transfer
**Plain:** OpenACC is a standard where you add short hint lines above loops in your code, telling the compiler to run those loops on a graphics card.
**Simple:** You put sticky notes on recipe steps saying 'give this to the helpers,' and the kitchen hands those steps out automatically.

### OpenMP target offload
**Meaning:** OpenMP directives (`target teams distribute`) that offload regions to GPU accelerators.
**Usage:** "Use OpenMP target maps so the same source runs on CPU or GPU."
**Related:** OpenMP, OpenACC, GPU offloading, data mapping
**Plain:** OpenMP target offload adds hint lines to code written with OpenMP (a toolkit for sharing work across processor cores) that send marked sections to a graphics card, so one source can run on either chip.
**Simple:** One recipe card with a note: 'if helpers are around, let them chop.' Same card works whether you cook alone or with help.

### host-device transfer
**Meaning:** Copying data between CPU memory and GPU device memory, often a major performance cost.
**Usage:** "Half the runtime was host-device transfer until we kept the fields resident on the GPU."
**Related:** GPU offloading, unified memory, pinned memory, data movement
**Plain:** Host-device transfer is copying data between the main processor's memory and the graphics card's own memory, which often costs a lot of time.
**Simple:** A fast cook works in a separate kitchen across town. Driving ingredients back and forth takes longer than the cooking.

### unified memory (managed memory)
**Meaning:** GPU memory programming where a single address space is automatically migrated between host and device.
**Usage:** "Unified memory simplified the port, though explicit transfers were still faster."
**Related:** host-device transfer, CUDA, page migration, GPU offloading
**Plain:** Unified memory lets a program use one set of memory addresses for both the main processor and the graphics card, with data moved between them automatically when needed.
**Simple:** A shared online folder: you and a friend open the same file names, and the app quietly downloads whatever each person opens.

### thread block / warp (GPU, warp)
**Meaning:** Groups of GPU threads scheduled together; a warp executes in lockstep on NVIDIA-style hardware.
**Usage:** "Keep each thread block to 256 threads for good occupancy and register use."
**Related:** CUDA, kernel launch, occupancy, SIMD
**Plain:** Graphics card threads are grouped into blocks, and blocks into smaller groups called warps. Every thread in a warp runs the same instruction at the same moment.
**Simple:** A marching band split into rows. Everyone in one row steps with the same foot at exactly the same beat.

### occupancy (GPU occupancy)
**Meaning:** The ratio of active warps to the maximum a GPU multiprocessor can hold, limiting latency hiding.
**Usage:** "Occupancy fell to 30% because each thread used too many registers."
**Related:** thread block, warp, register pressure, kernel launch
**Plain:** Occupancy is how many thread groups are active on a graphics card section compared with the most it could hold. Too few active groups leaves waiting time uncovered.
**Simple:** A cook has twenty burners but uses only six. While those pots heat, the cook just waits; more pots going would fill the idle time.

### vectorisation (vectorization)
**Meaning:** Rewriting loops so the CPU processes multiple values per instruction using SIMD registers.
**Usage:** "Vectorisation-friendly layout, contiguous inner loops, doubled the kernel speed."
**Related:** SIMD, `#pragma omp simd`, auto-vectorisation, memory bandwidth
**Plain:** Vectorisation rewrites loops so the processor handles several numbers with a single instruction, instead of one number at a time.
**Simple:** Instead of stamping each envelope separately, you use a stamp with eight heads and mark a row of envelopes in one press.

### SIMD (single instruction, multiple data)
**Meaning:** Hardware parallelism where one instruction operates on a vector of several values simultaneously.
**Usage:** "The compiler emitted AVX-512 SIMD for the inner loop, eight doubles at a time."
**Related:** vectorisation, kernel, FLOPS, cache blocking
**Plain:** SIMD is a processor feature where one instruction does the same operation on several values at once, held side by side in a wide slot.
**Simple:** A cookie cutter with six shapes presses six cookies from the dough in one push.

### shared memory (multithreading)
**Meaning:** Memory accessible by all threads of a process or node, enabling cheap sharing without messages.
**Usage:** "Threads share the mesh through shared memory, so only boundary threads need MPI."
**Related:** OpenMP, NUMA awareness, distributed memory, thread
**Plain:** Shared memory is memory that all threads in a program or on one machine can read and write directly, so they share data without sending messages.
**Simple:** Roommates keep one fridge. Anyone can grab the milk without texting someone to bring it over.

### distributed memory
**Meaning:** A model where each process has private memory and data moves only by explicit communication.
**Usage:** "Distributed memory forces us to be explicit about every halo exchange."
**Related:** shared memory, MPI, message passing, domain decomposition
**Plain:** In distributed memory, each process has its own private memory, and data reaches another process only when it is explicitly sent.
**Simple:** Pen pals each keep their own notebook. To share a recipe, one must copy it out and mail it.

### message passing
**Meaning:** Parallel communication by sending data buffers between processes with disjoint memory.
**Usage:** "Message passing latency sets the floor on how small a subdomain can be."
**Related:** MPI, point-to-point communication, latency, bandwidth
**Plain:** Message passing is how parallel processes with separate memory communicate: one sends a chunk of data, and another receives it.
**Simple:** Kids in different rooms slide notes under the doors to tell each other their scores.

### latency (network latency)
**Meaning:** The delay before a message transaction begins moving data, dominating for small messages.
**Usage:** "Latency, not bandwidth, killed the small-message reductions at scale."
**Related:** message passing, interconnect, communication overhead, bandwidth
**Plain:** Network latency is the delay before a message starts moving its data. For small messages, this startup wait matters more than transfer speed.
**Simple:** Mailing a postcard takes days no matter how short the note is; the trip itself is the slow part.

### process grid (Cartesian topology)
**Meaning:** Arranging MPI ranks into a multidimensional grid matching the geometry of the domain decomposition.
**Usage:** "Lay the process grid out as 8 by 8 ranks to match the two-dimensional mesh."
**Related:** MPI, domain decomposition, communicator, topology-aware mapping
**Plain:** A process grid arranges parallel processes into rows and columns (or more dimensions) that match how the data was cut into pieces, so neighbours in the data are neighbours in the grid.
**Simple:** A city map cut into squares, with each square handed to the person sitting at that spot on a seating chart.

### derived datatype (MPI datatype)
**Meaning:** An MPI type describing non-contiguous memory layouts so buffers need not be packed manually.
**Usage:** "Build a derived datatype for the column slice instead of packing it by hand."
**Related:** MPI, halo exchange, packing, strided access
**Plain:** A derived datatype in MPI (a message-passing library) describes data scattered in memory, so it can be sent without first copying it into one tidy block.
**Simple:** Instead of rewriting every third line of a notebook onto a fresh page, you tell the mail carrier which lines to copy.

### one-sided communication (MPI RMA)
**Meaning:** Remote memory access where a rank reads or writes another rank's memory without the target's explicit call.
**Usage:** "One-sided communication let ranks fetch halo data without matching receives."
**Related:** MPI, RDMA, passive target, fence
**Plain:** One-sided communication lets one process read or write another process's memory directly, without the other process making a matching call.
**Simple:** You have a key to your neighbour's mailbox and drop off a parcel while they keep working inside.

### asynchronous progress
**Meaning:** MPI making communication progress in the background while the application computes.
**Usage:** "Without asynchronous progress the non-blocking sends stalled until the wait."
**Related:** non-blocking communication, overlap, MPI_THREAD_MULTIPLE
**Plain:** Asynchronous progress means the message-passing library keeps moving messages in the background while the program carries on calculating.
**Simple:** Your washing machine runs while you cook dinner, so clean clothes are ready when you finish eating.

### overlap (communication-computation overlap)
**Meaning:** Performing communication concurrently with computation so latency is hidden.
**Usage:** "Split interior and boundary updates to overlap communication with computation."
**Related:** non-blocking communication, halo exchange, latency hiding
**Plain:** Overlap means doing communication and calculation at the same time, so the wait for data is hidden behind useful work.
**Simple:** While the kettle boils, you slice bread and butter it. The waiting time disappears into the other task.

### thread safety (MPI_THREAD_MULTIPLE)
**Meaning:** Whether library calls may be invoked concurrently from multiple threads without corruption.
**Usage:** "MPI_THREAD_MULTIPLE lets each OpenMP thread post its own sends."
**Related:** OpenMP, race condition, hybrid parallelism, asynchronous progress
**Plain:** Thread safety says whether several threads can call a library's functions at the same moment without corrupting data. The MPI setting named here allows any thread to make such calls.
**Simple:** Several cashiers can ring up items on one shared register at once without the total getting scrambled.

### domain decomposition vs functional decomposition
**Meaning:** Splitting by data region versus splitting by distinct tasks or physics components.
**Usage:** "Electromagnetics and hydrodynamics use functional decomposition, coupled per step."
**Related:** domain decomposition, multiphysics coupling, partitioning, MPMD
**Plain:** Domain decomposition splits work by region of the data, giving each worker a piece. Functional decomposition splits by kind of task, giving each worker a different job.
**Simple:** Painting a house: either each painter does everything on one wall, or each takes one job, such as painting, fixing trim or cleaning brushes.

### task parallelism
**Meaning:** Parallelism from executing independent tasks concurrently rather than splitting one loop.
**Usage:** "Task parallelism overlaps the chemistry solve with the transport update."
**Related:** functional decomposition, OpenMP tasks, DAG scheduling, data parallelism
**Plain:** Task parallelism runs separate, independent jobs at the same time, rather than splitting one repeated step across workers.
**Simple:** One friend buys snacks, another sets up the speakers, a third blows up balloons, all at once before the party.

### data parallelism
**Meaning:** Parallelism from applying the same operation to many data elements simultaneously.
**Usage:** "The stencil kernel is pure data parallelism over grid points."
**Related:** task parallelism, SIMD, SPMD, GPU offloading
**Plain:** Data parallelism applies the same operation to many pieces of data at the same time.
**Simple:** A photo app brightens every pixel of a picture at once, each pixel getting the same adjustment.

### false sharing
**Meaning:** Slowdown when threads repeatedly modify different variables that share one cache line.
**Usage:** "False sharing on the counters halved the throughput until we padded them."
**Related:** cache line, cache blocking, OpenMP, race condition
**Plain:** False sharing is a slowdown when threads keep changing different variables that happen to sit in the same small block of memory the processor copies as one unit.
**Simple:** Two people write in separate columns of one notebook page, but must keep passing the whole notebook back and forth.

### NUMA first-touch
**Meaning:** Allocating memory pages on the node of the thread that first touches them.
**Usage:** "Initialise the arrays in parallel so the first-touch policy places pages locally."
**Related:** NUMA awareness, thread pinning, shared memory, memory bandwidth
**Plain:** NUMA first-touch is a rule where a memory page is placed near the processor whose thread first writes to it, which affects how fast later reads are.
**Simple:** Whoever first sets a box down in a shared house decides which room it stays in, close to them.

### embarrassingly parallel (perfectly parallel)
**Meaning:** A workload that splits into independent tasks needing little or no communication or coordination, such as parameter sweeps or Monte Carlo runs, so it scales almost linearly with more workers.
**Usage:** "The sweep is embarrassingly parallel; just submit it as a job array."
**Related:** parallel computing, job array, Monte Carlo method, MPI
**Plain:** A job that can be split into many pieces that don't depend on each other, so many computers can do them at the same time.
**Simple:** Grading a stack of exams: hand each teacher a pile and nobody needs to talk to anyone.

### Fortran
**Meaning:** A compiled language created in the 1950s for numerical computing and still heavily used in HPC, with native multidimensional arrays, column-major storage and modern standards adding modules, array syntax, coarrays and object-oriented features.
**Usage:** "The climate model core is Fortran; we call it from Python through f2py."
**Related:** HPC, column-major order, BLAS, MPI
**Plain:** One of the oldest programming languages, still widely used for heavy scientific number-crunching on supercomputers.
**Simple:** Like a classic workshop lathe: old design, but still the fastest tool for the job it was built for.

### hardware accelerator (GPU, FPGA or ASIC accelerator)
**Meaning:** A specialized co-processor such as a GPU, FPGA or ASIC to which a host CPU offloads compute-heavy kernels. Accelerators trade generality for far higher throughput or efficiency on parallel or fixed workloads.
**Usage:** "Offload the stencil kernel to the accelerator and keep only the I/O on the host."
**Related:** heterogeneous computing, GPU (graphics processing unit), offloading, FPGA (field-programmable gate array)
**Plain:** An extra chip added to a computer that does one kind of heavy work much faster than the main processor.
**Simple:** Like a kitchen hiring a pastry chef: the head cook hands over all the cakes and gets them back faster.

### Dask / Ray (parallel Python frameworks)
**Meaning:** Open-source Python frameworks that scale code across cores and clusters. Dask parallelizes NumPy- and pandas-style arrays and dataframes through lazy task graphs; Ray provides distributed tasks and actors, widely used for ML training and serving.
**Usage:** "The dataframe no longer fits in RAM, so let's switch the pipeline to Dask and run it on the cluster."
**Related:** NumPy (ndarray), task graph, work stealing, distributed computing
**Plain:** Tools that let Python programs split big data jobs across many processors or computers instead of running on one.
**Simple:** Like splitting a huge pile of envelopes among ten friends to stuff, then collecting the finished stacks.

### fork-join parallelism (fork/join model)
**Meaning:** A parallel pattern where a task forks into subtasks that run concurrently and then joins, waiting for all of them before continuing. It underlies OpenMP parallel regions, recursive divide-and-conquer and work-stealing pools.
**Usage:** "It's a classic fork-join: split the mesh into blocks, process them in parallel, then join before the reduction."
**Related:** work stealing, OpenMP, barrier synchronization, parallel reduction
**Plain:** A way of running work in parallel: split one job into pieces, do them at the same time, then wait until all are finished.
**Simple:** A teacher splits a quiz among four groups, waits for every group to finish, then adds up the scores.

### heterogeneous computing
**Meaning:** Using different kinds of processors, such as CPUs, GPUs, FPGAs and AI accelerators, within one system or application, assigning each part of the workload to the hardware that runs it best.
**Usage:** "In our heterogeneous setup the CPU handles the mesh logic and the GPUs do the dense linear algebra."
**Related:** hardware accelerator (GPU, FPGA or ASIC accelerator), SYCL / oneAPI, performance portability, heterogeneous cluster (mixed node types)
**Plain:** Using a mix of different chips in one computer or program, each doing the kind of work it is best at.
**Simple:** A moving crew where strong people carry furniture and careful people pack the dishes.

### HIP / ROCm
**Meaning:** ROCm is AMD's open-source GPU compute software stack; HIP is its C++ GPU programming interface, closely mirroring CUDA so code can be ported with tools like hipify and compiled for AMD or NVIDIA GPUs.
**Usage:** "We hipified the CUDA kernels so the same code builds on the AMD nodes with ROCm."
**Related:** CUDA, GPU (graphics processing unit), performance portability, SYCL / oneAPI
**Plain:** Software from the chip maker AMD that lets programmers run heavy calculations on AMD graphics chips, written in a style very close to NVIDIA's version.
**Simple:** Like a recipe written so it works in two brands of oven with only tiny changes.

### Julia (programming language)
**Meaning:** A high-level, dynamically typed language for scientific and numerical computing that JIT-compiles through LLVM, using multiple dispatch to reach near-C performance while keeping a concise, math-like syntax.
**Usage:** "The prototype was too slow in Python, so we rewrote the solver in Julia and got C-like speed."
**Related:** just-in-time compiler (JIT), multiple dispatch, Fortran, NumPy (ndarray)
**Plain:** A programming language made for scientists that is easy to write like a scripting language but runs nearly as fast as low-level code.
**Simple:** Like a calculator that understands plain math notation but still crunches numbers as fast as a pro tool.

### METIS (graph partitioning library)
**Meaning:** A widely used library for partitioning graphs and meshes into balanced parts with few cut edges, and for computing fill-reducing orderings of sparse matrices; ParMETIS is its MPI-parallel version.
**Usage:** "Run METIS on the dual graph so each rank gets an equal number of cells and minimal halo traffic."
**Related:** domain decomposition, load balancing, reverse Cuthill-McKee ordering (RCM, bandwidth reduction), sparse matrix
**Plain:** A tool that cuts a large network or simulation grid into equal pieces while keeping the connections between pieces as few as possible.
**Simple:** Splitting a city into delivery zones of equal size so drivers rarely need to cross into someone else's zone.

### parallel prefix sum (scan)
**Meaning:** An operation producing all running totals of a sequence under an associative operator, computed in parallel in O(log n) steps. Inclusive and exclusive scans are core building blocks for stream compaction, sorting and allocation on GPUs.
**Usage:** "Do an exclusive scan over the flags to get each surviving element's output index."
**Related:** parallel reduction, stream compaction, GPU (graphics processing unit), work efficiency
**Plain:** Computing every running total of a list at once, using many processors together instead of adding one item after another.
**Simple:** Like a bank statement's running balance column, but filled in by many clerks at the same time.

### performance portability
**Meaning:** The ability of one codebase to run efficiently on different hardware, such as CPUs and GPUs from several vendors, without per-platform rewrites. Usually achieved with abstraction layers like Kokkos, RAJA, SYCL or OpenMP offload.
**Usage:** "Performance portability matters because the next machine might have a different GPU vendor."
**Related:** Kokkos / RAJA (C++ performance portability libraries), SYCL / oneAPI, heterogeneous computing, HIP / ROCm
**Plain:** Writing a program once so it runs fast on many kinds of computers, instead of rewriting it for each one.
**Simple:** Like a suitcase that fits the overhead bin on every airline, not just one.

### bulk synchronous parallel (BSP)
**Meaning:** A parallel computing model where execution proceeds in supersteps: each process computes locally, exchanges messages, then waits at a global barrier before the next superstep. It simplifies reasoning about cost and correctness.
**Usage:** "The solver is plain BSP: compute, swap halos, barrier, repeat."
**Related:** barrier synchronization, MPI (Message Passing Interface), halo exchange (ghost-cell exchange), Pregel
**Plain:** A way to organize parallel work in rounds: everyone computes, shares results, then waits for all others before the next round.
**Simple:** A relay quiz where every team answers, swaps papers, and nobody starts the next question until all teams are done.

### GPU-aware MPI (CUDA-aware MPI)
**Meaning:** An MPI implementation that accepts GPU device memory pointers directly in send and receive calls, moving data between GPUs, often via GPUDirect RDMA, without explicit staging copies through host memory.
**Usage:** "With GPU-aware MPI we pass device buffers straight to MPI_Isend and skip the host copies."
**Related:** MPI (Message Passing Interface), RDMA (remote direct memory access), NVLink (GPU interconnect), halo exchange (ghost-cell exchange)
**Plain:** A version of the standard message-passing library that lets graphics chips on different machines send data to each other directly, without stopping in main memory.
**Simple:** Like shipping a parcel straight to a friend instead of dropping it at your house first and re-posting it.

### Kokkos / RAJA (C++ performance portability libraries)
**Meaning:** C++ libraries that express parallel loops and data layouts through abstractions, so one source compiles to OpenMP, CUDA, HIP or SYCL backends. Kokkos also manages memory spaces and array layouts; RAJA focuses on loop execution policies.
**Usage:** "We wrapped the kernels in Kokkos::parallel_for so the same code runs on CPUs and GPUs."
**Related:** performance portability, SYCL / oneAPI, HIP / ROCm, OpenMP
**Plain:** Programming tools for C++ that let scientists write a loop once and have it run fast on ordinary processors or graphics chips.
**Simple:** Like writing a letter once and having a service print it in whatever language each reader speaks.

### PGAS (partitioned global address space)
**Meaning:** A parallel programming model where all processes see one logically shared address space that is physically split among them, with each part having an owner. Remote data is read or written directly; examples include Coarray Fortran, UPC++, Chapel and OpenSHMEM.
**Usage:** "With coarrays we just write a(:)[img] and skip the explicit MPI send."
**Related:** MPI (Message Passing Interface), one-sided communication (RMA), Fortran, NUMA
**Plain:** A way of programming many computers as if they shared one big memory, while each still knows which part lives closest to it.
**Simple:** Like a shared bookshelf split across rooms: anyone can grab any book, but books in your own room are quickest.

### SYCL / oneAPI
**Meaning:** SYCL is a Khronos standard for single-source C++ heterogeneous programming, with kernels written as lambdas. oneAPI is Intel's toolkit built around the DPC++ SYCL compiler and libraries, targeting CPUs, GPUs and FPGAs.
**Usage:** "The SYCL port lets us target Intel, NVIDIA and AMD GPUs from the same C++ source."
**Related:** heterogeneous computing, performance portability, Kokkos / RAJA (C++ performance portability libraries), OpenCL
**Plain:** An open standard and toolkit that let programmers write one C++ program whose heavy parts run on many kinds of chips.
**Simple:** Like a universal remote that controls TVs from different brands with the same buttons.

### task-based runtime system (Charm++, Legion, StarPU)
**Meaning:** A runtime that executes a program expressed as a graph of tasks with data dependencies, dynamically scheduling them across CPUs, GPUs and nodes to overlap communication and balance load.
**Usage:** "StarPU schedules the tile tasks onto whichever device is free, so we don't hand-place them."
**Related:** task graph, work stealing, heterogeneous computing, load balancing
**Plain:** Software that breaks a program into many small jobs with known order rules, then hands each job to whatever processor is free.
**Simple:** Like a restaurant ticket system: dishes go to whichever cook is free, as long as the sauce is done before plating.

### Open MPI and MPICH (MPI implementations)
**Meaning:** The two best-known open-source implementations of the MPI standard; many vendor versions are based on MPICH. A program should be started with the launcher of the implementation it is linked against, or every process may believe it is rank 0 of 1.
**Usage:** "All ranks report size 1: you built with MPICH but launched with Open MPI's mpirun."
**Related:** MPI, MPI ABI, mpirun, software modules / environments
**Plain:** Two different products that follow the same rulebook for computers working together. Mixing parts of both usually fails.
**Simple:** Two brands of walkie-talkie: each works well, but not when paired with the other brand.

### MPI ABI (standard MPI binary interface)
**Meaning:** A common binary interface for MPI libraries, added to the standard with MPI 5.0 in 2025. Programs compiled against it can switch between compatible MPI libraries without recompiling, which helps containers and language bindings.
**Usage:** "Build the container against the MPI ABI and use the cluster's own library at runtime."
**Related:** MPI, Open MPI and MPICH, containerised HPC jobs, performance portability
**Plain:** An agreement that lets finished programs use different MPI products without being rebuilt.
**Simple:** A standard light bulb socket: change the brand of bulb without rewiring the lamp.

### mpirun (mpiexec, MPI launcher)
**Meaning:** The command that starts the processes of an MPI program across nodes and connects them. The MPI standard recommends the name mpiexec; on Slurm clusters srun often takes its place. It also controls how ranks are placed and bound to cores.
**Usage:** "Use mpirun -n 4 on your laptop and srun on the cluster."
**Related:** rank, MPI, sbatch / srun / qsub, rank mapping / task affinity
**Plain:** The start button for a program that runs as many cooperating copies.
**Simple:** A conductor's downbeat that makes every musician start the same piece together.

### eager and rendezvous protocol (eager limit)
**Meaning:** Two ways MPI libraries send messages. Small ones go out at once into a buffer on the receiving side; large ones wait until the receiver is ready. Code that relies on eager sending can suddenly deadlock with bigger data.
**Usage:** "It hangs above 64 KB because the sends switch from the eager to the rendezvous protocol."
**Related:** blocking communication, deadlock, latency, point-to-point communication
**Plain:** Short messages are sent straight away, while long ones first ask whether the other side is ready.
**Simple:** A postcard goes straight in the letterbox, but for a sofa the courier calls first.

### communicator splitting (MPI_Comm_split)
**Meaning:** Dividing a group of MPI processes into smaller groups with their own numbering, for example one per node, per matrix row or per coupled model. Collective operations then involve only that group.
**Usage:** "Use communicator splitting to get one group per node and let its first rank do the I/O."
**Related:** communicator, rank, collective operation, process grid
**Plain:** A large team of processes is divided into smaller teams that can talk among themselves.
**Simple:** Breakout rooms in a video call: each group has its own conversation and its own speaker order.

### OpenMP tasks (task construct, taskloop)
**Meaning:** OpenMP units of work that any thread in the team can run later, suited to recursion, trees and irregular loops that a plain parallel for can't express. Dependencies can be declared; very small tasks lose to overhead.
**Usage:** "Create OpenMP tasks for the tree traversal and stop spawning below depth 10."
**Related:** OpenMP, task parallelism, fork-join parallelism, load imbalance
**Plain:** Pieces of work are put in a pool, and whichever helper is free takes the next one.
**Simple:** Chores on slips of paper in a jar: whoever is done draws another.

### OpenCL (Open Computing Language)
**Meaning:** A Khronos standard for running compute kernels on CPUs, GPUs, FPGAs and other accelerators from many vendors. It is widely supported but has lost ground in HPC to CUDA, HIP and SYCL, and Apple has deprecated it.
**Usage:** "The FPGA board still wants OpenCL, everything else moved to SYCL."
**Related:** CUDA, SYCL / oneAPI, HIP / ROCm, heterogeneous computing
**Plain:** A common language for having different kinds of computer chips do calculations.
**Simple:** A recipe written so that it works on gas, electric and camping stoves alike.

### Chapel (parallel programming language)
**Meaning:** An open-source parallel language, started at Cray, with built-in constructs for distributed arrays, data parallelism and tasks across many nodes. Code reads like a single global program instead of explicit message passing.
**Usage:** "The Chapel version distributes the array in one line, our MPI version needs two hundred."
**Related:** PGAS, SPMD, data parallelism, Julia
**Plain:** A programming language made for supercomputers. The programmer describes the whole job, and the language spreads it over many computers.
**Simple:** Telling a foreman "paint the fence" instead of giving every painter a separate plan.

### Fortran coarrays (coarray Fortran)
**Meaning:** Parallel features built into Fortran since the 2008 standard, where copies of a program, called images, access each other's data with square brackets. A lighter alternative to MPI for some codes, depending on compiler support.
**Usage:** "The halo exchange is two lines with Fortran coarrays."
**Related:** Fortran, PGAS, one-sided communication, halo exchange
**Plain:** A built-in way for several running copies of a Fortran program to read and write each other's data directly.
**Simple:** Colleagues with open desks: you may take a file from desk 3 without writing a request.

### GPUDirect RDMA (GPU-direct networking)
**Meaning:** An NVIDIA technology that lets network adapters read and write GPU memory directly, without a detour through CPU memory. It lowers latency and raises bandwidth between GPUs on different nodes, if driver, adapter and PCIe layout fit.
**Usage:** "Bandwidth halves when GPUDirect RDMA is off, because everything is staged through the host."
**Related:** RDMA, GPU-aware MPI, InfiniBand, NCCL
**Plain:** Graphics cards in different computers exchange data directly over the network, without the main processor passing it on.
**Simple:** A direct flight instead of changing planes with all your luggage.

### mini-app (proxy app)
**Meaning:** A small program that imitates the main computation pattern of a large scientific code. It is used to test new hardware, compilers and programming models without porting hundreds of thousands of lines.
**Usage:** "Port the mini-app to the new GPU first, then we decide about the full code."
**Related:** benchmarking methodology, performance portability, HPL / HPCG benchmarks, stencil computation
**Plain:** A small stand-in for a huge program that behaves similarly. Experiments with it are quick and cheap.
**Simple:** A test kitchen tries the new oven with one tray before the whole bakery switches.

### thread
**Meaning:** An independent path of execution inside one process, sharing that process's memory with other threads. Numerical codes start about one thread per core and give each a share of a loop or array.
**Usage:** "Give every thread its own slice of the grid so they don't write to the same cells."
**Related:** process, core (CPU core), OpenMP, thread pool (thread team)
**Plain:** A thread is one worker inside a running program. Several of them can work on the same data at once.
**Simple:** Several people filling in different rows of one shared wall chart.

### process
**Meaning:** A running program with its own private memory. In MPI codes each rank is usually a process, possibly on another node, and it can only get another rank's data through messages or explicit shared windows.
**Usage:** "We launch 128 processes, and each one holds only its own part of the mesh."
**Related:** rank, thread, distributed memory, process vs thread
**Plain:** A process is a program in action with its own private notebook that others can't read directly.
**Simple:** Neighbors in separate flats who have to ring the bell to pass anything over.

### process vs thread
**Meaning:** Processes have separate memory and exchange data by messages, so they can span nodes. Threads share one process's memory, which makes sharing cheap but risks race conditions and keeps them within one node. Many codes combine both.
**Usage:** "Process vs thread matters for memory here, each process would load its own copy of the table."
**Related:** hybrid parallelism (MPI + OpenMP), distributed memory, shared memory, race condition
**Plain:** Two kinds of parallel workers: ones with private memory and ones that share it.
**Simple:** Cooks in separate kitchens must send ingredients back and forth, while cooks in one kitchen share a counter and bump elbows.

### parallelism vs concurrency
**Meaning:** Parallelism means computations actually run at the same instant on different hardware, which shortens number crunching. Concurrency means several tasks are in progress over the same period, possibly taking turns on one core.
**Usage:** "Fifty threads on eight cores gives you concurrency, not fifty-way parallelism."
**Related:** multithreading, oversubscription, asynchronous I/O, core (CPU core)
**Plain:** Doing things truly at the same time is different from juggling several unfinished things.
**Simple:** One person switching between two pans is juggling. Two people with one pan each are working side by side.

### core (CPU core)
**Meaning:** A processing unit on a chip that executes its own instruction stream, with private fast caches and shared memory channels. Compute-heavy codes usually run one thread or rank per physical core.
**Usage:** "The node has 64 cores, but memory bandwidth runs out long before we use them all."
**Related:** thread, hyper-threading (SMT), node / socket / core, thread pinning
**Plain:** A core is one of the brains inside a processor. More cores can do more things at once.
**Simple:** A checkout hall with several tills, all fed from the same single stockroom.

### hyper-threading (SMT)
**Meaning:** Simultaneous multithreading, where one physical core presents two or more hardware threads that share its execution units. Dense numerical kernels often gain little or slow down, while memory-latency-bound code may benefit.
**Usage:** "Bind one thread per physical core, hyper-threading only made the solver slower."
**Related:** core (CPU core), oversubscription, thread pinning, memory-bound vs compute-bound
**Plain:** One processor core acts like two, but the two share the same equipment.
**Simple:** Two writers sharing one pen: fine while one is thinking, no faster when both want to write.

### thread pool (thread team)
**Meaning:** A set of worker threads created once and reused for many pieces of work, avoiding the cost of starting new ones each time. An OpenMP parallel region runs on such a team.
**Usage:** "Keep one thread team alive across the time loop instead of forking in every step."
**Related:** parallel region, fork-join parallelism, worksharing, parallel overhead
**Plain:** A standing crew of workers that waits for the next task instead of being hired again each time.
**Simple:** A restaurant keeps its waiters for the whole evening rather than recruiting one per table.

### parallel region
**Meaning:** A block of code that every thread of a team executes, opened in OpenMP with the parallel directive. Work is only divided if you add worksharing or branch on the thread number, and threads synchronize at the end.
**Usage:** "You forgot the for directive, so every thread in the parallel region runs the whole loop."
**Related:** OpenMP, worksharing, thread pool (thread team), fork-join parallelism
**Plain:** The part of a program where several workers are active at once.
**Simple:** A whistle starts everyone cleaning, and nobody goes home until all are done.

### worksharing
**Meaning:** OpenMP constructs that divide work among the threads of a team, such as splitting loop iterations or assigning separate sections, so each piece is done once. By default there is a barrier at the end.
**Usage:** "Add a worksharing directive on the outer loop so the threads split the rows."
**Related:** parallel region, thread scheduling, chunk size (loop chunk), loop parallelization
**Plain:** Splitting one pile of work so each helper does a different part.
**Simple:** Four people deliver a stack of leaflets, each taking their own streets.

### chunk size (loop chunk)
**Meaning:** The number of consecutive loop iterations handed to a thread at a time by the loop schedule. Small chunks balance uneven work but add scheduling overhead and can cause false sharing.
**Usage:** "With dynamic scheduling, a chunk size of one drowns us in overhead, try 64."
**Related:** thread scheduling, granularity, load imbalance, false sharing
**Plain:** How big a batch of repeated tasks each worker takes in one go.
**Simple:** Picking up one plate per trip wastes walking, while taking the whole stack leaves helpers idle.

### loop collapse (collapse clause)
**Meaning:** An OpenMP clause that merges perfectly nested loops into one iteration space before dividing it among threads. It helps when the outer loop has too few iterations to keep all threads busy.
**Usage:** "There are only six outer iterations for 32 threads, add collapse(2)."
**Related:** worksharing, loop parallelization, load imbalance, loop interchange / fusion / fission
**Plain:** Treating a loop inside a loop as one long list, so more workers can help.
**Simple:** Six shelves for twenty helpers is awkward, so hand out individual books instead of whole shelves.

### firstprivate and lastprivate
**Meaning:** OpenMP data clauses for per-thread copies of variables. firstprivate initializes each copy from the original value, and lastprivate copies the value from the logically last iteration back after the construct.
**Usage:** "The private offset starts as garbage, make it firstprivate."
**Related:** shared / private variables, reduction clause, worksharing, race condition
**Plain:** Rules for giving each worker its own copy of a value at the start, or keeping the final one at the end.
**Simple:** Every player gets a copy of the scoresheet as it stands, and the last round's sheet is the one filed.

### lock (mutex)
**Meaning:** A synchronization object that only one thread can hold at a time, used to protect shared data such as a results list or histogram. In numerical loops frequent locking serializes work, so reductions or per-thread buffers are preferred.
**Usage:** "Don't take a lock inside the inner loop, sum per thread and combine once."
**Related:** critical section, atomic update, lock contention, reduction clause
**Plain:** A guard that lets only one worker at a time change a shared item.
**Simple:** A single talking stick: only the person holding it may write on the shared board.

### lock contention
**Meaning:** Time lost because threads queue for the same lock or critical section. It can make a code slower with more threads and is reduced by shorter locked sections, finer locks or per-thread data.
**Usage:** "The profiler shows half the time is lock contention on the global counter."
**Related:** lock (mutex), critical section, false sharing, parallel overhead
**Plain:** Workers spend their time waiting in line instead of working.
**Simple:** Twenty painters sharing one paint tray spend the day queuing for it.

### memory model (relaxed ordering)
**Meaning:** The rules for when one thread's writes become visible to others and in what order. Relaxed atomic operations keep each update indivisible but give no ordering of other data, so they suit counters rather than signaling that results are ready.
**Usage:** "A relaxed flag won't publish the array, use release and acquire."
**Related:** atomic update, std::thread and std::execution, race condition, synchronisation
**Plain:** The promises a computer makes about when one worker sees what another wrote.
**Simple:** Two letters posted in order may arrive swapped unless you ask for them to be delivered in sequence.

### global interpreter lock (GIL)
**Meaning:** A lock in standard CPython that lets only one thread run Python bytecode at a time, so threads don't speed up pure Python math. Many NumPy operations release it, and newer free-threaded builds can run without it.
**Usage:** "Threads won't help that pure Python loop because of the GIL, use processes or Numba."
**Related:** multiprocessing (process pool), Numba / Cython, NumPy threading (BLAS threads), multithreading
**Plain:** A rule in the usual version of Python that lets only one worker run Python code at a time.
**Simple:** Several cooks but only one knife for chopping, although they can all watch their own pots.

### multiprocessing (process pool)
**Meaning:** Python's standard module for running work in separate processes, each with its own interpreter, to use several cores. Arguments and results are copied between processes, so it suits large independent tasks.
**Usage:** "Map the parameter list over a process pool, each case is independent."
**Related:** global interpreter lock (GIL), joblib, embarrassingly parallel, parallel overhead
**Plain:** Starting several copies of Python so different cases are computed at once.
**Simple:** Opening several shops of the same chain, each serving its own queue.

### mpi4py
**Meaning:** A Python package providing bindings to MPI, so Python programs can exchange messages across nodes. Lowercase methods such as send handle general objects, and uppercase ones such as Send move array buffers efficiently.
**Usage:** "Use the uppercase Send in mpi4py for the NumPy arrays, pickling them is slow."
**Related:** MPI, MPI_Send and MPI_Recv, MPI_COMM_WORLD, Python
**Plain:** An add-on that lets Python programs on many computers talk to each other while solving one problem.
**Simple:** A walkie-talkie set handed to Python so its copies can coordinate across buildings.

### joblib
**Meaning:** A Python library with a short syntax for running loops in parallel and for caching function results to disk. It is used by scikit-learn and suits independent tasks on one machine.
**Usage:** "Wrap the loop in joblib Parallel and cache the slow preprocessing."
**Related:** multiprocessing (process pool), embarrassingly parallel, statsmodels and scikit-learn, Python
**Plain:** A handy tool that spreads repeated Python work over several cores and remembers past results.
**Simple:** A helper who splits your chores among friends and keeps finished ones so nobody redoes them.

### MPI_Send and MPI_Recv
**Meaning:** The basic MPI calls for sending a buffer to one rank and receiving it there. Both are blocking, and MPI_Send may wait for the matching receive with large messages, so two ranks sending first can deadlock.
**Usage:** "Both neighbors call MPI_Send first, use MPI_Sendrecv so the exchange can't hang."
**Related:** point-to-point communication, deadlock, eager and rendezvous protocol, tag (MPI tag)
**Plain:** The two commands one part of a program uses to hand data to another and to take it in.
**Simple:** Passing a parcel by hand needs one person offering and the other reaching out to take it.

### tag (MPI tag)
**Meaning:** An integer attached to an MPI message so the receiver can tell messages apart. A receive matches on source, tag and communicator, and wildcards can accept any source or tag.
**Usage:** "Use different tags for the left and right halos, or they'll get swapped."
**Related:** MPI_Send and MPI_Recv, communicator, point-to-point communication, rank
**Plain:** A label on a message that tells the receiver what it is about.
**Simple:** Colored stickers on parcels from the same sender show which one goes to the kitchen.

### MPI_Wait and MPI_Test
**Meaning:** Calls that complete non-blocking operations. MPI_Wait blocks until the request is finished, MPI_Test checks and returns at once, and the buffer must not be reused before completion.
**Usage:** "Post the receives, compute the interior, then call MPI_Wait before touching the halo."
**Related:** non-blocking communication, overlap (communication-computation overlap), asynchronous progress, MPI_Send and MPI_Recv
**Plain:** Ways to wait for, or check on, a message you started earlier.
**Simple:** You can stand at the door until the delivery comes, or peek now and go back to what you were doing.

### MPI_COMM_WORLD
**Meaning:** The predefined MPI communicator that contains all processes started together. Ranks are numbered from 0 within it, and libraries often duplicate it so their messages don't collide with the application's.
**Usage:** "Duplicate MPI_COMM_WORLD for the solver so its messages stay separate."
**Related:** communicator, rank, communicator splitting, root rank (rank 0)
**Plain:** The built-in group that includes every participant of a parallel program.
**Simple:** The all-staff chat that everyone joins on their first day.

### MPI_Abort
**Meaning:** An MPI call that tries to terminate all processes of a communicator, in practice usually the whole job, after an unrecoverable error. It avoids other ranks hanging while waiting for one that has quit.
**Usage:** "If the input file is missing, call MPI_Abort instead of just exiting on rank 0."
**Related:** MPI_COMM_WORLD, deadlock, fault tolerance, root rank (rank 0)
**Plain:** An emergency stop that shuts down all parts of a parallel program together.
**Simple:** One person pulls the fire alarm and the whole building leaves, not just their room.

### root rank (rank 0)
**Meaning:** The rank that a collective operation treats as source or destination, by convention often rank 0. Codes commonly let it read input, print messages and gather results, which can become a bottleneck at scale.
**Usage:** "Only the root rank prints, otherwise we get a thousand copies of the banner."
**Related:** rank, broadcast (Bcast), scatter / gather, MPI_COMM_WORLD
**Plain:** The one participant chosen to handle jobs that should only happen once.
**Simple:** The group member who holds the map and reads it out to everyone else.

### serial fraction
**Meaning:** The share of a program's run time that cannot be parallelized. By Amdahl's law it caps speedup: with a tenth of the work serial, no number of cores gives more than ten times.
**Usage:** "The serial fraction is file reading, fix that before asking for more nodes."
**Related:** Amdahl's law, speedup, serial code (sequential code), strong scaling
**Plain:** The part of the job only one worker can do, which limits how much helpers speed things up.
**Simple:** Ten helpers can load a truck quickly, but there is still only one driver and one road.

### scaling test (scaling study)
**Meaning:** Timing the same code on increasing numbers of cores, nodes or GPUs, with fixed or proportionally growing problem size, to find where added resources stop paying off.
**Usage:** "Do a scaling test before requesting 2,000 cores for production."
**Related:** strong scaling, weak scaling, parallel efficiency, core hour (CPU hour, node hour)
**Plain:** An experiment that shows how much faster a program gets with more processors.
**Simple:** Try the move with two, four and eight helpers to see when they start getting in each other's way.

### parallel overhead
**Meaning:** Extra time a parallel version spends that the serial one doesn't: creating threads, synchronizing, communicating, scheduling and duplicated work. It can outweigh the gain for small problems.
**Usage:** "This loop is too short to thread, the parallel overhead is bigger than the work."
**Related:** communication overhead, granularity, parallel efficiency, barrier
**Plain:** The time lost just organizing the workers.
**Simple:** A five minute task takes longer if you first call a meeting to split it up.

### granularity
**Meaning:** The amount of computation done between synchronizations or communications. Coarse-grained work has little overhead but may balance poorly, and fine-grained work balances well but costs more coordination.
**Usage:** "The tasks are too fine in granularity, each one finishes before it's worth scheduling."
**Related:** parallel overhead, chunk size (loop chunk), load imbalance, task parallelism
**Plain:** How big each piece of work is when a job is split up.
**Simple:** Handing out a puzzle piece by piece takes constant talking, while giving each person a corner takes almost none.

### work stealing
**Meaning:** A scheduling strategy where each thread has its own task queue and an idle thread takes tasks from another's queue. It balances irregular work without a single central queue.
**Usage:** "The runtime uses work stealing, so uneven tree branches even out on their own."
**Related:** OpenMP tasks, task-based runtime system, dynamic load balancing, load imbalance
**Plain:** A worker who runs out of things to do takes some from a busier one.
**Simple:** A checker with an empty line calls over customers from the back of another queue.

### master-worker pattern (manager-worker)
**Meaning:** One process or thread hands out tasks and collects results while the others compute and ask for more. It balances uneven tasks well, but the manager can become a bottleneck with many workers.
**Usage:** "Run times vary a lot, so use a manager-worker setup instead of splitting cases evenly."
**Related:** dynamic load balancing, job array, embarrassingly parallel, root rank (rank 0)
**Plain:** One coordinator gives out jobs, and helpers come back for another when they finish.
**Simple:** A taxi dispatcher sends the next ride to whichever driver is free.

### pipeline parallelism
**Meaning:** Splitting processing into stages that run at the same time on successive items, such as reading, computing and writing. Throughput is set by the slowest stage, and buffers between stages absorb variation.
**Usage:** "Read the next frame while the current one is processed and the last one is written."
**Related:** task parallelism, asynchronous I/O, throughput, bottleneck
**Plain:** Different workers each handle one step, so several items are in progress at once.
**Simple:** While one load of laundry dries, the next washes and another gets folded.

### heisenbug
**Meaning:** A bug that changes or vanishes when you try to observe it. In parallel codes, adding prints or a debugger shifts the timing and hides race conditions, and optimization settings can do the same.
**Usage:** "It's a heisenbug, the crash disappears as soon as I add a print."
**Related:** race condition, ThreadSanitizer, debug build, deadlock
**Plain:** A mistake that hides whenever you look for it.
**Simple:** A rattle in the car that stops the moment the mechanic rides along.

### ThreadSanitizer
**Meaning:** A runtime detector for data races in C, C++ and other compiled code, enabled in GCC or Clang with -fsanitize=thread. It slows execution considerably and only finds races on code paths that actually run.
**Usage:** "Build the test case with ThreadSanitizer and see which two lines touch that array."
**Related:** race condition, heisenbug, debug build, OpenMP
**Plain:** A tool that watches a program run and reports when two workers clash over the same data.
**Simple:** A referee watching every play for two players reaching for the ball unfairly, which slows the match.

### parallel debugger (DDT, TotalView)
**Meaning:** A debugger that controls many MPI ranks and threads at once, letting you pause them, compare variables across processes and see where each one is stuck. DDT and TotalView are commercial examples.
**Usage:** "Attach the parallel debugger and find which rank never reaches the barrier."
**Related:** deadlock, debug build, heisenbug, rank
**Plain:** A tool for finding mistakes in a program that runs in hundreds of copies at once.
**Simple:** A security room with screens for every floor, so you can spot the one stuck elevator.

### GPU computing (GPGPU)
**Meaning:** Using graphics processors for general numerical work by running thousands of lightweight threads on data in parallel. It pays off for large, regular computations and needs care with host-device transfers.
**Usage:** "The stencil update maps well to GPU computing, the mesh setup can stay on the CPU."
**Related:** CUDA, GPU offloading, host-device transfer, data parallelism
**Plain:** Using a graphics card, built to draw pictures, to do science calculations very fast.
**Simple:** A thousand schoolchildren each doing one simple sum finish a long sheet sooner than a few professors.

### CUDA stream
**Meaning:** An ordered queue of GPU operations, such as kernels and copies. Work within one stream runs in order, while work in different streams may overlap, so transfers can proceed during computation.
**Usage:** "Put the copy in a second stream so it overlaps with the kernel."
**Related:** CUDA, kernel launch, host-device transfer, pinned memory (page-locked memory)
**Plain:** A to-do line for the graphics card. Separate lines can be worked on at the same time.
**Simple:** Two conveyor belts: items on one stay in order, while both belts keep moving.

### shared vs global GPU memory
**Meaning:** Global memory is the large GPU memory all threads can access, with high latency. Shared memory is a small fast on-chip area private to a thread block, used to stage data that its threads reuse.
**Usage:** "Copy the tile into shared memory once instead of hitting global memory nine times per point."
**Related:** thread block / warp, CUDA, cache blocking, memory coalescing
**Plain:** A graphics card has a big slow store and small fast scratch spaces for teams of workers.
**Simple:** A warehouse down the road versus the few parts kept on your own workbench.

### pinned memory (page-locked memory)
**Meaning:** Host memory that the operating system is not allowed to page out, which lets a GPU transfer it directly and asynchronously. It speeds up copies, but allocating too much starves the rest of the system.
**Usage:** "Allocate the staging buffer as pinned memory so the copies can run asynchronously."
**Related:** host-device transfer, CUDA stream, unified memory (managed memory), page faults / first-touch costs
**Plain:** A reserved patch of computer memory that stays put, so data can move to the graphics card faster.
**Simple:** A reserved loading bay where the truck can always pull up without asking who moved the boxes.

### multi-GPU programming
**Meaning:** Splitting a problem across several GPUs, each with its own memory, and exchanging boundary or partial data over NVLink, PCIe or the network, often with MPI or a collective library.
**Usage:** "With multi-GPU programming we need a halo exchange between cards every step."
**Related:** domain decomposition, halo exchange, GPU-aware MPI, NVLink
**Plain:** Getting several graphics cards to work together on one problem.
**Simple:** Four mural painters each take a panel and check with neighbors so the lines meet.

### collective communication library (NCCL)
**Meaning:** A library of optimized group operations such as all-reduce, broadcast and all-gather between GPUs. NCCL, NVIDIA's Collective Communications Library, chooses paths over NVLink, PCIe and network links.
**Usage:** "Use an NCCL all-reduce for the gradients instead of copying them through the host."
**Related:** collective operation, reduction, multi-GPU programming, NVLink
**Plain:** Ready-made routines that let many graphics cards share and combine data quickly.
**Simple:** A well-rehearsed way for a whole team to add up their tallies without everyone visiting one desk.

### GPU out of memory
**Meaning:** An error when an allocation exceeds the free memory on the graphics card, which is usually much smaller than host memory. Smaller batches or blocks, lower precision, freeing unused arrays or splitting across GPUs can help.
**Usage:** "The card runs out of memory on the fine grid, process it in slabs."
**Related:** memory limit (out of memory), footprint (memory footprint), half precision, multi-GPU programming
**Plain:** The data is too big to fit on the graphics card.
**Simple:** A small kitchen counter can't hold all the ingredients for a wedding cake at once.

### speed of light in networks (latency floor)
**Meaning:** Signals cannot travel faster than light, and in cable or fiber they are slower, about 5 nanoseconds per meter in fiber. This sets a minimum latency that no software or bandwidth upgrade removes.
**Usage:** "The two sites are 1,000 kilometers apart, no tuning beats that latency floor for a tightly coupled solver."
**Related:** latency (network latency), bisection bandwidth, communication overhead, topology-aware scheduling
**Plain:** Messages take some time to travel however good the equipment is, and far away means slower.
**Simple:** Calling across the world has a slight delay that a more expensive phone can't remove.

### loop parallelization
**Meaning:** Running iterations of a loop at the same time on several threads or processors. It is safe only when iterations don't depend on each other's results, except through handled patterns such as reductions.
**Usage:** "This loop can't be parallelized as written, each step reads the previous value."
**Related:** loop-carried dependency, worksharing, reduction clause, auto-parallelization
**Plain:** Doing the repeated steps of a program side by side instead of one by one.
**Simple:** Stamping a pile of envelopes can be shared out, while climbing a ladder rung by rung cannot.

### auto-parallelization
**Meaning:** A compiler feature that tries to turn loops into threaded code without directives. It succeeds mainly on simple loops where it can prove independence, so explicit OpenMP is usually more dependable.
**Usage:** "Check the compiler report, auto-parallelization gave up because the arrays might overlap."
**Related:** loop parallelization, auto-vectorization, compiler flag (optimization flag), OpenMP
**Plain:** The compiler tries on its own to spread the work over several cores.
**Simple:** A cautious assistant only splits a task when certain the parts can't interfere.

### auto-vectorization
**Meaning:** A compiler transformation that rewrites a loop to process several elements per instruction using SIMD registers. Dependencies, possible pointer overlap, branches or irregular access can prevent it, and compiler reports say why.
**Usage:** "Add restrict to the pointers and auto-vectorization should kick in."
**Related:** SIMD, vector units / SIMD width, loop-carried dependency, SIMD intrinsics
**Plain:** The compiler makes the processor handle several numbers in one go without you rewriting the code.
**Simple:** A baker switches from cutting one cookie at a time to a cutter that stamps eight.

### SIMD intrinsics
**Meaning:** Functions in C or C++ that map closely to particular vector instructions, giving direct control over SIMD registers. They can beat the compiler in hot kernels but are tied to an instruction set and harder to read.
**Usage:** "We wrote the inner kernel with AVX intrinsics and kept a plain C version for other chips."
**Related:** SIMD, auto-vectorization, vector units / SIMD width, performance portability
**Plain:** Hand-written commands that tell the processor exactly how to work on several numbers at once.
**Simple:** Driving a manual gearbox built for one particular car: precise and fast, useless in another.

### fault tolerance
**Meaning:** The ability of a long or large computation to survive failures of nodes, memory or storage. In HPC this mostly means periodic checkpoints and restart, balancing writing cost against lost work.
**Usage:** "A week-long run needs fault tolerance, checkpoint every few hours."
**Related:** checkpoint cost / restart cost, restart files, requeue, MapReduce
**Plain:** Being able to carry on after something breaks instead of starting over.
**Simple:** A mountaineer clips into anchors on the way up, so a slip costs only the last stretch.

### MapReduce
**Meaning:** A programming model for large datasets: a map step processes pieces independently into key-value pairs, the system groups them by key, and a reduce step combines each group. Failed pieces can simply be rerun.
**Usage:** "Counting events per detector is a plain MapReduce job."
**Related:** Apache Spark, reduction, data parallelism, fault tolerance
**Plain:** Split a huge job into small pieces, work on each separately and then combine the results.
**Simple:** Volunteers each count one box of ballots, then the totals for each candidate are added up.

### Apache Spark
**Meaning:** An open-source engine for processing large datasets across a cluster, with APIs in Python, Scala, Java, R and SQL. It keeps data in memory where possible and recomputes lost parts after failures.
**Usage:** "The event table is too big for pandas, run the aggregation in Spark."
**Related:** MapReduce, Dask / Ray, data lake, data parallelism
**Plain:** A system that spreads the work on very large tables over many computers.
**Simple:** A huge guest list split among many clerks, each filtering their own pages.

### NumPy threading (BLAS threads)
**Meaning:** Many NumPy linear algebra calls run on multithreaded BLAS libraries that start their own threads. Combined with multiprocessing or MPI this can oversubscribe cores, so limit them with settings such as OPENBLAS_NUM_THREADS or MKL_NUM_THREADS.
**Usage:** "Set the BLAS threads to one in each worker, we have 256 threads on 16 cores."
**Related:** oversubscription, OpenBLAS, environment variable (OMP_NUM_THREADS), multiprocessing (process pool)
**Plain:** A math library may quietly use many cores, which causes a traffic jam if you also split the work yourself.
**Simple:** You send eight friends to shop, and each secretly brings eight more into the same small store.

### std::thread and std::execution
**Meaning:** std::thread starts and joins threads by hand in standard C++. The std::execution policies, such as par, ask standard algorithms to run in parallel, and C++26 adds a sender-based execution framework under the same namespace.
**Usage:** "Just pass std::execution::par to the transform instead of managing std::thread objects."
**Related:** C and C++, multithreading, data parallelism, thread pool (thread team)
**Plain:** Two built-in C++ ways to run work at the same time: hiring workers yourself, or asking a ready-made task to use several.
**Simple:** Either hire each mover yourself or book a moving company and let it decide the crew.

### do concurrent
**Meaning:** A Fortran loop construct in which the programmer asserts that iterations have no dependencies and may run in any order. Some compilers can run it on threads or GPUs, but parallel execution is not guaranteed.
**Usage:** "We rewrote the loop as do concurrent and let the compiler offload it."
**Related:** Fortran, loop parallelization, auto-parallelization, OpenACC
**Plain:** A way of telling the Fortran compiler that the repeated steps can be done in any order.
**Simple:** A teacher says the worksheet questions may be answered in any order, so a group could split them.

### multithreading
**Meaning:** Splitting a calculation across several threads that run on the cores of one machine and share its memory, typically with OpenMP or a threaded library. Speedup is limited by serial parts, memory bandwidth and synchronization.
**Usage:** "The solver is multithreaded, set the thread count to the physical cores on the node."
**Related:** OpenMP, shared memory, race condition, hybrid parallelism (MPI + OpenMP)
**Plain:** One program uses several workers in the same computer to get a big calculation done sooner.
**Simple:** Several people add up different columns of one large ledger at the same time, then total their sums.
