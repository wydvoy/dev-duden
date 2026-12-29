# Precision and Performance

### floating-point number (floating point)
**Meaning:** A number represented as mantissa × 2^exponent with finite precision, covering wide ranges.
**Usage:** "Floating-point dynamic range is why scientific codes survive unit changes kindly."
**Related:** IEEE 754, mantissa, exponent, single vs double precision
**Plain:** A way computers store numbers as a set of digits times a power of two. It covers huge and tiny values, but only to limited precision.
**Simple:** A calculator shows 0.0000001 and 9,000,000,000 equally well, yet 1 divided by 3 still ends after a few digits.

### IEEE 754 (floating-point standard)
**Meaning:** The standard defining binary floating-point formats, rounding, and special values like Inf and NaN.
**Usage:** "IEEE 754 compliance made our results bitwise reproducible across compilers."
**Related:** floating-point number, rounding mode, NaN, denormals
**Plain:** The widely used rulebook for how computers store decimal-point numbers, how they round, and special values like infinity and 'not a number'.
**Simple:** Two different laptops divide 1 by 0 and both show 'Infinity', because they follow the same rulebook.

### single precision (float, FP32)
**Meaning:** 32-bit floating point with ~7 decimal digits, halving memory traffic versus double.
**Usage:** "Single precision halves the bandwidth and nearly doubles the speed here."
**Related:** double precision, mixed precision, FLOPS, memory bandwidth
**Plain:** A 32-bit way to store decimal-point numbers, good to about 7 digits. It uses half the memory of double precision, so less data has to move.
**Simple:** A ruler marked only to millimetres: fine for shelves, and you can carry twice as many rulers in the same bag.

### double precision (double, FP64)
**Meaning:** 64-bit floating point with ~15-16 decimal digits, the default for most scientific codes.
**Usage:** "Stay in double precision for the solve; the conditioning demands it."
**Related:** single precision, IEEE 754, conditioning, round-off error
**Plain:** A 64-bit way to store decimal-point numbers, good to about 15 or 16 digits. Most scientific programs use it by default.
**Simple:** A ruler marked down to tiny fractions of a hair, so long sums of measurements barely drift.

### half precision (FP16, BF16)
**Meaning:** 16-bit formats (significand-reduced FP16 or exponent-rich BF16) used for ML and fast tensor cores.
**Usage:** "Half precision on tensor cores is eight times faster for this GEMM."
**Related:** single precision, mixed precision, tensor cores, FP8
**Plain:** 16-bit number formats: FP16 keeps more fine detail, BF16 keeps a wider range. Both are used in machine learning and fast special chip units.
**Simple:** Two short rulers: one has fine marks but is short, the other is long with coarse marks.

### FP8 / low-precision formats (E4M3, E5M2)
**Meaning:** 8-bit floating formats trading range/precision for extreme throughput and memory savings.
**Usage:** "FP8 quantisation of the matmul kept accuracy once scales were per-block."
**Related:** half precision, mixed precision, tensor cores, quantisation
**Plain:** 8-bit number formats that give up range or fine detail in exchange for very fast math and much smaller memory use.
**Simple:** Saving a photo with only a few colours: it loads instantly, but subtle shading gets lost.

### extended precision (long double, quadruple precision)
**Meaning:** Higher-than-double formats (80-bit extended, FP128) for extreme accuracy demands.
**Usage:** "Extended precision in the accumulation step fixed the cancellation losses."
**Related:** double precision, compensated summation, Kahan summation, round-off error
**Plain:** Number formats with more bits than double precision, like 80-bit or 128-bit, used when calculations need extremely high accuracy.
**Simple:** Measuring a building with a laser instead of a tape measure because the tiny leftover gaps keep adding up.

### machine epsilon (unit roundoff)
**Meaning:** The smallest relative gap between consecutive floats near 1, ~2.2×10^-16 in double.
**Usage:** "Residuals below machine epsilon times the norm mean nothing more."
**Related:** IEEE 754, floating-point number, round-off error, convergence tolerance
**Plain:** The smallest relative step between 1 and the next storable number. In double precision it is about two parts in ten thousand trillion.
**Simple:** A dial that can't move any smaller than one click: anything finer than one click simply can't be shown.

### denormal / subnormal numbers
**Meaning:** Floats below the smallest normal, with reduced precision near zero.
**Usage:** "Denormals in the tail flushed throughput until we enabled FTZ."
**Related:** IEEE 754, flush-to-zero, underflow, performance pathologies
**Plain:** Very tiny numbers below the normal smallest value, stored with fewer accurate digits so values can fade gradually to zero.
**Simple:** A fading song gets quieter and quieter, its last whispers a little rough before silence.

### flush-to-zero (FTZ) / denormals-are-zero (DAZ)
**Meaning:** Modes treating subnormals as zero to avoid slow-path penalties.
**Usage:** "FTZ removed the denormal stalls in the tail-heavy kernel."
**Related:** denormal numbers, IEEE 754, compiler flags, performance
**Plain:** Processor settings that treat extremely tiny numbers as exactly zero, avoiding slow special handling for them.
**Simple:** A cashier rounds leftover fractions of a cent to nothing so the line keeps moving quickly.

### NaN / Inf propagation (quiet NaN)
**Meaning:** Special values signalling invalid operations and propagating through arithmetic.
**Usage:** "One NaN in the initial field poisoned every downstream collective."
**Related:** IEEE 754, floating-point exceptions, debugging, sanitisation
**Plain:** Special values that mark invalid math, like 'not a number' or infinity. Once one appears, every calculation using it also produces such a value.
**Simple:** One cell in a spreadsheet shows an error, and every total that adds that cell shows the error too.

### catastrophic cancellation
**Meaning:** Loss of significant digits when subtracting nearly equal numbers.
**Usage:** "Catastrophic cancellation in the energy difference drove the residual choice."
**Related:** round-off error, compensated summation, conditioning, accuracy
**Plain:** When two nearly equal numbers are subtracted, most of their matching digits cancel, leaving a result made mostly of earlier rounding errors.
**Simple:** Two scales weigh trucks as 10,001 and 10,000 kilos; the 1-kilo difference could be pure scale wobble.

### compensated summation (Kahan summation)
**Meaning:** Algorithms tracking lost low-order bits (Kahan, Neumaier, pairwise) for accurate reductions.
**Usage:** "Kahan compensated summation recovered the dot product to double accuracy."
**Related:** catastrophic cancellation, reduction, pairwise summation, double-double arithmetic
**Plain:** Ways of adding many numbers that keep track of the tiny bits lost to rounding at each step and add them back, giving a more accurate total.
**Simple:** Adding prices, you write the leftover pennies on a sticky note and add them at the end.

