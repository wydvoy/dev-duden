# Numerical Methods

### discretisation (discretization)
**Meaning:** Replacing continuous equations with discrete algebraic approximations on a mesh or grid.
**Usage:** "Discretisation on a staggered grid avoids the pressure checkerboard mode."
**Related:** mesh, finite difference, finite element, grid generation
**Plain:** Replacing smooth, continuous equations with simpler arithmetic on a fixed set of points or cells, so a computer can solve them approximately.
**Simple:** Drawing a smooth circle on graph paper by coloring in squares, so a computer can store it.

### mesh / grid
**Meaning:** The discrete set of nodes, cells, or elements approximating the computational domain.
**Usage:** "Refine the mesh near the shock until the solution stops changing."
**Related:** discretisation, element, cell, mesh refinement
**Plain:** The set of points, cells or small shapes that cover the area being simulated. Calculations happen on these pieces instead of everywhere at once.
**Simple:** A city map divided into numbered squares, where each square gets one temperature reading.

### finite difference method (FDM)
**Meaning:** Approximating derivatives by differences of point values on a structured grid.
**Usage:** "A second-order finite difference scheme is enough for this smooth flow."
**Related:** discretisation, stencil, structured grid, truncation error
**Plain:** Approximating how fast something changes by comparing values at neighboring points on a regular grid.
**Simple:** Guess a car's speed by checking where it was one second ago and where it is now.

### finite element method (FEM)
**Meaning:** Approximating fields by piecewise polynomials over elements with weak-form equations.
**Usage:** "Use the finite element method for the awkward bolted geometry."
**Related:** discretisation, mesh, weak form, element stiffness matrix
**Plain:** Splitting a shape into many small pieces and describing the answer on each piece with a simple curve. The pieces are joined using an averaged form of the equations, which handles odd shapes well.
**Simple:** Covering a curvy guitar body with small triangles, then working out how each triangle bends when the strings pull.

### finite volume method (FVM)
**Meaning:** Integrating conservation laws over control volumes so fluxes balance cell by cell.
**Usage:** "Finite volume conserves mass exactly, which matters for the long run."
**Related:** discretisation, flux, control volume, conservation
**Plain:** Splitting space into small cells and tracking what flows across each cell's walls. Whatever leaves one cell enters its neighbor, so quantities balance cell by cell.
**Simple:** Rooms in a house share doors; every person leaving the kitchen shows up in the hallway, so nobody vanishes.

### finite difference vs finite volume
**Meaning:** Pointwise derivative approximation versus cell-integrated flux balance; they differ in conservation and geometry handling.
**Usage:** "Choose finite volume over finite difference because shocks must conserve mass."
**Related:** FDM, FVM, flux limiter, conservation
**Plain:** Finite difference estimates changes at single points; finite volume balances what flows in and out of each cell. They differ in whether totals are kept exactly and how well odd shapes fit.
**Simple:** Checking water depth at spots along a river, versus counting buckets entering and leaving each section of a pond.

### spectral method
**Meaning:** Approximating a solution with global basis functions such as Fourier or Chebyshev polynomials.
**Usage:** "A spectral method reaches machine precision with far fewer points for this periodic domain."
**Related:** discretisation, Fourier transform, Chebyshev polynomials, spectral accuracy
**Plain:** Building a solution from smooth waves or curves that span the whole area, rather than small local pieces. For smooth problems this can be very accurate with few points.
**Simple:** Recreating a song by adding up pure tones of different pitches instead of copying it note by note.

### method of lines
**Meaning:** Discretising only space, leaving a system of ordinary differential equations solved by time integrators.
**Usage:** "With the method of lines we can reuse a mature ODE solver for time stepping."
**Related:** ODE solver, Runge-Kutta, discretisation, stiffness
**Plain:** Breaking only space into points, which leaves equations that just track change over time. An existing time-stepping solver then handles those.
**Simple:** Lining up thermometers along a metal rod, then watching each one's reading change over time.

### stencil (finite difference stencil)
**Meaning:** The set of neighbouring grid points and weights used to approximate a derivative or operator.
**Usage:** "Widen the stencil to fourth order and the dispersion error drops sharply."
**Related:** FDM, halo exchange, truncation error, derivative approximation
**Plain:** The pattern of neighboring grid points, each with a weight, combined to estimate a rate of change at one point. Wider patterns can give more accurate estimates.
**Simple:** To blur one photo pixel, you average it with the pixels above, below, left and right.

### truncation error
**Meaning:** The error from replacing exact derivatives with discrete approximations, falling with mesh spacing.
**Usage:** "Truncation error scales as h squared, so halving h quarters it."
**Related:** error analysis, convergence order, discretisation, round-off error
**Plain:** The error from swapping exact rates of change for estimates built from nearby points. It shrinks as the points get closer together.
**Simple:** Measuring a curved road with straight sticks; shorter sticks hug the curve better, so the total gets closer.

### round-off error
**Meaning:** Error from finite-precision floating-point arithmetic, growing as operations accumulate.
**Usage:** "Round-off error set the floor once the mesh got finer than the truncation error."
**Related:** floating-point arithmetic, truncation error, mixed precision, conditioning
**Plain:** Error caused because computers store numbers with limited digits. Each calculation rounds a little, and these tiny errors can pile up over many operations.
**Simple:** A calculator shows one divided by three, times three, as 0.9999999 because it chopped off digits.

### discretisation error
**Meaning:** The total difference between the discrete solution and the exact solution of the continuous problem.
**Usage:** "Report the discretisation error from the Richardson extrapolation, not just the residual."
**Related:** truncation error, mesh convergence study, verification, error analysis
**Plain:** The total difference between the computer's grid-based answer and the true answer to the original smooth equations.
**Simple:** A pixelated circle on graph paper never perfectly matches the real circle, however carefully you color the squares.

### mesh convergence study (grid convergence study)
**Meaning:** Solving on successively finer meshes to estimate observed convergence order and extrapolated error.
**Usage:** "Run a mesh convergence study with three grids before quoting any lift coefficient."
**Related:** discretisation error, Richardson extrapolation, observed order, verification
**Plain:** Running the same simulation on finer and finer grids and comparing results, to see how fast the answer settles and estimate the remaining error.
**Simple:** Raising a photo's resolution again and again until the cat's whiskers stop changing shape.

### Richardson extrapolation
**Meaning:** Estimating the exact solution by combining results from two or more mesh spacings assuming known error order.
**Usage:** "Richardson extrapolation from the two finest meshes gave the continuum estimate."
**Related:** mesh convergence study, truncation error, observed order, grid convergence index
**Plain:** Combining answers from two or more grid sizes to estimate what an infinitely fine grid would give, assuming you know how the error shrinks.
**Simple:** Measuring a coastline with long rulers, then shorter ones, you use the trend to predict the length with tiny rulers.

### observed order of accuracy
**Meaning:** The convergence rate measured empirically from solutions on successive meshes.
**Usage:** "Observed order was 1.8, close enough to the design order of two."
**Related:** convergence order, mesh convergence study, truncation error
**Plain:** How fast the error actually shrinks when you make the grid finer, measured from real runs rather than predicted on paper.
**Simple:** The seed packet promises a growth rate; you measure your plants each week to see how fast they really grow.

### convergence order (formal order)
**Meaning:** The exponent p such that error decreases as h to the power p under refinement.
**Usage:** "The scheme is formally second order in space, fourth in time."
**Related:** observed order, truncation error, discretisation
**Plain:** A number p describing how fast error shrinks as grid spacing h gets smaller: error behaves like h to the power p, so higher p means faster improvement.
**Simple:** Halve the step size: one method's mistake halves, while a better method's mistake shrinks to a quarter.

### direct solver
**Meaning:** A linear solver computing the exact solution (up to round-off) via factorisation in finite steps.
**Usage:** "For the 2D problem a direct solver with sparse LU is still fastest."
**Related:** iterative solver, LU factorisation, sparse matrix, Cholesky factorisation
**Plain:** A solver that finds the answer to an equation system in a fixed number of steps by breaking the table into simpler parts. The result is exact apart from rounding.
**Simple:** Solving a sudoku by strict logic from start to finish, instead of guessing and fixing.

### iterative solver
**Meaning:** A solver approaching the solution through successive approximations until a tolerance is met.
**Usage:** "An iterative solver is the only option once the 3D system passes ten million unknowns."
**Related:** direct solver, Krylov subspace, preconditioner, convergence tolerance
**Plain:** A solver that starts with a guess and improves it step by step until it is close enough to the answer, as set by a tolerance.
**Simple:** A number-guessing game: too high, too low, closer each time, until you're near enough.

### Krylov subspace method
**Meaning:** Iterative methods such as CG or GMRES that build solutions from repeated matrix-vector products in a Krylov subspace.
**Usage:** "GMRES is our Krylov method of choice for the nonsymmetric convection system."
**Related:** GMRES, conjugate gradient, Arnoldi iteration, iterative solver
**Plain:** Iterative solvers that build the answer from repeated multiplications of the table of numbers by a list of values, gaining better search directions each round. Conjugate gradient and GMRES are examples.
**Simple:** Shouting in a canyon again and again, each echo telling you a bit more about the canyon's shape.

### conjugate gradient method (CG)
**Meaning:** A Krylov iterative solver for symmetric positive-definite systems minimising energy over the subspace.
**Usage:** "Preconditioned conjugate gradient converged in 80 iterations for the diffusion problem."
**Related:** Krylov subspace method, preconditioner, symmetric positive-definite, MINRES
**Plain:** An iterative solver for well-behaved, symmetric equation systems. Each step picks a new direction that doesn't undo earlier progress, lowering a kind of energy as far as possible.
**Simple:** Rolling a marble to the bottom of a bowl by choosing each push so it never undoes the earlier pushes.

### GMRES (generalised minimal residual)
**Meaning:** A Krylov solver for general nonsymmetric systems minimising the residual over a growing subspace.
**Usage:** "Restarted GMRES with a good preconditioner handles the coupled system."
**Related:** Krylov subspace method, Arnoldi iteration, BiCGSTAB, restart
**Plain:** An iterative solver for general equation systems. Each step expands the set of directions it searches and picks the answer with the smallest leftover mismatch.
**Simple:** Each round you may adjust one more ingredient, and you pick the mix that tastes closest to the target.

### BiCGSTAB (biconjugate gradient stabilised)
**Meaning:** A short-recurrence Krylov solver for nonsymmetric systems avoiding GMRES storage growth.
**Usage:** "BiCGSTAB uses constant memory, unlike unrestarted GMRES."
**Related:** Krylov subspace method, GMRES, nonsymmetric solver
**Plain:** An iterative solver for general equation systems that only keeps a few recent values. Unlike GMRES, its memory use doesn't grow as it runs.
**Simple:** Finding your way by remembering only your last couple of steps, instead of keeping a diary of every turn.

### preconditioner
**Meaning:** An approximate inverse or factorisation that transforms a system to accelerate an iterative solver.
**Usage:** "An incomplete LU preconditioner cut the iteration count by a factor of five."
**Related:** iterative solver, Krylov subspace method, ILU, multigrid preconditioner
**Plain:** A rough, cheap stand-in for undoing an equation system, applied first to reshape the problem so an iterative solver reaches the answer in fewer steps.
**Simple:** Combing tangled hair roughly first, so the fine comb glides through with fewer strokes.

### incomplete factorisation (ILU, IC)
**Meaning:** An approximate LU or Cholesky factorisation dropping small fill entries to form a cheap preconditioner.
**Usage:** "ILU(0) is cheap enough to rebuild every time step as the mesh moves."
**Related:** preconditioner, LU factorisation, fill-in, sparse matrix
**Plain:** A partial breakdown of a table of numbers that skips small new entries to stay cheap. It isn't exact, but it works well as a preconditioner.
**Simple:** A rough sketch of a building with just the main walls, good enough to plan where furniture goes.

### algebraic multigrid (AMG)
**Meaning:** A multilevel preconditioner or solver coarse-graining matrices algebraically without geometric meshes.
**Usage:** "Algebraic multigrid keeps iteration counts flat as the mesh refines."
**Related:** multigrid method, preconditioner, coarse grid correction, V-cycle
**Plain:** A solver or helper that builds coarser, smaller versions of an equation system using only its numbers, with no grid shape needed, and uses them to fix errors quickly.
**Simple:** To plan a city's roads, you first group neighborhoods by how much traffic flows between them, then plan big routes.

### multigrid method
**Meaning:** Solving across mesh levels, smoothing fine errors and correcting them on coarse grids.
**Usage:** "Geometric multigrid gives mesh-independent convergence for the Poisson problem."
**Related:** AMG, V-cycle, smoother, coarse grid correction
**Plain:** Solving on several grid sizes: quick smoothing removes small jagged errors on the fine grid, while broad errors are fixed on coarser grids and passed back.
**Simple:** Sanding a table: coarse sandpaper removes big bumps, fine sandpaper removes small scratches.

### smoother (multigrid smoother)
**Meaning:** The iterative relaxation in multigrid that damps high-frequency error components on one level.
**Usage:** "Two Gauss-Seidel smoothing sweeps per level were enough."
**Related:** multigrid method, relaxation iteration, Gauss-Seidel
**Plain:** The step in multigrid that quickly irons out small, jagged errors on one grid level, leaving broad errors for coarser levels.
**Simple:** Running a hand over a bedsheet flattens small wrinkles, but you still pull the corners to fix big lumps.

### convergence tolerance (stopping criterion)
**Meaning:** Thresholds on residual, increment, or estimated error that declare an iterative solve finished.
**Usage:** "Tighten the convergence tolerance until the quantity of interest stops moving."
**Related:** residual, relative tolerance, absolute tolerance, iterative solver
**Plain:** A threshold that tells an iterative solver when to stop: once the leftover mismatch, step size or estimated error drops below it, the answer counts as done.
**Simple:** Stirring paint until no streaks are visible, then putting the stick down.

### residual (linear residual)
**Meaning:** For Ax = b, the vector r = b - Ax measuring how far an iterate is from satisfying the system.
**Usage:** "Stop when the preconditioned residual drops six orders below the initial value."
**Related:** convergence tolerance, norm, iterative solver, backward error
**Plain:** For equations Ax = b, the residual is b minus A times your current guess. It shows how far the guess is from satisfying the equations.
**Simple:** A recipe should make twelve cookies but your batch makes ten; the missing two show how far off you are.

### absolute vs relative tolerance
**Meaning:** Error thresholds measured in absolute units versus scaled by the magnitude of the solution or right-hand side.
**Usage:** "Use a relative tolerance so the criterion survives a change of units."
**Related:** convergence tolerance, residual, norm
**Plain:** An absolute tolerance is a fixed error amount; a relative one is a fraction of the answer's size. Relative tolerances work the same whether you measure in meters or millimeters.
**Simple:** Being off by one centimeter is fine for a house but terrible for a ring.

### norm (vector/matrix norm)
**Meaning:** A scalar measure of vector or matrix size used to quantify residuals and convergence.
**Usage:** "Report the 2-norm of the residual, not just an iteration count."
**Related:** residual, convergence tolerance, conditioning, error
**Plain:** A single number that measures how big a list or table of values is. It is used to report how large errors or leftovers are.
**Simple:** Combining how far each dart landed from the bullseye into one score for the whole round.

### stability (numerical stability)
**Meaning:** Whether errors introduced during time stepping or iteration decay rather than amplify.
**Usage:** "The explicit scheme lost stability above a Courant number of one."
**Related:** CFL condition, von Neumann analysis, Lyapunov stability, dissipation
**Plain:** Whether small errors made during each step die out or grow larger as the calculation keeps going.
**Simple:** A whisper passed down a line either stays the same or grows into a totally different message.

### CFL condition (Courant-Friedrichs-Lewy)
**Meaning:** For explicit schemes, a limit that information must not cross more than one cell per time step.
**Usage:** "The CFL condition caps the step at half a millisecond on the finest cell."
**Related:** stability, time step, explicit scheme, von Neumann analysis
**Plain:** For step-by-step methods that compute the next state directly, information must not jump more than one cell in a single time step. This limits how big each time step can be.
**Simple:** A ball filmed with too few frames seems to skip tiles; more frames show it moving one tile at a time.

### Courant number (CFL number)
**Meaning:** The dimensionless ratio cΔt/Δx comparing the time-step propagation distance to the cell size.
**Usage:** "Keep the Courant number below 0.9 everywhere, including the refined patch."
**Related:** CFL condition, time step, stability
**Plain:** A ratio comparing how far something travels in one time step to the size of one grid cell. Step-by-step methods need it kept small to stay stable.
**Simple:** A frog's hop compared with the gap between lily pads: hop farther than one gap and it skips a pad.

