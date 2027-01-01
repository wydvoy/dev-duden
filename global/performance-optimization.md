# Performance & Optimization

Terms for measuring, hunting and fixing cost. Every claim here should be backed by a measurement on a representative workload.

### latency
**Meaning:** The time for one operation to complete, from start to finish. Report distributions, not averages; the average hides the experience of unlucky users.
**Usage:** "Latency is fine at the median and bad at the tail, so the problem is variability, not slowness."
**Related:** p99, tail latency, duration, throughput
**Plain:** The time one operation takes from start to finish. The average can hide the slowest experiences, so looking at the spread of times matters.
**Simple:** You tap Send and count how long until the message shows as delivered, and notice some taps take much longer.

### throughput
**Meaning:** The amount of work a system handles per unit time under a given load. A system can have high throughput and poor latency when it batches too aggressively.
**Usage:** "Throughput doubles with batching but p99 triples, which trade is fine only for the background job."
**Related:** rates, saturation, latency, work conservation
**Plain:** How much work a system completes in a set amount of time under a given load. Grouping work into big batches can raise it while making each item wait longer.
**Simple:** A bakery counts loaves per hour; baking huge trays means more bread, but each customer waits longer.

### percentile (p50, p95, p99, p999)
**Meaning:** The threshold below which a given fraction of observed values fall. Tail percentiles reveal the slow minority, which is often distinct from the median.
**Usage:** "We measure p99 per endpoint; the p99 for writes is four times the p50."
**Related:** tail latency, latency distribution, histogram, SLA
**Plain:** The value below which a chosen share of measurements fall, such as the 99th percentile. The highest ones reveal the slow minority, which can differ greatly from the middle value.
**Simple:** Most pizzas arrive fast. You line up all delivery times and look near the slow end to see what unlucky customers wait.

### tail latency
**Meaning:** The slow tail of a latency distribution, commonly p99 and beyond. At scale the tail is what most users hit because each session makes many calls.
**Usage:** "One slow dependency controls the tail latency because every page fans out to six services."
**Related:** percentile, straggler, fan-out, hedged request
**Plain:** The slowest few responses a service gives, such as the slowest one in a hundred. Because each visit makes many requests, most users run into at least one of these slow ones.
**Simple:** A page loads ten pictures. Nine appear instantly, one takes ages, so the whole page feels slow every time.

### duration (wall time, elapsed time)
**Meaning:** Real-world elapsed time, as opposed to CPU time. It includes waiting on I/O and locks, which is why CPU profiles often miss the slow path.
**Usage:** "CPU is low and duration is high: it's waiting, not computing."
**Related:** CPU time, blocking, latency
**Plain:** The real clock time a task takes from start to finish. Unlike processor time, it includes time spent waiting for files, networks or other parts of the program.
**Simple:** Baking takes an hour, but you only work ten minutes. The rest is waiting for the oven.

### CPU time (user time, system time)
**Meaning:** Processor time consumed by user code or by the kernel on its behalf. High system time with low user time points to I/O or system call overhead.
**Usage:** "System time doubled after the change: we're making far too many small calls."
**Related:** duration, system call, profiling, context switch
**Plain:** How long the processor actually spends working on a program, split into time running the program's own code and time the operating system spends doing jobs for it, like reading files.
**Simple:** A chef's cooking time counts only chopping and stirring, not time spent waiting for deliveries to arrive at the kitchen door.

### hot path
**Meaning:** The small fraction of code responsible for most execution cost. Optimization belongs here first; elsewhere it adds complexity for nothing.
**Usage:** "Profile first: this code looks urgent but isn't on the hot path."
**Related:** profiler, cold start, Amdahl's law, overhead
**Plain:** The small part of a program's code that runs so often it causes most of the slowness. Speeding up this part first pays off; tuning other parts mostly adds complexity.
**Simple:** In a shop, the checkout line causes almost all waiting. Adding faster shelves elsewhere won't help shoppers leave sooner.

### hot loop
**Meaning:** A loop executed often enough that per-iteration cost dominates a profile. The unit of optimization is one iteration, not the whole function.
**Usage:** "Move the allocation out of the hot loop; the constructor is the entire cost."
**Related:** hot path, loop unrolling, inlining, allocation
**Plain:** A loop that repeats so many times that the cost of each single round dominates the program's running time. Shaving cost from one round matters most.
**Simple:** Stamping ten thousand envelopes, reaching for the stamp pad each time costs more than anything else. Keeping it close speeds everything up.

### cold start
**Meaning:** The cost of first use before caches, JIT compilation and connections are warm. Often the cause of an early spike that benchmarks miss.
**Usage:** "Cold start skews the first minute after rollout, so the benchmark must include it."
**Related:** warm-up, JIT, cache hit, baseline
**Plain:** The extra slowness the first time something is used, before stored results, ready-made code and open connections are in place. It often causes an early spike that tests miss.
**Simple:** The first coffee of the morning takes longer because the machine must heat up. Later cups come out quickly.

### warm-up
**Meaning:** Exercising code or caches before measurement or before taking traffic. Realistic warm-up duration depends on the steady state being measured.
**Usage:** "Warm up the JIT for thirty seconds or you will mostly be measuring compilation."
**Related:** cold start, steady state, baseline, benchmark
**Plain:** Running code or filling stored results before measuring speed or before real users arrive, so the first slow runs don't distort the results.
**Simple:** A runner jogs a few laps before the timed race, so stiff legs don't spoil the stopwatch result.

### steady state
**Meaning:** The behaviour a system settles into after start-up transients end. Report steady-state cost separately from warm-up cost.
**Usage:** "After warm-up the pool reaches a steady state and allocation rate goes flat."
**Related:** warm-up, baseline, cache hit
**Plain:** The steady behaviour a program settles into once its start-up period is over. Its cost should be reported separately from the slower start-up phase.
**Simple:** A car's fuel use is high while it climbs onto the highway, then settles at a steady level once cruising.

### microbenchmark
**Meaning:** A benchmark of a very small unit of code, used to answer a narrow question. Easy to write, easy to get wrong through dead-code elimination or unrealistic inputs.
**Usage:** "The microbenchmark says the new method is free, but in the full path it isn't called the same way."
**Related:** benchmark harness, dead code elimination, warm-up, overhead
**Plain:** A speed test of a tiny piece of code that answers one narrow question. Easy to write, but easy to fool, for example with unrealistic inputs or unused work being skipped.
**Simple:** You time tying one shoelace while sitting calmly. Tying shoes in a rush, with a bag and a bus waiting, takes far longer.

