# Performance & Optimization

Terms for measuring, hunting and fixing cost. Every claim here should be backed by a measurement on a representative workload.

### latency
**Meaning:** The time for one operation to complete, from start to finish. Report distributions, not averages; the average hides the experience of unlucky users.
**Usage:** "Latency is fine at the median and bad at the tail, so the problem is variability, not slowness."
**Related:** p99, tail latency, duration, throughput

### throughput
**Meaning:** The amount of work a system handles per unit time under a given load. A system can have high throughput and poor latency when it batches too aggressively.
**Usage:** "Throughput doubles with batching but p99 triples, which trade is fine only for the background job."
**Related:** rates, saturation, latency, work conservation

### percentile (p50, p95, p99, p999)
**Meaning:** The threshold below which a given fraction of observed values fall. Tail percentiles reveal the slow minority, which is often distinct from the median.
**Usage:** "We measure p99 per endpoint; the p99 for writes is four times the p50."
**Related:** tail latency, latency distribution, histogram, SLA

### tail latency
**Meaning:** The slow tail of a latency distribution, commonly p99 and beyond. At scale the tail is what most users hit because each session makes many calls.
**Usage:** "One slow dependency controls the tail latency because every page fans out to six services."
**Related:** percentile, straggler, fan-out, hedged request

### duration (wall time, elapsed time)
**Meaning:** Real-world elapsed time, as opposed to CPU time. It includes waiting on I/O and locks, which is why CPU profiles often miss the slow path.
**Usage:** "CPU is low and duration is high: it's waiting, not computing."
**Related:** CPU time, blocking, latency

### CPU time (user time, system time)
**Meaning:** Processor time consumed by user code or by the kernel on its behalf. High system time with low user time points to I/O or system call overhead.
**Usage:** "System time doubled after the change: we're making far too many small calls."
**Related:** duration, system call, profiling, context switch

### hot path
**Meaning:** The small fraction of code responsible for most execution cost. Optimization belongs here first; elsewhere it adds complexity for nothing.
**Usage:** "Profile first: this code looks urgent but isn't on the hot path."
**Related:** profiler, cold start, Amdahl's law, overhead

### hot loop
**Meaning:** A loop executed often enough that per-iteration cost dominates a profile. The unit of optimization is one iteration, not the whole function.
**Usage:** "Move the allocation out of the hot loop; the constructor is the entire cost."
**Related:** hot path, loop unrolling, inlining, allocation

### cold start
**Meaning:** The cost of first use before caches, JIT compilation and connections are warm. Often the cause of an early spike that benchmarks miss.
**Usage:** "Cold start skews the first minute after rollout, so the benchmark must include it."
**Related:** warm-up, JIT, cache hit, baseline

### warm-up
**Meaning:** Exercising code or caches before measurement or before taking traffic. Realistic warm-up duration depends on the steady state being measured.
**Usage:** "Warm up the JIT for thirty seconds or you will mostly be measuring compilation."
**Related:** cold start, steady state, baseline, benchmark

### steady state
**Meaning:** The behaviour a system settles into after start-up transients end. Report steady-state cost separately from warm-up cost.
**Usage:** "After warm-up the pool reaches a steady state and allocation rate goes flat."
**Related:** warm-up, baseline, cache hit

### baseline (performance baseline)
**Meaning:** The recorded measurement against which a change is judged, with workload and configuration fixed. Without it, "faster" is an opinion.
**Usage:** "Commit the baseline numbers first, then optimize against them."
**Related:** benchmark, regression, A/B comparison, noise floor

### microbenchmark
**Meaning:** A benchmark of a very small unit of code, used to answer a narrow question. Easy to write, easy to get wrong through dead-code elimination or unrealistic inputs.
**Usage:** "The microbenchmark says the new method is free, but in the full path it isn't called the same way."
**Related:** benchmark harness, dead code elimination, warm-up, overhead

### benchmark harness
**Meaning:** The code that runs the workload, controls warm-up and collects results so measurements are repeatable and comparable.
**Usage:** "Put the timing in the harness; printf timing inside the function perturbs what it measures."
**Related:** microbenchmark, observer effect, baseline, statistical rigour

### noise floor
**Meaning:** The level of measurement variation below which no improvement can be claimed. If the change is smaller than the noise, more runs are needed.
**Usage:** "Your 2 percent gain is inside the noise floor on this shared host."
**Related:** variance, confidence interval, baseline