### von Neumann stability analysis
**Meaning:** Fourier-mode analysis determining whether a discretisation amplifies error modes over time.
**Usage:** "Von Neumann analysis says the centred scheme is unstable without dissipation."
**Related:** stability, CFL condition, amplification factor, dispersion
**Plain:** A check that splits errors into wave patterns and asks whether the method makes each wave grow or shrink step after step.
**Simple:** Testing a speaker by playing each pitch separately to see if any one starts screeching louder.

### explicit vs implicit time stepping
**Meaning:** Explicit schemes evaluate the new state directly; implicit schemes solve equations for it each step.
**Usage:** "Implicit time stepping costs more per step but is unconditionally stable for diffusion."
**Related:** stiffness, CFL condition, Newton iteration, Runge-Kutta
**Plain:** Explicit methods compute the next state directly from the current one. Implicit methods must solve equations each step to find it, costing more per step but often allowing bigger steps.
**Simple:** Guessing tomorrow from today's weather alone, versus solving a puzzle where tomorrow's weather depends on itself.

### stiffness (stiff ODE/PDE)
**Meaning:** A problem containing fast decaying modes that force explicit integrators to tiny steps for stability.
**Usage:** "The chemistry makes the system stiff, so switch to an implicit integrator."
**Related:** implicit scheme, BDF, Rosenbrock methods, stability
**Plain:** A problem mixing very fast-fading changes with slow ones. Methods that compute each step directly must take tiny steps to stay stable, even after the fast parts have died out.
**Simple:** Filming a snail beside a hummingbird: you need super fast shots for the bird, even after it flies away.

### Runge-Kutta method (RK)
**Meaning:** Time integrators advancing ODEs through weighted stages, with classic RK4 as the common example.
**Usage:** "Use RK4 with the same stage order as the spatial scheme."
**Related:** method of lines, ODE solver, time step, embedded Runge-Kutta
**Plain:** A family of methods that move a changing system forward in time by sampling its rate of change at several stages within a step and combining them with weights.
**Simple:** Planning a road trip by checking traffic at the start, middle and end of each leg, then averaging.

### embedded Runge-Kutta (error estimation)
**Meaning:** A pair of formulas of differing order giving an error estimate used for adaptive step control.
**Usage:** "The embedded pair adjusts the step to hold local error near tolerance."
**Related:** Runge-Kutta method, adaptive time stepping, local truncation error
**Plain:** Two step formulas of different accuracy computed together. Their difference estimates the error, which is used to grow or shrink the step size.
**Simple:** Two friends estimate the same walk's distance; if their guesses disagree a lot, you take shorter steps.

### adaptive time stepping
**Meaning:** Automatically varying the step size to meet accuracy or stability constraints as the solution evolves.
**Usage:** "Adaptive time stepping grows the step tenfold once the transient passes."
**Related:** embedded Runge-Kutta, CFL condition, error control, time step
**Plain:** Automatically changing the time step size during a simulation, taking small steps when things change quickly and larger ones when they settle.
**Simple:** A camera films in slow motion during the goal and at normal speed while players stroll.

### local truncation error (LTE)
**Meaning:** The error committed in a single step assuming exact starting values.
**Usage:** "Control the local truncation error per step to keep global error in bounds."
**Related:** truncation error, global error, Runge-Kutta method
**Plain:** The error made in one single step, assuming everything was exactly right at the start of that step.
**Simple:** One wrong turn on a drive, judged as if you were on the correct road until then.

### global error
**Meaning:** Accumulated error in the solution at a given time from all local errors and initial error.
**Usage:** "Global error grew linearly, as expected for a first-order scheme."
**Related:** local truncation error, convergence order, error accumulation
**Plain:** The total error in the result at some point in time, built up from every step's errors plus any error in the starting values.
**Simple:** After a long hike, how far you are from the real trail once all your small wrong turns add up.

### numerical diffusion
**Meaning:** Artificial smearing of sharp gradients caused by upwind or low-order discretisation.
**Usage:** "Numerical diffusion smears the contact discontinuity over twenty cells."
**Related:** upwind scheme, flux limiter, artificial viscosity, dispersion
**Plain:** Unwanted blurring of sharp edges in a simulation, caused by simple or one-sided ways of estimating changes.
**Simple:** A crisp ink line on wet paper spreads into a fuzzy blur, even though nothing touched it.

### numerical dispersion
**Meaning:** Wave-speed errors by wavelength causing packets to spread or oscillate spuriously.
**Usage:** "Dispersion ripples trail the pulse because short waves travel too slowly."
**Related:** numerical diffusion, phase error, spectral methods, upwinding
**Plain:** Errors where waves of different lengths move at the wrong speeds, so a pulse spreads out or picks up fake ripples.
**Simple:** A marching band where the short-legged drummers fall behind, leaving a trail of stragglers.

### upwind scheme (upwinding)
**Meaning:** Using values from the direction flow comes from when discretising convection terms.
**Usage:** "First-order upwinding is stable but very diffusive on coarse meshes."
**Related:** numerical diffusion, flux limiter, convection, Godunov scheme
**Plain:** When estimating how something is carried along by a flow, using values from the side the flow is coming from.
**Simple:** To guess what smell will reach you next, you sniff toward where the wind is blowing from.

### flux limiter
**Meaning:** A nonlinear correction blending centred and upwind fluxes to keep shocks sharp without oscillations.
**Usage:** "A minmod flux limiter kept the shock crisp without overshoots."
**Related:** upwind scheme, total variation diminishing, Godunov scheme, numerical diffusion
**Plain:** An adjustment that blends a sharp estimate and a cautious one for flow between cells, keeping sudden jumps crisp without adding fake wiggles.
**Simple:** A photo sharpening filter that boosts edges but stops before adding glowing halos around them.

### artificial viscosity
**Meaning:** Added dissipative terms that damp oscillations near shocks in otherwise non-dissipative schemes.
**Usage:** "Von Neumann-Richtmyer artificial viscosity stabilised the strong shock."
**Related:** numerical diffusion, shock capturing, dissipation, CFD
**Plain:** Extra smoothing terms added to a simulation to calm wiggles near sudden jumps, such as shock waves.
**Simple:** Adding honey to bathwater so the splash from a cannonball jump settles instead of sloshing for ages.

### shock capturing
**Meaning:** Discretisation techniques representing discontinuities over a few cells without spurious oscillations.
**Usage:** "Shock capturing with a Roe flux handles the transonic wing case."
**Related:** flux limiter, Godunov scheme, artificial viscosity, upwind scheme
**Plain:** Techniques that let a simulation show sudden jumps, like shock waves, across just a few cells without creating fake wiggles.
**Simple:** Thermometers along a hallway show hot turning to cold in two steps instead of zigzagging up and down.

### Godunov scheme / Riemann solver
**Meaning:** A finite-volume method evolving cell averages using exact or approximate solutions of local Riemann problems.
**Usage:** "An HLLC Riemann solver resolves the contact wave cleanly."
**Related:** finite volume method, shock capturing, upwind scheme, flux limiter
**Plain:** A cell-based method that updates each cell's average by solving, at every wall between cells, a small problem about what happens when two different states meet.
**Simple:** At each door between two rooms, you work out how hot and cold air will mix when the door opens.

### total variation diminishing (TVD)
**Meaning:** A stability property guaranteeing a scheme does not create new extrema or oscillations over time.
**Usage:** "TVD limiters prevented overshoots that poisoned the species fractions."
**Related:** flux limiter, stability, monotonicity, shock capturing
**Plain:** A property of a method guaranteeing it never creates new peaks or dips over time, so no fake wiggles appear.
**Simple:** Smoothing sand on a beach: hills can shrink and spread, but no new hill ever pops up.

### Galerkin method
**Meaning:** A finite-element formulation projecting the residual onto the same basis used for the solution.
**Usage:** "The Galerkin formulation gives symmetric matrices for self-adjoint problems."
**Related:** FEM, weak form, Petrov-Galerkin, SUPG
**Plain:** A finite-element approach that checks the leftover error against the same building-block shapes used to build the answer, requiring it to balance out for each one.
**Simple:** You build a model from certain Lego bricks, then check it using those same bricks as measuring tools.

### weak form (variational formulation)
**Meaning:** Rewriting a PDE against test functions after integration by parts, lowering derivative order.
**Usage:** "Derive the weak form so only first derivatives appear in the element matrices."
**Related:** Galerkin method, FEM, stiffness matrix, boundary conditions
**Plain:** Rewriting an equation by averaging it against test shapes and moving one rate of change onto them. The answer then needs fewer rates of change, which suits finite elements.
**Simple:** Instead of checking a tablecloth's smoothness at every point, you press it with several hands and judge the average.

### Petrov-Galerkin / SUPG
**Meaning:** Finite-element variants using different test and trial spaces, or adding streamline diffusion for stability.
**Usage:** "SUPG stabilised the convection-dominated formulation on coarse elements."
**Related:** Galerkin method, FEM, stabilised formulation, numerical diffusion
**Plain:** Finite-element variants that check the error with different shapes than those used to build the answer, or add a little smoothing along the flow direction to stay stable.
**Simple:** In a fast river, you steady your boat by leaning slightly with the current instead of fighting every wobble.

### collocation method
**Meaning:** Enforcing equations exactly at chosen points rather than in a projected sense.
**Usage:** "Spectral collocation at Gauss-Lobatto points gave exponential convergence."
**Related:** spectral method, Galerkin method, pseudospectral method
**Plain:** Making the equation hold exactly at chosen points, instead of balancing it on average over the whole area.
**Simple:** Tying a tent rope tight at a few chosen pegs, rather than tensioning the whole fabric evenly.

### boundary conditions (BCs)
**Meaning:** Constraints specifying solution behaviour on domain boundaries, such as Dirichlet or Neumann types.
**Usage:** "Reflecting boundary conditions mirrored the domain and doubled the effective size."
**Related:** Dirichlet boundary condition, Neumann boundary condition, initial conditions
**Plain:** Rules saying what the solution must do at the edges of the area being simulated, such as a fixed value or a fixed flow.
**Simple:** In a pool game, the cushions decide what happens when the ball reaches the table's edge.

### Dirichlet boundary condition
**Meaning:** Prescribing the solution value itself on a boundary.
**Usage:** "Apply a Dirichlet condition of unit temperature on the heated wall."
**Related:** boundary conditions, Neumann boundary condition, ghost cell
**Plain:** A boundary rule that fixes the value of the solution itself at an edge, such as holding a wall at a set temperature.
**Simple:** One end of a metal bar is clamped in ice, so it always stays at freezing.

### Neumann boundary condition
**Meaning:** Prescribing the normal derivative or flux on a boundary.
**Usage:** "An insulated wall is a zero-Neumann condition on temperature."
**Related:** boundary conditions, Dirichlet boundary condition, flux
**Plain:** A boundary rule that fixes how fast the solution changes across an edge, meaning the flow through it, rather than the value itself.
**Simple:** A cooler's insulated wall lets no heat through, whatever the temperature inside.

### initial conditions (ICs)
**Meaning:** The solution state specified at the initial time of a transient problem.
**Usage:** "Smooth initial conditions exposed the dispersion error immediately."
**Related:** boundary conditions, time stepping, method of lines
**Plain:** The full state of a changing problem at the starting moment, from which the simulation moves forward in time.
**Simple:** Before a race simulation starts, you place every car at its spot on the starting grid.

### well-posed problem / ill-posed problem
**Meaning:** A problem with a solution that depends continuously on data versus one where small data changes cause large solution changes.
**Usage:** "Backward heat conduction is ill-posed, so regularisation is unavoidable."
**Related:** conditioning, regularisation, Hadamard criteria, inverse problems
**Plain:** A well-posed problem has an answer that changes only slightly when its input changes slightly. In an ill-posed problem, tiny input changes can cause huge swings in the answer.
**Simple:** Guessing yesterday's ice cube shape from a puddle: a tiny splash changes your guess wildly.

### conditioning (condition number)
**Meaning:** How strongly matrix or problem perturbations amplify into solution errors, measured by the condition number.
**Usage:** "The condition number hit 10^12, so double precision was barely enough."
**Related:** round-off error, norm, regularisation, ill-posed problem
**Plain:** How much small changes or errors in the input get magnified in the answer. The condition number measures this: bigger means more sensitive.
**Simple:** A tall wobbly tower: a tiny bump at the bottom sends the top swinging far.

### error analysis (a priori / a posteriori)
**Meaning:** Estimating discretisation error before solving or from the computed solution itself.
**Usage:** "A posteriori error indicators drove the adaptive mesh refinement."
**Related:** truncation error, residual-based estimator, adaptive refinement, verification
**Plain:** Estimating a simulation's grid error either before solving, from theory, or afterwards, using the computed answer itself.
**Simple:** Before baking you guess how uneven the oven is; afterwards you check which cookies came out burnt.

### residual-based error estimator
**Meaning:** An a posteriori estimator bounding error by weighted element residuals and flux jumps.
**Usage:** "The residual-based estimator marked cells near the crack tip for refinement."
**Related:** error analysis, adaptive mesh refinement, element residual
**Plain:** An after-the-fact error estimate that adds up how badly each cell fails the equations and how much the flow jumps between neighbors, showing where error is largest.
**Simple:** Checking each floor tile for cracks and the gaps between tiles, then marking the worst spots to redo.

### manufactured solution (method of manufactured solutions)
**Meaning:** Inventing an exact solution, deriving its forcing term, and using it to verify a code's order.
**Usage:** "Verify the solver with a manufactured solution before trusting the production runs."
**Related:** verification, code verification, observed order, forcing term
**Plain:** To test simulation code, you invent an exact answer first, work out what push or input would produce it, then check the code's error shrinks at the expected rate as the grid gets finer.
**Simple:** A teacher picks the answer 12, writes a puzzle that gives 12, then sees if a student's calculator really lands there.

### conservation (discrete conservation)
**Meaning:** A discretisation exactly preserving integral quantities such as mass, momentum, or energy.
**Usage:** "The finite-volume fluxes guarantee discrete conservation to machine precision."
**Related:** FVM, flux, telescoping sum, compatibility condition
**Plain:** A way of chopping a simulation into pieces that keeps totals like mass, momentum or energy exactly the same overall, even though each piece is approximated.
**Simple:** Water poured between cups in a game never gains or loses a drop; the total always adds up to the starting jug.

### compatibility condition
**Meaning:** Constraints initial and boundary data must satisfy for a well-posed solution to exist.
**Usage:** "The initial pressure violated the compatibility condition and produced a transient spike."
**Related:** well-posed problem, initial conditions, boundary conditions
**Plain:** Rules that the starting values and the edge values of a problem must agree on, so that a sensible solution can exist at all.
**Simple:** A puzzle says the pool starts full but its drain is already empty at the same moment. Those two facts can't both be true.

### splitting methods (operator splitting)
**Meaning:** Alternating separate operators, such as transport then reaction, within one time step.
**Usage:** "Strang splitting keeps second order while separating chemistry from transport."
**Related:** Strang splitting, fractional step, method of lines, time integration
**Plain:** Inside one time step, a simulation handles different effects one after another, such as first moving stuff along, then letting it react, instead of all at once.
**Simple:** You stir the soup, then let it simmer, then stir again: one job at a time, not both together.

### Strang splitting
**Meaning:** Symmetric operator splitting (A/2, B, A/2) that is second-order accurate in time.
**Usage:** "Strang splitting gave second order where Lie splitting only gave first."
**Related:** splitting methods, time integration, fractional step
**Plain:** A symmetric way to split a time step: do half of effect A, all of effect B, then the other half of A. Its error shrinks much faster than simple splitting as steps get smaller.
**Simple:** Brush the left teeth halfway, the right teeth fully, then the left halfway again. The mirrored order cancels the lopsided mistakes.

### exponential integrator
**Meaning:** Time integrators treating linear stiff parts exactly via matrix exponentials.
**Usage:** "An exponential integrator takes large steps through the stiff decay modes."
**Related:** stiffness, implicit scheme, matrix exponential, ETDRK
**Plain:** A way of stepping a simulation forward in time that solves the fast-changing, simple straight-line part exactly with a special math formula, so steps can be large.
**Simple:** A cup of coffee cools by a known rule, so the app jumps straight to its temperature an hour later instead of checking each minute.

### spectral deferred correction (SDC)
**Meaning:** Iterative collocation sweeps achieving high order with low-order underlying steps.
**Usage:** "SDC sweeps raised the first-order step to fourth order accuracy."
**Related:** collocation method, Runge-Kutta method, iteration, deferred correction
**Plain:** A method that starts with a rough, simple time step, then sweeps over the same step repeatedly, each pass fixing errors, until the result is very accurate.
**Simple:** You trace a drawing roughly, then go over it again and again with a finer pen until the lines are sharp.

