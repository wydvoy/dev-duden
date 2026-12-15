# Precision and Performance

### floating-point number (floating point)
**Meaning:** A number represented as mantissa × 2^exponent with finite precision, covering wide ranges.
**Usage:** "Floating-point dynamic range is why scientific codes survive unit changes kindly."
**Related:** IEEE 754, mantissa, exponent, single vs double precision

### IEEE 754 (floating-point standard)
**Meaning:** The standard defining binary floating-point formats, rounding, and special values like Inf and NaN.
**Usage:** "IEEE 754 compliance made our results bitwise reproducible across compilers."
**Related:** floating-point number, rounding mode, NaN, denormals

### single precision (float, FP32)
**Meaning:** 32-bit floating point with ~7 decimal digits, halving memory traffic versus double.
**Usage:** "Single precision halves the bandwidth and nearly doubles the speed here."
**Related:** double precision, mixed precision, FLOPS, memory bandwidth

### double precision (double, FP64)
**Meaning:** 64-bit floating point with ~15-16 decimal digits, the default for most scientific codes.
**Usage:** "Stay in double precision for the solve; the conditioning demands it."
**Related:** single precision, IEEE 754, conditioning, round-off error

### half precision (FP16, BF16)
**Meaning:** 16-bit formats (significand-reduced FP16 or exponent-rich BF16) used for ML and fast tensor cores.
**Usage:** "Half precision on tensor cores is eight times faster for this GEMM."
**Related:** single precision, mixed precision, tensor cores, FP8

### FP8 / low-precision formats (E4M3, E5M2)
**Meaning:** 8-bit floating formats trading range/precision for extreme throughput and memory savings.
**Usage:** "FP8 quantisation of the matmul kept accuracy once scales were per-block."
**Related:** half precision, mixed precision, tensor cores, quantisation

### extended precision (long double, quadruple precision)
**Meaning:** Higher-than-double formats (80-bit extended, FP128) for extreme accuracy demands.
**Usage:** "Extended precision in the accumulation step fixed the cancellation losses."
**Related:** double precision, compensated summation, Kahan summation, round-off error

### machine epsilon (unit roundoff)
**Meaning:** The smallest relative gap between consecutive floats near 1, ~2.2×10^-16 in double.
**Usage:** "Residuals below machine epsilon times the norm mean nothing more."
**Related:** IEEE 754, floating-point number, round-off error, convergence tolerance

### denormal / subnormal numbers
**Meaning:** Floats below the smallest normal, with reduced precision near zero.
**Usage:** "Denormals in the tail flushed throughput until we enabled FTZ."
**Related:** IEEE 754, flush-to-zero, underflow, performance pathologies

### flush-to-zero (FTZ) / denormals-are-zero (DAZ)
**Meaning:** Modes treating subnormals as zero to avoid slow-path penalties.
**Usage:** "FTZ removed the denormal stalls in the tail-heavy kernel."
**Related:** denormal numbers, IEEE 754, compiler flags, performance

### NaN / Inf propagation (quiet NaN)
**Meaning:** Special values signalling invalid operations and propagating through arithmetic.
**Usage:** "One NaN in the initial field poisoned every downstream collective."
**Related:** IEEE 754, floating-point exceptions, debugging, sanitisation

### catastrophic cancellation
**Meaning:** Loss of significant digits when subtracting nearly equal numbers.
**Usage:** "Catastrophic cancellation in the energy difference drove the residual choice."
**Related:** round-off error, compensated summation, conditioning, accuracy

### compensated summation (Kahan summation)
**Meaning:** Algorithms tracking lost low-order bits (Kahan, Neumaier, pairwise) for accurate reductions.
**Usage:** "Kahan compensated summation recovered the dot product to double accuracy."
**Related:** catastrophic cancellation, reduction, pairwise summation, double-double arithmetic

### pairwise summation
**Meaning:** Summing adjacent pairs recursively to bound error growth logarithmically.
**Usage:** "Pairwise summation in the norm matched the serial reference to 1 ulp."
**Related:** compensated summation, reduction, error analysis, blocked algorithms