### benchmark harness
**Meaning:** The code that runs the workload, controls warm-up and collects results so measurements are repeatable and comparable.
**Usage:** "Put the timing in the harness; printf timing inside the function perturbs what it measures."
**Related:** microbenchmark, observer effect, baseline, statistical rigour
**Plain:** The code that runs the workload being tested, handles the warm-up and collects the measurements, so repeated tests can be compared fairly.
**Simple:** A race track with a starting gun and finish sensor times every runner the same way, so results can be compared.

### noise floor
**Meaning:** The level of measurement variation below which no improvement can be claimed. If the change is smaller than the noise, more runs are needed.
**Usage:** "Your 2 percent gain is inside the noise floor on this shared host."
**Related:** variance, confidence interval, baseline
**Plain:** The amount measurements naturally wobble between runs. An improvement smaller than this wobble can't be claimed; more runs are needed to tell.
**Simple:** Your bathroom scale jumps around by half a kilo. Losing a quarter kilo can't really show up on it.

### A/B performance comparison
**Meaning:** Comparing two builds against the same workload at the same time, ideally with multiple repetitions. It separates the change from environmental drift.
**Usage:** "Run A and B alternately, not one hour apart, or you're measuring the afternoon."
**Related:** baseline, control group, noise floor
**Plain:** Testing two versions of a program on the same work at the same time, repeated several times, so differences come from the change rather than shifting conditions.
**Simple:** Two paper planes are thrown side by side in the same breeze, several times, to see which truly flies farther.

### profiling
**Meaning:** Measuring where cost goes, by sampling stacks, instrumenting functions or tracing allocations. The first step of any optimization, never an afterthought.
**Usage:** "Profile the failing path under realistic load before rewriting anything."
**Related:** hot path, sampling profiler, instrumentation, flame graph
**Plain:** Measuring where a program spends its time or memory, by sampling, adding measurements or tracking memory use. It should come first, before any attempt to speed things up.
**Simple:** Before cutting your phone bill, you check the statement to see which charges are actually the big ones.

### sampling profiler
**Meaning:** A profiler that periodically records the current stack, giving a statistical picture without instrumenting every call. Cheaper and closer to production than instrumentation.
**Usage:** "Use a sampling profiler in production; an instrumented run changes the behaviour too much."
**Related:** profiler, call stack, observer effect, flame graph
**Plain:** A tool that checks at regular moments which part of a program is running, building a statistical picture of where time goes. It is cheaper and disturbs the program less than measuring every call.
**Simple:** A teacher glances at the class every five minutes and notes what each student is doing, instead of watching nonstop.

### instrumentation profiler
**Meaning:** A profiler that inserts measurements into the program for exact counts of calls and time. High resolution, high overhead.
**Usage:** "Instrumentation makes the slow function look slower and everything around it faster."
**Related:** sampling profiler, observer effect, tracing
**Plain:** A tool that adds measuring code into the program itself to count every call and time it exactly. It is very detailed but slows the program noticeably.
**Simple:** Someone follows you all day with a stopwatch, timing every task exactly, but their constant clicking slows you down.

### flame graph (flame chart)
**Meaning:** A visualization where width represents cost in sampled stacks, letting you spot a wide plateau of self time or a deep chain of overheads. Shows shape, not just a ranked list.
**Usage:** "The widest block in the CPU flame graph is our image decoder."
**Related:** sampling profiler, self time, inclusive time
**Plain:** A picture of where a program spends its time, built from samples. Wider blocks mean more time, so big costly parts and long chains of calls stand out at a glance.
**Simple:** A chart of your day where each bar's width shows time spent. The giant scrolling bar jumps out immediately.

### self time (exclusive time)
**Meaning:** Time spent inside a function excluding its callees. The standard way to find a function that is itself expensive, not just calling expensive code.
**Usage:** "Self time is all in one string-formatting function, everything else is trivial."
**Related:** inclusive time, flame graph, hot path
**Plain:** The time spent inside a function's own code, not counting other functions it calls. It finds functions that are themselves expensive.
**Simple:** A manager's own working hours, not counting the hours their team spends on tasks the manager handed out.

### inclusive time (total time)
**Meaning:** Time in a function including everything it calls. Useful for finding which entry point dominates, less useful for choosing a fix.
**Usage:** "The request handler has the highest inclusive time, which tells us nothing about where to optimize."
**Related:** self time, call tree, profiler
**Plain:** The total time spent in a function including everything it calls. It shows which starting point costs most, but not which inner part to fix.
**Simple:** A trip's total time includes the drive, the gas stop and the traffic jam, without saying which part was slow.

### allocation rate
**Meaning:** How much memory a system allocates per operation or per second. High rates force garbage collector work even when nothing leaks.
**Usage:** "Allocation rate is three gigabytes per second, so GC pauses are inevitable."
**Related:** garbage collection, allocation, hot path, pooling
**Plain:** How much memory a program grabs for new data per task or per second. A high rate forces the automatic memory cleanup to work hard, even without any memory being lost.
**Simple:** A cafe gives a fresh paper cup for every sip. Nothing is lost, but staff spend the whole day clearing used cups instead of serving.

### garbage collection (GC, collector)
**Meaning:** Automatic reclamation of unreachable memory. Pauses and CPU cost scale with allocation pressure and live set size.
**Usage:** "The pauses line up with full collections: shrink the live set before tuning GC flags."
**Related:** allocation rate, live set, heap profile, pause
**Plain:** A language or runtime automatically finding memory that the program can no longer reach and freeing it. Its pauses and processor cost grow with how much is allocated and still in use.
**Simple:** A cleaner walks through the office at night and throws out papers nobody can find a use for anymore.

### live set
**Meaning:** The memory actually still reachable at a given time, not just allocated. It determines how much work a full collection must do.
**Usage:** "The live set grows after each import and never shrinks."
**Related:** memory leak, garbage collection, heap profile
**Plain:** The memory a program can still actually reach at a given moment, as opposed to all memory it ever grabbed. It sets how much work a full memory cleanup must do.
**Simple:** The toys your child still plays with, not every toy ever bought. Sorting through those decides how long tidying takes.

