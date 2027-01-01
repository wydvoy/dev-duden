# Basics and workflow

Basic words and daily work in scientific computing.

### simulation (computer simulation)
**Meaning:** A computation that imitates a physical, chemical or biological process by applying equations step by step or solving them for a whole region. Scientists use it for experiments that would be too expensive, dangerous, slow or small to do in reality.
**Usage:** "The simulation of the cooling channel takes six hours, so we only run three designs overnight."
**Related:** numerical model, solver, time step (dt, timestep), parameter (model parameter)
**Plain:** A simulation is a pretend version of something real, calculated by a computer. It shows what would probably happen without having to try it for real.
**Simple:** Before building a bridge, engineers push on a calculated copy of it and watch where it bends.

### numerical model
**Meaning:** A set of equations describing a real system, turned into a form a computer can solve by splitting space and time into pieces and choosing values for the constants. Its results are only as good as the physics it includes and the checks it has passed.
**Usage:** "Our numerical model ignores evaporation, so don't trust it for the summer months."
**Related:** simulation (computer simulation), numerical method, discretisation, parameter (model parameter)
**Plain:** A numerical model is a description of something real written as calculations. It keeps the important parts and leaves out the rest.
**Simple:** A subway map is not the city, but it keeps enough of it to plan a trip.

### numerical method
**Meaning:** A defined procedure that finds an approximate answer to a math problem using finitely many arithmetic operations, such as integrating a curve or solving an equation with no exact formula. Each method has known error behavior, cost and conditions under which it fails.
**Usage:** "There's no formula for this integral, so pick a numerical method and check the error."
**Related:** algorithm, approximation, error (numerical error), convergence
**Plain:** A numerical method is a recipe for getting a very good estimate when a math problem can't be solved exactly.
**Simple:** To measure the area of a lake on a map, cover it with small squares and count them.

### solver
**Meaning:** The part of a simulation code, or a library, that computes the unknowns of the equations, for example a linear system or the next state in time. Users choose the solver and its settings, and that choice often decides speed and whether the run succeeds at all.
**Usage:** "Switch the pressure solver to multigrid, the default one needs thousands of iterations."
**Related:** iterative solver, direct solver, preconditioner, convergence tolerance
**Plain:** A solver is the piece of a program that actually does the hard math and produces the answers.
**Simple:** In a puzzle, the model is the printed grid and the clues, and the solver is whoever fills in the boxes.

### algorithm
**Meaning:** An exact sequence of computational steps for solving a scientific problem, judged by how its work and memory grow with problem size, how accurate and stable it is, and how well it runs in parallel. A better algorithm often gains more than faster hardware.
**Usage:** "We didn't buy more nodes, we changed the algorithm from all pairs to a neighbor list."
**Related:** numerical method, computational cost (time complexity), stability, parallel computing
**Plain:** An algorithm is a precise set of steps the computer follows. Two sets of steps can give the same answer while one is far faster.
**Simple:** Finding a name in a phone book by opening the middle and halving beats reading every page from the start.

### parameter (model parameter)
**Meaning:** A number that describes the system being modeled and stays fixed during one run, such as viscosity, a reaction rate or material stiffness. Parameters are measured, taken from literature or fitted to data, and changing them changes the model's behavior.
**Usage:** "Double the diffusivity parameter and see how much faster the front moves."
**Related:** variable (state variable), input deck / case files, uncertainty, curve fitting
**Plain:** A parameter is a setting of the model that you choose before starting, like how thick a liquid is.
**Simple:** When baking, the oven temperature is set once, and a different setting gives a different cake.

### variable (state variable)
**Meaning:** A quantity the simulation computes and updates as it runs, such as temperature, velocity or concentration at every grid point. Together the state variables describe the system completely enough to compute what happens next.
**Usage:** "We track five state variables per cell, so memory grows quickly with resolution."
**Related:** parameter (model parameter), restart files, initial conditions, degrees of freedom (DOF)
**Plain:** A state variable is something that keeps changing while the simulation runs and that the computer keeps track of.
**Simple:** On a car trip, position, speed and fuel level keep changing, while the size of the tank stays the same.

### time step (dt, timestep)
**Meaning:** The amount of simulated time the computation advances in one update. A smaller step is usually more accurate and stable but needs more steps to cover the same period, and some methods have a strict maximum step.
**Usage:** "Halve dt and rerun, I want to know if that peak is real."
**Related:** CFL condition, adaptive time stepping, stability, step size too large
**Plain:** The time step is how far the simulation jumps forward each time. Small jumps are safer but slower.
**Simple:** A flipbook with more pages per second shows a bouncing ball's motion more faithfully, but takes longer to draw.

### iteration
**Meaning:** One pass of a solver loop that takes the current guess and produces a better one. Iterations repeat until the remaining error is below the tolerance or a limit is reached, and the iteration count is a main measure of solver cost.
**Usage:** "After the mesh refinement, each solve takes 400 iterations instead of 50."
**Related:** convergence, initial guess, convergence tolerance, maximum iterations reached
**Plain:** An iteration is one round of trying to improve an answer. The computer does many rounds until the answer is good enough.
**Simple:** Tuning a guitar string: pluck, listen, turn the peg a little, and repeat until it sounds right.

### convergence
**Meaning:** The property that computed results approach a fixed answer as the solver iterates more or as the grid and time step get finer. A converged iteration does not prove the answer is accurate, since the grid or model can still be wrong.
**Usage:** "The drag value stopped changing between the two finest meshes, so we have convergence."
**Related:** divergence (solver blow-up), residual, mesh convergence study, convergence tolerance
**Plain:** Convergence means the numbers stop changing in any important way as you keep working or add more detail.
**Simple:** Each closer look at a ruler gives a slightly better reading, until further looks change nothing you care about.

### divergence (solver blow-up)
**Meaning:** A run where errors or values keep growing instead of settling, often ending in enormous numbers, Inf or NaN. Typical causes are a time step above the stability limit, a poor initial guess, bad mesh cells or wrong boundary conditions.
**Usage:** "The run blew up at step 300, the velocities hit NaN right after the inlet opened."
**Related:** convergence, stability, NaN / Inf propagation, step size too large
**Plain:** The calculation goes off the rails: the numbers get bigger and bigger until they make no sense.
**Simple:** A microphone held near its own speaker feeds the sound back louder and louder until it just screeches.

### did not converge (convergence failure)
**Meaning:** A solver message saying the stopping criterion was not met, usually within the allowed number of iterations. The returned values may be close or useless, so check the residual history before using them.
**Usage:** "Don't plot that result, the log says the nonlinear solve did not converge."
**Related:** maximum iterations reached, convergence tolerance, residual, stagnation (solver stagnation)
**Plain:** The program tried, gave up before reaching the promised quality, and is telling you so.
**Simple:** A delivery driver circles the block the allowed number of times, still hasn't found the house and reports back.

### accuracy
**Meaning:** How close a computed result is to the true or reference value. It is limited by the model, the discretization, the solver tolerance, rounding and the input data, and the largest of these errors usually dominates.
**Usage:** "More digits won't improve accuracy when the grid is this coarse."
**Related:** error (numerical error), precision vs accuracy, uncertainty, mesh convergence study
**Plain:** Accuracy is how near your answer is to the real one.
**Simple:** A clock that shows seconds but runs ten minutes slow looks exact and is still wrong.