### deferred correction
**Meaning:** Iteratively correcting a low-order solution with higher-order residual estimates.
**Usage:** "Deferred correction recovered spectral accuracy from the low-order iterates."
**Related:** spectral deferred correction, iteration, truncation error
**Plain:** A method that first computes a rough answer, then repeatedly estimates how wrong it is using a more accurate check and corrects it.
**Simple:** You guess a recipe's salt, taste with a careful spoon, add a pinch, taste again, and keep adjusting.

### Jacobian (Newton Jacobian)
**Meaning:** The matrix of partial derivatives of residuals with respect to unknowns driving Newton iteration.
**Usage:** "Rebuild the Jacobian only when the Newton convergence rate degrades."
**Related:** Newton method, nonlinear solver, sparse matrix, preconditioner
**Plain:** A table showing how much each leftover error in a set of equations changes when each unknown is nudged. Newton's method uses this table to choose its next guess.
**Simple:** Adjusting a shower with two taps, you learn how much each tap changes heat and flow, then use that to fix both.

### Newton method (Newton-Raphson)
**Meaning:** Iteratively solving nonlinear systems using Jacobian linearisations and step updates.
**Usage:** "Damped Newton converged in five iterations for the nonlinear elasticity problem."
**Related:** Jacobian, nonlinear solver, line search, Picard iteration
**Plain:** A way to solve hard equations by guessing, pretending the problem is a straight line near that guess, jumping to where that line says the answer is, and repeating.
**Simple:** To find where a curvy road meets sea level, pretend it is a straight ramp, jump to where the ramp hits sea level, repeat.

### Picard iteration (fixed-point iteration)
**Meaning:** Solving nonlinear systems by repeatedly evaluating the equation at the latest iterate.
**Usage:** "Picard iteration is simpler than Newton but converges only linearly here."
**Related:** Newton method, fixed-point convergence, contraction mapping
**Plain:** Solving a hard equation by plugging in your latest guess, computing a new value from it, and feeding that back in again and again until it stops changing.
**Simple:** You hit 'translate back and forth' repeatedly until the sentence comes out the same each time.

### line search / damping
**Meaning:** Choosing step length along a search direction to ensure residual or merit-function decrease.
**Usage:** "Backtracking line search rescued Newton from overshooting the contact constraint."
**Related:** Newton method, Krylov subspace method, trust region
**Plain:** After picking which direction to move a guess, the method decides how far to step, shrinking the step if the error would not actually go down.
**Simple:** Following a map arrow, you take a big step, notice you overshot the door, then go back and take a smaller one.

### trust region
**Meaning:** A Newton/Krylov strategy limiting steps to a region where the model is trusted.
**Usage:** "The trust-region radius shrank until the nonlinear solve became stable."
**Related:** Newton method, line search, nonlinear solver
**Plain:** A strategy for improving a guess where steps are limited to a zone around the current guess where the simple approximation is believed to be reliable.
**Simple:** Walking in fog, you only take steps as far as you can see. If you stumble, you shorten your steps.

### nonlinear solver
**Meaning:** Algorithms such as Newton-Krylov or fixed-point iteration solving nonlinear algebraic systems.
**Usage:** "Couple the flow equations to a Newton nonlinear solver with analytical Jacobians."
**Related:** Newton method, Picard iteration, Jacobian, preconditioner
**Plain:** A program that finds the values that make a set of non-straight-line equations come out true, usually by improving a guess over and over.
**Simple:** A thermostat keeps nudging the heater until the room settles exactly on the temperature you asked for.

### nonlinear preconditioner (Jacobian-free Newton-Krylov, JFNK)
**Meaning:** Newton-Krylov methods approximating Jacobian actions by finite differences of residuals.
**Usage:** "Jacobian-free Newton-Krylov avoided assembling the huge coupled Jacobian."
**Related:** Jacobian, Krylov subspace method, nonlinear solver, matrix-free
**Plain:** A version of Newton's method that never builds the full table of how errors respond to changes. Instead it estimates that response by testing tiny nudges.
**Simple:** Instead of reading a car's full spec sheet, you tap the gas slightly and feel how much it speeds up.

### matrix-free method
**Meaning:** Applying operators by function evaluation rather than forming and storing explicit matrices.
**Usage:** "A matrix-free matvec lets CG run on the grid operator without storing it."
**Related:** Jacobian-free Newton-Krylov, matvec, stencil, operator application
**Plain:** Instead of building and storing a big table of numbers, the program applies the operation directly by running a function each time it is needed.
**Simple:** Instead of printing a whole multiplication table, you just multiply two numbers whenever someone asks.

### fill-in (sparse factorisation)
**Meaning:** Nonzero entries created in a sparse matrix during factorisation outside its original pattern.
**Usage:** "Fill-in exploded for the 3D ordering, so we switched to nested dissection."
**Related:** sparse matrix, LU factorisation, ordering, nested dissection
**Plain:** When breaking a mostly-empty table of numbers into simpler factors, new non-zero entries appear in spots that were empty, using more memory and time.
**Simple:** You split a mostly empty spreadsheet into two simpler sheets, but many blank cells now hold numbers, so the sheets take more room.

### nested dissection ordering
**Meaning:** A recursive separator ordering minimising fill-in in sparse direct factorisations.
**Usage:** "Nested dissection ordering cut the factorisation memory by a factor of three."
**Related:** fill-in, sparse ordering, direct solver, separator
**Plain:** A way to reorder the rows of a big, mostly-empty number table by repeatedly cutting it into halves with a small dividing piece, so fewer empty spots fill in later.
**Simple:** Sorting a huge jigsaw puzzle by splitting it into left and right halves along a seam, then splitting each half again.

### bandwidth (matrix bandwidth)
**Meaning:** The width of a band containing all nonzeros of a matrix under a given ordering.
**Usage:** "Reverse Cuthill-McKee ordering shrank the bandwidth for the band solver."
**Related:** sparse matrix, ordering, banded solver, profile
**Plain:** Under a chosen row order, how far from the main diagonal the non-zero numbers in a table spread out. A narrow band means less work to solve.
**Simple:** On a train seat chart, all passengers sit within two seats of the aisle, so the conductor only checks that thin strip.

### multigrid hierarchy / coarse grid
**Meaning:** The sequence of successively coarser meshes and operators used by multigrid methods.
**Usage:** "Each coarse grid in the hierarchy halves the degrees of freedom."
**Related:** multigrid method, AMG, prolongation, restriction
**Plain:** A ladder of coarser and coarser versions of the same grid and problem that a multigrid solver moves between to fix errors quickly at every size.
**Simple:** Zooming a map out level by level: the city view, the country view, the world view, each with fewer, bigger squares.

### restriction / prolongation (transfer operators)
**Meaning:** Operators moving residuals to coarse grids and corrections back to fine grids in multigrid.
**Usage:** "Linear prolongation plus full-weighting restriction defined the two-grid cycle."
**Related:** multigrid method, coarse grid correction, transfer operators
**Plain:** Two steps in multigrid: one moves the leftover error from a fine grid down to a coarser grid, the other brings the fix back up to the fine grid.
**Simple:** You shrink a blurry photo to spot the big smudge, fix it small, then enlarge the fix back onto the full photo.

### V-cycle / W-cycle / F-cycle
**Meaning:** Multigrid cycle patterns visiting coarse levels once, twice, or in a specific full pattern.
**Usage:** "One V-cycle per step is enough when used as a preconditioner."
**Related:** multigrid method, smoother, preconditioner, coarse grid correction
**Plain:** Patterns for how a multigrid solver travels between fine and coarse grids: visiting the coarse levels once, twice, or in a set full pattern.
**Simple:** An elevator going from top floor to basement and back once, or bouncing down twice before returning to the top.

### Galerkin coarse operator
**Meaning:** A coarse matrix formed as R A P from fine matrix A and transfer operators R and P.
**Usage:** "Recompute the Galerkin coarse operator whenever the fine operator changes."
**Related:** prolongation, restriction, AMG, coarse grid correction
**Plain:** A coarse-grid version of a problem built by sandwiching the fine-grid table between the step that shrinks errors down and the step that brings fixes back up.
**Simple:** A small-map rulebook is built from the big-map rulebook by wrapping it: enlarge the small input, apply the big rules, shrink the result.

### Krylov subspace recycling
**Meaning:** Reusing Krylov subspaces across related linear systems to accelerate successive solves.
**Usage:** "Recycling the subspace across time steps halved the GMRES iterations."
**Related:** Krylov subspace method, GMRES, preconditioner, deflation
**Plain:** When solving a series of similar equation sets, reusing the search directions learned from earlier solves so later ones finish in fewer rounds.
**Simple:** Solving a new crossword from the same author, you reuse tricks from the last one and finish much faster.

### deflation (eigenvector deflation)
**Meaning:** Removing converged eigencomponents or near-nullspace modes that slow iterative solvers.
**Usage:** "Deflation of the constant mode fixed the stagnating pressure solve."
**Related:** Krylov subspace recycling, eigenvalue solvers, nullspace, AMG
**Plain:** Removing a few stubborn patterns from the problem that keep an iterative solver stuck, so it can make progress on the rest.
**Simple:** A puzzle won't finish because one piece fits everywhere. Set that piece aside and the rest falls into place.

### saddle-point problem
**Meaning:** Coupled systems of the form arising from mixed formulations, notoriously indefinite for Krylov solvers.
**Usage:** "The Stokes saddle-point system needs a block preconditioner, not plain CG."
**Related:** block preconditioner, Schur complement, indefinite system, MINRES
**Plain:** A coupled set of equations, such as fluid speed tied to pressure, where the answer sits at a balance point rather than a lowest point, which trips up many standard solvers.
**Simple:** A ball on a horse saddle: downhill one way, uphill the other. Rolling 'downhill' doesn't find its balance spot.

### Schur complement
**Meaning:** Eliminating one variable block to obtain a smaller system for the remaining unknowns.
**Usage:** "Form the Schur complement for pressure after eliminating velocity."
**Related:** saddle-point problem, block preconditioner, elimination, direct solver
**Plain:** A way to shrink a coupled set of equations by solving one group of unknowns in terms of the others, leaving a smaller set for just the rest.
**Simple:** Two friends' ages add to 30 and one is 4 older. Swap one age into the other fact, and only one unknown remains.

### block preconditioner
**Meaning:** A preconditioner built from blocks of a coupled system, each approximated separately.
**Usage:** "A block-triangular preconditioner couples the flow and transport solves."
**Related:** preconditioner, Schur complement, saddle-point problem
**Plain:** A helper that makes a coupled problem easier to solve by treating each linked piece, like flow and heat, separately with its own rough approximation.
**Simple:** Planning a trip, one friend books trains, another books hotels, then you combine their plans.

### diagonal scaling / equilibration
**Meaning:** Row and column scaling to balance matrix magnitudes and improve conditioning.
**Usage:** "Equilibration before ILU dropped the iteration count noticeably."
**Related:** preconditioner, conditioning, pivoting, sparse matrix
**Plain:** Multiplying rows and columns of a number table by scaling factors so their sizes are balanced, which makes the system easier and steadier to solve.
**Simple:** Converting a recipe with grams and tons into one unit so no ingredient's number drowns out the others.

### pivoting (partial pivoting)
**Meaning:** Row interchanges during factorisation to place large elements on the diagonal for stability.
**Usage:** "Partial pivoting kept LU growth factors near one for this matrix."
**Related:** LU factorisation, stability, diagonal scaling, growth factor
**Plain:** While breaking a table of numbers into simpler factors, swapping rows so a large number sits in the key position, which keeps rounding errors from blowing up.
**Simple:** If a step would divide by a tiny number, you reorder so you divide by a big one instead, so small slips stay small.

### unconditionally stable / A-stable method
**Meaning:** Integrators whose stability region includes the entire left half-plane, avoiding step limits for decay modes.
**Usage:** "Backward Euler is A-stable but only first-order accurate."
**Related:** stability, implicit scheme, BDF, L-stable method
**Plain:** A time-stepping method that stays stable for any step size on problems that simply fade or decay, so the step is limited only by accuracy.
**Simple:** A cooling cup of tea: however big your time jumps, the predicted temperature never wildly overshoots or explodes.

### L-stability
**Meaning:** A-stability plus damping of very stiff components to zero at infinite stiffness.
**Usage:** "Prefer an L-stable method so stiff transients do not ring."
**Related:** A-stable method, implicit scheme, stiffness, damping
**Plain:** A stronger version of stability where very fast-fading parts of a simulation are damped out completely, rather than lingering or bouncing.
**Simple:** A door with a good closer shuts firmly; a weak one swings back and forth before settling.

### BDF (backward differentiation formula)
**Meaning:** Multistep implicit integrators using past solution values, standard in stiff ODE solvers.
**Usage:** "Variable-order BDF handled the ignition transient efficiently."
**Related:** implicit scheme, multistep method, stiffness, ODE solver
**Plain:** Step-by-step methods for equations with mixed fast and slow changes that compute each new value using several past values and solve for the next one.
**Simple:** Predicting tomorrow's water level, you look at the last few days' readings, not just today's.

### Rosenbrock method
**Meaning:** Linearly implicit Runge-Kutta methods solving one linear system per stage with a single Jacobian.
**Usage:** "A Rosenbrock method avoided nonlinear iteration for the chemistry step."
**Related:** Runge-Kutta method, Jacobian, linearly implicit, stiffness
**Plain:** A time-stepping method that solves one straight-line equation set per stage, reusing one table of change rates, so it avoids repeated guessing loops.
**Simple:** To plan each leg of a trip, you make one quick straight-line estimate from one measured slope, instead of retrying guesses until they settle.

### exponential time differencing (ETD)
**Meaning:** Integrators evaluating the linear part exactly and treating the nonlinear remainder explicitly.
**Usage:** "ETDRK4 handles the stiff linear diffusion with large steps."
**Related:** exponential integrator, stiffness, spectral methods
**Plain:** A time-stepping method that solves the simple straight-line part of the equation exactly and estimates the tricky remaining part directly.
**Simple:** A cooling cup of tea follows a known rule that is computed exactly, while random draughts in the room are only estimated each step.

### symplectic integrator
**Meaning:** Time integrators preserving Hamiltonian structure and long-term energy behaviour for oscillatory systems.
**Usage:** "A symplectic integrator held orbital energy steady over a million steps."
**Related:** Hamiltonian systems, leapfrog method, energy conservation, ODE solver
**Plain:** A time-stepping method for swinging or orbiting systems that preserves their underlying physical structure, so energy stays close to steady over very long runs.
**Simple:** A simulated pendulum keeps swinging the same height for hours, instead of slowly flying off or stopping.

### leapfrog method (Verlet integration)
**Meaning:** A second-order symplectic scheme using positions and velocities offset by half steps.
**Usage:** "Velocity Verlet updates positions with the average of old and new forces."
**Related:** symplectic integrator, molecular dynamics, time step, stability
**Plain:** A simple method for moving objects where positions and speeds are updated half a step apart, leapfrogging each other. It suits long simulations of motion.
**Simple:** Two kids taking turns hopping over each other: one updates where the ball is, then the other updates how fast it moves.

### dissipative scheme / artificial dissipation
**Meaning:** Schemes adding controlled damping of high-frequency modes to stabilise otherwise unstable discretisations.
**Usage:** "Fourth-difference artificial dissipation suppressed grid-scale oscillations."
**Related:** numerical diffusion, stability, centred scheme, filtering
**Plain:** A simulation method that adds a controlled amount of smoothing to damp tiny, fast wiggles that would otherwise grow and ruin the result.
**Simple:** A shaky video gets a gentle smoothing so small jitters vanish while the main motion stays visible.

### filtering (solution filtering)
**Meaning:** Post-step smoothing removing high-wavenumber components while preserving resolved scales.
**Usage:** "An exponential filter kept the spectral simulation free of aliasing pile-up."
**Related:** spectral method, dealiasing, dissipation, stability
**Plain:** After each step, the simulation smooths away the finest, fastest ripples in the solution while keeping the larger patterns it can actually resolve.
**Simple:** An audio app removes the high hiss from a recording but leaves the voice untouched.

### dealiasing
**Meaning:** Preventing aliasing errors in spectral methods by oversampling nonlinear products, commonly the 3/2 rule.
**Usage:** "Apply the 3/2 dealiasing rule before evaluating the quadratic nonlinearity."
**Related:** spectral method, filtering, aliasing, Fourier transform
**Plain:** In wave-based simulation methods, using extra sample points when multiplying values together, so fast wiggles don't get mistaken for slow ones.
**Simple:** Taking more photos per second so a spinning wheel no longer looks like it's turning backward.

### aliasing (spectral aliasing)
**Meaning:** High-frequency energy masquerading as low-frequency modes due to under-sampling.
**Usage:** "Aliasing folded under-resolved energy back into the large scales."
**Related:** dealiasing, spectral method, Nyquist frequency
**Plain:** When something is sampled too rarely, fast changes falsely show up as slow ones, mixing wrong energy into the larger patterns.
**Simple:** In a video, a fast-spinning car wheel looks like it is slowly turning backward.

