# Numerical Methods

### discretisation (discretization)
**Meaning:** Replacing continuous equations with discrete algebraic approximations on a mesh or grid.
**Usage:** "Discretisation on a staggered grid avoids the pressure checkerboard mode."
**Related:** mesh, finite difference, finite element, grid generation

### mesh / grid
**Meaning:** The discrete set of nodes, cells, or elements approximating the computational domain.
**Usage:** "Refine the mesh near the shock until the solution stops changing."
**Related:** discretisation, element, cell, mesh refinement

### finite difference method (FDM)
**Meaning:** Approximating derivatives by differences of point values on a structured grid.
**Usage:** "A second-order finite difference scheme is enough for this smooth flow."
**Related:** discretisation, stencil, structured grid, truncation error

### finite element method (FEM)
**Meaning:** Approximating fields by piecewise polynomials over elements with weak-form equations.
**Usage:** "Use the finite element method for the awkward bolted geometry."
**Related:** discretisation, mesh, weak form, element stiffness matrix

### finite volume method (FVM)
**Meaning:** Integrating conservation laws over control volumes so fluxes balance cell by cell.
**Usage:** "Finite volume conserves mass exactly, which matters for the long run."
**Related:** discretisation, flux, control volume, conservation

### finite difference vs finite volume
**Meaning:** Pointwise derivative approximation versus cell-integrated flux balance; they differ in conservation and geometry handling.
**Usage:** "Choose finite volume over finite difference because shocks must conserve mass."
**Related:** FDM, FVM, flux limiter, conservation

### spectral method
**Meaning:** Approximating a solution with global basis functions such as Fourier or Chebyshev polynomials.
**Usage:** "A spectral method reaches machine precision with far fewer points for this periodic domain."
**Related:** discretisation, Fourier transform, Chebyshev polynomials, spectral accuracy

### method of lines
**Meaning:** Discretising only space, leaving a system of ordinary differential equations solved by time integrators.
**Usage:** "With the method of lines we can reuse a mature ODE solver for time stepping."
**Related:** ODE solver, Runge-Kutta, discretisation, stiffness

### stencil (finite difference stencil)
**Meaning:** The set of neighbouring grid points and weights used to approximate a derivative or operator.
**Usage:** "Widen the stencil to fourth order and the dispersion error drops sharply."
**Related:** FDM, halo exchange, truncation error, derivative approximation

### truncation error
**Meaning:** The error from replacing exact derivatives with discrete approximations, falling with mesh spacing.
**Usage:** "Truncation error scales as h squared, so halving h quarters it."
**Related:** error analysis, convergence order, discretisation, round-off error

### round-off error
**Meaning:** Error from finite-precision floating-point arithmetic, growing as operations accumulate.
**Usage:** "Round-off error set the floor once the mesh got finer than the truncation error."
**Related:** floating-point arithmetic, truncation error, mixed precision, conditioning

### discretisation error
**Meaning:** The total difference between the discrete solution and the exact solution of the continuous problem.
**Usage:** "Report the discretisation error from the Richardson extrapolation, not just the residual."
**Related:** truncation error, mesh convergence study, verification, error analysis

### mesh convergence study (grid convergence study)
**Meaning:** Solving on successively finer meshes to estimate observed convergence order and extrapolated error.
**Usage:** "Run a mesh convergence study with three grids before quoting any lift coefficient."
**Related:** discretisation error, Richardson extrapolation, observed order, verification

### Richardson extrapolation
**Meaning:** Estimating the exact solution by combining results from two or more mesh spacings assuming known error order.
**Usage:** "Richardson extrapolation from the two finest meshes gave the continuum estimate."
**Related:** mesh convergence study, truncation error, observed order, grid convergence index

### observed order of accuracy
**Meaning:** The convergence rate measured empirically from solutions on successive meshes.
**Usage:** "Observed order was 1.8, close enough to the design order of two."
**Related:** convergence order, mesh convergence study, truncation error

### convergence order (formal order)
**Meaning:** The exponent p such that error decreases as h to the power p under refinement.
**Usage:** "The scheme is formally second order in space, fourth in time."
**Related:** observed order, truncation error, discretisation

### direct solver
**Meaning:** A linear solver computing the exact solution (up to round-off) via factorisation in finite steps.
**Usage:** "For the 2D problem a direct solver with sparse LU is still fastest."
**Related:** iterative solver, LU factorisation, sparse matrix, Cholesky factorisation

