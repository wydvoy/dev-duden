# Simulation Engineering

### physics engine (simulation engine)
**Meaning:** Software integrating governing equations, time stepping, and I/O for a class of physical systems.
**Usage:** "Pick a physics engine that exposes checkpointing and restart, not just pretty output."
**Related:** solver, time integration, meshing, verification and validation
**Plain:** Software that steps the equations describing a kind of physical system forward through time, and handles reading inputs and saving results.
**Simple:** In a game you drop a ball. Each frame, the program works out gravity and bounces and moves the ball a little further.

### computational fluid dynamics (CFD)
**Meaning:** Numerical simulation of fluid flow governed by mass, momentum, and energy conservation equations.
**Usage:** "Run CFD on the wing at three angles of attack for the design sweep."
**Related:** Navier-Stokes equations, turbulence modelling, mesh generation, finite volume method
**Plain:** Using computers to simulate how liquids and gases flow, by solving equations that keep mass, momentum (motion) and energy balanced.
**Simple:** Before building a car, the computer shows colored lines of air streaming over its shape, revealing where the air swirls behind it.

### computational structural mechanics (CSM, CSD)
**Meaning:** Simulation of stresses and deformations in solids under loads, dynamics, and contact.
**Usage:** "CSM predicted the bracket yielding at two-thirds of the proof load."
**Related:** finite element method, nonlinear elasticity, contact mechanics, fatigue analysis
**Plain:** Simulating how solid parts stretch, bend and come under stress when loads push on them, including moving parts and parts pressing against each other.
**Simple:** On screen, a shelf bracket turns red where it strains most as heavier and heavier books are stacked on it.

### molecular dynamics (MD)
**Meaning:** Simulating atomic motion by integrating Newton's equations with interatomic potentials.
**Usage:** "MD runs show the interface debonding before any continuum model does."
**Related:** interatomic potential, thermostat, equilibration, Verlet integration
**Plain:** Simulating how atoms move by repeatedly calculating the forces between them and applying Newton's laws of motion.
**Simple:** A screen shows tiny balls jiggling and bumping like billiards, each nudged by its neighbors, as ice slowly turns to water.

### discrete element method (DEM)
**Meaning:** Tracking individual particles interacting by contact forces, used for granular media.
**Usage:** "DEM captures the jamming transition that averaged models miss."
**Related:** particle methods, contact model, granular flow, molecular dynamics
**Plain:** Simulating many separate particles, like sand grains, by tracking each one and the pushes between them when they touch.
**Simple:** A computer drops thousands of digital marbles into a funnel, follows every single one, and shows where they jam.

### Monte Carlo simulation
**Meaning:** Estimating outcomes by random sampling of inputs or stochastic processes.
**Usage:** "Monte Carlo simulation put a confidence interval on the failure probability."
**Related:** stochastic modelling, sampling, uncertainty quantification, Markov chain Monte Carlo
**Plain:** Estimating likely outcomes by running a calculation many times with randomly chosen inputs and looking at the spread of results.
**Simple:** Roll two dice ten thousand times and count how often you get seven, instead of working out the odds by hand.

### Markov chain Monte Carlo (MCMC)
**Meaning:** Sampling from a posterior distribution by constructing a Markov chain with the target as its stationary distribution.
**Usage:** "MCMC calibrated the uncertain conductivity against the three experiments."
**Related:** Monte Carlo simulation, Bayesian inference, sampling, convergence diagnostics
**Plain:** A method for estimating likely values of unknowns from data. A guided random walk hops between candidate values, built so that over time it visits each as often as it is likely.
**Simple:** A hiker wanders a foggy hill, stepping uphill often and downhill sometimes. Where they stood most reveals the hill's shape.

### agent-based modelling (ABM)
**Meaning:** Simulating systems as collections of autonomous agents with local rules and interactions.
**Usage:** "Agent-based modelling reproduced the flocking pattern from three simple rules."
**Related:** discrete-event simulation, stochastic modelling, systems modelling
**Plain:** Simulating a system as many independent individuals, each following simple local rules and reacting to neighbors, to see what overall patterns appear.
**Simple:** Each simulated bird just stays near its neighbors without bumping them, and soon the whole flock swirls together on screen.

### discrete-event simulation (DES)
**Meaning:** Simulating systems whose state changes only at discrete event times, such as queues and logistics.
**Usage:** "Discrete-event simulation found the bottleneck workstation in the line."
**Related:** agent-based modelling, queueing, event scheduling, system dynamics
**Plain:** Simulating a system that changes only at specific moments, like a customer arriving or a job finishing, jumping from one event to the next.
**Simple:** A coffee shop model jumps from customer arrives to order done to next customer arrives, showing where the line grows longest.

### system dynamics
**Meaning:** Modelling stocks, flows, and feedback loops in continuous time, often at policy scale.
**Usage:** "System dynamics linked inventory, hiring, and backlog in one feedback diagram."
**Related:** ODE modelling, feedback loops, discrete-event simulation
**Plain:** Modeling a system as amounts that build up, flows that fill or drain them, and feedback loops, changing smoothly over time, often for big policy questions.
**Simple:** A bathtub fills from the tap and drains below. When it gets too full you turn the tap down, so the water level settles.

### multiphysics (coupled physics)
**Meaning:** Simulations where multiple physical phenomena interact, such as fluid flow with heat transfer and deformation.
**Usage:** "Multiphysics coupling means the temperature field moves the stress field."
**Related:** multiphysics coupling, fluid-structure interaction, conjugate heat transfer
**Plain:** Simulations where several physical effects influence each other, such as flowing fluid, moving heat and parts changing shape, all at once.
**Simple:** A kettle heats, the water starts swirling, and the metal lid expands and rattles, each change affecting the others.

### multiphysics coupling (coupled simulation)
**Meaning:** Exchanging fields between physics solvers and iterating until the coupled solution is consistent.
**Usage:** "Loose multiphysics coupling converged in three exchange iterations per step."
**Related:** multiphysics, operator splitting, co-simulation, fixed-point iteration
**Plain:** Passing results back and forth between separate solvers, each handling one physical effect, and repeating until their answers agree with each other.
**Simple:** Two friends plan a trip: one picks dates, the other books hotels. They swap updates and adjust until dates and hotels fit together.

### fluid-structure interaction (FSI)
**Meaning:** Two-way coupling between fluid flow and deformable structures.
**Usage:** "FSI captured the valve flutter that a one-way load transfer missed."
**Related:** multiphysics coupling, added mass, partitioned coupling, aeroelasticity
**Plain:** Two-way interaction where flowing fluid pushes on a flexible structure, and the structure's bending in turn changes the flow.
**Simple:** Wind bends a flag, and the flag's new shape changes how the wind flows past it, so it keeps flapping.

### conjugate heat transfer (CHT)
**Meaning:** Coupled conduction in solids with convection in fluids at their shared interface.
**Usage:** "Conjugate heat transfer predicts the hot spot the isothermal wall hid."
**Related:** heat transfer, thermal coupling, interface conditions, multiphysics
**Plain:** Simulating heat spreading through solid parts and heat carried away by flowing fluid together, linked where the solid and fluid touch.
**Simple:** Hot coffee warms the mug wall, and air flowing past the mug carries that heat away, both worked out together.

### thermal-structural coupling
**Meaning:** Coupling temperature fields into structural deformation and stress.
**Usage:** "Thermal-structural coupling explained the bolt-load loss after heat-up."
**Related:** multiphysics, thermal expansion, CHT, thermo-mechanical fatigue
**Plain:** Feeding calculated temperatures into a structural simulation, so heating and cooling change how parts expand, deform and come under stress.
**Simple:** A stuck metal jar lid loosens under hot water, because the heat makes the lid grow slightly.

### electro-thermal coupling
**Meaning:** Interaction between electric current, Joule heating, and thermal response.
**Usage:** "Electro-thermal coupling shows the busbar heating itself into higher resistance."
**Related:** Joule heating, multiphysics, semiconductor simulation
**Plain:** Electric current heats a conductor as it flows, and the rising temperature changes how the conductor behaves, with each effect feeding the other.
**Simple:** A charging cable warms as power flows through it, and the warmer it gets, the harder it is for power to pass.

### aeroelasticity / flutter simulation
**Meaning:** Simulating interaction between aerodynamic forces and structural vibration, including flutter instability.
**Usage:** "Flutter simulation set the speed limit well below the static-load prediction."
**Related:** fluid-structure interaction, modal analysis, stability margin
**Plain:** Simulating how air forces and a structure's vibrations affect each other, including flutter, where shaking feeds on itself and grows.
**Simple:** Hold a paper strip out of a car window. As the car speeds up, it starts shaking faster and harder.

### co-simulation
**Meaning:** Running coupled simulators from different tools exchanging data through a standard interface such as FMI.
**Usage:** "Co-simulation via FMI let the controls model drive the plant model."
**Related:** multiphysics coupling, functional mock-up unit, partitioned coupling
**Plain:** Running separate simulation programs, often from different tools, together, exchanging data through a shared standard connection such as FMI (Functional Mock-up Interface).
**Simple:** A flight-controls app and a separate airplane app run side by side, passing commands and positions back and forth every moment.

### functional mock-up unit (FMU)
**Meaning:** A packaged model component implementing the Functional Mock-up Interface for co-simulation or model exchange.
**Usage:** "Export the hydraulic model as an FMU so the system simulator can import it."
**Related:** co-simulation, FMI, model exchange, black-box model
**Plain:** A packaged model component built to the FMI (Functional Mock-up Interface) standard, so other simulation tools can plug it in and run it.
**Simple:** A game cartridge works in any console built for that standard, no matter who made the game inside.

### surrogate model (emulator, metamodel)
**Meaning:** A cheap statistical approximation trained on simulation outputs to predict results at new inputs.
**Usage:** "A Gaussian-process surrogate replaced the overnight runs in the optimisation loop."
**Related:** reduced-order model, Gaussian process, design of experiments, response surface
**Plain:** A fast stand-in model trained on results from slow simulations, which predicts results for new inputs without running the full simulation.
**Simple:** Instead of baking a cake for each oven setting, you use a chart from earlier bakes to guess how a new setting will turn out.

### reduced-order model (ROM)
**Meaning:** A low-dimensional approximation of a high-dimensional simulation preserving key dynamics.
**Usage:** "The reduced-order model evaluates in milliseconds versus an hour for the full solver."
**Related:** surrogate model, proper orthogonal decomposition, Galerkin projection, model reduction
**Plain:** A much smaller version of a big simulation that tracks only a few key patterns but keeps its important behavior, so it runs far faster.
**Simple:** A flipbook shows a running horse with just a few key drawings, instead of a whole film.

### proper orthogonal decomposition (POD)
**Meaning:** A data-driven decomposition extracting dominant spatial modes from simulation snapshots.
**Usage:** "POD modes captured 99% of the wake energy in twelve modes."
**Related:** reduced-order model, singular value decomposition, snapshot method, dynamic mode decomposition
**Plain:** A method that looks at many saved simulation results and pulls out the few main patterns across space that explain most of the variation.
**Simple:** From hundreds of wave photos, you find three basic wave shapes that, mixed in different amounts, recreate almost every photo.

### dynamic mode decomposition (DMD)
**Meaning:** Extracting coherent spatiotemporal modes and their frequencies from time-resolved data.
**Usage:** "DMD isolated the shedding frequency directly from the probe signals."
**Related:** POD, spectral analysis, Koopman operator, modal decomposition
**Plain:** Pulling patterns out of data recorded over time, where each pattern moves or repeats at its own frequency (how often it cycles).
**Simple:** Watching a video of a fluttering flag, a tool picks out one slow wave and one fast ripple, and how often each repeats.

### Galerkin projection (POD-Galerkin ROM)
**Meaning:** Building a ROM by projecting governing equations onto POD basis modes.
**Usage:** "Galerkin projection of the Navier-Stokes equations gave a 40-state ROM."
**Related:** reduced-order model, POD, weak form, intrusive model reduction
**Plain:** Building a reduced model by rewriting the original physics equations in terms of a few main patterns found by POD (a method that extracts dominant shapes from results).
**Simple:** Instead of tracking every grain of a sandcastle, you describe it by a few basic shapes and write the rules for how those shapes change.

### intrusive vs non-intrusive ROM
**Meaning:** ROMs derived from governing equations inside the solver versus fitted purely to input/output data.
**Usage:** "A non-intrusive ROM fits the vendor code we cannot modify."
**Related:** reduced-order model, surrogate model, grey-box modelling
**Plain:** An intrusive reduced model is built from the equations inside the simulation program. A non-intrusive one is fitted only to the program's inputs and outputs, without opening it up.
**Simple:** One mechanic opens the engine to study it; another only watches what happens when the pedal is pressed, never lifting the hood.

### snapshot (ROM training snapshot)
**Meaning:** A stored full-order solution state used to build POD bases or train surrogates.
**Usage:** "Collect snapshots across the parameter range before truncating to 30 modes."
**Related:** POD, DMD, training data, design of experiments
**Plain:** A saved full, detailed simulation result at one moment or setting, collected to find a simplified model's patterns or to train a fast stand-in model.
**Simple:** You photograph a melting snowman every hour. Those photos later teach an app to guess how any snowman melts.

### digital twin
**Meaning:** A simulation continuously synchronised with a physical asset using sensor data and updated models.
**Usage:** "The digital twin flags bearing wear weeks before the vibration alarm."
**Related:** surrogate model, data assimilation, predictive maintenance, model updating
**Plain:** A simulation of a real machine or object that keeps updating from that object's live sensor data and refined models, so it tracks what the real thing is doing.
**Simple:** A virtual wind turbine on screen spins and wobbles just like the real one outside, kept in step by readings from the real one.

### verification (code and solution verification)
**Meaning:** Confirming the code correctly solves the mathematical model and quantifying numerical error.
**Usage:** "Verification came first: observed second order on the manufactured solution."
**Related:** validation, manufactured solution, mesh convergence study, error analysis
**Plain:** Checking that a program correctly solves the equations it was written for, and measuring how much error the calculation method adds.
**Simple:** You test a calculator app on sums you already know, like 2+2, before trusting it with your taxes.

### validation
**Meaning:** Assessing whether the mathematical model represents the real physics by comparison with experiments.
**Usage:** "Validation against the wind-tunnel lift curve within 2% earned the model's release."
**Related:** verification, calibration, experimental data, uncertainty quantification
**Plain:** Checking whether the equations behind a simulation match real-world physics, by comparing simulation results with experiments.
**Simple:** A game's ball bounces on screen. You drop a real ball beside the monitor and see if it bounces the same height.

### verification and validation (V&V)
**Meaning:** The combined discipline of establishing numerical correctness and physical fidelity of simulations.
**Usage:** "V&V documentation per ASME standards is now a deliverable on every run."
**Related:** verification, validation, benchmarking, credibility assessment
**Plain:** The combined work of showing a simulation's math is calculated correctly (verification) and that it matches real-world behavior (validation).
**Simple:** First you check the scale adds correctly, then you check it shows the same weight as the doctor's scale for the same person.

### calibration (model calibration)
**Meaning:** Adjusting uncertain model parameters so simulations match experimental observations.
**Usage:** "Calibrate the turbulence constants on the flat-plate case, then freeze them."
**Related:** validation, parameter estimation, inverse problems, uncertainty quantification
**Plain:** Adjusting uncertain settings in a model so the simulation's results match measurements from experiments.
**Simple:** Your oven bakes hotter than its dial says. You turn the dial down until cakes come out like the recipe photo.