### regression (performance regression)
**Meaning:** A change that makes steady-state behaviour worse relative to the baseline. Should block merge on critical paths just like a test failure.
**Usage:** "This adds 12 percent to p99, that's a regression unless there's a reason."
**Related:** baseline, budget, A/B comparison, gate

### A/B performance comparison
**Meaning:** Comparing two builds against the same workload at the same time, ideally with multiple repetitions. It separates the change from environmental drift.
**Usage:** "Run A and B alternately, not one hour apart, or you're measuring the afternoon."
**Related:** baseline, control group, noise floor

### profiling
**Meaning:** Measuring where cost goes, by sampling stacks, instrumenting functions or tracing allocations. The first step of any optimization, never an afterthought.
**Usage:** "Profile the failing path under realistic load before rewriting anything."
**Related:** hot path, sampling profiler, instrumentation, flame graph

### sampling profiler
**Meaning:** A profiler that periodically records the current stack, giving a statistical picture without instrumenting every call. Cheaper and closer to production than instrumentation.
**Usage:** "Use a sampling profiler in production; an instrumented run changes the behaviour too much."
**Related:** profiler, call stack, observer effect, flame graph

### instrumentation profiler
**Meaning:** A profiler that inserts measurements into the program for exact counts of calls and time. High resolution, high overhead.
**Usage:** "Instrumentation makes the slow function look slower and everything around it faster."
**Related:** sampling profiler, observer effect, tracing

### flame graph (flame chart)
**Meaning:** A visualization where width represents cost in sampled stacks, letting you spot a wide plateau of self time or a deep chain of overheads. Shows shape, not just a ranked list.
**Related:** sampling profiler, self time, inclusive time

### self time (exclusive time)
**Meaning:** Time spent inside a function excluding its callees. The standard way to find a function that is itself expensive, not just calling expensive code.
**Usage:** "Self time is all in one string-formatting function, everything else is trivial."
**Related:** inclusive time, flame graph, hot path

### inclusive time (total time)
**Meaning:** Time in a function including everything it calls. Useful for finding which entry point dominates, less useful for choosing a fix.
**Usage:** "The request handler has the highest inclusive time, which tells us nothing about where to optimize."
**Related:** self time, call tree, profiler

### allocation rate
**Meaning:** How much memory a system allocates per operation or per second. High rates force garbage collector work even when nothing leaks.
**Usage:** "Allocation rate is three gigabytes per second, so GC pauses are inevitable."
**Related:** garbage collection, allocation, hot path, pooling

### garbage collection (GC, collector)
**Meaning:** Automatic reclamation of unreachable memory. Pauses and CPU cost scale with allocation pressure and live set size.
**Usage:** "The pauses line up with full collections: shrink the live set before tuning GC flags."
**Related:** allocation rate, live set, heap profile, pause

### live set
**Meaning:** The memory actually still reachable at a given time, not just allocated. It determines how much work a full collection must do.
**Usage:** "The live set grows after each import and never shrinks."
**Related:** memory leak, garbage collection, heap profile

### heap profile (allocation profile)
**Meaning:** A snapshot of live allocations and where they came from, the first place to look when memory grows. It separates remembered caches from real leaks.
**Related:** live set, allocation rate, memory leak

### overhead (per-call overhead)
**Meaning:** Constant cost added by the machinery around the work rather than the work itself. Per-call overhead dominates when units of work are small.
**Usage:** "The function is fast; the serialization around it is the overhead."
**Related:** hot path, fixed cost, batching, amortization

### batching (amortization)
**Meaning:** Grouping small units of work so a fixed cost is paid once across many of them. Usually the fastest way to cut overhead, at the price of extra latency.
**Usage:** "Batch the row writes; the per-row transaction cost was dominating."
**Related:** throughput,per-call overhead, latency, write aggregation

### amortized cost
**Meaning:** The average cost of an operation over a sequence, including occasional expensive work. An operation can be amortized constant and still have rare slow cases.
**Usage:** "Resizing the table is amortized constant time, but a single insertion can spike."
**Related:** tail latency, batching, worst case

### fixed cost
**Meaning:** A constant term independent of workload size, such as a setup or a serialization header. It vanishes at scale but dominates small operations.
**Usage:** "The request is fast at ten thousand items and slow at ten: the fixed cost is the whole story."
**Related:** overhead, batching, scalability

