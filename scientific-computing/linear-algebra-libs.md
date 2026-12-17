# Linear Algebra Libraries and Methods

### BLAS (Basic Linear Algebra Subprograms)
**Meaning:** Standard specifications for low-level vector/matrix operations (dot, matvec, matmat) at three levels.
**Usage:** "BLAS Level-3 matmat is where the dense solver spends 90% of its flops."
**Related:** LAPACK, optimized kernels, GEMM, vendor libraries

### BLAS Level 1 / 2 / 3
**Meaning:** Level 1 vector ops, Level 2 matrix-vector ops, Level 3 matrix-matrix ops with quadratic computation per datum.
**Usage:** "Prefer a Level-3 BLAS formulation; Level-2 is memory bound."
**Related:** BLAS, GEMM, roofline model, memory bandwidth

### GEMM (general matrix-multiply)
**Meaning:** The BLAS operation C = αAB + βC, the canonical high-performance dense kernel.
**Usage:** "Tune GEMM tile sizes until it hits 80% of peak flops."
**Related:** BLAS Level 3, dgemm/sgemm, matmat, cache blocking

### GEMV / GER (matrix-vector, rank-1 update)
**Meaning:** Level-2 BLAS operations applying a matrix to a vector or updating a matrix by an outer product.
**Usage:** "GEMV is memory-bound, so bandwidth, not flops, sets its ceiling."
**Related:** BLAS, matvec, memory bandwidth, roofline model

### dot product (DDOT)
**Meaning:** The Level-1 BLAS inner product summing pairwise products of two vectors.
**Usage:** "Every CG iteration pays two dot products over the full mesh."
**Related:** BLAS, reduction, allreduce, norm

### LAPACK (Linear Algebra PACKage)
**Meaning:** Routines for linear systems, least squares, and eigenproblems built on BLAS.
**Usage:** "Call LAPACK's dgesv for the dense solve; our hand-rolled LU was slower."
**Related:** BLAS, LU factorisation, QR factorisation, SVD

### dense matrix / dense storage
**Meaning:** Matrices stored with every entry, appropriate when most entries are nonzero.
**Usage:** "Dense storage wastes memory once sparsity passes a few percent."
**Related:** sparse matrix, CSR, storage format, fill-in

### sparse matrix
**Meaning:** Matrices with mostly zero entries stored by their nonzero pattern and values.
**Usage:** "Store the FEM stiffness as a sparse matrix, not a dense array."
**Related:** CSR/CSC, sparse storage, graph structure, direct solvers

### CSR format (compressed sparse row)
**Meaning:** Sparse storage listing row pointers, column indices, and values row by row.
**Usage:** "CSR format suits row-wise matvecs; CSC suits factorisations."
**Related:** sparse matrix, CSC format, COO format, SpMV

### CSC format (compressed sparse column)
**Meaning:** Column-oriented compressed sparse storage, natural for column operations and factorisation.
**Usage:** "Convert CSR to CSC before calling the sparse direct solver."
**Related:** CSR format, sparse matrix, LU factorisation

### COO format (coordinate format)
**Meaning:** Sparse storage as explicit (row, column, value) triplets, easy to assemble.
**Usage:** "Assemble in COO, then compress to CSR for the solve."
**Related:** CSR format, assembly, sparse matrix, triplets

### ELLPACK / blocked sparse formats
**Meaning:** Sparse formats storing fixed-length rows, aiding vectorisation on regular patterns.
**Usage:** "ELLPACK vectorises well because every row has the same length."
**Related:** CSR format, SpMV, SIMD, GPU kernels

### SpMV (sparse matrix-vector product)
**Meaning:** Multiplying a sparse matrix by a vector, the memory-bound kernel dominating iterative solvers.
**Usage:** "SpMV bandwidth utilization, not peak flops, predicts CG runtime."
**Related:** CSR format, memory bandwidth, GEMV, Krylov methods

### SpMM (sparse matrix-matrix product)
**Meaning:** Multiplying sparse matrices, used in graph algorithms and sparse factorizations/precursors.
**Usage:** "SpMM forms the triple product in AMG coarse operators."
**Related:** SpMV, sparse matrix, AMG, Galerkin coarse operator