### double-double arithmetic (quad-double)
**Meaning:** Representing numbers as pairs of doubles achieving ~32-digit precision in software.
**Usage:** "Double-double arithmetic validated the ill-conditioned benchmark."
**Related:** extended precision, compensated summation, round-off error

### ulp (unit in the last place)
**Meaning:** The spacing between adjacent floats at a magnitude, the quantum of rounding error.
**Usage:** "Results agreed within a few ulp across thread counts after fixing reductions."
**Related:** machine epsilon, rounding error, reproducibility, floating-point number

### rounding error (rounding mode, round-to-nearest)
**Meaning:** Error from rounding exact results to representable floats, typically round-to-nearest-even.
**Usage:** "Rounding error behaves like random noise until cancellation correlates it."
**Related:** round-off error, IEEE 754, machine epsilon, stochastic rounding

### stochastic rounding
**Meaning:** Probabilistic rounding unbiased in expectation, used in low-precision training/iteration.
**Usage:** "Stochastic rounding let FP16 updates escape the stagnation floor."
**Related:** rounding error, half precision, mixed precision, convergence

### mixed-precision algorithm
**Meaning:** Algorithms combining low precision for bulk work with high-precision correction (e.g. GMRES-IR).
**Usage:** "Mixed-precision LU with iterative refinement matched double accuracy at FP16 speed."
**Related:** single vs double precision, iterative refinement, tensor cores, FP16

### iterative refinement in mixed precision (GMRES-IR)
**Meaning:** Refining solutions computed via low-precision factorisations using high-precision residuals.
**Usage:** "GMRES-IR exploits tensor-core FP16 factorisations safely."
**Related:** mixed precision, LU factorisation, iterative refinement, residual

### precision vs accuracy (precision/accuracy distinction)
**Meaning:** Precision is representational resolution/repeatability; accuracy is closeness to the true value.
**Usage:** "Printing twelve digits is precision about a possibly inaccurate answer."
**Related:** round-off error, truncation error, conditioning, error analysis

### significant figures / decimal digits
**Meaning:** Digits reliably represented: ~7 for FP32, ~15-16 for FP64.
**Usage:** "Claiming nine significant figures from a float solve overreached."
**Related:** single vs double precision, machine epsilon, reporting accuracy

### FLOPS (floating-point operations per second)
**Meaning:** Throughput metric counting floating-point operations; peak versus achieved distinguishes efficiency.
**Usage:** "We sustained 70% of peak FLOPS on the dense kernel."
**Related:** GFLOPS/TFLOPS, roofline model, GEMM, performance metrics

### peak FLOPS (theoretical peak, Rpeak)
**Meaning:** Maximum achievable flops from clock × units × flops per cycle, rarely sustained in practice.
**Usage:** "Peak FLOPS marketing numbers assume FMA on every unit, every cycle."
**Related:** FLOPS, sustained performance, FMA, roofline model

### sustained performance (achieved GFLOPS, HPCG vs HPL)
**Meaning:** Real measured throughput on representative kernels; LINPACK (HPL) far exceeds memory-bound HPCG.
**Usage:** "HPL hits 90% peak; HPCG's 3% reveals the machine's memory reality."
**Related:** FLOPS, roofline model, memory bandwidth, benchmark suites

### FMA (fused multiply-add)
**Meaning:** Hardware computing a*b+c with single rounding, counting as two flops and improving accuracy.
**Usage:** "FMA contraction changed results in the last ulp: and doubled flops per instruction."
**Related:** FLOPS, peak FLOPS, vectorisation, compiler optimisation

### TOPS (tera operations per second, int/low-precision throughput)
**Meaning:** Integer/low-precision operation throughput for accelerators, the AI-era FLOPS analogue.
**Usage:** "The card advertises 900 TOPS in FP8; our FP64 path sees a fraction."
**Related:** FLOPS, FP8, tensor cores, half precision

### memory bandwidth (stream bandwidth, GB/s)
**Meaning:** Rate data moves between memory and processors, capping bandwidth-bound kernels.
**Usage:** "STREAM bandwidth, not peak flops, predicts our stencil runtime."
**Related:** roofline model, STREAM benchmark, cache, data movement

