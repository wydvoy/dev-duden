# Simulation Engineering

### physics engine (simulation engine)
**Meaning:** Software integrating governing equations, time stepping, and I/O for a class of physical systems.
**Usage:** "Pick a physics engine that exposes checkpointing and restart, not just pretty output."
**Related:** solver, time integration, meshing, verification and validation

### computational fluid dynamics (CFD)
**Meaning:** Numerical simulation of fluid flow governed by mass, momentum, and energy conservation equations.
**Usage:** "Run CFD on the wing at three angles of attack for the design sweep."
**Related:** Navier-Stokes equations, turbulence modelling, mesh generation, finite volume method

### computational structural mechanics (CSM, CSD)
**Meaning:** Simulation of stresses and deformations in solids under loads, dynamics, and contact.
**Usage:** "CSM predicted the bracket yielding at two-thirds of the proof load."
**Related:** finite element method, nonlinear elasticity, contact mechanics, fatigue analysis

### molecular dynamics (MD)
**Meaning:** Simulating atomic motion by integrating Newton's equations with interatomic potentials.
**Usage:** "MD runs show the interface debonding before any continuum model does."
**Related:** interatomic potential, thermostat, equilibration, Verlet integration

### discrete element method (DEM)
**Meaning:** Tracking individual particles interacting by contact forces, used for granular media.
**Usage:** "DEM captures the jamming transition that averaged models miss."
**Related:** particle methods, contact model, granular flow, molecular dynamics

### Monte Carlo simulation
**Meaning:** Estimating outcomes by random sampling of inputs or stochastic processes.
**Usage:** "Monte Carlo simulation put a confidence interval on the failure probability."
**Related:** stochastic modelling, sampling, uncertainty quantification, Markov chain Monte Carlo

### Markov chain Monte Carlo (MCMC)
**Meaning:** Sampling from a posterior distribution by constructing a Markov chain with the target as its stationary distribution.
**Usage:** "MCMC calibrated the uncertain conductivity against the three experiments."
**Related:** Monte Carlo simulation, Bayesian inference, sampling, convergence diagnostics

### agent-based modelling (ABM)
**Meaning:** Simulating systems as collections of autonomous agents with local rules and interactions.
**Usage:** "Agent-based modelling reproduced the flocking pattern from three simple rules."
**Related:** discrete-event simulation, stochastic modelling, systems modelling

### discrete-event simulation (DES)
**Meaning:** Simulating systems whose state changes only at discrete event times, such as queues and logistics.
**Usage:** "Discrete-event simulation found the bottleneck workstation in the line."
**Related:** agent-based modelling, queueing, event scheduling, system dynamics

### system dynamics
**Meaning:** Modelling stocks, flows, and feedback loops in continuous time, often at policy scale.
**Usage:** "System dynamics linked inventory, hiring, and backlog in one feedback diagram."
**Related:** ODE modelling, feedback loops, discrete-event simulation

### multiphysics (coupled physics)
**Meaning:** Simulations where multiple physical phenomena interact, such as fluid flow with heat transfer and deformation.
**Usage:** "Multiphysics coupling means the temperature field moves the stress field."
**Related:** multiphysics coupling, fluid-structure interaction, conjugate heat transfer

### multiphysics coupling (coupled simulation)
**Meaning:** Exchanging fields between physics solvers and iterating until the coupled solution is consistent.
**Usage:** "Loose multiphysics coupling converged in three exchange iterations per step."
**Related:** multiphysics, operator splitting, co-simulation, fixed-point iteration

### fluid-structure interaction (FSI)
**Meaning:** Two-way coupling between fluid flow and deformable structures.
**Usage:** "FSI captured the valve flutter that a one-way load transfer missed."
**Related:** multiphysics coupling, added mass, partitioned coupling, aeroelasticity

### conjugate heat transfer (CHT)
**Meaning:** Coupled conduction in solids with convection in fluids at their shared interface.
**Usage:** "Conjugate heat transfer predicts the hot spot the isothermal wall hid."
**Related:** heat transfer, thermal coupling, interface conditions, multiphysics

### thermal-structural coupling
**Meaning:** Coupling temperature fields into structural deformation and stress.
**Usage:** "Thermal-structural coupling explained the bolt-load loss after heat-up."
**Related:** multiphysics, thermal expansion, CHT, thermo-mechanical fatigue

### electro-thermal coupling
**Meaning:** Interaction between electric current, Joule heating, and thermal response.
**Usage:** "Electro-thermal coupling shows the busbar heating itself into higher resistance."
**Related:** Joule heating, multiphysics, semiconductor simulation

### aeroelasticity / flutter simulation
**Meaning:** Simulating interaction between aerodynamic forces and structural vibration, including flutter instability.
**Usage:** "Flutter simulation set the speed limit well below the static-load prediction."
**Related:** fluid-structure interaction, modal analysis, stability margin

### co-simulation
**Meaning:** Running coupled simulators from different tools exchanging data through a standard interface such as FMI.
**Usage:** "Co-simulation via FMI let the controls model drive the plant model."
**Related:** multiphysics coupling, functional mock-up unit, partitioned coupling

### functional mock-up unit (FMU)
**Meaning:** A packaged model component implementing the Functional Mock-up Interface for co-simulation or model exchange.
**Usage:** "Export the hydraulic model as an FMU so the system simulator can import it."
**Related:** co-simulation, FMI, model exchange, black-box model