### pairwise summation
**Meaning:** Summing adjacent pairs recursively to bound error growth logarithmically.
**Usage:** "Pairwise summation in the norm matched the serial reference to 1 ulp."
**Related:** compensated summation, reduction, error analysis, blocked algorithms
**Plain:** Adding a long list by summing neighbouring pairs, then pairs of those results, and so on, so rounding errors grow much more slowly.
**Simple:** A tournament bracket: pairs play, winners pair up, and so on, instead of one long chain of matches.

### double-double arithmetic (quad-double)
**Meaning:** Representing numbers as pairs of doubles achieving ~32-digit precision in software.
**Usage:** "Double-double arithmetic validated the ill-conditioned benchmark."
**Related:** extended precision, compensated summation, round-off error
**Plain:** Storing each number as two double-precision numbers, one for the main value and one for the leftover, giving about 32 accurate digits in software.
**Simple:** Writing a price as dollars on one line and the leftover fractions of a cent on another.

### ulp (unit in the last place)
**Meaning:** The spacing between adjacent floats at a magnitude, the quantum of rounding error.
**Usage:** "Results agreed within a few ulp across thread counts after fixing reductions."
**Related:** machine epsilon, rounding error, reproducibility, floating-point number
**Plain:** The gap between one storable number and the very next one at a given size. It is the basic unit of rounding error.
**Simple:** On a ruler marked in millimetres, the smallest difference you can record is one millimetre.

### rounding error (rounding mode, round-to-nearest)
**Meaning:** Error from rounding exact results to representable floats, typically round-to-nearest-even.
**Usage:** "Rounding error behaves like random noise until cancellation correlates it."
**Related:** round-off error, IEEE 754, machine epsilon, stochastic rounding
**Plain:** The error from rounding an exact result to the nearest number the computer can store. Usually ties go to the nearest even option.
**Simple:** Splitting 10 dollars three ways shows 3.33 each, and one cent quietly goes missing.

### stochastic rounding
**Meaning:** Probabilistic rounding unbiased in expectation, used in low-precision training/iteration.
**Usage:** "Stochastic rounding let FP16 updates escape the stagnation floor."
**Related:** rounding error, half precision, mixed precision, convergence
**Plain:** Rounding up or down at random, weighted by how close the value is, so that across many roundings the errors average out.
**Simple:** A value of 2.3 rounds to 2 most times and to 3 sometimes, so a hundred of them still total about 230.

### mixed-precision algorithm
**Meaning:** Algorithms combining low precision for bulk work with high-precision correction (e.g. GMRES-IR).
**Usage:** "Mixed-precision LU with iterative refinement matched double accuracy at FP16 speed."
**Related:** single vs double precision, iterative refinement, tensor cores, FP16
**Plain:** Methods that do the heavy bulk of the work in fast, low precision, then use high precision to correct the result.
**Simple:** Sketch the drawing quickly in pencil, then trace over the important lines carefully with ink.

### iterative refinement in mixed precision (GMRES-IR)
**Meaning:** Refining solutions computed via low-precision factorisations using high-precision residuals.
**Usage:** "GMRES-IR exploits tensor-core FP16 factorisations safely."
**Related:** mixed precision, LU factorisation, iterative refinement, residual
**Plain:** Solve a set of equations roughly using fast low-precision math, then measure the leftover error in high precision and use it to improve the answer.
**Simple:** Measure a room roughly with paces, then use a tape measure to check and fix the final number.

### precision vs accuracy (precision/accuracy distinction)
**Meaning:** Precision is representational resolution/repeatability; accuracy is closeness to the true value.
**Usage:** "Printing twelve digits is precision about a possibly inaccurate answer."
**Related:** round-off error, truncation error, conditioning, error analysis
**Plain:** Precision is how finely a value is stored or how consistently it repeats. Accuracy is how close it is to the true value.
**Simple:** A broken clock always shows 3:15:07 exactly. It is very precise, but wrong.

### significant figures / decimal digits
**Meaning:** Digits reliably represented: ~7 for FP32, ~15-16 for FP64.
**Usage:** "Claiming nine significant figures from a float solve overreached."
**Related:** single vs double precision, machine epsilon, reporting accuracy
**Plain:** How many digits of a number can be trusted: about 7 in single precision and about 15 to 16 in double precision.
**Simple:** A pocket calculator shows ten digits, but only the first few really match the true value.

### FLOPS (floating-point operations per second)
**Meaning:** Throughput metric counting floating-point operations; peak versus achieved distinguishes efficiency.
**Usage:** "We sustained 70% of peak FLOPS on the dense kernel."
**Related:** GFLOPS/TFLOPS, roofline model, GEMM, performance metrics
**Plain:** A measure of speed: how many decimal-point math operations a computer does per second. Comparing the best possible to what's achieved shows efficiency.
**Simple:** Counting how many sums a student solves per minute, versus how many they could if never interrupted.

### peak FLOPS (theoretical peak, Rpeak)
**Meaning:** Maximum achievable flops from clock × units × flops per cycle, rarely sustained in practice.
**Usage:** "Peak FLOPS marketing numbers assume FMA on every unit, every cycle."
**Related:** FLOPS, sustained performance, FMA, roofline model
**Plain:** The highest math speed a chip could reach in theory, calculated from its clock speed, units and operations per tick. Real programs rarely hit it.
**Simple:** A car's top speed on paper, which you never actually reach driving through town.

### sustained performance (achieved GFLOPS, HPCG vs HPL)
**Meaning:** Real measured throughput on representative kernels; LINPACK (HPL) far exceeds memory-bound HPCG.
**Usage:** "HPL hits 90% peak; HPCG's 3% reveals the machine's memory reality."
**Related:** FLOPS, roofline model, memory bandwidth, benchmark suites
**Plain:** The speed actually measured on realistic workloads. Simple dense-math tests score far higher than tests limited by moving data from memory.
**Simple:** A runner's sprint time on a track versus their real time through a crowded market.

### FMA (fused multiply-add)
**Meaning:** Hardware computing a*b+c with single rounding, counting as two flops and improving accuracy.
**Usage:** "FMA contraction changed results in the last ulp: and doubled flops per instruction."
**Related:** FLOPS, peak FLOPS, vectorisation, compiler optimisation
**Plain:** A chip operation that multiplies two numbers and adds a third in one go, rounding only once. That makes it more accurate and counts as two operations.
**Simple:** A cashier scans six apples and adds the bag fee in one beep, rounding once at the end.