### benchmark problem (validation benchmark)
**Meaning:** A canonical problem with trusted reference solutions used to verify and validate codes.
**Usage:** "Validate against the lid-driven cavity benchmark before the production geometry."
**Related:** verification, validation, reference solution, test case
**Plain:** A standard test problem with trusted known answers that people use to check that simulation codes are correct and realistic.
**Simple:** Every new calculator is tried on the same famous puzzle whose answer everyone already knows.

### reference solution
**Meaning:** A highly resolved or analytical result treated as truth for judging simulation accuracy.
**Usage:** "Compare the coarse production mesh against the reference solution, not the experiment."
**Related:** benchmark problem, mesh convergence study, Richardson extrapolation
**Plain:** A very detailed or exact mathematical result treated as the true answer, used to judge how accurate a simulation is.
**Simple:** You estimate a pizza's area by counting squares on graph paper, then check it against the exact circle formula.

### uncertainty quantification (UQ)
**Meaning:** Characterising and propagating uncertainties in inputs, parameters, and models to outputs.
**Usage:** "UQ showed the safety margin survives worst-case material scatter."
**Related:** sensitivity analysis, forward propagation, Bayesian inference, Monte Carlo simulation
**Plain:** Describing what's uncertain about a model's inputs, settings and assumptions, and tracing how that uncertainty spreads to the results.
**Simple:** You aren't sure how much flour went in, so you predict the cake's height as a range rather than one number.

### forward uncertainty propagation
**Meaning:** Computing output distributions given input uncertainty distributions.
**Usage:** "Forward propagation through the surrogate gave the output bands in seconds."
**Related:** UQ, stochastic collocation, Monte Carlo simulation, polynomial chaos
**Plain:** Starting from known spreads of possible input values and calculating the resulting spread of possible output values.
**Simple:** Your throws might be a bit harder or softer, so you work out the range of distances the ball might land.

### inverse UQ (Bayesian calibration)
**Meaning:** Inferring input or parameter distributions from observed outputs using Bayes' theorem.
**Usage:** "Inverse UQ turned three pressure taps into a posterior for roughness."
**Related:** calibration, MCMC, Bayesian inference, parameter estimation
**Plain:** Working backward from observed results to estimate likely values of unknown inputs, using Bayes' theorem (a rule for updating beliefs with evidence).
**Simple:** You see where a ball landed and work out roughly how hard it must have been thrown.

### sensitivity analysis (SA)
**Meaning:** Quantifying how variation in each input contributes to output variation.
**Usage:** "Sensitivity analysis ranked inlet temperature above every geometric parameter."
**Related:** UQ, Sobol indices, design of experiments, parameter screening
**Plain:** Measuring how much changes in each input contribute to changes in the result, showing which inputs matter most.
**Simple:** You tweak sugar, oven heat and baking time one at a time and find that oven heat changes the cake most.

### Sobol indices
**Meaning:** Variance-based sensitivity indices apportioning output variance to inputs and their interactions.
**Usage:** "Sobol indices showed 80% of variance comes from just two parameters."
**Related:** sensitivity analysis, variance decomposition, UQ, screening
**Plain:** Numbers that split the total spread in a result into shares caused by each input alone and by inputs acting together.
**Simple:** A pie chart shows how much a cake's taste varies from sugar, how much from oven heat, and how much from both together.

### polynomial chaos expansion (PCE)
**Meaning:** Representing uncertain responses as expansions in orthogonal polynomials of random inputs.
**Usage:** "A sparse polynomial chaos expansion replaced 500 Monte Carlo runs."
**Related:** UQ, stochastic collocation, surrogate model, spectral methods
**Plain:** Writing an uncertain result as a sum of special polynomial terms (simple formulas using powers) of the random inputs, giving a cheap formula for how the result varies.
**Simple:** Instead of baking every possible cake, you fit a simple formula linking sugar to sweetness and use it to predict any cake.

### stochastic collocation
**Meaning:** Evaluating a model at selected collocation points in parameter space and interpolating probabilistically.
**Usage:** "Stochastic collocation on a Smolyak grid converged faster than plain Monte Carlo."
**Related:** polynomial chaos expansion, UQ, quadrature, sparse grids
**Plain:** Running the model at carefully chosen input values, then filling in between them to describe how the result varies with uncertain inputs.
**Simple:** You taste soup at five chosen salt levels, then draw a smooth curve between them to guess the taste at any level.

### sparse grid (Smolyak grid)
**Meaning:** A reduced tensor-product quadrature construction balancing accuracy against dimensionality cost.
**Usage:** "A level-3 Smolyak sparse grid made the 8-D UQ problem tractable."
**Related:** stochastic collocation, quadrature, curse of dimensionality
**Plain:** A way to pick test points across many inputs that skips most combinations of a full grid, keeping good accuracy without the huge cost of trying every combination.
**Simple:** Instead of testing every shirt size with every color and fabric, you test a clever smaller set that still reveals the pattern.

### design of experiments (DOE)
**Meaning:** Systematically choosing simulation inputs to learn responses efficiently and orthogonally.
**Usage:** "A Latin hypercube design of experiments covered the space with 64 runs."
**Related:** Latin hypercube sampling, parameter sweep, surrogate model, response surface
**Plain:** Choosing which input combinations to run in a planned, systematic way, so each input's effect can be told apart and you learn the most from few runs.
**Simple:** Testing pancake recipes, you plan batches so the effect of more egg and more milk can be told apart, without making every combination.

### Latin hypercube sampling (LHS)
**Meaning:** Stratified sampling ensuring marginal coverage of each input's range with few samples.
**Usage:** "Latin hypercube sampling stratified all six parameters in only 40 runs."
**Related:** design of experiments, Monte Carlo simulation, sampling, parameter sweep
**Plain:** Splitting each input's range into equal slices and choosing samples so every slice of every input is used once, covering all ranges with few samples.
**Simple:** Three kids sit on a three-by-three grid of chairs, one in every row and every column, so no row or column is left empty.

### parameter sweep (design sweep, parametric study)
**Meaning:** Running a simulation across a range of parameter values to map response trends.
**Usage:** "A parameter sweep over Reynolds number located the drag crisis."
**Related:** design of experiments, ensemble runs, sensitivity analysis
**Plain:** Running a simulation many times while stepping one or more settings across a range of values, to see how the results change.
**Simple:** You fly a paper plane with the wings folded at ten different angles and note how far each flight goes.

### ensemble run (ensemble simulation)
**Meaning:** A set of related simulations varying inputs, initial conditions, or model variants for statistics.
**Usage:** "A 200-member ensemble run bracketed the storm track uncertainty."
**Related:** Monte Carlo simulation, parameter sweep, UQ, forecasting ensembles
**Plain:** Scientists run the same simulation many times, each with slightly different starting values, settings or model versions. Comparing all the results shows the range of likely outcomes, not just one guess.
**Simple:** A weather app shows twenty possible storm paths drawn from twenty slightly different runs, and the spread shows how unsure the forecast is.

### uncertainty ensemble / perturbed-parameter ensemble
**Meaning:** Ensembles generated by perturbing parameters or physics schemes to span modelling uncertainty.
**Usage:** "The perturbed-parameter ensemble revealed which scheme choice mattered most."
**Related:** ensemble run, UQ, sensitivity analysis, multi-model ensemble
**Plain:** A group of simulation runs where the model's adjustable settings, or its chosen formulas, are nudged a little in each run. The spread of results shows how much doubt comes from those choices.
**Simple:** You bake ten batches of cookies, each with a slightly different oven setting, to see which setting changes the result most.

### multi-model ensemble
**Meaning:** An ensemble combining results from different codes or model formulations.
**Usage:** "A multi-model ensemble averaged out each code's structural bias."
**Related:** ensemble run, model structural error, intercomparison
**Plain:** A group of results gathered from several different simulation programs or formulations of the same problem, then combined. Each program's built-in quirks tend to balance out across the group.
**Simple:** Five friends each guess the jar's candy count their own way. Averaging their guesses cancels out each person's habit of guessing high or low.

### spin-up (model spin-up)
**Meaning:** Running a simulation initially until artificial initial transients decay and realistic states develop.
**Usage:** "Discard the first year as spin-up before analysing the ocean state."
**Related:** initial conditions, equilibration, transient exclusion, warm start
**Plain:** A simulation is first run for a while until the fake effects of its artificial starting values die away and realistic behavior appears. That early stretch is usually thrown away.
**Simple:** You start a fish tank with clean tap water and wait weeks before judging it, because the first weeks don't look like a real tank.

### equilibration (MD equilibration, thermalisation)
**Meaning:** Running a molecular or particle system until statistical quantities reach steady values.
**Usage:** "Equilibrate at constant pressure before collecting production statistics."
**Related:** spin-up, thermostat, barostat, warm-up
**Plain:** A simulation of many molecules or particles is run until averages such as temperature or pressure stop drifting and settle. Only then do the numbers reflect the system's normal behavior.
**Simple:** You pour hot water into a cold mug and wait until the temperature stops changing before you read the thermometer.

### thermostat / barostat (MD ensemble control)
**Meaning:** Algorithms holding simulated temperature or pressure at target values during molecular dynamics.
**Usage:** "A Nosé-Hoover thermostat held 300 K without crushing the fluctuations."
**Related:** molecular dynamics, equilibration, canonical ensemble, Langevin dynamics
**Plain:** Rules inside a molecule simulation that keep the simulated temperature (thermostat) or pressure (barostat) near a chosen target while the particles move.
**Simple:** A room heater clicks on and off to keep the room near the number you set, while people still walk in and out.

### equilibration vs production run
**Meaning:** The discarded settling phase versus the sampling phase whose data are analysed.
**Usage:** "Only the production run, after equilibration, goes into the averages."
**Related:** equilibration, spin-up, sampling, convergence diagnostics
**Plain:** A simulation first runs a settling phase whose data are thrown away, then a production phase whose data are kept and analyzed. Only the second phase counts.
**Simple:** Runners warm up before the race, but only the timed race goes on the results board.

### restart / checkpointing (simulation restart)
**Meaning:** Saving full solver state so a run can resume exactly after interruption or extension.
**Usage:** "Checkpointing every 100 steps meant the outage cost us one restart, not the run."
**Related:** HDF5, state dump, reproducibility, fault tolerance
**Plain:** A simulation saves its complete working state now and then, so if it stops or needs to run longer, it can pick up exactly where it left off.
**Simple:** A game saves at each checkpoint. When the power cuts out, you reload and continue from the last checkpoint, not the start.

### warm start (hot start)
**Meaning:** Initialising a solve from a previous nearby solution rather than from scratch.
**Usage:** "Warm-start each load step from the previous converged state."
**Related:** Newton method, initial guess, continuation, timestepping
**Plain:** A calculation starts from the answer of a previous, similar calculation instead of from a blank guess, so it usually needs fewer steps to finish.
**Simple:** Solving tomorrow's crossword variant, you start from yesterday's filled grid, since most answers barely change.

### continuation (homotopy continuation)
**Meaning:** Tracing solutions as a parameter varies gradually, using each solution to seed the next.
**Usage:** "Continuation in load amplitude tracked the bifurcating branch safely."
**Related:** warm start, bifurcation analysis, parameter sweep, Newton method
**Plain:** A setting is changed in small steps, and each step's solution becomes the starting guess for the next. This follows how the answer changes along the way.
**Simple:** Turning a dimmer knob slowly, you check the room's brightness at each notch, using the last notch to predict the next.

### bifurcation analysis
**Meaning:** Finding parameter values where solution structure changes qualitatively, such as steady to oscillatory.
**Usage:** "Bifurcation analysis located the Hopf point behind the oscillation onset."
**Related:** stability, continuation, critical parameter, dynamical systems
**Plain:** Searching for the setting values where a system's behavior changes in kind, for example from staying still to swinging back and forth.
**Simple:** You open a tap slowly. At one exact point, the smooth stream suddenly starts wobbling and dripping in pulses.

### mesh generation (meshing)
**Meaning:** Partitioning geometry into elements or cells suitable for discretisation.
**Usage:** "Meshing the curved duct with boundary layers took longer than solving it."
**Related:** mesh, structured/unstructured mesh, boundary layer mesh, adaptivity
**Plain:** Splitting a shape into many small pieces (cells or elements) so a computer can calculate physics on each piece and combine the results.
**Simple:** You cover a curved bathtub with small tiles, using tiny tiles around the curves and bigger tiles on flat parts.

### structured vs unstructured mesh
**Meaning:** Regular indexed grids versus arbitrary connectivity meshes conforming to complex geometry.
**Usage:** "Unstructured mesh handles the manifold; structured mesh is faster on the blade."
**Related:** mesh generation, finite volume method, finite element method, hanging nodes
**Plain:** A structured mesh is a regular grid where every cell has neat row-and-column numbers. An unstructured mesh connects cells freely, so it fits complicated shapes better.
**Simple:** Graph paper squares work fine for a rectangle, but to cover a starfish you need odd-shaped pieces fitted around each arm.

### boundary layer mesh (prism/wedge layer)
**Meaning:** Near-wall cells stretched along the wall normal to resolve boundary-layer gradients efficiently.
**Usage:** "Twenty prism layers in the boundary layer mesh resolved the separation bubble."
**Related:** mesh generation, y+, wall functions, CFD
**Plain:** Thin, flat cells stacked right next to a wall in a flow simulation. They capture how flow speed changes sharply close to the surface without using huge numbers of cells.
**Simple:** Mapping a hill's steep foot, you draw contour lines very close together there, then spread them out where the ground flattens.

### y+ (wall distance, y-plus)
**Meaning:** Dimensionless wall distance of the first cell centre governing turbulence-model validity.
**Usage:** "Keep y+ near one for low-Reynolds modelling, or above thirty with wall functions."
**Related:** boundary layer mesh, wall functions, turbulence modelling, CFD
**Plain:** A number without units that says how close the first simulation cell sits to a wall, measured relative to the flow there. It decides whether a chosen turbulence formula is valid.
**Simple:** A weather station picks a sensor height to match its method: very low for one formula, higher for another, or readings can't be trusted.

### turbulence modelling (closure model)
**Meaning:** Approximating unresolved turbulent effects in averaged equations, e.g. by eddy-viscosity models.
**Usage:** "Turbulence modelling choice moved the separation point more than mesh refinement did."
**Related:** RANS, LES, DNS, eddy viscosity
**Plain:** Turbulent swirls too small for the calculation are not computed directly. Instead, a formula estimates their overall effect on the averaged flow, for example as extra stickiness in the fluid.
**Simple:** Instead of tracking every bump in a crowd, a traffic planner just assumes crowds move slower and adds that as a delay.

### Reynolds-averaged Navier-Stokes (RANS)
**Meaning:** Time-averaged flow equations with modelled Reynolds stresses, the engineering CFD workhorse.
**Usage:** "RANS with k-omega SST is our default for attached external flows."
**Related:** turbulence modelling, LES, DNS, eddy viscosity
**Plain:** A standard way to simulate fluid flow using time-averaged equations, with a formula estimating the effect of turbulent swirls. It is the everyday workhorse of engineering flow simulation.
**Simple:** Instead of filming every swirl of smoke, you track only its average drift over a minute and add a rule for the swirling.

### large-eddy simulation (LES)
**Meaning:** Resolving large turbulent scales directly while modelling subgrid scales.
**Usage:** "LES captured the wake shedding that RANS averaged away."
**Related:** turbulence modelling, DNS, subgrid-scale model, CFD
**Plain:** A flow simulation that calculates the large swirls of turbulence directly and uses a simpler formula only for the swirls too small for the grid.
**Simple:** Mapping a river, you chart every big whirlpool exactly but just estimate the tiny ripples between them.