### cache (caching layer)
**Meaning:** Stored results used to avoid recomputing or refetching. A cache trades consistency and invalidation complexity for latency and load reduction.
**Usage:** "Cache the lookup per request; it's called twenty times with the same key."
**Related:** cache hit, cache invalidation, memoization, TTL

### cache hit / miss
**Meaning:** Whether a lookup found a stored value or had to recompute. Hit rate is the key cache metric and must follow the real access pattern, not a synthetic one.
**Usage:** "The hit rate dropped after we added more keys than the cache can hold."
**Related:** hit rate, cache capacity, eviction, cache

### hit rate (cache ratio)
**Meaning:** The fraction of lookups served from cache. A low hit rate can mean the cache is too small, too short-lived or keyed badly.
**Usage:** "A 30 percent hit rate is just extra latency: turn it off or fix the keying."
**Related:** cache hit, eviction, cache warming

### cache invalidation (staleness)
**Meaning:** Removing or refreshing a stored value when its source changes. Wrong invalidation causes wrong answers, which is worse than slow answers.
**Usage:** "The value stays stale for a minute because nothing invalidates it on write."
**Related:** TTL, staleness, consistency, write-through

### TTL (time to live, expiration)
**Meaning:** A fixed lifetime after which a cached value is no longer served. A blunt staleness bound, and a thundering herd risk if all entries expire together.
**Usage:** "Use a short TTL plus jitter, otherwise every instance refreshes at the same second."
**Related:** jitter, staleness, cache invalidation, thundering herd

### jitter
**Meaning:** Small random variation applied to scheduling, expiry or retry timing to avoid synchronized peaks across many participants.
**Usage:** "Add jitter to the retry backoff or every client retries in the same millisecond."
**Related:** thundering herd, backoff, TTL

### thundering herd (cache stampede, dogpile)
**Meaning:** Many clients or instances all refreshing the same expensive value at once, often when a shared cache entry expires. Prevented by single-flight loading and jittered expiry.
**Usage:** "That spike at the top of the hour is a thundering herd: nobody locked the refresh."
**Related:** TTL, jitter, single flight, request coalescing

### single flight (request coalescing)
**Meaning:** Collapsing concurrent identical in-flight lookups into one shared computation. Cheaper than caching to disk and simpler than distributed locks.
**Usage:** "Wrap the refresh in single flight; five hundred requests were recomputing the same thing."
**Related:** thundering herd, deduplication, memoization

### memoization
**Meaning:** Storing results of a deterministic function keyed on its inputs. Correct only when the function really is deterministic over the relevant state.
**Usage:** "Memoize per input, not per object identity: the same value comes back as a new object."
**Related:** cache, pure function, keying, single flight

### cache warming (preloading)
**Meaning:** Loading likely-needed data into cache before traffic arrives, instead of letting the first users pay cold-start costs.
**Usage:** "Warm the popular IDs after deploy so the cold-start errors stop."
**Related:** cold start, cache hit, precomputation

### eviction (LRU, LFU)
**Meaning:** Discarding entries to stay within capacity. LRU keeps recently used entries, LFU keeps frequently used ones; neither fits every workload.
**Usage:** "With LRU, one large scan pushes out all the hot entries."
**Related:** cache capacity, scan resistance, cache hit, TTL

### polluting the cache (scan pollution)
**Meaning:** Filling a cache with one-off data that evicts useful entries. Scans and admin exports are the usual cause.
**Usage:** "The nightly export pollutes the cache and morning traffic runs cold."
**Related:** eviction, hit rate, capacity, scan resistance

### backpressure
**Meaning:** Propagating a consumer's inability to keep up back to the producer, instead of letting queues grow without bound. The mechanism that prevents overload becoming outage.
**Usage:** "Without backpressure the queue grows until the process runs out of memory and dies."
**Related:** bounded queue, flow control, saturation, load shedding

### flow control
**Meaning:** Regulating how much data a sender may have outstanding, often using windows, credits or watermarks. Backpressure is the effect; flow control is the protocol.
**Usage:** "Raise the flow control window only if the consumer is actually the bottleneck."
**Related:** backpressure, window, buffer, watermark