### LU factorisation (LU decomposition)
**Meaning:** Factorising A = PLU with permutations, enabling solves for multiple right-hand sides.
**Usage:** "Reuse one LU factorisation for all thirty load cases."
**Related:** LAPACK, Gaussian elimination, pivoting, Cholesky factorisation

### Gaussian elimination
**Meaning:** Row-reduction algorithm producing triangular systems for direct linear solves.
**Usage:** "Gaussian elimination with partial pivoting is the dense baseline."
**Related:** LU factorisation, pivoting, back substitution, direct solver

### forward/back substitution
**Meaning:** Solving triangular systems by successive substitution after factorisation.
**Usage:** "Forward substitution for Ly=b, then back substitution for Ux=y."
**Related:** LU factorisation, triangular solve, TRSM

### TRSM (triangular solve with multiple RHS)
**Meaning:** Level-3 BLAS solving triangular systems against matrix right-hand sides.
**Usage:** "Blocked TRSM replaced thousands of single triangular solves."
**Related:** BLAS Level 3, LU factorisation, blocked algorithms

### QR factorisation (QR decomposition)
**Meaning:** Factorising A = QR with orthogonal Q, used for least squares and stable solves.
**Usage:** "Use QR rather than normal equations for the ill-conditioned fit."
**Related:** Householder reflections, least squares, orthogonalisation, Gram-Schmidt

### Householder reflection
**Meaning:** Orthogonal transformations zeroing subdiagonal entries to compute QR factorisations.
**Usage:** "Householder QR is backward stable where classical Gram-Schmidt is not."
**Related:** QR factorisation, orthogonalisation, LAPACK

### modified Gram-Schmidt
**Meaning:** A numerically improved Gram-Schmidt orthogonalisation used in Arnoldi and QR.
**Usage:** "Modified Gram-Schmidt with reorthogonalisation kept Arnoldi vectors orthogonal."
**Related:** Gram-Schmidt orthogonalisation, Arnoldi iteration, QR factorisation

### Gram-Schmidt orthogonalisation (classical/recursive)
**Meaning:** Constructing orthonormal bases by subtracting projections onto previous vectors.
**Usage:** "Classical Gram-Schmidt lost orthogonality; use Householder instead."
**Related:** modified Gram-Schmidt, QR factorisation, Arnoldi iteration

### Cholesky factorisation (Cholesky decomposition)
**Meaning:** Factorising symmetric positive-definite A = LLᵀ exploiting structure for speed and definiteness checks.
**Usage:** "Cholesky confirms positive-definiteness while solving twice as fast as LU."
**Related:** LU factorisation, symmetric positive-definite, LDLᵀ factorisation, POTRF

### LDLᵀ factorisation (Bunch-Kaufman)
**Meaning:** Symmetric indefinite factorisation A = LDLᵀ with 1×1 and 2×2 pivots.
**Usage:** "Use LDLᵀ for the indefinite saddle-point matrix where Cholesky fails."
**Related:** Cholesky factorisation, symmetric indefinite, pivoting, saddle-point problem

### singular value decomposition (SVD)
**Meaning:** Factorising A = UΣVᵀ revealing rank, conditioning, and best low-rank approximations.
**Usage:** "Truncate the SVD at the energy threshold to build the POD basis."
**Related:** eigendecomposition, POD, rank truncation, pseudoinverse

### eigendecomposition (eigenvalue decomposition)
**Meaning:** Writing A = XΛX⁻¹ from eigenvalues/eigenvectors, valid for diagonalisable matrices.
**Usage:** "Eigendecomposition of the symmetric matrix gives all modal frequencies."
**Related:** eigenvalue problem, SVD, spectral theorem, normal matrix

### eigenvalue problem (eigenproblem)
**Meaning:** Finding λ, x with Ax = λx, central to vibration, stability, and quantum calculations.
**Usage:** "The smallest eigenproblem drives the buckling load prediction."
**Related:** eigendecomposition, Arnoldi iteration, Lanczos method, Rayleigh quotient

### symmetric eigenvalue problem
**Meaning:** Eigenproblems for symmetric/Hermitian matrices solvable by orthogonal transformations.
**Usage:** "Use the symmetric driver; it guarantees real eigenvalues and orthogonal vectors."
**Related:** eigendecomposition, Lanczos method, tridiagonalisation