### iterative solver
**Meaning:** A solver approaching the solution through successive approximations until a tolerance is met.
**Usage:** "An iterative solver is the only option once the 3D system passes ten million unknowns."
**Related:** direct solver, Krylov subspace, preconditioner, convergence tolerance

### Krylov subspace method
**Meaning:** Iterative methods such as CG or GMRES that build solutions from repeated matrix-vector products in a Krylov subspace.
**Usage:** "GMRES is our Krylov method of choice for the nonsymmetric convection system."
**Related:** GMRES, conjugate gradient, Arnoldi iteration, iterative solver

### conjugate gradient method (CG)
**Meaning:** A Krylov iterative solver for symmetric positive-definite systems minimising energy over the subspace.
**Usage:** "Preconditioned conjugate gradient converged in 80 iterations for the diffusion problem."
**Related:** Krylov subspace method, preconditioner, symmetric positive-definite, MINRES

### GMRES (generalised minimal residual)
**Meaning:** A Krylov solver for general nonsymmetric systems minimising the residual over a growing subspace.
**Usage:** "Restarted GMRES with a good preconditioner handles the coupled system."
**Related:** Krylov subspace method, Arnoldi iteration, BiCGSTAB, restart

### BiCGSTAB (biconjugate gradient stabilised)
**Meaning:** A short-recurrence Krylov solver for nonsymmetric systems avoiding GMRES storage growth.
**Usage:** "BiCGSTAB uses constant memory, unlike unrestarted GMRES."
**Related:** Krylov subspace method, GMRES, nonsymmetric solver

### preconditioner
**Meaning:** An approximate inverse or factorisation that transforms a system to accelerate an iterative solver.
**Usage:** "An incomplete LU preconditioner cut the iteration count by a factor of five."
**Related:** iterative solver, Krylov subspace method, ILU, multigrid preconditioner

### incomplete factorisation (ILU, IC)
**Meaning:** An approximate LU or Cholesky factorisation dropping small fill entries to form a cheap preconditioner.
**Usage:** "ILU(0) is cheap enough to rebuild every time step as the mesh moves."
**Related:** preconditioner, LU factorisation, fill-in, sparse matrix

### algebraic multigrid (AMG)
**Meaning:** A multilevel preconditioner or solver coarse-graining matrices algebraically without geometric meshes.
**Usage:** "Algebraic multigrid keeps iteration counts flat as the mesh refines."
**Related:** multigrid method, preconditioner, coarse grid correction, V-cycle

### multigrid method
**Meaning:** Solving across mesh levels, smoothing fine errors and correcting them on coarse grids.
**Usage:** "Geometric multigrid gives mesh-independent convergence for the Poisson problem."
**Related:** AMG, V-cycle, smoother, coarse grid correction

### smoother (multigrid smoother)
**Meaning:** The iterative relaxation in multigrid that damps high-frequency error components on one level.
**Usage:** "Two Gauss-Seidel smoothing sweeps per level were enough."
**Related:** multigrid method, relaxation iteration, Gauss-Seidel

### convergence tolerance (stopping criterion)
**Meaning:** Thresholds on residual, increment, or estimated error that declare an iterative solve finished.
**Usage:** "Tighten the convergence tolerance until the quantity of interest stops moving."
**Related:** residual, relative tolerance, absolute tolerance, iterative solver

### residual (linear residual)
**Meaning:** For Ax = b, the vector r = b - Ax measuring how far an iterate is from satisfying the system.
**Usage:** "Stop when the preconditioned residual drops six orders below the initial value."
**Related:** convergence tolerance, norm, iterative solver, backward error

### absolute vs relative tolerance
**Meaning:** Error thresholds measured in absolute units versus scaled by the magnitude of the solution or right-hand side.
**Usage:** "Use a relative tolerance so the criterion survives a change of units."
**Related:** convergence tolerance, residual, norm

### norm (vector/matrix norm)
**Meaning:** A scalar measure of vector or matrix size used to quantify residuals and convergence.
**Usage:** "Report the 2-norm of the residual, not just an iteration count."
**Related:** residual, convergence tolerance, conditioning, error

### stability (numerical stability)
**Meaning:** Whether errors introduced during time stepping or iteration decay rather than amplify.
**Usage:** "The explicit scheme lost stability above a Courant number of one."
**Related:** CFL condition, von Neumann analysis, Lyapunov stability, dissipation

### CFL condition (Courant-Friedrichs-Lewy)
**Meaning:** For explicit schemes, a limit that information must not cross more than one cell per time step.
**Usage:** "The CFL condition caps the step at half a millisecond on the finest cell."
**Related:** stability, time step, explicit scheme, von Neumann analysis