### surrogate model (emulator, metamodel)
**Meaning:** A cheap statistical approximation trained on simulation outputs to predict results at new inputs.
**Usage:** "A Gaussian-process surrogate replaced the overnight runs in the optimisation loop."
**Related:** reduced-order model, Gaussian process, design of experiments, response surface

### reduced-order model (ROM)
**Meaning:** A low-dimensional approximation of a high-dimensional simulation preserving key dynamics.
**Usage:** "The reduced-order model evaluates in milliseconds versus an hour for the full solver."
**Related:** surrogate model, proper orthogonal decomposition, Galerkin projection, model reduction

### proper orthogonal decomposition (POD)
**Meaning:** A data-driven decomposition extracting dominant spatial modes from simulation snapshots.
**Usage:** "POD modes captured 99% of the wake energy in twelve modes."
**Related:** reduced-order model, singular value decomposition, snapshot method, dynamic mode decomposition

### dynamic mode decomposition (DMD)
**Meaning:** Extracting coherent spatiotemporal modes and their frequencies from time-resolved data.
**Usage:** "DMD isolated the shedding frequency directly from the probe signals."
**Related:** POD, spectral analysis, Koopman operator, modal decomposition

### Galerkin projection (POD-Galerkin ROM)
**Meaning:** Building a ROM by projecting governing equations onto POD basis modes.
**Usage:** "Galerkin projection of the Navier-Stokes equations gave a 40-state ROM."
**Related:** reduced-order model, POD, weak form, intrusive model reduction

### intrusive vs non-intrusive ROM
**Meaning:** ROMs derived from governing equations inside the solver versus fitted purely to input/output data.
**Usage:** "A non-intrusive ROM fits the vendor code we cannot modify."
**Related:** reduced-order model, surrogate model, grey-box modelling

### snapshot (ROM training snapshot)
**Meaning:** A stored full-order solution state used to build POD bases or train surrogates.
**Usage:** "Collect snapshots across the parameter range before truncating to 30 modes."
**Related:** POD, DMD, training data, design of experiments

### digital twin
**Meaning:** A simulation continuously synchronised with a physical asset using sensor data and updated models.
**Usage:** "The digital twin flags bearing wear weeks before the vibration alarm."
**Related:** surrogate model, data assimilation, predictive maintenance, model updating

### verification (code and solution verification)
**Meaning:** Confirming the code correctly solves the mathematical model and quantifying numerical error.
**Usage:** "Verification came first: observed second order on the manufactured solution."
**Related:** validation, manufactured solution, mesh convergence study, error analysis

### validation
**Meaning:** Assessing whether the mathematical model represents the real physics by comparison with experiments.
**Usage:** "Validation against the wind-tunnel lift curve within 2% earned the model's release."
**Related:** verification, calibration, experimental data, uncertainty quantification

### verification and validation (V&V)
**Meaning:** The combined discipline of establishing numerical correctness and physical fidelity of simulations.
**Usage:** "V&V documentation per ASME standards is now a deliverable on every run."
**Related:** verification, validation, benchmarking, credibility assessment

### calibration (model calibration)
**Meaning:** Adjusting uncertain model parameters so simulations match experimental observations.
**Usage:** "Calibrate the turbulence constants on the flat-plate case, then freeze them."
**Related:** validation, parameter estimation, inverse problems, uncertainty quantification

### benchmark problem (validation benchmark)
**Meaning:** A canonical problem with trusted reference solutions used to verify and validate codes.
**Usage:** "Validate against the lid-driven cavity benchmark before the production geometry."
**Related:** verification, validation, reference solution, test case

### reference solution
**Meaning:** A highly resolved or analytical result treated as truth for judging simulation accuracy.
**Usage:** "Compare the coarse production mesh against the reference solution, not the experiment."
**Related:** benchmark problem, mesh convergence study, Richardson extrapolation

### uncertainty quantification (UQ)
**Meaning:** Characterising and propagating uncertainties in inputs, parameters, and models to outputs.
**Usage:** "UQ showed the safety margin survives worst-case material scatter."
**Related:** sensitivity analysis, forward propagation, Bayesian inference, Monte Carlo simulation

### forward uncertainty propagation
**Meaning:** Computing output distributions given input uncertainty distributions.
**Usage:** "Forward propagation through the surrogate gave the output bands in seconds."
**Related:** UQ, stochastic collocation, Monte Carlo simulation, polynomial chaos

### inverse UQ (Bayesian calibration)
**Meaning:** Inferring input or parameter distributions from observed outputs using Bayes' theorem.
**Usage:** "Inverse UQ turned three pressure taps into a posterior for roughness."
**Related:** calibration, MCMC, Bayesian inference, parameter estimation

### sensitivity analysis (SA)
**Meaning:** Quantifying how variation in each input contributes to output variation.
**Usage:** "Sensitivity analysis ranked inlet temperature above every geometric parameter."
**Related:** UQ, Sobol indices, design of experiments, parameter screening

### Sobol indices
**Meaning:** Variance-based sensitivity indices apportioning output variance to inputs and their interactions.
**Usage:** "Sobol indices showed 80% of variance comes from just two parameters."
**Related:** sensitivity analysis, variance decomposition, UQ, screening

### polynomial chaos expansion (PCE)
**Meaning:** Representing uncertain responses as expansions in orthogonal polynomials of random inputs.
**Usage:** "A sparse polynomial chaos expansion replaced 500 Monte Carlo runs."
**Related:** UQ, stochastic collocation, surrogate model, spectral methods