### nonsymmetric eigenvalue problem
**Meaning:** Eigenproblems for general matrices which may have complex eigenvalues and ill-conditioned vectors.
**Usage:** "The nonsymmetric eigenproblem needed balancing and Schur reordering."
**Related:** Schur decomposition, Hessenberg reduction, eigenvalue problem

### Schur decomposition (QR algorithm)
**Meaning:** Unitary reduction A = QTQᴴ to quasi-triangular form exposing eigenvalues on the diagonal.
**Usage:** "Schur decomposition separates the wanted eigenvalues for modal control design."
**Related:** nonsymmetric eigenvalue problem, QR algorithm, Hessenberg form

### Hessenberg reduction
**Meaning:** Similarity reduction to upper Hessenberg form preserving eigenvalues with orthogonal transformations.
**Usage:** "Hessenberg reduction is the first step of the QR eigenvalue algorithm."
**Related:** Schur decomposition, Arnoldi iteration, tridiagonalisation

### tridiagonalisation (Householder tridiagonal reduction)
**Meaning:** Reducing symmetric matrices to tridiagonal form for efficient eigenvalue computation.
**Usage:** "Tridiagonalise first, then the QR iteration is an order cheaper."
**Related:** symmetric eigenvalue problem, Lanczos method, Hessenberg reduction

### Lanczos method (Lanczos iteration)
**Meaning:** Building an orthonormal basis of a Krylov subspace for symmetric eigenvalue problems, tridiagonalising implicitly.
**Usage:** "Lanczos finds the extremal eigenvalues while matvecs dominate."
**Related:** Arnoldi iteration, Krylov subspace method, eigenvalue problem, Ritz values

### Arnoldi iteration
**Meaning:** Generalisation of Lanczos building an orthonormal Krylov basis and upper-Hessenberg projection.
**Usage:** "Arnoldi with implicit restart targeted the eigenvalues near the imaginary axis."
**Related:** Lanczos method, GMRES, Krylov subspace method, Ritz values

### implicitly restarted Arnoldi (ARPACK-style)
**Meaning:** Restarting Arnoldi while selectively discarding unwanted Ritz vectors to converge wanted eigenpairs.
**Usage:** "Implicitly restarted Arnoldi converged the interior eigenvalues we targeted."
**Related:** Arnoldi iteration, shift-invert, eigenvalue problem, Ritz values

### Ritz value / Ritz vector
**Meaning:** Eigenvalue/eigenvector approximations from projecting A onto a Krylov subspace.
**Usage:** "Watch the Ritz values converge from the outside of the spectrum inward."
**Related:** Arnoldi iteration, Lanczos method, Rayleigh-Ritz projection

### Rayleigh quotient
**Meaning:** xᴴAx / xᴴx, the best eigenvalue estimate for a given vector and bound for symmetric problems.
**Usage:** "Minimising the Rayleigh quotient over the subspace is LOBPCG's core."
**Related:** eigenvalue problem, Rayleigh-Ritz, LOBPCG, Ritz values

### LOBPCG (locally optimal block preconditioned CG)
**Meaning:** Block eigenvalue solver combining preconditioned CG with Rayleigh-Ritz subspace minimisation.
**Usage:** "LOBPCG with AMG preconditioning won for the clustered smallest eigenvalues."
**Related:** Rayleigh quotient, preconditioner, block methods, eigenvalue problem

### Jacobi-Davidson method
**Meaning:** An iterative eigen-solver correcting Ritz vectors with preconditioned correction equations.
**Usage:** "Jacobi-Davidson targeted interior eigenvalues shift-invert style."
**Related:** Arnoldi iteration, correction equation, preconditioner, eigenvalue problem

### shift-and-invert (spectral transformation)
**Meaning:** Solving (A - σI)⁻¹x = θx to map wanted eigenvalues near σ to dominant ones.
**Usage:** "Shift-and-invert around the buckling shift isolated that single mode."
**Related:** implicitly restarted Arnoldi, eigenvalue problem, sparse direct solver

### deflation (eigenvalue deflation)
**Meaning:** Removing converged eigenpairs from subsequent searches so they are not recomputed.
**Usage:** "Deflate each converged mode before restarting for the next cluster."
**Related:** implicitly restarted Arnoldi, Lanczos method, nullspace