### error (numerical error)
**Meaning:** The difference between a computed value and the exact solution of the problem being solved. Here it is an expected quantity to estimate and reduce, coming from truncation, iteration and rounding, not a crash or a failed program.
**Usage:** "The error drops by a factor of four each time we halve the spacing, as it should."
**Related:** truncation error, round-off error, discretisation error, convergence
**Plain:** In scientific computing, error means how far off an answer is. Almost every answer is a little off, and the job is to know by how much.
**Simple:** Guessing a jar holds 500 beans when it holds 512 is an error of 12, even though nothing broke.

### approximation
**Meaning:** A deliberately simpler replacement for an exact value, function or piece of physics, chosen because the exact one is unknown or too expensive. A good approximation comes with an idea of when it holds and how large its error is.
**Usage:** "The small angle approximation is fine below ten degrees, beyond that use the full sine."
**Related:** numerical method, error (numerical error), Taylor series, discretisation
**Plain:** An approximation is a close enough stand-in that is much easier to work with.
**Simple:** Saying a trip takes about an hour is enough to plan dinner, without counting every red light.

### resolution (spatial resolution)
**Meaning:** How finely a simulation divides space or time, for example the grid spacing. Features smaller than a few cells cannot be captured, and doubling the resolution in three dimensions needs about eight times the cells and often more time steps too.
**Usage:** "At this resolution the thin boundary layer falls inside a single cell."
**Related:** mesh / grid, cell (grid cell), mesh convergence study, adaptive mesh refinement
**Plain:** Resolution is how much detail the simulation can see. More detail costs much more computing.
**Simple:** A mosaic with tiny tiles can show a face, while one with a few large tiles only shows blobs.

### domain (computational domain)
**Meaning:** The region of space, and sometimes the span of time, in which the equations are solved. Its edges need boundary conditions, and it must be large enough that those artificial edges don't disturb the result.
**Usage:** "Move the outlet further back, the domain is cutting off the wake."
**Related:** boundary conditions, domain decomposition, mesh / grid, initial conditions
**Plain:** The domain is the part of the world the simulation covers. Everything outside it is only described by rules at the edges.
**Simple:** A weather map of one country must still say what wind blows in across its borders.

### cell (grid cell)
**Meaning:** One of the small areas or volumes a mesh divides the domain into. In finite volume codes each cell stores averaged values such as density or temperature, and the cell count largely sets memory use and run time.
**Usage:** "The mesh has twelve million cells, and the worst ones sit in the sharp corner."
**Related:** mesh / grid, finite volume method, mesh node (grid point), element (finite element)
**Plain:** A cell is one tiny box of the space being simulated. The computer keeps a few numbers for each box.
**Simple:** A spreadsheet of room temperatures with one entry per floor tile.

### element (finite element)
**Meaning:** A small piece of a finite element mesh, such as a triangle or tetrahedron, over which the unknown solution is represented by simple functions. Contributions from all elements are assembled into one large system of equations.
**Usage:** "Switch to quadratic elements, the linear ones are far too stiff in bending."
**Related:** finite element method, shape functions, mesh node (grid point), stiffness matrix / mass matrix
**Plain:** An element is a small simple shape used to build up a complicated object, so the math can be done piece by piece.
**Simple:** A curved dome built from many flat triangular panels, each easy to describe on its own.

### mesh node (grid point)
**Meaning:** A point of the mesh where unknown values are stored or computed, such as a corner shared by neighboring elements or a point on a finite difference grid. It is not a compute node, which is a machine in a cluster.
**Usage:** "Print the temperature at the mesh node closest to the sensor."
**Related:** mesh / grid, element (finite element), finite difference method, interpolation
**Plain:** A grid point is one spot in the simulated space where the computer knows the value.
**Simple:** Weather stations measure at certain places, and everything in between has to be estimated from them.

### scalar, vector and tensor
**Meaning:** A scalar is a single number such as temperature, a vector has a size and direction such as velocity, and a tensor relates directions to each other, such as mechanical stress. In code they appear as arrays with different numbers of components.
**Usage:** "Pressure is a scalar, velocity is a vector and the stress is a tensor, so don't store them alike."
**Related:** field (scalar field, vector field), matrix, tensor (multidimensional array), gradient
**Plain:** These are three kinds of quantities: a plain amount, an amount with a direction, and a bigger bundle that depends on which way you look.
**Simple:** Your weight is one number, your walk to the shop has distance and direction, and a squeezed sponge pushes back differently on each face.

### field (scalar field, vector field)
**Meaning:** A quantity that has a value at every point of the domain, such as a temperature field or a wind velocity field. Simulations store it as one array of values over the mesh and write it out for visualization.
**Usage:** "Save the velocity field every hundred steps so we can animate it."
**Related:** scalar, vector and tensor, mesh / grid, gradient, flux
**Plain:** A field is a value given for every place, such as the temperature everywhere in a room.
**Simple:** A weather map with a wind arrow drawn at each town and the spaces between them.

### gradient
**Meaning:** The vector of partial derivatives of a quantity, pointing where it increases fastest, with a length equal to that rate. Gradients drive heat flow and diffusion, and optimizers use them to decide which way to move.
**Usage:** "The temperature gradient near the wall is steep, so refine the mesh there."
**Related:** field (scalar field, vector field), flux, numerical differentiation, automatic differentiation
**Plain:** A gradient tells you which way something rises fastest and how steeply.
**Simple:** Standing on a hillside, the gradient points straight uphill, and it is longer where the slope is steeper.

### flux
**Meaning:** The amount of a quantity such as mass, heat or momentum crossing a surface per unit area and time. Finite volume codes compute a flux at every cell face, so what leaves one cell enters its neighbor.
**Usage:** "The totals drift because the flux at that boundary face is computed twice with different values."
**Related:** finite volume method, conservation, gradient, flux limiter
**Plain:** Flux is how much of something flows through a surface in a given time.
**Simple:** Counting people per minute passing through a doorway tells you how fast the room fills up.

### steady state vs transient
**Meaning:** A steady state simulation computes the condition where quantities no longer change with time. A transient one follows how they evolve, which costs more but is needed for start-up, oscillations or anything that never settles.
**Usage:** "Run it steady state first, we only go transient if the residuals keep oscillating."
**Related:** time step (dt, timestep), initial conditions, convergence, oscillating residual
**Plain:** One asks how things look once they have settled down. The other shows how they get there.
**Simple:** A photo of a filled bathtub versus a video of the water pouring in.

### interpolation
**Meaning:** Estimating a value between known data points, such as reading a field at a sensor position that lies between grid points. Linear and spline methods are common, and the choice affects accuracy and smoothness.
**Usage:** "The two meshes don't match, so we use interpolation to map the temperatures across."
**Related:** extrapolation, spline interpolation, bilinear and trilinear interpolation, curve fitting
**Plain:** Interpolation means filling in a value between two measurements by assuming it changes smoothly.
**Simple:** If it was 10 degrees at noon and 14 at two, you guess about 12 at one o'clock.

### extrapolation
**Meaning:** Estimating values outside the range where data or computed results exist, such as predicting beyond the last measured temperature. The error can grow quickly and without warning, because nothing constrains the curve there.
**Usage:** "The fit was made up to 100 bar, anything above that is pure extrapolation."
**Related:** interpolation, curve fitting, uncertainty, Richardson extrapolation
**Plain:** Extrapolation is guessing past the edge of what you have actually seen.
**Simple:** A child who grew fast for two years is not going to be four meters tall at thirty.