### bounded queue
**Meaning:** A queue with a fixed capacity that either blocks producers, drops or rejects new work. An unbounded queue is not backpressure; it is deferred OOM.
**Usage:** "Make the queue bounded and log a drop counter, otherwise latency is silently traded for memory."
**Related:** backpressure, load shedding, capacity, OOM

### load shedding (shed load)
**Meaning:** Declining work deliberately under overload to keep the system responsive. Shed the right work early rather than timing out everything late.
**Usage:** "At 90 percent saturation shed optional analytics first, never the checkout path."
**Related:** backpressure, overload, degradation, priority

### graceful degradation
**Meaning:** Losing non-essential functionality under stress while preserving the critical path. An explicit design choice, not something to hope happens.
**Usage:** "During the incident disable recommendations but keep search and checkout."
**Related:** load shedding, fail fast, fallback, circuit breaker

### overload
**Meaning:** Demand exceeding capacity, so work queues and latency rise. Without a control loop, overload becomes a collapse of throughput rather than a slowdown.
**Usage:** "We're in overload: increasing the timeout only makes it worse."
**Related:** saturation, backpressure, congestion collapse, load shedding

### congestion collapse
**Meaning:** The state where retries and queueing consume the capacity that should be doing useful work, so throughput drops as load rises. The fix is shedding earlier and retrying less.
**Usage:** "The retry storm drove us into congestion collapse; everything was retrying everything."
**Related:** overload, retry storm, backpressure, work conservation

### saturation
**Meaning:** A resource running at its usable maximum, so additional work queues rather than speeds up. Queueing latency is the early signal.
**Usage:** "The CPU isn't the bottleneck; the connection pool is saturated."
**Related:** bottleneck, backpressure, headroom, queueing delay

### headroom
**Meaning:** Spare capacity left for bursts and failures. Sizing to average load with no headroom makes normal variance look like an incident.
**Usage:** "Size for losing an availability zone with 20 percent headroom left."
**Related:** saturation, capacity planning, tail latency, overload

### bottleneck
**Meaning:** The resource that currently limits overall performance. Optimizing anything else changes little until the real bottleneck is fixed.
**Usage:** "You're optimizing the parser but the bottleneck is one database round trip."
**Related:** saturation, Amdahl's law, hot path, constraint

### Amdahl's law
**Meaning:** Overall speedup is bounded by the fraction of time actually improved, no matter how fast that part becomes. The reason optimizing a cold path achieves nothing.
**Usage:** "Even an infinitely fast cache only helps the 20 percent that hits the cache: Amdahl's law."
**Related:** bottleneck, speedup, hot path, diminishing returns

### speedup
**Meaning:** Baseline time divided by new time, usually reported alongside the workload. A speedup claim without the baseline and workload is not a result.
**Usage:** "It's a 1.3x speedup on the 10-kilobyte payload, not on the 1-megabyte one."
**Related:** baseline, latency, regression, microbenchmark

### worst-case latency
**Meaning:** The maximum observed or provable delay, not the high percentile. Safety and real-time work cares about worst case, not p99.
**Usage:** "For the control loop I need worst-case, not p99; a one-in-a-thousand stall is too frequent."
**Related:** tail latency, real-time, deadline, amortized cost

### tail work (straggler)
**Meaning:** The few slow units that set the completion time of a batch or a parallel job. Tail completion time is often a straggler problem, not an average-work problem.
**Usage:** "One shard takes four times longer than the rest, so the job's tail time is all straggler."
**Related:** skew, fan-out, barrier, hung task

### hedged request (hedging)
**Meaning:** Issuing a duplicate request after a delay and using whichever response arrives first. Reduces tail latency at the cost of extra load and coordination.
**Usage:** "Hedge only reads, and cancel the loser, or the duplicate work becomes its own overload."
**Related:** tail latency, retry, fan-out, idempotency

### fan-out (scatter-gather)
**Meaning:** One request triggering many downstream calls, so its latency is the maximum of the slowest branches. Tail latency is heavily amplified by fan-out.
**Usage:** "Fan-out is 50 per request, so a one-in-a-thousand slow call is in every other page."
**Related:** tail latency, barrier, partial failure, scatter-gather

### partial failure
**Meaning:** A subset of parallel operations failing while others succeed. Handling it well is often harder than handling a clean total failure.
**Usage:** "If three of four shards succeed the UI must render partial results, not an error."
**Related:** fan-out, timeout, degraded mode, success criteria