### heap profile (allocation profile)
**Meaning:** A snapshot of live allocations and where they came from, the first place to look when memory grows. It separates remembered caches from real leaks.
**Usage:** "The heap profile shows that thumbnails still occupy memory after the gallery closes."
**Related:** live set, allocation rate, memory leak
**Plain:** A snapshot of the memory currently in use and which code grabbed it. It is the first place to look when memory keeps growing, separating deliberate stored data from real leaks.
**Simple:** A closet inventory showing who left each item there reveals old coats nobody uses anymore still hanging around.

### overhead (per-call overhead)
**Meaning:** Constant cost added by the machinery around the work rather than the work itself. Per-call overhead dominates when units of work are small.
**Usage:** "The function is fast; the serialization around it is the overhead."
**Related:** hot path, fixed cost, batching, amortization
**Plain:** The fixed extra cost added by the machinery around a task rather than the task itself. When each task is tiny, this extra cost can outweigh the work.
**Simple:** Shipping a single paperclip costs a box, a label and postage, far more than the paperclip itself.

### batching (amortization)
**Meaning:** Grouping small units of work so a fixed cost is paid once across many of them. Usually the fastest way to cut overhead, at the price of extra latency.
**Usage:** "Batch the row writes; the per-row transaction cost was dominating."
**Related:** throughput,per-call overhead, latency, write aggregation
**Plain:** Grouping many small jobs together so a fixed cost is paid once for the whole group. It cuts the extra cost per job, but each job may wait a little longer.
**Simple:** Instead of driving to the store for each item, you write a list and buy everything in one trip.

### amortized cost
**Meaning:** The average cost of an operation over a sequence, including occasional expensive work. An operation can be amortized constant and still have rare slow cases.
**Usage:** "Resizing the table is amortized constant time, but a single insertion can spike."
**Related:** tail latency, batching, worst case
**Plain:** The average cost of an operation over a long run, including rare expensive steps. An operation can be cheap on average yet occasionally very slow.
**Simple:** Most days your commute is quick, but once a month the car needs fuel and that trip takes longer.

### fixed cost
**Meaning:** A constant term independent of workload size, such as a setup or a serialization header. It vanishes at scale but dominates small operations.
**Usage:** "The request is fast at ten thousand items and slow at ten: the fixed cost is the whole story."
**Related:** overhead, batching, scalability
**Plain:** A constant cost that stays the same however big the job is, such as setup. It barely matters for big jobs but dominates small ones.
**Simple:** Setting up the barbecue takes twenty minutes whether you grill one sausage or fifty.

### cache (caching layer)
**Meaning:** Stored results used to avoid recomputing or refetching. A cache trades consistency and invalidation complexity for latency and load reduction.
**Usage:** "Cache the lookup per request; it's called twenty times with the same key."
**Related:** cache hit, cache invalidation, memoization, TTL
**Plain:** A store of earlier results kept so they don't have to be computed or fetched again. It cuts waiting and load, but the stored copies can fall out of date.
**Simple:** You write a friend's phone number on a sticky note so you don't look it up every time.

### cache hit / miss
**Meaning:** Whether a lookup found a stored value or had to recompute. Hit rate is the key cache metric and must follow the real access pattern, not a synthetic one.
**Usage:** "The hit rate dropped after we added more keys than the cache can hold."
**Related:** hit rate, cache capacity, eviction, cache
**Plain:** A hit means a lookup found a stored result; a miss means it had to compute or fetch it again. The share of hits must be measured with real usage patterns.
**Simple:** You check your pocket for keys. Found them: no search. Not there: you have to walk back to the hall table.

### hit rate (cache ratio)
**Meaning:** The fraction of lookups served from cache. A low hit rate can mean the cache is too small, too short-lived or keyed badly.
**Usage:** "A 30 percent hit rate is just extra latency: turn it off or fix the keying."
**Related:** cache hit, eviction, cache warming
**Plain:** The share of lookups answered from stored results. A low rate can mean the store is too small, keeps things too briefly, or labels them badly.
**Simple:** Out of ten recipes you need, only three are bookmarked. The other seven you search for again.

### cache invalidation (staleness)
**Meaning:** Removing or refreshing a stored value when its source changes. Wrong invalidation causes wrong answers, which is worse than slow answers.
**Usage:** "The value stays stale for a minute because nothing invalidates it on write."
**Related:** TTL, staleness, consistency, write-through
**Plain:** Removing or refreshing a stored result when the original data changes. Getting this wrong gives wrong answers, which is worse than slow ones.
**Simple:** You change your address, but a friend's old note still has the old one, so their letter goes astray.

### TTL (time to live, expiration)
**Meaning:** A fixed lifetime after which a cached value is no longer served. A blunt staleness bound, and a thundering herd risk if all entries expire together.
**Usage:** "Use a short TTL plus jitter, otherwise every instance refreshes at the same second."
**Related:** jitter, staleness, cache invalidation, thundering herd
**Plain:** A fixed lifetime after which a stored result is thrown away and fetched again. It roughly limits how out of date data can be, but many entries expiring together can cause a rush.
**Simple:** Milk carries a use-by date. After that day you toss it and buy fresh, even if it still looks fine.

### jitter
**Meaning:** Small random variation applied to scheduling, expiry or retry timing to avoid synchronized peaks across many participants.
**Usage:** "Add jitter to the retry backoff or every client retries in the same millisecond."
**Related:** thundering herd, backoff, TTL
**Plain:** A small random change added to the timing of retries, expiry or scheduled jobs, so many participants don't all act at exactly the same moment.
**Simple:** Instead of everyone leaving the stadium at the final whistle, sections exit a few random minutes apart, so the exits don't jam.

### thundering herd (cache stampede, dogpile)
**Meaning:** Many clients or instances all refreshing the same expensive value at once, often when a shared cache entry expires. Prevented by single-flight loading and jittered expiry.
**Usage:** "That spike at the top of the hour is a thundering herd: nobody locked the refresh."
**Related:** TTL, jitter, single flight, request coalescing
**Plain:** Many clients or servers all rebuilding the same expensive result at once, often when a shared stored copy expires. Letting just one rebuild it, and spreading out expiry times, prevents it.
**Simple:** The bakery sign says fresh bread at nine. At nine sharp, a hundred people rush the counter at once.

### single flight (request coalescing)
**Meaning:** Collapsing concurrent identical in-flight lookups into one shared computation. Cheaper than caching to disk and simpler than distributed locks.
**Usage:** "Wrap the refresh in single flight; five hundred requests were recomputing the same thing."
**Related:** thundering herd, deduplication, memoization
**Plain:** When many identical requests arrive at the same time, only one actually does the work and all of them share its result.
**Simple:** Five kids ask Mom for the same snack at once. She makes one plate and everyone shares it.