### Courant number (CFL number)
**Meaning:** The dimensionless ratio cΔt/Δx comparing the time-step propagation distance to the cell size.
**Usage:** "Keep the Courant number below 0.9 everywhere, including the refined patch."
**Related:** CFL condition, time step, stability

### von Neumann stability analysis
**Meaning:** Fourier-mode analysis determining whether a discretisation amplifies error modes over time.
**Usage:** "Von Neumann analysis says the centred scheme is unstable without dissipation."
**Related:** stability, CFL condition, amplification factor, dispersion

### explicit vs implicit time stepping
**Meaning:** Explicit schemes evaluate the new state directly; implicit schemes solve equations for it each step.
**Usage:** "Implicit time stepping costs more per step but is unconditionally stable for diffusion."
**Related:** stiffness, CFL condition, Newton iteration, Runge-Kutta

### stiffness (stiff ODE/PDE)
**Meaning:** A problem containing fast decaying modes that force explicit integrators to tiny steps for stability.
**Usage:** "The chemistry makes the system stiff, so switch to an implicit integrator."
**Related:** implicit scheme, BDF, Rosenbrock methods, stability

### Runge-Kutta method (RK)
**Meaning:** Time integrators advancing ODEs through weighted stages, with classic RK4 as the common example.
**Usage:** "Use RK4 with the same stage order as the spatial scheme."
**Related:** method of lines, ODE solver, time step, embedded Runge-Kutta

### embedded Runge-Kutta (error estimation)
**Meaning:** A pair of formulas of differing order giving an error estimate used for adaptive step control.
**Usage:** "The embedded pair adjusts the step to hold local error near tolerance."
**Related:** Runge-Kutta method, adaptive time stepping, local truncation error

### adaptive time stepping
**Meaning:** Automatically varying the step size to meet accuracy or stability constraints as the solution evolves.
**Usage:** "Adaptive time stepping grows the step tenfold once the transient passes."
**Related:** embedded Runge-Kutta, CFL condition, error control, time step

### local truncation error (LTE)
**Meaning:** The error committed in a single step assuming exact starting values.
**Usage:** "Control the local truncation error per step to keep global error in bounds."
**Related:** truncation error, global error, Runge-Kutta method

### global error
**Meaning:** Accumulated error in the solution at a given time from all local errors and initial error.
**Usage:** "Global error grew linearly, as expected for a first-order scheme."
**Related:** local truncation error, convergence order, error accumulation

### numerical diffusion
**Meaning:** Artificial smearing of sharp gradients caused by upwind or low-order discretisation.
**Usage:** "Numerical diffusion smears the contact discontinuity over twenty cells."
**Related:** upwind scheme, flux limiter, artificial viscosity, dispersion

### numerical dispersion
**Meaning:** Wave-speed errors by wavelength causing packets to spread or oscillate spuriously.
**Usage:** "Dispersion ripples trail the pulse because short waves travel too slowly."
**Related:** numerical diffusion, phase error, spectral methods, upwinding

### upwind scheme (upwinding)
**Meaning:** Using values from the direction flow comes from when discretising convection terms.
**Usage:** "First-order upwinding is stable but very diffusive on coarse meshes."
**Related:** numerical diffusion, flux limiter, convection, Godunov scheme

### flux limiter
**Meaning:** A nonlinear correction blending centred and upwind fluxes to keep shocks sharp without oscillations.
**Usage:** "A minmod flux limiter kept the shock crisp without overshoots."
**Related:** upwind scheme, total variation diminishing, Godunov scheme, numerical diffusion

### artificial viscosity
**Meaning:** Added dissipative terms that damp oscillations near shocks in otherwise non-dissipative schemes.
**Usage:** "Von Neumann-Richtmyer artificial viscosity stabilised the strong shock."
**Related:** numerical diffusion, shock capturing, dissipation, CFD

### shock capturing
**Meaning:** Discretisation techniques representing discontinuities over a few cells without spurious oscillations.
**Usage:** "Shock capturing with a Roe flux handles the transonic wing case."
**Related:** flux limiter, Godunov scheme, artificial viscosity, upwind scheme

### Godunov scheme / Riemann solver
**Meaning:** A finite-volume method evolving cell averages using exact or approximate solutions of local Riemann problems.
**Usage:** "An HLLC Riemann solver resolves the contact wave cleanly."
**Related:** finite volume method, shock capturing, upwind scheme, flux limiter