### connection pooling
**Meaning:** Reusing connections instead of creating one per operation. Pool exhaustion is a common, invisible bottleneck and must be metered.
**Usage:** "The request spends most of its time waiting for a pooled connection, not talking to the database."
**Related:** saturation, exhaustion, latency, keepalive

### exhaustion (pool exhaustion)
**Meaning:** Going out of a bounded resource because allocations are not released or concurrency is too high. Symptoms look like a hang and show up as waits rather than errors.
**Usage:** "Check pool exhaustion before blaming the downstream service."
**Related:** backpressure, saturation, leak, connection pool

### context switch
**Meaning:** The kernel changing which thread runs, saving and restoring CPU state. Frequent switches show up as system time and poor cache locality.
**Usage:** "We have more switches than useful work; reduce thread count and stop waking on every byte."
**Related:** CPU time, scheduling, cache locality, syscall

### false sharing
**Meaning:** Independent values belonging to different threads occupying one cache line, so writes on one thread invalidate the line on others. A common reason parallel code scales worse than expected.
**Usage:** "The per-thread counters false-share a cache line; pad or align them."
**Related:** cache line, cache locality, memory bandwidth, contention

### cache locality
**Meaning:** Keeping data accessed together physically near in memory and reusing it while it is still cached. Data layout often matters more than algorithmic complexity.
**Usage:** "This layout makes every access a fresh cache miss; iterate by rows, not by columns."
**Related:** false sharing, cache line, prefetch, hot loop

### prefetching
**Meaning:** Loading data or instructions before the consuming code reaches them, hiding memory latency when the access pattern is predictable.
**Usage:** "A software prefetch a few iterations ahead hides most of the miss cost."
**Related:** cache locality, memory latency, hot loop, pipelining

### memory bandwidth (bandwidth-bound)
**Meaning:** The ceiling on data movement to and from memory, sometimes the real limit even with idle CPU cores. Arithmetic-bound loops look different from bandwidth-bound ones.
**Usage:** "Adding threads doesn't help; we're already at the memory bandwidth limit."
**Related:** saturation, compute-bound, vectorization, cache locality

### compute-bound (CPU-bound)
**Meaning:** Limited by arithmetic and execution resources, not by memory or I/O. Adding parallelism or vectorizing helps only if the work really is compute-bound.
**Related:** memory bandwidth, I/O bound, saturation

### memory bandwidth (bandwidth-bound)
**Meaning:** The ceiling on data movement to and from memory, sometimes the real limit even with idle CPU cores. Arithmetic-bound loops look different from bandwidth-bound ones.
**Usage:** "Adding threads doesn't help; we're already at the memory bandwidth limit."
**Related:** saturation, compute-bound, vectorization, cache locality

### compute-bound (CPU-bound)
**Meaning:** Limited by arithmetic and execution resources, not by memory or I/O. Adding parallelism or vectorizing helps only if the work really is compute-bound.
**Related:** memory bandwidth, I/O bound, saturation

### I/O bound
**Meaning:** Limited by waiting on disks, networks or other devices. More CPU is irrelevant; batching, pipelining and concurrency are the remedies.
**Usage:** "It's I/O bound: adding cores won't touch the 400 milliseconds."
**Related:** CPU time, latency, concurrency, network round trip

### network round trip (RTT)
**Meaning:** One request-response cycle across a network, often the dominant cost of chatty code. Removing one round trip usually beats micro-optimizing the work on either side.
**Usage:** "One request makes twelve sequential round trips; batch them and the latency drops by an order of magnitude."
**Related:** chatty interface, pipelining, serialization, tail latency

### chatty interface
**Meaning:** A design that requires many small calls instead of a few larger ones. The cost is dominated by fixed per-call overhead and round trips.
**Usage:** "The client is too chatty; expose an endpoint that returns the whole page in one response."
**Related:** network round trip, fixed cost, request coalescing

### serialization cost
**Meaning:** The CPU and memory spent converting between in-memory structures and wire or storage formats. Often larger than the actual business logic in transport-heavy code.
**Usage:** "The serialization cost dominates the handler; measure it before touching the query."
**Related:** hot path, zero-copy, allocation rate, encoding

### zero-copy (buffer reuse)
**Meaning:** Avoiding intermediate copies by passing references or slices of buffers along the pipeline. One of the biggest wins in data-path optimization.
**Usage:** "The packet is copied four times; make the layers zero-copy and latency falls."
**Related:** serialization cost, buffer, allocation rate, slicing