### CFL wave speed (maximum wave speed)
**Meaning:** The fastest signal speed in the system setting the explicit time-step limit.
**Usage:** "Estimate the maximum wave speed from sound speed plus flow velocity for the CFL cap."
**Related:** CFL condition, Courant number, time step, characteristic speed
**Plain:** The fastest speed at which any signal travels in the simulation. It caps how big each time step can be when using direct step-by-step methods.
**Simple:** Taking photos of a race, you must snap often enough that the fastest runner never skips past a whole lane between shots.

### characteristic speed
**Meaning:** The propagation speed of information along characteristics of a hyperbolic PDE.
**Usage:** "Upwind fluxes use the characteristic speeds at each face."
**Related:** CFL wave speed, Riemann solver, hyperbolic PDE, upwind scheme
**Plain:** The speed at which information travels along certain paths in wave-type equations, telling which direction influences come from.
**Simple:** Ripples from a stone spread at a set speed, so a leaf only moves once the ripple reaches it.

### diffusion number (Fourier number)
**Meaning:** The dimensionless group DΔt/Δx² governing explicit diffusion stability.
**Usage:** "Keep the diffusion number under a quarter in 2D for the explicit heat step."
**Related:** CFL condition, stability, explicit scheme, dimensionless groups
**Plain:** A unit-free number comparing time step to grid spacing for spreading processes. Too large, and direct step-by-step heat simulations blow up.
**Simple:** Simulating heat in a pan, if you jump too much time per step, the temperatures start flipping wildly hot and cold.

### Peclet number (grid Peclet number)
**Meaning:** The ratio of convection to diffusion at cell scale, indicating oscillation risk for centred schemes.
**Usage:** "Cell Peclet number above two means centred differencing will oscillate."
**Related:** convection-diffusion, upwind scheme, stabilised formulation, dimensionless groups
**Plain:** At the scale of one grid cell, the ratio of how much stuff is carried by flow versus spread out. A high value warns that simple centred methods may wiggle.
**Simple:** Smoke in strong wind moves far before it spreads; a simple drawing of it shows false zigzags.

### dimensionless groups (nondimensionalisation)
**Meaning:** Parameter combinations such as Reynolds or Peclet numbers summarising regime behaviour independent of units.
**Usage:** "Nondimensionalisation collapsed the runs onto a single Reynolds-number curve."
**Related:** Peclet number, diffusion number, scaling analysis, Reynolds number
**Plain:** Combinations of quantities with units cancelled out, like the Reynolds number, that summarise how a system behaves regardless of the units used.
**Simple:** A tiny toy boat and a real ship behave alike in water when one speed-and-size ratio matches.

### solution verification vs code verification
**Meaning:** Estimating numerical error in a specific solution versus confirming the code solves the intended equations at design order.
**Usage:** "Code verification with observed-order tests passed; solution verification quantifies this run's error."
**Related:** verification and validation, manufactured solution, mesh convergence study
**Plain:** Solution verification estimates how much numerical error one particular result has. Code verification checks that the program solves the intended equations with errors shrinking as designed.
**Simple:** Checking the calculator itself works on known sums, versus estimating how far off today's one answer might be.

### global vs local refinement (h- vs p-refinement)
**Meaning:** Reducing element size (h) versus raising polynomial degree (p) to lower discretisation error.
**Usage:** "p-refinement converged exponentially here because the solution is smooth."
**Related:** FEM, spectral method, adaptive refinement, convergence order
**Plain:** Two ways to reduce error in finite-element simulations: use smaller pieces (h), or use smoother, higher-degree curves inside each piece (p).
**Simple:** Drawing a circle with many tiny straight lines, versus fewer pieces that are each gently curved.

### adaptive mesh refinement (AMR)
**Meaning:** Dynamically refining cells where error indicators are large during the simulation.
**Usage:** "AMR tracked the flame front with a tenth of the uniform-mesh cells."
**Related:** error analysis, residual-based error estimator, block-structured AMR, h-refinement
**Plain:** During a simulation, the grid automatically gets finer in places where the estimated error is large, and stays coarse elsewhere.
**Simple:** A map app shows street detail only where you zoom in, keeping the rest blurry to save effort.

### block-structured AMR
**Meaning:** AMR organised as nested rectangular patches at successive refinement levels.
**Usage:** "Block-structured AMR fits our dimensional-splitting solver naturally."
**Related:** AMR, patch-based refinement, flux correction, refluxing
**Plain:** Adaptive grid refinement organised as nested rectangular patches, each finer level laid over a region of the coarser one.
**Simple:** Laying smaller square tiles on top of only the part of the floor that needs more detail.

### refluxing (flux correction at AMR boundaries)
**Meaning:** Correcting coarse-cell fluxes to match fine-cell fluxes at refinement boundaries for conservation.
**Usage:** "Skip refluxing and conservation leaks at every refinement interface."
**Related:** block-structured AMR, conservation, finite volume method
**Plain:** Where a fine grid region meets a coarse one, the flow through the shared edge is corrected to match the fine side, so nothing is gained or lost.
**Simple:** Two cashiers count the same handoff of coins; the manager uses the careful count so the till never comes up short.

### octree mesh
**Meaning:** A hierarchical cell structure recursively subdividing cubes for adaptive Cartesian meshes.
**Usage:** "An octree mesh refined only near the boundary layer."
**Related:** AMR, Cartesian grid, hanging nodes, mesh generation
**Plain:** A grid built by splitting a cube into eight smaller cubes, and splitting those again only where more detail is needed.
**Simple:** A 3D model of a room: cubes near a lamp split into eight smaller cubes, while empty corners stay as big cubes.

### hanging node
**Meaning:** A node on a coarse-fine interface where refinement levels meet in nonconforming meshes.
**Usage:** "Constrain hanging nodes by interpolation from the coarse neighbours."
**Related:** octree mesh, nonconforming mesh, AMR, finite element method
**Plain:** A corner point that sits on the edge of a coarse cell where finer cells meet it, so it doesn't match up with a corner on the coarse side.
**Simple:** A big tile next to two small tiles: the seam between small tiles ends in the middle of the big tile's edge.

### variational crime
**Meaning:** In FEM, using approximations such as nonconforming elements or numerical quadrature that depart from the exact weak form.
**Usage:** "Reduced integration was a variational crime that still converged at design order."
**Related:** Galerkin method, quadrature, FEM, weak form
**Plain:** In finite-element methods, using shortcuts like approximate integration or pieces that don't fit perfectly, which strictly breaks the exact mathematical setup.
**Simple:** Following a recipe, you estimate a cup by eye. Technically not the rule, but the cake usually turns out fine.

### quadrature (numerical integration)
**Meaning:** Approximating integrals by weighted point sums, such as Gauss quadrature in FEM.
**Usage:** "Use 2-by-2 Gauss quadrature per element; full integration wasted time."
**Related:** FEM, variational crime, Gauss points, integration error
**Plain:** Approximating the area under a curve by adding up the curve's values at a few chosen points, each multiplied by a weight.
**Simple:** Guessing a hill's size by measuring its height at a few spots and adding them with set importance.

### mass lumping
**Meaning:** Diagonalising the FEM mass matrix by concentrating element mass at nodes.
**Usage:** "Mass lumping turned the explicit dynamics update into a pointwise division."
**Related:** FEM, explicit scheme, stiffness matrix, wave propagation
**Plain:** In finite-element simulations, piling each piece's mass onto its corner points, so the mass table has only diagonal entries and is much quicker to use.
**Simple:** Instead of spreading a cake's weight over the plate, you pretend it all sits on four little pegs at the corners.

### hourglassing (hourglass mode)
**Meaning:** Spurious zero-energy deformation modes in under-integrated elements.
**Usage:** "Hourglassing appeared in the one-point elements until viscosity controls damped it."
**Related:** reduced integration, FEM, artificial viscosity, stability
**Plain:** Fake bending patterns that cost no energy in simplified simulation pieces, letting the mesh twist into hourglass shapes that are not physical.
**Simple:** A grid of foam squares sags into zigzag shapes that cost no effort, so nothing in the game pushes them back.

### checkerboard mode (odd-even decoupling)
**Meaning:** Spurious oscillatory pressure modes when collocated velocity and pressure grids decouple.
**Usage:** "The checkerboard pressure mode vanished on a staggered MAC grid."
**Related:** Rhie-Chow interpolation, collocated grid, saddle-point problem, spurious modes
**Plain:** A false alternating high-low pattern in pressure that appears when speed and pressure share the same grid points and stop influencing their neighbours.
**Simple:** Pressure values on a grid flip high, low, high, low like a chessboard, yet the solver thinks all is fine.

### Rhie-Chow interpolation
**Meaning:** Face-velocity interpolation adding pressure diffusion to suppress checkerboarding on collocated grids.
**Usage:** "Rhie-Chow interpolation stabilised the collocated pressure-velocity coupling."
**Related:** checkerboard mode, collocated grid, pressure correction, SIMPLE algorithm
**Plain:** A way to compute flow speed at cell faces that adds a small pressure-based correction, preventing the false chessboard pattern when values share grid points.
**Simple:** Neighbours on a street compare notes across their fence, so no house can secretly differ wildly from the ones beside it.

### SIMPLE algorithm
**Meaning:** A predictor-corrector pressure-correction iteration for incompressible Navier-Stokes on collocated grids.
**Usage:** "SIMPLE iterations converged the steady cavity flow in a few hundred sweeps."
**Related:** Rhie-Chow interpolation, pressure correction, projection method, Navier-Stokes
**Plain:** A loop for steady flow without squishing: guess the speed field, compute a pressure correction, fix the speeds and pressure, and repeat until settled.
**Simple:** Adjusting garden hose taps: guess, see where water piles up, fix pressure, and repeat until flow is even.

### projection method (pressure projection)
**Meaning:** Splitting incompressible flow steps into a predictor and a pressure Poisson solve enforcing divergence-free velocity.
**Usage:** "The projection method's Poisson solve dominates the runtime."
**Related:** SIMPLE algorithm, Poisson equation, saddle-point problem, fractional step
**Plain:** Each step of an unsquishable-flow simulation first predicts speeds, then solves a pressure equation that corrects them so no fluid is created or destroyed anywhere.
**Simple:** A crowd squeezes into a hallway; an usher shifts people around so no spot ends up holding more people than fit.

### Poisson equation (discrete Poisson solver)
**Meaning:** An elliptic equation for a scalar potential, central to pressure projection and electrostatics.
**Usage:** "A multigrid Poisson solver replaced the FFT once boundaries got complex."
**Related:** projection method, elliptic PDE, multigrid method, FFT-based solver
**Plain:** An equation describing a smooth potential, like pressure or electric charge field, from its sources. Solving it is a core step in many flow and electric simulations.
**Simple:** A tent's fabric shape is set by where poles push up; find how high every spot sits.

### Helmholtz equation
**Meaning:** An elliptic/wave equation involving a Laplacian plus a reaction or frequency term.
**Usage:** "Implicit diffusion steps reduce to Helmholtz solves each stage."
**Related:** elliptic PDE, implicit scheme, preconditioner, shifted Laplacian
**Plain:** An equation that combines spreading behaviour with an extra frequency or reaction term, appearing in wave problems and in some time-stepping solves.
**Simple:** A trampoline with springs pulling each point back down: you find its resting shape when poked.

### convection-diffusion equation
**Meaning:** The model PDE combining transport and spreading, prototypical for scheme stability studies.
**Usage:** "Test every new scheme on the convection-diffusion equation first."
**Related:** Peclet number, upwind scheme, stability, SUPG
**Plain:** A model equation describing something carried along by a flow while also spreading out. It is the standard test case for checking new methods.
**Simple:** Dye dropped in a flowing river drifts downstream and slowly widens into a cloud.

### advection equation (linear transport)
**Meaning:** The PDE ∂u/∂t + a·∇u = 0 describing pure translation of a field along characteristics.
**Usage:** "Even the simple advection equation exposed dispersion in our scheme."
**Related:** characteristics, upwind scheme, CFL condition, numerical diffusion
**Plain:** An equation describing a pattern simply sliding along at a steady speed without changing shape.
**Simple:** A stadium crowd wave moves around the ring, the same shape, just shifting along.

### method of characteristics
**Meaning:** Tracing solution values along characteristic curves where PDEs behave like ODEs.
**Usage:** "Backtrace characteristics to seed the semi-Lagrangian advection step."
**Related:** advection equation, semi-Lagrangian scheme, characteristic speed
**Plain:** Solving certain equations by following special paths where the problem becomes simple, tracking values as they travel along those paths.
**Simple:** To know where a rubber duck in a stream started, trace the current backward from where it is now.

### semi-Lagrangian scheme
**Meaning:** Advecting by tracing points backward along trajectories and interpolating the old field.
**Usage:** "Semi-Lagrangian advection took large steps with only interpolation error."
**Related:** method of characteristics, interpolation, CFL condition, unconditional stability
**Plain:** To move a quantity along a flow, each grid point traces backward to where its fluid came from and reads the old value there by estimating between points.
**Simple:** To know today's smoke at your window, look where the wind came from an hour ago and check the smoke there.

### automatic differentiation (AD, autodiff)
**Meaning:** Computing exact derivatives of a program by applying the chain rule to its elementary operations, either in forward mode, efficient for few inputs, or reverse mode, efficient for few outputs and used as backpropagation in machine learning.
**Usage:** "Switch to reverse-mode AD; we have a thousand parameters and one loss."
**Related:** backpropagation, gradient, adjoint method (adjoint sensitivity), finite difference method (FDM)
**Plain:** A technique that lets a computer work out exactly how a calculation's result changes when its inputs change, by tracking each step.
**Simple:** Like tracing how much a cake's sweetness changes for each extra spoon of sugar, step by step through the recipe.

### Euler method (forward Euler, backward Euler)
**Meaning:** The simplest first-order time integrators for ODEs: forward (explicit) Euler steps using the current slope, while backward (implicit) Euler uses the slope at the new point, requiring a solve but staying stable for stiff problems.
**Usage:** "Forward Euler blows up at that step size; use backward Euler or a smaller dt."
**Related:** Runge-Kutta method, ODE solver, stiff equation, time step
**Plain:** The most basic way to simulate change over time: take the current rate of change, take a small step, repeat.
**Simple:** Walking in fog: check which way the slope goes, take one step that way, check again.

### FFT (fast Fourier transform)
**Meaning:** An algorithm family, such as Cooley-Tukey, that computes the discrete Fourier transform in O(n log n) instead of O(n²). It underlies spectral analysis, fast convolution, signal processing and spectral PDE solvers.
**Usage:** "Do the convolution with an FFT; the direct sum is quadratic."
**Related:** Fourier transform, convolution, spectral method, signal processing
**Plain:** A fast way for computers to break a signal, such as sound, into the different frequencies it contains.
**Simple:** Like instantly hearing which piano keys are pressed in a chord, instead of testing each key one at a time.

### Fourier transform (DFT, discrete Fourier transform)
**Meaning:** A transform that represents a signal as a sum of sinusoids, mapping it from the time or space domain to the frequency domain; the DFT is its version for finite sampled data. Many operations, such as convolution, become simpler there.
**Usage:** "Take the Fourier transform of the vibration data; the bearing fault shows up as a peak."
**Related:** FFT (fast Fourier transform), frequency domain, spectral method, convolution
**Plain:** A mathematical way to break any signal, like a sound wave, into a mix of simple waves of different frequencies.
**Simple:** Like a smoothie broken back into how much banana, berry and milk went into it.

### linear system (system of linear equations, Ax = b)
**Meaning:** A set of linear equations written as Ax = b, where A is a known matrix, b a known vector and x the unknown vector. Solved directly by factorizations such as LU or Cholesky, or iteratively for large sparse systems.
**Usage:** "Every implicit time step boils down to solving a big sparse linear system, so the solver dominates runtime."
**Related:** LU decomposition, Gaussian elimination, iterative solver, sparse matrix
**Plain:** A group of simple equations that must all be true at once, sharing the same unknown numbers. Solving it means finding values that satisfy every equation together.
**Simple:** Two apples and a pear cost 5, one apple and two pears cost 4: figuring out each fruit's price is solving a linear system.

### numerical analysis
**Meaning:** The branch of mathematics that designs and analyses algorithms for continuous problems such as equations, integrals and differential equations, focusing on approximation error, stability and convergence when computed with finite-precision arithmetic.
**Usage:** "Before you trust that integrator, do the numerical analysis: what's its error order and is it stable at this step size?"
**Related:** floating-point arithmetic, numerical stability, convergence, truncation error
**Plain:** The study of how computers can approximately solve math problems, and how big and how trustworthy the resulting errors are.
**Simple:** Like knowing how accurate a ruler is before measuring with it, so you know how far off your answer might be.