### generalised eigenvalue problem (Ax = λBx)
**Meaning:** Eigenproblems with a second matrix B (often mass or stiffness) defining the pencil.
**Usage:** "The generalised problem Kφ = ω²Mφ gives structural frequencies."
**Related:** eigenvalue problem, mass matrix, stiffness matrix, QZ algorithm

### QZ algorithm (generalised Schur)
**Meaning:** The generalised analogue of the QR algorithm solving pencil eigenproblems via Schur forms.
**Usage:** "QZ returns infinite eigenvalues cleanly for singular B."
**Related:** generalised eigenvalue problem, Schur decomposition, pencil

### pseudoinverse (Moore-Penrose inverse)
**Meaning:** The minimum-norm least-squares inverse defined via SVD for singular or rectangular matrices.
**Usage:** "The pseudoinverse via truncated SVD regularised the rank-deficient calibration."
**Related:** SVD, least squares, regularisation, minimum-norm solution

### least-squares problem (linear least squares)
**Meaning:** Minimising ||Ax - b|| over x, solved stably via QR or SVD rather than normal equations.
**Usage:** "Solve the calibration as least squares with QR, never normal equations."
**Related:** QR factorisation, SVD, normal equations, overdetermined system

### normal equations (AᵀA x = Aᵀb)
**Meaning:** Forming symmetric positive-definite normal equations for least squares, squaring the condition number.
**Usage:** "Normal equations halved the cost but squared κ to 10^14."
**Related:** least-squares problem, conditioning, Cholesky factorisation

### conditioning / condition number (κ(A))
**Meaning:** Ratio of largest to smallest singular values bounding solution sensitivity to perturbations.
**Usage:** "κ(A) of 10^10 means we lose ten digits solving this system."
**Related:** SVD, round-off error, diagonal scaling, equilibration

### rank (matrix rank, numerical rank)
**Meaning:** Number of linearly independent rows/columns; numerically, singular values above a tolerance.
**Usage:** "Numerical rank dropped to 40 once singular values fell below tolerance."
**Related:** SVD, rank deficiency, truncation, pseudoinverse

### rank deficiency / singular matrix
**Meaning:** Matrices with zero or negligible singular values lacking a unique exact solution.
**Usage:** "Rank deficiency from rigid-body modes needs constraints or a pseudoinverse."
**Related:** rank, nullspace, regularisation, pseudoinverse

### nullspace (kernel)
**Meaning:** Vectors x with Ax = 0, measuring non-uniqueness of solutions. Vectors that A almost maps to zero form the near-nullspace, which slows down iterative solvers.
**Usage:** "Remove the six-dimensional rigid-body nullspace before factorising."
**Related:** rank, deflation, near-nullspace, AMG

### range space / column space
**Meaning:** The subspace spanned by columns of A, containing attainable right-hand sides Ax.
**Usage:** "Project the load onto the range space; the rest is inconsistent residual."
**Related:** nullspace, orthogonal complement, projection, least squares

### orthogonal projection (projector)
**Meaning:** Mapping a vector onto a subspace along its orthogonal complement.
**Usage:** "Orthogonal projection onto the POD modes gives the ROM state."
**Related:** QR factorisation, POD, projector matrix, least squares

### blocked algorithm (cache-blocked LAPACK)
**Meaning:** Reformulating operations as Level-3 BLAS panels to exploit cache and vector units.
**Usage:** "Blocked LU spends most time in GEMM updates, near peak flops."
**Related:** BLAS Level 3, cache blocking, GEMM, panel factorisation

### panel factorisation / trailing update
**Meaning:** In blocked LU/QR, factoring a narrow panel (Level-2) then updating the trailing submatrix (Level-3).
**Usage:** "The panel factorisation is the serial bottleneck in blocked LU."
**Related:** blocked algorithm, LU factorisation, QR factorisation, look-ahead

### look-ahead (parallel blocked factorisation)
**Meaning:** Overlapping panel factorisations with trailing updates to hide latency in LAPACK-style algorithms.
**Usage:** "Look-ahead kept all cores busy during the dependent panel steps."
**Related:** panel factorisation, blocked algorithm, latency hiding, DAG scheduling

### out-of-core algorithm
**Meaning:** Algorithms processing matrices larger than RAM by streaming blocks from disk.
**Usage:** "Out-of-core QR handled the tall matrix our memory could not hold."
**Related:** blocked algorithm, TSQR, data movement, memory hierarchy