### memoization
**Meaning:** Storing results of a deterministic function keyed on its inputs. Correct only when the function really is deterministic over the relevant state.
**Usage:** "Memoize per input, not per object identity: the same value comes back as a new object."
**Related:** cache, pure function, keying, single flight
**Plain:** Storing a function's results keyed by its inputs, so the same input returns the saved answer. It is only correct when the same input always gives the same output.
**Simple:** You solve a hard math problem once and write the answer beside it, so next time you just read it.

### cache warming (preloading)
**Meaning:** Loading likely-needed data into cache before traffic arrives, instead of letting the first users pay cold-start costs.
**Usage:** "Warm the popular IDs after deploy so the cold-start errors stop."
**Related:** cold start, cache hit, precomputation
**Plain:** Loading data that will probably be needed into the store of saved results before users arrive, so the first users don't face slow responses.
**Simple:** A cafe brews several pots of coffee before opening, so the first customers don't wait.

### eviction (LRU, LFU)
**Meaning:** Discarding entries to stay within capacity. LRU keeps recently used entries, LFU keeps frequently used ones; neither fits every workload.
**Usage:** "With LRU, one large scan pushes out all the hot entries."
**Related:** cache capacity, scan resistance, cache hit, TTL
**Plain:** Throwing out stored entries to stay within space limits. One common rule keeps recently used entries, another keeps frequently used ones; neither suits every use.
**Simple:** A small fridge is full. To fit new groceries, you toss whatever you haven't touched in the longest time.

### polluting the cache (scan pollution)
**Meaning:** Filling a cache with one-off data that evicts useful entries. Scans and admin exports are the usual cause.
**Usage:** "The nightly export pollutes the cache and morning traffic runs cold."
**Related:** eviction, hit rate, capacity, scan resistance
**Plain:** Filling the store of saved results with data used only once, which pushes out entries that are used often. Large one-time reads, like exports, usually cause it.
**Simple:** One big shopping trip for a party fills the fridge, pushing out your everyday milk and eggs.

### backpressure
**Meaning:** Propagating a consumer's inability to keep up back to the producer, instead of letting queues grow without bound. The mechanism that prevents overload becoming outage.
**Usage:** "Without backpressure the queue grows until the process runs out of memory and dies."
**Related:** bounded queue, flow control, saturation, load shedding
**Plain:** When a receiver can't keep up, it signals the sender to slow down instead of letting waiting work pile up endlessly. This keeps heavy load from turning into a crash.
**Simple:** The dishwasher at a restaurant shouts "stop!" and waiters hold dirty plates until the stack shrinks.

### flow control
**Meaning:** Regulating how much data a sender may have outstanding, often using windows, credits or watermarks. Backpressure is the effect; flow control is the protocol.
**Usage:** "Raise the flow control window only if the consumer is actually the bottleneck."
**Related:** backpressure, window, buffer, watermark
**Plain:** Rules that limit how much data a sender may have sent but not yet confirmed, often using allowances or limits. The slowing effect is called backpressure; flow control is the agreed method.
**Simple:** A teacher hands out new worksheets only after students return finished ones, so no desk gets buried.

### bounded queue
**Meaning:** A queue with a fixed capacity that either blocks producers, drops or rejects new work. An unbounded queue is not backpressure; it is deferred OOM.
**Usage:** "Make the queue bounded and log a drop counter, otherwise latency is silently traded for memory."
**Related:** backpressure, load shedding, capacity, OOM
**Plain:** A waiting line with a fixed size. When it is full, new work must wait, be dropped or be refused, instead of memory growing until the program crashes.
**Simple:** A waiting room has twenty chairs. When they're full, new visitors are told to come back later.

### load shedding (shed load)
**Meaning:** Declining work deliberately under overload to keep the system responsive. Shed the right work early rather than timing out everything late.
**Usage:** "At 90 percent saturation shed optional analytics first, never the checkout path."
**Related:** backpressure, overload, degradation, priority
**Plain:** Deliberately turning away some work when overloaded so the rest stays responsive. Less important work should be refused early rather than letting everything slow down and fail late.
**Simple:** A packed restaurant stops taking dessert-only orders so diners eating full meals still get served on time.

### overload
**Meaning:** Demand exceeding capacity, so work queues and latency rise. Without a control loop, overload becomes a collapse of throughput rather than a slowdown.
**Usage:** "We're in overload: increasing the timeout only makes it worse."
**Related:** saturation, backpressure, congestion collapse, load shedding
**Plain:** More work arrives than a system can handle, so waiting lines and delays grow. Without a way to push back, it can collapse instead of merely slowing.
**Simple:** A pizza shop gets three hundred orders in an hour but can bake only fifty. The order slips pile up.

### congestion collapse
**Meaning:** The state where retries and queueing consume the capacity that should be doing useful work, so throughput drops as load rises. The fix is shedding earlier and retrying less.
**Usage:** "The retry storm drove us into congestion collapse; everything was retrying everything."
**Related:** overload, retry storm, backpressure, work conservation
**Plain:** Retries and waiting work use up all the capacity, so less useful work gets done as more requests come in. Refusing work earlier and retrying less fixes it.
**Simple:** Callers can't reach the help line, so they keep redialing. Operators spend all day picking up redials and solve nobody's problem.

### saturation
**Meaning:** A resource running at its usable maximum, so additional work queues rather than speeds up. Queueing latency is the early signal.
**Usage:** "The CPU isn't the bottleneck; the connection pool is saturated."
**Related:** bottleneck, backpressure, headroom, queueing delay
**Plain:** A resource is working at its practical limit, so more work just waits in line instead of finishing faster. Growing waits are the first warning.
**Simple:** A coffee machine pours nonstop. More customers don't get coffee faster; they just stand longer in line.

### headroom
**Meaning:** Spare capacity left for bursts and failures. Sizing to average load with no headroom makes normal variance look like an incident.
**Usage:** "Size for losing an availability zone with 20 percent headroom left."
**Related:** saturation, capacity planning, tail latency, overload
**Plain:** Spare capacity kept free for sudden bursts or failures. Sizing only for average demand makes ordinary ups and downs look like emergencies.
**Simple:** You budget a little extra money each month, so a surprise repair bill doesn't break you.