### total variation diminishing (TVD)
**Meaning:** A stability property guaranteeing a scheme does not create new extrema or oscillations over time.
**Usage:** "TVD limiters prevented overshoots that poisoned the species fractions."
**Related:** flux limiter, stability, monotonicity, shock capturing

### Galerkin method
**Meaning:** A finite-element formulation projecting the residual onto the same basis used for the solution.
**Usage:** "The Galerkin formulation gives symmetric matrices for self-adjoint problems."
**Related:** FEM, weak form, Petrov-Galerkin, SUPG

### weak form (variational formulation)
**Meaning:** Rewriting a PDE against test functions after integration by parts, lowering derivative order.
**Usage:** "Derive the weak form so only first derivatives appear in the element matrices."
**Related:** Galerkin method, FEM, stiffness matrix, boundary conditions

### Petrov-Galerkin / SUPG
**Meaning:** Finite-element variants using different test and trial spaces, or adding streamline diffusion for stability.
**Usage:** "SUPG stabilised the convection-dominated formulation on coarse elements."
**Related:** Galerkin method, FEM, stabilised formulation, numerical diffusion

### collocation method
**Meaning:** Enforcing equations exactly at chosen points rather than in a projected sense.
**Usage:** "Spectral collocation at Gauss-Lobatto points gave exponential convergence."
**Related:** spectral method, Galerkin method, pseudospectral method

### boundary conditions (BCs)
**Meaning:** Constraints specifying solution behaviour on domain boundaries, such as Dirichlet or Neumann types.
**Usage:** "Reflecting boundary conditions mirrored the domain and doubled the effective size."
**Related:** Dirichlet boundary condition, Neumann boundary condition, initial conditions

### Dirichlet boundary condition
**Meaning:** Prescribing the solution value itself on a boundary.
**Usage:** "Apply a Dirichlet condition of unit temperature on the heated wall."
**Related:** boundary conditions, Neumann boundary condition, ghost cell

### Neumann boundary condition
**Meaning:** Prescribing the normal derivative or flux on a boundary.
**Usage:** "An insulated wall is a zero-Neumann condition on temperature."
**Related:** boundary conditions, Dirichlet boundary condition, flux

### initial conditions (ICs)
**Meaning:** The solution state specified at the initial time of a transient problem.
**Usage:** "Smooth initial conditions exposed the dispersion error immediately."
**Related:** boundary conditions, time stepping, method of lines

### well-posed problem / ill-posed problem
**Meaning:** A problem with a solution that depends continuously on data versus one where small data changes cause large solution changes.
**Usage:** "Backward heat conduction is ill-posed, so regularisation is unavoidable."
**Related:** conditioning, regularisation, Hadamard criteria, inverse problems

### conditioning (condition number)
**Meaning:** How strongly matrix or problem perturbations amplify into solution errors, measured by the condition number.
**Usage:** "The condition number hit 10^12, so double precision was barely enough."
**Related:** round-off error, norm, regularisation, ill-posed problem

### error analysis (a priori / a posteriori)
**Meaning:** Estimating discretisation error before solving or from the computed solution itself.
**Usage:** "A posteriori error indicators drove the adaptive mesh refinement."
**Related:** truncation error, residual-based estimator, adaptive refinement, verification

### residual-based error estimator
**Meaning:** An a posteriori estimator bounding error by weighted element residuals and flux jumps.
**Usage:** "The residual-based estimator marked cells near the crack tip for refinement."
**Related:** error analysis, adaptive mesh refinement, element residual

### manufactured solution (method of manufactured solutions)
**Meaning:** Inventing an exact solution, deriving its forcing term, and using it to verify a code's order.
**Usage:** "Verify the solver with a manufactured solution before trusting the production runs."
**Related:** verification, code verification, observed order, forcing term

### conservation (discrete conservation)
**Meaning:** A discretisation exactly preserving integral quantities such as mass, momentum, or energy.
**Usage:** "The finite-volume fluxes guarantee discrete conservation to machine precision."
**Related:** FVM, flux, telescoping sum, compatibility condition

### compatibility condition
**Meaning:** Constraints initial and boundary data must satisfy for a well-posed solution to exist.
**Usage:** "The initial pressure violated the compatibility condition and produced a transient spike."
**Related:** well-posed problem, initial conditions, boundary conditions

### splitting methods (operator splitting)
**Meaning:** Alternating separate operators, such as transport then reaction, within one time step.
**Usage:** "Strang splitting keeps second order while separating chemistry from transport."
**Related:** Strang splitting, fractional step, method of lines, time integration