### memory-bound vs compute-bound
**Meaning:** Kernels limited by data-delivery bandwidth versus arithmetic throughput.
**Usage:** "The matvec is memory-bound; raising flops changes nothing."
**Related:** roofline model, memory bandwidth, arithmetic intensity, SpMV

### arithmetic intensity (operational intensity, flops/byte)
**Meaning:** Floating-point operations per byte moved, positioning kernels on the roofline.
**Usage:** "Raise arithmetic intensity by blocking before buying faster processors."
**Related:** roofline model, cache blocking, memory-bound vs compute-bound, GEMM

### roofline model
**Meaning:** A plot of attainable performance versus arithmetic intensity, bounded by peak flops and bandwidth.
**Usage:** "Place the kernel on the roofline chart before optimising blindly."
**Related:** arithmetic intensity, memory bandwidth, FLOPS, cache blocking

### ridge point (roofline ridge)
**Meaning:** The intensity where compute and bandwidth ceilings meet, separating kernel regimes.
**Usage:** "Our intensity sits left of the ridge, so bandwidth work pays first."
**Related:** roofline model, arithmetic intensity, peak FLOPS

### cache blocking (tiling, loop tiling)
**Meaning:** Partitioning loops so working sets fit cache levels, reusing data while resident.
**Usage:** "Cache blocking to L2-resident tiles tripled the stencil throughput."
**Related:** arithmetic intensity, cache hierarchy, GEMM, register blocking

### register blocking
**Meaning:** Holding a tile in registers across operations to maximise reuse per load.
**Usage:** "Register blocking 8×8 in the microkernel is where GEMM approaches peak."
**Related:** cache blocking, GEMM, microkernel, vectorisation

### cache hierarchy (L1/L2/L3, levels of cache)
**Meaning:** CPU caches of increasing size/latency above main memory, structuring locality strategies.
**Usage:** "Tune blocking to the L3 size; the L1 tiling follows automatically."
**Related:** cache blocking, memory hierarchy, latency, NUMA awareness

### latency (memory latency, cache miss penalty)
**Meaning:** Time delay for a load to return, hidden by prefetching, parallelism, and out-of-order execution.
**Usage:** "Random-access latency, not bandwidth, throttles the graph kernel."
**Related:** cache hierarchy, memory-bound vs compute-bound, prefetching, occupancy

### prefetching (hardware/software prefetch)
**Meaning:** Loading data ahead of use to hide memory latency.
**Usage:** "Software prefetching the next row hid most of the miss penalty."
**Related:** latency, cache hierarchy, memory bandwidth, streaming

### data layout / array-of-structs vs struct-of-arrays (AoS/SoA)
**Meaning:** Interleaved object fields versus separate field arrays; SoA vectorises and streams better.
**Usage:** "Switching to struct-of-arrays let the compiler vectorise cleanly."
**Related:** vectorisation, memory bandwidth, AoS, cache blocking

### stride / strided access (non-contiguous access)
**Meaning:** Access frequency pattern; unit stride streams, large strides waste cache lines.
**Usage:** "A stride-8 access threw away seven eighths of every cache line."
**Related:** cache hierarchy, coalescing, memory bandwidth, data layout

### memory coalescing (GPU coalesced access)
**Meaning:** Adjacent GPU threads accessing adjacent addresses so transactions merge into few lines.
**Usage:** "Reorder the thread mapping until memory coalescing is perfect."
**Related:** GPU kernels, warp, stride, cache hierarchy

### tensor cores (matrix cores, HMMA)
**Meaning:** Hardware units doing low-precision matrix multiply-accumulate at multiples of FP32 rates.
**Usage:** "Tensor cores made mixed-precision GEMM four times faster than CUDA cores."
**Related:** half precision, FP8, mixed precision, GEMM

### vector units / SIMD width (AVX lanes)
**Meaning:** Width of vector registers determining doubles processed per instruction.
**Usage:** "512-bit vectors process eight doubles per FMA; width is peak FLOPS multiplier."
**Related:** SIMD, vectorisation, FLOPS, peak FLOPS