### bottleneck
**Meaning:** The resource that currently limits overall performance. Optimizing anything else changes little until the real bottleneck is fixed.
**Usage:** "You're optimizing the parser but the bottleneck is one database round trip."
**Related:** saturation, Amdahl's law, hot path, constraint
**Plain:** The one part that currently limits how fast the whole thing can go. Improving anything else helps little until that part is fixed.
**Simple:** A wide highway narrows to one lane at a bridge. Widening the highway doesn't help; the bridge sets the pace.

### Amdahl's law
**Meaning:** Overall speedup is bounded by the fraction of time actually improved, no matter how fast that part becomes. The reason optimizing a cold path achieves nothing.
**Usage:** "Even an infinitely fast cache only helps the 20 percent that hits the cache: Amdahl's law."
**Related:** bottleneck, speedup, hot path, diminishing returns
**Plain:** The overall speedup of a program is limited by how much of its time the improved part takes up, however fast that part becomes.
**Simple:** Your commute is fifty minutes on the bus and ten walking. Walking twice as fast still leaves you nearly as late.

### speedup
**Meaning:** Baseline time divided by new time, usually reported alongside the workload. A speedup claim without the baseline and workload is not a result.
**Usage:** "It's a 1.3x speedup on the 10-kilobyte payload, not on the 1-megabyte one."
**Related:** baseline, latency, regression, microbenchmark
**Plain:** The old time divided by the new time, stated together with the job being measured. A speedup without the starting time and the job isn't a real result.
**Simple:** Your new route gets you to school in ten minutes instead of twenty: twice as fast, but only on that route.

### worst-case latency
**Meaning:** The maximum observed or provable delay, not the high percentile. Safety and real-time work cares about worst case, not p99.
**Usage:** "For the control loop I need worst-case, not p99; a one-in-a-thousand stall is too frequent."
**Related:** tail latency, real-time, deadline, amortized cost
**Plain:** The longest delay that has been seen or can be proven, rather than a typical slow case. Safety-critical work cares about this maximum, not about mostly-fast results.
**Simple:** A heart monitor must always beep within a second; being fast on average doesn't count if it once takes a minute.

### tail work (straggler)
**Meaning:** The few slow units that set the completion time of a batch or a parallel job. Tail completion time is often a straggler problem, not an average-work problem.
**Usage:** "One shard takes four times longer than the rest, so the job's tail time is all straggler."
**Related:** skew, fan-out, barrier, hung task
**Plain:** The few slow pieces that decide when a whole batch or parallel job finishes. Long finishing times usually come from these stragglers, not from the average amount of work.
**Simple:** A group hike can't end until the slowest walker reaches the car, even if everyone else waits at the parking lot.

### hedged request (hedging)
**Meaning:** Issuing a duplicate request after a delay and using whichever response arrives first. Reduces tail latency at the cost of extra load and coordination.
**Usage:** "Hedge only reads, and cancel the loser, or the duplicate work becomes its own overload."
**Related:** tail latency, retry, fan-out, idempotency
**Plain:** Sending a duplicate request after a short wait and using whichever answer arrives first. It cuts the slowest responses but adds extra load.
**Simple:** Your pizza is late, so you order from a second shop too and eat whichever arrives first.

### fan-out (scatter-gather)
**Meaning:** One request triggering many downstream calls, so its latency is the maximum of the slowest branches. Tail latency is heavily amplified by fan-out.
**Usage:** "Fan-out is 50 per request, so a one-in-a-thousand slow call is in every other page."
**Related:** tail latency, barrier, partial failure, scatter-gather
**Plain:** One request triggers many smaller requests to other services and waits for all of them, so its delay equals the slowest one. This makes rare slow responses much more common overall.
**Simple:** Planning dinner, you text six friends and can't book until all reply. One slow friend delays everyone.

### partial failure
**Meaning:** A subset of parallel operations failing while others succeed. Handling it well is often harder than handling a clean total failure.
**Usage:** "If three of four shards succeed the UI must render partial results, not an error."
**Related:** fan-out, timeout, degraded mode, success criteria
**Plain:** Some of several parallel tasks fail while others succeed. Handling this mixed outcome well is often harder than handling everything failing at once.
**Simple:** Three of four grocery bags arrive, one is missing. You still cook dinner with what came.

### connection pooling
**Meaning:** Reusing connections instead of creating one per operation. Pool exhaustion is a common, invisible bottleneck and must be metered.
**Usage:** "The request spends most of its time waiting for a pooled connection, not talking to the database."
**Related:** saturation, exhaustion, latency, keepalive
**Plain:** Keeping a set of open connections ready to be reused instead of opening a new one for each task. Running out of free connections is a common hidden slowdown that should be tracked.
**Simple:** A shop keeps a rack of shopping carts for customers to reuse. When none are left, shoppers wait at the door.

### exhaustion (pool exhaustion)
**Meaning:** Going out of a bounded resource because allocations are not released or concurrency is too high. Symptoms look like a hang and show up as waits rather than errors.
**Usage:** "Check pool exhaustion before blaming the downstream service."
**Related:** backpressure, saturation, leak, connection pool
**Plain:** Running out of a limited resource because it isn't given back or too many tasks want it at once. It usually looks like the program hanging, with waiting rather than error messages.
**Simple:** Every umbrella in the office stand is borrowed and none returned. The next person just waits by the empty stand.

### context switch
**Meaning:** The kernel changing which thread runs, saving and restoring CPU state. Frequent switches show up as system time and poor cache locality.
**Usage:** "We have more switches than useful work; reduce thread count and stop waking on every byte."
**Related:** CPU time, scheduling, cache locality, syscall
**Plain:** The operating system switching which task a processor works on, saving one task's state and loading another's. Switching too often wastes time and slows memory access.
**Simple:** A cook juggling five recipes keeps putting one down and picking another up, spending more time switching than cooking.

### false sharing
**Meaning:** Independent values belonging to different threads occupying one cache line, so writes on one thread invalidate the line on others. A common reason parallel code scales worse than expected.
**Usage:** "The per-thread counters false-share a cache line; pad or align them."
**Related:** cache line, cache locality, memory bandwidth, contention
**Plain:** Separate values used by different tasks sit in the same small memory block, so one task's write forces the others to reload it. This makes parallel code slower than expected.
**Simple:** Two kids write in different corners of one shared notebook. Each time one writes, the other must hand it over.