### stochastic collocation
**Meaning:** Evaluating a model at selected collocation points in parameter space and interpolating probabilistically.
**Usage:** "Stochastic collocation on a Smolyak grid converged faster than plain Monte Carlo."
**Related:** polynomial chaos expansion, UQ, quadrature, sparse grids

### sparse grid (Smolyak grid)
**Meaning:** A reduced tensor-product quadrature construction balancing accuracy against dimensionality cost.
**Usage:** "A level-3 Smolyak sparse grid made the 8-D UQ problem tractable."
**Related:** stochastic collocation, quadrature, curse of dimensionality

### design of experiments (DOE)
**Meaning:** Systematically choosing simulation inputs to learn responses efficiently and orthogonally.
**Usage:** "A Latin hypercube design of experiments covered the space with 64 runs."
**Related:** Latin hypercube sampling, parameter sweep, surrogate model, response surface

### Latin hypercube sampling (LHS)
**Meaning:** Stratified sampling ensuring marginal coverage of each input's range with few samples.
**Usage:** "Latin hypercube sampling stratified all six parameters in only 40 runs."
**Related:** design of experiments, Monte Carlo simulation, sampling, parameter sweep

### parameter sweep (design sweep, parametric study)
**Meaning:** Running a simulation across a range of parameter values to map response trends.
**Usage:** "A parameter sweep over Reynolds number located the drag crisis."
**Related:** design of experiments, ensemble runs, sensitivity analysis

### ensemble run (ensemble simulation)
**Meaning:** A set of related simulations varying inputs, initial conditions, or model variants for statistics.
**Usage:** "A 200-member ensemble run bracketed the storm track uncertainty."
**Related:** Monte Carlo simulation, parameter sweep, UQ, forecasting ensembles

### uncertainty ensemble / perturbed-parameter ensemble
**Meaning:** Ensembles generated by perturbing parameters or physics schemes to span modelling uncertainty.
**Usage:** "The perturbed-parameter ensemble revealed which scheme choice mattered most."
**Related:** ensemble run, UQ, sensitivity analysis, multi-model ensemble

### multi-model ensemble
**Meaning:** An ensemble combining results from different codes or model formulations.
**Usage:** "A multi-model ensemble averaged out each code's structural bias."
**Related:** ensemble run, model structural error, intercomparison

### spin-up (model spin-up)
**Meaning:** Running a simulation initially until artificial initial transients decay and realistic states develop.
**Usage:** "Discard the first year as spin-up before analysing the ocean state."
**Related:** initial conditions, equilibration, transient exclusion, warm start

### equilibration (MD equilibration, thermalisation)
**Meaning:** Running a molecular or particle system until statistical quantities reach steady values.
**Usage:** "Equilibrate at constant pressure before collecting production statistics."
**Related:** spin-up, thermostat, barostat, warm-up

### thermostat / barostat (MD ensemble control)
**Meaning:** Algorithms holding simulated temperature or pressure at target values during molecular dynamics.
**Usage:** "A Nosé-Hoover thermostat held 300 K without crushing the fluctuations."
**Related:** molecular dynamics, equilibration, canonical ensemble, Langevin dynamics

### equilibration vs production run
**Meaning:** The discarded settling phase versus the sampling phase whose data are analysed.
**Usage:** "Only the production run, after equilibration, goes into the averages."
**Related:** equilibration, spin-up, sampling, convergence diagnostics

### restart / checkpointing (simulation restart)
**Meaning:** Saving full solver state so a run can resume exactly after interruption or extension.
**Usage:** "Checkpointing every 100 steps meant the outage cost us one restart, not the run."
**Related:** HDF5, state dump, reproducibility, fault tolerance

### warm start (hot start)
**Meaning:** Initialising a solve from a previous nearby solution rather than from scratch.
**Usage:** "Warm-start each load step from the previous converged state."
**Related:** Newton method, initial guess, continuation, timestepping

### continuation (homotopy continuation)
**Meaning:** Tracing solutions as a parameter varies gradually, using each solution to seed the next.
**Usage:** "Continuation in load amplitude tracked the bifurcating branch safely."
**Related:** warm start, bifurcation analysis, parameter sweep, Newton method

### bifurcation analysis
**Meaning:** Finding parameter values where solution structure changes qualitatively, such as steady to oscillatory.
**Usage:** "Bifurcation analysis located the Hopf point behind the oscillation onset."
**Related:** stability, continuation, critical parameter, dynamical systems

### mesh generation (meshing)
**Meaning:** Partitioning geometry into elements or cells suitable for discretisation.
**Usage:** "Meshing the curved duct with boundary layers took longer than solving it."
**Related:** mesh, structured/unstructured mesh, boundary layer mesh, adaptivity

### structured vs unstructured mesh
**Meaning:** Regular indexed grids versus arbitrary connectivity meshes conforming to complex geometry.
**Usage:** "Unstructured mesh handles the manifold; structured mesh is faster on the blade."
**Related:** mesh generation, finite volume method, finite element method, hanging nodes

### boundary layer mesh (prism/wedge layer)
**Meaning:** Near-wall cells stretched along the wall normal to resolve boundary-layer gradients efficiently.
**Usage:** "Twenty prism layers in the boundary layer mesh resolved the separation bubble."
**Related:** mesh generation, y+, wall functions, CFD