### linear vs nonlinear problem
**Meaning:** In a linear problem the response scales with the input and solutions can be added, so one linear system solve is enough. In a nonlinear problem the coefficients depend on the unknown, which requires repeated approximations and may have several solutions or none.
**Usage:** "With temperature-dependent conductivity it turns nonlinear, so wrap the solve in a Newton loop."
**Related:** linear system, Newton method, Picard iteration, initial guess
**Plain:** Linear means twice the push gives twice the effect. Nonlinear means that simple rule breaks, and the answer is harder to find.
**Simple:** A small spring stretches evenly with each added weight, while a rubber band suddenly turns stiff near its limit.

### initial guess
**Meaning:** The starting values an iterative solver improves on. A guess close to the solution, such as the result of the previous time step, saves iterations and can decide whether a nonlinear solve converges at all.
**Usage:** "Use the coarse mesh result as the initial guess and it should converge much faster."
**Related:** iteration, convergence, Newton method, initial conditions
**Plain:** The initial guess is where the computer starts looking for the answer. A good start saves a lot of work.
**Simple:** Searching for your keys goes faster if you start where you last had them.

### closed-form solution (analytical solution)
**Meaning:** An exact solution written with a finite formula, available mostly for simplified problems. Numerical codes are compared against it to verify that the implementation is correct and converges at the expected rate.
**Usage:** "For a straight pipe there's a closed-form solution, so test the code against that first."
**Related:** solution verification vs code verification, manufactured solution, numerical method, error (numerical error)
**Plain:** It is an answer you can write down as a formula and calculate directly, with no trial and error.
**Simple:** The area of a circle has a neat formula, while the area of an ink blot has to be measured piece by piece.

### toy problem
**Meaning:** A deliberately tiny or simplified case used to try out a method or debug code, small enough to run in seconds and to check by hand or against a known answer.
**Usage:** "Get it working on a toy problem with ten cells before you touch the full geometry."
**Related:** closed-form solution (analytical solution), mini-app, unit test for numerical code, production run
**Plain:** A toy problem is a very small practice version of the real task, used to learn and to find mistakes.
**Simple:** A cook tries a new sauce in a small pan before making it for eighty guests.

### back-of-the-envelope estimate
**Meaning:** A quick rough calculation of sizes such as cell count, memory, time steps or expected result, done before or after a simulation. It shows whether a run is feasible and whether the output is plausible.
**Usage:** "My back-of-the-envelope estimate says this needs two terabytes of memory, so rethink the mesh."
**Related:** order of magnitude, computational cost (time complexity), unit error (unit mismatch), memory limit (out of memory)
**Plain:** A rough calculation with round numbers that tells you if something is even roughly possible.
**Simple:** Before a road trip you multiply distance by fuel use in your head to see if the money will do.

### order of magnitude
**Meaning:** The scale of a number to the nearest power of ten. Scientists compare orders of magnitude to spot wrong units, judge whether a term matters and estimate whether a computation is realistic.
**Usage:** "The heat loss is off by three orders of magnitude, check your units."
**Related:** back-of-the-envelope estimate, unit error (unit mismatch), significant figures / decimal digits
**Plain:** It means roughly how big a number is: tens, thousands or millions. One order of magnitude is a factor of ten.
**Simple:** A bike, a car and a jet differ in speed by big jumps, and the exact figure matters less than which jump.

### unit error (unit mismatch)
**Meaning:** A bug where values in different units are combined as if they matched, such as feet with meters or milliseconds with seconds. The code runs without complaint and produces plausible but wrong numbers.
**Usage:** "The drop time is off because the file gives length in millimeters and the solver expects meters."
**Related:** SI units, order of magnitude, dimensionless groups, sign error
**Plain:** Two numbers measured in different ways get mixed up, and the answer is silently wrong.
**Simple:** Following a recipe that says 200 grams while your scale shows ounces ruins the dough.

### SI units
**Meaning:** The International System of Units, built on base units such as the meter, kilogram and second. Using SI consistently inside a code, and converting only at input and output, prevents many conversion bugs.
**Usage:** "Everything inside the solver is in SI units, convert when you read the file."
**Related:** unit error (unit mismatch), dimensionless groups, units (UDUNITS string, unit conventions)
**Plain:** SI is the worldwide standard set of measurement units, the metric system used in science.
**Simple:** A team from several countries agrees to write all lengths in meters, so nobody has to ask.

### high-performance computing (HPC)
**Meaning:** Using clusters, supercomputers and accelerators to solve problems too large or too slow for one ordinary computer. It covers the hardware, the parallel programming and the job scheduling that shares the machines.
**Usage:** "This turbulence case won't fit on a workstation, we need to apply for HPC time."
**Related:** cluster / HPC cluster, parallel computing, supercomputer, job scheduler
**Plain:** HPC means using very powerful groups of computers to do huge calculations.
**Simple:** Moving a whole house takes a crew with trucks, not one person with a backpack.

### parallel computing
**Meaning:** Doing one calculation by splitting it into parts that run at the same time on several cores, GPUs or machines. The parts usually need to exchange data and wait for each other, which limits the speedup.
**Usage:** "With parallel computing the monthly run dropped from four days to three hours."
**Related:** multithreading, distributed computing, speedup, Amdahl's law
**Plain:** The work is divided so many processors handle pieces of it at once and finish sooner.
**Simple:** Several painters each take one wall, though they still have to wait for the shared ladder.

### distributed computing
**Meaning:** Running a computation across separate machines that each have their own memory and cooperate by sending messages over a network. It allows problems larger than one machine's memory, at the price of communication delays.
**Usage:** "The matrix doesn't fit on one node, so this has to be distributed computing with MPI."
**Related:** distributed memory, message passing, domain decomposition, parallel computing
**Plain:** Several computers work on one big job and talk to each other over a network.
**Simple:** Offices in different towns each count their own ballots and phone in the totals.

### serial code (sequential code)
**Meaning:** A program that performs one operation stream on a single core. It is the usual starting point and the reference for measuring speedup, and parts that stay serial limit how much parallelization can help.
**Usage:** "Profile the serial code first, there's no point parallelizing the wrong loop."
**Related:** serial fraction, speedup, loop parallelization, Amdahl's law
**Plain:** A program that does one thing after another, using only one processor.
**Simple:** One person washing, drying and shelving every dish in turn.

### production run
**Meaning:** The full-size simulation whose results will actually be analyzed and reported, as opposed to test and debugging runs. It is launched with frozen code, recorded settings and enough allocated computing time.
**Usage:** "Tag the commit before we start the production run."
**Related:** toy problem, reproducibility, core hour (CPU hour, node hour), debug build
**Plain:** The real run that counts, done after all the practice runs worked.
**Simple:** After the rehearsals comes the performance with the audience.

### core hour (CPU hour, node hour)
**Meaning:** A unit of computing time: one core or one node used for one hour. Clusters grant and bill allocations in these units, so a 100-core job running for two hours costs 200 core hours.
**Usage:** "We have fifty thousand core hours left this quarter, so no more full parameter sweeps."
**Related:** allocation (job allocation), fair-share accounting, walltime, scaling test (scaling study)
**Plain:** It measures how much computer time you used: how many processors times how long.
**Simple:** Three workers for four hours add up to twelve working hours on the bill.