### TOPS (tera operations per second, int/low-precision throughput)
**Meaning:** Integer/low-precision operation throughput for accelerators, the AI-era FLOPS analogue.
**Usage:** "The card advertises 900 TOPS in FP8; our FP64 path sees a fraction."
**Related:** FLOPS, FP8, tensor cores, half precision
**Plain:** A measure of how many trillion simple whole-number or low-precision operations an AI chip performs per second, like FLOPS for machine learning hardware.
**Simple:** Comparing phone chips by how many photo-recognition steps they can do each second.

### memory bandwidth (stream bandwidth, GB/s)
**Meaning:** Rate data moves between memory and processors, capping bandwidth-bound kernels.
**Usage:** "STREAM bandwidth, not peak flops, predicts our stencil runtime."
**Related:** roofline model, STREAM benchmark, cache, data movement
**Plain:** How fast data can travel between memory and the processor. When a program mostly moves data, this rate limits its speed.
**Simple:** A busy kitchen where cooks are fast but wait on one narrow door for ingredients.

### memory-bound vs compute-bound
**Meaning:** Kernels limited by data-delivery bandwidth versus arithmetic throughput.
**Usage:** "The matvec is memory-bound; raising flops changes nothing."
**Related:** roofline model, memory bandwidth, arithmetic intensity, SpMV
**Plain:** A program is memory-bound when waiting for data slows it down, and compute-bound when the math itself is the slowdown.
**Simple:** A chef idle waiting for deliveries, versus a chef with a full fridge who simply can't chop faster.

### arithmetic intensity (operational intensity, flops/byte)
**Meaning:** Floating-point operations per byte moved, positioning kernels on the roofline.
**Usage:** "Raise arithmetic intensity by blocking before buying faster processors."
**Related:** roofline model, cache blocking, memory-bound vs compute-bound, GEMM
**Plain:** How many math operations a program does for each byte of data it moves. Higher means it does more work per piece of data it fetches.
**Simple:** Bringing one bag of flour and baking ten cakes from it, versus fetching a new bag for every cake.

### roofline model
**Meaning:** A plot of attainable performance versus arithmetic intensity, bounded by peak flops and bandwidth.
**Usage:** "Place the kernel on the roofline chart before optimising blindly."
**Related:** arithmetic intensity, memory bandwidth, FLOPS, cache blocking
**Plain:** A chart of the speed a program can reach versus its work-per-data ratio, capped by memory speed on one side and top math speed on the other.
**Simple:** A house roof: a slanted side for slow deliveries, a flat top for the fastest cooking possible.

### ridge point (roofline ridge)
**Meaning:** The intensity where compute and bandwidth ceilings meet, separating kernel regimes.
**Usage:** "Our intensity sits left of the ridge, so bandwidth work pays first."
**Related:** roofline model, arithmetic intensity, peak FLOPS
**Plain:** On the roofline chart, the work-per-data point where memory speed and math speed limits meet, dividing data-limited programs from math-limited ones.
**Simple:** The spot on a roof where the slope ends and the flat part begins.

### cache blocking (tiling, loop tiling)
**Meaning:** Partitioning loops so working sets fit cache levels, reusing data while resident.
**Usage:** "Cache blocking to L2-resident tiles tripled the stencil throughput."
**Related:** arithmetic intensity, cache hierarchy, GEMM, register blocking
**Plain:** Rearranging loops so they work on small chunks of data that fit in the processor's fast nearby memory, reusing them before fetching more.
**Simple:** Clearing one shelf section of a library at a time, keeping its books on your desk instead of running back for each.

### register blocking
**Meaning:** Holding a tile in registers across operations to maximise reuse per load.
**Usage:** "Register blocking 8×8 in the microkernel is where GEMM approaches peak."
**Related:** cache blocking, GEMM, microkernel, vectorisation
**Plain:** A program keeps a small block of numbers in the processor's fastest storage spots while it does many calculations with them. Each number is fetched once and used many times.
**Simple:** A baker keeps flour, sugar and eggs on the counter for a whole batch instead of walking to the pantry for every cookie.

### cache hierarchy (L1/L2/L3, levels of cache)
**Meaning:** CPU caches of increasing size/latency above main memory, structuring locality strategies.
**Usage:** "Tune blocking to the L3 size; the L1 tiling follows automatically."
**Related:** cache blocking, memory hierarchy, latency, NUMA awareness
**Plain:** A processor has several layers of quick storage between itself and main memory. Each layer further out is bigger but slower, so programs try to keep the data they need in the closest layers.
**Simple:** Pens on your desk, more in a drawer, boxes in the basement. Grabbing from the desk is quickest; the basement holds most.

### latency (memory latency, cache miss penalty)
**Meaning:** Time delay for a load to return, hidden by prefetching, parallelism, and out-of-order execution.
**Usage:** "Random-access latency, not bandwidth, throttles the graph kernel."
**Related:** cache hierarchy, memory-bound vs compute-bound, prefetching, occupancy
**Plain:** Latency is the wait between asking memory for a piece of data and getting it back. Programs hide this wait by asking early or doing other work meanwhile.
**Simple:** You order a pizza and wait for the doorbell. While waiting, you set the table, so the wait feels shorter.

### prefetching (hardware/software prefetch)
**Meaning:** Loading data ahead of use to hide memory latency.
**Usage:** "Software prefetching the next row hid most of the miss penalty."
**Related:** latency, cache hierarchy, memory bandwidth, streaming
**Plain:** The processor or the program asks for data before it is needed, so it is already close by when the calculation reaches it. This hides the wait for memory.
**Simple:** While reading page five of a comic, you already pull page six out of the box so it's ready.

### data layout / array-of-structs vs struct-of-arrays (AoS/SoA)
**Meaning:** Interleaved object fields versus separate field arrays; SoA vectorises and streams better.
**Usage:** "Switching to struct-of-arrays let the compiler vectorise cleanly."
**Related:** vectorisation, memory bandwidth, AoS, cache blocking
**Plain:** Data can be stored as one record per object with all its fields together, or as one list per field. Keeping each field in its own list lets the processor handle many values in one go.
**Simple:** A teacher sorts all the math tests into one pile and all the spelling tests into another, so each pile gets graded quickly.