### y+ (wall distance, y-plus)
**Meaning:** Dimensionless wall distance of the first cell centre governing turbulence-model validity.
**Usage:** "Keep y+ near one for low-Reynolds modelling, or above thirty with wall functions."
**Related:** boundary layer mesh, wall functions, turbulence modelling, CFD

### turbulence modelling (closure model)
**Meaning:** Approximating unresolved turbulent effects in averaged equations, e.g. by eddy-viscosity models.
**Usage:** "Turbulence modelling choice moved the separation point more than mesh refinement did."
**Related:** RANS, LES, DNS, eddy viscosity

### Reynolds-averaged Navier-Stokes (RANS)
**Meaning:** Time-averaged flow equations with modelled Reynolds stresses, the engineering CFD workhorse.
**Usage:** "RANS with k-omega SST is our default for attached external flows."
**Related:** turbulence modelling, LES, DNS, eddy viscosity

### large-eddy simulation (LES)
**Meaning:** Resolving large turbulent scales directly while modelling subgrid scales.
**Usage:** "LES captured the wake shedding that RANS averaged away."
**Related:** turbulence modelling, DNS, subgrid-scale model, CFD

### direct numerical simulation (DNS)
**Meaning:** Resolving all turbulent scales without a turbulence model, feasible only at modest Reynolds numbers.
**Usage:** "DNS of the channel at Re 1000 anchors the turbulence-model constants."
**Related:** LES, RANS, Kolmogorov scale, spectral methods

### subgrid-scale model (SGS model)
**Meaning:** Closures representing the effect of unresolved small scales in LES.
**Usage:** "A dynamic Smagorinsky subgrid-scale model adapted to local resolution."
**Related:** LES, turbulence modelling, filtering, dissipation

### wall function
**Meaning:** Algebraic near-wall laws bridging the first off-wall cell to the wall in RANS.
**Usage:** "Wall functions let the coarse mesh skip the viscous sublayer entirely."
**Related:** y+, boundary layer mesh, turbulence modelling, log law

### detached-eddy simulation (DES)
**Meaning:** A hybrid switching between RANS near walls and LES away from them.
**Usage:** "Detached-eddy simulation handled both the boundary layer and the separated wake."
**Related:** LES, RANS, turbulence modelling, hybrid methods

### Reynolds number (Re)
**Meaning:** Ratio of inertial to viscous forces characterising flow regime and scale separation.
**Usage:** "At Re ten million the boundary layer is turbulent over most of the wing."
**Related:** dimensionless groups, turbulence modelling, scaling analysis, Peclet number

### Knudsen number (Kn)
**Meaning:** Ratio of molecular mean free path to characteristic length, indicating rarefied-flow regimes.
**Usage:** "Above Kn 0.1 continuum CFD breaks down and DSMC takes over."
**Related:** dimensionless groups, rarefied flow, DSMC, continuum assumption

### direct simulation Monte Carlo (DSMC)
**Meaning:** Particle simulation of rarefied gases tracking molecular collisions stochastically.
**Usage:** "DSMC modelled the satellite's rarefied aerodynamics where Navier-Stokes fails."
**Related:** Monte Carlo simulation, Knudsen number, particle methods, kinetic theory

### Boltzmann equation (kinetic equation)
**Meaning:** The kinetic-theory PDE for the particle distribution function underlying rarefied-flow models.
**Usage:** "Solve the Boltzmann equation by DSMC particles rather than by grid."
**Related:** DSMC, kinetic theory, distribution function, rarefied flow

### lattice Boltzmann method (LBM)
**Meaning:** A mesoscopic method evolving particle distribution functions on a lattice to recover fluid dynamics.
**Usage:** "Lattice Boltzmann handles the porous geometry without body-fitted meshes."
**Related:** Boltzmann equation, kinetic theory, streaming-collision, CFD

### smoothed-particle hydrodynamics (SPH)
**Meaning:** A mesh-free Lagrangian method representing fluid by interacting particles with kernel interpolation.
**Usage:** "SPH tracked the free-surface sloshing without a moving mesh."
**Related:** particle methods, mesh-free methods, kernel interpolation, DEM

### mesh-free / meshless method
**Meaning:** Discretisations based on scattered points rather than a predefined mesh connectivity.
**Usage:** "A mesh-free method followed the crack without remeshing around it."
**Related:** SPH, particle methods, FEM, XFEM

### extended finite element method (XFEM)
**Meaning:** FEM enriching elements with discontinuous or singular functions to represent cracks without remeshing.
**Usage:** "XFEM propagated the crack through fixed elements along the stress path."
**Related:** mesh-free methods, FEM, fracture mechanics, enrichment functions

### phase-field method (phase-field fracture)
**Meaning:** Modelling cracks and interfaces with a diffuse order-parameter field instead of sharp boundaries.
**Usage:** "Phase-field fracture predicted branching at the hole without tracking the crack tip."
**Related:** XFEM, fracture mechanics, diffuse interface, multi-phase flow

### volume-of-fluid (VOF) method
**Meaning:** A multiphase CFD method tracking interface position by cell fluid volume fractions.
**Usage:** "Volume-of-fluid captured the droplet breakup in the injector."
**Related:** multiphase flow, level-set method, interface tracking, CFD

### level-set method
**Meaning:** Representing moving interfaces as zero contours of a signed-distance function evolved by PDE.
**Usage:** "The level-set method kept the interface thickness constant as it advected."
**Related:** VOF, interface capturing, reinitialisation, multiphase flow