### Strang splitting
**Meaning:** Symmetric operator splitting (A/2, B, A/2) that is second-order accurate in time.
**Usage:** "Strang splitting gave second order where Lie splitting only gave first."
**Related:** splitting methods, time integration, fractional step

### exponential integrator
**Meaning:** Time integrators treating linear stiff parts exactly via matrix exponentials.
**Usage:** "An exponential integrator takes large steps through the stiff decay modes."
**Related:** stiffness, implicit scheme, matrix exponential, ETDRK

### spectral deferred correction (SDC)
**Meaning:** Iterative collocation sweeps achieving high order with low-order underlying steps.
**Usage:** "SDC sweeps raised the first-order step to fourth order accuracy."
**Related:** collocation method, Runge-Kutta method, iteration, deferred correction

### deferred correction
**Meaning:** Iteratively correcting a low-order solution with higher-order residual estimates.
**Usage:** "Deferred correction recovered spectral accuracy from the low-order iterates."
**Related:** spectral deferred correction, iteration, truncation error

### Jacobian (Newton Jacobian)
**Meaning:** The matrix of partial derivatives of residuals with respect to unknowns driving Newton iteration.
**Usage:** "Rebuild the Jacobian only when the Newton convergence rate degrades."
**Related:** Newton method, nonlinear solver, sparse matrix, preconditioner

### Newton method (Newton-Raphson)
**Meaning:** Iteratively solving nonlinear systems using Jacobian linearisations and step updates.
**Usage:** "Damped Newton converged in five iterations for the nonlinear elasticity problem."
**Related:** Jacobian, nonlinear solver, line search, Picard iteration

### Picard iteration (fixed-point iteration)
**Meaning:** Solving nonlinear systems by repeatedly evaluating the equation at the latest iterate.
**Usage:** "Picard iteration is simpler than Newton but converges only linearly here."
**Related:** Newton method, fixed-point convergence, contraction mapping

### line search / damping
**Meaning:** Choosing step length along a search direction to ensure residual or merit-function decrease.
**Usage:** "Backtracking line search rescued Newton from overshooting the contact constraint."
**Related:** Newton method, Krylov subspace method, trust region

### trust region
**Meaning:** A Newton/Krylov strategy limiting steps to a region where the model is trusted.
**Usage:** "The trust-region radius shrank until the nonlinear solve became stable."
**Related:** Newton method, line search, nonlinear solver

### nonlinear solver
**Meaning:** Algorithms such as Newton-Krylov or fixed-point iteration solving nonlinear algebraic systems.
**Usage:** "Couple the flow equations to a Newton nonlinear solver with analytical Jacobians."
**Related:** Newton method, Picard iteration, Jacobian, preconditioner

### nonlinear preconditioner (Jacobian-free Newton-Krylov, JFNK)
**Meaning:** Newton-Krylov methods approximating Jacobian actions by finite differences of residuals.
**Usage:** "Jacobian-free Newton-Krylov avoided assembling the huge coupled Jacobian."
**Related:** Jacobian, Krylov subspace method, nonlinear solver, matrix-free

### matrix-free method
**Meaning:** Applying operators by function evaluation rather than forming and storing explicit matrices.
**Usage:** "A matrix-free matvec lets CG run on the grid operator without storing it."
**Related:** Jacobian-free Newton-Krylov, matvec, stencil, operator application

### fill-in (sparse factorisation)
**Meaning:** Nonzero entries created in a sparse matrix during factorisation outside its original pattern.
**Usage:** "Fill-in exploded for the 3D ordering, so we switched to nested dissection."
**Related:** sparse matrix, LU factorisation, ordering, nested dissection

### nested dissection ordering
**Meaning:** A recursive separator ordering minimising fill-in in sparse direct factorisations.
**Usage:** "Nested dissection ordering cut the factorisation memory by a factor of three."
**Related:** fill-in, sparse ordering, direct solver, separator

### bandwidth (matrix bandwidth)
**Meaning:** The width of a band containing all nonzeros of a matrix under a given ordering.
**Usage:** "Reverse Cuthill-McKee ordering shrank the bandwidth for the band solver."
**Related:** sparse matrix, ordering, banded solver, profile

### multigrid hierarchy / coarse grid
**Meaning:** The sequence of successively coarser meshes and operators used by multigrid methods.
**Usage:** "Each coarse grid in the hierarchy halves the degrees of freedom."
**Related:** multigrid method, AMG, prolongation, restriction