### numerical optimization (mathematical optimization)
**Meaning:** Finding the input values that minimize or maximize an objective function, possibly subject to constraints, using iterative methods such as gradient descent, Newton or quasi-Newton methods, or derivative-free search. Underpins model fitting, design and machine learning training.
**Usage:** "The fit isn't converging; switch the optimizer to L-BFGS and give it analytic gradients."
**Related:** gradient descent, objective function, convex optimization, least squares
**Plain:** Using a computer to search for the best settings, the ones that make a chosen score as small or as large as possible, often within some limits.
**Simple:** Adjusting oven temperature and baking time step by step until the cake comes out best, while never going above the oven's maximum.

### ordinary differential equation (ODE)
**Meaning:** An equation relating a function of one independent variable, usually time, to its derivatives. Most ODEs are solved numerically by time-stepping integrators such as Runge-Kutta, given initial or boundary conditions.
**Usage:** "The reaction kinetics are just a system of stiff ODEs, so use an implicit solver."
**Related:** Runge-Kutta method, initial value problem, partial differential equation (PDE), time stepping
**Plain:** An equation describing how something changes over time based on its current state. Solving it predicts how it will behave next.
**Simple:** Knowing how fast a cup of coffee cools at each temperature lets you predict its temperature ten minutes from now.

### partial differential equation (PDE)
**Meaning:** An equation involving partial derivatives of a function of several variables, such as space and time. PDEs model heat, waves, fluids and fields, and are usually solved numerically by discretizing with finite difference, finite element or finite volume methods.
**Usage:** "The heat equation is the simplest PDE we have; start there before tackling the full flow model."
**Related:** ordinary differential equation (ODE), finite element method, finite difference method, discretization
**Plain:** An equation describing how something changes across both space and time at once, like heat spreading through a metal plate.
**Simple:** Predicting how warmth spreads from a hot spot across a frying pan, minute by minute and point by point.

### root finding (bisection method, secant method)
**Meaning:** Numerically finding values x where f(x) = 0. Bracketing methods like bisection are slow but guaranteed; Newton's and secant methods converge much faster near a root but can diverge from a poor starting guess.
**Usage:** "Newton blew up on that starting point, so bracket the root with bisection first and then switch."
**Related:** Newton method (Newton-Raphson), convergence, numerical analysis, numerical optimization (mathematical optimization)
**Plain:** Finding the input that makes a formula come out exactly zero, by guessing and narrowing in step by step.
**Simple:** Guessing a number between 1 and 100 with "higher" or "lower" hints, halving the range each time until you hit it.

### scientific computing (computational science)
**Meaning:** The use of numerical algorithms, software and high-performance computers to model, simulate and analyse scientific and engineering problems, combining applied mathematics, computer science and domain knowledge.
**Usage:** "Our scientific computing stack is mostly Fortran solvers with Python on top for setup and plotting."
**Related:** numerical analysis, high-performance computing (HPC), simulation, numerical methods
**Plain:** Using computers to solve science and engineering problems, such as predicting weather or testing a bridge design, by running calculations and simulations.
**Simple:** Instead of building a hundred test aircraft wings, engineers simulate the airflow on a computer and only build the best one.

### computer algebra system (CAS, SymPy, Mathematica)
**Meaning:** Software that manipulates mathematical expressions symbolically: simplifying, differentiating, integrating and solving equations exactly. It is often used to derive formulas or generate code for numerical kernels.
**Usage:** "Derive the Jacobian in SymPy and generate the C code instead of doing it by hand."
**Related:** symbolic differentiation, automatic differentiation (AD, autodiff), code generation, Jacobian
**Plain:** A program that does algebra with letters and formulas, not just numbers, like solving and simplifying equations exactly.
**Simple:** Like a tutor who rearranges 'x + 2 = 5' into 'x = 3' instead of just guessing numbers.

### constrained optimization (Lagrange multipliers, KKT conditions)
**Meaning:** Minimizing an objective subject to equality or inequality constraints. Lagrange multipliers turn equality constraints into stationarity conditions, and the Karush-Kuhn-Tucker (KKT) conditions generalize them to inequalities for optimality checks.
**Usage:** "The solver reports a small KKT residual, so the constrained optimum is converged."
**Related:** convex optimization, quadratic programming (QP), linear programming (LP, simplex method), interior-point method
**Plain:** Finding the best answer while obeying rules, such as the cheapest design that is still strong enough.
**Simple:** Planning the tastiest meal you can make without going over a fixed grocery budget.

### convex optimization
**Meaning:** Minimizing a convex function over a convex set, where any local minimum is global. This makes problems like least squares, LP, QP and SDP reliably solvable with efficient algorithms such as interior-point methods.
**Usage:** "If we can reformulate it as convex, CVXPY will give a certified global optimum."
**Related:** linear programming (LP, simplex method), quadratic programming (QP), constrained optimization (Lagrange multipliers, KKT conditions), Gradient descent (SGD)
**Plain:** A kind of optimization problem shaped so there is only one best answer, which makes it reliably solvable by computer.
**Simple:** Like finding the lowest point of a single smooth bowl: walk downhill and you always reach it.

### convolution (discrete convolution)
**Meaning:** An operation that slides a kernel over a signal or array, computing weighted sums of neighboring values at each position. It underlies filtering and smoothing, and large convolutions are computed via FFT for O(n log n) cost.
**Usage:** "Convolve with a Gaussian kernel to smooth the noise, and use FFT convolution for the big kernels."
**Related:** FFT (fast Fourier transform), stencil (finite difference stencil), convolutional layer (convolution, kernel, stride), filter
**Plain:** Sliding a small pattern of weights across data and, at each spot, mixing nearby values to blur, sharpen or detect features.
**Simple:** Like a moving average of daily temperatures, where each day's value blends with its neighbors to smooth the chart.

### Crank-Nicolson method
**Meaning:** An implicit time-stepping scheme that averages explicit and implicit evaluations, equivalent to the trapezoidal rule. It is second-order accurate and unconditionally stable for diffusion problems but can produce oscillations with large steps.
**Usage:** "Crank-Nicolson lets us take big time steps, but add a few implicit Euler steps to damp the startup wiggles."
**Related:** heat equation (diffusion equation), explicit vs implicit time stepping, stiffness (stiff ODE/PDE), time stepping
**Plain:** A way to advance a simulation in time that averages 'now' and 'next' to stay accurate and stable even with large steps.
**Simple:** Like estimating a trip's distance by averaging your speed at the start and end of each hour.

### curve fitting (nonlinear least squares, Levenberg-Marquardt)
**Meaning:** Estimating a model's parameters so it best matches data, usually by minimizing the sum of squared residuals. Levenberg-Marquardt is the standard nonlinear least-squares algorithm, blending Gauss-Newton with gradient descent.
**Usage:** "The fit only converged once we gave Levenberg-Marquardt sensible starting parameters."
**Related:** least-squares problem (linear least squares), Newton method (Newton-Raphson), Gradient descent (SGD), regression
**Plain:** Adjusting a formula's settings until its curve passes as close as possible to measured data points.
**Simple:** Like bending a flexible ruler until it lines up as closely as possible with dots on graph paper.

### Delaunay triangulation / Voronoi diagram
**Meaning:** Dual computational-geometry structures over a point set. A Voronoi diagram partitions space into regions closest to each point; the Delaunay triangulation connects neighboring points so no point lies inside any triangle's circumcircle, avoiding thin triangles in meshing.
**Usage:** "Generate the mesh with a constrained Delaunay triangulation so the triangles stay well-shaped."
**Related:** mesh / grid, k-d tree (k-dimensional tree), convex hull, mesh quality (aspect ratio, skewness)
**Plain:** Two related ways to organize scattered points: splitting space into zones nearest each point, and joining neighbors into well-shaped triangles.
**Simple:** Like mapping which fire station is closest to each house, then drawing roads between neighboring stations.

### quasi-Newton methods (BFGS, L-BFGS)
**Meaning:** Gradient-based optimizers that build an approximation of the Hessian from successive gradient differences instead of computing it. L-BFGS stores only a few recent vector pairs, making it practical for problems with millions of variables.
**Usage:** "Swap plain gradient descent for L-BFGS; it converges in a fraction of the iterations."
**Related:** Newton method (Newton-Raphson), Gradient descent (SGD), Hessian, line search / damping
**Plain:** Optimization methods that learn the shape of the problem from previous steps, so each new step heads more directly to the best answer.
**Simple:** Like a hiker who notices how the slope changed on past steps and adjusts stride to reach the valley faster.

### heat equation (diffusion equation)
**Meaning:** The parabolic PDE u_t = α∇²u describing how heat or a concentration spreads and smooths over time. It is the standard test problem for time-stepping schemes and their stability limits.
**Usage:** "Explicit Euler blows up on the heat equation unless dt stays under dx² over 2α."
**Related:** Crank-Nicolson method, Laplace equation, finite difference method (FDM), elliptic / parabolic / hyperbolic PDE (PDE classification)
**Plain:** An equation describing how heat or any spreading substance evens out over time, from hot spots toward cooler areas.
**Simple:** Like a drop of ink in still water slowly spreading until the whole glass is evenly tinted.

### initial value problem / boundary value problem (IVP, BVP)
**Meaning:** Two classes of differential equation problems: an IVP fixes the solution's state at a starting time and marches forward; a BVP fixes conditions at both ends or on the domain boundary, requiring shooting, collocation or global solves.
**Usage:** "This isn't an IVP, both ends are pinned, so solve_bvp, not solve_ivp."
**Related:** ODE solver (ode45, solve_ivp), boundary conditions (BCs), shooting method, Runge-Kutta method (RK)
**Plain:** Two kinds of change-over-time puzzles: one starts from a known beginning, the other must match known conditions at both ends.
**Simple:** Throwing a ball from a known spot and speed, versus figuring out how to throw it so it lands in a cup.

### Jacobi / Gauss-Seidel / SOR iterations (stationary iterative methods)
**Meaning:** Classical iterative linear solvers that update each unknown from its equation using current neighbor values. Jacobi uses old values, Gauss-Seidel uses the newest ones, and SOR over-relaxes Gauss-Seidel; today they mostly serve as multigrid smoothers.
**Usage:** "Use a couple of Gauss-Seidel sweeps as the smoother, not as the solver."
**Related:** diagonal dominance (diagonally dominant matrix), smoother (multigrid smoother), multigrid method, preconditioner
**Plain:** Simple repeated methods that solve big equation systems by improving each unknown a little at a time until the answers stop changing.
**Simple:** Like neighbors each adjusting their thermostat toward the average of the houses around them until the street settles.

### linear programming (LP, simplex method)
**Meaning:** Optimizing a linear objective subject to linear equality and inequality constraints. Solved by the simplex method, which walks along vertices of the feasible region, or by interior-point methods for large problems.
**Usage:** "The scheduling model is just an LP, so a simplex solver handles it in milliseconds."
**Related:** mixed-integer programming (MIP, MILP), convex optimization, constrained optimization (Lagrange multipliers, KKT conditions), quadratic programming (QP)
**Plain:** Finding the best plan when goals and limits are simple straight-line formulas, such as maximizing profit under resource limits.
**Simple:** Deciding how many cakes and cookies to bake to earn the most, given limited flour, sugar and oven time.

### MATLAB
**Meaning:** A commercial numerical computing environment and language built around matrices, with toolboxes for signal processing, control, optimization and more. Popular in engineering and research; GNU Octave is a largely compatible open-source alternative.
**Usage:** "The prototype is in MATLAB; we're porting the core loop to C++ for production."
**Related:** Julia (programming language), NumPy (ndarray), Fortran, ODE solver (ode45, solve_ivp)
**Plain:** A paid software program and language widely used by engineers and scientists to do math, analyze data and draw charts.
**Simple:** Like a scientific calculator scaled up into a whole workshop with tools for nearly every math job.

### mesh quality (aspect ratio, skewness)
**Meaning:** Metrics describing how well-shaped mesh elements are, such as aspect ratio, skewness, orthogonality and Jacobian ratio. Poor-quality elements degrade accuracy, slow convergence or make solvers fail.
**Usage:** "The divergence is coming from a few highly skewed cells near the inlet; fix the mesh quality first."
**Related:** mesh / grid, Delaunay triangulation / Voronoi diagram, adaptive mesh refinement (AMR), condition number
**Plain:** Measures of how neatly the small shapes in a simulation grid are formed. Stretched or squashed shapes make results less reliable.
**Simple:** Like tiling a floor: square tiles lie flat, but slivers and wedges leave bumps and gaps.

### Monte Carlo integration
**Meaning:** Estimating an integral by averaging the integrand at random sample points. Its error falls as 1/√N regardless of dimension, making it the method of choice for high-dimensional integrals; importance sampling reduces variance.
**Usage:** "In 20 dimensions quadrature is hopeless; Monte Carlo integration with importance sampling is the only option."
**Related:** Monte Carlo simulation, importance sampling (variance reduction), quadrature (numerical integration), pseudo-random number generator (PRNG)
**Plain:** Estimating a total area or volume by checking many random points and seeing what fraction land inside.
**Simple:** Like guessing a pond's size by tossing pebbles randomly over a field and counting how many splash.

### numerical differentiation (finite-difference derivative)
**Meaning:** Approximating derivatives from function values at nearby points, e.g. (f(x+h) − f(x−h)) / 2h. Too large a step adds truncation error and too small amplifies round-off, so the step size must be chosen carefully.
**Usage:** "The finite-difference gradient is noisy because h is too small; switch to automatic differentiation."
**Related:** finite difference method (FDM), automatic differentiation (AD, autodiff), truncation error, round-off error
**Plain:** Estimating how fast something changes by comparing its values at two points very close together.
**Simple:** Estimating your speed by noting the odometer one second apart.

### ODE solver (ode45, solve_ivp)
**Meaning:** A library routine that integrates ordinary differential equations over time, typically with adaptive step-size control from embedded error estimates. MATLAB's ode45 and SciPy's solve_ivp are common examples, with separate methods for stiff problems.
**Usage:** "solve_ivp with RK45 crawls here; the system is stiff, so switch to the BDF method."
**Related:** Runge-Kutta method (RK), embedded Runge-Kutta (error estimation), stiffness (stiff ODE/PDE), initial value problem / boundary value problem (IVP, BVP)
**Plain:** Ready-made software that predicts how a system changes over time from its rules, choosing its own step sizes for accuracy.
**Simple:** Like a satnav that takes small steps on twisty roads and long strides on straight highways.

### periodic boundary conditions (PBC)
**Meaning:** Boundary conditions that wrap the simulation domain so anything leaving one side re-enters from the opposite side, mimicking an infinite repeating system. Common in molecular dynamics and turbulence simulations.
**Usage:** "Use periodic boundary conditions in x so the channel behaves as if it were infinitely long."
**Related:** boundary conditions (BCs), molecular dynamics (MD), spectral method, halo exchange (ghost-cell exchange)
**Plain:** A simulation setting where the edges connect, so something leaving one side comes back in on the opposite side.
**Simple:** Like old arcade games where the ship flies off the right edge and reappears on the left.

### Nyquist-Shannon sampling theorem (Nyquist frequency)
**Meaning:** A band-limited signal can be perfectly reconstructed if sampled at more than twice its highest frequency. Half the sampling rate is the Nyquist frequency; content above it aliases into lower frequencies.
**Usage:** "We sample at 1 kHz, so anything above 500 Hz must be filtered out before the ADC."
**Related:** aliasing (spectral aliasing), FFT (fast Fourier transform), anti-aliasing filter, spectral leakage
**Plain:** To capture a signal faithfully, you must measure it more than twice as often as its fastest wiggle, or it gets distorted.
**Simple:** Like filming a spinning wheel too slowly so it appears to turn backwards on video.

### shape functions (FEM basis functions)
**Meaning:** Element-local polynomial functions used in the finite element method to interpolate the solution from nodal values inside each element. Their order and type, such as linear or quadratic Lagrange, set accuracy and degrees of freedom.
**Usage:** "Switching from linear to quadratic shape functions fixed the locking in the bending test."
**Related:** finite element method (FEM), stiffness matrix / mass matrix (FEM system matrices), Gaussian quadrature (Gauss-Legendre), mesh / grid
**Plain:** Simple formulas used inside each small piece of a simulation grid to fill in values between its corner points.
**Simple:** Like estimating the temperature in the middle of a room by blending readings from thermometers in each corner.

