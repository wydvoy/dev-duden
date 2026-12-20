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