### time to solution
**Meaning:** The elapsed time needed to get a result of the required quality, used to compare methods and machines. Some count only the run itself, others add setup, queue waiting and analysis. It can favor a slower but simpler method or a smaller job that starts sooner.
**Usage:** "The bigger job computes faster but waits a day in the queue, so time to solution is worse."
**Related:** queue wait time / turnaround time, walltime, speedup, performance
**Plain:** It is how long you really wait for your answer, from start to finish.
**Simple:** A fast train that leaves in five hours can get you there later than a slow bus leaving now.

### bottleneck
**Meaning:** The part of a scientific code or system that limits total run time, such as one routine, memory bandwidth, file writing or communication. Speeding up anything else has little effect until the bottleneck is removed.
**Usage:** "The profiler shows the bottleneck is writing output, not the solver."
**Related:** profiling, memory-bound vs compute-bound, communication overhead, optimization (code optimization)
**Plain:** The slowest step that holds everything else back.
**Simple:** A stadium with one open gate fills slowly, however fast people walk once inside.

### throughput
**Meaning:** The amount of scientific work completed per unit time, such as simulations per day or samples analyzed per hour. Many small independent runs often give higher throughput than one run spread over many cores.
**Usage:** "Run sixteen single-core jobs side by side, throughput beats speeding up one of them."
**Related:** job array, embarrassingly parallel, time to solution, parallel efficiency
**Plain:** Throughput is how much gets finished in a given time.
**Simple:** A bakery cares about loaves per morning, not how quickly one particular loaf bakes.

### performance
**Meaning:** How fast and efficiently a scientific code uses hardware, measured by run time, floating-point rate, memory use and parallel efficiency. It matters because it sets the largest problem that can be studied within the available computing time.
**Usage:** "Performance dropped after the refactor, the inner loop no longer vectorizes."
**Related:** profiling, sustained performance, bottleneck, benchmark
**Plain:** How quickly the program gets its work done and how well it uses the machine.
**Simple:** Two cars make the same journey, and one needs half the time and fuel.

### optimization (code optimization)
**Meaning:** Changing code so it runs faster or uses less memory while giving results that are still correct, for example by improving the algorithm, memory access order or vectorization. It starts with measuring, not guessing. It differs from mathematical optimization.
**Usage:** "Swapping the loop order was the only optimization we needed, it's five times faster."
**Related:** profiling, cache blocking, compiler flag (optimization flag), bottleneck
**Plain:** Making a program quicker or leaner without changing what it works out.
**Simple:** Putting the salt and oil next to the stove saves a walk across the kitchen every time.

### benchmark
**Meaning:** A fixed, documented problem run to measure and compare the speed of codes, libraries or machines. In science the word also covers reference problems with accepted results used to check correctness.
**Usage:** "Run the standard benchmark on the new nodes before we move production there."
**Related:** STREAM benchmark, HPL / HPCG benchmarks, benchmarking methodology, scaling test (scaling study)
**Plain:** A standard test that everyone runs the same way so results can be compared fairly.
**Simple:** Runners timed over the same 100 meter track can be ranked against each other.

### batch processing
**Meaning:** Running programs without anyone interacting with them, usually by submitting scripts to a scheduler that starts them when resources are free. It suits long simulations and large sets of similar files.
**Usage:** "Don't process the 2,000 scans by hand, set up batch processing and check them tomorrow."
**Related:** job scheduler, job submission script, job array, interactive job
**Plain:** You hand the computer a list of tasks and it works through them on its own.
**Simple:** You drop off laundry and pick it up later instead of watching the machine.

### workflow (scientific workflow)
**Meaning:** The chain of steps from input data to published result, such as preprocessing, simulation, analysis and plotting. Workflow tools record dependencies, rerun only what changed and document how each result was made.
**Usage:** "Put the whole workflow into one tool so nobody forgets to rerun the filtering step."
**Related:** data pipeline, reproducibility, dependency (job dependency, --depend), workflow provenance
**Plain:** All the steps, in order, that turn raw material into a finished scientific result.
**Simple:** Soil samples get collected, dried, measured and charted, each step waiting for the one before.

### script (analysis script)
**Meaning:** A short program, often in Python, R or MATLAB, that launches runs or turns raw output into numbers and figures. Keeping it in version control records how each figure was produced.
**Usage:** "Send me the analysis script, not just the plot, so I can rerun it on the new data."
**Related:** Python, workflow (scientific workflow), version control for research code, reproducibility
**Plain:** A small program written to do one job, such as reading results and drawing a chart.
**Simple:** A written list of steps that a helper follows exactly every time new measurements arrive.

### Python
**Meaning:** A general programming language widely used in science for analysis, plotting and steering simulations. Pure Python loops are slow, so heavy math is handed to libraries written in compiled languages, such as NumPy and SciPy.
**Usage:** "Do the setup and plots in Python and keep the inner loops in NumPy."
**Related:** NumPy, SciPy, Numba / Cython, array programming
**Plain:** Python is an easy to read programming language. Scientists use it to control their calculations and look at results.
**Simple:** A conductor waves the baton while trained musicians do the loud work.

### C and C++
**Meaning:** Compiled languages used for the performance-critical parts of simulation codes and many numerical libraries. They give control over memory layout and hardware, and in return the programmer must avoid memory errors. C++ adds classes and templates for larger designs.
**Usage:** "Rewrite the force loop in C++ and call it from Python."
**Related:** Fortran, pybind11 / f2py, segmentation fault, compiler flag (optimization flag)
**Plain:** Two related programming languages that produce very fast programs but demand care.
**Simple:** A manual gearbox lets a skilled driver get more out of the car and also lets a careless one stall it.

### research software engineer (RSE)
**Meaning:** A person who combines software engineering with an understanding of research, building, testing and maintaining the code scientists depend on. The work includes performance, packaging, code review and training researchers.
**Usage:** "Ask our RSE to help set up tests before the code grows any further."
**Related:** research code, domain scientist, open-source scientific software, version control for research code
**Plain:** A software developer who works with scientists and keeps their programs reliable.
**Simple:** A lab technician keeps the instruments working so researchers can measure, and this person does that for software.

### research code
**Meaning:** Software written to answer a scientific question, often by one person under time pressure, with few tests or documentation. It becomes risky when others start building results on it.
**Usage:** "It's research code, so expect hard-coded paths and read it before you trust it."
**Related:** legacy code (Fortran 77 code), magic number (hard-coded constant), unit test for numerical code, reproducibility
**Plain:** A program made quickly to get a research answer, not polished for other people.
**Simple:** Scribbled lab notes make sense to their author and puzzle everyone else a year later.

### legacy code (Fortran 77 code)
**Meaning:** Old scientific software still in daily use, often Fortran 77 with fixed-form layout, short names and shared global blocks. Its numerics are usually well validated, so rewrites need careful comparison against old results.
**Usage:** "That legacy code has thirty years of validation behind it, wrap it instead of rewriting it."
**Related:** Fortran, pybind11 / f2py, code coupling script (glue code), unit test for numerical code
**Plain:** Old programs that are hard to change but still trusted and used.
**Simple:** An old stone bridge carries traffic every day, even though nobody would design it that way now.

### library (numerical library)
**Meaning:** A collection of tested, tuned routines for tasks such as linear algebra, Fourier transforms or integration that a program calls. Using one is usually faster and more accurate than writing the math yourself.
**Usage:** "Don't write your own eigenvalue solver, call the library."
**Related:** BLAS, LAPACK, SciPy, PETSc
**Plain:** Ready-made math code that experts wrote and others reuse.
**Simple:** You buy screws from the hardware store instead of forging each one yourself.