### TSQR (tall-skinny QR)
**Meaning:** Communication-avoiding QR for tall-skinny matrices by recursively reducing blocks up a tree.
**Usage:** "TSQR reduced the tall data matrix across nodes with minimal communication."
**Related:** QR factorisation, communication-avoiding algorithms, reduction tree

### communication-avoiding algorithm
**Meaning:** Algorithms restructured (e.g. 2.5D matmat) to minimise data movement on distributed memory.
**Usage:** "A 2.5D communication-avoiding GEMM replicated tiles to cut messages."
**Related:** blocked algorithm, collectives, latency, bandwidth

### vendor library optimisation (MKL / BLIS / OpenBLAS concepts)
**Meaning:** Hand-tuned kernels exploiting specific CPU/GPU microarchitectures behind BLAS/LAPACK APIs.
**Usage:** "Switching vendor library halved GEMM time with zero code changes."
**Related:** BLAS, LAPACK, GEMM, cuBLAS

### cuBLAS / cuSOLVER (GPU BLAS/LAPACK)
**Meaning:** GPU-accelerated BLAS and LAPACK-equivalent libraries for dense linear algebra on devices.
**Usage:** "cuSOLVER's Cholesky matched the CPU factorisation at a tenth of the time."
**Related:** CUDA, GEMM, vendor libraries, GPU offloading

### MAGMA (matrix algebra on GPU and multicore)
**Meaning:** Hybrid CPU-GPU LAPACK implementations splitting panel work to CPUs and updates to GPUs.
**Usage:** "MAGMA's hybrid LU kept the GPU fed during panel factorisation."
**Related:** cuSOLVER, blocked algorithm, hybrid parallelism, look-ahead

### ScaLAPACK (scalable LAPACK)
**Meaning:** Distributed-memory LAPACK routines over MPI block-cyclic data distributions.
**Usage:** "ScaLAPACK distributed the dense solve over the whole machine."
**Related:** LAPACK, block-cyclic distribution, MPI, dense solvers

### block-cyclic distribution
**Meaning:** Data layout cycling blocks of columns/rows across processors for load balance in dense factorisations.
**Usage:** "Block-cyclic distribution balanced the trailing updates across ranks."
**Related:** ScaLAPACK, domain decomposition, load balancing, panel factorisation

### sparse direct solver (sparse LU/Cholesky, multifrontal)
**Meaning:** Exact sparse factorisation solvers (SuperLU/MUMPS/PARDISO concepts) handling fill-in via ordering.
**Usage:** "A multifrontal sparse direct solver factorises the 3D elasticity system."
**Related:** LU factorisation, Cholesky factorisation, ordering, fill-in

### multifrontal method
**Meaning:** Sparse elimination organising frontal matrices as a tree for cache-efficient factorisation.
**Usage:** "Multifrontal ordering collapsed the factorisation into dense supernodes."
**Related:** sparse direct solver, supernode, assembly tree, fill-in

### supernode (dense submatrix in sparse factorisation)
**Meaning:** Dense blocks within sparse factors arising from identical sparsity patterns of adjacent columns.
**Usage:** "Exploiting supernodes turned sparse updates into GEMM calls."
**Related:** multifrontal method, blocked algorithm, sparse direct solver

### supernodal / left-looking / right-looking factorisation
**Meaning:** Factorisation variants traversing columns in different orders affecting cache and parallelism.
**Usage:** "Right-looking updates parallelise better; left-looking is more memory lean."
**Related:** multifrontal method, supernode, parallelism, cache blocking

### iterative refinement
**Meaning:** Improving a computed solution by solving for the residual correction repeatedly, often in mixed precision.
**Usage:** "Iterative refinement in working precision recovered the factorisation's lost digits."
**Related:** residual, mixed precision, backward error, LU factorisation

### backward error / forward error
**Meaning:** Backward error measures the perturbed problem solved exactly; forward error the solution error itself.
**Usage:** "Small backward error with large forward error points to conditioning, not the algorithm."
**Related:** conditioning, iterative refinement, residual, stability

### growth factor (LU)
**Meaning:** Ratio of largest intermediate entry to largest original entry during Gaussian elimination.
**Usage:** "Partial pivoting bounded the growth factor nicely on this matrix."
**Related:** LU factorisation, pivoting, stability, backward error