### core uncore / memory controllers (socket performance limits)
**Meaning:** Socket-level structures (memory controllers, interconnect rings) bounding delivered bandwidth.
**Usage:** "Uncore frequencies capped socket bandwidth below the DIMM spec."
**Related:** memory bandwidth, NUMA awareness, cache hierarchy

### NUMA bandwidth penalty (remote memory access cost)
**Meaning:** Slower, contended access to memory attached to other sockets.
**Usage:** "Remote NUMA traffic halved effective bandwidth on the four-socket runs."
**Related:** NUMA awareness, first-touch policy, memory bandwidth, thread pinning

### false sharing / cache-line ping-pong
**Meaning:** Cache lines bouncing between cores as threads modify adjacent data.
**Usage:** "Padding the counters ended the ping-pong and recovered 40%."
**Related:** cache hierarchy, false sharing, OpenMP, cache line

### cache-line size (64-byte line, sector)
**Meaning:** Granularity of cache/memory transfers, dictating padding and layout choices.
**Usage:** "Align arrays to cache-line boundaries to avoid split transactions."
**Related:** cache blocking, false sharing, stride, data layout

### TLB (translation lookaside buffer) pressure
**Meaning:** Virtual-to-physical translation caching; large pages relieve TLB misses on huge arrays.
**Usage:** "Huge pages cured the TLB thrashing on the 100 GB field arrays."
**Related:** page size, huge pages, memory bandwidth, latency

### huge pages (2 MB / 1 GB pages)
**Meaning:** Large memory pages reducing TLB pressure and page-table overhead.
**Usage:** "Transparent huge pages sped the sparse solver noticeably."
**Related:** TLB pressure, memory bandwidth, latency, page faults

### page faults / first-touch costs
**Meaning:** Costs when pages are first mapped/populated, visible at allocation-heavy starts.
**Usage:** "First-touch page faults dominated the short benchmark runs."
**Related:** NUMA first-touch, huge pages, allocation policy, warm-up

### allocation overhead (malloc costs, arena)
**Meaning:** Repeated dynamic allocation costs versus preallocated workspaces/arenas.
**Usage:** "Preallocating one arena removed allocation churn from the time loop."
**Related:** memory management, performance, caching allocator, workspace reuse

### workspace reuse (scratch buffers, preallocation)
**Meaning:** Reusing buffers across iterations/steps instead of reallocating/fresh zeros.
**Usage:** "Workspace reuse halved the setup cost per time step."
**Related:** allocation overhead, cache behaviour, time stepping

### I/O bandwidth vs compute time (I/O-bound runs)
**Meaning:** Runs whose wall time is dominated by checkpoint/output writes rather than arithmetic.
**Usage:** "Async checkpointing turned an I/O-bound run compute-bound."
**Related:** memory bandwidth, checkpointing, parallel I/O, asynchronous I/O

### asynchronous I/O (non-blocking output)
**Meaning:** Output writing overlapped with computation via separate threads/nodes.
**Usage:** "Asynchronous I/O overlapped the 2 TB writes with the next steps."
**Related:** non-blocking communication, I/O forwarding, checkpointing, overlap

### checkpoint cost / restart cost
**Meaning:** Time and storage to write/restore full state, traded against fault-tolerance needs.
**Usage:** "Checkpoint cost every step was 30% overhead; every hundred steps is saner."
**Related:** checkpointing, restart, HDF5, fault tolerance

### profiling (performance profiling)
**Meaning:** Measuring where time goes (sampling, instrumentation) before optimising.
**Usage:** "Profile first: the hotspot was the gather, not the maths kernel."
**Related:** perf counters, tracing, optimisation, bottlenecks

### hardware performance counters (PMU events)
**Meaning:** CPU counters measuring cache misses, flops, stalls per instruction class.
**Usage:** "PMU counters proved the kernel was latency-bound, not bandwidth-bound."
**Related:** profiling, roofline model, cache hierarchy, stalls

### instruction throughput / IPC (instructions per cycle)
**Meaning:** Average instructions retired per cycle, revealing stalls and issue limits.
**Usage:** "IPC of 0.4 on the sparse kernel screams memory stalls."
**Related:** performance counters, latency, superscalar execution, stalls