### direct numerical simulation (DNS)
**Meaning:** Resolving all turbulent scales without a turbulence model, feasible only at modest Reynolds numbers.
**Usage:** "DNS of the channel at Re 1000 anchors the turbulence-model constants."
**Related:** LES, RANS, Kolmogorov scale, spectral methods
**Plain:** A flow simulation that calculates every swirl of turbulence, down to the smallest, with no estimating formula. It is so costly that it only works for fairly slow or small flows.
**Simple:** Counting every single grain of sand on a tiny beach instead of estimating: perfect, but only possible because the beach is small.

### subgrid-scale model (SGS model)
**Meaning:** Closures representing the effect of unresolved small scales in LES.
**Usage:** "A dynamic Smagorinsky subgrid-scale model adapted to local resolution."
**Related:** LES, turbulence modelling, filtering, dissipation
**Plain:** In a large-eddy simulation, a formula that stands in for the effect of swirls smaller than the grid cells, which are not calculated directly.
**Simple:** A city map shows main streets in detail and marks small alleys only as a gray shading telling drivers traffic slows there.

### wall function
**Meaning:** Algebraic near-wall laws bridging the first off-wall cell to the wall in RANS.
**Usage:** "Wall functions let the coarse mesh skip the viscous sublayer entirely."
**Related:** y+, boundary layer mesh, turbulence modelling, log law
**Plain:** A simple formula that links the first simulation cell near a wall to the wall itself, skipping the thin region in between instead of calculating it in detail.
**Simple:** Instead of measuring the river's last inch at the bank, you use a known rule for how the water slows to a stop.

### detached-eddy simulation (DES)
**Meaning:** A hybrid switching between RANS near walls and LES away from them.
**Usage:** "Detached-eddy simulation handled both the boundary layer and the separated wake."
**Related:** LES, RANS, turbulence modelling, hybrid methods
**Plain:** A hybrid flow simulation that uses the cheaper averaged method close to walls and switches to directly calculating large swirls farther away from them.
**Simple:** A camera uses a quick, blurry mode near the floor and a sharp, detailed mode for the wild splashes above it.

### Reynolds number (Re)
**Meaning:** Ratio of inertial to viscous forces characterising flow regime and scale separation.
**Usage:** "At Re ten million the boundary layer is turbulent over most of the wing."
**Related:** dimensionless groups, turbulence modelling, scaling analysis, Peclet number
**Plain:** A number comparing how strongly a fluid keeps moving by its own momentum with how strongly its stickiness slows it. It predicts whether flow is smooth or turbulent.
**Simple:** Honey poured slowly flows smooth and calm, while a fast river of water churns and tumbles.

### Knudsen number (Kn)
**Meaning:** Ratio of molecular mean free path to characteristic length, indicating rarefied-flow regimes.
**Usage:** "Above Kn 0.1 continuum CFD breaks down and DSMC takes over."
**Related:** dimensionless groups, rarefied flow, DSMC, continuum assumption
**Plain:** A number comparing how far a gas molecule travels between collisions with the size of the object or space involved. Large values mean the gas is too thin to treat as a smooth fluid.
**Simple:** In a crowded room, people bump constantly. In an almost empty stadium, someone walks the whole length without touching anyone.

### direct simulation Monte Carlo (DSMC)
**Meaning:** Particle simulation of rarefied gases tracking molecular collisions stochastically.
**Usage:** "DSMC modelled the satellite's rarefied aerodynamics where Navier-Stokes fails."
**Related:** Monte Carlo simulation, Knudsen number, particle methods, kinetic theory
**Plain:** A simulation of very thin gases that tracks a sample of molecules and decides their collisions randomly, using chance, instead of treating the gas as a smooth fluid.
**Simple:** Instead of modeling a crowd as a flowing river, you follow a few hundred people and roll dice to decide who bumps into whom.

### Boltzmann equation (kinetic equation)
**Meaning:** The kinetic-theory PDE for the particle distribution function underlying rarefied-flow models.
**Usage:** "Solve the Boltzmann equation by DSMC particles rather than by grid."
**Related:** DSMC, kinetic theory, distribution function, rarefied flow
**Plain:** An equation describing how the spread of particle positions and speeds in a gas changes over time. It is the base for models of very thin gases.
**Simple:** Instead of tracking each marble, you keep a chart of how many marbles are in each spot and moving at each speed.

### lattice Boltzmann method (LBM)
**Meaning:** A mesoscopic method evolving particle distribution functions on a lattice to recover fluid dynamics.
**Usage:** "Lattice Boltzmann handles the porous geometry without body-fitted meshes."
**Related:** Boltzmann equation, kinetic theory, streaming-collision, CFD
**Plain:** A flow simulation that moves groups of particle counts around a fixed grid and lets them collide by simple rules. The overall result behaves like a real fluid.
**Simple:** Marbles roll only along the lines of a checkerboard and bump at corners, yet together they flow around obstacles like water.

### smoothed-particle hydrodynamics (SPH)
**Meaning:** A mesh-free Lagrangian method representing fluid by interacting particles with kernel interpolation.
**Usage:** "SPH tracked the free-surface sloshing without a moving mesh."
**Related:** particle methods, mesh-free methods, kernel interpolation, DEM
**Plain:** A simulation method with no grid. The fluid is a cloud of particles that move with it, and each particle's values are blended from its neighbors.
**Simple:** Water sloshing in a glass is drawn as thousands of tiny balls, each softly averaging with nearby balls to stay together.

### mesh-free / meshless method
**Meaning:** Discretisations based on scattered points rather than a predefined mesh connectivity.
**Usage:** "A mesh-free method followed the crack without remeshing around it."
**Related:** SPH, particle methods, FEM, XFEM
**Plain:** Simulation methods that work from scattered points instead of a fixed network of connected cells, so they can follow changing shapes more easily.
**Simple:** Instead of a fishing net, you scatter pebbles over a map. When a crack appears, you just add pebbles along it.

### extended finite element method (XFEM)
**Meaning:** FEM enriching elements with discontinuous or singular functions to represent cracks without remeshing.
**Usage:** "XFEM propagated the crack through fixed elements along the stress path."
**Related:** mesh-free methods, FEM, fracture mechanics, enrichment functions
**Plain:** A version of the finite element method (splitting a part into small pieces) where pieces get extra math so a crack can run through them without rebuilding the pieces.
**Simple:** A tiled floor cracks across several tiles, and you draw the crack straight through them instead of re-laying the tiles.

### phase-field method (phase-field fracture)
**Meaning:** Modelling cracks and interfaces with a diffuse order-parameter field instead of sharp boundaries.
**Usage:** "Phase-field fracture predicted branching at the hole without tracking the crack tip."
**Related:** XFEM, fracture mechanics, diffuse interface, multi-phase flow
**Plain:** Models a crack or boundary between materials as a smooth, blurry band described by a value that changes gradually, instead of a sharp line that must be tracked.
**Simple:** A crack in ice is drawn as a soft shaded smear spreading across the picture, not a precise pencil line you must follow.

### volume-of-fluid (VOF) method
**Meaning:** A multiphase CFD method tracking interface position by cell fluid volume fractions.
**Usage:** "Volume-of-fluid captured the droplet breakup in the injector."
**Related:** multiphase flow, level-set method, interface tracking, CFD
**Plain:** A method for simulating two fluids, like water and air, where each cell stores how full of one fluid it is. The boundary between them is placed from those fill amounts.
**Simple:** Each square of a chessboard shows how full of water it is. Half-full squares show where the water's surface sits.

### level-set method
**Meaning:** Representing moving interfaces as zero contours of a signed-distance function evolved by PDE.
**Usage:** "The level-set method kept the interface thickness constant as it advected."
**Related:** VOF, interface capturing, reinitialisation, multiphase flow
**Plain:** A moving boundary is stored as the zero line of a map giving each point's distance to it. Updating the map moves the boundary.
**Simple:** A contour map marks height zero as the shoreline. As the map heights shift, the zero line moves and the shoreline moves with it.

### moving mesh / ALE method (arbitrary Lagrangian-Eulerian)
**Meaning:** Schemes where the mesh moves partially with the flow, blending Lagrangian and Eulerian descriptions.
**Usage:** "ALE remeshing let the piston mesh follow strokes without negative volumes."
**Related:** mesh motion, fluid-structure interaction, Lagrangian methods, remeshing
**Plain:** Simulation methods where the grid itself can move, partly following the material and partly staying fixed, to handle moving parts without tearing the grid.
**Simple:** A rubber net stretched over a pumping piston bends with it, while its outer edge stays pinned in place.

### remeshing (adaptive remeshing)
**Meaning:** Discarding and regenerating the mesh during a run when deformation degrades quality.
**Usage:** "Remeshing every 5% strain kept element quality acceptable in the forming run."
**Related:** ALE, mesh quality, solution transfer, distortion
**Plain:** When the simulation grid becomes too stretched or twisted during a run, it is thrown away and a fresh one is built over the current shape.
**Simple:** Pressing dough squashes the drawn grid lines on it, so you redraw a neat grid on the new shape and keep going.

### contact mechanics (contact modelling)
**Meaning:** Simulating interaction at touching surfaces, including friction, pressure, and gap closure.
**Usage:** "Contact modelling with penalty stiffness regularised the chattering interface."
**Related:** CSM, friction models, penalty method, mortar methods
**Plain:** Simulating what happens where surfaces touch, including how hard they press, how they rub, and when a gap between them closes.
**Simple:** A car tire presses onto the road: the simulation finds where it touches, how hard, and whether it grips or slides.

### mortar method
**Meaning:** A nonconforming-interface FEM technique enforcing continuity weakly across mismatched meshes.
**Usage:** "Mortar coupling tied the fine pin mesh to the coarse housing mesh."
**Related:** contact mechanics, nonconforming mesh, hanging nodes, interface coupling
**Plain:** A technique for joining two simulation grids whose pieces don't line up at their shared edge. It keeps them connected on average along the edge rather than point by point.
**Simple:** Two puzzle pieces from different puzzles don't match, so you glue them with a strip that holds them together along the edge.

### eigenvalue / modal analysis (frequency response)
**Meaning:** Computing natural frequencies and mode shapes of structures or systems.
**Usage:** "Modal analysis placed the first bending mode clear of the excitation line."
**Related:** eigenvalue solvers, vibration, resonance, undamped natural frequency
**Plain:** Calculating the natural frequencies at which a structure tends to vibrate, and the shape it bends into at each one.
**Simple:** Tap a wine glass and it rings at its own pitch. A bridge also has notes it shakes at most easily.

### damping model (Rayleigh damping)
**Meaning:** Representations of energy dissipation in structural dynamics, commonly mass- plus stiffness-proportional.
**Usage:** "Rayleigh damping matched the measured decay at both resonant peaks."
**Related:** modal analysis, vibration, hysteresis damping, transient dynamics
**Plain:** Ways to describe how a vibrating structure loses energy over time. A common choice adds loss based partly on the structure's mass and partly on its stiffness.
**Simple:** A plucked guitar string rings loudly, then fades away. The model describes how quickly that fading happens.

### transient dynamics (dynamic explicit/ implicit analysis)
**Meaning:** Time-domain structural simulation of impact, crash, and wave propagation events.
**Usage:** "Transient dynamics with explicit integration captured the 2 ms impact pulse."
**Related:** CSM, explicit scheme, CFL condition, contact mechanics
**Plain:** Simulating how a structure behaves moment by moment over time during fast events like impacts, crashes or waves passing through it.
**Simple:** A slow-motion replay of a ball hitting a net, frame by frame, showing how the net stretches and snaps back.

### crash simulation (explicit dynamics)
**Meaning:** Large-deformation explicit FEM of impacts and collisions with mass scaling and erosion options.
**Usage:** "Crash simulation still needs mass-scaling checks against the energy balance."
**Related:** explicit dynamics, element erosion, hourglassing, contact mechanics
**Plain:** Simulating collisions where parts bend and crush a lot, by stepping forward through time in many tiny steps. Options like adding mass or removing broken pieces help keep it running.
**Simple:** A car hits a wall in slow motion, and the hood folds up like paper, step by tiny step.

### mass scaling (explicit dynamics)
**Meaning:** Artificially increasing element mass to enlarge the stable time step in explicit codes.
**Usage:** "Mass scaling bought a bigger step; verify added mass stays under 5%."
**Related:** explicit scheme, CFL condition, crash simulation, kinetic energy
**Plain:** Adding fake mass to parts of a fast-crash simulation so each time step can be larger and the run finishes sooner. The added mass must stay small to keep results believable.
**Simple:** Making movie extras walk slower by adding weights so the camera can film fewer frames, as long as nobody looks noticeably slow.

### element erosion (element deletion)
**Meaning:** Removing severely distorted or failed elements during explicit simulations.
**Usage:** "Element erosion prevented crashing the weld model, at some energy cost."
**Related:** crash simulation, failure criteria, hourglassing, explicit dynamics
**Plain:** Removing pieces of a simulated part that are badly squashed or have broken during a fast-crash run, so the simulation can keep going.
**Simple:** In a block-building game, blocks that shatter just vanish, letting the rest of the tower keep falling.

### failure criteria (material failure model)
**Meaning:** Rules predicting fracture, yielding, or damage onset from stress/strain states.
**Usage:** "The ductile failure criterion predicted initiation within one element row."
**Related:** constitutive model, damage mechanics, fracture mechanics, plasticity
**Plain:** Rules that predict when a material will start to break, bend permanently, or get damaged, based on how much it is being pushed or stretched.
**Simple:** A paperclip's rule says: bend it this far and it stays bent; bend it back and forth enough and it snaps.

### constitutive model (material model)
**Meaning:** Equations relating stress/strain history to material response, including plasticity and viscosity.
**Usage:** "A Johnson-Cook constitutive model fits the alloy data across rates."
**Related:** plasticity, viscoelasticity, hyperelasticity, parameter calibration
**Plain:** Equations that say how a material responds to being pushed or stretched, taking its past loading into account, including permanent bending and slow flowing.
**Simple:** A recipe card for each material: rubber springs back, clay stays squashed, honey slowly oozes.

### plasticity model (elastoplastic model)
**Meaning:** Material models with irreversible deformation beyond yield, including hardening rules.
**Usage:** "Kinematic hardening in the plasticity model captured the Bauschinger effect."
**Related:** constitutive model, yield surface, hardening, elastoplasticity
**Plain:** A material model where stretching past a limit (the yield point) leaves permanent bending, plus rules for how the material gets stronger as it keeps bending.
**Simple:** A metal spoon bends back if pushed gently, but push hard and it stays bent and feels stiffer next time.

### hyperelastic model
**Meaning:** Strain-energy-based models for large reversible deformations of rubber-like materials.
**Usage:** "A fitted hyperelastic model reproduced the seal's compression curve."
**Related:** constitutive model, Ogden model, Mooney-Rivlin, large deformation
**Plain:** Models for rubber-like materials that can stretch or squash a lot and still return to their shape, based on how much energy the stretching stores.
**Simple:** A rubber band stretched to twice its length snaps right back to its original size when you let go.

### viscoelastic model
**Meaning:** Materials combining elastic and viscous response with time-dependent relaxation.
**Usage:** "The viscoelastic model relaxed the bolt preload over the first week."
**Related:** constitutive model, relaxation modulus, creep, Prony series
**Plain:** A model for materials that spring back partly like rubber and flow partly like honey, so their response changes and relaxes over time.
**Simple:** A memory-foam pillow keeps your head's dent for a few seconds, then slowly rises back.

### creep modelling
**Meaning:** Predicting slow time-dependent permanent deformation under sustained stress at temperature.
**Usage:** "Creep modelling set the inspection interval for the hot-section blades."
**Related:** viscoelastic model, Norton law, high-temperature materials, damage
**Plain:** Predicting how a material slowly and permanently stretches or sags over time when it stays under steady load, especially when hot.
**Simple:** A bookshelf holding heavy books for years slowly sags in the middle and stays bent.