### stride / strided access (non-contiguous access)
**Meaning:** Access frequency pattern; unit stride streams, large strides waste cache lines.
**Usage:** "A stride-8 access threw away seven eighths of every cache line."
**Related:** cache hierarchy, coalescing, memory bandwidth, data layout
**Plain:** Stride is the gap between items a program reads in memory. Reading neighbours one after another is fast, while big jumps waste most of each chunk the processor brings in.
**Simple:** You buy a whole carton of eggs but only use one egg from each carton. Most of what you carried home goes to waste.

### memory coalescing (GPU coalesced access)
**Meaning:** Adjacent GPU threads accessing adjacent addresses so transactions merge into few lines.
**Usage:** "Reorder the thread mapping until memory coalescing is perfect."
**Related:** GPU kernels, warp, stride, cache hierarchy
**Plain:** On a graphics processor, neighbouring workers read neighbouring memory spots at the same moment. Their requests then combine into a few large transfers instead of many small ones.
**Simple:** Eight friends all want things from the same shelf, so one trip fetches everything instead of eight separate walks.

### tensor cores (matrix cores, HMMA)
**Meaning:** Hardware units doing low-precision matrix multiply-accumulate at multiples of FP32 rates.
**Usage:** "Tensor cores made mixed-precision GEMM four times faster than CUDA cores."
**Related:** half precision, FP8, mixed precision, GEMM
**Plain:** Tensor cores are special parts of a chip built only to multiply grids of numbers and add the results. They work with less exact numbers and run much faster than general-purpose parts.
**Simple:** A cashier scans one item at a time, while a bulk scanner reads a whole cart of barcodes in one sweep.

### vector units / SIMD width (AVX lanes)
**Meaning:** Width of vector registers determining doubles processed per instruction.
**Usage:** "512-bit vectors process eight doubles per FMA; width is peak FLOPS multiplier."
**Related:** SIMD, vectorisation, FLOPS, peak FLOPS
**Plain:** Vector units let one instruction work on several numbers at once. Their width decides how many numbers fit in each go, so wider units can do more math per step.
**Simple:** A cookie cutter that stamps eight cookies at once finishes the tray faster than one that stamps a single cookie.

### core uncore / memory controllers (socket performance limits)
**Meaning:** Socket-level structures (memory controllers, interconnect rings) bounding delivered bandwidth.
**Usage:** "Uncore frequencies capped socket bandwidth below the DIMM spec."
**Related:** memory bandwidth, NUMA awareness, cache hierarchy
**Plain:** Besides the cores that compute, a processor chip has shared parts like memory controllers (circuits that move data to and from memory). These parts limit how much data the whole chip can actually receive.
**Simple:** A warehouse has many busy workers but only one loading dock, so trucks line up there no matter how fast the workers are.

### NUMA bandwidth penalty (remote memory access cost)
**Meaning:** Slower, contended access to memory attached to other sockets.
**Usage:** "Remote NUMA traffic halved effective bandwidth on the four-socket runs."
**Related:** NUMA awareness, first-touch policy, memory bandwidth, thread pinning
**Plain:** On machines with several processor chips, each chip has its own nearby memory. Reading memory attached to another chip is slower and competes with that chip's own traffic.
**Simple:** Your own fridge is in your kitchen, but the drinks are in the neighbour's fridge. Each trip next door takes longer.

### false sharing / cache-line ping-pong
**Meaning:** Cache lines bouncing between cores as threads modify adjacent data.
**Usage:** "Padding the counters ended the ping-pong and recovered 40%."
**Related:** cache hierarchy, false sharing, OpenMP, cache line
**Plain:** Two processor cores change different values that happen to sit in the same small memory chunk. The chunk keeps bouncing between them, slowing both down even though they never share data.
**Simple:** Two kids write in separate corners of one notebook, so they keep grabbing it back and forth instead of both writing.

### cache-line size (64-byte line, sector)
**Meaning:** Granularity of cache/memory transfers, dictating padding and layout choices.
**Usage:** "Align arrays to cache-line boundaries to avoid split transactions."
**Related:** cache blocking, false sharing, stride, data layout
**Plain:** Memory moves between the processor and storage in fixed-size chunks called cache lines. This chunk size decides how programs arrange and pad their data.
**Simple:** Groceries arrive only in full crates. Even if you want one apple, a whole crate comes, so you plan your list around crates.

### TLB (translation lookaside buffer) pressure
**Meaning:** Virtual-to-physical translation caching; large pages relieve TLB misses on huge arrays.
**Usage:** "Huge pages cured the TLB thrashing on the 100 GB field arrays."
**Related:** page size, huge pages, memory bandwidth, latency
**Plain:** A processor keeps a small list of recent address translations, from the addresses a program uses to real memory spots. Huge arrays overflow this list, causing slow lookups unless larger memory pages are used.
**Simple:** A phone shows your ten recent contacts. Calling hundreds of different people means searching the full contact list every time.

### huge pages (2 MB / 1 GB pages)
**Meaning:** Large memory pages reducing TLB pressure and page-table overhead.
**Usage:** "Transparent huge pages sped the sparse solver noticeably."
**Related:** TLB pressure, memory bandwidth, latency, page faults
**Plain:** The operating system can hand out memory in much larger pages than usual. Fewer pages means less bookkeeping and fewer slow address lookups for programs using huge amounts of memory.
**Simple:** Labelling a library by whole shelves instead of single books means a much shorter catalogue to search.

### page faults / first-touch costs
**Meaning:** Costs when pages are first mapped/populated, visible at allocation-heavy starts.
**Usage:** "First-touch page faults dominated the short benchmark runs."
**Related:** NUMA first-touch, huge pages, allocation policy, warm-up
**Plain:** When a program first touches newly reserved memory, the operating system must actually set it up. This one-time cost shows up at the start of programs that reserve lots of memory.
**Simple:** A new apartment is rented, but the first time you enter each room you must unpack boxes before using it.

### allocation overhead (malloc costs, arena)
**Meaning:** Repeated dynamic allocation costs versus preallocated workspaces/arenas.
**Usage:** "Preallocating one arena removed allocation churn from the time loop."
**Related:** memory management, performance, caching allocator, workspace reuse
**Plain:** Asking for fresh memory again and again costs time. Programs can instead reserve one big workspace up front and hand out pieces from it.
**Simple:** Instead of buying a new paper plate for each snack, you grab a whole stack once and take from it.