### cache locality
**Meaning:** Keeping data accessed together physically near in memory and reusing it while it is still cached. Data layout often matters more than algorithmic complexity.
**Usage:** "This layout makes every access a fresh cache miss; iterate by rows, not by columns."
**Related:** false sharing, cache line, prefetch, hot loop
**Plain:** Keeping data that is used together close together in memory, and reusing it while it is still in fast memory. How data is laid out often matters more than the cleverness of the steps.
**Simple:** Keeping all baking supplies on one shelf means you grab everything in one reach instead of running around the kitchen.

### prefetching
**Meaning:** Loading data or instructions before the consuming code reaches them, hiding memory latency when the access pattern is predictable.
**Usage:** "A software prefetch a few iterations ahead hides most of the miss cost."
**Related:** cache locality, memory latency, hot loop, pipelining
**Plain:** Loading data before the code actually needs it, so waiting for memory is hidden. It works when what comes next can be predicted.
**Simple:** A waiter brings the next course out just as you finish the last, so you never wait.

### memory bandwidth (bandwidth-bound)
**Meaning:** The ceiling on data movement to and from memory, sometimes the real limit even with idle CPU cores. Arithmetic-bound loops look different from bandwidth-bound ones.
**Usage:** "Adding threads doesn't help; we're already at the memory bandwidth limit."
**Related:** saturation, compute-bound, vectorization, cache locality
**Plain:** The limit on how fast data can move between memory and the processor. Sometimes this is the real limit even when processor cores sit idle.
**Simple:** A kitchen has ten cooks but one narrow door for ingredients. Hiring more cooks won't help; deliveries can't come faster.

### compute-bound (CPU-bound)
**Meaning:** Limited by arithmetic and execution resources, not by memory or I/O. Adding parallelism or vectorizing helps only if the work really is compute-bound.
**Usage:** "The video encoder is compute-bound, so a faster disk barely changed the export time."
**Related:** memory bandwidth, I/O bound, saturation
**Plain:** A task limited by how fast the processor can calculate, not by memory, disk or network. Adding more processing power helps only when this is truly the limit.
**Simple:** Solving a giant crossword alone: a faster pencil doesn't help, only a quicker brain.

### I/O bound
**Meaning:** Limited by waiting on disks, networks or other devices. More CPU is irrelevant; batching, pipelining and concurrency are the remedies.
**Usage:** "It's I/O bound: adding cores won't touch the 400 milliseconds."
**Related:** CPU time, latency, concurrency, network round trip
**Plain:** A program is slowed by waiting for data from disks or networks. Adding more CPU power doesn't help; instead, using techniques like doing tasks together or in steps can improve speed.
**Simple:** Your app waits for a photo to load from the internet. Even with a faster computer, it still takes the same time to download.

### network round trip (RTT)
**Meaning:** One request-response cycle across a network, often the dominant cost of chatty code. Removing one round trip usually beats micro-optimizing the work on either side.
**Usage:** "One request makes twelve sequential round trips; batch them and the latency drops by an order of magnitude."
**Related:** chatty interface, pipelining, serialization, tail latency
**Plain:** One full send-and-reply trip across a network. Code that makes many of these trips is often slowed mostly by them, so removing a trip usually beats tuning the work itself.
**Simple:** You ask a question by letter and wait for the reply before asking the next. Each letter's trip costs days.

### chatty interface
**Meaning:** A design that requires many small calls instead of a few larger ones. The cost is dominated by fixed per-call overhead and round trips.
**Usage:** "The client is too chatty; expose an endpoint that returns the whole page in one response."
**Related:** network round trip, fixed cost, request coalescing
**Plain:** A design that needs many small back-and-forth calls instead of a few bigger ones. Most of its cost comes from the fixed cost of each call and the trips themselves.
**Simple:** Ordering a meal one ingredient at a time, waiting for the waiter to return before naming the next.

### serialization cost
**Meaning:** The CPU and memory spent converting between in-memory structures and wire or storage formats. Often larger than the actual business logic in transport-heavy code.
**Usage:** "The serialization cost dominates the handler; measure it before touching the query."
**Related:** hot path, zero-copy, allocation rate, encoding
**Plain:** The processor time and memory spent turning data in the program into a format for sending or saving, and back again. It often costs more than the program's actual logic.
**Simple:** Packing a suitcase and unpacking it at the hotel takes longer than the short flight itself.

### zero-copy (buffer reuse)
**Meaning:** Avoiding intermediate copies by passing references or slices of buffers along the pipeline. One of the biggest wins in data-path optimization.
**Usage:** "The packet is copied four times; make the layers zero-copy and latency falls."
**Related:** serialization cost, buffer, allocation rate, slicing
**Plain:** Passing along a reference to data instead of making copies at each step of the way. It is one of the biggest ways to speed up moving data.
**Simple:** Instead of photocopying a document for each office, everyone reads the one original on the shared table.

### pipelining
**Meaning:** Overlapping stages of dependent operations so one stage works while another waits. Effective only if stages do not block each other more than necessary.
**Usage:** "Pipeline writes and reads and you'll hide most of the latency without more hardware."
**Related:** concurrency, network round trip, throughput, prefetching
**Plain:** Overlapping the steps of a sequence so one step works while another waits. It only helps when the steps don't hold each other up more than needed.
**Simple:** Doing laundry: while one load dries, the next washes, and you fold the first. All three machines stay busy.

### concurrency vs. parallelism
**Meaning:** Concurrency is managing multiple tasks; parallelism is executing them simultaneously. Concurrency hides waiting, parallelism increases compute capacity.
**Usage:** "It's a concurrency problem: the work is waiting, not starved of cores."
**Related:** I/O bound, thread pool, parallelism, work queue
**Plain:** Concurrency means handling several tasks at once by switching between them; parallelism means actually running them at the same moment. The first hides waiting, the second adds raw working power.
**Simple:** One cook stirring soup while the oven bakes is juggling; two cooks each chopping vegetables are truly working side by side.

### work stealing
**Meaning:** Idle workers taking queued work from busier ones to balance load. It keeps utilization up without a central scheduler bottleneck.
**Usage:** "Work stealing fixes the tail because one busy worker no longer holds every big chunk."
**Related:** tail work, task queue, contention, load balancing
**Plain:** Workers with nothing to do take waiting jobs from busier workers' piles. This keeps everyone busy without a central boss assigning every job.
**Simple:** When a cashier's line empties, they wave over shoppers from the longest line nearby.