### compiler flag (optimization flag)
**Meaning:** An option passed to the compiler that controls how code is translated, such as the optimization level or the target processor. Aggressive flags can reorder floating-point math and change results slightly.
**Usage:** "The results differ between builds because one uses the fast math flag."
**Related:** fast math (-ffast-math), debug build, auto-vectorization, floating-point non-associativity
**Plain:** A switch you set when turning source code into a program, changing how fast and careful it is.
**Simple:** A photocopier set to draft mode finishes sooner but may lose some fine detail.

### debug build
**Meaning:** A version of the program compiled with symbols, little or no optimization and often extra checks such as array bounds and floating-point traps. It runs much slower but points to where wrong values first appear.
**Usage:** "Run the debug build with bounds checking, I suspect we're writing past the array."
**Related:** compiler flag (optimization flag), array out of bounds, segmentation fault, NaN / Inf propagation
**Plain:** A slow, careful version of a program made for hunting mistakes.
**Simple:** A proofreader reads slowly with a ruler under each line to catch what a quick reader misses.

### segmentation fault
**Meaning:** A crash raised when a program touches memory it may not use. In simulation codes it often comes from a wrong array index, a mismatched argument in a Fortran or C call, or stack overflow from large local arrays.
**Usage:** "It segfaults only on the big mesh, probably a large array on the stack."
**Related:** array out of bounds, debug build, integer overflow in NumPy, memory limit (out of memory)
**Plain:** The program reached into memory that wasn't its own and the computer stopped it.
**Simple:** Opening a locker that isn't yours sets off the alarm and ends your visit.

### array out of bounds
**Meaning:** Reading or writing an array position outside its valid range. In C and Fortran without checks it may not crash, and instead silently picks up neighboring values and gives wrong numbers.
**Usage:** "The last cell is garbage because the stencil reads out of bounds on the right edge."
**Related:** off-by-one index (0-based vs 1-based), segmentation fault, ghost point, debug build
**Plain:** The program asks for item number eleven in a list of ten and may quietly get nonsense.
**Simple:** Counting one step too many on a staircase, your foot lands on whatever happens to be there.

### unit test for numerical code
**Meaning:** A small automated test of one function, comparing its output with a known value within a tolerance rather than exactly. Good cases include analytic solutions, symmetry, conservation and expected convergence order.
**Usage:** "Add a unit test that integrates a straight line, the trapezoid rule must get it exactly."
**Related:** convergence tolerance, floating-point comparison, closed-form solution (analytical solution), manufactured solution
**Plain:** A tiny automatic check that one piece of a program still calculates correctly, allowing for small rounding differences.
**Simple:** You check a scale with a known one kilogram weight and accept a reading a gram off.

### version control for research code
**Meaning:** Tracking every change to scientific code and settings, typically with Git, and recording the commit used for each run. That lets anyone rebuild the exact program behind a result and find when behavior changed.
**Usage:** "Which commit made figure three? Write the hash into the output file from now on."
**Related:** reproducibility, provenance, research code, workflow (scientific workflow)
**Plain:** A system that remembers every past version of the program, so you can always go back.
**Simple:** A cook who dates every change to a recipe knows which version made last month's good cake.

### environment variable (OMP_NUM_THREADS)
**Meaning:** A named setting provided by the shell or job script that a program or library reads when it starts. OMP_NUM_THREADS sets how many threads OpenMP uses, and a wrong value can oversubscribe cores or leave them idle.
**Usage:** "Export OMP_NUM_THREADS in the job script, or every rank will grab all the cores."
**Related:** OpenMP, oversubscription, job submission script, NumPy threading (BLAS threads)
**Plain:** A setting given to a program from outside, without changing its code.
**Simple:** A note on the office door says how many desks to use today.

### command line
**Meaning:** A text interface where you type commands to run programs, move files and submit jobs. It is the normal way to work on remote clusters, and typed commands can be saved in scripts and repeated.
**Usage:** "There's no window to click on the cluster, you do everything from the command line."
**Related:** SSH, job submission script, environment variable (OMP_NUM_THREADS), terminal multiplexer (tmux, screen)
**Plain:** A screen where you control the computer by typing instead of clicking.
**Simple:** Ordering by telling the waiter exactly what you want instead of pointing at pictures.

### SSH
**Meaning:** Secure Shell, the encrypted protocol used to log in to a cluster's login node, run commands and copy files from your own computer. Key pairs are commonly used instead of passwords.
**Usage:** "SSH into the login node and check whether your job is still pending."
**Related:** compute node / login node / data-transfer node (DTN), command line, remote desktop and port forwarding, data transfer
**Plain:** A safe way to use a faraway computer by typing commands to it over the network.
**Simple:** A locked private phone line to the computer room, where only your key opens the call.

### remote desktop and port forwarding
**Meaning:** Ways to view graphical tools running on a cluster: a remote desktop streams a whole screen, while port forwarding tunnels one service, such as a notebook server, through SSH to your local browser.
**Usage:** "Forward the notebook port over SSH and open it in your browser."
**Related:** SSH, Open OnDemand, interactive job, compute node / login node / data-transfer node (DTN)
**Plain:** They let you see and click on programs that actually run on a distant computer.
**Simple:** Watching a live camera feed of your garden on your phone, with the garden staying where it is.

### terminal multiplexer (tmux, screen)
**Meaning:** A program that keeps terminal sessions running on the remote machine, with several windows, even when your connection drops. You detach and later reattach to find processes still going. It does not replace the job scheduler for heavy computing.
**Usage:** "Start the download inside tmux so closing your laptop doesn't kill it."
**Related:** SSH, command line, interactive job, job scheduler
**Plain:** It keeps your remote work running after you disconnect, so you can pick it up again.
**Simple:** You leave a workshop with your tools laid out and find them exactly so the next morning.

### build system (CMake, Make)
**Meaning:** Tools that compile and link a project, rebuilding only what changed. CMake generates build files and finds libraries such as MPI or BLAS on each machine, and Make runs the compile rules.
**Usage:** "CMake picks up the wrong MPI, load the right module and configure again."
**Related:** compiler toolchain (GCC, Intel, LLVM), software modules / environments, Spack / EasyBuild, debug build
**Plain:** Software that turns source code into a working program by running the right steps in the right order.
**Simple:** Flat-pack instructions that only ask you to redo the drawer you changed, not the whole wardrobe.

### compiler toolchain (GCC, Intel, LLVM)
**Meaning:** A compiler together with the linker, runtime and matching libraries used to build a scientific code. Clusters offer several, and mixing parts from different toolchains can cause link errors or different performance and results.
**Usage:** "Build with one toolchain throughout, that Fortran module file won't load in another compiler."
**Related:** build system (CMake, Make), software modules / environments, compiler flag (optimization flag), Fortran
**Plain:** The matching set of tools that turns code into a program.
**Simple:** Drill, bits and charger from one brand fit together, while mixing brands often fails.

### reproducibility
**Meaning:** The ability of others, or you later, to obtain the same results from the same code, data and settings. It needs recorded versions, inputs, random seeds and environment, and parallel runs may only match within rounding differences.
**Usage:** "For reproducibility, archive the inputs, the commit hash and the module list with the results."
**Related:** replicability, provenance, version control for research code, random number generator (PRNG)
**Plain:** Someone else can repeat your calculation exactly and get what you got.
**Simple:** A recipe precise enough that a friend bakes the same cake in their kitchen.