### workspace reuse (scratch buffers, preallocation)
**Meaning:** Reusing buffers across iterations/steps instead of reallocating/fresh zeros.
**Usage:** "Workspace reuse halved the setup cost per time step."
**Related:** allocation overhead, cache behaviour, time stepping
**Plain:** A program keeps the same temporary memory areas and reuses them each round, instead of throwing them away and requesting fresh, cleared ones every time.
**Simple:** You wash and reuse the same mixing bowl for each batch of pancakes instead of buying a new bowl every time.

### I/O bandwidth vs compute time (I/O-bound runs)
**Meaning:** Runs whose wall time is dominated by checkpoint/output writes rather than arithmetic.
**Usage:** "Async checkpointing turned an I/O-bound run compute-bound."
**Related:** memory bandwidth, checkpointing, parallel I/O, asynchronous I/O
**Plain:** Some programs spend most of their running time writing results and save points to storage, not calculating. Faster calculation barely helps; the writing is what slows them down.
**Simple:** A fast cook finishes every dish quickly, but one slow waiter carries them out, so diners still wait.

### asynchronous I/O (non-blocking output)
**Meaning:** Output writing overlapped with computation via separate threads/nodes.
**Usage:** "Asynchronous I/O overlapped the 2 TB writes with the next steps."
**Related:** non-blocking communication, I/O forwarding, checkpointing, overlap
**Plain:** A program hands off writing its results to separate helpers, so it can keep calculating while the data is still being saved.
**Simple:** You drop letters in the mailbox and keep working; the mail carrier delivers them while you continue.

### checkpoint cost / restart cost
**Meaning:** Time and storage to write/restore full state, traded against fault-tolerance needs.
**Usage:** "Checkpoint cost every step was 30% overhead; every hundred steps is saner."
**Related:** checkpointing, restart, HDF5, fault tolerance
**Plain:** Saving the program's full state, and later loading it back, takes time and storage. Saving more often protects against crashes but costs more overall.
**Simple:** Saving a video game after every step is safe but slow; saving every level loses some progress if it crashes.

### profiling (performance profiling)
**Meaning:** Measuring where time goes (sampling, instrumentation) before optimising.
**Usage:** "Profile first: the hotspot was the gather, not the maths kernel."
**Related:** perf counters, tracing, optimisation, bottlenecks
**Plain:** Profiling means measuring where a program actually spends its time before trying to speed it up, either by checking it often or by adding timers.
**Simple:** Before cleaning up your morning routine, you time each part and find breakfast, not showering, takes the longest.

### hardware performance counters (PMU events)
**Meaning:** CPU counters measuring cache misses, flops, stalls per instruction class.
**Usage:** "PMU counters proved the kernel was latency-bound, not bandwidth-bound."
**Related:** profiling, roofline model, cache hierarchy, stalls
**Plain:** Processors have built-in counters that track events like cache misses (data not found nearby), calculations and stalls. Reading them shows why code is slow.
**Simple:** A car dashboard counts how often you braked, idled or sped up, showing why the trip took so long.

### instruction throughput / IPC (instructions per cycle)
**Meaning:** Average instructions retired per cycle, revealing stalls and issue limits.
**Usage:** "IPC of 0.4 on the sparse kernel screams memory stalls."
**Related:** performance counters, latency, superscalar execution, stalls
**Plain:** This is the average number of instructions a processor finishes each clock tick. A low number means it is often stuck waiting, such as for data from memory.
**Simple:** A checkout clerk who scans few items per minute is probably waiting on price checks, not scanning slowly.

### warp divergence (GPU branch divergence)
**Meaning:** Warp threads taking different branches, serialising execution paths.
**Usage:** "Warp divergence on the boundary branch cost half the kernel."
**Related:** warp, GPU kernels, occupancy, predication
**Plain:** On a graphics processor, a group of workers runs the same instruction together. If some take one branch of an if-statement and others another, each path runs in turn, slowing the group.
**Simple:** A tour group must stay together. If half want the museum and half the park, everyone visits both, one after another.

### occupancy vs bandwidth (GPU tuning trade-off)
**Meaning:** Trading active warps against shared/register resources to balance latency hiding and data reuse.
**Usage:** "Raise occupancy only until bandwidth saturates; past that it hurts."
**Related:** occupancy, roofline model, register blocking, memory bandwidth
**Plain:** On a graphics processor, keeping more worker groups active hides waiting time, but each group then gets less fast storage. Tuning balances how many groups run against how much data each can reuse.
**Simple:** More cooks in a small kitchen keep the stove busy, but each gets less counter space for ingredients.

### register pressure / spilling
**Meaning:** Excess register demand forcing local-memory spills, killing occupancy and speed.
**Usage:** "Register spilling to local memory explained the slow high-occupancy variant."
**Related:** occupancy, register blocking, compiler optimisation, GPU kernels
**Plain:** A piece of code needs more of the processor's fastest storage spots than exist. Extra values get pushed into slower memory, which slows the code and limits how much runs at once.
**Simple:** Your hands are full, so you set groceries on the floor and keep bending down to pick them up.

### shared-memory bank conflicts (GPU)
**Meaning:** Collisions when threads access the same shared-memory bank simultaneously.
**Usage:** "Padding the tile by one removed shared-memory bank conflicts."
**Related:** GPU kernels, warp, cache blocking, tiling
**Plain:** A graphics processor's shared memory is split into banks. When several workers hit the same bank at the same moment, they must take turns instead of reading together.
**Simple:** Four people need the same ATM at once and must queue, while the other machines nearby sit empty.

### instruction cache / loop unrolling effects
**Meaning:** Code size and unrolling interacting with instruction caches and branch predictors.
**Usage:** "Aggressive unrolling blew the instruction cache and slowed everything."
**Related:** cache hierarchy, loop unrolling, compiler optimisation, IPC
**Plain:** Copying a loop's body several times makes code bigger. Too much code can overflow the processor's store of recent instructions and confuse its guesses about branches, slowing things down.
**Simple:** A recipe card copied out three times no longer fits on the fridge, so you keep walking to the cookbook.

### loop unrolling (manual/software pipelining)
**Meaning:** Replicating loop bodies to expose parallelism, reduce overhead, and aid scheduling.
**Usage:** "Unrolling by four hid the FMA latency in the inner loop."
**Related:** vectorisation, instruction scheduling, software pipelining
**Plain:** Loop unrolling writes the body of a loop out several times in a row. This cuts loop bookkeeping and lets the processor overlap more independent work.
**Simple:** Instead of opening the oven for each cookie, you bake four on one tray each time.