### equilibrisation / scaling (row/column equilibration)
**Meaning:** Diagonal scaling so rows/columns have unit norm before factorisation.
**Usage:** "Equilibrate before LU; unscaled rows wrecked pivoting choices."
**Related:** diagonal scaling, pivoting, conditioning, sparse direct solver

### matrix balancing (Osborne balancing)
**Meaning:** Diagonal similarity scaling for eigenvalue problems reducing norm disparity.
**Usage:** "Balance before the nonsymmetric eigensolver or tiny eigenvalues vanish."
**Related:** nonsymmetric eigenvalue problem, diagonal scaling, Schur decomposition

### Hessenberg / tridiagonal matrix (banded form)
**Meaning:** Near-triangular structured forms arising in reductions and banded solvers.
**Usage:** "The banded solver exploits the tridiagonal structure left by reduction."
**Related:** Hessenberg reduction, tridiagonalisation, banded solver

### banded matrix / band solver
**Meaning:** Matrices with nonzeros confined near the diagonal, solved by band Cholesky/LU storage.
**Usage:** "The band solver beats sparse overhead for this one-dimensional chain."
**Related:** bandwidth, profile solver, sparse matrix, ordering

### Toeplitz matrix / circulant matrix
**Meaning:** Structured matrices constant along diagonals (Toeplitz) or cyclically (circulant), enabling FFT-based solvers.
**Usage:** "Circulant embedding diagonalises the Toeplitz system with FFTs."
**Related:** FFT, structured matrices, preconditioner, convolution

### Hankel matrix
**Meaning:** Matrices constant along anti-diagonals arising in moment and system-identification problems.
**Usage:** "The Hankel matrix's singular values revealed the system order."
**Related:** SVD, structured matrices, system identification, ERA

### Kronecker product / tensor structure
**Meaning:** Product constructions forming operators on tensor-product spaces efficiently without explicit formation.
**Usage:** "Kronecker structure lets us apply the 3D operator as three 1D sweeps."
**Related:** tensor methods, matrix-free methods, separable operators, ADI splitting

### Sylvester / Lyapunov equation
**Meaning:** Matrix equations AX + XB = C (Sylvester) and AX + X Aᵀ = -Q (Lyapunov) in control and balanced truncation.
**Usage:** "Solve the Lyapunov equation to balance the reduced control model."
**Related:** Bartels-Stewart algorithm, Schur decomposition, reduced-order models, control

### Bartels-Stewart algorithm
**Meaning:** Schur-based method solving Sylvester/Lyapunov equations via triangular back substitution.
**Usage:** "Bartels-Stewart reduced the Lyapunov equation to triangular solves."
**Related:** Sylvester equation, Schur decomposition, back substitution

### matrix sign function / matrix exponential
**Meaning:** Functions of matrices defined via spectral mapping, computed by scaling-and-squaring Padé methods.
**Usage:** "Scaling-and-squaring with Padé approximants evaluates the matrix exponential."
**Related:** exponential integrator, Padé approximation, scaling and squaring, ODE solvers

### scaling and squaring
**Meaning:** Computing matrix functions by scaling the argument down, approximating, then repeated squaring.
**Usage:** "Scaling and squaring handles the stiff exponential without overflow."
**Related:** matrix exponential, Padé approximation, exponential integrator

### Padé approximant
**Meaning:** Rational approximations to exp(A) used in matrix exponential algorithms.
**Usage:** "A (13,13) Padé approximant gave machine-precision exponentials."
**Related:** scaling and squaring, matrix exponential, rational approximation

### matrix-free eigensolver / matvec-only
**Meaning:** Eigen/linear solvers needing only matrix-vector products, never formed matrices.
**Usage:** "Matvec-only Arnoldi fits the implicit PDE operator perfectly."
**Related:** Arnoldi iteration, matrix-free methods, operator application, JFNK

### batched linear algebra (batched GEMM/Cholesky)
**Meaning:** Many small independent matrix operations executed together for GPU efficiency.
**Usage:** "Batched Cholesky factorises 10,000 small element matrices per launch."
**Related:** GEMM, Cholesky factorisation, GPU offloading, small-matrix kernels