### replicability
**Meaning:** Whether an independent study, with new data and often its own code or method, reaches a consistent conclusion. It tests the scientific claim itself, not just the original computation. Some fields swap the definitions of replicability and reproducibility.
**Usage:** "We can rerun their scripts, but replicability means a new experiment shows the effect too."
**Related:** reproducibility, open science, sample size, p-hacking
**Plain:** Other people do the study again from scratch and find the same thing.
**Simple:** A second baker writes their own recipe and still finds that resting the dough improves the bread.

### open science
**Meaning:** The practice of making publications, data, code and methods openly available so others can check and reuse them, within limits set by privacy, safety and licensing.
**Usage:** "The funder requires open science, so the code and data go public with the paper."
**Related:** FAIR data, open-source scientific software, reproducibility, DOI / persistent identifier (PID)
**Plain:** Sharing research openly so anyone can read it, check it and build on it.
**Simple:** A chef publishes the recipe along with the photo of the dish.

### open-source scientific software
**Meaning:** Research software published under a license that lets anyone use, inspect, modify and share it. Communities maintain widely used solvers and analysis tools, and citing them helps their authors get credit and funding.
**Usage:** "We extended an open-source solver and sent the new boundary condition back upstream."
**Related:** open science, research software engineer (RSE), licence / rights metadata, library (numerical library)
**Plain:** Science programs whose code is free for anyone to see, use and improve.
**Simple:** A community garden where anyone may pick, and many help with the weeding.

### random number generator (PRNG)
**Meaning:** An algorithm producing a sequence that behaves statistically like random numbers but is fully determined by its seed. Simulations record the seed to repeat runs and give each parallel worker an independent stream.
**Usage:** "All the ranks use the same seed, so the random number generator gives identical samples."
**Related:** Monte Carlo integration, deterministic vs stochastic model, reproducibility, uniform distribution
**Plain:** A formula that makes numbers look random, yet repeats them exactly if you start it the same way.
**Simple:** A shuffled playlist that comes out in the same order whenever you enter the same starting code.

### deterministic vs stochastic model
**Meaning:** A deterministic model gives the same output for the same inputs. A stochastic model includes randomness, such as molecular noise or random arrivals, so many runs are needed to describe the spread of outcomes.
**Usage:** "With so few molecules the deterministic model misleads, switch to the stochastic one."
**Related:** random number generator (PRNG), stochastic differential equation, Monte Carlo error (standard error), probability distribution
**Plain:** One kind always gives the same answer. The other includes chance, so each run can differ.
**Simple:** A calculator adding your bill is always the same, while rolling dice for a board game is not.

### uncertainty
**Meaning:** The range within which a result could reasonably lie, arising from measurement noise, uncertain parameters, model assumptions and numerical error. Reporting it tells readers how much a number can be trusted.
**Usage:** "The two results differ by less than the uncertainty, so don't claim an improvement."
**Related:** error bar, confidence interval, sample size, error (numerical error)
**Plain:** It says how unsure you are about an answer, as a range around it.
**Simple:** A forecast of 20 degrees give or take two tells you more than just 20.

### error bar
**Meaning:** A line on a plotted point showing the spread or uncertainty of the value. The caption should say whether it shows standard deviation, standard error or a confidence interval, since these differ greatly in size.
**Usage:** "Add error bars and say what they are, otherwise the difference looks more solid than it is."
**Related:** uncertainty, confidence interval, Monte Carlo error (standard error), box plot
**Plain:** The little line above and below a dot on a graph, showing how far the true value might be.
**Simple:** An arrival time shown as a window on your parcel tracker instead of a single minute.

### outlier
**Meaning:** A data point far from the rest. It may be an instrument fault, a recording mistake or a real rare event, so investigate it and document any removal instead of deleting it quietly.
**Usage:** "That one outlier drags the whole fit upward, check the lab notes for that sample."
**Related:** box plot, data cleaning, noise (measurement noise), mean, median and standard deviation
**Plain:** A value that doesn't look like the others.
**Simple:** In a class of ten year olds, one recorded as 45 is either a typo or the teacher.

### noise (measurement noise)
**Meaning:** Random variation in measured or computed data that is not the effect being studied, caused by sensors, environment or random sampling. Averaging and filtering reduce it, but heavy filtering can also remove real features.
**Usage:** "The small peaks are just noise, average more traces before you interpret them."
**Related:** signal-to-noise ratio (SNR), moving average (rolling mean), filtering, uncertainty
**Plain:** Random jitter in data that hides what you want to see.
**Simple:** Static on a radio makes the song harder to hear without being part of it.

### signal-to-noise ratio (SNR)
**Meaning:** How strong the effect of interest is compared with the random variation around it, often given in decibels. Averaging independent measurements improves it roughly with the square root of their number.
**Usage:** "The SNR is too low to fit two peaks, record four times longer."
**Related:** noise (measurement noise), sample size, peak detection (find_peaks), power spectral density
**Plain:** A measure of how clearly the real thing stands out from the random clutter.
**Simple:** A friend's voice is easy to follow in a quiet room and lost at a loud concert.

### number crunching
**Meaning:** Informal term for heavy arithmetic on large amounts of data, such as solving big systems or processing millions of measurements, where processor and memory speed dominate the run time.
**Usage:** "The number crunching happens on the cluster, the laptop only draws the plots."
**Related:** high-performance computing (HPC), memory-bound vs compute-bound, FLOPS, batch processing
**Plain:** A casual way of saying the computer is doing masses of calculations.
**Simple:** Adding up every receipt a supermarket printed in a year.

### garbage in, garbage out
**Meaning:** The principle that wrong or poor input, such as bad measurements, wrong boundary conditions or a broken mesh, produces untrustworthy results however good the solver is. Converged, colorful output does not show the inputs were right.
**Usage:** "The solver converged beautifully on the wrong density. Garbage in, garbage out."
**Related:** data cleaning, quality control, unit error (unit mismatch), accuracy
**Plain:** If you feed a computer wrong information, it gives you wrong answers, even if they look impressive.
**Simple:** A navigation app given the wrong address guides you perfectly to the wrong house.

### curse of dimensionality
**Meaning:** The way cost and data needs grow explosively as the number of variables rises. A grid with 10 points per direction needs ten billion points in ten dimensions, which is why sampling methods such as Monte Carlo are used.
**Usage:** "A full grid over eight parameters is hopeless, that's the curse of dimensionality."
**Related:** Monte Carlo integration, computational cost (time complexity), degrees of freedom (DOF), principal component analysis (PCA)
**Plain:** Every extra quantity you vary multiplies the work, so the total soon becomes impossible.
**Simple:** A lock with two dials is quick to try out, while one with twelve dials takes lifetimes.

### computational cost (time complexity)
**Meaning:** How the work of a method grows with problem size, often written in big O notation. A dense direct solve grows with the cube of the unknowns, so ten times the unknowns means about a thousand times the work.
**Usage:** "The computational cost is cubic, so this approach dies past a few tens of thousands of unknowns."
**Related:** algorithm, degrees of freedom (DOF), curse of dimensionality, sparse matrix
**Plain:** How much more work the computer needs when the problem gets bigger.
**Simple:** In a room where everyone shakes hands with everyone, doubling the guests roughly quadruples the handshakes.