### moving mesh / ALE method (arbitrary Lagrangian-Eulerian)
**Meaning:** Schemes where the mesh moves partially with the flow, blending Lagrangian and Eulerian descriptions.
**Usage:** "ALE remeshing let the piston mesh follow strokes without negative volumes."
**Related:** mesh motion, fluid-structure interaction, Lagrangian methods, remeshing

### remeshing (adaptive remeshing)
**Meaning:** Discarding and regenerating the mesh during a run when deformation degrades quality.
**Usage:** "Remeshing every 5% strain kept element quality acceptable in the forming run."
**Related:** ALE, mesh quality, solution transfer, distortion

### contact mechanics (contact modelling)
**Meaning:** Simulating interaction at touching surfaces, including friction, pressure, and gap closure.
**Usage:** "Contact modelling with penalty stiffness regularised the chattering interface."
**Related:** CSM, friction models, penalty method, mortar methods

### mortar method
**Meaning:** A nonconforming-interface FEM technique enforcing continuity weakly across mismatched meshes.
**Usage:** "Mortar coupling tied the fine pin mesh to the coarse housing mesh."
**Related:** contact mechanics, nonconforming mesh, hanging nodes, interface coupling

### eigenvalue / modal analysis (frequency response)
**Meaning:** Computing natural frequencies and mode shapes of structures or systems.
**Usage:** "Modal analysis placed the first bending mode clear of the excitation line."
**Related:** eigenvalue solvers, vibration, resonance, undamped natural frequency

### damping model (Rayleigh damping)
**Meaning:** Representations of energy dissipation in structural dynamics, commonly mass- plus stiffness-proportional.
**Usage:** "Rayleigh damping matched the measured decay at both resonant peaks."
**Related:** modal analysis, vibration, hysteresis damping, transient dynamics

### transient dynamics (dynamic explicit/ implicit analysis)
**Meaning:** Time-domain structural simulation of impact, crash, and wave propagation events.
**Usage:** "Transient dynamics with explicit integration captured the 2 ms impact pulse."
**Related:** CSM, explicit scheme, CFL condition, contact mechanics

### crash simulation (explicit dynamics)
**Meaning:** Large-deformation explicit FEM of impacts and collisions with mass scaling and erosion options.
**Usage:** "Crash simulation still needs mass-scaling checks against the energy balance."
**Related:** explicit dynamics, element erosion, hourglassing, contact mechanics

### mass scaling (explicit dynamics)
**Meaning:** Artificially increasing element mass to enlarge the stable time step in explicit codes.
**Usage:** "Mass scaling bought a bigger step; verify added mass stays under 5%."
**Related:** explicit scheme, CFL condition, crash simulation, kinetic energy

### element erosion (element deletion)
**Meaning:** Removing severely distorted or failed elements during explicit simulations.
**Usage:** "Element erosion prevented crashing the weld model, at some energy cost."
**Related:** crash simulation, failure criteria, hourglassing, explicit dynamics

### failure criteria (material failure model)
**Meaning:** Rules predicting fracture, yielding, or damage onset from stress/strain states.
**Usage:** "The ductile failure criterion predicted initiation within one element row."
**Related:** constitutive model, damage mechanics, fracture mechanics, plasticity

### constitutive model (material model)
**Meaning:** Equations relating stress/strain history to material response, including plasticity and viscosity.
**Usage:** "A Johnson-Cook constitutive model fits the alloy data across rates."
**Related:** plasticity, viscoelasticity, hyperelasticity, parameter calibration

### plasticity model (elastoplastic model)
**Meaning:** Material models with irreversible deformation beyond yield, including hardening rules.
**Usage:** "Kinematic hardening in the plasticity model captured the Bauschinger effect."
**Related:** constitutive model, yield surface, hardening, elastoplasticity

### hyperelastic model
**Meaning:** Strain-energy-based models for large reversible deformations of rubber-like materials.
**Usage:** "A fitted hyperelastic model reproduced the seal's compression curve."
**Related:** constitutive model, Ogden model, Mooney-Rivlin, large deformation

### viscoelastic model
**Meaning:** Materials combining elastic and viscous response with time-dependent relaxation.
**Usage:** "The viscoelastic model relaxed the bolt preload over the first week."
**Related:** constitutive model, relaxation modulus, creep, Prony series

### creep modelling
**Meaning:** Predicting slow time-dependent permanent deformation under sustained stress at temperature.
**Usage:** "Creep modelling set the inspection interval for the hot-section blades."
**Related:** viscoelastic model, Norton law, high-temperature materials, damage

### fracture mechanics simulation
**Meaning:** Modelling crack initiation and growth with energy-release and stress-intensity criteria.
**Usage:** "Fracture simulation grew the corner crack per cycle as the test rig did."
**Related:** XFEM, phase-field method, Paris law, stress intensity factor

### fatigue simulation (fatigue life prediction)
**Meaning:** Estimating cycles to failure under cyclic loading using S-N, strain-life, or crack-growth methods.
**Usage:** "Fatigue simulation flagged the fillet as life-limiting at 40,000 cycles."
**Related:** S-N curve, rainflow counting, damage accumulation, Miner's rule

### rainflow counting
**Meaning:** Extracting hysteresis cycles from variable-amplitude load histories for fatigue damage.
**Usage:** "Rainflow counting turned the road-load telemetry into damaging cycles."
**Related:** fatigue simulation, load spectra, damage accumulation