### restriction / prolongation (transfer operators)
**Meaning:** Operators moving residuals to coarse grids and corrections back to fine grids in multigrid.
**Usage:** "Linear prolongation plus full-weighting restriction defined the two-grid cycle."
**Related:** multigrid method, coarse grid correction, transfer operators

### V-cycle / W-cycle / F-cycle
**Meaning:** Multigrid cycle patterns visiting coarse levels once, twice, or in a specific full pattern.
**Usage:** "One V-cycle per step is enough when used as a preconditioner."
**Related:** multigrid method, smoother, preconditioner, coarse grid correction

### Galerkin coarse operator
**Meaning:** A coarse matrix formed as R A P from fine matrix A and transfer operators R and P.
**Usage:** "Recompute the Galerkin coarse operator whenever the fine operator changes."
**Related:** prolongation, restriction, AMG, coarse grid correction

### Krylov subspace recycling
**Meaning:** Reusing Krylov subspaces across related linear systems to accelerate successive solves.
**Usage:** "Recycling the subspace across time steps halved the GMRES iterations."
**Related:** Krylov subspace method, GMRES, preconditioner, deflation

### deflation (eigenvector deflation)
**Meaning:** Removing converged eigencomponents or near-nullspace modes that slow iterative solvers.
**Usage:** "Deflation of the constant mode fixed the stagnating pressure solve."
**Related:** Krylov subspace recycling, eigenvalue solvers, nullspace, AMG

### nullspace (near-nullspace)
**Meaning:** Vectors annihilated or nearly annihilated by the operator, often causing solver stagnation.
**Usage:** "Pass the rigid-body near-nullspace to AMG so coarse correction captures it."
**Related:** deflation, AMG, singularity, rigid-body modes

### saddle-point problem
**Meaning:** Coupled systems of the form arising from mixed formulations, notoriously indefinite for Krylov solvers.
**Usage:** "The Stokes saddle-point system needs a block preconditioner, not plain CG."
**Related:** block preconditioner, Schur complement, indefinite system, MINRES

### Schur complement
**Meaning:** Eliminating one variable block to obtain a smaller system for the remaining unknowns.
**Usage:** "Form the Schur complement for pressure after eliminating velocity."
**Related:** saddle-point problem, block preconditioner, elimination, direct solver

### block preconditioner
**Meaning:** A preconditioner built from blocks of a coupled system, each approximated separately.
**Usage:** "A block-triangular preconditioner couples the flow and transport solves."
**Related:** preconditioner, Schur complement, saddle-point problem

### diagonal scaling / equilibration
**Meaning:** Row and column scaling to balance matrix magnitudes and improve conditioning.
**Usage:** "Equilibration before ILU dropped the iteration count noticeably."
**Related:** preconditioner, conditioning, pivoting, sparse matrix

### pivoting (partial pivoting)
**Meaning:** Row interchanges during factorisation to place large elements on the diagonal for stability.
**Usage:** "Partial pivoting kept LU growth factors near one for this matrix."
**Related:** LU factorisation, stability, diagonal scaling, growth factor

### unconditionally stable / A-stable method
**Meaning:** Integrators whose stability region includes the entire left half-plane, avoiding step limits for decay modes.
**Usage:** "Backward Euler is A-stable but only first-order accurate."
**Related:** stability, implicit scheme, BDF, L-stable method

### L-stability
**Meaning:** A-stability plus damping of very stiff components to zero at infinite stiffness.
**Usage:** "Prefer an L-stable method so stiff transients do not ring."
**Related:** A-stable method, implicit scheme, stiffness, damping

### BDF (backward differentiation formula)
**Meaning:** Multistep implicit integrators using past solution values, standard in stiff ODE solvers.
**Usage:** "Variable-order BDF handled the ignition transient efficiently."
**Related:** implicit scheme, multistep method, stiffness, ODE solver

### Rosenbrock method
**Meaning:** Linearly implicit Runge-Kutta methods solving one linear system per stage with a single Jacobian.
**Usage:** "A Rosenbrock method avoided nonlinear iteration for the chemistry step."
**Related:** Runge-Kutta method, Jacobian, linearly implicit, stiffness

### exponential time differencing (ETD)
**Meaning:** Integrators evaluating the linear part exactly and treating the nonlinear remainder explicitly.
**Usage:** "ETDRK4 handles the stiff linear diffusion with large steps."
**Related:** exponential integrator, stiffness, spectral methods

### symplectic integrator
**Meaning:** Time integrators preserving Hamiltonian structure and long-term energy behaviour for oscillatory systems.
**Usage:** "A symplectic integrator held orbital energy steady over a million steps."
**Related:** Hamiltonian systems, leapfrog method, energy conservation, ODE solver