### degrees of freedom (DOF)
**Meaning:** The number of independent unknowns a discretized problem solves for, roughly the number of mesh points times the variables per point, minus those fixed by constraints. It is a common measure of problem size.
**Usage:** "The model has three million degrees of freedom, a direct solver will run out of memory."
**Related:** mesh node (grid point), variable (state variable), memory limit (out of memory), computational cost (time complexity)
**Plain:** The count of separate numbers the computer has to work out.
**Simple:** A form with many blank boxes: the ones already printed in need no answer, the empty ones do.

### memory limit (out of memory)
**Meaning:** The maximum memory a job may use, set by the hardware or the scheduler request. When arrays exceed it, allocation fails or the job is killed, often partway through after the solver builds its largest structures.
**Usage:** "The job was killed for out of memory, ask for more per CPU or spread it over two nodes."
**Related:** memory request (--mem, --mem-per-cpu), footprint (memory footprint), GPU out of memory, distributed memory
**Plain:** The data no longer fits in the computer's working memory, so the program is stopped.
**Simple:** A desk too small for all the papers, which start falling off the edge.

### error accumulation
**Meaning:** The way small rounding or truncation errors add up or amplify over many operations or time steps, so a run that looks fine early can drift badly later. Stable, conservative methods keep the growth in check.
**Usage:** "Energy drifts after a million steps, that's error accumulation from the integrator."
**Related:** round-off error, global error, symplectic integrator, compensated summation
**Plain:** Tiny mistakes made over and over can add up to a big one.
**Simple:** A watch that gains one second a day is minutes off by the end of the year.

### second-order accurate
**Meaning:** Describes a method whose error shrinks with the square of the step size or grid spacing once steps are small enough. Halving the spacing cuts the error to about a quarter.
**Usage:** "The interior scheme is second-order accurate, but the boundary drags the whole thing to first order."
**Related:** convergence order, observed order of accuracy, truncation error, convergence plot (log-log plot)
**Plain:** A quality label: make the steps half as big and the mistake becomes four times smaller.
**Simple:** Doubling your effort in tracing a curve with straight pieces leaves only a quarter of the gap.

### convergence plot (log-log plot)
**Meaning:** A graph of error against grid spacing or step size with both axes logarithmic. Points of a well-behaved method form a straight line whose slope is the observed order of accuracy.
**Usage:** "The convergence plot has slope one, so something in the code is only first order."
**Related:** second-order accurate, observed order of accuracy, mesh convergence study, machine precision floor
**Plain:** A chart showing how quickly the mistake gets smaller as you add detail. A steeper line is better.
**Simple:** Tracking your darts' distance from the center after each round of practice shows how fast you improve.

### machine precision floor
**Meaning:** The level below which error stops falling because floating-point rounding dominates. On a convergence plot the curve flattens or rises again, and refining further only wastes time.
**Usage:** "The residual sits at the precision floor, asking for a tighter tolerance is pointless."
**Related:** machine epsilon, round-off error, convergence plot (log-log plot), double precision
**Plain:** Computers keep only so many digits, so an answer can't get more exact than that.
**Simple:** With a ruler marked in millimeters, measuring again and again won't reveal a thousandth of a millimeter.

### ghost point
**Meaning:** An artificial grid point just outside the domain whose value is set from the boundary condition, so the same stencil can be applied at the edge as inside. It exists only for the calculation.
**Usage:** "Set the ghost point to mirror its neighbor and you get a zero-gradient wall."
**Related:** boundary conditions, stencil, ghost cell / ghost zone, Neumann boundary condition
**Plain:** A made-up extra point past the edge that helps the math treat the edge like everywhere else.
**Simple:** A practice partner stands just outside the court so the player at the line can train normally.

### source term (forcing term)
**Meaning:** The part of an equation that adds or removes a quantity inside the domain, such as heat from a reaction, gravity on a fluid or an external load on a structure.
**Usage:** "Put the laser heating in as a source term in the energy equation."
**Related:** partial differential equation, conservation, manufactured solution, flux
**Plain:** Whatever pumps something in or drains it away in the model.
**Simple:** A tap filling a sink and a drain emptying it, while the water sloshes around inside.

### symbolic vs numerical computation
**Meaning:** Symbolic computation manipulates expressions exactly, giving formulas such as a derivative or a factored polynomial. Numerical computation works with finite-precision numbers, giving approximate values but handling problems far too complex for formulas.
**Usage:** "Derive the Jacobian symbolically, then evaluate it numerically inside the solver."
**Related:** computer algebra system, numerical method, automatic differentiation, closed-form solution (analytical solution)
**Plain:** One works with letters and exact formulas, the other with actual numbers that are rounded a little.
**Simple:** Writing one third as a fraction keeps it exact, while 0.333 on a receipt is slightly short.

### convergence rate (linear, quadratic convergence)
**Meaning:** How fast an iteration's error shrinks. Linear convergence cuts it by a roughly constant factor each step, while quadratic convergence roughly doubles the number of correct digits per step once close to the solution.
**Usage:** "Newton should converge quadratically near the end, linear behavior means your Jacobian is wrong."
**Related:** Newton method, Picard iteration, convergence, spectral radius
**Plain:** It describes how quickly each new attempt gets closer to the answer.
**Simple:** Halving the remaining distance each time is steady progress, while doubling the correct digits each time finishes in a few steps.

### stagnation (solver stagnation)
**Meaning:** An iterative solver stops making meaningful progress while the residual is still above the tolerance. Common causes are a weak preconditioner, a nearly singular matrix, restarting too often or reaching the precision limit.
**Usage:** "GMRES stagnates after every restart, try a better preconditioner or a longer restart."
**Related:** residual, preconditioner, did not converge (convergence failure), GMRES
**Plain:** The calculation gets stuck and stops improving before it is good enough.
**Simple:** A car spinning its wheels in mud uses fuel without getting any closer to home.

### oscillating residual
**Meaning:** A residual that rises and falls in a repeating or erratic pattern instead of decreasing steadily. It can point to overshooting updates, poor mesh cells or flow that is truly unsteady and has no steady solution.
**Usage:** "The residual keeps oscillating, lower the relaxation factor or run it transient."
**Related:** under-relaxation (relaxation factor), steady state vs transient, residual, convergence
**Plain:** The measure of how wrong the answer is keeps going up and down instead of getting smaller.
**Simple:** Someone adjusting a shower tap too eagerly swings between too hot and too cold.

### maximum iterations reached
**Meaning:** A notice that the solver stopped because it hit the iteration cap, not because it met the tolerance. Raising the cap helps only if the residual was still steadily falling.
**Usage:** "It says maximum iterations reached, look at the residual curve before you just raise the limit."
**Related:** did not converge (convergence failure), iteration, convergence tolerance, stagnation (solver stagnation)
**Plain:** The computer ran out of allowed attempts before the answer was good enough.
**Simple:** A game gives you ten guesses, and after the tenth it ends whether or not you got it.

### under-relaxation (relaxation factor)
**Meaning:** Applying only a fraction of each computed update, controlled by a factor below one, to keep a nonlinear or coupled iteration from overshooting. Smaller values are safer but converge more slowly.
**Usage:** "Drop the pressure under-relaxation to 0.3 and see if it stops blowing up."
**Related:** SIMPLE algorithm, Picard iteration, line search / damping, oscillating residual
**Plain:** Taking smaller steps toward the answer so you don't overshoot it.
**Simple:** Turning a steering wheel gently instead of yanking it keeps the car from weaving.