### electromagnetic simulation (EM simulation)
**Meaning:** Computing electromagnetic fields via Maxwell-based solvers for antennas, devices, or interference.
**Usage:** "EM simulation found the slot resonance before the first prototype."
**Related:** FDTD, FEM electromagnetics, Maxwell's equations, antenna design

### finite-difference time-domain (FDTD)
**Meaning:** Explicit time-domain Maxwell solver on a Yee grid, standard for broadband EM problems.
**Usage:** "FDTD resolved the 40 GHz harmonic without a frequency sweep."
**Related:** EM simulation, Yee grid, CFL condition, PML absorbing boundaries

### perfectly matched layer (PML)
**Meaning:** Absorbing boundary layers damping outgoing waves to emulate open space.
**Usage:** "Add PML on all faces so reflections don't pollute the antenna pattern."
**Related:** FDTD, absorbing boundary condition, non-reflecting boundaries, wave propagation

### ray tracing (optical simulation)
**Meaning:** Computing light paths by tracing rays through refractive/reflective geometry, for optics and acoustics.
**Usage:** "Ray tracing sized the reflector before any wave solver was affordable."
**Related:** geometrical optics, Monte Carlo transport, neutron transport, rendering

### Monte Carlo transport (particle transport)
**Meaning:** Random-walk simulation of particle/photon transport through media with interaction probabilities.
**Usage:** "Monte Carlo transport computed the detector dose tallies."
**Related:** ray tracing, neutronics, variance reduction, tally

### neutronics (reactor physics simulation)
**Meaning:** Modelling neutron behaviour in fission systems, from criticality to burnup.
**Usage:** "Neutronics coupled to thermal-hydraulics set the control-rod worth."
**Related:** Monte Carlo transport, diffusion theory, burnup, criticality

### burnup calculation
**Meaning:** Simulating fuel composition and reactivity evolution over irradiation history.
**Usage:** "Burnup calculation extended the enrichment case to end-of-life."
**Related:** neutronics, depletion, fission products, reactivity

### CFD-DEM coupling
**Meaning:** Two-way coupling between fluid CFD and discrete-element particle simulation.
**Usage:** "CFD-DEM coupling showed the riser pressure drop the one-way model missed."
**Related:** DEM, multiphysics coupling, fluidisation, particle methods

### fluidisation simulation
**Meaning:** Modelling gas-particle beds where particles behave fluid-like under gas flow.
**Usage:** "Fluidisation simulation revealed the slugging regime in the riser."
**Related:** CFD-DEM coupling, DEM, bubbling bed, two-fluid model

### two-fluid model (Euler-Euler)
**Meaning:** Multiphase models treating each phase as an interpenetrating continuum with exchange terms.
**Usage:** "A two-fluid model predicted the bubble column circulation regimes."
**Related:** multiphase flow, Eulerian multiphase, drag models, CFD-DEM

### Eulerian-Lagrangian (discrete phase model, DPM)
**Meaning:** Coupling a continuum fluid phase to tracked discrete particles/droplets.
**Usage:** "Eulerian-Lagrangian tracking followed droplet evaporation in the spray."
**Related:** particle tracking, DPM, drag/lift models, spray modelling

### spray / droplet modelling
**Meaning:** Simulating atomisation, droplet transport, breakup, and evaporation in sprays.
**Usage:** "Spray modelling matched the measured penetration and cone angle."
**Related:** Eulerian-Lagrangian, breakup models, evaporation, combustion

### combustion modelling
**Meaning:** Simulating reacting flows with chemical kinetics, turbulence interaction, and heat release.
**Usage:** "Combustion modelling located the blow-off limit before the rig test."
**Related:** chemical kinetics, flamelet models, eddy dissipation, reacting flow

### chemical kinetics (reaction mechanism)
**Meaning:** Sets of elementary reactions with rates governing species production/destruction in reacting flow.
**Usage:** "A reduced chemical kinetics mechanism kept stiff integration affordable."
**Related:** combustion modelling, stiffness, Arrhenius rates, mechanism reduction

### flamelet model
**Meaning:** Combustion closures tabulating flame structure against mixture fraction and strain.
**Usage:** "The flamelet table replaced finite-rate chemistry in the LES."
**Related:** combustion modelling, tabulated chemistry, LES, PDF methods

### plasma simulation
**Meaning:** Modelling ionised gases from fluid approximations to particle-in-cell kinetic methods.
**Usage:** "Particle-in-cell plasma simulation captured the sheath formation."
**Related:** particle-in-cell, kinetic theory, Maxwell's equations, fusion

### particle-in-cell (PIC) method
**Meaning:** Kinetic plasma simulation pushing macro-particles through self-consistent electromagnetic fields.
**Usage:** "PIC resolved the two-stream instability the fluid model damped away."
**Related:** plasma simulation, kinetic theory, Monte Carlo methods, fusion

### magnetohydrodynamics (MHD) simulation
**Meaning:** Simulating conducting fluids coupled to magnetic fields via the MHD equations.
**Usage:** "MHD simulation predicted the stirring pattern in the liquid-metal blanket."
**Related:** plasma simulation, Navier-Stokes, Maxwell's equations, induction

### fusion simulation (tokamak modelling)
**Meaning:** Integrated simulation of plasma confinement, instabilities, and edge transport in fusion devices.
**Usage:** "Fusion simulation projected the burning-plasma gain before first plasma."
**Related:** plasma simulation, MHD, transport modelling, gyrokinetics