### pipelining
**Meaning:** Overlapping stages of dependent operations so one stage works while another waits. Effective only if stages do not block each other more than necessary.
**Usage:** "Pipeline writes and reads and you'll hide most of the latency without more hardware."
**Related:** concurrency, network round trip, throughput, prefetching

### concurrency vs. parallelism
**Meaning:** Concurrency is managing multiple tasks; parallelism is executing them simultaneously. Concurrency hides waiting, parallelism increases compute capacity.
**Usage:** "It's a concurrency problem: the work is waiting, not starved of cores."
**Related:** I/O bound, thread pool, parallelism, work queue

### work stealing
**Meaning:** Idle workers taking queued work from busier ones to balance load. It keeps utilization up without a central scheduler bottleneck.
**Usage:** "Work stealing fixes the tail because one busy worker no longer holds every big chunk."
**Related:** tail work, task queue, contention, load balancing

### load imbalance
**Meaning:** Uneven distribution of work across resources that should be equivalent. Shows up as idle capacity beside saturation, and is usually cheaper to fix than scaling up.
**Usage:** "One partition holds 70 percent of the load, that's an imbalance problem, not a capacity one."
**Related:** saturation, hot spot, skew, tail work

### hot spot (hot key, hot partition)
**Meaning:** One key, partition or resource receiving a disproportionate share of traffic, limiting scaling no matter how much capacity is added elsewhere.
**Usage:** "A single hot celebrity account defeats the sharding; split that key first."
**Related:** load imbalance, partition key, contention, skew

### contention (lock contention)
**Meaning:** Time workers spend waiting on each other for a shared resource, rather than doing work. The classic limit on parallel speedup.
**Usage:** "The cores are idle and the profile is all contention on one global mutex."
**Related:** critical section, scalability, false sharing, bottleneck

### critical section
**Meaning:** The code region that must execute with mutual exclusion. Keep it short and free of blocking operations or it becomes the system bottleneck.
**Usage:** "You're doing I/O inside the critical section: that's why throughput collapsed."
**Related:** contention, mutex, backpressure, hot path

### scalability ceiling
**Meaning:** The point at which adding resources no longer improves performance, set by the remaining serial or contended parts. A design property, not a hardware property.
**Usage:** "This design has a scalability ceiling at eight workers because of the central log lock."
**Related:** Amdahl's law, contention, bottleneck, horizontal scaling

### profiling data (trace, profile)
**Meaning:** The captured evidence used to find cost, usually a stack sample profile or a timeline trace. Preserve the original artifact, not only a screenshot of the summary.
**Usage:** "Attach the raw profile with the benchmark, the summary screenshot is useless later."
**Related:** profiler, tracing, flame graph, reproduction

### tracing (execution trace, span)
**Meaning:** Timestamped events along an operation's path, used to see sequencing, waiting and parallelism. Where a profile shows aggregates, a trace shows one story.
**Usage:** "Get one trace of the slow request: the profile hides where it waits."
**Related:** profiler, span, correlation ID, timeline

### microsecond vs. millisecond clock
**Meaning:** Measuring with a clock whose resolution and monotonicity fit the magnitude measured. Sub-microsecond work measured with a millisecond clock gives meaningless results.
**Usage:** "Use a monotonic high-resolution timer, the wall clock jumps twice during this benchmark."
**Related:** monotonic clock, duration, baseline, measurement

### capacity planning
**Meaning:** Sizing resources for expected load with explicit headroom and failure scenarios. Done from measured saturation points, not from guessing a multiple of average load.
**Usage:** "Plan for losing one zone at peak and the batch still finishing within its window."
**Related:** headroom, saturation, bottleneck, SLO

### performance budget
**Meaning:** An explicit allowance per layer or per page, such as a latency or byte-size budget. It makes trade-offs visible early instead of as a last-minute crisis.
**Usage:** "This change eats half the rendering budget: tell me what it displaces."
**Related:** regression, acceptance criteria, SLO, quality gate

### optimization lock-in
**Meaning:** Code restructured for speed losing the flexibility needed for the next change or for the faster algorithm. Optimize after design, not instead of it.
**Usage:** "The fast paths are so entangled that changing the schema is now a rewrite."
**Related:** hot path, technical debt, premature optimization, profiling