### loop interchange / fusion / fission
**Meaning:** Loop transformations reordering, merging, or splitting nests for locality and parallelism.
**Usage:** "Loop fusion kept the field in cache between its two uses."
**Related:** cache blocking, vectorisation, data locality, compiler transforms
**Plain:** These change loops that sit inside each other: swapping their order, merging two loops into one, or splitting one into two. The goal is better reuse of nearby data or more parallel work.
**Simple:** Instead of walking the shop once for milk and again for bread, you grab both in one trip.

### data locality (temporal/spatial locality)
**Meaning:** Reusing data soon (temporal) or nearby (spatial) to exploit caches.
**Usage:** "Data locality, not flops, is the whole game on modern sockets."
**Related:** cache hierarchy, cache blocking, stride, prefetching
**Plain:** Programs run faster when they reuse data they touched recently, or data stored right next to it, because that data is probably still in the processor's quick storage.
**Simple:** Reading a book page by page is quick; flipping randomly to page 3, then 200, then 47 is slow.

### working set (resident data footprint)
**Meaning:** Data actively touched in a phase, whose cache residency determines speed.
**Usage:** "Shrink the working set below L3 and the kernel flies."
**Related:** cache blocking, locality, memory footprint, tiling
**Plain:** The working set is the data a program actively uses during one stage. If it fits in the processor's quick storage, that stage runs fast.
**Simple:** When cooking, the ingredients for tonight fit on the counter. If they don't, you keep running to the pantry.

### footprint (memory footprint)
**Meaning:** Total memory a program/data structure occupies, distinct from the hot working set.
**Usage:** "Footprint, not working set, set the node-count floor for the mesh."
**Related:** working set, memory request, allocation, cache hierarchy
**Plain:** Footprint is all the memory a program or data structure takes up in total, including parts not being actively used right now.
**Simple:** Your whole wardrobe fills the closet, even though you only wear a few outfits this week.

### STREAM benchmark (memory bandwidth triad)
**Meaning:** Kernels measuring sustainable memory bandwidth (copy/scale/add/triad).
**Usage:** "quote STREAM bandwidth, not vendor spec, in the roofline."
**Related:** memory bandwidth, roofline model, benchmarks, sustained performance
**Plain:** STREAM is a set of small tests that copy, scale and add long lists of numbers to measure how fast memory can really deliver data over time.
**Simple:** You time how fast a hose fills buckets, rather than trusting the number printed on the hose's label.

### HPL / HPCG benchmarks (LINPACK vs conjugate gradient)
**Meaning:** Dense (HPL) and sparse/memory-bound (HPCG) benchmarks bracketing machine capability.
**Usage:** "HPCG at 2% of HPL told us the sparse solver would crawl."
**Related:** sustained performance, FLOPS, benchmarks, roofline model
**Plain:** Two speed tests for large computers: one solves a dense grid of equations and shows peak math speed, the other solves a sparse problem limited by memory and shows a more modest everyday speed.
**Simple:** A car's top speed on an empty track, and its speed in city traffic, together tell you what to really expect.

### TOP500 / Green500 (ranking lists)
**Meaning:** Rankings by HPL flops (TOP500) and flops/watt (Green500).
**Usage:** "Green500 rankings exposed how misleading HPL figures can be."
**Related:** HPL, FLOPS, energy efficiency, benchmarks
**Plain:** The TOP500 and Green500 lists rank supercomputers by their speed and energy efficiency. TOP500 uses raw computing power, while Green500 also considers how much energy they use.
**Simple:** A race between cars: one wins by going fastest, another by using least gas.

### flops per watt (energy efficiency)
**Meaning:** Performance per unit power, central to exascale and datacentre cost.
**Usage:** "Flops per watt doubled with the low-precision path enabled."
**Related:** TOP500, power capping, energy-aware scheduling, sustained performance
**Plain:** This measures how much computing work a machine does for each unit of electric power. It matters greatly for the running cost of very large computers and data centres.
**Simple:** Two lamps give the same light, but one uses half the electricity, so it's cheaper to keep on all night.

### power capping / DVFS (frequency scaling)
**Meaning:** Limiting power/clock (dynamic voltage/frequency scaling) trading speed for energy/thermal envelopes.
**Usage:** "Power capping throttled sustained flops 15% below the boost-clock peak."
**Related:** flops per watt, peak FLOPS, thermal throttling, sustained performance
**Plain:** The power or clock speed of a processor is limited, sometimes by lowering its voltage and speed together. This saves energy and heat but makes it run slower.
**Simple:** A blender switched to low setting uses less power and stays cool, but takes longer to finish the smoothie.

### thermal throttling (clock throttling)
**Meaning:** Clock reductions when devices overheat, silently lowering sustained performance.
**Usage:** "Thermal throttling after five minutes explains the benchmark decay curve."
**Related:** power capping, sustained performance, DVFS, monitoring
**Plain:** When a chip gets too hot, it automatically lowers its speed to cool down. Programs then run slower without any warning.
**Simple:** A phone playing a game in the sun gets hot, then the game starts stuttering as the phone slows itself down.

### turbo boost variability (boost clocks)
**Meaning:** Opportunistic frequency increases varying with load, temperature, and power budget.
**Usage:** "Turbo variability made short benchmarks unrepeatable until clocks locked."
**Related:** thermal throttling, DVFS, benchmarking methodology, sustained performance
**Plain:** A processor speeds itself up when there is spare power and it is cool enough. How much it speeds up changes with workload and temperature, so timings vary.
**Simple:** A runner sprints when fresh and cool, but slows on a hot day, so their lap times keep changing.

### reproducibility of performance (timing noise)
**Meaning:** Run-to-run timing variation from clocks, neighbours, and system noise.
**Usage:** "Report median timings; single-run numbers on shared fabrics lie."
**Related:** benchmarking methodology, warm-up, noise, sustained performance
**Plain:** The same program can take different times on different runs because of changing clock speeds, other users sharing the machine, and background activity.
**Simple:** Your drive to school takes 15 minutes one day and 22 the next, depending on traffic and lights.

### warm-up (benchmark warm-up, JIT/cache warming)
**Meaning:** Discarding initial iterations where caches, clocks, pages, and JITs settle.
**Usage:** "Warm-up lapses hid in our first timing and inflated the speedup claim."
**Related:** reproducibility of performance, first-touch, page faults, benchmarking
**Plain:** When timing code, the first few rounds are thrown away, because memory, clock speed and just-in-time compilation (code translated while running) are still settling.
**Simple:** A runner's first lap includes stretching and finding their pace, so only later laps count for timing.