### fracture mechanics simulation
**Meaning:** Modelling crack initiation and growth with energy-release and stress-intensity criteria.
**Usage:** "Fracture simulation grew the corner crack per cycle as the test rig did."
**Related:** XFEM, phase-field method, Paris law, stress intensity factor
**Plain:** Simulating how cracks start and grow, using rules based on the energy freed as a crack grows and the stress concentrated at its tip.
**Simple:** A small chip in a windshield slowly spreads into a long crack, a bit further with every bump.

### fatigue simulation (fatigue life prediction)
**Meaning:** Estimating cycles to failure under cyclic loading using S-N, strain-life, or crack-growth methods.
**Usage:** "Fatigue simulation flagged the fillet as life-limiting at 40,000 cycles."
**Related:** S-N curve, rainflow counting, damage accumulation, Miner's rule
**Plain:** Estimating how many repeated load cycles a part can survive before it breaks, using test-based curves or crack-growth rules.
**Simple:** Bending a paperclip back and forth: it holds for a while, then snaps after enough bends.

### rainflow counting
**Meaning:** Extracting hysteresis cycles from variable-amplitude load histories for fatigue damage.
**Usage:** "Rainflow counting turned the road-load telemetry into damaging cycles."
**Related:** fatigue simulation, load spectra, damage accumulation
**Plain:** A way to break a messy, up-and-down load record into a count of complete load cycles and their sizes, so their wear on a part can be added up.
**Simple:** From a bumpy road's ups and downs, you count how many small bumps and big potholes the car actually went through.

### electromagnetic simulation (EM simulation)
**Meaning:** Computing electromagnetic fields via Maxwell-based solvers for antennas, devices, or interference.
**Usage:** "EM simulation found the slot resonance before the first prototype."
**Related:** FDTD, FEM electromagnetics, Maxwell's equations, antenna design
**Plain:** Calculating electric and magnetic fields with computer solvers based on the physics laws for them, for things like antennas, devices or signal interference.
**Simple:** Before building a phone, you see on screen how its antenna sends signals and where they might bump into other parts.

### finite-difference time-domain (FDTD)
**Meaning:** Explicit time-domain Maxwell solver on a Yee grid, standard for broadband EM problems.
**Usage:** "FDTD resolved the 40 GHz harmonic without a frequency sweep."
**Related:** EM simulation, Yee grid, CFL condition, PML absorbing boundaries
**Plain:** A method that steps electric and magnetic fields forward in time on a special staggered grid. One run covers a wide range of frequencies at once.
**Simple:** Dropping a pebble in a pond and filming the ripples frame by frame, instead of testing one wave size at a time.

### perfectly matched layer (PML)
**Meaning:** Absorbing boundary layers damping outgoing waves to emulate open space.
**Usage:** "Add PML on all faces so reflections don't pollute the antenna pattern."
**Related:** FDTD, absorbing boundary condition, non-reflecting boundaries, wave propagation
**Plain:** Special layers added at a simulation's outer edges that soak up outgoing waves, so they don't bounce back and the space acts like it goes on forever.
**Simple:** Foam on a studio's walls absorbs sound, so your voice doesn't echo back as if the room were endless.

### ray tracing (optical simulation)
**Meaning:** Computing light paths by tracing rays through refractive/reflective geometry, for optics and acoustics.
**Usage:** "Ray tracing sized the reflector before any wave solver was affordable."
**Related:** geometrical optics, Monte Carlo transport, neutron transport, rendering
**Plain:** Working out where light, or sound, goes by following individual rays as they bend through lenses or bounce off mirrors.
**Simple:** Tracing a flashlight's beam with a ruler as it bounces off a mirror and bends through a glass of water.

### Monte Carlo transport (particle transport)
**Meaning:** Random-walk simulation of particle/photon transport through media with interaction probabilities.
**Usage:** "Monte Carlo transport computed the detector dose tallies."
**Related:** ray tracing, neutronics, variance reduction, tally
**Plain:** Simulating particles or light moving through a material as random walks, where chance decides each collision or absorption according to known likelihoods.
**Simple:** Rolling dice for each ball in a pinball machine to decide which bumper it hits, then counting where most balls end up.

### neutronics (reactor physics simulation)
**Meaning:** Modelling neutron behaviour in fission systems, from criticality to burnup.
**Usage:** "Neutronics coupled to thermal-hydraulics set the control-rod worth."
**Related:** Monte Carlo transport, diffusion theory, burnup, criticality
**Plain:** Simulating how neutrons move and multiply in a nuclear reactor, from whether the chain reaction sustains itself to how fuel changes as it's used.
**Simple:** Like modeling a crowd where each person bumps others into joining, deciding whether the crowd grows, shrinks or stays steady.

### burnup calculation
**Meaning:** Simulating fuel composition and reactivity evolution over irradiation history.
**Usage:** "Burnup calculation extended the enrichment case to end-of-life."
**Related:** neutronics, depletion, fission products, reactivity
**Plain:** Simulating how nuclear fuel's makeup, and its ability to keep the chain reaction going, changes over the time it spends in a reactor.
**Simple:** Tracking how a campfire's logs turn to ash over the night, and how that changes how strongly it burns.

### CFD-DEM coupling
**Meaning:** Two-way coupling between fluid CFD and discrete-element particle simulation.
**Usage:** "CFD-DEM coupling showed the riser pressure drop the one-way model missed."
**Related:** DEM, multiphysics coupling, fluidisation, particle methods
**Plain:** Joins a fluid-flow simulation with a simulation of individual particles, so the fluid pushes the particles and the particles push back on the fluid.
**Simple:** Wind blows sand grains across a beach, and the piles of moving sand slow and redirect the wind.

### fluidisation simulation
**Meaning:** Modelling gas-particle beds where particles behave fluid-like under gas flow.
**Usage:** "Fluidisation simulation revealed the slugging regime in the riser."
**Related:** CFD-DEM coupling, DEM, bubbling bed, two-fluid model
**Plain:** Simulating containers of solid particles where gas blown upward makes the particles bubble and flow like a liquid.
**Simple:** Air blown up through a tray of sand makes it churn and bubble like boiling soup.

### two-fluid model (Euler-Euler)
**Meaning:** Multiphase models treating each phase as an interpenetrating continuum with exchange terms.
**Usage:** "A two-fluid model predicted the bubble column circulation regimes."
**Related:** multiphase flow, Eulerian multiphase, drag models, CFD-DEM
**Plain:** A way to simulate a mix of two substances, like gas and liquid, by treating both as fluids filling the same space, with rules for how they trade push and heat.
**Simple:** Picturing bubbles in soda as a fizzy cloud mixed into the drink, rather than tracking every single bubble.

### Eulerian-Lagrangian (discrete phase model, DPM)
**Meaning:** Coupling a continuum fluid phase to tracked discrete particles/droplets.
**Usage:** "Eulerian-Lagrangian tracking followed droplet evaporation in the spray."
**Related:** particle tracking, DPM, drag/lift models, spray modelling
**Plain:** Simulating a fluid as a smooth whole while following individual particles or droplets through it one by one.
**Simple:** Watching the river as a whole while tracking each floating leaf as it drifts downstream.

### spray / droplet modelling
**Meaning:** Simulating atomisation, droplet transport, breakup, and evaporation in sprays.
**Usage:** "Spray modelling matched the measured penetration and cone angle."
**Related:** Eulerian-Lagrangian, breakup models, evaporation, combustion
**Plain:** Simulating how a liquid breaks into droplets, how they travel and split, and how they evaporate in a spray.
**Simple:** A perfume bottle spritzes: the liquid bursts into tiny droplets that fly, break smaller, and vanish into scent.

### combustion modelling
**Meaning:** Simulating reacting flows with chemical kinetics, turbulence interaction, and heat release.
**Usage:** "Combustion modelling located the blow-off limit before the rig test."
**Related:** chemical kinetics, flamelet models, eddy dissipation, reacting flow
**Plain:** Simulating flowing gases that burn, including the chemical reactions, how swirling flow mixes them, and the heat given off.
**Simple:** Picture a gas stove flame flickering: the simulation follows gas and air mixing, burning and heating the pan.

### chemical kinetics (reaction mechanism)
**Meaning:** Sets of elementary reactions with rates governing species production/destruction in reacting flow.
**Usage:** "A reduced chemical kinetics mechanism kept stiff integration affordable."
**Related:** combustion modelling, stiffness, Arrhenius rates, mechanism reduction
**Plain:** A list of small chemical steps, each with its own speed, that together describe how substances are made and used up in a reacting flow.
**Simple:** A recipe where each step happens at its own pace: some ingredients mix instantly, others need simmering for an hour.

### flamelet model
**Meaning:** Combustion closures tabulating flame structure against mixture fraction and strain.
**Usage:** "The flamelet table replaced finite-rate chemistry in the LES."
**Related:** combustion modelling, tabulated chemistry, LES, PDF methods
**Plain:** A flamelet model uses pre-calculated data to describe how flames behave under different fuel mixtures and stretching forces. It simplifies complex chemical reactions in simulations.
**Simple:** A scientist uses a lookup table instead of calculating each fire's chemistry in real-time during a simulation.

### plasma simulation
**Meaning:** Modelling ionised gases from fluid approximations to particle-in-cell kinetic methods.
**Usage:** "Particle-in-cell plasma simulation captured the sheath formation."
**Related:** particle-in-cell, kinetic theory, Maxwell's equations, fusion
**Plain:** Simulating ionized gases (gases with free electric charges), either as a smooth fluid or by following particles and their electric and magnetic forces.
**Simple:** A neon sign's glowing gas, shown on screen as charged specks zipping around and pushing each other.

### particle-in-cell (PIC) method
**Meaning:** Kinetic plasma simulation pushing macro-particles through self-consistent electromagnetic fields.
**Usage:** "PIC resolved the two-stream instability the fluid model damped away."
**Related:** plasma simulation, kinetic theory, Monte Carlo methods, fusion
**Plain:** A plasma simulation that moves large groups of particles through electric and magnetic fields, while the particles' own charges keep updating those fields.
**Simple:** Magnetic toy cars on a table: each car's move changes the push every other car feels, so you recalculate the pushes after each step.

### magnetohydrodynamics (MHD) simulation
**Meaning:** Simulating conducting fluids coupled to magnetic fields via the MHD equations.
**Usage:** "MHD simulation predicted the stirring pattern in the liquid-metal blanket."
**Related:** plasma simulation, Navier-Stokes, Maxwell's equations, induction
**Plain:** Simulating fluids that carry electric current, like liquid metal or plasma, together with the magnetic fields they create and respond to.
**Simple:** A magnet held near a pot of melted metal makes the metal swirl in a pattern without anything touching it.

### fusion simulation (tokamak modelling)
**Meaning:** Integrated simulation of plasma confinement, instabilities, and edge transport in fusion devices.
**Usage:** "Fusion simulation projected the burning-plasma gain before first plasma."
**Related:** plasma simulation, MHD, transport modelling, gyrokinetics
**Plain:** Simulating everything inside a fusion device together: how the hot plasma is held in, where it becomes unstable, and how it leaks near its edges.
**Simple:** Like modeling a spinning ring of fire held in a magnetic donut, checking where it wobbles and leaks.

### gyrokinetic simulation
**Meaning:** Kinetic plasma simulations exploiting scale separation via gyro-averaged motion.
**Usage:** "Gyrokinetic simulation quantified the ion-temperature-gradient turbulence."
**Related:** fusion simulation, plasma simulation, turbulence, kinetic theory
**Plain:** Plasma simulations that average out each particle's fast circling around magnetic field lines, so they can follow the slower motions more cheaply.
**Simple:** Instead of tracking a spinning top's every whirl, you just follow the slow path it wanders across the table.

### climate modelling (Earth-system modelling)
**Meaning:** Coupled atmosphere-ocean-land-ice simulations for weather and climate projection.
**Usage:** "Climate modelling at kilometre scale now resolves individual storms."
**Related:** general circulation model, ocean modelling, data assimilation, ensembles
**Plain:** Simulations linking air, ocean, land and ice together to forecast weather and project how climate will change.
**Simple:** A giant digital globe where sea, sky, forests and ice caps all affect each other, used to forecast coming decades.

### general circulation model (GCM)
**Meaning:** Global atmosphere/ocean models on coarse grids parameterising sub-grid processes.
**Usage:** "The GCM's convection scheme dominates its precipitation bias."
**Related:** climate modelling, parameterisation, resolution, ensembles
**Plain:** Models of the whole atmosphere or ocean on a fairly coarse grid. Processes too small for the grid are estimated with simplified formulas.
**Simple:** A world map with squares as big as countries, where each square guesses its clouds instead of drawing them.

### parameterisation (sub-grid parameterisation)
**Meaning:** Representing unresolved processes by empirical/structural closures in coarse models.
**Usage:** "Cloud parameterisation, not resolution, drives the climate model's bias."
**Related:** GCM, turbulence modelling, closure models, structural error
**Plain:** In a coarse simulation, processes too small to calculate directly, like individual clouds, are represented by simplified rules based on measurements or physics.
**Simple:** A city traffic map can't show each car, so a rule says busy hours slow every road by a set amount.

### data assimilation (4D-Var, EnKF)
**Meaning:** Optimally blending model forecasts with observations to estimate the evolving state.
**Usage:** "Data assimilation corrected the ocean state with satellite altimetry."
**Related:** Kalman filter, 4D-Var, ensemble Kalman filter, digital twin
**Plain:** Combining a model's forecast with real measurements in the best way to estimate the current state of something that keeps changing, like the weather.
**Simple:** A ship's navigator corrects their estimated position each time a lighthouse comes into view.

### numerical weather prediction (NWP)
**Meaning:** Short-range atmosphere forecasting by initialised numerical models with assimilation cycles.
**Usage:** "NWP at 1 km now beats the old synoptic guidance for convective initiation."
**Related:** data assimilation, climate modelling, forecast ensembles, mesoscale models
**Plain:** Forecasting the weather for the next days by running computer models from today's conditions, refreshed by repeatedly mixing in new measurements.
**Simple:** Your weather app's forecast for tomorrow, recalculated every few hours as new readings arrive.

### ocean modelling (OGCM)
**Meaning:** Simulating three-dimensional ocean circulation, mixing, and biogeochemistry.
**Usage:** "Ocean modelling showed the eddy transport the coarse grid smeared out."
**Related:** climate modelling, advection schemes, mixing parameterisation
**Plain:** Simulating how ocean water moves in three dimensions, how it mixes, and how its living and chemical parts change.
**Simple:** A model ocean on screen shows warm currents swirling, mixing layers, and plankton spreading with the water.

### seismic simulation (wave-equation migration)
**Meaning:** Wave-propagation simulation for earthquake and subsurface imaging, e.g. full-waveform inversion.
**Usage:** "Seismic simulation inverted the velocity model from the recorded gather."
**Related:** wave equation, FDTD, full-waveform inversion, acoustic/elastic waves
**Plain:** Simulating how earthquake or sound waves travel through the ground to understand earthquakes or picture what lies underground.
**Simple:** Tapping a wall and listening to the echo to guess where the hidden pipes are, but for rock layers.

### full-waveform inversion (FWI)
**Meaning:** Optimising subsurface velocity models by matching simulated to recorded seismic waveforms.
**Usage:** "FWI sharpened the salt-flank image enough to site the well."
**Related:** seismic simulation, inverse problems, adjoint methods, optimisation
**Plain:** Adjusting a picture of underground rock until waves simulated through it match the waves actually recorded, so the picture becomes sharper and closer to reality.
**Simple:** Redrawing a hidden maze until the echo it would make matches the echo you actually heard.