### load imbalance
**Meaning:** Uneven distribution of work across resources that should be equivalent. Shows up as idle capacity beside saturation, and is usually cheaper to fix than scaling up.
**Usage:** "One partition holds 70 percent of the load, that's an imbalance problem, not a capacity one."
**Related:** saturation, hot spot, skew, tail work
**Plain:** Work spread unevenly across parts that should share it equally. Some sit idle while others are overwhelmed, and fixing the spread is usually cheaper than adding more capacity.
**Simple:** Four checkout lanes are open, but everyone queues at lane one while the other cashiers stand idle.

### hot spot (hot key, hot partition)
**Meaning:** One key, partition or resource receiving a disproportionate share of traffic, limiting scaling no matter how much capacity is added elsewhere.
**Usage:** "A single hot celebrity account defeats the sharding; split that key first."
**Related:** load imbalance, partition key, contention, skew
**Plain:** One item, section or resource gets far more traffic than the rest, which limits growth no matter how much capacity is added elsewhere.
**Simple:** Everyone at the party crowds around the one snack table, while three other tables stay untouched.

### contention (lock contention)
**Meaning:** Time workers spend waiting on each other for a shared resource, rather than doing work. The classic limit on parallel speedup.
**Usage:** "The cores are idle and the profile is all contention on one global mutex."
**Related:** critical section, scalability, false sharing, bottleneck
**Plain:** Time that workers spend waiting for each other to use a shared resource instead of doing work. It is the classic limit on how much parallel work speeds things up.
**Simple:** Five roommates, one bathroom. Every morning most of them stand in the hallway waiting.

### critical section
**Meaning:** The code region that must execute with mutual exclusion. Keep it short and free of blocking operations or it becomes the system bottleneck.
**Usage:** "You're doing I/O inside the critical section: that's why throughput collapsed."
**Related:** contention, mutex, backpressure, hot path
**Plain:** A section of code that only one task may run at a time. It should be short and avoid waiting on slow things, or it holds everyone else up.
**Simple:** One person at a time may use the photocopier. If someone stops to chat while using it, the line grows.

### scalability ceiling
**Meaning:** The point at which adding resources no longer improves performance, set by the remaining serial or contended parts. A design property, not a hardware property.
**Usage:** "This design has a scalability ceiling at eight workers because of the central log lock."
**Related:** Amdahl's law, contention, bottleneck, horizontal scaling
**Plain:** The point where adding more resources stops making things faster, because some part must still run one at a time or be shared. It comes from the design, not the hardware.
**Simple:** Adding more cooks stops helping once they all wait for the single oven.

### profiling data (trace, profile)
**Meaning:** The captured evidence used to find cost, usually a stack sample profile or a timeline trace. Preserve the original artifact, not only a screenshot of the summary.
**Usage:** "Attach the raw profile with the benchmark, the summary screenshot is useless later."
**Related:** profiler, tracing, flame graph, reproduction
**Plain:** The recorded evidence used to find where time goes, usually a set of samples or a timeline of events. Keep the original recording, not just a screenshot of its summary.
**Simple:** After a car repair, keep the full mechanic's report, not just a photo of the final bill.

### tracing (execution trace, span)
**Meaning:** Timestamped events along an operation's path, used to see sequencing, waiting and parallelism. Where a profile shows aggregates, a trace shows one story.
**Usage:** "Get one trace of the slow request: the profile hides where it waits."
**Related:** profiler, span, correlation ID, timeline
**Plain:** A timeline of timestamped events along one operation's path, showing what happened in order, where it waited and what ran side by side. It tells one request's story rather than averages.
**Simple:** A parcel tracking page shows each stop with a time, revealing it sat two days at one warehouse.

### microsecond vs. millisecond clock
**Meaning:** Measuring with a clock whose resolution and monotonicity fit the magnitude measured. Sub-microsecond work measured with a millisecond clock gives meaningless results.
**Usage:** "Use a monotonic high-resolution timer, the wall clock jumps twice during this benchmark."
**Related:** monotonic clock, duration, baseline, measurement
**Plain:** Choosing a clock whose precision fits what you measure, and that never jumps backward. Timing very short work with a coarse clock gives meaningless numbers.
**Simple:** Timing a sprinter with a calendar tells you nothing. You need a stopwatch that shows fractions of a second.

### capacity planning
**Meaning:** Sizing resources for expected load with explicit headroom and failure scenarios. Done from measured saturation points, not from guessing a multiple of average load.
**Usage:** "Plan for losing one zone at peak and the batch still finishing within its window."
**Related:** headroom, saturation, bottleneck, SLO
**Plain:** Working out how many resources are needed for expected demand, with spare room and failures included. It is based on measured limits, not on guessing from average demand.
**Simple:** Planning a wedding, you count guests, add extra seats, and arrange a backup room in case one hall floods.

### performance budget
**Meaning:** An explicit allowance per layer or per page, such as a latency or byte-size budget. It makes trade-offs visible early instead of as a last-minute crisis.
**Usage:** "This change eats half the rendering budget: tell me what it displaces."
**Related:** regression, acceptance criteria, SLO, quality gate
**Plain:** A set limit on how much time or size each part or page may use. It makes trade-offs visible early instead of as a last-minute crisis.
**Simple:** A family gives each kid twenty minutes of screen time. Adding a new game means giving up time elsewhere.

### optimization lock-in
**Meaning:** Code restructured for speed losing the flexibility needed for the next change or for the faster algorithm. Optimize after design, not instead of it.
**Usage:** "The fast paths are so entangled that changing the schema is now a rewrite."
**Related:** hot path, technical debt, premature optimization, profiling
**Plain:** Code reshaped for speed becomes so rigid that the next change, or a better approach, is hard to make. Speed tuning should come after the design, not replace it.
**Simple:** You glue furniture together to stop it wobbling. Now moving to a new house means breaking it apart.