### benchmarking methodology (rigorous timing practice)
**Meaning:** Repeat counts, medians, isolation, and reporting of problem sizes for credible speed claims.
**Usage:** "Benchmarking methodology standards now require problem sizes with every GFLOPS figure."
**Related:** warm-up, reproducibility, roofline model, sustained performance
**Plain:** Speed claims are credible only when tests are repeated many times, the middle result is reported, the machine is kept quiet, and the problem size is stated.
**Simple:** To compare two bikes, you ride each many times on the same road, then report the typical time and route length.

### scaling of memory traffic (reuse distance)
**Meaning:** How far apart reuses occur, determining which cache level can capture them.
**Usage:** "Reuse distance exceeded L3, so DRAM traffic dominated despite blocking."
**Related:** cache blocking, working set, locality, memory bandwidth
**Plain:** Reuse distance is how much other data is touched between two uses of the same value. It decides which layer of quick storage can still hold that value when it is needed again.
**Simple:** You put a book back on the shelf, then read so many others that it has gone back to the library before you want it again.

### bandwidth-delay product (in-flight bytes for latency hiding)
**Meaning:** Bytes that must be in flight to saturate a link/memory system given its latency.
**Usage:** "Little's law via the bandwidth-delay product sized our prefetch distance."
**Related:** latency, prefetching, occupancy, memory bandwidth
**Plain:** To keep memory or a network link fully busy, enough data must already be travelling at once. That amount equals its speed multiplied by its delay.
**Simple:** A long conveyor belt needs many boxes on it at once to deliver a steady stream at the end.

### Little's law (concurrency = throughput × latency)
**Meaning:** Required concurrency to sustain throughput at given latency, guiding occupancy/prefetch tuning.
**Usage:** "Apply Little's law: parallelism needed equals bandwidth times latency."
**Related:** bandwidth-delay product, latency hiding, occupancy, prefetching
**Plain:** Little's law says how much work must be underway at once to keep up a given rate: the rate multiplied by how long each piece takes.
**Simple:** If each customer spends ten minutes inside and two arrive each minute, about twenty people are in the shop at once.

### data movement cost (energy/time of movement)
**Meaning:** The dominant cost in modern systems is moving data, not arithmetic on it.
**Usage:** "Data movement cost dwarfs flop cost: fuse kernels to keep data resident."
**Related:** memory bandwidth, kernel fusion, locality, roofline model
**Plain:** In modern computers, moving data between memory and the processor costs more time and energy than the arithmetic itself.
**Simple:** Cooking an egg takes a minute, but driving to the farm to fetch it takes an hour.

### kernel fusion (operator fusion)
**Meaning:** Merging operations into one pass to avoid materialising intermediates in memory.
**Usage:** "Kernel fusion of scale-add-activate cut memory traffic fourfold."
**Related:** data movement cost, loop fusion, GPU kernels, memory bandwidth
**Plain:** Several steps are merged into one pass over the data, so intermediate results never need to be written to memory and read back.
**Simple:** Instead of washing all dishes, then drying them all, then shelving them, you wash, dry and shelve each dish in turn.

### in-place algorithms (in-place operations)
**Meaning:** Computations reusing operand storage, saving footprint and traffic.
**Usage:** "In-place transpose halved the workspace for the field rotation."
**Related:** workspace reuse, memory footprint, algorithms, allocation overhead
**Plain:** An in-place calculation writes its results into the same memory that held the input, instead of needing a separate copy. This saves memory and data movement.
**Simple:** You flip pancakes in the same pan instead of moving each one to a second pan.

### compression (lossy/lossless data compression)
**Meaning:** Reducing storage/transfer volume by exploiting redundancy, lossless or error-bounded lossy.
**Usage:** "Error-bounded compression shrank checkpoints eightfold at 10^-6 accuracy."
**Related:** data movement cost, scientific-data formats, quantisation, checkpoints
**Plain:** Compression shrinks data by taking advantage of repeated patterns. Lossless compression keeps every detail; lossy compression drops some detail within a set limit.
**Simple:** A packing cube squeezes clothes to half the space. Some shrinking keeps every item; other shrinking folds away small details.

### quantisation (low-precision storage, error-bounded compression)
**Meaning:** Storing values in fewer bits with controlled error for bandwidth/storage gains.
**Usage:** "Per-block quantisation brought the checkpoint under the I/O budget."
**Related:** FP8, compression, mixed precision, error-bounded lossy compression
**Plain:** Numbers are stored with fewer digits than before, losing a controlled amount of exactness, so they take less space and move faster.
**Simple:** A shopping list rounds every price to whole dollars, so it's quicker to write, and each price is off by under a dollar.

### error-bounded lossy compression (SZ/ZFP concepts)
**Meaning:** Compressors guaranteeing pointwise error bounds while shrinking scientific data substantially.
**Usage:** "Error-bounded lossy compression at 10^-5 passed the analysis tolerance."
**Related:** quantisation, compression, checkpoints, scientific-data formats
**Plain:** These compressors shrink scientific data a lot while promising that every single value stays within a chosen distance of the original.
**Simple:** A photo gets smaller, but every pixel's colour is promised to stay almost exactly the same as before.

### floating-point comparison (epsilon comparison, approximate equality)
**Meaning:** Comparing floating-point numbers with a tolerance instead of exact equality, because rounding makes mathematically equal results differ in the last bits. Typically combines an absolute tolerance near zero with a relative tolerance scaled to the values' magnitude.
**Usage:** "Don't assert 0.1 + 0.2 == 0.3; use an approximate comparison with a relative tolerance."
**Related:** floating-point arithmetic, machine epsilon, rounding error, ULP
**Plain:** Computers store decimal numbers with tiny rounding errors, so instead of checking whether two results are exactly equal, you check whether they are close enough.
**Simple:** Two kitchen scales show 499.9 g and 500.1 g for the same bag of flour; you treat them as agreeing.

### array programming (whole-array operations)
**Meaning:** A style where computations are expressed as operations on entire arrays rather than explicit element loops, as in NumPy, MATLAB, Julia and APL. Libraries then run optimized compiled or SIMD kernels.
**Usage:** "Replace the Python loop with array operations and it runs a hundred times faster."
**Related:** NumPy (ndarray), broadcasting (array broadcasting), vectorisation (vectorization), MATLAB
**Plain:** Writing calculations that act on whole lists or tables at once, instead of telling the computer to handle each item one by one.
**Simple:** Like telling a class 'everyone add five points' instead of walking to each desk.