### adjoint method (adjoint sensitivity)
**Meaning:** Computing gradients of output functionals with one adjoint solve regardless of parameter count.
**Usage:** "The adjoint gradient drove 200 design variables at the cost of one extra solve."
**Related:** optimisation, shape optimisation, sensitivity analysis, inverse problems
**Plain:** A way to find how every input setting affects a result with one extra calculation, no matter how many settings there are.
**Simple:** One reverse pass through a recipe tells you how much each of the hundred ingredients affects the taste.

### topology optimisation (topology optimization)
**Meaning:** Computationally distributing material to optimise stiffness or performance within a design domain.
**Usage:** "Topology optimisation cut the bracket mass 40% at equal stiffness."
**Related:** shape optimisation, FEM, additive manufacturing, SIMP method
**Plain:** A computer decides where to put material within an allowed space to make a part as stiff or effective as possible, often creating holes and branches.
**Simple:** Starting with a solid block, the computer carves away everything not needed, leaving a bracket shaped like tree branches.

### SIMP method (solid isotropic material with penalisation)
**Meaning:** A density-based topology-optimisation scheme penalising intermediate densities.
**Usage:** "SIMP penalisation pushed the design to clean 0/1 densities."
**Related:** topology optimisation, density filtering, FEM
**Plain:** A way to lay out material in which each spot gets a density from empty to solid. In-between values are penalized, pushing each spot toward fully empty or fully solid.
**Simple:** A pixel drawing that only allows black or white: gray pixels are discouraged until every pixel picks a side.

### shape optimisation (shape optimization)
**Meaning:** Optimising boundary shape (nodes, splines, levels) at fixed topology.
**Usage:** "Shape optimisation smoothed the duct inlet and recovered two points of efficiency."
**Related:** topology optimisation, adjoint method, CAD parametrisation
**Plain:** Improving a design by moving and reshaping its outer boundary while keeping the same holes and overall layout.
**Simple:** Gently reshaping a clay vase's curves for better pouring, without adding or removing any handles or holes.

### design space exploration (trade study)
**Meaning:** Systematic evaluation of many candidate designs to map performance trade-offs.
**Usage:** "Design space exploration shortlisted three architectures for detailed analysis."
**Related:** parameter sweep, surrogate model, multi-objective optimisation, DOE
**Plain:** Testing many possible designs in an organized way to see how they compare and which trade-offs each one makes.
**Simple:** Trying dozens of paper airplane designs and recording each one's distance and speed to see which features matter.

### multi-objective optimisation (Pareto optimisation)
**Meaning:** Optimising conflicting objectives simultaneously, yielding Pareto-optimal trade-off fronts.
**Usage:** "Multi-objective optimisation traced the mass-versus-stiffness Pareto front."
**Related:** Pareto front, design space exploration, surrogate-assisted optimisation
**Plain:** Improving several goals that pull against each other at once. The result is a set of best compromises instead of one single answer.
**Simple:** Choosing a laptop: lighter usually means smaller battery, so you get a lineup of best balances to pick from.

### Pareto front (Pareto frontier)
**Meaning:** The set of non-dominated solutions where no objective improves without worsening another.
**Usage:** "Pick a knee point on the Pareto front rather than an extreme."
**Related:** multi-objective optimisation, trade-off, non-dominated sorting
**Plain:** The set of options where you cannot make one goal better without making another goal worse.
**Simple:** Among phones, the best ones line up: any cheaper choice has a worse camera, and any better camera costs more.

### uncertainty-aware design (robust design)
**Meaning:** Designing so performance requirements hold despite manufacturing and operating variation.
**Usage:** "Robust design widened the tolerance band on the critical dimension."
**Related:** UQ, reliability-based design optimisation, sensitivity analysis
**Plain:** Designing something so it still meets its requirements even when manufacturing is slightly off or conditions in use vary.
**Simple:** A chair that stays steady even if one leg is cut a bit short or the floor is uneven.

### reliability-based design optimisation (RBDO)
**Meaning:** Optimisation imposing probabilistic failure constraints derived from uncertainty propagation.
**Usage:** "RBDO guaranteed the failure probability stayed under 10^-4."
**Related:** robust design, UQ, surrogate model, FORM/SORM
**Plain:** Optimization where the design must keep its estimated chance of failing below a set limit, worked out from how uncertain its inputs are.
**Simple:** Designing a bridge as light as possible, but only accepting versions whose estimated chance of collapsing stays below a fixed limit.

### FORM / SORM (reliability methods)
**Meaning:** First/second-order reliability methods approximating failure probabilities from limit states.
**Usage:** "FORM gave a reliability index that matched the Monte Carlo estimate."
**Related:** RBDO, UQ, importance sampling, limit-state function
**Plain:** Methods that estimate how likely something is to fail by approximating the boundary between safe and failed conditions with a simple flat or curved shape.
**Simple:** Estimating the chance a ball lands out of bounds by treating the wavy edge of the field as a straight line.

### importance sampling (variance reduction)
**Meaning:** Biasing simulation sampling toward rare-event regions to estimate small probabilities efficiently.
**Usage:** "Importance sampling measured the 10^-7 failure rate with feasible runs."
**Related:** Monte Carlo simulation, rare-event estimation, UQ, FORM/SORM
**Plain:** Sampling more often from the rare situations you care about, then correcting for that bias, so you can estimate tiny chances with fewer runs.
**Simple:** To find how often a deck deals four aces, you study mostly ace-heavy deals and adjust the count afterward.

### rare-event simulation (subset simulation)
**Meaning:** Techniques estimating very small failure probabilities via intermediate conditional levels.
**Usage:** "Subset simulation reached the 10^-9 failure probability level by level."
**Related:** importance sampling, Monte Carlo simulation, reliability
**Plain:** Methods for estimating very small chances of failure by reaching the rare event through a series of in-between stages, each more extreme than the last.
**Simple:** Instead of waiting for a giant wave, you count how often waves pass each height mark, step by step upward.

### model structural error (model-form error)
**Meaning:** Discrepancy from missing or wrong physics in the model, distinct from parameter error.
**Usage:** "Model structural error, not mesh error, explains the validation gap."
**Related:** validation, discrepancy modelling, parameterisation, UQ
**Plain:** Error caused by a model having missing or wrong physics in its equations, rather than by having wrong input values.
**Simple:** A recipe that forgets the oven step: no matter how carefully you measure ingredients, the cake won't come out right.

### discrepancy modelling (model inadequacy)
**Meaning:** Statistically representing systematic model-form error, often as a Gaussian-process correction.
**Usage:** "A discrepancy term absorbed the bias so calibration stayed honest."
**Related:** model structural error, Gaussian process, Bayesian calibration
**Plain:** Adding a statistical correction term that represents a model's consistent errors from missing or wrong physics, often using a flexible curve-fitting method.
**Simple:** Your bathroom scale always reads a bit high, so you keep a note of how far off it is and subtract it.

### input uncertainty vs model uncertainty
**Meaning:** Uncertainty in parameter values versus uncertainty in the equations/closures themselves.
**Usage:** "Input uncertainty shrank with testing; model uncertainty still dominates."
**Related:** UQ, structural error, aleatory/epistemic uncertainty
**Plain:** Input uncertainty is not knowing the exact values going into a model. Model uncertainty is not knowing whether the model's equations themselves are right.
**Simple:** You may misjudge the flour amount, or the recipe itself may be wrong. Weighing fixes the first, not the second.

### aleatory vs epistemic uncertainty
**Meaning:** Irreducible variability versus reducible ignorance about parameters or model form.
**Usage:** "Aleatory turbulence variability stays; epistemic coefficient uncertainty shrinks with data."
**Related:** UQ, sensitivity analysis, Bayesian inference
**Plain:** Aleatory uncertainty is natural randomness that more data can't remove. Epistemic uncertainty comes from missing knowledge and shrinks as you learn more.
**Simple:** A dice roll stays random however much you study it, but whether the dice are loaded becomes clearer the more you roll.

### hindcast / backcast (reanalysis)
**Meaning:** Running models over past periods with observations ('reanalysis') to validate and reconstruct states.
**Usage:** "The reanalysis hindcast reproduced the storm surge within the gauge error."
**Related:** validation, data assimilation, benchmark problem, reforecast
**Plain:** Running a model over a past period, using real measurements from then, to check the model or rebuild what conditions actually were.
**Simple:** Replaying last year's weather on the model and checking that it reproduces the big storm that really happened.

### forecast / reforecast
**Meaning:** Predictive runs versus rerunning past forecasts with the current model for honest skill assessment.
**Usage:** "Reforecasts showed the upgrade improved skill at day 10, not day 2."
**Related:** hindcast, ensemble forecasting, NWP, verification metrics
**Plain:** A forecast predicts the future. A reforecast reruns past forecasts with today's model so its accuracy can be judged fairly against what actually happened.
**Simple:** Rerunning last winter's weather forecasts with this year's app to see if the new version would have done better.

### skill score (forecast verification metric)
**Meaning:** A metric comparing forecast accuracy against a baseline such as climatology or persistence.
**Usage:** "Skill score above zero at day 7 means the forecast beats climatology."
**Related:** validation, hindcast, error metrics, Brier score
**Plain:** A score showing how much better a forecast is than a simple baseline guess, such as the usual weather for that date or assuming tomorrow equals today.
**Simple:** Your forecast app scores above zero only if it beats just saying tomorrow will be like today.

### digital thread (simulation data thread)
**Meaning:** Traceable linkage of geometry, mesh, physics setup, results, and decisions across engineering lifecycle.
**Usage:** "The digital thread tied every result back to the exact geometry revision."
**Related:** provenance, metadata standards, reproducibility, PLM
**Plain:** A traceable chain linking every part of an engineering project, from the shape and setup to the results and decisions, across its whole life.
**Simple:** Every photo in an album is labeled with which camera, settings and day it came from, so any picture traces back.

### simulation process automation (workflow automation)
**Meaning:** Scripted parametric pipelines running meshing, solving, and post-processing unattended.
**Usage:** "Simulation process automation runs 300 design variants overnight hands-free."
**Related:** workflow provenance, parameter sweep, HPC schedulers, scripting
**Plain:** A script controls a sequence of steps in a simulation. Each step runs automatically, without needing a person to start or stop it.
**Simple:** A script runs a race car design test 300 times while you sleep, changing parts each time.

### solver coupling interface (standard coupling API)
**Meaning:** Defined APIs/standards (FMU/FMI, CAPE-OPEN, mesh-exchange formats) connecting solvers.
**Usage:** "A standard solver coupling interface replaced the brittle file-scraping hacks."
**Related:** co-simulation, FMU, CAPE-OPEN, data exchange formats
**Plain:** Agreed connection standards that let different simulation programs swap data and work together.
**Simple:** Like a standard plug that lets any lamp work in any socket, these let separate simulation programs plug into each other.

### CAPE-OPEN
**Meaning:** Interface standards for process-simulation component interoperability in chemical engineering.
**Usage:** "CAPE-OPEN compliance let us swap unit-operation models freely."
**Related:** solver coupling interface, process simulation, plug-and-play models
**Plain:** A set of shared rules for chemical plant simulation software. Parts built by different makers, such as a model of one mixing tank, can plug into any program that follows the rules.
**Simple:** Like phone chargers sharing one plug shape, a tank model from one company clicks straight into another company's plant-planning program.

### process simulation (chemical process modelling)
**Meaning:** Steady-state and dynamic modelling of chemical plants at flowsheet level.
**Usage:** "Process simulation sized the distillation column before detailed CFD."
**Related:** CAPE-OPEN, flowsheeting, dynamic simulation, optimisation
**Plain:** Software that models a whole chemical plant as connected steps, either settled into steady running or changing over time, to predict flows, temperatures and sizes before anything is built.
**Simple:** Before building a lemonade factory, you test on a computer how much juice, sugar and water each tank and pipe must handle.

### flowsheeting (process flowsheet model)
**Meaning:** Assembling unit operations into a plant flowsheet solved for mass/energy balances.
**Usage:** "Flowsheeting with recycle convergence found the feasible operating window."
**Related:** process simulation, recycle/tear streams, convergence, optimisation
**Plain:** Building a model of a plant by linking each processing step, like heating or separating, into a chain, then solving it so all the material and energy going in equals what comes out.
**Simple:** You sketch a kitchen line: wash, chop, cook. The plan checks that every potato going in comes out somewhere, nothing vanishing.

### dynamic process simulation
**Meaning:** Time-domain plant simulation of start-up, shutdown, and disturbance response.
**Usage:** "Dynamic process simulation proved the control scheme survives a feed trip."
**Related:** process simulation, control, transient analysis, operator training simulators
**Plain:** A computer model of a plant that follows what happens moment by moment, such as during start-up, shutdown or a sudden upset, rather than only during calm, steady running.
**Simple:** A replay shows a bathtub filling: water rises, the drain is opened, then someone suddenly turns the tap off, and the level reacts.

### operator training simulator (OTS)
**Meaning:** Dynamic plant simulators used to train operators on normal and abnormal scenarios.
**Usage:** "The operator training simulator rehearsed the compressor surge response."
**Related:** dynamic process simulation, digital twin, scenario modelling
**Plain:** A realistic computer copy of a plant's control room where operators practise running it, including rare emergencies, without any risk to the real equipment.
**Simple:** Like a flight simulator for pilots, workers practise a pump suddenly failing and fix it on screen, with no real plant at stake.

### hardware-in-the-loop (HIL)
**Meaning:** Testing controllers against real-time simulated plants connected to physical hardware.
**Usage:** "Hardware-in-the-loop caught the actuator lag the offline sim idealised away."
**Related:** co-simulation, real-time simulation, controller testing, digital twin
**Plain:** Testing a real controller device by wiring it to a computer that pretends, at real speed, to be the machine it controls. Real-world delays and quirks of the device show up.
**Simple:** A real thermostat is plugged into a laptop pretending to be a house. The thermostat reacts as if real rooms were warming.

### software-in-the-loop (SIL)
**Meaning:** Testing control software against simulated plants without physical hardware.
**Usage:** "Software-in-the-loop ran the regression suite against the plant model nightly."
**Related:** hardware-in-the-loop, co-simulation, model-based testing
**Plain:** Testing control software against a computer model of the machine it will control, with no physical equipment involved, so problems can be found early and often.
**Simple:** Drone flight code is tested in a video-game-like world first, crashing harmlessly on screen before it ever touches a real drone.

### real-time simulation (hard real-time solver)
**Meaning:** Simulators fast and deterministic enough to step synchronously with physical hardware.
**Usage:** "Real-time simulation at 1 kHz fixed-step is a different discipline from offline CFD."
**Related:** HIL, fixed-step integration, deterministic scheduling, SIL
**Plain:** A simulator fast and steady enough to keep exact pace with real equipment connected to it, finishing every calculation step on time, every time.
**Simple:** A rhythm game must show each note exactly on the beat. Lagging even once ruins the song, so every step lands on time.

### Navier-Stokes equations
**Meaning:** The partial differential equations describing the motion of viscous fluids by expressing conservation of momentum together with mass conservation. They are the core model of computational fluid dynamics (CFD) and are solved numerically for almost all practical flows.
**Usage:** "At this Reynolds number you can't solve the full Navier-Stokes equations directly; you'll need a turbulence model."
**Related:** computational fluid dynamics (CFD), partial differential equation (PDE), turbulence model, Reynolds number
**Plain:** The basic equations that describe how liquids and gases flow, used by computers to predict things like airflow over a car or water in a pipe.
**Simple:** They are the rulebook that tells you how smoke will curl from a candle or how a river swirls around a rock.