### warp divergence (GPU branch divergence)
**Meaning:** Warp threads taking different branches, serialising execution paths.
**Usage:** "Warp divergence on the boundary branch cost half the kernel."
**Related:** warp, GPU kernels, occupancy, predication

### occupancy vs bandwidth (GPU tuning trade-off)
**Meaning:** Trading active warps against shared/register resources to balance latency hiding and data reuse.
**Usage:** "Raise occupancy only until bandwidth saturates; past that it hurts."
**Related:** occupancy, roofline model, register blocking, memory bandwidth

### register pressure / spilling
**Meaning:** Excess register demand forcing local-memory spills, killing occupancy and speed.
**Usage:** "Register spilling to local memory explained the slow high-occupancy variant."
**Related:** occupancy, register blocking, compiler optimisation, GPU kernels

### shared-memory bank conflicts (GPU)
**Meaning:** Collisions when threads access the same shared-memory bank simultaneously.
**Usage:** "Padding the tile by one removed shared-memory bank conflicts."
**Related:** GPU kernels, warp, cache blocking, tiling

### instruction cache / loop unrolling effects
**Meaning:** Code size and unrolling interacting with instruction caches and branch predictors.
**Usage:** "Aggressive unrolling blew the instruction cache and slowed everything."
**Related:** cache hierarchy, loop unrolling, compiler optimisation, IPC

### loop unrolling (manual/software pipelining)
**Meaning:** Replicating loop bodies to expose parallelism, reduce overhead, and aid scheduling.
**Usage:** "Unrolling by four hid the FMA latency in the inner loop."
**Related:** vectorisation, instruction scheduling, software pipelining

### loop interchange / fusion / fission
**Meaning:** Loop transformations reordering, merging, or splitting nests for locality and parallelism.
**Usage:** "Loop fusion kept the field in cache between its two uses."
**Related:** cache blocking, vectorisation, data locality, compiler transforms

### data locality (temporal/spatial locality)
**Meaning:** Reusing data soon (temporal) or nearby (spatial) to exploit caches.
**Usage:** "Data locality, not flops, is the whole game on modern sockets."
**Related:** cache hierarchy, cache blocking, stride, prefetching

### working set (resident data footprint)
**Meaning:** Data actively touched in a phase, whose cache residency determines speed.
**Usage:** "Shrink the working set below L3 and the kernel flies."
**Related:** cache blocking, locality, memory footprint, tiling

### footprint (memory footprint)
**Meaning:** Total memory a program/data structure occupies, distinct from the hot working set.
**Usage:** "Footprint, not working set, set the node-count floor for the mesh."
**Related:** working set, memory request, allocation, cache hierarchy

### STREAM benchmark (memory bandwidth triad)
**Meaning:** Kernels measuring sustainable memory bandwidth (copy/scale/add/triad).
**Usage:** "quote STREAM bandwidth, not vendor spec, in the roofline."
**Related:** memory bandwidth, roofline model, benchmarks, sustained performance

### HPL / HPCG benchmarks (LINPACK vs conjugate gradient)
**Meaning:** Dense (HPL) and sparse/memory-bound (HPCG) benchmarks bracketing machine capability.
**Usage:** "HPCG at 2% of HPL told us the sparse solver would crawl."
**Related:** sustained performance, FLOPS, benchmarks, roofline model

### TOP500 / Green500 (ranking lists)
**Meaning:** Rankings by HPL flops (TOP500) and flops/watt (Green500).
**Usage:** "Green500 rankings exposed how misleading HPL figures can be."
**Related:** HPL, FLOPS, energy efficiency, benchmarks

### flops per watt (energy efficiency)
**Meaning:** Performance per unit power, central to exascale and datacentre cost.
**Usage:** "Flops per watt doubled with the low-precision path enabled."
**Related:** TOP500, power capping, energy-aware scheduling, sustained performance

### power capping / DVFS (frequency scaling)
**Meaning:** Limiting power/clock (dynamic voltage/frequency scaling) trading speed for energy/thermal envelopes.
**Usage:** "Power capping throttled sustained flops 15% below the boost-clock peak."
**Related:** flops per watt, peak FLOPS, thermal throttling, sustained performance