### small-matrix / many-small-matrices problem
**Meaning:** Workloads of tiny dense operations where launch overhead dominates, needing batching/fusion.
**Usage:** "Fuse the many-small-matrices kernels or launch overhead eats the GPU."
**Related:** batched linear algebra, kernel launch, fusion, occupancy

### MAGMA / hybrid dense solver concepts
**Meaning:** Splitting dense factorisations between CPU panels and GPU bulk updates.
**Usage:** "Hybrid dense solvers hide the latency-bound panel on the CPU."
**Related:** look-ahead, panel factorisation, GPU offloading, blocked algorithm

### low-rank approximation (rank-k approximation)
**Meaning:** Approximating a matrix by its top-k singular components, minimising Frobenius/spectral error.
**Usage:** "A rank-50 low-rank approximation stored the covariance in megabytes."
**Related:** SVD, truncated SVD, randomised SVD, compression

### randomised SVD / randomised range finder
**Meaning:** Sketching-based randomised algorithms approximating dominant singular subspaces cheaply.
**Usage:** "Randomised SVD got the POD basis without forming the full Gram matrix."
**Related:** low-rank approximation, SVD, sketching, POD

### sketching (randomised numerical linear algebra)
**Meaning:** Random projections compressing linear-algebra problems while preserving geometry approximately.
**Usage:** "Sketching reduced the least-squares problem to a tenth its width."
**Related:** randomised SVD, Johnson-Lindenstrauss, least squares, compression

### CUR decomposition / interpolative decomposition
**Meaning:** Low-rank factorisations selecting actual rows/columns for interpretability.
**Usage:** "Interpolative decomposition chose representative snapshot columns for the ROM."
**Related:** low-rank approximation, SVD, POD, column pivoting

### pivoted QR (QR with column pivoting)
**Meaning:** QR sorting columns by independence to reveal rank and stable bases.
**Usage:** "Pivoted QR exposed the rank deficiency the plain QR hid."
**Related:** QR factorisation, rank, column pivoting, least squares

### complete orthogonal decomposition (COD)
**Meaning:** U/V orthogonal reduction revealing minimum-norm solutions for singular systems.
**Usage:** "COD handled the singular least-squares problem directly."
**Related:** SVD, pseudoinverse, rank, orthogonalisation

### polar decomposition
**Meaning:** Factorising A = UP with unitary U and positive-semidefinite P, nearest orthogonal factor.
**Usage:** "Polar decomposition extracts the rotation from the deformation gradient."
**Related:** SVD, orthogonalisation, continuum mechanics, nearest orthogonal matrix

### polar factor in hyperelasticity / rotation extraction
**Meaning:** Splitting deformation into rotation and stretch via polar decomposition.
**Usage:** "The polar factor gave the rotation tensor for the objective stress update."
**Related:** polar decomposition, hyperelastic model, finite deformation

### tensor decomposition (CP/Tucker)
**Meaning:** Low-rank factorisations of multidimensional arrays generalising SVD.
**Usage:** "Tucker decomposition compressed the 4-D field database tenfold."
**Related:** low-rank approximation, tensor methods, HOSVD, compression

### HOSVD (higher-order SVD)
**Meaning:** Tucker decomposition via SVDs of matrix unfoldings of a tensor.
**Usage:** "HOSVD truncated each mode of the ensemble tensor separately."
**Related:** tensor decomposition, SVD, unfoldings, Tucker form

### sparse QR / sparse SVD solvers
**Meaning:** Factorisations exploiting sparsity to compute QR/SVD of large sparse matrices.
**Usage:** "Sparse QR handled the rectangular Jacobian the normal equations ruined."
**Related:** QR factorisation, sparse matrix, SPQR concepts, least squares

### SuiteSparse / sparse library concepts
**Meaning:** High-quality sparse-matrix libraries (ordering, factorisation, QR) used across scientific codes.
**Usage:** "Link the sparse library rather than maintaining our own ordering code."
**Related:** sparse direct solver, ordering, vendor libraries, multifrontal method

### eigen solver selection (dense vs sparse drivers)
**Meaning:** Choosing LAPACK dense drivers versus ARPACK-style sparse iterative drivers by matrix size/structure.
**Usage:** "Dense drivers for 2000², Lanczos beyond that: eigen solver selection rules."
**Related:** LAPACK, Arnoldi iteration, Lanczos method, sparse matrix