### incompressible vs compressible flow
**Meaning:** Whether a flow model treats fluid density as constant or lets it vary with pressure and temperature. Incompressible solvers enforce zero velocity divergence via a pressure equation, while compressible solvers track density, energy and shock waves, typically needed above about Mach 0.3.
**Usage:** "The inlet is only Mach 0.1, so an incompressible solver is fine and much cheaper."
**Related:** Mach number (Ma), Navier-Stokes equations, Euler equations (inviscid flow equations), computational fluid dynamics (CFD)
**Plain:** A choice about whether a simulated liquid or gas can be squeezed. Slow water flows are treated as unsqueezable, while fast air near the speed of sound must be squeezable.
**Simple:** Water in a garden hose barely squashes, so you ignore it; air around a jet plane squashes a lot, so you cannot.

### Metropolis-Hastings and Gibbs sampling (MCMC samplers)
**Meaning:** Markov chain Monte Carlo algorithms that draw samples from a hard-to-sample distribution. Metropolis-Hastings proposes a move and accepts it with a probability ratio; Gibbs sampling updates one variable at a time from its conditional distribution.
**Usage:** "The Metropolis-Hastings chain mixes badly, so tune the proposal width or switch to Gibbs for the conjugate parameters."
**Related:** Markov chain Monte Carlo (MCMC), Monte Carlo simulation, Ising model, random walk
**Plain:** Methods that explore a complicated set of possibilities by taking random steps and keeping or rejecting each step by a rule, so that over time the visited points reflect how likely each one is.
**Simple:** Wandering a city at night, you usually step toward busier streets but sometimes into quiet ones; your footprints end up mapping where people gather.

### N-body simulation
**Meaning:** Simulation of a system of many particles, such as stars, planets or molecules, where each particle feels forces from the others. Direct summation costs O(N²) per step, so large runs use tree or mesh methods to approximate distant interactions.
**Usage:** "The galaxy N-body run uses a tree code; direct summation would never finish with ten million particles."
**Related:** Barnes-Hut algorithm and fast multipole method (FMM), molecular dynamics (MD), particle mesh Ewald (PME), time integration
**Plain:** A computer simulation of many objects that all pull or push on each other, like stars in a galaxy, stepping their motion forward in time.
**Simple:** Like modelling every planet and moon in the solar system, where each one's gravity tugs on all the others.

### OpenFOAM
**Meaning:** An open-source C++ toolbox for computational fluid dynamics using the finite volume method on unstructured meshes. It ships many solvers for incompressible, compressible, multiphase and heat-transfer flows, configured through text dictionaries in a case directory.
**Usage:** "Copy the pitzDaily tutorial case and swap in our mesh; OpenFOAM's simpleFoam handles steady incompressible flow."
**Related:** computational fluid dynamics (CFD), finite volume method, mesh generation, turbulence modelling
**Plain:** A free, open-source software package that engineers use to simulate how liquids and gases flow around and through objects.
**Simple:** A free workshop full of tools for testing how air flows over a car or water through a pipe, all on a computer.

### physics-informed neural network (PINN)
**Meaning:** A neural network trained so its output satisfies a differential equation, by adding the equation's residual (computed with automatic differentiation) plus boundary conditions to the loss. It can solve PDEs or infer unknown parameters from sparse data.
**Usage:** "The PINN fits the sparse sensor data while the PDE residual term keeps the flow field physically plausible."
**Related:** scientific machine learning (SciML), neural operator (Fourier neural operator, FNO), automatic differentiation, partial differential equation (PDE)
**Plain:** A neural network (a learning program) that is penalized during training whenever its answers break known laws of physics, so it learns solutions that obey them.
**Simple:** A student graded both on matching the answer key and on showing work that follows the textbook formulas, so lucky guesses lose points.

### Barnes-Hut algorithm and fast multipole method (FMM)
**Meaning:** Hierarchical methods that cut the O(N²) cost of all-pairs particle interactions. Barnes-Hut groups distant particles in an octree and treats each group as one mass, giving O(N log N); FMM uses multipole expansions between cells to reach roughly O(N).
**Usage:** "Switching the gravity kernel to Barnes-Hut with an opening angle of 0.5 cut the step time by fifty."
**Related:** N-body simulation, octree, particle mesh Ewald (PME), spatial partitioning
**Plain:** Shortcuts for simulating many interacting objects: faraway clusters are treated as a single lump instead of computing every object one by one.
**Simple:** From far away a whole city pulls on you like one big weight; you only count individual buildings for the ones nearby.

### cellular automaton (cellular automata)
**Meaning:** A model made of a grid of cells, each with a discrete state updated in steps by a fixed rule that looks only at its neighbours. Simple rules like the Game of Life yield complex patterns; CAs model fire spread, traffic and crystal growth.
**Usage:** "Model the forest fire as a cellular automaton: a tree cell ignites if any neighbour is burning."
**Related:** agent-based modelling (ABM), lattice Boltzmann method, stencil computation
**Plain:** A grid of squares where each square changes its state step by step, following a simple rule based only on the squares around it.
**Simple:** A stadium wave: each person stands up only when the neighbour beside them does, and a huge pattern sweeps around.

### compartmental model (SIR model)
**Meaning:** An epidemiological model that splits a population into compartments such as Susceptible, Infected and Recovered, with ordinary differential equations governing flows between them. Variants like SEIR add an exposed stage; parameters set the infection and recovery rates.
**Usage:** "Fit the SEIR compartmental model to the case counts to estimate the reproduction number."
**Related:** ordinary differential equation (ODE), agent-based modelling (ABM), Gillespie algorithm (stochastic simulation algorithm, SSA)
**Plain:** A way to model an outbreak by sorting people into groups, such as can still catch it, currently sick and recovered, and calculating how people move between groups.
**Simple:** Three buckets labelled healthy, sick and recovered, with water flowing from one to the next at set speeds.

### density functional theory (DFT)
**Meaning:** A quantum-mechanical method that computes the ground-state electronic structure of atoms, molecules and solids from the electron density instead of the full many-electron wavefunction. Practical Kohn-Sham DFT depends on an approximate exchange-correlation functional and is the workhorse of materials and chemistry simulation.
**Usage:** "Relax the structure with DFT using the PBE functional before running the phonon calculation."
**Related:** force field (molecular mechanics), molecular dynamics (MD), ab initio method
**Plain:** A way to calculate how electrons arrange themselves in atoms and materials, using their overall density instead of tracking every electron, which makes it practical on computers.
**Simple:** Instead of tracking every person in a crowd, you study a heat map of where the crowd is densest and still predict its behaviour.

### Euler equations (inviscid flow equations)
**Meaning:** The conservation equations for mass, momentum and energy of a compressible fluid with viscosity and heat conduction neglected. They are hyperbolic, admit shock waves, and are the basis of many aerodynamics and gas-dynamics solvers.
**Usage:** "Outside the boundary layer the Euler equations are good enough to capture the shock on the wing."
**Related:** Navier-Stokes equations, incompressible vs compressible flow, Mach number (Ma), Riemann solver
**Plain:** The basic equations for how a gas flows when you ignore friction inside it, useful for fast flows like air around aircraft.
**Simple:** Imagining air as perfectly slippery, with no internal rubbing, to work out how it rushes past a plane's wing.

### FEniCS / deal.II / MOOSE (finite element frameworks)
**Meaning:** Open-source finite element frameworks: FEniCS generates solvers from variational forms written in Python (UFL), deal.II is a C++ library with adaptive mesh refinement, and MOOSE is a C++ multiphysics framework built on libMesh for coupled nuclear and materials simulations.
**Usage:** "Prototype the weak form in FEniCS, then move to MOOSE when we need coupled thermal-mechanical physics."
**Related:** finite element method (FEM), weak form, adaptive mesh refinement (AMR), multiphysics
**Plain:** Free software kits that scientists use to build simulations that split an object into many small pieces and solve physics equations on each piece.
**Simple:** Like construction kits with ready-made parts: you describe the physics, and the kit handles the heavy maths of solving it.

### force field (molecular mechanics)
**Meaning:** A parameterised potential energy function describing atomic interactions in classical simulations, made of bonded terms (bonds, angles, dihedrals) and non-bonded terms (van der Waals, electrostatics). Common families include AMBER, CHARMM and OPLS; accuracy depends on the parameter set.
**Usage:** "Use the CHARMM36 force field for the membrane; the generic one gets lipid packing wrong."
**Related:** molecular dynamics (MD), particle mesh Ewald (PME), LAMMPS / GROMACS (molecular dynamics codes), density functional theory (DFT)
**Plain:** A set of formulas and numbers that tells a simulation how strongly atoms pull, push and bend each other, treating them like balls on springs.
**Simple:** Modelling a molecule as balls joined by springs, with a rulebook saying how stiff each spring is.

### neighbor list (Verlet list, cell list)
**Meaning:** Data structures that let particle simulations find nearby pairs without checking every pair. Cell lists bin particles into a grid of cutoff-sized cells; Verlet lists store each particle's neighbours within cutoff plus a skin and are rebuilt periodically, giving roughly O(N) cost.
**Usage:** "Most of the step was the pair search; adding a Verlet list with a 0.3 nm skin fixed it."
**Related:** molecular dynamics (MD), N-body simulation, ghost cells (halo region), spatial hashing
**Plain:** Bookkeeping that remembers which particles are close to each other, so a simulation only calculates forces between nearby ones instead of every possible pair.
**Simple:** At a party you only talk with people in your corner of the room, not everyone in the building.

### Gillespie algorithm (stochastic simulation algorithm, SSA)
**Meaning:** An exact method for simulating well-mixed chemical or biological reaction systems with few molecules. Each step randomly draws the time to the next reaction and which reaction fires, weighted by current propensities, producing a statistically correct trajectory.
**Usage:** "With only a dozen mRNA copies the ODE model is misleading, so run the Gillespie algorithm and average a thousand trajectories."
**Related:** Monte Carlo simulation, compartmental model (SIR model), random walk
**Plain:** A way to simulate chemical reactions one event at a time, using random draws to decide which reaction happens next and when, which matters when there are only a few molecules.
**Simple:** Rolling dice to decide who in a small room sneezes next and how long until it happens, one sneeze at a time.

### immersed boundary method (IBM)
**Meaning:** A technique that simulates flow around complex or moving bodies on a fixed Cartesian grid by representing the body through forcing terms or modified stencils near its surface, avoiding a body-fitted mesh. Common for heart valves, swimming animals and moving parts.
**Usage:** "The flapping wing moves too much to remesh every step, so use an immersed boundary method on a fixed grid."
**Related:** mesh generation, computational fluid dynamics (CFD), fluid-structure interaction (FSI)
**Plain:** A simulation trick where an object is placed inside a simple, regular grid and the flow is nudged to respect its surface, instead of building a grid shaped around it.
**Simple:** Instead of cutting graph paper to a fish's outline, you draw the fish on the paper and mark which squares it blocks.

### Ising model
**Meaning:** A lattice model of magnetism where each site holds a spin of +1 or -1 and energy depends on neighbouring spin alignment and an external field. In 2D and higher it shows a phase transition, making it a classic Monte Carlo test case.
**Usage:** "Validate the Metropolis code on the 2D Ising model; the critical temperature is known exactly."
**Related:** Metropolis-Hastings and Gibbs sampling (MCMC samplers), Monte Carlo simulation, phase transition
**Plain:** A simple grid model of a magnet in which each spot points up or down and prefers to match its neighbours. It shows how order suddenly appears as temperature drops.
**Simple:** A crowd where each person copies neighbours' hand raising; when calm, everyone ends up matching, but when rowdy, it stays mixed.

### LAMMPS / GROMACS (molecular dynamics codes)
**Meaning:** Widely used open-source molecular dynamics packages. GROMACS is highly optimised for biomolecules such as proteins and membranes with strong GPU support; LAMMPS is a flexible, MPI-parallel code for materials, polymers and coarse-grained systems with many pluggable potentials.
**Usage:** "For the protein in water use GROMACS; for the metal alloy with an EAM potential use LAMMPS."
**Related:** molecular dynamics (MD), force field (molecular mechanics), particle mesh Ewald (PME)
**Plain:** Two popular free programs for simulating how atoms and molecules move over time, one tuned for biology, the other for materials.
**Simple:** Like two flight simulators: one specialised for airliners, the other a general one that can fly almost anything.

### Mach number (Ma)
**Meaning:** The ratio of a flow's speed to the local speed of sound. It sets the flow regime, roughly incompressible below 0.3, transonic near 1, supersonic above 1, and determines whether compressibility effects and shock waves must be modelled.
**Usage:** "At Mach 0.8 parts of the wing go supersonic, so we need a compressible solver."
**Related:** incompressible vs compressible flow, Euler equations (inviscid flow equations), Reynolds number
**Plain:** A number comparing how fast something moves through air to the speed of sound. Mach 1 means exactly the speed of sound.
**Simple:** A jet at Mach 2 flies twice as fast as sound, so you see it pass before hearing it.

### neural operator (Fourier neural operator, FNO)
**Meaning:** A neural network that learns a mapping between functions, such as from initial conditions to a PDE solution, rather than between fixed-size vectors. The Fourier neural operator applies learned filters in frequency space, giving fast surrogates that can evaluate at different resolutions.
**Usage:** "Train an FNO on the solver runs and use it as a surrogate for the design sweep; inference takes milliseconds."
**Related:** physics-informed neural network (PINN), scientific machine learning (SciML), surrogate model
**Plain:** A learning program trained on many simulation results so it can predict new results almost instantly, without running the slow simulation again.
**Simple:** After watching thousands of weather maps, you can sketch tomorrow's map in seconds instead of doing the full calculation.

### particle mesh Ewald (PME)
**Meaning:** A method for computing long-range electrostatic forces in periodic molecular simulations. It splits Ewald summation into a short-range real-space part and a long-range part solved on a grid with fast Fourier transforms, cutting cost to about O(N log N).
**Usage:** "Never truncate the charges with a plain cutoff in a protein run; use PME for the long-range part."
**Related:** molecular dynamics (MD), fast Fourier transform (FFT), force field (molecular mechanics), N-body simulation
**Plain:** A fast method for adding up electric pulls and pushes between many charged atoms, even far-apart ones, by spreading charges onto a grid.
**Simple:** Handle nearby neighbours one by one, but for distant crowds smudge them onto a map and read the overall pull from it.

### quantum computing (qubit)
**Meaning:** Computation using qubits, which can hold superpositions of 0 and 1 and become entangled, manipulated by quantum gates. Certain algorithms, such as Shor's factoring or quantum chemistry simulation, promise speedups, but current hardware is small and noisy, so error correction remains a central challenge.
**Usage:** "Quantum computing is not replacing our cluster soon; current qubits are too noisy for this chemistry problem."
**Related:** Quantum-Resistant Cryptography, density functional theory (DFT), high-performance computing (HPC)
**Plain:** A kind of computing that uses quantum bits (qubits), which can be in a blend of 0 and 1 at once, to tackle some problems ordinary computers find very hard.
**Simple:** A normal coin is heads or tails; a qubit is like a spinning coin that is a mix of both until it lands.

### quasi-random sequence (low-discrepancy sequence, Sobol, Halton)
**Meaning:** Deterministic point sequences, such as Sobol and Halton, that fill a space more evenly than random samples. Used in quasi-Monte Carlo integration, sampling and design of experiments, they often converge close to O(1/N) instead of O(1/√N).
**Usage:** "Swap the random draws for a scrambled Sobol sequence; the integral converges with a tenth of the samples."
**Related:** Monte Carlo simulation, Sobol indices, design of experiments (DOE)
**Plain:** A way of picking sample points that spreads them out evenly instead of purely at random, so fewer samples give a good estimate.
**Simple:** Planting seeds by hand in a tidy spread rather than throwing a handful, which leaves clumps and bare patches.