### spline interpolation (cubic spline)
**Meaning:** Interpolation with piecewise polynomials joined smoothly at data points; cubic splines match values plus first and second derivatives at each knot. It avoids the wild oscillations of a single high-degree polynomial.
**Usage:** "Resample the lookup table with a cubic spline instead of a degree-15 polynomial."
**Related:** interpolation, B-spline, Runge's phenomenon, curve fitting (nonlinear least squares, Levenberg-Marquardt)
**Plain:** Drawing a smooth curve through data points by joining small, gently bending pieces so there are no sharp corners.
**Simple:** Like the bendy ruler draftsmen pinned at a few dots to trace a smooth curve between them.

### stiffness matrix / mass matrix (FEM system matrices)
**Meaning:** Global matrices assembled from element contributions in the finite element method. The stiffness matrix relates nodal displacements to forces or encodes the diffusion operator; the mass matrix weights time-derivative or inertia terms.
**Usage:** "Assemble the stiffness and mass matrices once and reuse them for the modal analysis."
**Related:** finite element method (FEM), shape functions (FEM basis functions), symmetric positive definite matrix (SPD), eigenvalue / modal analysis (frequency response)
**Plain:** Big tables built in engineering simulations: one describes how stiff a structure is, the other how its weight is spread out.
**Simple:** Like a spring catalog and a weight chart for every joint of a bridge model.

### Taylor series (Taylor expansion)
**Meaning:** A representation of a smooth function near a point as a polynomial in derivatives at that point. Truncated expansions derive finite-difference formulas and are the basis for analyzing truncation error and convergence order.
**Usage:** "Expand both neighbors in a Taylor series and the second-order error term cancels."
**Related:** truncation error, numerical differentiation (finite-difference derivative), Newton method (Newton-Raphson), convergence order
**Plain:** A way to approximate a complicated curve near one spot using a simple formula built from how it changes at that spot.
**Simple:** Like predicting where a car will be in a second from its current position, speed and acceleration.

### trapezoidal rule / Simpson's rule
**Meaning:** Basic Newton-Cotes quadrature rules for definite integrals. The trapezoidal rule approximates the function with straight segments (second order); Simpson's rule uses parabolas through point triples (fourth order).
**Usage:** "For smooth tabulated data, composite Simpson's rule is plenty accurate."
**Related:** quadrature (numerical integration), Gaussian quadrature (Gauss-Legendre), Crank-Nicolson method, Monte Carlo integration
**Plain:** Simple ways to estimate the area under a curve by splitting it into strips shaped like trapezoids or gentle arches.
**Simple:** Like estimating a garden's area by dividing it into strips and measuring each strip's ends.

### wave equation
**Meaning:** The hyperbolic PDE u_tt = c²∇²u describing waves traveling at speed c, such as sound, vibrations and electromagnetics. Explicit solvers must satisfy the CFL condition, and grid dispersion is a key accuracy concern.
**Usage:** "Keep the time step under the CFL limit or the wave equation solver explodes."
**Related:** CFL condition (Courant-Friedrichs-Lewy), elliptic / parabolic / hyperbolic PDE (PDE classification), heat equation (diffusion equation), finite difference method (FDM)
**Plain:** An equation describing how waves, like sound or ripples, move through a material at a certain speed.
**Simple:** Like ripples spreading from a stone dropped in a pond.

### Adams-Bashforth / Adams-Moulton methods (linear multistep methods)
**Meaning:** ODE integrators that reuse several previous steps to reach high order cheaply. Adams-Bashforth formulas are explicit, Adams-Moulton are implicit, and they are often paired as predictor and corrector.
**Usage:** "AB2 needs just one function evaluation per step, but you need a Runge-Kutta step to start it."
**Related:** Runge-Kutta method (RK), ODE solver (ode45, solve_ivp), predictor-corrector method, stiffness (stiff ODE/PDE)
**Plain:** Methods for predicting how a system changes over time that use the last few steps, not just the latest one, to guess the next.
**Simple:** Like predicting tomorrow's sales from the trend of the last three days rather than only today.

### boundary element method (BEM)
**Meaning:** A numerical method that reformulates certain PDEs as boundary integral equations, so only the domain's surface is discretized. Well suited to infinite domains in acoustics and electrostatics, but it produces dense matrices.
**Usage:** "For exterior acoustics we use BEM, since meshing the surrounding air is impossible."
**Related:** finite element method (FEM), fast multipole method (FMM), Laplace equation, mesh / grid
**Plain:** A simulation method that only needs to divide up an object's outer surface, not its whole inside, to compute things like sound or electric fields.
**Simple:** Like describing a balloon by its skin alone, without measuring the air inside.

### Brent's method (root finding)
**Meaning:** A robust one-dimensional root-finding algorithm that combines bisection with secant and inverse quadratic interpolation. It keeps a bracketing interval, so it always converges while usually being nearly as fast as interpolation.
**Usage:** "Bracket the root and call brentq; it won't diverge like Newton does here."
**Related:** root finding (bisection method, secant method), Newton method (Newton-Raphson), interpolation, convergence tolerance (stopping criterion)
**Plain:** A dependable method for finding where a formula equals zero, mixing a safe halving approach with faster clever guesses.
**Simple:** Like hunting for a lost item by halving the search area, but jumping straight to a likely spot when you spot a clue.

### Chebyshev polynomials (Chebyshev nodes)
**Meaning:** A family of orthogonal polynomials on [−1, 1] with minimal maximum deviation. Interpolating at their nodes, clustered toward the interval ends, avoids Runge's phenomenon and gives near-optimal polynomial approximation.
**Usage:** "Sample at Chebyshev nodes instead of equispaced points and the interpolant stops oscillating."
**Related:** Runge's phenomenon, spectral method, spline interpolation (cubic spline), Gaussian quadrature (Gauss-Legendre)
**Plain:** A special family of formulas, and matching sample points bunched near the edges, used to approximate curves accurately without wiggles.
**Simple:** Like placing more fence posts near the ends of a rope bridge where it sways most.

### discontinuous Galerkin method (DG)
**Meaning:** A finite element variant using polynomial bases that may jump between elements, coupled by numerical fluxes across element faces. It combines high order with local conservation and suits hyperbolic problems and parallel computing.
**Usage:** "DG keeps the shocks crisp and each element's work stays local, so it scales well on GPUs."
**Related:** finite element method (FEM), finite volume method (FVM), spectral element method (SEM), numerical flux
**Plain:** A simulation method where each small piece of the grid gets its own formula, and neighbors trade information only across shared edges.
**Simple:** Like each country setting its own prices, with border rules deciding how goods cross between them.

### elliptic / parabolic / hyperbolic PDE (PDE classification)
**Meaning:** Classification of second-order partial differential equations by their coefficients. Elliptic equations describe steady states, parabolic ones diffusion-like evolution, and hyperbolic ones wave propagation; the type guides boundary conditions and numerical methods.
**Usage:** "It's hyperbolic, so use an upwind scheme rather than the central differences we use for the elliptic part."
**Related:** Laplace equation, heat equation (diffusion equation), wave equation, boundary conditions (BCs)
**Plain:** Three families of equations used in simulations: ones describing settled situations, spreading over time, or traveling waves.
**Simple:** A calm lake's level, a spreading coffee stain, and ripples from a stone.

### Gaussian quadrature (Gauss-Legendre)
**Meaning:** A numerical integration rule that chooses both sample points and weights optimally, so n points integrate polynomials up to degree 2n−1 exactly. Gauss-Legendre is the standard form used inside finite elements.
**Usage:** "Two Gauss points per direction integrate the bilinear element exactly."
**Related:** quadrature (numerical integration), trapezoidal rule / Simpson's rule, shape functions (FEM basis functions), Chebyshev polynomials (Chebyshev nodes)
**Plain:** A clever way to estimate the area under a curve by checking only a few carefully chosen points with specific weights.
**Simple:** Like a taste tester who knows exactly which spoonfuls to sample to judge the whole pot.

### Horner's method (Horner's scheme)
**Meaning:** Evaluating a polynomial by nested multiplication, a0 + x(a1 + x(a2 + …)), using n multiplications and n additions. It is faster and usually more accurate than computing powers separately and maps well to fused multiply-add.
**Usage:** "Rewrite the polynomial in Horner form so it compiles to a chain of FMAs."
**Related:** fused multiply-add (FMA), Taylor series (Taylor expansion), round-off error, Chebyshev polynomials (Chebyshev nodes)
**Plain:** A shortcut for calculating long formulas with powers of a number by nesting the steps, using fewer and safer operations.
**Simple:** Like reading a number digit by digit, multiplying by ten each time, instead of working out each place value separately.

### isogeometric analysis (IGA)
**Meaning:** A finite element approach that uses the spline bases from CAD geometry, such as NURBS, directly as the analysis basis. It keeps the exact geometry and gives smooth, high-order solutions without separate mesh generation.
**Usage:** "With IGA we analyze the NURBS surface directly instead of meshing it with facets."
**Related:** finite element method (FEM), B-spline, NURBS, shape functions (FEM basis functions)
**Plain:** An engineering simulation method that uses the same smooth curves designers draw in CAD, so the shape doesn't have to be re-approximated.
**Simple:** Like testing a model car built from the designer's own blueprint curves, not from a blocky copy.

### Laplace equation
**Meaning:** The elliptic PDE ∇²u = 0, the source-free case of the Poisson equation, describing steady-state potentials, temperatures and ideal flows. Its solutions are smooth harmonic functions, and fast solvers such as multigrid and FFT methods target it.
**Usage:** "Away from the charges the potential satisfies the Laplace equation, so a boundary element solver works well."
**Related:** Poisson equation (discrete Poisson solver), elliptic / parabolic / hyperbolic PDE (PDE classification), multigrid method, boundary element method (BEM)
**Plain:** An equation describing settled situations, such as the final temperature across a metal plate whose edges are held fixed.
**Simple:** Like a stretched rubber sheet pinned at its edges, settling into the smoothest possible shape.

### mixed-integer programming (MIP, MILP)
**Meaning:** Optimization where some variables must take integer values, typically with a linear objective and constraints (MILP). It models yes/no decisions and is solved with branch-and-bound and cutting planes; it is NP-hard in general.
**Usage:** "Facility selection is binary, so this has to be a MILP, not a plain LP."
**Related:** linear programming (LP, simplex method), branch and bound, constrained optimization (Lagrange multipliers, KKT conditions), convex optimization
**Plain:** Optimization where some choices must be whole numbers or yes/no decisions, like how many trucks to buy, which makes it much harder.
**Simple:** Planning a party where you can't buy half a pizza, so you must pick whole pizzas to feed everyone cheaply.

### Nelder-Mead method (downhill simplex)
**Meaning:** A derivative-free optimization algorithm that moves a simplex of n+1 points through reflection, expansion and contraction toward a minimum. Useful for noisy or non-smooth low-dimensional problems, but it can stall and scales poorly.
**Usage:** "The objective calls a black-box simulator with no gradients, so start with Nelder-Mead."
**Related:** quasi-Newton methods (BFGS, L-BFGS), Bayesian optimization, Gradient descent (SGD), curve fitting (nonlinear least squares, Levenberg-Marquardt)
**Plain:** A method that finds the best settings without needing slope information, by moving a small group of trial points downhill.
**Simple:** Like three friends searching a dark valley: the one standing highest keeps jumping past the others to lower ground.

### quadratic programming (QP)
**Meaning:** Optimization of a quadratic objective subject to linear constraints. Convex QPs are solved efficiently by active-set or interior-point methods and appear in model predictive control, portfolio optimization and support vector machines.
**Usage:** "The MPC step is a small convex QP solved every control cycle."
**Related:** convex optimization, linear programming (LP, simplex method), constrained optimization (Lagrange multipliers, KKT conditions), Model Predictive Control (MPC)
**Plain:** Finding the best choice when the cost grows like a curved bowl and the limits are simple straight-line rules.
**Simple:** Picking a smooth driving speed that saves fuel while staying under the limit and arriving on time.

### Robin boundary condition (mixed boundary condition)
**Meaning:** A boundary condition specifying a linear combination of the solution value and its normal derivative, for example modeling convective heat transfer at a surface. It sits between Dirichlet and Neumann conditions.
**Usage:** "Model the cooled wall with a Robin condition using the heat transfer coefficient."
**Related:** boundary conditions (BCs), Dirichlet boundary condition, Neumann boundary condition, heat equation (diffusion equation)
**Plain:** A rule at the edge of a simulation that links the value there to how fast it is flowing out, like heat escaping a wall into air.
**Simple:** Like a window that loses more heat the warmer the room gets.

### Runge's phenomenon
**Meaning:** The large oscillations near interval ends when interpolating a smooth function with a high-degree polynomial at equally spaced points. It is avoided with Chebyshev nodes or piecewise methods like splines.
**Usage:** "That's Runge's phenomenon; use a spline or Chebyshev nodes instead of one big polynomial."
**Related:** Chebyshev polynomials (Chebyshev nodes), spline interpolation (cubic spline), interpolation, overfitting
**Plain:** When forcing one complicated curve through many evenly spaced points makes it swing wildly near the ends.
**Simple:** Like a rope pulled through many evenly spaced rings that whips around near the ends.

### spectral element method (SEM)
**Meaning:** A high-order finite element method using spectral polynomial bases, often Lagrange polynomials at Gauss-Lobatto-Legendre points, inside each element. It combines geometric flexibility with very fast convergence for smooth solutions.
**Usage:** "The turbulence code uses spectral elements at order 7 for low numerical dissipation."
**Related:** spectral method, finite element method (FEM), discontinuous Galerkin method (DG), Gaussian quadrature (Gauss-Legendre)
**Plain:** A simulation method that splits space into chunks and uses very precise formulas inside each, giving high accuracy for smooth problems.
**Simple:** Like a mosaic made of a few large, finely painted tiles instead of many plain small ones.

### spectral leakage
**Meaning:** Smearing of a signal's energy into neighboring FFT frequency bins when the sampled window doesn't contain a whole number of periods. Window functions such as Hann reduce it at the cost of resolution.
**Usage:** "Those sidelobes are spectral leakage; apply a Hann window before the FFT."
**Related:** FFT (fast Fourier transform), Nyquist-Shannon sampling theorem (Nyquist frequency), aliasing (spectral aliasing), FFTW / cuFFT (FFT libraries)
**Plain:** When a frequency analysis shows a single tone spread over nearby frequencies because the recording was cut off mid-cycle.
**Simple:** Like a photo of one bright light that shows a blurry glow around it because of how the picture was cropped.

### stochastic differential equation (SDE, Euler-Maruyama)
**Meaning:** A differential equation with a random noise term, typically driven by Brownian motion, modeling systems like asset prices or particle diffusion. Euler-Maruyama is the simplest integration scheme, adding scaled Gaussian increments each step.
**Usage:** "Run 10,000 Euler-Maruyama paths of the SDE and average the payoff."
**Related:** ODE solver (ode45, solve_ivp), Monte Carlo simulation, pseudo-random number generator (PRNG), Brownian motion
**Plain:** An equation describing something that changes over time with built-in randomness, like a stock price wiggling unpredictably.
**Simple:** Like a leaf drifting downstream: the current pushes it steadily while gusts nudge it randomly.

### wavelet transform
**Meaning:** A transform that decomposes a signal into scaled and shifted copies of a short wavelet, giving joint time and frequency information. It is used for multi-resolution analysis, denoising and compression.
**Usage:** "The burst is short, so a wavelet transform localizes it far better than an FFT."
**Related:** FFT (fast Fourier transform), spectral method, compression, a-trous filter (edge-avoiding wavelet filter)
**Plain:** A way of analyzing a signal that shows both which frequencies are present and when they happen, at several levels of detail.
**Simple:** Like sheet music, which shows which notes play and exactly when, instead of just listing all the notes used.

### differential-algebraic equation (DAE)
**Meaning:** A system that mixes differential equations with algebraic constraints that must hold at every moment, as in circuits, multibody mechanics and chemical processes. Many need implicit solvers, consistent starting values and sometimes index reduction.
**Usage:** "The pendulum in Cartesian coordinates is a DAE, so an ordinary explicit solver drifts off the rod."
**Related:** ordinary differential equation, BDF, constrained optimization, SUNDIALS
**Plain:** Equations that describe change over time, combined with rules that must be fulfilled at every moment.
**Simple:** A train moves according to its engine, but it must also stay on the rails every second.

### event detection (zero-crossing detection)
**Meaning:** Finding the exact time during an ODE integration when a condition is met, such as a ball touching the ground, by locating the sign change of a function. The solver can then stop or change the state there.
**Usage:** "Add event detection for the bounce, otherwise the ball sinks into the floor for one step."
**Related:** ODE solver, root finding, dense output, adaptive time stepping
**Plain:** The simulation finds the precise moment something happens, not just the nearest calculation step.
**Simple:** A photo finish that shows exactly when the runner crossed the line, not just between which two pictures.