### step size too large
**Meaning:** A time step that exceeds what the method can handle, giving oscillations, blow-up or smooth but inaccurate results. Explicit methods have a stability limit that shrinks as the grid gets finer.
**Usage:** "You refined the mesh but kept dt, so the step size is too large now."
**Related:** CFL condition, adaptive time stepping, explicit vs implicit time stepping, divergence (solver blow-up)
**Plain:** The simulation jumps too far at once and loses track of what happens in between.
**Simple:** Running down stairs three at a time works until you miss one and tumble.

### stiff solver (solve_ivp stiff method)
**Meaning:** An integrator, usually implicit, for problems mixing very fast and slow changes, where explicit methods would need tiny steps for stability. In SciPy's solve_ivp, choose Radau, BDF or LSODA instead of the default RK45.
**Usage:** "The reaction system crawls with RK45, switch solve_ivp to BDF."
**Related:** stiffness, BDF, explicit vs implicit time stepping, Rosenbrock method
**Plain:** A special tool for simulations where some things happen in a flash and others very slowly.
**Simple:** Filming a plant grow while a hummingbird hovers beside it: you take one picture an hour instead of following every wingbeat.

### magic number (hard-coded constant)
**Meaning:** An unexplained numeric literal in scientific code, such as a bare 9.81 or 0.37, whose meaning, units and source are unknown. Naming it as a constant or input parameter makes it checkable and changeable.
**Usage:** "What's this magic number 1.4? Name it and note where it comes from."
**Related:** parameter (model parameter), input deck / case files, unit error (unit mismatch), research code
**Plain:** A number typed into a program with no hint of what it stands for.
**Simple:** A recipe that just says add 7, without saying of what or why.

### off-by-one index (0-based vs 1-based)
**Meaning:** A mistake of one position in array indices or loop limits. It is common when moving code between Python or C, which start counting at 0, and Fortran or MATLAB, which start at 1 by default.
**Usage:** "The ported loop skips the first cell, classic off-by-one from the MATLAB version."
**Related:** array out of bounds, array slicing, legacy code (Fortran 77 code), debug build
**Plain:** The program is one item off because some languages count from zero and others from one.
**Simple:** In some countries the first floor is at street level, in others it is one flight up.

### sign error
**Meaning:** A plus or minus the wrong way round in an equation or its code, such as a force pushing where it should pull. It can cause growth instead of damping or results that mirror the expected ones.
**Usage:** "Heat is flowing from cold to hot, look for a sign error in the flux."
**Related:** unit error (unit mismatch), manufactured solution, conservation, divergence (solver blow-up)
**Plain:** A mix-up between adding and subtracting, which can turn a result upside down.
**Simple:** Entering a payment as income makes your account look richer every time you spend.

### code coupling script (glue code)
**Meaning:** A small program that connects separate simulation tools, converting formats and units, passing results between them and controlling the order of runs, for example linking a fluid solver to a structural one.
**Usage:** "The glue code maps wall pressures onto the structural mesh after each step."
**Related:** workflow (scientific workflow), interpolation, Python, script (analysis script)
**Plain:** The small program in the middle that lets two big programs work together.
**Simple:** An interpreter between two experts who don't share a language passes each answer on to the other.

### domain scientist
**Meaning:** A researcher whose expertise is the subject being studied, such as climate, materials or biology. They judge which physics matters and whether results make sense, often working with computing specialists who build the software.
**Usage:** "Show the plots to the domain scientist before we celebrate, the values may be unphysical."
**Related:** research software engineer (RSE), numerical model, research code, garbage in, garbage out
**Plain:** The expert in the science itself, as opposed to the expert in the computing.
**Simple:** When designing a kitchen, the chef knows what cooking needs and the builder knows how to fit it.

### Octave
**Meaning:** GNU Octave is free, open-source software for numerical computing with a language largely compatible with MATLAB. Many scripts run unchanged, though some toolboxes and newer functions are missing.
**Usage:** "No license on this machine, try the script in Octave."
**Related:** MATLAB, Simulink, NumPy, open-source scientific software
**Plain:** A free program for math and data that understands much of the language used by MATLAB.
**Simple:** A free word processor that opens most files from the paid one, with a few features not carrying over.

### Simulink
**Meaning:** A MathWorks tool for modeling and simulating dynamic systems as connected block diagrams, widely used for control and signal processing. It can also generate code for embedded targets with add-on products.
**Usage:** "Build the controller in Simulink and test it against the plant model first."
**Related:** MATLAB, ordinary differential equation, numerical model, stiff solver (solve_ivp stiff method)
**Plain:** A program where you draw a system as boxes and arrows and then watch how it behaves over time.
**Simple:** Snapping together a toy track of pipes and valves on screen to see where the water ends up.

### Maple and Wolfram Language
**Meaning:** Commercial systems for symbolic and numerical mathematics. The Wolfram Language is the basis of Mathematica. Both can simplify expressions, solve equations exactly, integrate, plot and generate code.
**Usage:** "Let Maple do the algebra and export the expression to Fortran."
**Related:** computer algebra system, symbolic vs numerical computation, MATLAB, closed-form solution (analytical solution)
**Plain:** Two programs that can do algebra and calculus with symbols, not only with numbers.
**Simple:** A tireless math tutor who rearranges pages of formulas without slipping up on a minus.

### Burgers' equation
**Meaning:** A simple nonlinear equation combining advection with optional diffusion. Smooth starting profiles can steepen into shock fronts, so it is a standard test for numerical schemes.
**Usage:** "Try the new limiter on Burgers' equation before you put it in the flow solver."
**Related:** shock capturing, advection equation, Riemann problem (Sod shock tube), toy problem
**Plain:** A small practice equation whose waves can pile up into a sharp jump, which is hard to compute well.
**Simple:** Faster cars behind slower ones bunch up into an abrupt traffic jam on a smooth road.

### Riemann problem (Sod shock tube)
**Meaning:** An initial value problem with two constant states separated by a jump. The Sod shock tube is a standard gas dynamics case with a known solution containing a shock, a contact discontinuity and an expansion fan.
**Usage:** "Run the Sod shock tube and check that the contact isn't smeared all over."
**Related:** Godunov scheme / Riemann solver, shock capturing, Burgers' equation, numerical diffusion
**Plain:** A test where high and low pressure gas are suddenly allowed to meet. The right answer is known, so codes can be checked.
**Simple:** Remove the wall between a crowded room and an empty one and watch the crowd surge through.

### lid-driven cavity
**Meaning:** A standard flow test in which fluid fills a closed box whose top wall slides sideways, creating a swirl. Published reference results make it a common first check for new CFD solvers.
**Usage:** "Get the lid-driven cavity to match the reference profiles before trying anything fancy."
**Related:** projection method, SIMPLE algorithm, benchmark, boundary conditions
**Plain:** A classic practice case: liquid in a square box stirred by a moving lid.
**Simple:** Dragging a flat hand across the top of a full tub makes the water below roll around.

### diffusion
**Meaning:** The spreading of heat, particles or momentum from where there is more to where there is less, driven by random motion. It is modeled with a second spatial derivative and smooths out sharp differences.
**Usage:** "Diffusion dominates at this scale, so the sharp front is gone within a few steps."
**Related:** heat equation, diffusion number, numerical diffusion, convection-diffusion equation
**Plain:** Things naturally spread out until they are evenly mixed.
**Simple:** A drop of ink in still water slowly tints the whole glass.