### random walk
**Meaning:** A stochastic process in which a position changes by a sequence of random steps. It models diffusion, Brownian motion and stock prices, underlies Markov chain Monte Carlo, and its spread grows with the square root of the number of steps.
**Usage:** "Model the tracer as a random walk; the diffusion coefficient comes straight from the step size and rate."
**Related:** Monte Carlo simulation, Metropolis-Hastings and Gibbs sampling (MCMC samplers), diffusion
**Plain:** A path made of steps in random directions. It is used to model things like spreading smells, drifting particles and wandering prices.
**Simple:** Someone flips a coin at each corner to choose left or right; after an hour they have drifted somewhere unpredictable.

### scientific machine learning (SciML)
**Meaning:** The field combining machine learning with scientific models and simulation, for example physics-informed networks, neural operators, learned surrogates and differentiable simulators. It aims for models that respect physical laws, need less data and run faster than traditional solvers.
**Usage:** "The SciML approach embeds the conservation law in the model, so it extrapolates better than a plain network."
**Related:** physics-informed neural network (PINN), neural operator (Fourier neural operator, FNO), surrogate model
**Plain:** Mixing machine learning (programs that learn from data) with scientific knowledge and simulations, so the results are fast but still respect the laws of nature.
**Simple:** Teaching an apprentice with both worked examples and the textbook rules, so they guess well and never break the rules.

### Lennard-Jones potential (12-6 potential)
**Meaning:** A simple formula for the energy between two neutral atoms: strong repulsion when very close, weak attraction further away, and zero in the distance. Usually cut off beyond a few atom diameters to save time.
**Usage:** "Start with a Lennard-Jones fluid before you add charges, it's the standard test."
**Related:** force field, molecular dynamics, neighbor list, periodic boundary conditions
**Plain:** A formula for how two atoms attract each other from a small distance and push each other away when they get too close.
**Simple:** Two people on a small sofa: happy to sit near, but not on each other's lap.

### machine-learned interatomic potential (MLIP, neural network potential)
**Meaning:** A model trained on quantum-mechanical calculations that predicts energies and forces between atoms. It comes near their accuracy at a tiny fraction of the cost, but can fail badly for structures unlike its training data.
**Usage:** "The machine-learned interatomic potential exploded at 2,000 K because we only trained on room temperature."
**Related:** force field, density functional theory, molecular dynamics, surrogate model
**Plain:** A trained program that quickly estimates how atoms push and pull on each other. It is only reliable for situations similar to those it has seen.
**Simple:** An apprentice who learned from a master's examples: quick and good, until something unfamiliar turns up.

### coarse-grained model (coarse graining, CG model)
**Meaning:** A simulation model that merges groups of atoms or particles into single larger beads with effective forces. It reaches much longer times and larger systems, but loses fine detail such as hydrogen bonds.
**Usage:** "Fold it in the coarse-grained model first, then map the result back to all atoms."
**Related:** molecular dynamics, force field, reduced-order model, Lennard-Jones potential
**Plain:** Several small parts are treated as one bigger part. The simulation runs much faster but shows less detail.
**Simple:** A map that draws a city as one dot is useless for finding a street, but great for planning a long trip.

### SUNDIALS (CVODE, IDA, ARKODE)
**Meaning:** An open-source suite of solvers from Lawrence Livermore National Laboratory for ODEs, DAEs and nonlinear systems, with adaptive steps and sensitivities. Many simulation tools use it internally, and it runs on parallel machines and GPUs.
**Usage:** "Don't write your own stiff integrator, call CVODE from SUNDIALS."
**Related:** ODE solver, differential-algebraic equation, BDF, stiffness
**Plain:** A free, well-tested collection of programs that solve equations about change over time.
**Simple:** Hiring an experienced removal firm instead of building your own truck.

### Modelica (equation-based modeling)
**Meaning:** An open language for modeling physical systems by stating equations and connecting components such as pumps, resistors or gears. The tool decides how to solve the equations; OpenModelica and Dymola are common implementations.
**Usage:** "In Modelica you connect the heat pump and the tank, and the tool sorts out the equations."
**Related:** differential-algebraic equation, functional mock-up unit, co-simulation, system dynamics
**Plain:** A language for describing machines and systems by connecting parts. The computer works out how the parts influence each other.
**Simple:** Building with model railway pieces: you connect the track, and the train knows where it can go.

### mathematical model
**Meaning:** A description of a real system as equations, variables and parameters, deliberately simplified to the effects that matter for the question. A simulation solves it numerically, so its result can never be better than the model's assumptions.
**Usage:** "The solver is fine, the mathematical model just ignores friction."
**Related:** modeling assumption, verification and validation, differential equation, calibration
**Plain:** A set of equations that stands in for something real, keeping only the parts that matter.
**Simple:** A subway map is not the city, but it answers how to get from one station to another.

### modeling assumption
**Meaning:** A simplification built into a model, such as rigid walls, steady flow or constant material properties. It makes the problem solvable and limits the range where results can be trusted, so it should be stated and checked.
**Usage:** "Incompressible is a fine modeling assumption here, we're nowhere near the speed of sound."
**Related:** mathematical model, model credibility, sensitivity analysis, ideal gas assumption
**Plain:** Something the model takes for granted to keep things simple. If it is not true, the results may be wrong.
**Simple:** Planning travel time by assuming no traffic works at midnight and fails at rush hour.

### ideal gas assumption
**Meaning:** Treating a gas as obeying pV = nRT, as if its molecules had no size and no attraction. It is accurate for many gases at moderate pressure and temperature, and fails near condensation or at high pressure.
**Usage:** "At 200 bar the ideal gas assumption is off, plug in a real equation of state."
**Related:** equation of state, compressible flow, modeling assumption
**Plain:** A simple rule linking a gas's pressure, volume and temperature, good enough in ordinary conditions.
**Simple:** Treating people in a nearly empty hall as never bumping into each other, which fails when it gets packed.

### geometry clean-up (defeaturing)
**Meaning:** Simplifying and repairing a CAD model before meshing by removing small holes, fillets, logos and slivers and closing gaps. It avoids huge numbers of tiny or distorted cells, but removed details must not affect the result.
**Usage:** "Defeature the screw threads, or the mesher will put a million cells in them."
**Related:** mesh generation, pre-processing (simulation setup), NURBS, mesh quality
**Plain:** Tidying a 3D design by removing tiny details that would only slow the simulation.
**Simple:** Drawing a house for a wind study without the doorknobs.

### pre-processing (simulation setup)
**Meaning:** Everything done before the solver runs: preparing geometry, generating the mesh, assigning materials, loads, boundary and initial conditions and choosing solver settings. Errors made here often matter more than the numerical method.
**Usage:** "Most of the week went into pre-processing, the solve itself takes an hour."
**Related:** post-processing, mesh generation, boundary condition, geometry clean-up (defeaturing)
**Plain:** Preparing everything the simulation needs before pressing start.
**Simple:** Washing, cutting and measuring ingredients before anything goes on the stove.

### commercial solver (ANSYS, Abaqus, COMSOL)
**Meaning:** Licensed engineering simulation packages that combine meshing, physics models, solvers and post-processing with vendor support. Licenses can limit how many jobs or cores run at once, which matters when using them on clusters.
**Usage:** "The job is pending because all the Abaqus license tokens are in use."
**Related:** CAE (computer-aided engineering), finite element method, license server, open-source solver
**Plain:** Paid programs engineers use to simulate stress, heat, flow and similar effects.
**Simple:** A fully equipped rented workshop: powerful, but only so many people may use it at once.

### CAE (computer-aided engineering)
**Meaning:** The use of software simulation and analysis, such as finite element and fluid dynamics studies, to evaluate and improve designs during product development, reducing the number of physical prototypes needed.
**Usage:** "CAE flags the bracket before we cut any metal."
**Related:** CAD, finite element method, computational fluid dynamics, digital twin
**Plain:** Testing a product design on the computer before building it. CAE means computer-aided engineering.
**Simple:** Crash testing a virtual car many times before wrecking a real one.

### mesh refinement
**Meaning:** Using smaller cells, or higher-order elements, where the solution changes quickly, such as near walls, shocks or notches. It improves accuracy at higher cost, and adaptive methods choose the places automatically from error estimates.
**Usage:** "Refine the mesh around the hole, leave the far field coarse."
**Related:** adaptive mesh refinement, mesh convergence study, CFL condition, singularity (stress singularity)
**Plain:** Making the calculation grid finer in the places where more detail is needed.
**Simple:** A street map that zooms in on the busy old town but keeps the countryside coarse.

### negative volume (inverted element)
**Meaning:** A mesh cell that has turned inside out, so its Jacobian or computed volume is negative. It arises from bad meshing or extreme deformation and usually stops the solver. Remeshing, smoothing or smaller load steps can help.
**Usage:** "It crashed with negative volume in element 5012, the rubber seal folded over."
**Related:** Jacobian, mesh quality, large deformation (geometric nonlinearity), remeshing
**Plain:** One little piece of the model gets so squashed that it flips inside out, and the calculation cannot continue.
**Simple:** A glove finger pushed back through itself no longer has a proper inside and outside.

### singularity (stress singularity)
**Meaning:** A point where the idealized model predicts infinite values, such as stress at a sharp inside corner or point load. Computed peaks keep rising with refinement, so the geometry should be rounded or the value not used directly.
**Usage:** "That red spot is a stress singularity, add a fillet radius before you worry about it."
**Related:** mesh refinement, mesh convergence study, linear elasticity, fracture mechanics
**Plain:** A spot where the math says a value is endlessly large, which cannot happen in a real part.
**Simple:** A perfectly sharp needle would press with limitless pressure, but real tips are slightly rounded.

### stress and strain
**Meaning:** Stress is the internal force per unit area in a material, and strain is its relative deformation, such as change in length over original length. A material law connects them, and structural solvers compute both.
**Usage:** "Check whether the stress stays below yield and the strain is small enough for linear analysis."
**Related:** Young's modulus, von Mises stress, linear elasticity, constitutive model
**Plain:** Stress is how hard the inside of a material is being pushed or pulled. Strain is how much it changes shape.
**Simple:** Pull a rubber band: the tension in it is stress, how much longer it gets is strain.

### von Mises stress
**Meaning:** A scalar computed from the full stress state that measures how strongly a material is being distorted. For ductile metals, yielding is predicted when it reaches the yield strength. It is unsuitable for brittle materials.
**Usage:** "Max von Mises is 180 MPa and yield is 250, so we're fine under this load."
**Related:** stress and strain, yield strength, safety factor, principal stress
**Plain:** One number summarizing all the forces inside a metal part, used to judge whether it will bend permanently.
**Simple:** A single overall fever reading instead of a dozen separate measurements.

### Young's modulus
**Meaning:** The material property giving the ratio of stress to strain in the linear elastic range, a measure of stiffness. Structural simulations need it as input, and unit mistakes with it are a common source of wildly wrong deflections.
**Usage:** "The part bends a thousand times too much, check whether Young's modulus is in GPa or MPa."
**Related:** Poisson's ratio, stress and strain, linear elasticity
**Plain:** A number saying how stiff a material is, that is, how much force it takes to stretch it.
**Simple:** Steel has a very high value and barely gives, rubber a very low one and stretches easily.

### Poisson's ratio
**Meaning:** The ratio of sideways contraction to lengthwise stretch when a material is pulled. Many metals are near 0.3, and rubber approaches 0.5, meaning almost no volume change, which can cause locking in finite element models.
**Usage:** "Poisson's ratio 0.499 will lock those linear elements, use a mixed formulation."
**Related:** Young's modulus, linear elasticity, locking (shear locking)
**Plain:** How much a material gets thinner when you stretch it.
**Simple:** Pull a lump of chewing gum and watch the middle narrow as it gets longer.

### safety factor
**Meaning:** The ratio of a part's capacity, such as yield strength or failure load, to the expected load or stress. A value above 1 leaves a margin for uncertainty in loads, materials and the model. Required values depend on the application.
**Usage:** "The simulation gives a safety factor of 1.2, the spec asks for at least 2."
**Related:** von Mises stress, yield strength, uncertainty quantification, model credibility
**Plain:** How many times stronger something is than it strictly needs to be.
**Simple:** A shelf that can hold 40 kilos but only ever carries 10 has a factor of four.

### buckling analysis
**Meaning:** A study of when a slender or thin structure under compression suddenly deflects sideways and loses stiffness. Linear eigenvalue analysis gives critical loads and shapes, but imperfections lower the real value, often calling for nonlinear analysis.
**Usage:** "Stress is low, but run a buckling analysis on those thin struts."
**Related:** eigenvalue, large deformation (geometric nonlinearity), safety factor, finite element method
**Plain:** Checking whether a thin part will suddenly fold sideways when squeezed.
**Simple:** Press down on a drinking straw: it holds, then all at once it kinks.

### resonance
**Meaning:** A large response that occurs when a structure or system is excited near one of its natural frequencies, limited mainly by damping. Modal analysis finds those frequencies so designs can keep operating loads away from them.
**Usage:** "The motor runs at 48 Hz and the first mode is 50, that's asking for resonance."
**Related:** modal analysis, natural frequency, damping, eigenvalue
**Plain:** Shaking something at just its own favorite rhythm makes the swings grow very large.
**Simple:** Small, well-timed pushes send a playground swing higher and higher.

### linear elasticity
**Meaning:** A material and deformation model where stress is proportional to strain, displacements are small and the shape returns fully after unloading. It yields a linear system solved once, and is invalid beyond yield or for large motion.
**Usage:** "Start with linear elasticity, go nonlinear only if the strains get big."
**Related:** Young's modulus, Poisson's ratio, large deformation (geometric nonlinearity), plasticity
**Plain:** The simple model where a part stretches in proportion to the force and springs back afterwards.
**Simple:** A spring: twice the weight, twice the stretch, and back to normal when you remove it.

### large deformation (geometric nonlinearity)
**Meaning:** A regime where displacements or rotations are big enough that the changed shape affects stiffness and load direction. Equilibrium must be solved on the deformed geometry, incrementally and iteratively.
**Usage:** "The tip moves half its own length, switch on large deformation."
**Related:** linear elasticity, Newton-Raphson method, load stepping, buckling analysis
**Plain:** When something bends so much that its new shape changes how it reacts to further force.
**Simple:** A fishing rod gets harder to bend further once it is already curved.

### laminar vs turbulent flow
**Meaning:** Laminar flow moves in smooth, orderly layers, turbulent flow is irregular and full of swirls that mix strongly. The Reynolds number indicates which to expect, and the choice decides whether a turbulence model is needed.
**Usage:** "At this Reynolds number it's laminar, turn the turbulence model off."
**Related:** Reynolds number, turbulence, boundary layer, viscosity
**Plain:** Fluid can glide along calmly in layers or tumble around chaotically.
**Simple:** A thin, glassy stream from a tap versus a splashing gush when you open it fully.

### turbulence
**Meaning:** Chaotic, three-dimensional flow with swirls across a wide range of sizes, where energy passes from large eddies to small ones and dissipates. Resolving all of them is usually too expensive, so simulations model some or most of it.
**Usage:** "We can't afford to resolve the turbulence, so it's RANS or LES."
**Related:** direct numerical simulation, large eddy simulation, Reynolds number, k-epsilon and k-omega models
**Plain:** The messy swirling of air or water, with whirls inside whirls.
**Simple:** Stirred cream in coffee breaking into ever finer curls until it blends in.

### viscosity
**Meaning:** A fluid's resistance to deforming and flowing, caused by internal friction between layers. It enters the Navier-Stokes equations and the Reynolds number. Some fluids, such as paint or blood, change viscosity with how fast they are sheared.
**Usage:** "Check the viscosity units, dynamic and kinematic got mixed up in the input."
**Related:** Reynolds number, Navier-Stokes equations, non-Newtonian fluid, boundary layer
**Plain:** How thick or runny a liquid or gas is.
**Simple:** Honey pours slowly, water splashes: honey has much higher viscosity.