### leapfrog method (Verlet integration)
**Meaning:** A second-order symplectic scheme using positions and velocities offset by half steps.
**Usage:** "Velocity Verlet updates positions with the average of old and new forces."
**Related:** symplectic integrator, molecular dynamics, time step, stability

### dissipative scheme / artificial dissipation
**Meaning:** Schemes adding controlled damping of high-frequency modes to stabilise otherwise unstable discretisations.
**Usage:** "Fourth-difference artificial dissipation suppressed grid-scale oscillations."
**Related:** numerical diffusion, stability, centred scheme, filtering

### filtering (solution filtering)
**Meaning:** Post-step smoothing removing high-wavenumber components while preserving resolved scales.
**Usage:** "An exponential filter kept the spectral simulation free of aliasing pile-up."
**Related:** spectral method, dealiasing, dissipation, stability

### dealiasing
**Meaning:** Preventing aliasing errors in spectral methods by oversampling nonlinear products, commonly the 3/2 rule.
**Usage:** "Apply the 3/2 dealiasing rule before evaluating the quadratic nonlinearity."
**Related:** spectral method, filtering, aliasing, Fourier transform

### aliasing (spectral aliasing)
**Meaning:** High-frequency energy masquerading as low-frequency modes due to under-sampling.
**Usage:** "Aliasing folded under-resolved energy back into the large scales."
**Related:** dealiasing, spectral method, Nyquist frequency

### CFL wave speed (maximum wave speed)
**Meaning:** The fastest signal speed in the system setting the explicit time-step limit.
**Usage:** "Estimate the maximum wave speed from sound speed plus flow velocity for the CFL cap."
**Related:** CFL condition, Courant number, time step, characteristic speed

### characteristic speed
**Meaning:** The propagation speed of information along characteristics of a hyperbolic PDE.
**Usage:** "Upwind fluxes use the characteristic speeds at each face."
**Related:** CFL wave speed, Riemann solver, hyperbolic PDE, upwind scheme

### diffusion number (Fourier number)
**Meaning:** The dimensionless group DΔt/Δx² governing explicit diffusion stability.
**Usage:** "Keep the diffusion number under a quarter in 2D for the explicit heat step."
**Related:** CFL condition, stability, explicit scheme, dimensionless groups

### Peclet number (grid Peclet number)
**Meaning:** The ratio of convection to diffusion at cell scale, indicating oscillation risk for centred schemes.
**Usage:** "Cell Peclet number above two means centred differencing will oscillate."
**Related:** convection-diffusion, upwind scheme, stabilised formulation, dimensionless groups

### dimensionless groups (nondimensionalisation)
**Meaning:** Parameter combinations such as Reynolds or Peclet numbers summarising regime behaviour independent of units.
**Usage:** "Nondimensionalisation collapsed the runs onto a single Reynolds-number curve."
**Related:** Peclet number, diffusion number, scaling analysis, Reynolds number

### solution verification vs code verification
**Meaning:** Estimating numerical error in a specific solution versus confirming the code solves the intended equations at design order.
**Usage:** "Code verification with observed-order tests passed; solution verification quantifies this run's error."
**Related:** verification and validation, manufactured solution, mesh convergence study

### global vs local refinement (h- vs p-refinement)
**Meaning:** Reducing element size (h) versus raising polynomial degree (p) to lower discretisation error.
**Usage:** "p-refinement converged exponentially here because the solution is smooth."
**Related:** FEM, spectral method, adaptive refinement, convergence order

### adaptive mesh refinement (AMR)
**Meaning:** Dynamically refining cells where error indicators are large during the simulation.
**Usage:** "AMR tracked the flame front with a tenth of the uniform-mesh cells."
**Related:** error analysis, residual-based error estimator, block-structured AMR, h-refinement

### block-structured AMR
**Meaning:** AMR organised as nested rectangular patches at successive refinement levels.
**Usage:** "Block-structured AMR fits our dimensional-splitting solver naturally."
**Related:** AMR, patch-based refinement, flux correction, refluxing

### refluxing (flux correction at AMR boundaries)
**Meaning:** Correcting coarse-cell fluxes to match fine-cell fluxes at refinement boundaries for conservation.
**Usage:** "Skip refluxing and conservation leaks at every refinement interface."
**Related:** block-structured AMR, conservation, finite volume method