### dense output (continuous extension)
**Meaning:** An interpolant supplied by an ODE solver that gives accurate values between its steps. Results can be sampled at any time without forcing the solver to take smaller steps.
**Usage:** "Use dense output for the plot instead of setting a tiny maximum step."
**Related:** ODE solver, adaptive time stepping, event detection, spline interpolation
**Plain:** The solver can report good values for any moment, even between the points it actually calculated.
**Simple:** A smooth line through a hiker's logged points tells you roughly where they were at noon.

### shooting method (multiple shooting)
**Meaning:** Solving a boundary value problem by guessing the missing initial values, integrating to the other end and correcting the guess until the end condition fits. Multiple shooting splits the interval to make it less sensitive.
**Usage:** "Single shooting blows up on this orbit transfer, use multiple shooting with ten segments."
**Related:** initial value problem / boundary value problem, root finding, ODE solver, Newton method
**Plain:** You guess how to start, see where you end up and correct the start until you hit the target.
**Simple:** Throwing a paper ball at a bin and adjusting the angle after every miss.

### IMEX method (implicit-explicit time stepping)
**Meaning:** A time integration scheme that treats the stiff part of an equation implicitly and the rest explicitly. It allows larger steps than a fully explicit method and often avoids solving a full nonlinear system.
**Usage:** "Diffusion goes implicit and advection explicit, a classic IMEX method."
**Related:** explicit vs implicit time stepping, stiffness, splitting methods, Runge-Kutta method
**Plain:** The difficult part of a calculation is handled with a careful, costly method, and the easy part with a quick one.
**Simple:** You hand-wash the silk shirt and throw everything else in the machine.

### strong stability preserving method (SSP, SSP Runge-Kutta)
**Meaning:** A time integrator that keeps the nonlinear stability properties of simple forward Euler steps, such as not creating new oscillations near shocks. The standard partner for TVD and WENO schemes.
**Usage:** "Use a third-order SSP Runge-Kutta with the limiter, the classic scheme overshoots at the shock."
**Related:** total variation diminishing, WENO scheme, Runge-Kutta method, shock capturing
**Plain:** A way of stepping through time that doesn't add false wiggles near sudden jumps.
**Simple:** Copying a drawing in several passes without ever adding a line that wasn't there.

### WENO scheme (weighted essentially non-oscillatory)
**Meaning:** A high-order reconstruction that blends several candidate stencils and gives those crossing a discontinuity almost no weight. It stays accurate in smooth regions without strong oscillations at shocks, at a higher cost per cell.
**Usage:** "Fifth-order WENO keeps the vortices that our second-order scheme smears out."
**Related:** flux limiter, shock capturing, MUSCL scheme, stencil
**Plain:** A precise method that automatically avoids looking across sudden jumps, where the result would go wrong.
**Simple:** Asking several witnesses and mostly ignoring those whose view was blocked by a wall.

### MUSCL scheme (slope reconstruction)
**Meaning:** A finite volume technique that raises accuracy to second order by replacing the constant value in each cell with a limited linear slope before fluxes are computed. The limiter prevents overshoots near jumps.
**Usage:** "Switch from first-order upwind to MUSCL, the contact surface is too smeared."
**Related:** finite volume method, flux limiter, Godunov scheme / Riemann solver, WENO scheme
**Plain:** Each small cell gets a slope instead of one flat value, so the picture becomes sharper without many more cells.
**Simple:** Replacing stair steps with short ramps gives a truer picture of the hill.

### material point method (MPM)
**Meaning:** A simulation method in which particles carry mass, velocity and deformation, while forces are computed on a temporary background grid each step. It handles snow, sand, mud and large deformation without tangled meshes.
**Usage:** "The mesh tangles in the landslide case, try the material point method."
**Related:** particle-in-cell (PIC) method, mesh-free / meshless method, smoothed-particle hydrodynamics, constitutive model
**Plain:** The material is made of many small points that briefly meet on a grid to work out the forces. It is good for snow and sand.
**Simple:** Dancers remember their own moves, but line up on floor tiles each beat to see who bumps whom.

### domain decomposition solver (Schwarz method, FETI)
**Meaning:** A solver or preconditioner that splits a problem into subdomains, solves them in parallel and iterates until the interfaces agree. A small coarse problem is usually needed to stay efficient with many subdomains.
**Usage:** "Iterations grow with the core count because our Schwarz method has no coarse level."
**Related:** domain decomposition, preconditioner, Schur complement, algebraic multigrid
**Plain:** A large problem is cut into regions that are solved separately. The regions then compare their borders and correct themselves until everything fits.
**Simple:** Neighbors each paint their stretch of a long mural and keep adjusting the edges until they match.

### MINRES (minimal residual method)
**Meaning:** A Krylov solver for symmetric systems that may be indefinite, where conjugate gradients can fail. It minimizes the residual with short recurrences, so memory use stays constant.
**Usage:** "The Stokes system is symmetric but indefinite, so take MINRES instead of CG."
**Related:** Krylov subspace method, conjugate gradient method, GMRES, saddle-point problem
**Plain:** A step-by-step method for a certain kind of large equation system that a more common method can't handle reliably.
**Simple:** A mountain bike for the stretch of road where the faster racing bike would slip.

### Anderson acceleration (Anderson mixing)
**Meaning:** A way to speed up fixed-point iterations by combining several previous iterates so that their combined residual is as small as possible. It often helps coupled or self-consistent calculations without needing a Jacobian.
**Usage:** "With Anderson acceleration the coupling converges in 8 iterations instead of 60."
**Related:** Picard iteration, quasi-Newton methods, nonlinear solver, multiphysics coupling
**Plain:** Instead of only using the last attempt, the method mixes several earlier attempts cleverly to get to the answer sooner.
**Simple:** Tuning a recipe by comparing your last five batches, not just the latest one.

### augmented Lagrangian method (method of multipliers)
**Meaning:** A constrained optimization method that adds both a multiplier term and a quadratic penalty for violated constraints. It reaches accurate solutions without the extreme penalty values that ruin conditioning.
**Usage:** "Pure penalty contact is too soft or too stiff, use an augmented Lagrangian method."
**Related:** constrained optimization, ADMM, contact mechanics, conditioning
**Plain:** Breaking a rule costs points, and the cost is adjusted each round until the rules are respected.
**Simple:** A landlord raises the late fee step by step until the rent arrives on time.

### ADMM (alternating direction method of multipliers)
**Meaning:** An optimization algorithm that splits a problem into easier parts, solves them in turn and uses multipliers to force agreement. It suits distributed and large-scale convex problems, reaching moderate accuracy quickly and high accuracy slowly.
**Usage:** "Split the data term and the sparsity term and let ADMM alternate between them."
**Related:** convex optimization, augmented Lagrangian method, quadratic programming, splitting methods
**Plain:** A big problem is split into simpler ones that take turns. A shared correction makes sure that their answers agree in the end.
**Simple:** Two people plan a trip, one choosing dates and one hotels, until both plans fit together.

### interior-point method (barrier method)
**Meaning:** An optimization method that approaches the solution through the inside of the allowed region, using a barrier that grows near the limits. It solves large linear and convex problems in few but expensive iterations.
**Usage:** "For this one-off large model the interior-point method beats simplex, but it can't warm start well."
**Related:** linear programming, convex optimization, constrained optimization, sparse direct solver
**Plain:** The search for the best solution stays inside the allowed area and is pushed away from its edges until the end.
**Simple:** Steering a boat through a canal by keeping off the walls until you reach the dock.

### branch and bound (branch and cut)
**Meaning:** A search method for discrete optimization that splits a problem into cases and discards every case whose best possible result can't beat the solution already found. Adding cutting planes gives branch and cut.
**Usage:** "Branch and bound found a good schedule in a minute and spent an hour proving it optimal."
**Related:** mixed-integer programming, linear programming, optimality gap, simulated annealing
**Plain:** All possibilities are divided into groups, and whole groups are dropped when they can't be better than the best find so far.
**Simple:** Searching for the cheapest flight, you skip an airline whose lowest fare already exceeds your best offer.

### optimality gap (MIP gap)
**Meaning:** The relative difference between the best solution found and the best bound proven possible. Solvers stop when it falls below a limit, so a result with a 2 percent gap may already be optimal, just not proven.
**Usage:** "Set the optimality gap to one percent, the last bit takes hours."
**Related:** branch and bound, mixed-integer programming, convergence tolerance, HiGHS
**Plain:** It says how far the current answer could be from the best one at most.
**Simple:** You paid 102 euros, and you know that nobody could have got it below 100.

### simulated annealing (SA)
**Meaning:** A randomized optimization method that sometimes accepts worse solutions, with a probability that shrinks as a temperature value is lowered. This helps it leave local minima, but gives no practical guarantee of the best result.
**Usage:** "Simulated annealing places the sensors well enough, and it's 40 lines of code."
**Related:** Metropolis-Hastings and Gibbs sampling, evolutionary algorithm, numerical optimization, branch and bound
**Plain:** A search that is allowed to try worse options at first and becomes stricter over time. This way it doesn't get stuck too early.
**Simple:** Shaking a box of puzzle pieces hard at first and then more and more gently until they settle.

### evolutionary algorithm (genetic algorithm, CMA-ES)
**Meaning:** An optimization method that keeps a population of candidate solutions and improves it by selection, mutation and recombination. It needs no gradients and tolerates noise, but uses many evaluations. CMA-ES also adapts the shape of its search distribution.
**Usage:** "The simulator has no gradients, so let CMA-ES tune the eight parameters overnight."
**Related:** numerical optimization, Nelder-Mead method, simulated annealing, multi-objective optimisation
**Plain:** Many solutions compete, and the best are combined and slightly changed to form the next generation.
**Simple:** Breeding roses: keep the prettiest, cross them and repeat every season.

### HiGHS (linear and mixed-integer solver)
**Meaning:** An open-source solver for linear, mixed-integer and convex quadratic programs. SciPy uses it for linprog and milp, and many modeling tools support it. Commercial solvers such as Gurobi are often faster on hard integer models.
**Usage:** "Prototype with HiGHS, and buy a Gurobi license only if the nightly plan takes too long."
**Related:** linear programming, mixed-integer programming, branch and bound, optimality gap
**Plain:** Free software that finds the best plan when there are many limits, for example for schedules or transport.
**Simple:** A tireless planner who fits all deliveries into the fewest trucks and never forgets a rule.

### inverse problem (parameter identification)
**Meaning:** Working backwards from observed effects to the causes or parameters that produced them, as in tomography or seismic imaging. Often ill-posed: small measurement errors can change the answer a lot, so extra assumptions are needed.
**Usage:** "Finding the conductivity from surface temperatures is an inverse problem, so we need regularization."
**Related:** well-posed problem / ill-posed problem, Tikhonov regularization, full-waveform inversion, adjoint method
**Plain:** From the result, you try to find out what caused it. Several causes may fit almost equally well.
**Simple:** Guessing the shape of an animal only from its shadow on the wall.

### Tikhonov regularization (ridge regularization)
**Meaning:** Stabilizing an ill-posed or ill-conditioned problem by adding a penalty on the size or roughness of the solution. A larger weight gives smoother but more biased results, so the weight has to be chosen carefully.
**Usage:** "Without Tikhonov regularization the deconvolution just amplifies the noise."
**Related:** inverse problem, least-squares problem, conditioning / condition number, truncated SVD
**Plain:** A calculation is told to prefer calm, simple answers. That stops small errors from causing wild results.
**Simple:** Training wheels: a bit less freedom, but no more falling over at every bump.

### Gaussian process regression (GP regression, kriging)
**Meaning:** Predicting unknown values from data by treating the function as a random process with a chosen covariance. It returns an uncertainty with every prediction, but exact training cost grows with the cube of the number of points.
**Usage:** "Use Gaussian process regression as the emulator, we only have 80 simulation runs and need error bars."
**Related:** surrogate model, radial basis function interpolation, uncertainty quantification, Bayesian optimization
**Plain:** A method that estimates values between measurements and also says how sure it is. The further from a measurement, the less sure it gets.
**Simple:** A local who describes nearby streets confidently, but says "I think" about the far side of town.

### radial basis function interpolation (RBF interpolation)
**Meaning:** Interpolating scattered data with a weighted sum of functions that depend only on the distance to each data point. It needs no grid and works in many dimensions, but the full system is dense and can be badly conditioned.
**Usage:** "Transfer the pressure between the two meshes with radial basis function interpolation."
**Related:** spline interpolation, Gaussian process regression, mesh-free / meshless method, conditioning
**Plain:** Estimating values between irregularly placed points, where every point influences its surroundings according to distance.
**Simple:** Campfires in a field: how warm you are depends on how far each fire is.

### PCHIP (monotone cubic interpolation, shape-preserving interpolation)
**Meaning:** Piecewise cubic interpolation that chooses slopes so the curve doesn't overshoot between data points. Smoother than straight lines and safer than an ordinary cubic spline for data such as concentrations that must not go negative.
**Usage:** "The spline dips below zero between samples, use PCHIP."
**Related:** spline interpolation, Runge's phenomenon, curve fitting, SciPy
**Plain:** A smooth curve through all points that never swings above or below its neighbors without reason.
**Simple:** A careful driver follows the bends smoothly without ever drifting off the lane.

### bilinear and trilinear interpolation (multilinear interpolation)
**Meaning:** Estimating a value inside a grid cell from its corners by linear interpolation along each axis in turn: four corners in 2D, eight in 3D. Fast and continuous, but with visible kinks at cell borders.
**Usage:** "Sample the wind field with trilinear interpolation at the particle position."
**Related:** spline interpolation, regridding / remapping, mesh / grid, semi-Lagrangian scheme
**Plain:** A value inside a square or cube is mixed from the values at its corners. The nearest corner counts most.
**Simple:** Standing in a room with a different radiator in each corner: the closest one decides most of what you feel.

### spectral window (window function, Hann window, Hamming window)
**Meaning:** A weighting curve that fades a signal segment out at both ends before a Fourier transform to reduce spectral leakage. The price is a wider main peak, so closely spaced frequencies are harder to separate.
**Usage:** "Apply a Hann window before the FFT, the segment doesn't contain whole periods."
**Related:** spectral leakage, FFT, power spectral density, filtering
**Plain:** A piece of a signal is faded in and out before its frequencies are measured. Otherwise the hard cut creates false tones.
**Simple:** Fading a song in and out, so the clip doesn't start and end with a loud click.

### power spectral density (PSD, Welch's method)
**Meaning:** How a signal's power is distributed over frequency, per unit of frequency. It is often estimated with Welch's method, which averages the spectra of overlapping windowed segments to reduce noise.
**Usage:** "The power spectral density shows a peak at 50 Hz, so it's mains hum."
**Related:** FFT, spectral window, spectral leakage, Nyquist-Shannon sampling theorem
**Plain:** A chart that shows how strongly each frequency is present in a signal.
**Simple:** The dancing bars on a stereo that show how much bass and treble the music has.

### Savitzky-Golay filter (polynomial smoothing)
**Meaning:** Smoothing data by fitting a low-degree polynomial to a sliding window and taking its value at the center. It preserves peak height and width better than a moving average and can also deliver derivatives.
**Usage:** "Use a Savitzky-Golay filter on the spectra, the moving average flattens the peaks."
**Related:** FIR / IIR filter, curve fitting, numerical differentiation, least-squares problem
**Plain:** Noisy measurements are smoothed piece by piece with small fitted curves, so real peaks stay visible.
**Simple:** Tracing a shaky line with a flexible ruler, which removes the wobble but keeps the bends.

### Laplace transform (s-domain)
**Meaning:** An integral transform that turns linear differential equations with constant coefficients into algebraic equations in a complex variable s. It underlies transfer functions in control engineering; the Z-transform is its counterpart for sampled signals.
**Usage:** "Take the Laplace transform and read the damping straight from the poles."
**Related:** Fourier transform, ordinary differential equation, linear system, convolution
**Plain:** A mathematical translation that turns hard equations about change into simpler ones. The answer is then translated back.
**Simple:** You translate a riddle into a language where the answer is obvious, then translate that answer back.

### Green's function (impulse response, fundamental solution)
**Meaning:** The response of a linear problem to a single point source. The solution for any source follows by summing or integrating these responses, which is the basis of boundary element methods.
**Usage:** "We know the Green's function for the half-space, so no volume mesh is needed."
**Related:** boundary element method, convolution, Poisson equation
**Plain:** If you know the effect of one single point, you can add up many such effects to get the whole picture.
**Simple:** Know the ripple of one raindrop on a pond, and you can add up the pattern of a whole shower.