### boundary layer
**Meaning:** The thin region next to a surface where flow velocity rises from zero at the wall to the free stream value. It governs friction drag, heat transfer and separation, and needs fine wall-normal cells or wall functions.
**Usage:** "Add prism layers, the boundary layer isn't resolved and the drag is off."
**Related:** no-slip condition, y plus, wall function, drag and lift coefficient
**Plain:** The thin skin of slowed-down air or water right next to a surface.
**Simple:** In a river, water touching the bank barely moves, while a little farther out it runs at full speed.

### drag and lift coefficient
**Meaning:** Dimensionless numbers obtained by dividing the drag or lift force by dynamic pressure times a reference area. They allow comparison across sizes and speeds, provided the reference area and conditions are stated.
**Usage:** "Our drag coefficient is 30 percent high, is the reference area the same as the experiment's?"
**Related:** Reynolds number, boundary layer, computational fluid dynamics, vortex shedding
**Plain:** Scores for how strongly a shape is held back or pushed upward by air or water, independent of its size.
**Simple:** Like fuel use per hundred kilometers, it lets you compare very different vehicles fairly.

### vortex shedding
**Meaning:** The periodic release of swirls from alternating sides of a blunt body in a flow, causing an oscillating side force. If its frequency, described by the Strouhal number, approaches a natural frequency, strong vibration can result.
**Usage:** "A steady solver won't converge here, the cylinder is shedding vortices. Go transient."
**Related:** Strouhal number, resonance, Reynolds number, transient simulation
**Plain:** Wind or water passing an object makes whirls peel off left and right in turn, which can shake it.
**Simple:** Overhead wires humming in the wind, because swirls peel off above and below them in turn.

### k-epsilon and k-omega models
**Meaning:** Two-equation turbulence models used in averaged flow simulations. Both solve for turbulent kinetic energy k, plus either its dissipation rate epsilon or specific dissipation omega. The k-omega SST variant blends them to handle walls and separation better.
**Usage:** "Switch from k-epsilon to SST, we care about where the flow separates."
**Related:** turbulence, Reynolds-averaged Navier-Stokes, eddy viscosity, wall function
**Plain:** Two popular shortcut formulas that estimate the effect of swirling flow without simulating every swirl.
**Simple:** Forecasting how crowded a station gets from averages instead of tracking each traveler.

### pressure-velocity coupling
**Meaning:** The challenge, in incompressible flow, that velocity must satisfy momentum and continuity while pressure has no equation of its own. Algorithms such as SIMPLE and PISO iterate between them, or coupled solvers solve both at once.
**Usage:** "Use PISO for the transient case, SIMPLE is meant for steady state."
**Related:** SIMPLE algorithm, pressure projection, staggered grid (MAC grid), Navier-Stokes equations
**Plain:** In liquid simulations, pressure and flow speed depend on each other, so they must be worked out together.
**Simple:** Two people carrying a long table must keep adjusting to each other until it sits level.

### multiphase flow
**Meaning:** Flow containing more than one phase or immiscible fluid, such as bubbles in liquid, sprays or sand in water. Methods track the interface, treat phases as interpenetrating continua or follow individual particles.
**Usage:** "For the sloshing tank, treat it as multiphase with volume of fluid."
**Related:** volume of fluid method, level set, Lagrangian particle tracking
**Plain:** Simulating mixtures that flow together, such as water with air bubbles or air with dust.
**Simple:** A fizzy drink being poured: liquid and bubbles move together but behave differently.

### heat conduction, convection and radiation
**Meaning:** The three modes of heat transfer a thermal model may include: conduction through material, convection carried by moving fluid and radiation as electromagnetic waves, which grows with the fourth power of absolute temperature.
**Usage:** "At these furnace temperatures you can't drop radiation from the heat model."
**Related:** heat equation, heat transfer coefficient, view factor, thermal expansion
**Plain:** Heat travels by touch, by being carried in moving air or liquid, and as invisible glow.
**Simple:** A hot pan handle, warm air rising above the stove and the warmth you feel from a fire.

### thermal expansion
**Meaning:** The change in size of a material with temperature. Where parts are constrained, heated unevenly or made of different materials, it produces thermal stress, so thermal results are often passed to a structural analysis.
**Usage:** "The solder cracks because the two materials have different thermal expansion."
**Related:** coupled simulation, stress and strain, coefficient of thermal expansion
**Plain:** Things usually grow a little when heated, which can strain them if they have no room.
**Simple:** Bridges have gaps in the road so the deck can lengthen on hot days.

### Maxwell's equations
**Meaning:** The four equations describing how electric and magnetic fields arise from charges and currents and change over time. Electromagnetic simulators solve them for antennas, circuits and optics, using methods such as FDTD or finite elements.
**Usage:** "The FDTD code just marches Maxwell's equations on a staggered grid."
**Related:** FDTD method, wave equation, absorbing boundary condition, finite element method
**Plain:** The basic laws of electricity, magnetism and light, which computers solve to design things like antennas.
**Simple:** The rulebook telling how a phone signal travels and bounces around a room.

### Schrödinger equation
**Meaning:** The basic equation of non-relativistic quantum mechanics for the wave function of particles. Exact solutions exist only for very small systems, so quantum chemistry and materials codes use approximations such as density functional theory.
**Usage:** "We can't solve the Schrödinger equation exactly for 200 atoms, that's why we use DFT."
**Related:** density functional theory, eigenvalue problem, wave function, Hartree-Fock method
**Plain:** The rule for how very small things like electrons behave. Computers can usually only solve it approximately.
**Simple:** Rules of a game simple to state but impossible to play out fully once there are many players.

### energy drift
**Meaning:** A slow, systematic change in total energy in a simulation of a system that should conserve it. It signals too large a time step, a non-symplectic integrator, discontinuous forces or loose solver tolerances.
**Usage:** "There's energy drift in the MD run, halve the time step and compare."
**Related:** symplectic integrator, time step, molecular dynamics, conservation law
**Plain:** Energy in the simulation slowly appears or vanishes although it should stay constant, a sign something is off.
**Simple:** A cash box that should balance but is a few coins off more each day.

### multiscale modeling
**Meaning:** Connecting models that work at different length or time scales, such as atomistic and continuum, either by passing computed properties upward or by running them together in different regions. The handover between scales is the hard part.
**Usage:** "We get the stiffness from the atomistic runs and feed it to the part-level model, simple multiscale."
**Related:** molecular dynamics, finite element method, homogenization, coarse graining
**Plain:** Combining a very detailed simulation of tiny things with a rougher one of the whole object.
**Simple:** Studying one brick closely to learn its strength, then using that number to design the whole wall.

### weakly vs strongly coupled
**Meaning:** Ways of linking solvers for interacting physics. Weak or loose coupling exchanges data once per time step, strong coupling iterates within each step until they agree, or solves one combined system. Strong coupling costs more but is more stable.
**Usage:** "The light flap in water blows up when weakly coupled, we need strong coupling."
**Related:** coupled simulation, fluid-structure interaction, operator splitting
**Plain:** Two simulations either swap notes once and move on, or keep swapping until both agree.
**Simple:** Sending one message and acting on it, versus talking it through until you are both on the same page.

### inverse crime
**Meaning:** Testing an inversion method on synthetic data generated with the same model and discretization used to invert it. Results look unrealistically good. Generate data on a finer or different model and add noise.
**Usage:** "You made the test data with the same mesh, that's an inverse crime."
**Related:** inverse problem, calibration, synthetic data, verification and validation
**Plain:** Testing a method on made-up data created by the method's own assumptions, which makes it look better than it is.
**Simple:** Writing an exam yourself and then being proud of your score.

### Kalman filter
**Meaning:** A recursive estimator that alternates a model forecast with a correction from noisy measurements, weighting each by its uncertainty. It is optimal for linear systems with Gaussian noise, and extended and ensemble versions handle nonlinear ones.
**Usage:** "Run an ensemble Kalman filter to pull the model state toward the observations."
**Related:** data assimilation, ensemble Kalman filter, state estimation, forecast ensemble spread
**Plain:** A method that blends a prediction with imperfect measurements to get a better estimate than either alone.
**Simple:** Your guess of where you are, from walking speed, gets nudged each time you glimpse a landmark.

### forecast ensemble spread
**Meaning:** The variation among members of an ensemble forecast started from slightly different states or model settings. A large spread signals low confidence, and a well-calibrated ensemble's spread matches its typical error.
**Usage:** "The ensemble spread blows up after day six, don't promise anything beyond that."
**Related:** ensemble forecast, chaos (sensitive dependence, butterfly effect), uncertainty quantification, Kalman filter
**Plain:** How much repeated forecasts disagree. The more they disagree, the less certain the outlook.
**Simple:** Ask twenty forecasters: if they all say rain, trust it more than if they are split.

### climate model vs weather model
**Meaning:** Both solve similar atmospheric physics. A weather model starts from observed conditions to predict specific days ahead. A climate model runs for decades or centuries, coupling ocean, ice and more, to study statistics under given forcings.
**Usage:** "Don't read that climate model run as a forecast for a particular Tuesday in 2060."
**Related:** forecast ensemble spread, scenario run (what-if simulation), data assimilation, general circulation model
**Plain:** A weather model asks what happens this week. A climate model asks what is typical over many years.
**Simple:** Guessing the next dice roll versus knowing the average after a thousand rolls.

### scenario run (what-if simulation)
**Meaning:** A simulation carried out under a chosen set of assumptions, such as an emission path, design variant or policy, to compare outcomes. It shows what would follow if the assumptions held, not what will happen.
**Usage:** "Queue a scenario run with the inflow doubled and compare it to the baseline."
**Related:** baseline, parameter sweep, sensitivity analysis, climate model vs weather model
**Plain:** Trying out "what if" questions on a computer model.
**Simple:** Working out your budget if rent went up, before it actually does.

### epidemic simulation
**Meaning:** Modeling the spread of an infectious disease, with compartment models such as SIR that group people by state or with agent-based models of individuals and contacts. Results are sensitive to uncertain contact and transmission parameters.
**Usage:** "The SIR model is enough for the trend, schools and households need an agent-based one."
**Related:** agent-based model, ordinary differential equation, basic reproduction number, scenario run (what-if simulation)
**Plain:** A computer model of how an illness moves through a population.
**Simple:** Like tracking how a rumor spreads: who has heard it, who can still hear it and who stopped passing it on.

### queueing model
**Meaning:** A model of arrivals waiting for limited servers, described by arrival and service time distributions. Simple cases have formulas, complex ones are studied by discrete event simulation. Waiting times rise steeply as utilization nears 100 percent.
**Usage:** "A queueing model says one more scanner cuts the wait in half."
**Related:** discrete event simulation, Poisson process, Little's law, traffic simulation
**Plain:** Math for waiting lines: how long people or tasks wait when only so many can be served.
**Simple:** One checkout during a rush: a few extra shoppers make the line grow much longer.

### traffic simulation
**Meaning:** Computer modeling of road traffic, either as individual vehicles with driving rules or as a continuous density flow. It is used to test signal timing, lane layouts and disruptions, and needs calibration against counts.
**Usage:** "Run the traffic simulation with the bridge closed and see where it backs up."
**Related:** agent-based model, cellular automaton, queueing model, calibration
**Plain:** A virtual road network where you can test changes before building them.
**Simple:** A toy city where you can retime the lights and watch the jams move.

### financial Monte Carlo simulation
**Meaning:** Generating many random paths of prices or risk factors from a stochastic model and averaging the outcomes, to price derivatives or estimate risk. Its statistical error shrinks with the square root of the number of paths.
**Usage:** "Halving the error needs four times as many Monte Carlo paths."
**Related:** Monte Carlo method, Brownian motion (Wiener process), stochastic differential equation, variance reduction
**Plain:** Playing out thousands of possible market futures by chance to estimate values and risks.
**Simple:** Rolling dice for a thousand imaginary years to see how often you would end up broke.

### percolation model
**Meaning:** A model where sites or links of a lattice or network are occupied at random, studying when a connected cluster spans the system. A sharp threshold appears, used to describe porous flow, conductivity and spreading.
**Usage:** "Below the percolation threshold no path crosses the sample, so permeability is basically zero."
**Related:** phase transition, random graph, Monte Carlo method, porous media
**Plain:** A study of when randomly placed connections suddenly link one side to the other.
**Simple:** Adding stepping stones at random in a pond until you can suddenly cross it.

### reaction-diffusion model (Turing pattern)
**Meaning:** Equations for substances that react locally and spread by diffusion. With suitable rates and different diffusion speeds, an even mixture can spontaneously form spots or stripes, known as Turing patterns, a topic in chemistry and biology.
**Usage:** "Play with the feed rate in the reaction-diffusion model and the spots turn into stripes."
**Related:** diffusion equation, Gray-Scott model, partial differential equation, pattern formation
**Plain:** Math showing how chemicals that spread and react can create spots and stripes on their own.
**Simple:** A proposed explanation for how an animal's coat can grow patterns without anyone drawing them.

### black-box vs white-box model
**Meaning:** A black-box model maps inputs to outputs learned from data, with no physical meaning inside. A white-box model is built from known physical laws. Gray-box models combine the two, and they differ in how far they extrapolate.
**Usage:** "The black-box fit is great inside the training range, outside it I'd trust the white-box one."
**Related:** surrogate model, mathematical model, physics-informed neural network, extrapolation
**Plain:** One model only learns from examples, the other is built from understanding how the thing works.
**Simple:** Knowing a vending machine gives cola for button three, versus knowing the mechanism inside.

### foundation model for science
**Meaning:** A large model pretrained on broad scientific data, such as atmospheric records, molecular structures or simulation output, then adapted to many tasks. It can be much faster than solvers for some of them, but needs validation outside its training data.
**Usage:** "We fine-tune a foundation model for the potential instead of training from scratch."
**Related:** surrogate model, fine-tuning, AI weather model (GraphCast), transfer learning
**Plain:** A big AI system trained on lots of science data that can then be adjusted for many research jobs.
**Simple:** A person with broad general training who needs only a short course for each new task.

### AI weather model (GraphCast)
**Meaning:** A neural network trained on decades of reconstructed past weather to step the global atmosphere forward. GraphCast uses a graph neural network. Once trained it forecasts far faster than physics-based models, but depends on their data and initial analyses.
**Usage:** "The AI weather model produces a ten day forecast on one GPU, compare it against the physics run."
**Related:** foundation model for science, reanalysis data, graph neural network, climate model vs weather model
**Plain:** A forecasting program that learned from past weather instead of calculating the physics.
**Simple:** An old sailor who has seen so many skies that a glance tells what usually comes next.

### quantum circuit simulator
**Meaning:** A classical program that computes the behavior of a quantum circuit, for example by tracking the full state vector, whose memory doubles with every added qubit. It is used to develop and check algorithms before using real hardware.
**Usage:** "Test it on the simulator first, 30 qubits already needs about 16 GB for the state vector."
**Related:** qubit, state vector, tensor network, quantum computing
**Plain:** Software on an ordinary computer that imitates a quantum computer, practical only for small sizes.
**Simple:** A flight simulator for a very new kind of machine, fine for small trips only.

### model credibility
**Meaning:** The degree of justified trust in a simulation for a specific decision. It rests on verification, validation against relevant data, uncertainty estimates, documented assumptions and the consequences of being wrong.
**Usage:** "Before this result drives the design review, we have to argue model credibility."
**Related:** verification and validation, uncertainty quantification, modeling assumption, safety factor
**Plain:** How much you can rely on a computer simulation when a real decision depends on it.
**Simple:** You trust a friend's restaurant tips more once several have turned out well, and only for food they know.