### octree mesh
**Meaning:** A hierarchical cell structure recursively subdividing cubes for adaptive Cartesian meshes.
**Usage:** "An octree mesh refined only near the boundary layer."
**Related:** AMR, Cartesian grid, hanging nodes, mesh generation

### hanging node
**Meaning:** A node on a coarse-fine interface where refinement levels meet in nonconforming meshes.
**Usage:** "Constrain hanging nodes by interpolation from the coarse neighbours."
**Related:** octree mesh, nonconforming mesh, AMR, finite element method

### variational crime
**Meaning:** In FEM, using approximations such as nonconforming elements or numerical quadrature that depart from the exact weak form.
**Usage:** "Reduced integration was a variational crime that still converged at design order."
**Related:** Galerkin method, quadrature, FEM, weak form

### quadrature (numerical integration)
**Meaning:** Approximating integrals by weighted point sums, such as Gauss quadrature in FEM.
**Usage:** "Use 2-by-2 Gauss quadrature per element; full integration wasted time."
**Related:** FEM, variational crime, Gauss points, integration error

### mass lumping
**Meaning:** Diagonalising the FEM mass matrix by concentrating element mass at nodes.
**Usage:** "Mass lumping turned the explicit dynamics update into a pointwise division."
**Related:** FEM, explicit scheme, stiffness matrix, wave propagation

### hourglassing (hourglass mode)
**Meaning:** Spurious zero-energy deformation modes in under-integrated elements.
**Usage:** "Hourglassing appeared in the one-point elements until viscosity controls damped it."
**Related:** reduced integration, FEM, artificial viscosity, stability

### checkerboard mode (odd-even decoupling)
**Meaning:** Spurious oscillatory pressure modes when collocated velocity and pressure grids decouple.
**Usage:** "The checkerboard pressure mode vanished on a staggered MAC grid."
**Related:** Rhie-Chow interpolation, collocated grid, saddle-point problem, spurious modes

### Rhie-Chow interpolation
**Meaning:** Face-velocity interpolation adding pressure diffusion to suppress checkerboarding on collocated grids.
**Usage:** "Rhie-Chow interpolation stabilised the collocated pressure-velocity coupling."
**Related:** checkerboard mode, collocated grid, pressure correction, SIMPLE algorithm

### SIMPLE algorithm
**Meaning:** A predictor-corrector pressure-correction iteration for incompressible Navier-Stokes on collocated grids.
**Usage:** "SIMPLE iterations converged the steady cavity flow in a few hundred sweeps."
**Related:** Rhie-Chow interpolation, pressure correction, projection method, Navier-Stokes

### projection method (pressure projection)
**Meaning:** Splitting incompressible flow steps into a predictor and a pressure Poisson solve enforcing divergence-free velocity.
**Usage:** "The projection method's Poisson solve dominates the runtime."
**Related:** SIMPLE algorithm, Poisson equation, saddle-point problem, fractional step

### Poisson equation (discrete Poisson solver)
**Meaning:** An elliptic equation for a scalar potential, central to pressure projection and electrostatics.
**Usage:** "A multigrid Poisson solver replaced the FFT once boundaries got complex."
**Related:** projection method, elliptic PDE, multigrid method, FFT-based solver

### Helmholtz equation
**Meaning:** An elliptic/wave equation involving a Laplacian plus a reaction or frequency term.
**Usage:** "Implicit diffusion steps reduce to Helmholtz solves each stage."
**Related:** elliptic PDE, implicit scheme, preconditioner, shifted Laplacian

### convection-diffusion equation
**Meaning:** The model PDE combining transport and spreading, prototypical for scheme stability studies.
**Usage:** "Test every new scheme on the convection-diffusion equation first."
**Related:** Peclet number, upwind scheme, stability, SUPG

### advection equation (linear transport)
**Meaning:** The PDE ∂u/∂t + a·∇u = 0 describing pure translation of a field along characteristics.
**Usage:** "Even the simple advection equation exposed dispersion in our scheme."
**Related:** characteristics, upwind scheme, CFL condition, numerical diffusion

### method of characteristics
**Meaning:** Tracing solution values along characteristic curves where PDEs behave like ODEs.
**Usage:** "Backtrace characteristics to seed the semi-Lagrangian advection step."
**Related:** advection equation, semi-Lagrangian scheme, characteristic speed

### semi-Lagrangian scheme
**Meaning:** Advecting by tracing points backward along trajectories and interpolating the old field.
**Usage:** "Semi-Lagrangian advection took large steps with only interpolation error."
**Related:** method of characteristics, interpolation, CFL condition, unconditional stability