### premature optimization
**Meaning:** Optimizing code for speed or memory before measuring that it matters, often making it more complex and harder to change for little real gain. Famously called "the root of all evil"; profile first, then optimize hot paths.
**Usage:** "Hand-rolling a hash map here is premature optimization; this runs once at startup."
**Related:** profiling, hot path, YAGNI (you aren't gonna need it), benchmark
**Plain:** Spending effort making something faster before checking whether it is actually slow, often making it more complicated for no benefit.
**Simple:** Tuning your bike's gears for a race before checking whether you're even entered in one.

### performance
**Meaning:** How well software uses time and resources for its job: speed of response, work done per second, and memory, processor, network and battery use. It is judged against what users need and measured, not guessed.
**Usage:** "The feature is correct, but performance on old phones isn't good enough to release."
**Related:** latency, throughput, profiling, optimization
**Plain:** How fast a program feels and how much of the computer it uses while doing its work.
**Simple:** Two delivery drivers bring the same parcel. One is quicker and burns less fuel.

### optimization
**Meaning:** Changing code, data or settings so a program runs faster or uses fewer resources without changing what it does. Measure first to find the real bottleneck, because guessed improvements often add complexity for little gain.
**Usage:** "Profile it before any optimization, I don't think the loop is the slow part."
**Related:** profiling, bottleneck, benchmark, premature optimization
**Plain:** Making a program quicker or lighter while it still gives the same results.
**Simple:** Keeping the tools you use daily on the desk, not in the basement, so each job takes less walking.

### benchmark
**Meaning:** A repeatable test that measures speed or resource use under defined conditions, so versions or options can be compared. Results mislead if the workload doesn't resemble real use or the runs aren't comparable.
**Usage:** "Run the benchmark before and after, otherwise we're just guessing it got faster."
**Related:** profiling, performance, baseline, load testing
**Plain:** A fair, repeatable speed test for software or hardware.
**Simple:** Runners timed on the same track over the same distance, so the numbers can be compared.

### lazy loading (lazy evaluation)
**Meaning:** Putting off loading or computing something until it is actually needed, such as images further down a page or a value nobody has asked for yet. It speeds up startup but can cause a delay at first use.
**Usage:** "Lazy load the charts, most people never scroll that far."
**Related:** eager loading, caching, code splitting, startup time
**Plain:** Don't fetch or work out something until someone wants it.
**Simple:** A streaming site loads a film only when you press play, not every film on the front page.

### eager loading
**Meaning:** Loading or computing data up front, before it is requested, for example fetching related records in the same query. It avoids later delays and repeated round trips but may load things that are never used.
**Usage:** "Eager load the authors, otherwise we run one query per post."
**Related:** lazy loading, N+1 query problem, caching, preloading
**Plain:** Getting everything ready at the start so nothing has to be fetched later.
**Simple:** Packing all your lunch and snacks in the morning, even if you might not eat the apple.

### response time
**Meaning:** The time from sending a request until the answer arrives, including network travel, waiting in queues and processing. Averages hide slow cases, so teams also watch percentiles such as the 95th or 99th.
**Usage:** "Average response time looks fine, but one request in twenty takes three seconds."
**Related:** latency, percentile, throughput, timeout
**Plain:** How long you wait between asking a program for something and getting it.
**Simple:** The seconds between pressing an elevator button and the doors opening.

### memory footprint (memory usage)
**Meaning:** The amount of memory a program occupies while running, including code, data and buffers. A large footprint can cause slowdowns from swapping, get a process killed or raise hosting costs.
**Usage:** "Loading the whole file doubles our memory footprint, read it line by line."
**Related:** memory leak, heap, garbage collection, profiling
**Plain:** How much of the computer's working memory a program takes up.
**Simple:** How much table space a hobby needs while you're doing it: a crossword takes little, a big puzzle covers everything.

### resource leak (file handle leak)
**Meaning:** A program acquires something limited, such as a file handle, socket or database connection, and never releases it. Use builds up until opening more fails, often only after long running.
**Usage:** "The connection pool runs dry every afternoon, we have a leak in the error path."
**Related:** memory leak, connection pool, too many open files, garbage collection
**Plain:** The program borrows things from the computer and forgets to give them back.
**Simple:** People take shopping carts and never return them until none are left at the entrance.

### busy waiting (polling loop)
**Meaning:** Repeatedly checking in a tight loop whether something has happened, which keeps the processor occupied while nothing gets done. Usually it is better to block, use events or at least sleep between checks.
**Usage:** "That while loop is busy waiting and pins a whole core."
**Related:** polling, event-driven programming, sleep, blocking call
**Plain:** A program keeps asking "is it ready yet?" without a pause and wastes the computer's power.
**Simple:** Standing at the oven staring at the timer instead of doing something else until it beeps.

### minification and bundling
**Meaning:** Minification strips comments and unneeded characters and shortens names to shrink web files. Bundling combines many source files into a few. A build tool does both, and source maps let you still debug the original code.
**Usage:** "The error points to line one of a minified bundle, upload the source maps."
**Related:** source map, build tool, tree shaking, compression
**Plain:** Squeezing and packing a website's code files so they download faster.
**Simple:** Removing the air from clothes and packing them into one suitcase instead of carrying each item.

### queueing (queue length)
**Meaning:** Work waiting in line because everything that could handle it is busy. Waiting time grows sharply as a system nears full use, and a steadily growing queue means work arrives faster than it is finished.
**Usage:** "The handler is quick, the delay is all queueing before a worker picks the job up."
**Related:** message queue, throughput, backpressure, worker
**Plain:** Tasks have to wait their turn when all the helpers are occupied.
**Simple:** A checkout line: each customer takes two minutes, but with ten ahead you wait twenty.

### real-time system (hard, soft real-time)
**Meaning:** A system that must respond within a set deadline, not merely fast on average. In hard real-time a missed deadline is a failure, as in a brake controller, while in soft real-time it only lowers quality, as in video playback.
**Usage:** "This is hard real-time, so nothing in that loop may pause for an unpredictable time."
**Related:** deadline, latency, jitter, real-time operating system (RTOS)
**Plain:** A system where an answer that comes too late counts as wrong.
**Simple:** An airbag has to inflate in time. A late one is useless, however well it inflates.

### best effort
**Meaning:** A service or operation that tries to succeed but makes no promise about delivery, speed or completion. The caller must accept losses or add its own checks and retries where they matter.
**Usage:** "The analytics events are best effort, losing a few is fine."
**Related:** UDP, retry, service level agreement (SLA), delivery guarantee
**Plain:** "We'll try, but nothing is guaranteed."
**Simple:** Leaving a flyer on a door: it will probably be read, but nobody promised.

### resource contention (noisy neighbor)
**Meaning:** Several processes or customers competing for the same processor, disk, network or lock, so each one slows down. On shared hardware a noisy neighbor is another tenant whose heavy use eats the capacity you expected.
**Usage:** "Same code, twice as slow on that host, looks like a noisy neighbor."
**Related:** lock contention, virtual machine, throttling, capacity planning
**Plain:** Others using the same equipment leave less of it for you, so your work slows down.
**Simple:** One flatmate's long shower leaves everyone else with a trickle of lukewarm water.