### floating-point non-associativity
**Meaning:** In floating-point arithmetic (a + b) + c may differ from a + (b + c) because each operation rounds. Changing the order of a sum, as parallel reductions and vectorization do, therefore changes results in the last bits.
**Usage:** "The totals differ between 8 and 16 threads because of floating-point non-associativity, not a bug."
**Related:** floating-point determinism (FP reproducibility), deterministic reduction (reproducible parallel reduction), round-off error, compensated summation (Kahan summation)
**Plain:** With computer decimals, adding the same numbers in a different order can give slightly different answers, because each step is rounded.
**Simple:** Like rounding each receipt to the nearest dollar as you add them: a different order can give a different total.

### loop-carried dependency (loop-carried dependence)
**Meaning:** A dependency where one loop iteration uses a value produced by an earlier iteration, such as a running sum. It prevents straightforward parallelization or vectorization unless the loop is restructured, for example into a reduction or scan.
**Usage:** "The compiler won't vectorize it because a[i] depends on a[i-1], a loop-carried dependency."
**Related:** dependence analysis, vectorizer (auto-vectorization), parallel prefix sum (scan), parallel reduction
**Plain:** When each step of a repeated calculation needs the answer from the step before, so the steps can't be done at the same time.
**Simple:** Like a bucket brigade: nobody can pass a bucket until the person before them hands it over.

### Numba / Cython
**Meaning:** Tools that compile performance-critical Python code to native machine code. Numba JIT-compiles decorated numeric functions via LLVM; Cython translates a typed superset of Python to C extensions compiled ahead of time.
**Usage:** "Add @njit to the inner loop and Numba gets it close to C speed."
**Related:** just-in-time compiler (JIT), NumPy (ndarray), pybind11 / f2py (Python language bindings), array programming (whole-array operations)
**Plain:** Tools that turn slow parts of Python programs into fast machine code without rewriting them in another language.
**Simple:** Like translating a recipe into the chef's native language so they stop pausing to look up words.

### arbitrary-precision arithmetic (bignum, MPFR)
**Meaning:** Arithmetic where numbers have as many digits as needed or a user-chosen precision, limited only by memory. Libraries such as GMP and MPFR provide it, used for exact integers, cryptography and checking numerical results.
**Usage:** "Verify the reference value with MPFR at 200 bits before trusting the double-precision run."
**Related:** floating-point number, interval arithmetic, round-off error, ulp (unit in the last place)
**Plain:** Doing math with numbers that can have as many digits as you want, instead of the fixed size computers normally use.
**Simple:** Like a calculator whose screen keeps growing so it never has to round off digits.

### interval arithmetic
**Meaning:** Computing with intervals instead of single numbers, rounding bounds outward so the true result is guaranteed to lie within the output interval. It gives rigorous error bounds but intervals can widen pessimistically.
**Usage:** "Interval arithmetic proves the root lies in this range despite round-off."
**Related:** arbitrary-precision arithmetic (bignum, MPFR), round-off error, floating-point number, verified computing
**Plain:** Doing math with ranges, like 'between 2.9 and 3.1', so the answer is a range guaranteed to contain the true value.
**Simple:** Like saying a trip takes 'between 20 and 30 minutes' and being certain the real time falls inside.

### pybind11 / f2py (Python language bindings)
**Meaning:** Tools that expose compiled code to Python: pybind11 is a header-only C++ library for writing bindings, and f2py, part of NumPy, generates wrappers for Fortran routines. Both pass NumPy arrays without copying where possible.
**Usage:** "Wrap the C++ solver with pybind11 so the analysis notebooks can call it directly."
**Related:** Numba / Cython, Fortran, NumPy (ndarray), FFI (foreign function interface)
**Plain:** Tools that let Python programs call fast code written in C++ or Fortran as if it were ordinary Python.
**Simple:** Like an adapter plug that lets a foreign appliance work in your wall socket.

### fast math (-ffast-math)
**Meaning:** Compiler options that allow floating-point transformations not strictly correct under IEEE 754, such as reordering sums and assuming no NaN or infinity. They enable vectorized reductions, but can change results and remove NaN checks.
**Usage:** "Our isnan check vanished in release because someone turned on fast math."
**Related:** floating-point non-associativity, NaN / Inf propagation, vectorisation, compensated summation
**Plain:** A setting that lets the computer take shortcuts with decimal numbers. It gets faster, but results can differ slightly or go wrong in special cases.
**Simple:** Rounding prices in your head at the shop: quicker, but don't do the accounts that way.

### log-sum-exp trick (LogSumExp)
**Meaning:** Computing the logarithm of a sum of exponentials by first subtracting the largest exponent. It prevents overflow and underflow when working with very small probabilities or large scores.
**Usage:** "The likelihood underflows to zero, stay in log space and use the log-sum-exp trick."
**Related:** catastrophic cancellation, floating-point number, denormal / subnormal numbers, Markov chain Monte Carlo
**Plain:** A calculation is rearranged so that no number in between becomes too large or too small for the computer.
**Simple:** Comparing mountain heights from base camp instead of from sea level keeps the numbers small.

### posit (posit number format, unum)
**Meaning:** An alternative to IEEE floating point that uses a variable-length field for the scale of a number, giving more precision near one and less at extremes. It is studied for low-precision work, but mainstream processors have no hardware support for it.
**Usage:** "16-bit posits looked good in simulation, but we'd need custom hardware."
**Related:** IEEE 754, half precision, FP8 / low-precision formats, precision vs accuracy
**Plain:** A different way to store decimal numbers in a computer, which is most exact for everyday-sized numbers.
**Simple:** A ruler with finer marks in the middle, where you measure most often.

### HPC profilers (VTune, Nsight Systems, Score-P)
**Meaning:** Tools that show where parallel programs spend their time: VTune for CPU hot spots and memory, Nsight Systems for CPU and GPU timelines, Score-P for recording MPI and OpenMP traces viewed in other tools.
**Usage:** "Take an Nsight timeline before optimizing the kernel, the GPU may just be waiting for data."
**Related:** profiling, hardware performance counters, roofline model, load imbalance
**Plain:** Programs that measure which part of a calculation takes how long. They show where speeding things up is worthwhile.
**Simple:** A stopwatch on every station of an assembly line, showing where the parts pile up.