### gyrokinetic simulation
**Meaning:** Kinetic plasma simulations exploiting scale separation via gyro-averaged motion.
**Usage:** "Gyrokinetic simulation quantified the ion-temperature-gradient turbulence."
**Related:** fusion simulation, plasma simulation, turbulence, kinetic theory

### climate modelling (Earth-system modelling)
**Meaning:** Coupled atmosphere-ocean-land-ice simulations for weather and climate projection.
**Usage:** "Climate modelling at kilometre scale now resolves individual storms."
**Related:** general circulation model, ocean modelling, data assimilation, ensembles

### general circulation model (GCM)
**Meaning:** Global atmosphere/ocean models on coarse grids parameterising sub-grid processes.
**Usage:** "The GCM's convection scheme dominates its precipitation bias."
**Related:** climate modelling, parameterisation, resolution, ensembles

### parameterisation (sub-grid parameterisation)
**Meaning:** Representing unresolved processes by empirical/structural closures in coarse models.
**Usage:** "Cloud parameterisation, not resolution, drives the climate model's bias."
**Related:** GCM, turbulence modelling, closure models, structural error

### data assimilation (4D-Var, EnKF)
**Meaning:** Optimally blending model forecasts with observations to estimate the evolving state.
**Usage:** "Data assimilation corrected the ocean state with satellite altimetry."
**Related:** Kalman filter, 4D-Var, ensemble Kalman filter, digital twin

### numerical weather prediction (NWP)
**Meaning:** Short-range atmosphere forecasting by initialised numerical models with assimilation cycles.
**Usage:** "NWP at 1 km now beats the old synoptic guidance for convective initiation."
**Related:** data assimilation, climate modelling, forecast ensembles, mesoscale models

### ocean modelling (OGCM)
**Meaning:** Simulating three-dimensional ocean circulation, mixing, and biogeochemistry.
**Usage:** "Ocean modelling showed the eddy transport the coarse grid smeared out."
**Related:** climate modelling, advection schemes, mixing parameterisation

### seismic simulation (wave-equation migration)
**Meaning:** Wave-propagation simulation for earthquake and subsurface imaging, e.g. full-waveform inversion.
**Usage:** "Seismic simulation inverted the velocity model from the recorded gather."
**Related:** wave equation, FDTD, full-waveform inversion, acoustic/elastic waves

### full-waveform inversion (FWI)
**Meaning:** Optimising subsurface velocity models by matching simulated to recorded seismic waveforms.
**Usage:** "FWI sharpened the salt-flank image enough to site the well."
**Related:** seismic simulation, inverse problems, adjoint methods, optimisation

### adjoint method (adjoint sensitivity)
**Meaning:** Computing gradients of output functionals with one adjoint solve regardless of parameter count.
**Usage:** "The adjoint gradient drove 200 design variables at the cost of one extra solve."
**Related:** optimisation, shape optimisation, sensitivity analysis, inverse problems

### topology optimisation (topology optimization)
**Meaning:** Computationally distributing material to optimise stiffness or performance within a design domain.
**Usage:** "Topology optimisation cut the bracket mass 40% at equal stiffness."
**Related:** shape optimisation, FEM, additive manufacturing, SIMP method

### SIMP method (solid isotropic material with penalisation)
**Meaning:** A density-based topology-optimisation scheme penalising intermediate densities.
**Usage:** "SIMP penalisation pushed the design to clean 0/1 densities."
**Related:** topology optimisation, density filtering, FEM

### shape optimisation (shape optimization)
**Meaning:** Optimising boundary shape (nodes, splines, levels) at fixed topology.
**Usage:** "Shape optimisation smoothed the duct inlet and recovered two points of efficiency."
**Related:** topology optimisation, adjoint method, CAD parametrisation

### design space exploration (trade study)
**Meaning:** Systematic evaluation of many candidate designs to map performance trade-offs.
**Usage:** "Design space exploration shortlisted three architectures for detailed analysis."
**Related:** parameter sweep, surrogate model, multi-objective optimisation, DOE

### multi-objective optimisation (Pareto optimisation)
**Meaning:** Optimising conflicting objectives simultaneously, yielding Pareto-optimal trade-off fronts.
**Usage:** "Multi-objective optimisation traced the mass-versus-stiffness Pareto front."
**Related:** Pareto front, design space exploration, surrogate-assisted optimisation

### Pareto front (Pareto frontier)
**Meaning:** The set of non-dominated solutions where no objective improves without worsening another.
**Usage:** "Pick a knee point on the Pareto front rather than an extreme."
**Related:** multi-objective optimisation, trade-off, non-dominated sorting

### uncertainty-aware design (robust design)
**Meaning:** Designing so performance requirements hold despite manufacturing and operating variation.
**Usage:** "Robust design widened the tolerance band on the critical dimension."
**Related:** UQ, reliability-based design optimisation, sensitivity analysis

### reliability-based design optimisation (RBDO)
**Meaning:** Optimisation imposing probabilistic failure constraints derived from uncertainty propagation.
**Usage:** "RBDO guaranteed the failure probability stayed under 10^-4."
**Related:** robust design, UQ, surrogate model, FORM/SORM

### FORM / SORM (reliability methods)
**Meaning:** First/second-order reliability methods approximating failure probabilities from limit states.
**Usage:** "FORM gave a reliability index that matched the Monte Carlo estimate."
**Related:** RBDO, UQ, importance sampling, limit-state function