### time integration (time marching)
**Meaning:** Advancing the solution of a time-dependent problem one step after another, computing each new state from earlier ones. The choice between explicit and implicit schemes and the step size decides accuracy, stability and run time.
**Usage:** "The spatial part is fine, it's the time integration that blows up after a few hundred steps."
**Related:** time step, explicit and implicit methods, Runge-Kutta method, stability region
**Plain:** Calculating how something changes by moving forward in small time steps, each one built on the previous.
**Simple:** Like a flipbook: you draw each page from the one before, and together they show the movement.

### stability region
**Meaning:** The set of values of step size times eigenvalue for which a time stepping method keeps errors from growing on the linear test equation. If any mode of the problem falls outside it, the numerical solution blows up.
**Usage:** "The fast chemistry modes are way outside RK4's stability region, so either shrink the step or go implicit."
**Related:** stiff equations, amplification factor, explicit and implicit methods, CFL condition
**Plain:** The range of step sizes where a step-by-step calculation stays sensible. Go beyond it and the numbers shoot off to nonsense.
**Simple:** Pushing a swing with gentle, well-sized pushes works. Push far too hard each time and it goes wildly out of control.

### amplification factor
**Meaning:** The number by which one step of a numerical scheme multiplies an error or a wave component. A magnitude above 1 means that component grows every step, and below 1 means it is damped. Von Neumann analysis computes it for each wavelength.
**Usage:** "The amplification factor goes above one for the shortest waves, that's where the checkerboard noise comes from."
**Related:** von Neumann stability analysis, stability region, numerical diffusion, phase error
**Plain:** A number telling whether small mistakes in a step-by-step calculation grow or fade over time.
**Simple:** Like interest on a debt: at 1.1 per step a tiny error keeps growing, at 0.9 it slowly disappears.

### phase error
**Meaning:** The difference between the speed or timing of waves in a numerical solution and in the exact one. Often different wavelengths travel at different wrong speeds, so a sharp pulse spreads into trailing or leading wiggles even when its energy is kept.
**Usage:** "The amplitude looks right, but after ten periods the phase error puts the peak half a wavelength behind."
**Related:** numerical dispersion, amplification factor, numerical diffusion
**Plain:** In a simulation, waves can move slightly too fast or too slow, so over time they arrive in the wrong place.
**Simple:** A clock that runs a little slow: fine after an hour, badly off after a month.

### grid convergence index (GCI)
**Meaning:** A standardized estimate of the discretization error of a result, based on Richardson extrapolation from solutions on systematically refined meshes, with a safety factor. Reports and journals in computational fluid dynamics often ask for it.
**Usage:** "The reviewers want a GCI for the drag, so we need a third mesh."
**Related:** mesh convergence study, Richardson extrapolation, order of accuracy, verification and validation
**Plain:** A percentage that says how much a simulation result might still change because the calculation grid is not infinitely fine.
**Simple:** Measuring a coastline with a shorter and shorter ruler, then stating how far the last value is likely from the true one.

### central difference
**Meaning:** A finite difference that estimates a derivative from the values on both sides of a point, (f(x+h) - f(x-h)) / 2h. It is second-order accurate, but applied to flow-dominated problems it can produce oscillations.
**Usage:** "Use a central difference for the diffusion term and upwinding for the convection."
**Related:** forward and backward difference, upwind scheme, finite difference method
**Plain:** Estimating how fast something changes at a point by comparing the values just before and just after it.
**Simple:** To judge a hill's steepness where you stand, compare the height one step ahead with the height one step behind.

### forward and backward difference
**Meaning:** One-sided finite differences that estimate a derivative using the point itself and one neighbor, ahead or behind. They are only first-order accurate, but they work at domain edges and form the basis of upwind and Euler schemes.
**Usage:** "At the boundary there's no left neighbor, so switch to a forward difference."
**Related:** central difference, Euler method, upwind scheme
**Plain:** Estimating a rate of change by looking only one step ahead, or only one step back.
**Simple:** Guessing your speed from where you are now and where you were a second ago.

### staggered grid (MAC grid)
**Meaning:** A grid arrangement where pressure sits at cell centers and each velocity component sits on the matching cell faces. This couples neighboring values tightly and prevents the checkerboard pressure patterns that can appear when everything is stored at the same points.
**Usage:** "We use a staggered grid, so u lives on the x faces and you need to interpolate it for plotting."
**Related:** collocated grid, pressure-velocity coupling, control volume
**Plain:** A way of laying out a simulation grid where pressure and flow speed are stored at slightly shifted spots, which avoids false patterns in the results.
**Simple:** Rooms have thermometers in the middle and flow meters in the doorways, right where the air actually passes.

### collocated grid
**Meaning:** A grid arrangement that stores all unknowns, such as velocity and pressure, at the same points or cell centers. It is simple to use on complex meshes, but needs an extra interpolation such as Rhie-Chow to avoid checkerboard pressure fields.
**Usage:** "On unstructured meshes nearly everyone uses a collocated grid with Rhie-Chow interpolation."
**Related:** staggered grid (MAC grid), pressure-velocity coupling, finite volume method
**Plain:** A simulation layout where every quantity is recorded at the same spot in each cell. Easy to manage, but it needs a fix against false patterns.
**Simple:** One weather station per town that measures everything in one place.

### control volume
**Meaning:** A region, usually one mesh cell, over which a conservation law is balanced: the change inside equals what flows in minus what flows out plus any sources. The finite volume method builds its equations this way.
**Usage:** "Sum the fluxes over each control volume and mass is conserved by construction."
**Related:** finite volume method, numerical flux, conservation law
**Plain:** An imaginary box in the simulation where you keep track of everything entering, leaving and being produced inside.
**Simple:** Like a bank account: the balance changes only by deposits, withdrawals and interest.

### numerical flux
**Meaning:** The approximation of how much of a quantity crosses the face between two neighboring cells, computed from their values. Both cells use the same number with opposite sign, which keeps the scheme conservative, and its formula controls accuracy and stability.
**Usage:** "Swap the central flux for a Rusanov flux and the oscillations at the shock calm down."
**Related:** control volume, Riemann solver, upwind scheme, finite volume method
**Plain:** The calculated amount of something, such as mass or heat, moving from one simulation cell into the next.
**Simple:** When one person hands coins to another, the same amount leaves one pocket and enters the other, so no coin vanishes.

### inflow and outflow boundary
**Meaning:** The parts of a flow domain where fluid enters and leaves. At an inflow, values such as velocity and temperature are usually prescribed, while at an outflow they are largely left to the solution, often with a fixed pressure. Poor placement distorts results.
**Usage:** "Move the outflow boundary further downstream, the recirculation is hitting it."
**Related:** boundary condition, absorbing boundary condition, no-slip condition
**Plain:** The entrance and exit of the simulated region. You tell the program what comes in and let it work out what goes out.
**Simple:** Simulating a stretch of river: you set how much water arrives upstream and let it leave freely downstream.

### no-slip condition
**Meaning:** A boundary condition stating that fluid touching a solid wall moves with the wall, so its velocity relative to the wall is zero. It creates boundary layers, which the mesh near the wall has to resolve or model.
**Usage:** "Walls are no-slip, so we need thin cells there or a wall function."
**Related:** boundary layer, slip condition, wall function, viscosity
**Plain:** The rule that a liquid or gas right at a surface sticks to it and does not slide.
**Simple:** Dust stays on a fan blade even while it spins, because the air right at the surface moves along with the blade.

### symmetry boundary condition
**Meaning:** A condition on a mirror plane that allows no flow or displacement across it and no shear along it, so only half or a quarter of a symmetric problem needs computing. It is wrong if the true solution is not symmetric.
**Usage:** "Cut the model in half with a symmetry boundary, that saves us half the cells."
**Related:** boundary condition, periodic boundary condition, computational domain
**Plain:** If both halves of an object behave like mirror images, you simulate one half and reflect the result.
**Simple:** Folding paper and cutting one half of a heart gives you the whole heart when you open it.

### absorbing boundary condition
**Meaning:** A condition or damping layer at the edge of a truncated domain that lets waves leave without reflecting back. It stands in for open space in acoustic, seismic and electromagnetic simulations. Perfectly matched layers are a widely used variant.
**Usage:** "Those ripples are reflections off the edge, add an absorbing boundary."
**Related:** perfectly matched layer, computational domain, boundary condition, wave equation
**Plain:** An edge treatment that makes waves disappear at the border of a simulation, as if the space continued forever.
**Simple:** A soft foam wall in a recording studio swallows sound, so no echo comes back.

### test function
**Meaning:** In a weak formulation, a function that the equation's residual is multiplied by and integrated against, requiring the result to be zero. In the Galerkin method the test functions are the same as the basis functions.
**Usage:** "Multiply by a test function, integrate by parts, and the second derivative turns into two first derivatives."
**Related:** weak form, Galerkin method, basis function, residual
**Plain:** A helper function used to check, region by region, that an approximate answer satisfies the equation on average.
**Simple:** A teacher cannot check every second of homework time, so they ask a set of spot questions and require each to come out right.

### assembly (FEM assembly)
**Meaning:** The stage of a finite element program that computes a small matrix and vector for each element and adds them into the global system, using the map from local to global unknowns. With threads it needs coloring or atomics to avoid conflicts.
**Usage:** "Assembly takes longer than the solve here, let's thread it with element coloring."
**Related:** stiffness matrix, element, degrees of freedom, mesh coloring
**Plain:** Building the one big set of equations by adding up the small contributions from every little piece of the model.
**Simple:** Combining each table's bill into the day's total, where dishes shared between tables must be added to the same line.

### Gauss points (integration points)
**Meaning:** The specific locations inside a finite element where the integrand is evaluated and weighted to approximate an integral. Material state such as stress or plastic strain is stored there, which is why results are often extrapolated to nodes for plotting.
**Usage:** "The peak stress at the Gauss points is lower than what the smoothed nodal plot shows."
**Related:** Gaussian quadrature, reduced integration, reference element (isoparametric mapping)
**Plain:** Carefully chosen sample spots inside each small piece of a model. The computer measures there and adds up the values.
**Simple:** Tasting soup at a few well-chosen spots to judge the whole pot.

### reduced integration
**Meaning:** Evaluating element integrals with fewer Gauss points than needed for full accuracy. It saves time and can cure locking, but may allow zero-energy hourglass deformations that have to be stabilized.
**Usage:** "Reduced integration fixed the locking, now watch the hourglass energy."
**Related:** Gauss points (integration points), locking (shear locking), hourglassing
**Plain:** Taking fewer samples inside each piece of the model. It is faster and less stiff, but some wrong wobbly shapes can go unnoticed.
**Simple:** Checking a fence only at its middle post saves time, but you may miss that both ends are leaning opposite ways.

### locking (shear locking)
**Meaning:** A finite element defect where an element cannot represent a deformation properly and behaves far too stiffly, for example linear elements in bending or nearly incompressible materials. Remedies include higher-order elements, reduced or selective integration and mixed formulations.
**Usage:** "The beam barely deflects with one linear element through the thickness. Classic shear locking."
**Related:** reduced integration, linear elements, mixed formulation, mesh refinement
**Plain:** A simulation error where a part seems much stiffer than it really is, because the building pieces cannot bend the right way.
**Simple:** A chain made of long straight rods cannot follow a curve, so it resists where a rope would bend easily.

### reference element (isoparametric mapping)
**Meaning:** A standard triangle, square or cube on which basis functions and quadrature rules are defined once. Each real element is obtained by a mapping from it, and in isoparametric elements the geometry uses the same basis functions as the solution.
**Usage:** "A negative Jacobian means the mapping from the reference element folded over, check that node order."
**Related:** basis function, Jacobian, Gauss points (integration points), finite element method
**Plain:** One ideal template shape that the program stretches and bends to fit every piece of the real object.
**Simple:** A single dress pattern, adjusted to fit each person.

### penalty method
**Meaning:** A way to impose a constraint by adding a large cost for violating it, instead of enforcing it exactly. It is easy to implement, but too small a factor lets the constraint slip and too large a factor makes the system ill-conditioned.
**Usage:** "We handle contact with a penalty method, so a tiny bit of penetration is expected."
**Related:** Lagrange multiplier, constraint, condition number, contact analysis
**Plain:** Instead of forbidding something outright, the calculation charges a heavy price for it, so it hardly happens.
**Simple:** A large parking fine does not physically stop you, but it makes breaking the rule very unattractive.

### pseudospectral method
**Meaning:** A spectral method that computes derivatives in Fourier or polynomial space but forms nonlinear products on a grid in physical space, switching with fast transforms. It is very accurate for smooth problems and needs care against aliasing.
**Usage:** "The turbulence code is pseudospectral, so most of the run time is FFTs."
**Related:** spectral method, fast Fourier transform, dealiasing, Gibbs phenomenon
**Plain:** A highly accurate method that keeps switching between two views of the data, doing each operation in the view where it is easiest.
**Simple:** Doing sums in a spreadsheet and drawing in a paint program, moving the data back and forth for each job.

### Gibbs phenomenon
**Meaning:** Oscillations that appear near a jump when a function is approximated by a truncated Fourier or other spectral series. Adding more terms narrows the ripples but the overshoot, about 9 percent of the jump, does not shrink.
**Usage:** "That ringing at the interface is Gibbs, more modes won't remove it, you need a filter."
**Related:** spectral method, Fourier series, filtering, ringing
**Plain:** When smooth waves are added up to imitate a sharp step, little overshooting ripples appear right at the step.
**Simple:** Trying to draw a sharp corner with only smooth curves: the line wobbles just before and after the corner.

### predictor-corrector method
**Meaning:** A time stepping scheme that first makes a cheap estimate of the next state, usually with an explicit formula, and then improves it with another formula that uses that estimate. The gap between both also indicates the error.
**Usage:** "Heun is the simplest predictor-corrector: an Euler guess, then average the slopes."
**Related:** time integration (time marching), Adams methods, Heun method, adaptive time stepping
**Plain:** First make a quick guess of what happens next, then use that guess to calculate a better answer.
**Simple:** You aim a throw roughly, then adjust your arm once you see where that aim would land.

### quadrature error (integration error)
**Meaning:** The difference between an exact integral and the weighted sum of function values used to approximate it. It depends on the rule, the number of points and how smooth the integrand is, and jumps or singularities make it shrink slowly.
**Usage:** "Double the points and see if the quadrature error actually drops, that kink may be spoiling the order."
**Related:** adaptive quadrature (quad), Gaussian quadrature, order of accuracy
**Plain:** The mistake made when an area under a curve is estimated from only a handful of points.
**Simple:** Estimating a lake's area by measuring its width at five places misses the small bays in between.

### adaptive quadrature (quad)
**Meaning:** Numerical integration that estimates its own error and subdivides only the intervals where the function is hard to integrate. SciPy's integrate.quad is a common example and returns both the value and an error estimate.
**Usage:** "Give quad the location of the spike in the points argument, or it may step right over it."
**Related:** quadrature error (integration error), tolerance, Gaussian quadrature
**Plain:** An area calculation that looks more closely where the curve changes sharply and less where it is calm.
**Simple:** Painting a wall with a roller on the open parts and a small brush around the window frames.

### Newton-Cotes formulas
**Meaning:** Integration rules that fit a polynomial through equally spaced points and integrate it. The trapezoidal and Simpson rules are the familiar low-order cases. High-order versions get negative weights and become unreliable, so they are applied piecewise instead.
**Usage:** "The data comes at fixed intervals, so a Newton-Cotes rule like Simpson is the natural choice."
**Related:** trapezoidal rule, Simpson's rule, Gaussian quadrature, Lagrange interpolation
**Plain:** A family of recipes for finding the area under a curve from measurements taken at equal distances.
**Simple:** Measuring a field's width every ten meters and adding up the strips between the measurements.

### Lagrange interpolation
**Meaning:** A way to write the single polynomial that passes through a set of points, as a sum of basis polynomials that are each 1 at one point and 0 at the others. With many equally spaced points it can oscillate wildly near the ends.
**Usage:** "The finite element shape functions are just Lagrange polynomials on the nodes."
**Related:** basis function, Runge phenomenon, Chebyshev nodes, spline interpolation
**Plain:** A formula for a smooth curve that goes exactly through every one of your data points.
**Simple:** Bending one flexible strip so it touches every nail on a board. With many nails it starts to swing wildly between them.

### Poisson solver with FFT (fast Poisson solver)
**Meaning:** A direct solver for the Poisson equation on regular grids. It applies a Fourier, sine or cosine transform matching the boundary conditions, divides each mode by its eigenvalue and transforms back, which is much faster than iterating.
**Usage:** "The box is periodic, so drop conjugate gradient and use an FFT Poisson solver for the pressure."
**Related:** Poisson equation, fast Fourier transform, pressure projection, multigrid
**Plain:** A very fast shortcut for a common physics equation, which works when the calculation grid is a simple regular box.
**Simple:** Sorting mixed coins into piles first, then each pile needs only one easy sum.