### thermal throttling (clock throttling)
**Meaning:** Clock reductions when devices overheat, silently lowering sustained performance.
**Usage:** "Thermal throttling after five minutes explains the benchmark decay curve."
**Related:** power capping, sustained performance, DVFS, monitoring

### turbo boost variability (boost clocks)
**Meaning:** Opportunistic frequency increases varying with load, temperature, and power budget.
**Usage:** "Turbo variability made short benchmarks unrepeatable until clocks locked."
**Related:** thermal throttling, DVFS, benchmarking methodology, sustained performance

### reproducibility of performance (timing noise)
**Meaning:** Run-to-run timing variation from clocks, neighbours, and system noise.
**Usage:** "Report median timings; single-run numbers on shared fabrics lie."
**Related:** benchmarking methodology, warm-up, noise, sustained performance

### warm-up (benchmark warm-up, JIT/cache warming)
**Meaning:** Discarding initial iterations where caches, clocks, pages, and JITs settle.
**Usage:** "Warm-up lapses hid in our first timing and inflated the speedup claim."
**Related:** reproducibility of performance, first-touch, page faults, benchmarking

### benchmarking methodology (rigorous timing practice)
**Meaning:** Repeat counts, medians, isolation, and reporting of problem sizes for credible speed claims.
**Usage:** "Benchmarking methodology standards now require problem sizes with every GFLOPS figure."
**Related:** warm-up, reproducibility, roofline model, sustained performance

### scaling of memory traffic (reuse distance)
**Meaning:** How far apart reuses occur, determining which cache level can capture them.
**Usage:** "Reuse distance exceeded L3, so DRAM traffic dominated despite blocking."
**Related:** cache blocking, working set, locality, memory bandwidth

### bandwidth-delay product (in-flight bytes for latency hiding)
**Meaning:** Bytes that must be in flight to saturate a link/memory system given its latency.
**Usage:** "Little's law via the bandwidth-delay product sized our prefetch distance."
**Related:** latency, prefetching, occupancy, memory bandwidth

### Little's law (concurrency = throughput × latency)
**Meaning:** Required concurrency to sustain throughput at given latency, guiding occupancy/prefetch tuning.
**Usage:** "Apply Little's law: parallelism needed equals bandwidth times latency."
**Related:** bandwidth-delay product, latency hiding, occupancy, prefetching

### data movement cost (energy/time of movement)
**Meaning:** The dominant cost in modern systems is moving data, not arithmetic on it.
**Usage:** "Data movement cost dwarfs flop cost: fuse kernels to keep data resident."
**Related:** memory bandwidth, kernel fusion, locality, roofline model

### kernel fusion (operator fusion)
**Meaning:** Merging operations into one pass to avoid materialising intermediates in memory.
**Usage:** "Kernel fusion of scale-add-activate cut memory traffic fourfold."
**Related:** data movement cost, loop fusion, GPU kernels, memory bandwidth

### in-place algorithms (in-place operations)
**Meaning:** Computations reusing operand storage, saving footprint and traffic.
**Usage:** "In-place transpose halved the workspace for the field rotation."
**Related:** workspace reuse, memory footprint, algorithms, allocation overhead

### compression (lossy/lossless data compression)
**Meaning:** Reducing storage/transfer volume by exploiting redundancy, lossless or error-bounded lossy.
**Usage:** "Error-bounded compression shrank checkpoints eightfold at 10^-6 accuracy."
**Related:** data movement cost, scientific-data formats, quantisation, checkpoints

### quantisation (low-precision storage, error-bounded compression)
**Meaning:** Storing values in fewer bits with controlled error for bandwidth/storage gains.
**Usage:** "Per-block quantisation brought the checkpoint under the I/O budget."
**Related:** FP8, compression, mixed precision, error-bounded lossy compression

### error-bounded lossy compression (SZ/ZFP concepts)
**Meaning:** Compressors guaranteeing pointwise error bounds while shrinking scientific data substantially.
**Usage:** "Error-bounded lossy compression at 10^-5 passed the analysis tolerance."
**Related:** quantisation, compression, checkpoints, scientific-data formats