### importance sampling (variance reduction)
**Meaning:** Biasing simulation sampling toward rare-event regions to estimate small probabilities efficiently.
**Usage:** "Importance sampling measured the 10^-7 failure rate with feasible runs."
**Related:** Monte Carlo simulation, rare-event estimation, UQ, FORM/SORM

### rare-event simulation (subset simulation)
**Meaning:** Techniques estimating very small failure probabilities via intermediate conditional levels.
**Usage:** "Subset simulation reached the 10^-9 failure probability level by level."
**Related:** importance sampling, Monte Carlo simulation, reliability

### model structural error (model-form error)
**Meaning:** Discrepancy from missing or wrong physics in the model, distinct from parameter error.
**Usage:** "Model structural error, not mesh error, explains the validation gap."
**Related:** validation, discrepancy modelling, parameterisation, UQ

### discrepancy modelling (model inadequacy)
**Meaning:** Statistically representing systematic model-form error, often as a Gaussian-process correction.
**Usage:** "A discrepancy term absorbed the bias so calibration stayed honest."
**Related:** model structural error, Gaussian process, Bayesian calibration

### input uncertainty vs model uncertainty
**Meaning:** Uncertainty in parameter values versus uncertainty in the equations/closures themselves.
**Usage:** "Input uncertainty shrank with testing; model uncertainty still dominates."
**Related:** UQ, structural error, aleatory/epistemic uncertainty

### aleatory vs epistemic uncertainty
**Meaning:** Irreducible variability versus reducible ignorance about parameters or model form.
**Usage:** "Aleatory turbulence variability stays; epistemic coefficient uncertainty shrinks with data."
**Related:** UQ, sensitivity analysis, Bayesian inference

### hindcast / backcast (reanalysis)
**Meaning:** Running models over past periods with observations ('reanalysis') to validate and reconstruct states.
**Usage:** "The reanalysis hindcast reproduced the storm surge within the gauge error."
**Related:** validation, data assimilation, benchmark problem, reforecast

### forecast / reforecast
**Meaning:** Predictive runs versus rerunning past forecasts with the current model for honest skill assessment.
**Usage:** "Reforecasts showed the upgrade improved skill at day 10, not day 2."
**Related:** hindcast, ensemble forecasting, NWP, verification metrics

### skill score (forecast verification metric)
**Meaning:** A metric comparing forecast accuracy against a baseline such as climatology or persistence.
**Usage:** "Skill score above zero at day 7 means the forecast beats climatology."
**Related:** validation, hindcast, error metrics, Brier score

### digital thread (simulation data thread)
**Meaning:** Traceable linkage of geometry, mesh, physics setup, results, and decisions across engineering lifecycle.
**Usage:** "The digital thread tied every result back to the exact geometry revision."
**Related:** provenance, metadata standards, reproducibility, PLM

### simulation process automation (workflow automation)
**Meaning:** Scripted parametric pipelines running meshing, solving, and post-processing unattended.
**Usage:** "Simulation process automation runs 300 design variants overnight hands-free."
**Related:** workflow provenance, parameter sweep, HPC schedulers, scripting

### solver coupling interface (standard coupling API)
**Meaning:** Defined APIs/standards (FMU/FMI, CAPE-OPEN, mesh-exchange formats) connecting solvers.
**Usage:** "A standard solver coupling interface replaced the brittle file-scraping hacks."
**Related:** co-simulation, FMU, CAPE-OPEN, data exchange formats

### CAPE-OPEN
**Meaning:** Interface standards for process-simulation component interoperability in chemical engineering.
**Usage:** "CAPE-OPEN compliance let us swap unit-operation models freely."
**Related:** solver coupling interface, process simulation, plug-and-play models

### process simulation (chemical process modelling)
**Meaning:** Steady-state and dynamic modelling of chemical plants at flowsheet level.
**Usage:** "Process simulation sized the distillation column before detailed CFD."
**Related:** CAPE-OPEN, flowsheeting, dynamic simulation, optimisation

### flowsheeting (process flowsheet model)
**Meaning:** Assembling unit operations into a plant flowsheet solved for mass/energy balances.
**Usage:** "Flowsheeting with recycle convergence found the feasible operating window."
**Related:** process simulation, recycle/tear streams, convergence, optimisation

### dynamic process simulation
**Meaning:** Time-domain plant simulation of start-up, shutdown, and disturbance response.
**Usage:** "Dynamic process simulation proved the control scheme survives a feed trip."
**Related:** process simulation, control, transient analysis, operator training simulators

### operator training simulator (OTS)
**Meaning:** Dynamic plant simulators used to train operators on normal and abnormal scenarios.
**Usage:** "The operator training simulator rehearsed the compressor surge response."
**Related:** dynamic process simulation, digital twin, scenario modelling

### hardware-in-the-loop (HIL)
**Meaning:** Testing controllers against real-time simulated plants connected to physical hardware.
**Usage:** "Hardware-in-the-loop caught the actuator lag the offline sim idealised away."
**Related:** co-simulation, real-time simulation, controller testing, digital twin

### software-in-the-loop (SIL)
**Meaning:** Testing control software against simulated plants without physical hardware.
**Usage:** "Software-in-the-loop ran the regression suite against the plant model nightly."
**Related:** hardware-in-the-loop, co-simulation, model-based testing

### real-time simulation (hard real-time solver)
**Meaning:** Simulators fast and deterministic enough to step synchronously with physical hardware.
**Usage:** "Real-time simulation at 1 kHz fixed-step is a different discipline from offline CFD."
**Related:** HIL, fixed-step integration, deterministic scheduling, SIL
