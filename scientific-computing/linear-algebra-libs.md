# Linear Algebra Libraries and Methods

### BLAS (Basic Linear Algebra Subprograms)
**Meaning:** Standard specifications for low-level vector/matrix operations (dot, matvec, matmat) at three levels.
**Usage:** "BLAS Level-3 matmat is where the dense solver spends 90% of its flops."
**Related:** LAPACK, optimized kernels, GEMM, vendor libraries
**Plain:** BLAS is a standard set of basic routines for vector and matrix math, such as multiplying and adding, grouped into three levels.
**Simple:** A shared kitchen toolkit: everyone agrees what 'whisk' and 'knead' mean, so any recipe works with any brand of tools.

### BLAS Level 1 / 2 / 3
**Meaning:** Level 1 vector ops, Level 2 matrix-vector ops, Level 3 matrix-matrix ops with quadratic computation per datum.
**Usage:** "Prefer a Level-3 BLAS formulation; Level-2 is memory bound."
**Related:** BLAS, GEMM, roofline model, memory bandwidth
**Plain:** BLAS Level 1 handles vector operations, Level 2 handles matrix-times-vector, and Level 3 handles matrix-times-matrix, which does the most calculation for each number it loads.
**Simple:** Level 1: compare two shopping lists. Level 2: price one list at every store. Level 3: price every list at every store.

### GEMM (general matrix-multiply)
**Meaning:** The BLAS operation C = αAB + βC, the canonical high-performance dense kernel.
**Usage:** "Tune GEMM tile sizes until it hits 80% of peak flops."
**Related:** BLAS Level 3, dgemm/sgemm, matmat, cache blocking
**Plain:** GEMM is the standard routine that multiplies two matrices, scales the result and adds it to a third matrix. It is the classic benchmark for fast number-crunching.
**Simple:** Multiply a price table by an order table to get totals, then add those onto last week's running-totals sheet.

### GEMV / GER (matrix-vector, rank-1 update)
**Meaning:** Level-2 BLAS operations applying a matrix to a vector or updating a matrix by an outer product.
**Usage:** "GEMV is memory-bound, so bandwidth, not flops, sets its ceiling."
**Related:** BLAS, matvec, memory bandwidth, roofline model
**Plain:** GEMV multiplies a grid of numbers by a list of numbers. GER adds to a grid the results of multiplying every number in one list by every number in another list.
**Simple:** Multiply each item's price by how many you bought to get costs; or fill a grid, each cell a row label times a column label.

### dot product (DDOT)
**Meaning:** The Level-1 BLAS inner product summing pairwise products of two vectors.
**Usage:** "Every CG iteration pays two dot products over the full mesh."
**Related:** BLAS, reduction, allreduce, norm
**Plain:** A dot product multiplies matching entries of two lists of numbers and adds all those products into one number.
**Simple:** Three apples at two dollars and four pears at one dollar: multiply each pair, add them up, and you get ten dollars.

### LAPACK (Linear Algebra PACKage)
**Meaning:** Routines for linear systems, least squares, and eigenproblems built on BLAS.
**Usage:** "Call LAPACK's dgesv for the dense solve; our hand-rolled LU was slower."
**Related:** BLAS, LU factorisation, QR factorisation, SVD
**Plain:** LAPACK is a library of routines for solving systems of equations, fitting data and finding special values of matrices, built on top of BLAS.
**Simple:** A toolbox of ready-made recipes for big math puzzles, so nobody has to invent the steps from scratch.

### dense matrix / dense storage
**Meaning:** Matrices stored with every entry, appropriate when most entries are nonzero.
**Usage:** "Dense storage wastes memory once sparsity passes a few percent."
**Related:** sparse matrix, CSR, storage format, fill-in
**Plain:** A dense matrix stores every single entry, including zeros. That suits grids where most of the numbers are not zero.
**Simple:** A seating chart with a box for every seat, because nearly every seat is taken, so writing out all the boxes is worth it.

### sparse matrix
**Meaning:** Matrices with mostly zero entries stored by their nonzero pattern and values.
**Usage:** "Store the FEM stiffness as a sparse matrix, not a dense array."
**Related:** CSR/CSC, sparse storage, graph structure, direct solvers
**Plain:** A sparse matrix is a grid of numbers that is mostly zeros, so only the non-zero values and their positions are stored.
**Simple:** A school seating chart that only lists who sits where, instead of drawing every empty chair in the stadium.

### CSR format (compressed sparse row)
**Meaning:** Sparse storage listing row pointers, column indices, and values row by row.
**Usage:** "CSR format suits row-wise matvecs; CSC suits factorisations."
**Related:** sparse matrix, CSC format, COO format, SpMV
**Plain:** CSR format stores a sparse grid row by row: the non-zero values, their column numbers, and markers showing where each row starts in that list.
**Simple:** A phone book listing only filled seats per row: row starts here, seat 3 holds Ana, seat 9 holds Ben.

### CSC format (compressed sparse column)
**Meaning:** Column-oriented compressed sparse storage, natural for column operations and factorisation.
**Usage:** "Convert CSR to CSC before calling the sparse direct solver."
**Related:** CSR format, sparse matrix, LU factorisation
**Plain:** CSC format stores a sparse grid column by column: the non-zero values, their row numbers, and markers for where each column starts. It suits column-based work.
**Simple:** A parking lot list sorted by lane: lane one has cars in spots 2 and 7, lane two has one in spot 4.

### COO format (coordinate format)
**Meaning:** Sparse storage as explicit (row, column, value) triplets, easy to assemble.
**Usage:** "Assemble in COO, then compress to CSR for the solve."
**Related:** CSR format, assembly, sparse matrix, triplets
**Plain:** COO format stores each non-zero entry of a sparse grid as a simple row, column and value triple, which makes the grid easy to build up piece by piece.
**Simple:** A list of sticky notes saying 'row 2, column 5: 7'. Add a new note whenever you find another value.

### ELLPACK / blocked sparse formats
**Meaning:** Sparse formats storing fixed-length rows, aiding vectorisation on regular patterns.
**Usage:** "ELLPACK vectorises well because every row has the same length."
**Related:** CSR format, SpMV, SIMD, GPU kernels
**Plain:** ELLPACK stores a sparse grid as rows padded to the same length, which lets processors work on several rows in lockstep when rows have similar numbers of values.
**Simple:** Every egg carton holds exactly six slots, with empty slots filled by blanks, so a machine can fill all cartons in the same rhythm.

### SpMV (sparse matrix-vector product)
**Meaning:** Multiplying a sparse matrix by a vector, the memory-bound kernel dominating iterative solvers.
**Usage:** "SpMV bandwidth utilization, not peak flops, predicts CG runtime."
**Related:** CSR format, memory bandwidth, GEMV, Krylov methods
**Plain:** SpMV multiplies a mostly-zero grid by a list of numbers. Its speed is limited by how fast memory delivers data, and it dominates many step-by-step equation solvers.
**Simple:** Computing a bill from a huge menu where most dishes weren't ordered. Fetching the few orders takes longer than the adding.

### SpMM (sparse matrix-matrix product)
**Meaning:** Multiplying sparse matrices, used in graph algorithms and sparse factorizations/precursors.
**Usage:** "SpMM forms the triple product in AMG coarse operators."
**Related:** SpMV, sparse matrix, AMG, Galerkin coarse operator
**Plain:** SpMM multiplies one mostly-zero grid by another. It shows up in network and graph calculations and in preparing large equation solvers.
**Simple:** Combining two friend lists to find friends-of-friends: most people don't know each other, so most pairs are skipped.

### LU factorisation (LU decomposition)
**Meaning:** Factorising A = PLU with permutations, enabling solves for multiple right-hand sides.
**Usage:** "Reuse one LU factorisation for all thirty load cases."
**Related:** LAPACK, Gaussian elimination, pivoting, Cholesky factorisation
**Plain:** LU factorisation splits a grid of numbers into two simpler grids, one with entries only below the diagonal and one only above, plus row swaps. The same system can then be solved cheaply for many answer lists.
**Simple:** You build a conversion chart once, with effort. After that, every new order is a quick lookup, with no redoing the hard work.

### Gaussian elimination
**Meaning:** Row-reduction algorithm producing triangular systems for direct linear solves.
**Usage:** "Gaussian elimination with partial pivoting is the dense baseline."
**Related:** LU factorisation, pivoting, back substitution, direct solver
**Plain:** Gaussian elimination solves a set of equations by subtracting multiples of rows from each other until the system becomes triangular and easy to solve.
**Simple:** Two equations about apples and pears: subtract one from the other so pears vanish, find apples, then work back to pears.

### forward/back substitution
**Meaning:** Solving triangular systems by successive substitution after factorisation.
**Usage:** "Forward substitution for Ly=b, then back substitution for Ux=y."
**Related:** LU factorisation, triangular solve, TRSM
**Plain:** Forward and back substitution solve triangular systems one unknown at a time: forward starts from the top, back starts from the bottom, each using answers already found.
**Simple:** A clue chain: the first clue gives one number, which unlocks the next clue, then the next, down the list.

### TRSM (triangular solve with multiple RHS)
**Meaning:** Level-3 BLAS solving triangular systems against matrix right-hand sides.
**Usage:** "Blocked TRSM replaced thousands of single triangular solves."
**Related:** BLAS Level 3, LU factorisation, blocked algorithms
**Plain:** TRSM is a BLAS routine that solves a triangular system (equations where each adds just one new unknown) for many answer lists at once, rather than one list at a time.
**Simple:** Instead of working out one student's grade at a time, a teacher applies the same method down the whole stack in one pass.

### QR factorisation (QR decomposition)
**Meaning:** Factorising A = QR with orthogonal Q, used for least squares and stable solves.
**Usage:** "Use QR rather than normal equations for the ill-conditioned fit."
**Related:** Householder reflections, least squares, orthogonalisation, Gram-Schmidt
**Plain:** QR factorisation rewrites a matrix as Q, whose columns are perpendicular unit-length directions, times R, an upper triangular matrix. It gives stable answers for fitting and solving.
**Simple:** Straightening a crooked shelf: first square up the directions, then record how far each item sits along them.

### Householder reflection
**Meaning:** Orthogonal transformations zeroing subdiagonal entries to compute QR factorisations.
**Usage:** "Householder QR is backward stable where classical Gram-Schmidt is not."
**Related:** QR factorisation, orthogonalisation, LAPACK
**Plain:** A Householder reflection is a mirror-like transformation that zeroes out the entries below the diagonal of a column, one column at a time, to build a QR factorisation.
**Simple:** Tilting a mirror so a sunbeam lands exactly on one spot on the wall, leaving the others dark.

### modified Gram-Schmidt
**Meaning:** A numerically improved Gram-Schmidt orthogonalisation used in Arnoldi and QR.
**Usage:** "Modified Gram-Schmidt with reorthogonalisation kept Arnoldi vectors orthogonal."
**Related:** Gram-Schmidt orthogonalisation, Arnoldi iteration, QR factorisation
**Plain:** Modified Gram-Schmidt builds perpendicular directions one at a time but removes overlaps step by step, which keeps rounding errors smaller than the classical version.
**Simple:** Straightening books one by one, re-checking each against the shelf you just fixed, instead of against the original messy pile.

### Gram-Schmidt orthogonalisation (classical/recursive)
**Meaning:** Constructing orthonormal bases by subtracting projections onto previous vectors.
**Usage:** "Classical Gram-Schmidt lost orthogonality; use Householder instead."
**Related:** modified Gram-Schmidt, QR factorisation, Arnoldi iteration
**Plain:** Gram-Schmidt turns a set of directions into perpendicular unit-length ones by subtracting from each new direction the parts that point along the earlier ones.
**Simple:** Two arrows lean together. Shave off the part of the second that follows the first, leaving it pointing straight sideways.

### Cholesky factorisation (Cholesky decomposition)
**Meaning:** Factorising symmetric positive-definite A = LLᵀ exploiting structure for speed and definiteness checks.
**Usage:** "Cholesky confirms positive-definiteness while solving twice as fast as LU."
**Related:** LU factorisation, symmetric positive-definite, LDLᵀ factorisation, POTRF
**Plain:** Cholesky factorisation splits a symmetric, positive-definite matrix into a lower triangular matrix times its mirror image. It is faster than general methods and fails if the matrix isn't positive-definite.
**Simple:** Folding a symmetric paper heart: cut only one half, unfold, and the other half matches automatically.

### LDLᵀ factorisation (Bunch-Kaufman)
**Meaning:** Symmetric indefinite factorisation A = LDLᵀ with 1×1 and 2×2 pivots.
**Usage:** "Use LDLᵀ for the indefinite saddle-point matrix where Cholesky fails."
**Related:** Cholesky factorisation, symmetric indefinite, pivoting, saddle-point problem
**Plain:** LDLᵀ factorisation breaks a mirror-symmetric grid of numbers into a triangular piece, a middle of small blocks and its mirror. Picking one-by-one or two-by-two pivots (chosen entries) keeps it stable where simpler methods fail.
**Simple:** Packing a lopsided stack of crates: usually one at a time, but some must be paired up so nothing tips over.

### singular value decomposition (SVD)
**Meaning:** Factorising A = UΣVᵀ revealing rank, conditioning, and best low-rank approximations.
**Usage:** "Truncate the SVD at the energy threshold to build the POD basis."
**Related:** eigendecomposition, POD, rank truncation, pseudoinverse
**Plain:** Singular value decomposition rewrites any matrix as a rotation, a stretch, and another rotation. The stretch amounts reveal its rank, its sensitivity, and its best simpler approximations.
**Simple:** Squeezing a ball of dough into an oval: the longest and shortest stretches tell you everything about the squish.

### eigendecomposition (eigenvalue decomposition)
**Meaning:** Writing A = XΛX⁻¹ from eigenvalues/eigenvectors, valid for diagonalisable matrices.
**Usage:** "Eigendecomposition of the symmetric matrix gives all modal frequencies."
**Related:** eigenvalue problem, SVD, spectral theorem, normal matrix
**Plain:** Eigendecomposition writes a matrix in terms of its eigenvalues and eigenvectors (directions it only stretches). It works only for matrices with enough independent such directions.
**Simple:** Pulling a rubber sheet: certain arrows drawn on it only get longer, never turn. Those arrows describe the whole pull.

### eigenvalue problem (eigenproblem)
**Meaning:** Finding λ, x with Ax = λx, central to vibration, stability, and quantum calculations.
**Usage:** "The smallest eigenproblem drives the buckling load prediction."
**Related:** eigendecomposition, Arnoldi iteration, Lanczos method, Rayleigh quotient
**Plain:** An eigenvalue problem asks for directions that a matrix only stretches and by how much. It underlies studies of vibration, stability and quantum physics.
**Simple:** Strum a guitar string and it settles into certain natural wobbles, each with its own pitch.

### symmetric eigenvalue problem
**Meaning:** Eigenproblems for symmetric/Hermitian matrices solvable by orthogonal transformations.
**Usage:** "Use the symmetric driver; it guarantees real eigenvalues and orthogonal vectors."
**Related:** eigendecomposition, Lanczos method, tridiagonalisation
**Plain:** A symmetric eigenvalue problem uses a matrix that mirrors across its diagonal. Its stretch factors are always real and its special directions can be made perpendicular.
**Simple:** A square rubber sheet stretched evenly: its stretch directions sit at right angles and show no twisting.

### nonsymmetric eigenvalue problem
**Meaning:** Eigenproblems for general matrices which may have complex eigenvalues and ill-conditioned vectors.
**Usage:** "The nonsymmetric eigenproblem needed balancing and Schur reordering."
**Related:** Schur decomposition, Hessenberg reduction, eigenvalue problem
**Plain:** A nonsymmetric eigenvalue problem uses a general matrix. Its stretch factors may be complex numbers, and its special directions can be very sensitive to small changes.
**Simple:** A spinning, lopsided top wobbles in swirling ways, and a tiny nudge changes its wobble a lot.

### Schur decomposition (QR algorithm)
**Meaning:** Unitary reduction A = QTQᴴ to quasi-triangular form exposing eigenvalues on the diagonal.
**Usage:** "Schur decomposition separates the wanted eigenvalues for modal control design."
**Related:** nonsymmetric eigenvalue problem, QR algorithm, Hessenberg form
**Plain:** Schur decomposition rotates a matrix into an almost upper-triangular form, putting its eigenvalues along the diagonal. The QR algorithm is the usual way to compute it.
**Simple:** Tidying a messy grid of numbers until all the important ones line up along one slanted edge.

### Hessenberg reduction
**Meaning:** Similarity reduction to upper Hessenberg form preserving eigenvalues with orthogonal transformations.
**Usage:** "Hessenberg reduction is the first step of the QR eigenvalue algorithm."
**Related:** Schur decomposition, Arnoldi iteration, tridiagonalisation
**Plain:** Hessenberg reduction transforms a matrix into a form with zeros below the first sub-diagonal, keeping its eigenvalues unchanged. It is the first step of the QR eigenvalue method.
**Simple:** Clearing most clutter off the bottom shelves before deep cleaning, while every keepsake stays in the house.

### tridiagonalisation (Householder tridiagonal reduction)
**Meaning:** Reducing symmetric matrices to tridiagonal form for efficient eigenvalue computation.
**Usage:** "Tridiagonalise first, then the QR iteration is an order cheaper."
**Related:** symmetric eigenvalue problem, Lanczos method, Hessenberg reduction
**Plain:** Tridiagonalisation reduces a symmetric matrix to one with values only on the main diagonal and the two neighbouring lines, making eigenvalue calculations much cheaper.
**Simple:** Squeezing a crowded party into one hallway where each person only talks to the people right beside them.

### Lanczos method (Lanczos iteration)
**Meaning:** Building an orthonormal basis of a Krylov subspace for symmetric eigenvalue problems, tridiagonalising implicitly.
**Usage:** "Lanczos finds the extremal eigenvalues while matvecs dominate."
**Related:** Arnoldi iteration, Krylov subspace method, eigenvalue problem, Ritz values
**Plain:** The Lanczos method builds a set of perpendicular directions step by step from repeated matrix multiplication, to estimate eigenvalues of symmetric matrices without handling the whole matrix.
**Simple:** Tapping a bell again and again and listening closely, to learn its loudest and deepest tones without measuring the whole bell.

### Arnoldi iteration
**Meaning:** Generalisation of Lanczos building an orthonormal Krylov basis and upper-Hessenberg projection.
**Usage:** "Arnoldi with implicit restart targeted the eigenvalues near the imaginary axis."
**Related:** Lanczos method, GMRES, Krylov subspace method, Ritz values
**Plain:** Arnoldi iteration extends Lanczos to general matrices, building perpendicular directions step by step and a smaller nearly-triangular matrix whose eigenvalues approximate the big one's.
**Simple:** Sketching a huge mural on a postcard; the postcard's main shapes hint at the mural's main shapes.

### implicitly restarted Arnoldi (ARPACK-style)
**Meaning:** Restarting Arnoldi while selectively discarding unwanted Ritz vectors to converge wanted eigenpairs.
**Usage:** "Implicitly restarted Arnoldi converged the interior eigenvalues we targeted."
**Related:** Arnoldi iteration, shift-invert, eigenvalue problem, Ritz values
**Plain:** Implicitly restarted Arnoldi repeatedly restarts the Arnoldi process while throwing away unwanted approximations, so it homes in on the specific eigenvalues you want.
**Simple:** Panning for gold: each round you dump the plain pebbles and keep the shiny bits, until only gold remains.

### Ritz value / Ritz vector
**Meaning:** Eigenvalue/eigenvector approximations from projecting A onto a Krylov subspace.
**Usage:** "Watch the Ritz values converge from the outside of the spectrum inward."
**Related:** Arnoldi iteration, Lanczos method, Rayleigh-Ritz projection
**Plain:** Ritz values and Ritz vectors are approximate eigenvalues and eigenvectors found by squeezing a matrix down onto a smaller set of directions.
**Simple:** Guessing a song's main notes from a short clip; the guesses sharpen as the clip gets longer.

### Rayleigh quotient
**Meaning:** xᴴAx / xᴴx, the best eigenvalue estimate for a given vector and bound for symmetric problems.
**Usage:** "Minimising the Rayleigh quotient over the subspace is LOBPCG's core."
**Related:** eigenvalue problem, Rayleigh-Ritz, LOBPCG, Ritz values
**Plain:** The Rayleigh quotient takes a guessed direction and gives the best eigenvalue estimate for it. For symmetric matrices, it also bounds the true eigenvalues.
**Simple:** Pushing a swing at a guessed rhythm tells you how close you are to its natural swinging speed.

### LOBPCG (locally optimal block preconditioned CG)
**Meaning:** Block eigenvalue solver combining preconditioned CG with Rayleigh-Ritz subspace minimisation.
**Usage:** "LOBPCG with AMG preconditioning won for the clustered smallest eigenvalues."
**Related:** Rayleigh quotient, preconditioner, block methods, eigenvalue problem
**Plain:** LOBPCG finds several eigenvalues at once by combining a guided step-by-step equation solver with picking the best combination of current guesses each round.
**Simple:** A group of hikers scouts several valleys together, each round moving toward whichever paths dropped lowest.

### Jacobi-Davidson method
**Meaning:** An iterative eigen-solver correcting Ritz vectors with preconditioned correction equations.
**Usage:** "Jacobi-Davidson targeted interior eigenvalues shift-invert style."
**Related:** Arnoldi iteration, correction equation, preconditioner, eigenvalue problem
**Plain:** The Jacobi-Davidson method improves approximate eigenvectors step by step by solving a correction equation, using an approximate helper solver to speed things up.
**Simple:** Tuning a guitar string: hear how far off it is, turn the peg by an estimated amount, and repeat.

### shift-and-invert (spectral transformation)
**Meaning:** Solving (A - σI)⁻¹x = θx to map wanted eigenvalues near σ to dominant ones.
**Usage:** "Shift-and-invert around the buckling shift isolated that single mode."
**Related:** implicitly restarted Arnoldi, eigenvalue problem, sparse direct solver
**Plain:** Shift-and-invert transforms an eigenvalue problem so that eigenvalues near a chosen target become the largest ones, which standard methods find most easily.
**Simple:** To find shoppers near aisle five, you hand out bigger name tags the closer they stand, then spot the biggest tags.

### deflation (eigenvalue deflation)
**Meaning:** Removing converged eigenpairs from subsequent searches so they are not recomputed.
**Usage:** "Deflate each converged mode before restarting for the next cluster."
**Related:** implicitly restarted Arnoldi, Lanczos method, nullspace
**Plain:** Deflation removes eigenvalue-and-vector pairs that are already found, so later searches don't keep finding them again.
**Simple:** Crossing found words off a word-search grid so you stop circling the same ones.

### generalised eigenvalue problem (Ax = λBx)
**Meaning:** Eigenproblems with a second matrix B (often mass or stiffness) defining the pencil.
**Usage:** "The generalised problem Kφ = ω²Mφ gives structural frequencies."
**Related:** eigenvalue problem, mass matrix, stiffness matrix, QZ algorithm
**Plain:** A generalised eigenvalue problem involves two matrices, A and B, and asks for directions where A's effect equals a stretch factor times B's effect.
**Simple:** Comparing how springs push against how heavy the weights are, to find which bounce patterns balance both.

### QZ algorithm (generalised Schur)
**Meaning:** The generalised analogue of the QR algorithm solving pencil eigenproblems via Schur forms.
**Usage:** "QZ returns infinite eigenvalues cleanly for singular B."
**Related:** generalised eigenvalue problem, Schur decomposition, pencil
**Plain:** The QZ algorithm solves generalised eigenvalue problems with two matrices by reducing both to triangular-like forms at once, extending the QR algorithm.
**Simple:** Two tangled ropes straightened together, step for step, until their knots line up side by side.

### pseudoinverse (Moore-Penrose inverse)
**Meaning:** The minimum-norm least-squares inverse defined via SVD for singular or rectangular matrices.
**Usage:** "The pseudoinverse via truncated SVD regularised the rank-deficient calibration."
**Related:** SVD, least squares, regularisation, minimum-norm solution
**Plain:** The pseudoinverse acts like an inverse for matrices that have none, giving the smallest best-fit answer. It is built using singular value decomposition.
**Simple:** A recipe with missing amounts: you pick the gentlest guess that still comes closest to the dish you tasted.

### least-squares problem (linear least squares)
**Meaning:** Minimising ||Ax - b|| over x, solved stably via QR or SVD rather than normal equations.
**Usage:** "Solve the calibration as least squares with QR, never normal equations."
**Related:** QR factorisation, SVD, normal equations, overdetermined system
**Plain:** A least-squares problem looks for the answer that makes the gap between predicted and measured values as small as possible. It is solved reliably with QR or SVD.
**Simple:** Drawing one straight line through scattered dots on a chart so it passes as close as possible to all of them.

### normal equations (AᵀA x = Aᵀb)
**Meaning:** Forming symmetric positive-definite normal equations for least squares, squaring the condition number.
**Usage:** "Normal equations halved the cost but squared κ to 10^14."
**Related:** least-squares problem, conditioning, Cholesky factorisation
**Plain:** Normal equations turn a least-squares problem into a square symmetric system by multiplying both sides by the matrix's transpose. This makes sensitivity to rounding errors much worse.
**Simple:** A quick shortcut to the best-fit line that works, but tiny measuring slips now get blown up far bigger.

### conditioning / condition number (κ(A))
**Meaning:** Ratio of largest to smallest singular values bounding solution sensitivity to perturbations.
**Usage:** "κ(A) of 10^10 means we lose ten digits solving this system."
**Related:** SVD, round-off error, diagonal scaling, equilibration
**Plain:** The condition number is the ratio of a matrix's largest to smallest stretch factor. It bounds how much small input changes can change the solution.
**Simple:** A wobbly table: a tiny nudge to one leg sends your drink sliding far. A sturdy table barely moves.

### rank (matrix rank, numerical rank)
**Meaning:** Number of linearly independent rows/columns; numerically, singular values above a tolerance.
**Usage:** "Numerical rank dropped to 40 once singular values fell below tolerance."
**Related:** SVD, rank deficiency, truncation, pseudoinverse
**Plain:** Rank is the number of truly independent rows or columns in a matrix. Numerical rank counts only stretch factors larger than a chosen tolerance.
**Simple:** Three recipes where one is just double the other: you really only have two different recipes.

### rank deficiency / singular matrix
**Meaning:** Matrices with zero or negligible singular values lacking a unique exact solution.
**Usage:** "Rank deficiency from rigid-body modes needs constraints or a pseudoinverse."
**Related:** rank, nullspace, regularisation, pseudoinverse
**Plain:** A rank-deficient or singular matrix has some zero or tiny stretch factors, so its equations lack a single exact solution.
**Simple:** Two clues that say the same thing in different words. You can't pin down both unknowns from them.

### nullspace (kernel)
**Meaning:** Vectors x with Ax = 0, measuring non-uniqueness of solutions. Vectors that A almost maps to zero form the near-nullspace, which slows down iterative solvers.
**Usage:** "Remove the six-dimensional rigid-body nullspace before factorising."
**Related:** rank, deflation, near-nullspace, AMG
**Plain:** The nullspace is all vectors a matrix turns into zero, showing how solutions can differ. Vectors it nearly turns to zero form the near-nullspace, which slows step-by-step solvers.
**Simple:** A broken volume knob: any twist you make leaves the sound at zero, so all those different twists give the same silent result.

### range space / column space
**Meaning:** The subspace spanned by columns of A, containing attainable right-hand sides Ax.
**Usage:** "Project the load onto the range space; the rest is inconsistent residual."
**Related:** nullspace, orthogonal complement, projection, least squares
**Plain:** The column space is all results a matrix can produce by combining its columns. Only right-hand sides inside it have an exact solution.
**Simple:** With only red and blue paint, you can mix purples, but never any shade of yellow.

### orthogonal projection (projector)
**Meaning:** Mapping a vector onto a subspace along its orthogonal complement.
**Usage:** "Orthogonal projection onto the POD modes gives the ROM state."
**Related:** QR factorisation, POD, projector matrix, least squares
**Plain:** An orthogonal projection maps a vector onto a subspace by dropping straight down onto it, removing only the part that points perpendicular to it.
**Simple:** At noon, a pole's shadow falls directly beneath it on flat ground.

### blocked algorithm (cache-blocked LAPACK)
**Meaning:** Reformulating operations as Level-3 BLAS panels to exploit cache and vector units.
**Usage:** "Blocked LU spends most time in GEMM updates, near peak flops."
**Related:** BLAS Level 3, cache blocking, GEMM, panel factorisation
**Plain:** A blocked algorithm reorganises matrix work into chunks handled by matrix-times-matrix routines, so data stays in fast nearby memory and processor features are used fully.
**Simple:** Instead of fetching one grocery at a time, you carry a full basket and cook everything in it before going back.

### panel factorisation / trailing update
**Meaning:** In blocked LU/QR, factoring a narrow panel (Level-2) then updating the trailing submatrix (Level-3).
**Usage:** "The panel factorisation is the serial bottleneck in blocked LU."
**Related:** blocked algorithm, LU factorisation, QR factorisation, look-ahead
**Plain:** In blocked LU or QR, a narrow strip of columns is factored first, then the large remaining part of the matrix is updated using that strip.
**Simple:** Paint the trim around one edge carefully, then roll the big wall beside it in broad strokes.

### look-ahead (parallel blocked factorisation)
**Meaning:** Overlapping panel factorisations with trailing updates to hide latency in LAPACK-style algorithms.
**Usage:** "Look-ahead kept all cores busy during the dependent panel steps."
**Related:** panel factorisation, blocked algorithm, latency hiding, DAG scheduling
**Plain:** Look-ahead starts factoring the next narrow strip of a matrix while the big update from the previous strip is still running, hiding waiting time.
**Simple:** While the laundry dries, you already start sorting the next load into the washer.

### out-of-core algorithm
**Meaning:** Algorithms processing matrices larger than RAM by streaming blocks from disk.
**Usage:** "Out-of-core QR handled the tall matrix our memory could not hold."
**Related:** blocked algorithm, TSQR, data movement, memory hierarchy
**Plain:** An out-of-core algorithm handles matrices too big for main memory by loading pieces from disk, working on them, and writing them back.
**Simple:** Reading a huge encyclopedia one volume at a time because your desk holds only one book.

### TSQR (tall-skinny QR)
**Meaning:** Communication-avoiding QR for tall-skinny matrices by recursively reducing blocks up a tree.
**Usage:** "TSQR reduced the tall data matrix across nodes with minimal communication."
**Related:** QR factorisation, communication-avoiding algorithms, reduction tree
**Plain:** TSQR computes a QR factorisation for very tall, narrow matrices by factoring row chunks separately, then combining their results pairwise up a tree, cutting communication.
**Simple:** A tournament bracket: small groups each pick a winner, then winners face off until one champion remains.

### communication-avoiding algorithm
**Meaning:** Algorithms restructured (e.g. 2.5D matmat) to minimise data movement on distributed memory.
**Usage:** "A 2.5D communication-avoiding GEMM replicated tiles to cut messages."
**Related:** blocked algorithm, collectives, latency, bandwidth
**Plain:** A communication-avoiding algorithm is reorganised to move as little data as possible between processors or memory levels, even if that means some extra calculation.
**Simple:** Friends plan a trip in one long call instead of hundreds of short texts back and forth.

### vendor library optimisation (MKL / BLIS / OpenBLAS concepts)
**Meaning:** Hand-tuned kernels exploiting specific CPU/GPU microarchitectures behind BLAS/LAPACK APIs.
**Usage:** "Switching vendor library halved GEMM time with zero code changes."
**Related:** BLAS, LAPACK, GEMM, cuBLAS
**Plain:** Vendor libraries provide hand-tuned versions of standard BLAS and LAPACK routines, written for specific processors, while keeping the same function names and inputs.
**Simple:** Same recipe card, but a pro chef tweaks the timing for your exact oven so it cooks faster.

### cuBLAS / cuSOLVER (GPU BLAS/LAPACK)
**Meaning:** GPU-accelerated BLAS and LAPACK-equivalent libraries for dense linear algebra on devices.
**Usage:** "cuSOLVER's Cholesky matched the CPU factorisation at a tenth of the time."
**Related:** CUDA, GEMM, vendor libraries, GPU offloading
**Plain:** cuBLAS and cuSOLVER are NVIDIA libraries that run standard matrix routines, like those in BLAS and LAPACK, on graphics cards.
**Simple:** The same math toolbox, moved onto a graphics card so a thousand tiny helpers do the sums together.

### MAGMA (matrix algebra on GPU and multicore)
**Meaning:** Hybrid CPU-GPU LAPACK implementations splitting panel work to CPUs and updates to GPUs.
**Usage:** "MAGMA's hybrid LU kept the GPU fed during panel factorisation."
**Related:** cuSOLVER, blocked algorithm, hybrid parallelism, look-ahead
**Plain:** A math library that solves big grid-of-numbers problems using both the main processor and the graphics chip. The processor handles the small step-by-step parts while the graphics chip does the bulk updates.
**Simple:** In a kitchen, one cook carefully plans each next dish while a big team chops piles of vegetables all at once.

### ScaLAPACK (scalable LAPACK)
**Meaning:** Distributed-memory LAPACK routines over MPI block-cyclic data distributions.
**Usage:** "ScaLAPACK distributed the dense solve over the whole machine."
**Related:** LAPACK, block-cyclic distribution, MPI, dense solvers
**Plain:** A collection of standard routines for grid-of-numbers math that spreads the work across many separate computers. Each computer holds its own pieces of the data, and they pass messages to cooperate.
**Simple:** A huge jigsaw puzzle is split among friends at different tables, and they call across the room to match edges.

### block-cyclic distribution
**Meaning:** Data layout cycling blocks of columns/rows across processors for load balance in dense factorisations.
**Usage:** "Block-cyclic distribution balanced the trailing updates across ranks."
**Related:** ScaLAPACK, domain decomposition, load balancing, panel factorisation
**Plain:** A way to hand out chunks of a big table of numbers to many processors in rotation, so each keeps getting work as the calculation narrows toward one corner.
**Simple:** Dealing cards around the table in turn, so when the early cards are used up, everyone still holds some to play.

### sparse direct solver (sparse LU/Cholesky, multifrontal)
**Meaning:** Exact sparse factorisation solvers (SuperLU/MUMPS/PARDISO concepts) handling fill-in via ordering.
**Usage:** "A multifrontal sparse direct solver factorises the 3D elasticity system."
**Related:** LU factorisation, Cholesky factorisation, ordering, fill-in
**Plain:** A solver that finds an exact answer to a big equation system made mostly of zeros. It reorders the equations first so fewer zeros turn into nonzero values during the work.
**Simple:** Before unpacking moving boxes, you pick the order carefully so less clutter spills onto the empty floor.

### multifrontal method
**Meaning:** Sparse elimination organising frontal matrices as a tree for cache-efficient factorisation.
**Usage:** "Multifrontal ordering collapsed the factorisation into dense supernodes."
**Related:** sparse direct solver, supernode, assembly tree, fill-in
**Plain:** A way of solving large, mostly-zero equation systems by breaking the work into small solid blocks arranged as a tree. Results flow from the leaves upward, which makes good use of fast memory.
**Simple:** In a tournament, small matches happen first, and each winner moves up round by round until the final.

### supernode (dense submatrix in sparse factorisation)
**Meaning:** Dense blocks within sparse factors arising from identical sparsity patterns of adjacent columns.
**Usage:** "Exploiting supernodes turned sparse updates into GEMM calls."
**Related:** multifrontal method, blocked algorithm, sparse direct solver
**Plain:** While solving a mostly-zero equation system, neighboring columns sometimes share the exact same pattern of nonzero entries. They are grouped into one solid block that can be processed quickly together.
**Simple:** Several shelves with identical item layouts get packed into one box and carried in a single trip.

### supernodal / left-looking / right-looking factorisation
**Meaning:** Factorisation variants traversing columns in different orders affecting cache and parallelism.
**Usage:** "Right-looking updates parallelise better; left-looking is more memory lean."
**Related:** multifrontal method, supernode, parallelism, cache blocking
**Plain:** Different orders for working through the columns of a number table while solving equations: left-looking pulls in earlier results when needed, while right-looking pushes updates ahead. The order changes memory use and parallel work.
**Simple:** Painting a fence: either fix each new plank using the finished ones, or after each plank, prep all the remaining ones.

### iterative refinement
**Meaning:** Improving a computed solution by solving for the residual correction repeatedly, often in mixed precision.
**Usage:** "Iterative refinement in working precision recovered the factorisation's lost digits."
**Related:** residual, mixed precision, backward error, LU factorisation
**Plain:** After a first answer to an equation system, you measure how far it misses, solve for a correction, and add it. Repeating this sharpens the answer, often using cheaper, less precise math for parts.
**Simple:** You hang a picture, check the level, nudge it slightly, and check again until the bubble sits centered.

### backward error / forward error
**Meaning:** Backward error measures the perturbed problem solved exactly; forward error the solution error itself.
**Usage:** "Small backward error with large forward error points to conditioning, not the algorithm."
**Related:** conditioning, iterative refinement, residual, stability
**Plain:** Forward error is how far your computed answer is from the true one. Backward error asks how much the original problem would need to change for your answer to be exactly right.
**Simple:** Your scale shows 70. Forward error: how wrong that number is. Backward error: how much extra weight would make it right.

### growth factor (LU)
**Meaning:** Ratio of largest intermediate entry to largest original entry during Gaussian elimination.
**Usage:** "Partial pivoting bounded the growth factor nicely on this matrix."
**Related:** LU factorisation, pivoting, stability, backward error
**Plain:** While solving equations by elimination, numbers can swell. The growth factor compares the largest number appearing mid-calculation to the largest in the original table; big growth signals rounding trouble.
**Simple:** You start counting small coin piles, but midway one pile becomes enormous, and you're far more likely to miscount it.

### equilibrisation / scaling (row/column equilibration)
**Meaning:** Diagonal scaling so rows/columns have unit norm before factorisation.
**Usage:** "Equilibrate before LU; unscaled rows wrecked pivoting choices."
**Related:** diagonal scaling, pivoting, conditioning, sparse direct solver
**Plain:** Before solving, each row or column of a table of numbers is multiplied by a factor so they all have similar size. This keeps huge or tiny rows from misleading later choices.
**Simple:** Before comparing recipes, you rescale each to serve four, so one giant party recipe doesn't look most important.

### matrix balancing (Osborne balancing)
**Meaning:** Diagonal similarity scaling for eigenvalue problems reducing norm disparity.
**Usage:** "Balance before the nonsymmetric eigensolver or tiny eigenvalues vanish."
**Related:** nonsymmetric eigenvalue problem, diagonal scaling, Schur decomposition
**Plain:** Before finding a table's eigenvalues (key numbers describing how it stretches things), rows and columns are rescaled in matching pairs. The eigenvalues stay the same, but uneven sizes shrink, so rounding hurts less.
**Simple:** You move two kids along a seesaw until it sits level, without changing who they are or what they weigh.

### Hessenberg / tridiagonal matrix (banded form)
**Meaning:** Near-triangular structured forms arising in reductions and banded solvers.
**Usage:** "The banded solver exploits the tridiagonal structure left by reduction."
**Related:** Hessenberg reduction, tridiagonalisation, banded solver
**Plain:** Tables of numbers that are nearly triangular: tridiagonal ones have nonzero values only on the main diagonal and its two neighbours. Many methods reshape a table this way because it is quicker to solve.
**Simple:** On a seating chart, each guest is linked only to themselves and the person on each side; every other pair stays blank.

### banded matrix / band solver
**Meaning:** Matrices with nonzeros confined near the diagonal, solved by band Cholesky/LU storage.
**Usage:** "The band solver beats sparse overhead for this one-dimensional chain."
**Related:** bandwidth, profile solver, sparse matrix, ordering
**Plain:** A table of numbers whose nonzero values stay in a narrow strip around the diagonal. A band solver stores and processes only that strip, skipping everything outside it.
**Simple:** On a street, each neighbor only chats with the houses on either side, so you only track those conversations.

### Toeplitz matrix / circulant matrix
**Meaning:** Structured matrices constant along diagonals (Toeplitz) or cyclically (circulant), enabling FFT-based solvers.
**Usage:** "Circulant embedding diagonalises the Toeplitz system with FFTs."
**Related:** FFT, structured matrices, preconditioner, convolution
**Plain:** Toeplitz tables repeat the same value along each diagonal; circulant ones also wrap around, so each row is the previous one shifted by one. This pattern allows very fast frequency-based solving tricks.
**Simple:** A wallpaper roll where each strip is the last one slid over a step, and the pattern loops back around.

### Hankel matrix
**Meaning:** Matrices constant along anti-diagonals arising in moment and system-identification problems.
**Usage:** "The Hankel matrix's singular values revealed the system order."
**Related:** SVD, structured matrices, system identification, ERA
**Plain:** A table of numbers where every value stays the same along each anti-diagonal, running from bottom-left to top-right. Such tables appear when estimating hidden patterns or how complex a measured system is.
**Simple:** Write a list of numbers so each new row starts one number later, like reading the same tape shifted step by step.

### Kronecker product / tensor structure
**Meaning:** Product constructions forming operators on tensor-product spaces efficiently without explicit formation.
**Usage:** "Kronecker structure lets us apply the 3D operator as three 1D sweeps."
**Related:** tensor methods, matrix-free methods, separable operators, ADI splitting
**Plain:** A way to build one large operation out of smaller ones, one per direction. Methods use this structure to apply the big operation piece by piece without ever writing it out in full.
**Simple:** Instead of listing every outfit, you keep three shirts and four pants and combine them only when dressing.

### Sylvester / Lyapunov equation
**Meaning:** Matrix equations AX + XB = C (Sylvester) and AX + X Aᵀ = -Q (Lyapunov) in control and balanced truncation.
**Usage:** "Solve the Lyapunov equation to balance the reduced control model."
**Related:** Bartels-Stewart algorithm, Schur decomposition, reduced-order models, control
**Plain:** Equations where the unknown is a whole table of numbers, multiplied by known tables on both sides. They show up in control engineering, for example when simplifying models of machines.
**Simple:** An engineer simplifies a detailed robot-arm model by solving one puzzle whose answer is a whole grid of numbers.

### Bartels-Stewart algorithm
**Meaning:** Schur-based method solving Sylvester/Lyapunov equations via triangular back substitution.
**Usage:** "Bartels-Stewart reduced the Lyapunov equation to triangular solves."
**Related:** Sylvester equation, Schur decomposition, back substitution
**Plain:** A method for Sylvester or Lyapunov equations that first reshapes the known tables into triangular form. Then the unknown is found one entry at a time, working backward.
**Simple:** A sudoku rearranged so each square depends only on squares already filled, letting you finish it one square at a time.

### matrix sign function / matrix exponential
**Meaning:** Functions of matrices defined via spectral mapping, computed by scaling-and-squaring Padé methods.
**Usage:** "Scaling-and-squaring with Padé approximants evaluates the matrix exponential."
**Related:** exponential integrator, Padé approximation, scaling and squaring, ODE solvers
**Plain:** Ways to apply ordinary functions, like exponential growth or taking a sign, to a whole table of numbers. They are usually computed by shrinking the table, approximating, then multiplying it by itself repeatedly.
**Simple:** Like compound interest, but instead of one balance growing, a whole spreadsheet of linked balances grows together.

### scaling and squaring
**Meaning:** Computing matrix functions by scaling the argument down, approximating, then repeated squaring.
**Usage:** "Scaling and squaring handles the stiff exponential without overflow."
**Related:** matrix exponential, Padé approximation, exponential integrator
**Plain:** To compute a function of a table of numbers, first shrink the input so a simple approximation is accurate, then multiply the result by itself repeatedly to undo the shrinking.
**Simple:** To print a huge poster, you make a tiny accurate copy, then enlarge it by doubling the size several times.

### Padé approximant
**Meaning:** Rational approximations to exp(A) used in matrix exponential algorithms.
**Usage:** "A (13,13) Padé approximant gave machine-precision exponentials."
**Related:** scaling and squaring, matrix exponential, rational approximation
**Plain:** An approximation that uses one simple polynomial divided by another to stand in for a harder function, such as exponential growth. Matrix exponential methods rely on it.
**Simple:** Instead of tracing a curved hill exactly, you draw it with a simple ruler-and-compass recipe that matches it closely.

### matrix-free eigensolver / matvec-only
**Meaning:** Eigen/linear solvers needing only matrix-vector products, never formed matrices.
**Usage:** "Matvec-only Arnoldi fits the implicit PDE operator perfectly."
**Related:** Arnoldi iteration, matrix-free methods, operator application, JFNK
**Plain:** Solvers that never store the full table of numbers. They only need a way to multiply it by a list of values, so the table can stay as a rule in code.
**Simple:** A vending machine you can't open: you learn about it only by putting coins in and seeing what comes out.

### batched linear algebra (batched GEMM/Cholesky)
**Meaning:** Many small independent matrix operations executed together for GPU efficiency.
**Usage:** "Batched Cholesky factorises 10,000 small element matrices per launch."
**Related:** GEMM, Cholesky factorisation, GPU offloading, small-matrix kernels
**Plain:** Running many small, independent table-of-numbers calculations together in one go on a graphics chip. Grouping them keeps the chip busy instead of starting each tiny job separately.
**Simple:** Instead of baking one cookie at a time, you fill the whole tray and bake them all in one oven run.

### small-matrix / many-small-matrices problem
**Meaning:** Workloads of tiny dense operations where launch overhead dominates, needing batching/fusion.
**Usage:** "Fuse the many-small-matrices kernels or launch overhead eats the GPU."
**Related:** batched linear algebra, kernel launch, fusion, occupancy
**Plain:** When work consists of thousands of tiny calculations, the cost of starting each one can exceed the work itself. The fix is grouping or merging them into fewer, larger jobs.
**Simple:** Driving to the store separately for each grocery item takes forever; one trip with the full list is far faster.

### low-rank approximation (rank-k approximation)
**Meaning:** Approximating a matrix by its top-k singular components, minimising Frobenius/spectral error.
**Usage:** "A rank-50 low-rank approximation stored the covariance in megabytes."
**Related:** SVD, truncated SVD, randomised SVD, compression
**Plain:** Replacing a big table of numbers with a simpler version built from its few strongest patterns. Keeping the top k patterns gives the closest possible copy at that simplicity.
**Simple:** Describing a sunset photo with just a few broad color bands that still look almost like the original.

### randomised SVD / randomised range finder
**Meaning:** Sketching-based randomised algorithms approximating dominant singular subspaces cheaply.
**Usage:** "Randomised SVD got the POD basis without forming the full Gram matrix."
**Related:** low-rank approximation, SVD, sketching, POD
**Plain:** A fast method that finds a big table's strongest patterns by first mixing it with random numbers to squeeze it smaller, then analyzing the small version. Results are approximate but cheap.
**Simple:** To learn a city's favorite songs, you ask random passersby instead of every resident, and still spot the top hits.

### sketching (randomised numerical linear algebra)
**Meaning:** Random projections compressing linear-algebra problems while preserving geometry approximately.
**Usage:** "Sketching reduced the least-squares problem to a tenth its width."
**Related:** randomised SVD, Johnson-Lindenstrauss, least squares, compression
**Plain:** Compressing a big math problem by mixing its data with random numbers into a much smaller version. Distances and shapes stay roughly the same, so the small problem gives a close answer.
**Simple:** Squeezing a long playlist into a short random mix that still shows what kind of music someone likes.

### CUR decomposition / interpolative decomposition
**Meaning:** Low-rank factorisations selecting actual rows/columns for interpretability.
**Usage:** "Interpolative decomposition chose representative snapshot columns for the ROM."
**Related:** low-rank approximation, SVD, POD, column pivoting
**Plain:** Simplified versions of a big table built from some of its actual rows and columns rather than abstract patterns, so the result is easier to interpret.
**Simple:** Describing a class by picking a few real students as examples instead of describing an imaginary average student.

### pivoted QR (QR with column pivoting)
**Meaning:** QR sorting columns by independence to reveal rank and stable bases.
**Usage:** "Pivoted QR exposed the rank deficiency the plain QR hid."
**Related:** QR factorisation, rank, column pivoting, least squares
**Plain:** A way of breaking down a table of numbers that picks the most independent remaining column at each step. This reveals how many columns truly carry new information.
**Simple:** Packing a suitcase by always choosing the item least like those already packed, so duplicates are left until last.

### complete orthogonal decomposition (COD)
**Meaning:** U/V orthogonal reduction revealing minimum-norm solutions for singular systems.
**Usage:** "COD handled the singular least-squares problem directly."
**Related:** SVD, pseudoinverse, rank, orthogonalisation
**Plain:** A breakdown of a table of numbers using rotations on both sides that exposes its truly useful part. This lets you find the smallest answer to equation systems that have no single solution.
**Simple:** Many ladders reach the shelf; you pick the shortest one that still gets you there.

### polar decomposition
**Meaning:** Factorising A = UP with unitary U and positive-semidefinite P, nearest orthogonal factor.
**Usage:** "Polar decomposition extracts the rotation from the deformation gradient."
**Related:** SVD, orthogonalisation, continuum mechanics, nearest orthogonal matrix
**Plain:** Splitting a table of numbers into a pure rotation part and a pure stretching part. The rotation part is the closest rotation to the original.
**Simple:** A squished, turned rubber square: you separate how much it turned from how much it stretched.

### polar factor in hyperelasticity / rotation extraction
**Meaning:** Splitting deformation into rotation and stretch via polar decomposition.
**Usage:** "The polar factor gave the rotation tensor for the objective stress update."
**Related:** polar decomposition, hyperelastic model, finite deformation
**Plain:** When a material deforms, polar decomposition splits the change into how much it rotated and how much it stretched. Simulations use the rotation part to track turning separately from stretching.
**Simple:** A twisted rubber eraser: you note how far it turned separately from how much it was pulled longer.

### tensor decomposition (CP/Tucker)
**Meaning:** Low-rank factorisations of multidimensional arrays generalising SVD.
**Usage:** "Tucker decomposition compressed the 4-D field database tenfold."
**Related:** low-rank approximation, tensor methods, HOSVD, compression
**Plain:** Breaking a block of numbers with several axes into a few simpler pieces that capture its main patterns. It extends the usual pattern-finding for flat tables to more dimensions.
**Simple:** Weather recorded over many days and places gets summarized by a few repeating patterns in time and space.

### HOSVD (higher-order SVD)
**Meaning:** Tucker decomposition via SVDs of matrix unfoldings of a tensor.
**Usage:** "HOSVD truncated each mode of the ensemble tensor separately."
**Related:** tensor decomposition, SVD, unfoldings, Tucker form
**Plain:** A way to compute a Tucker breakdown of a multidimensional block of numbers by flattening it along each direction and finding the main patterns of each flattened table.
**Simple:** To understand a stack of photos, you slice it different ways and find the main pattern in each slice.

### sparse QR / sparse SVD solvers
**Meaning:** Factorisations exploiting sparsity to compute QR/SVD of large sparse matrices.
**Usage:** "Sparse QR handled the rectangular Jacobian the normal equations ruined."
**Related:** QR factorisation, sparse matrix, SPQR concepts, least squares
**Plain:** Methods that break down huge tables of numbers that are mostly zeros, taking advantage of all those zeros to save time and memory.
**Simple:** Scanning a mostly blank page, you only record where ink appears instead of storing every empty spot.

### SuiteSparse / sparse library concepts
**Meaning:** High-quality sparse-matrix libraries (ordering, factorisation, QR) used across scientific codes.
**Usage:** "Link the sparse library rather than maintaining our own ordering code."
**Related:** sparse direct solver, ordering, vendor libraries, multifrontal method
**Plain:** A sparse matrix library handles large, mostly empty data sets efficiently. It organizes and solves complex math problems faster than regular methods.
**Simple:** A spreadsheet with mostly empty cells uses smart shortcuts to calculate totals without checking every blank space.

### eigen solver selection (dense vs sparse drivers)
**Meaning:** Choosing LAPACK dense drivers versus ARPACK-style sparse iterative drivers by matrix size/structure.
**Usage:** "Dense drivers for 2000², Lanczos beyond that: eigen solver selection rules."
**Related:** LAPACK, Arnoldi iteration, Lanczos method, sparse matrix
**Plain:** Choosing how to find a table's eigenvalues (key numbers describing it): standard all-at-once methods for small, filled tables, and step-by-step methods for huge or mostly-zero ones.
**Simple:** For a small bag of coins you count every one; for a huge jar you use a different, quicker approach.

### matrix inverse (inverse matrix)
**Meaning:** For a square matrix A, the matrix A⁻¹ with A·A⁻¹ = I, existing only when A is non-singular. Numerically, explicitly inverting is usually avoided; solving Ax = b by factorization is faster and more accurate.
**Usage:** "Don't call inv(A) then multiply; use solve, it's cheaper and more stable."
**Related:** LU decomposition, linear system, condition number, determinant
**Plain:** For certain number grids called matrices, the matching grid that undoes them, like dividing undoes multiplying.
**Simple:** Like the reverse of a recipe step: if you doubled every ingredient, the inverse halves them back.

### NumPy (ndarray)
**Meaning:** The core Python library for numerical computing, providing the n-dimensional array (ndarray) with vectorized operations, broadcasting and linear algebra backed by compiled code. Most scientific Python libraries build on it.
**Usage:** "Vectorize that loop with NumPy and it goes from minutes to milliseconds."
**Related:** Python, SciPy, vectorization, broadcasting
**Plain:** A popular Python add-on for fast math on large tables and grids of numbers.
**Simple:** Instead of adding numbers one by one with a pen, it adds whole columns at once like a spreadsheet.

### row-major vs column-major order
**Meaning:** The two layouts for storing multidimensional arrays in linear memory: row-major (C, NumPy default) stores each row contiguously, column-major (Fortran, MATLAB, BLAS conventions) stores each column contiguously. Looping against the layout hurts cache performance.
**Usage:** "The array came from Fortran, so it's column-major; walking along each row in the inner loop is why it crawls."
**Related:** cache locality, Fortran, NumPy, stride
**Plain:** Two ways to store a table of numbers in memory as one long list: row by row, or column by column.
**Simple:** Reading a seating chart row by row versus column by column: same seats, different order.

### SciPy
**Meaning:** An open-source Python library built on NumPy that provides numerical routines for optimization, integration, interpolation, ODE solving, sparse matrices, signal processing, statistics and linear algebra.
**Usage:** "Use SciPy's solve_ivp with a stiff method instead of hand-rolling the integrator."
**Related:** NumPy, Python, sparse matrix, ODE solver
**Plain:** A free Python toolbox with ready-made math methods for science and engineering, like solving equations or fitting curves.
**Simple:** Like a scientific calculator full of advanced buttons, built into Python.

### broadcasting (array broadcasting)
**Meaning:** Rules in array libraries like NumPy that let elementwise operations combine arrays of different shapes by virtually stretching size-1 or missing dimensions, without copying data.
**Usage:** "Subtract the column means by broadcasting a (1, n) array against the (m, n) matrix."
**Related:** NumPy (ndarray), array programming (whole-array operations), vectorisation (vectorization), einsum (Einstein summation)
**Plain:** A shortcut where a small set of numbers is automatically reused across a bigger table, so you do not have to copy it yourself.
**Simple:** Adding a 10% tip to every bill on a table by stating the rule once, not writing it under each bill.

### determinant (matrix determinant)
**Meaning:** A scalar computed from a square matrix that gives the factor by which it scales volume; it is zero exactly when the matrix is singular. In practice it is computed from an LU factorization, not by cofactor expansion.
**Usage:** "Don't test for singularity with the determinant; check the condition number instead."
**Related:** LU factorisation (LU decomposition), singular matrix, condition number, eigenvalue problem (eigenproblem)
**Plain:** One number calculated from a square grid of numbers that shows how much it stretches space. If it is zero, the grid cannot be undone.
**Simple:** Like checking whether a photo filter squashes the picture flat; if it does, you can never get the original back.

### Eigen (C++ linear algebra library)
**Meaning:** A header-only C++ template library for vectors, matrices and linear algebra, using expression templates to fuse operations and SIMD for speed; it provides dense and sparse decompositions and solvers.
**Usage:** "Just use Eigen's LDLT for the small dense systems instead of linking LAPACK."
**Related:** BLAS (Basic Linear Algebra Subprograms), LAPACK (Linear Algebra PACKage), expression templates, SIMD (single instruction multiple data)
**Plain:** A free add-on for C++ programmers that does fast math on grids of numbers, and works just by adding its files to a project, with nothing separate to build.
**Simple:** Like a ready-made toolbox that clips onto your workbench, so you don't have to build your own wrenches.

### identity matrix
**Meaning:** A square matrix with ones on the main diagonal and zeros elsewhere, the multiplicative identity: multiplying any compatible matrix by it leaves the matrix unchanged.
**Usage:** "Initialize the transform to the identity matrix so an empty pipeline does nothing."
**Related:** transpose (matrix transpose), inverse matrix, diagonal matrix, linear algebra
**Plain:** A grid of numbers with ones running diagonally and zeros elsewhere. Multiplying by it changes nothing, like multiplying a number by one.
**Simple:** Like a photo filter set to 'none': the picture comes out exactly as it went in.

### orthogonal / unitary matrix
**Meaning:** A square matrix whose inverse equals its transpose (orthogonal, real) or conjugate transpose (unitary, complex). Its columns are orthonormal, so it preserves lengths and angles and is numerically stable to apply.
**Usage:** "Q from the QR factorization is orthogonal, so solving with it is just a transpose multiply."
**Related:** QR factorisation (QR decomposition), transpose (matrix transpose), Gram-Schmidt orthogonalisation (classical/recursive), rotation matrix
**Plain:** A grid of numbers that only rotates or flips things without stretching them, so undoing it is very easy.
**Simple:** Like turning a map around on the table: the distances on it stay exactly the same.

### PETSc (Portable, Extensible Toolkit for Scientific Computation)
**Meaning:** An MPI-based library of scalable data structures and solvers for PDE problems, offering distributed vectors and matrices, Krylov solvers, preconditioners, nonlinear solvers and time integrators, configurable at runtime through options.
**Usage:** "Try -ksp_type gmres -pc_type gamg on the command line before touching the PETSc code."
**Related:** Krylov subspace method, preconditioner, MPI (Message Passing Interface), Trilinos / hypre (solver libraries)
**Plain:** A free software library that gives scientists ready-made ways to solve very large equation systems across many computers.
**Simple:** Like renting a fully equipped professional kitchen instead of building every oven and mixer yourself.

### power iteration (inverse iteration)
**Meaning:** An eigenvalue algorithm that repeatedly multiplies a vector by a matrix and normalizes it, converging to the eigenvector of the largest-magnitude eigenvalue. Inverse iteration applies the same idea to a shifted inverse to find the eigenvalue nearest a chosen shift.
**Usage:** "For just the dominant mode, plain power iteration converges fast enough."
**Related:** eigenvalue problem (eigenproblem), shift-and-invert (spectral transformation), Rayleigh quotient, PageRank
**Plain:** A simple method that keeps applying the same transformation to a starting guess until it settles on the strongest direction.
**Simple:** Like repeatedly passing a rumor around town until only the most popular version survives.

### symmetric positive definite matrix (SPD)
**Meaning:** A symmetric matrix with x^T A x > 0 for every nonzero vector x, equivalently all eigenvalues positive. SPD systems can be solved with Cholesky factorization or the conjugate gradient method.
**Usage:** "The stiffness matrix is SPD, so use CG with an incomplete Cholesky preconditioner."
**Related:** Cholesky factorisation (Cholesky decomposition), conjugate gradient method (CG), eigenvalue problem (eigenproblem), stiffness matrix / mass matrix (FEM system matrices)
**Plain:** A special, well-behaved kind of number grid that is mirror-symmetric and always 'pushes outward', allowing faster and safer solving methods.
**Simple:** Like a bowl-shaped valley: wherever you start, rolling downhill always leads to the single lowest point.

### transpose (matrix transpose)
**Meaning:** The operation that swaps a matrix's rows and columns, so entry (i, j) moves to (j, i). In code it is often a view or a flag passed to BLAS rather than an explicit copy.
**Usage:** "Pass the transpose flag to GEMM instead of materializing A transposed."
**Related:** BLAS (Basic Linear Algebra Subprograms), row-major vs column-major order, orthogonal / unitary matrix, leading dimension (lda, ldb)
**Plain:** Flipping a table of numbers so its rows become columns and its columns become rows.
**Simple:** Like turning a class seating chart sideways, so each row of desks becomes a column.

### diagonal dominance (diagonally dominant matrix)
**Meaning:** A matrix property where each diagonal entry's magnitude is at least the sum of the other entries' magnitudes in its row. Strict diagonal dominance guarantees nonsingularity and convergence of Jacobi and Gauss-Seidel iterations.
**Usage:** "Jacobi converges here because the discretized matrix is strictly diagonally dominant."
**Related:** Jacobi / Gauss-Seidel / SOR iterations (stationary iterative methods), preconditioner, sparse matrix, convergence tolerance (stopping criterion)
**Plain:** A property of a number grid where the number on the diagonal of each row outweighs all the others in that row, making certain solving methods reliable.
**Simple:** Like a tug-of-war where one strong anchor on each team outpulls everyone else together, so the result is predictable.

### einsum (Einstein summation)
**Meaning:** A function in NumPy, PyTorch and similar libraries that expresses tensor operations with index strings like 'ij,jk->ik', summing over repeated indices. It covers matrix products, traces, transposes and contractions in one compact call.
**Usage:** "Write the batched bilinear form as einsum('bi,ij,bj->b') instead of three matmuls."
**Related:** tensor contraction, broadcasting (array broadcasting), NumPy (ndarray), outer product
**Plain:** A short text code that tells a math library how to combine multi-dimensional number tables, including which directions to add up.
**Simple:** Like a recipe shorthand where 'flour+sugar->dough' says exactly what to mix and what comes out.

### FFTW / cuFFT (FFT libraries)
**Meaning:** Standard fast Fourier transform libraries: FFTW is a C library for CPUs that plans and benchmarks the fastest algorithm for a given size; cuFFT is NVIDIA's GPU implementation with a similar plan-based interface.
**Usage:** "Create the FFTW plan once with FFTW_MEASURE and reuse it every time step."
**Related:** FFT (fast Fourier transform), spectral method, convolution (discrete convolution), CUDA
**Plain:** Ready-made software for quickly splitting signals into their frequencies, one for normal processors and one for graphics chips.
**Simple:** Like a fast machine that sorts a jar of mixed coins by value in seconds.

### leading dimension (lda, ldb)
**Meaning:** In BLAS and LAPACK calls, the stride in elements between consecutive columns (column-major) or rows (row-major) of a matrix in memory. It lets routines operate on submatrices or padded arrays without copying.
**Usage:** "The crash was a wrong lda: we passed the submatrix width instead of the full array's row count."
**Related:** BLAS (Basic Linear Algebra Subprograms), LAPACK (Linear Algebra PACKage), row-major vs column-major order, stride
**Plain:** A number you give math libraries that says how far apart each column starts in memory, so they can work on part of a bigger table.
**Simple:** Like telling someone a bookshelf has 20 slots per shelf, even if you only want them to read the first five books.

### MUMPS / SuperLU / PARDISO (sparse direct solvers)
**Meaning:** Widely used libraries that solve sparse linear systems by factorization rather than iteration. MUMPS is a distributed multifrontal solver, SuperLU uses supernodal LU, and PARDISO is a shared-memory solver, also shipped in Intel MKL.
**Usage:** "For this ill-conditioned problem, switch the preconditioner off and just use MUMPS."
**Related:** LU factorisation (LU decomposition), sparse matrix, fill-in (sparse factorisation), PETSc (Portable, Extensible Toolkit for Scientific Computation)
**Plain:** Software that solves huge systems of equations exactly by breaking them down step by step, instead of guessing and refining.
**Simple:** Like solving a jigsaw by sorting all edge pieces first, rather than trying random pieces until they fit.

### outer product
**Meaning:** The product of a column vector and a row vector, u v^T, giving a matrix whose entries are u_i v_j. It forms rank-one updates and is a building block in BLAS (GER) and many algorithms.
**Usage:** "The update is just a rank-one outer product, so call GER instead of a full GEMM."
**Related:** tensor contraction, einsum (Einstein summation), BLAS Level 1 / 2 / 3, dot product
**Plain:** Multiplying every number in one list by every number in another list to fill a whole table.
**Simple:** Like a multiplication table: the row headers times the column headers fill every square.

### reverse Cuthill-McKee ordering (RCM, bandwidth reduction)
**Meaning:** A graph-based reordering of a sparse symmetric matrix's rows and columns that clusters nonzeros near the diagonal, reducing bandwidth and profile; this lowers fill-in in factorizations and improves cache locality.
**Usage:** "Apply RCM before the banded solve and the fill drops dramatically."
**Related:** sparse matrix, fill-in (sparse factorisation), METIS (graph partitioning library), LU factorisation (LU decomposition)
**Plain:** A way of renumbering the unknowns in a big equation system so the important numbers sit close together, making solving cheaper.
**Simple:** Like reseating wedding guests so people who talk to each other sit next to each other.

### tensor contraction
**Meaning:** Summing over one or more shared indices of multi-dimensional arrays, generalizing matrix multiplication and the dot product. Libraries map contractions to GEMM; the contraction order strongly affects cost.
**Usage:** "Reorder the contraction so the biggest index is summed first and the intermediate stays small."
**Related:** einsum (Einstein summation), outer product, BLAS Level 1 / 2 / 3, tensor (multidimensional array)
**Plain:** Combining multi-dimensional tables of numbers by multiplying matching entries and adding them up along a shared direction.
**Simple:** Like totaling a store's sales by multiplying each item's price by quantity sold and summing over all items.

### Trilinos / hypre (solver libraries)
**Meaning:** Large open-source libraries of scalable solvers and preconditioners for HPC. Trilinos is a collection of C++ packages for linear and nonlinear solvers and discretizations; hypre is known for parallel algebraic multigrid like BoomerAMG.
**Usage:** "Use hypre's BoomerAMG as the preconditioner; it scales much better than ILU here."
**Related:** algebraic multigrid (AMG), PETSc (Portable, Extensible Toolkit for Scientific Computation), preconditioner, MPI (Message Passing Interface)
**Plain:** Free collections of software that help scientists solve gigantic equation systems on supercomputers.
**Simple:** Like a big shared garage of specialist power tools that many workshops borrow from.

### Givens rotation (plane rotation)
**Meaning:** An orthogonal rotation in a plane of two coordinates, used to turn a single matrix entry into zero. Handy for sparse or nearly triangular matrices and for updating a QR factorization, where a Householder reflection would touch too much.
**Usage:** "GMRES applies one Givens rotation per iteration to keep the Hessenberg matrix triangular."
**Related:** Householder reflection, QR factorisation, GMRES, orthogonal / unitary matrix
**Plain:** A small turn that affects only two rows of a table and makes one chosen number zero.
**Simple:** Turning a crooked picture until one edge lines up, without touching the other pictures.

### Woodbury matrix identity (Sherman-Morrison formula)
**Meaning:** A formula that updates a matrix inverse or linear solve after a low-rank change, without starting over. Sherman-Morrison is the rank-one case. Repeated updates lose accuracy, so refactorize from time to time.
**Usage:** "Only three rows changed, so apply the Woodbury matrix identity instead of refactoring."
**Related:** matrix inverse, low-rank approximation, LU factorisation, quasi-Newton methods
**Plain:** If only a small part of a big calculation changes, this formula corrects the old answer instead of computing everything again.
**Simple:** One guest cancels, so you adjust the seating plan instead of redoing it from scratch.

### Frobenius norm
**Meaning:** The square root of the sum of all squared matrix entries, as if the matrix were one long vector. It is cheap to compute and common in error measures, but larger than or equal to the spectral norm, which measures maximum stretching.
**Usage:** "Report the relative error in the Frobenius norm, we don't need an SVD for that."
**Related:** norm, singular value decomposition, low-rank approximation, matrix inverse
**Plain:** One number that says how large all the entries of a table are together.
**Simple:** Judging a storm by the total rain over all gauges, not by the single wettest one.

### Hadamard product (elementwise product)
**Meaning:** Multiplying two arrays of the same shape entry by entry, unlike the matrix product. In NumPy the * operator does this for arrays, while @ is matrix multiplication, a classic source of bugs when porting MATLAB code.
**Usage:** "That should be a matrix product, but * gives the Hadamard product here."
**Related:** GEMM, broadcasting, einsum, outer product
**Plain:** Two tables of equal size are multiplied box by box.
**Simple:** Multiplying a price list by a quantity list, line by line.

### truncated SVD (TSVD)
**Meaning:** Keeping only the largest singular values and their vectors. It gives the best low-rank approximation of a given rank and also stabilizes ill-conditioned problems by discarding directions dominated by noise.
**Usage:** "A truncated SVD with 40 modes keeps 99 percent of the energy."
**Related:** singular value decomposition, low-rank approximation, Tikhonov regularization, Frobenius norm
**Plain:** Only the most important patterns of a big table are kept and the rest is dropped. The table becomes much smaller but stays almost the same.
**Simple:** A song summary with melody and beat only: you still recognize it at once.

### GraphBLAS (graph algorithms in linear algebra)
**Meaning:** A standard API that expresses graph algorithms as sparse matrix operations over custom add and multiply rules called semirings. Breadth-first search, for example, becomes repeated matrix-vector products.
**Usage:** "Rewrite the reachability step in GraphBLAS and let the sparse kernels do the threading."
**Related:** sparse matrix, SpMV, SpMM
**Plain:** Networks of points and connections are stored as tables, so fast table calculations can answer questions about them.
**Simple:** A flight network written as a grid of yes and no, where one multiplication shows all trips with one stop.

### Python array API standard (array API, DLPack)
**Meaning:** A common specification of array functions that libraries such as NumPy, CuPy and PyTorch can follow, so one piece of code runs on different backends. DLPack complements it by sharing array memory between libraries without copying.
**Usage:** "Write it against the array API standard and the same function should run on CuPy too."
**Related:** NumPy, CuPy, broadcasting, SciPy
**Plain:** An agreement on how number tables are handled in Python. The same program can then use different calculation packages.
**Simple:** Car makers agreeing on where the pedals go, so you can drive any model.

### CuPy (NumPy on GPUs)
**Meaning:** An open-source Python library that offers NumPy and SciPy style arrays running on GPUs, mainly through CUDA and also ROCm. Porting is often just a changed import, but small arrays and frequent transfers make it slower than the CPU.
**Usage:** "Swap NumPy for CuPy and keep the data on the GPU until the end."
**Related:** NumPy, CUDA, host-device transfer, Python array API standard
**Plain:** A Python package that does familiar number crunching on the graphics card. It pays off for large amounts of data.
**Simple:** A freight train instead of a van: brilliant for tons of cargo, silly for one parcel.

### vector
**Meaning:** In numerical computing, an ordered list of numbers treated as one object, such as all unknown temperatures of a mesh. Solvers add, scale and multiply vectors, and one can hold millions of entries.
**Usage:** "The right-hand side vector has one entry per mesh node."
**Related:** matrix, linear system, norm, dot product
**Plain:** A long column of numbers handled together as a single thing.
**Simple:** A shopping receipt's list of prices, where you can double every line at once.

### matrix
**Meaning:** A rectangular table of numbers representing a linear map, a system of equations or a dataset. In simulations it is often huge and mostly zeros, so how it is stored and solved dominates the cost.
**Usage:** "Don't store that matrix densely, almost every entry is zero."
**Related:** vector, sparse matrix, linear system, matrix factorization
**Plain:** A grid of numbers with rows and columns, used to describe many linked equations at once.
**Simple:** A price table with one row per shop, one column per product and a number in every box.

### tensor (multidimensional array)
**Meaning:** In array libraries and machine learning, an array with any number of axes, such as time by height by width. This usage ignores the transformation rules that define a tensor in physics.
**Usage:** "The field comes out as a 4D tensor with time as the first axis."
**Related:** array shape (shape mismatch), axis (array axis), tensor contraction, tensor decomposition
**Plain:** A block of numbers arranged in several directions, not just rows and columns.
**Simple:** One page is a table, a book of such pages is a block, and a shelf of books adds another direction.

### array shape (shape mismatch)
**Meaning:** The tuple of lengths along each axis of an array. Operations need compatible shapes, and a mismatch raises an error, or worse, broadcasting silently produces an unintended larger result.
**Usage:** "Print the shapes, one array is (100,) and the other is (100, 1)."
**Related:** broadcasting, axis (array axis), reshape and flatten, NumPy
**Plain:** The size of a block of numbers in each direction. Blocks that don't fit together cause errors.
**Simple:** A lid for a 20 centimeter pot won't close a 28 centimeter one.

### axis (array axis)
**Meaning:** One dimension of an array, numbered from 0 in NumPy. Functions such as sum or mean take an axis argument that names the dimension to collapse, so axis 0 of a 2D array gives one result per column.
**Usage:** "You averaged over the wrong axis, that's per sensor, not per time."
**Related:** array shape (shape mismatch), NumPy, array slicing, tensor (multidimensional array)
**Plain:** One of the directions in a table of numbers, such as down the rows or across the columns.
**Simple:** A class grade sheet can be averaged down for each test or across for each pupil.

### array slicing
**Meaning:** Selecting a range or regular pattern of array elements with start, stop and step syntax, without writing loops. In NumPy, basic slices return views into the same data.
**Usage:** "Use slicing to take every tenth time step and drop the boundary cells."
**Related:** view vs copy, boolean masking, stride / strided access, NumPy
**Plain:** Picking out a portion of a list or table in one short instruction.
**Simple:** Asking for pages 10 to 20 of a report instead of requesting each page separately.

### view vs copy
**Meaning:** A view is a new array object that reads and writes the original data, while a copy has its own memory. In NumPy basic slicing gives views and fancy or boolean indexing gives copies, so edits may or may not affect the original.
**Usage:** "That slice is a view, so normalizing it changed the raw data too. Call copy first."
**Related:** array slicing, boolean masking, in-place algorithms, footprint (memory footprint)
**Plain:** Sometimes a selection is a window onto the same data, and sometimes it is a separate duplicate.
**Simple:** Writing on a shared online document changes it for all, while writing on a printout changes only yours.

### dtype (data type)
**Meaning:** The number format of all elements in a NumPy array, such as float64, float32 or int32. It determines precision, range and memory use, and assigning values into an array converts them to its dtype.
**Usage:** "The results are truncated because the array's dtype is int, make it float64."
**Related:** double precision, single precision, integer overflow in NumPy, NumPy
**Plain:** The kind of number a table holds, which decides how exact and how big the values can be.
**Simple:** A form with boxes for whole numbers only forces you to drop the decimals.

### integer overflow in NumPy
**Meaning:** NumPy integers have a fixed width, and array arithmetic that exceeds the range wraps around without an error, for example a large int32 product turning negative. Use int64, floating point or explicit range checks.
**Usage:** "The pixel sum went negative, that's int32 overflow."
**Related:** dtype (data type), arbitrary-precision arithmetic, floating-point number, data cleaning
**Plain:** A number grows past what its box can hold and silently turns into a wrong one.
**Simple:** A car's mileage counter rolls past all nines and starts again from zero.

### ufunc (universal function)
**Meaning:** A NumPy function that operates element by element on arrays in compiled code, such as add, exp or sin. It supports broadcasting, output arrays and, for binary ones, methods such as reduce.
**Usage:** "Use the exp ufunc on the whole array, not math.exp in a loop."
**Related:** broadcasting, array programming, NumPy, in-place algorithms
**Plain:** A ready-made operation that applies itself to every number in a block.
**Simple:** A stamp roller that marks every envelope in the row with one pass.

### boolean masking
**Meaning:** Selecting or modifying array elements with an array of true and false values, usually built from a condition. In NumPy, reading with a mask returns a copy, and assigning through it changes the original.
**Usage:** "Mask out the negative readings before you take the log."
**Related:** array slicing, view vs copy, missing data (NaN handling), NumPy
**Plain:** Picking only the numbers that pass a yes or no test.
**Simple:** A stencil laid over a sheet lets paint reach only the holes you chose.

### reshape and flatten
**Meaning:** Operations that change how an array's elements are arranged into axes without changing their values or count. reshape often returns a view, while NumPy's flatten always returns a one-dimensional copy.
**Usage:** "Flatten the 2D field into a vector for the solver, then reshape the answer back."
**Related:** array shape (shape mismatch), view vs copy, row-major vs column-major order, NumPy
**Plain:** Rearranging the same numbers into a different layout, such as a grid into one long line.
**Simple:** Twelve eggs can sit in two rows of six or three rows of four, or go into one long line.

### matrix multiplication (matmul)
**Meaning:** Combining two matrices so each result entry is the dot product of a row of the first and a column of the second. Inner sizes must match, order matters, and in NumPy the @ operator does it.
**Usage:** "That star is elementwise, use the @ operator for a real matrix multiplication."
**Related:** GEMM, Hadamard product, dot product, cache blocking
**Plain:** A specific way of combining two tables of numbers, row against column.
**Simple:** One table says how much of each item you need, another each shop's prices per item. Combined, they give the cost of your list at every shop.

### matrix-vector product (matvec)
**Meaning:** Multiplying a matrix by a vector to get another vector. It is the core operation of iterative solvers and eigenvalue methods, which often need only a routine that applies the matrix, not the stored matrix.
**Usage:** "Give GMRES a matvec function and we never have to assemble the matrix."
**Related:** SpMV, Krylov subspace method, matrix-free method, memory bandwidth
**Plain:** Running a list of numbers through a table to produce a new list.
**Simple:** Feeding your list of ingredients through a nutrition table to get totals of protein, fat and sugar.

### diagonal matrix
**Meaning:** A square matrix whose entries off the main diagonal are zero. Multiplying or solving with it just scales each component, costing one operation per unknown, which is why it serves as a cheap preconditioner.
**Usage:** "Try a diagonal preconditioner first, it's nearly free."
**Related:** identity matrix, preconditioner, triangular matrix, diagonal scaling / equilibration
**Plain:** A table with numbers only along the slanted middle line, so each value is handled on its own.
**Simple:** Each runner has a personal lane and multiplier, and nobody affects anyone else.

### triangular matrix
**Meaning:** A matrix that is zero above or below the main diagonal. A system with it is solved one unknown at a time by forward or back substitution, which is why factorizations aim to produce triangular factors.
**Usage:** "After the LU step we only solve two triangular systems per right-hand side."
**Related:** forward/back substitution, LU factorisation, Cholesky factorisation, TRSM
**Plain:** A table whose numbers fill only one corner half, which makes equations easy to solve step by step.
**Simple:** A riddle chain where the first clue gives one answer, which unlocks the next, and so on.

### symmetric and Hermitian matrix
**Meaning:** A symmetric matrix equals its transpose, and a Hermitian one equals its conjugate transpose. Real symmetric and Hermitian matrices have real eigenvalues, and special solvers save about half the work and storage.
**Usage:** "The stiffness matrix is symmetric, so use the symmetric solver."
**Related:** symmetric positive definite matrix, transpose, conjugate gradient method, symmetric eigenvalue problem
**Plain:** A table that mirrors itself across its diagonal, which lets the computer take shortcuts.
**Simple:** A chart of distances between towns reads the same from either direction, so you only need half.

### block matrix
**Meaning:** A matrix viewed as a grid of smaller matrices, which can be multiplied and factorized block by block. This view matches coupled physics and lets algorithms reuse data in cache.
**Usage:** "Write the system as a block matrix with velocity and pressure parts."
**Related:** block preconditioner, Schur complement, blocked algorithm, saddle-point problem
**Plain:** A big table treated as a few smaller tables placed side by side.
**Simple:** A quilt is handled square by square instead of stitch by stitch.

### sparsity pattern (nonzeros, nnz)
**Meaning:** The positions of the nonzero entries in a sparse matrix, with nnz counting them. The pattern drives storage format, fill-in, cache behavior and how work splits across processors.
**Usage:** "Plot the sparsity pattern, the bandwidth is huge until we reorder."
**Related:** sparse matrix, fill-in, reverse Cuthill-McKee ordering, CSR format
**Plain:** The map of where the numbers that matter sit in a mostly empty table.
**Simple:** A seating chart showing which few chairs in a big hall are taken.

### eigenvalue and eigenvector
**Meaning:** An eigenvector is a nonzero vector that a matrix only scales, and the scale factor is its eigenvalue. They reveal vibration frequencies, stability, energy levels and dominant directions in data.
**Usage:** "The lowest eigenvalue gives the first resonance frequency of the beam."
**Related:** eigendecomposition, eigenvalue problem, spectral radius, principal component analysis (PCA)
**Plain:** Special directions that a transformation only stretches or shrinks without turning, and the amount of stretch.
**Simple:** Stretch a rubber sheet sideways: arrows pointing along or across the pull keep their direction, others tilt.

### singular value
**Meaning:** A nonnegative number measuring how much a matrix stretches along one of its principal directions. The largest over the smallest gives the condition number, and tiny ones signal near rank deficiency.
**Usage:** "Two singular values are nearly zero, so the data only really has three directions."
**Related:** singular value decomposition, conditioning, low-rank approximation, rank
**Plain:** A measure of how strongly a table of numbers acts in each of its main directions.
**Simple:** Squashing a ball into an egg shape, the length of each axis shows how much that direction was stretched.

### linear independence (basis)
**Meaning:** Vectors are linearly independent if none is a combination of the others. An independent set that spans a space is a basis, and nearly dependent vectors make computations numerically fragile.
**Usage:** "Those two features are almost dependent, so the fit can't separate them."
**Related:** rank, orthogonality (orthonormal basis), nullspace, overdetermined and underdetermined system
**Plain:** A set of building directions where none is redundant, and together they can make any point in the space.
**Simple:** North and east can describe any spot on a flat map, while adding northeast tells you nothing new.

### orthogonality (orthonormal basis)
**Meaning:** Vectors are orthogonal when their dot product is zero, and orthonormal when each also has length one. Working in such a basis keeps rounding errors from being amplified and makes projections cheap.
**Usage:** "The Krylov vectors lose orthogonality, so reorthogonalize them."
**Related:** QR factorisation, orthogonal / unitary matrix, Gram-Schmidt orthogonalisation, orthogonal projection
**Plain:** Directions at right angles to each other, which keeps calculations clean and steady.
**Simple:** On graph paper with square lines, moving across never changes how far up you are.

### trace (matrix trace)
**Meaning:** The sum of the diagonal entries of a square matrix. It equals the sum of the eigenvalues, stays the same under a change of basis and appears in statistics, physics and matrix norms.
**Usage:** "Check that the trace of the density matrix stays at one."
**Related:** eigenvalue and eigenvector, Frobenius norm, determinant, covariance matrix
**Plain:** Add up the numbers on the slanted middle line of a square table.
**Simple:** In a grid of the coffee people ordered against the coffee they got, adding the diagonal counts the correct orders.

### cross product
**Meaning:** An operation on two 3D vectors giving a vector perpendicular to both, with length equal to the area of the parallelogram they span. It computes torque, angular momentum and surface normals, and swapping the order flips the sign.
**Usage:** "The torque is the cross product of the lever arm and the force, in that order."
**Related:** dot product, rotation matrix, sign error, scalar, vector and tensor
**Plain:** A way to combine two arrows into a third that sticks out at right angles to both.
**Simple:** Push a wrench handle sideways and the bolt turns and moves along a third direction.

### rotation matrix
**Meaning:** An orthogonal matrix with determinant 1 that rotates vectors without changing lengths or angles. Repeatedly multiplying rotations accumulates rounding error, so codes re-orthonormalize or use quaternions.
**Usage:** "The molecule slowly shrinks, our rotation matrix is drifting from orthogonal."
**Related:** orthogonal / unitary matrix, Givens rotation, determinant, error accumulation
**Plain:** A small table of numbers that turns points around without stretching them.
**Simple:** Spinning a photo on a table moves every dot, but the distances between dots stay the same.

### overdetermined and underdetermined system
**Meaning:** An overdetermined system has more equations than unknowns and is usually solved approximately by least squares. An underdetermined one has fewer, so it has many solutions or none, and extra criteria choose among them.
**Usage:** "We have 500 measurements and 3 unknowns, it's overdetermined, so fit it."
**Related:** least-squares problem, pseudoinverse, Tikhonov regularization, rank deficiency / singular matrix
**Plain:** Too many conditions to satisfy all exactly, or too few to pin down one answer.
**Simple:** Ten friends each suggest a dinner time that can't all be met, or nobody suggests one at all.

### ill-conditioned matrix (nearly singular matrix)
**Meaning:** A matrix for which tiny changes in the data can change the solution enormously, shown by a large condition number. Rounding errors get amplified, so a small residual does not guarantee a correct answer.
**Usage:** "The matrix is ill-conditioned, rescale the variables or regularize before trusting those coefficients."
**Related:** conditioning, preconditioner, Tikhonov regularization, singular value
**Plain:** A set of equations so touchy that a hair of difference in the input gives a wildly different answer.
**Simple:** Two nearly parallel roads on a map: nudge one slightly and their crossing point jumps far away.

### matrix factorization
**Meaning:** Writing a matrix as a product of simpler ones, such as triangular, orthogonal or diagonal factors. The expensive factorization can be reused to solve many right-hand sides cheaply.
**Usage:** "Factorize once and reuse it for every time step, the matrix doesn't change."
**Related:** LU factorisation, Cholesky factorisation, QR factorisation, singular value decomposition
**Plain:** Breaking a table of numbers into easier pieces that can be used again and again.
**Simple:** Prepare a stock once, then turn it quickly into many different soups.

### spectral radius
**Meaning:** The largest absolute value among a matrix's eigenvalues. A stationary iteration converges for every starting vector exactly when the spectral radius of its iteration matrix is below one, and smaller means faster.
**Usage:** "The spectral radius of the Jacobi iteration is almost one, that's why it crawls."
**Related:** eigenvalue and eigenvector, Jacobi / Gauss-Seidel / SOR iterations, convergence rate (linear, quadratic convergence), power iteration
**Plain:** The strongest stretching factor of a table of numbers, which tells whether repeating it shrinks or grows things.
**Simple:** An echo that keeps under full strength dies out, and one that comes back louder builds forever.

### spectral gap
**Meaning:** The separation between chosen eigenvalues, often the largest and second largest, or between the smallest ones of a graph Laplacian. A wide gap makes methods such as power iteration converge quickly and indicates good connectivity in networks.
**Usage:** "The spectral gap is tiny, so power iteration will need thousands of steps."
**Related:** power iteration, graph Laplacian, Lanczos method, Markov matrix (stochastic matrix)
**Plain:** The distance between the most important special numbers of a table. A bigger distance makes the leader easier to find.
**Simple:** In a race, a clear leader is spotted quickly, while two neck and neck take a long look.

### graph Laplacian
**Meaning:** A matrix for a network, equal to the diagonal matrix of node degrees minus the adjacency matrix. Its eigenvectors describe connectivity and are used in clustering, partitioning and diffusion on graphs.
**Usage:** "Use the second eigenvector of the graph Laplacian to cut the mesh in two."
**Related:** eigenvalue and eigenvector, spectral gap, METIS, sparse matrix
**Plain:** A table describing who is linked to whom in a network, set up so math can reveal its weak spots and groups.
**Simple:** For a web of water tanks joined by pipes, it says how water flows from fuller tanks to emptier neighbors.

### PageRank
**Meaning:** An algorithm scoring nodes of a directed graph by the dominant eigenvector of a random surfer matrix: a node ranks high if high-ranking nodes link to it. Power iteration computes it on huge sparse graphs.
**Usage:** "Run PageRank on the citation graph to find the influential papers."
**Related:** Markov matrix (stochastic matrix), power iteration, eigenvalue and eigenvector, SpMV
**Plain:** A way to rank items by how many important others point to them.
**Simple:** A person recommended by widely trusted people earns more trust than one praised by strangers.

### Markov matrix (stochastic matrix)
**Meaning:** A square matrix of nonnegative transition probabilities where each column, or each row by another convention, sums to one. Applying it repeatedly evolves a probability distribution, and its eigenvector with eigenvalue one is a stationary state.
**Usage:** "Check the columns sum to one, otherwise your Markov matrix is leaking probability."
**Related:** probability distribution, PageRank, spectral gap, power iteration
**Plain:** A table of chances for moving from each situation to every other one.
**Simple:** A board game chart that says where your piece goes next from each square and how likely that is.

### principal component analysis (PCA)
**Meaning:** A method that finds orthogonal directions along which centered data varies most, computed with an SVD or a covariance eigendecomposition. Keeping the first few reduces dimensions, and results depend strongly on how variables are scaled.
**Usage:** "The first two principal components separate the samples, but standardize the columns first."
**Related:** singular value decomposition, covariance matrix, normalization (data scaling), low-rank approximation
**Plain:** A way to boil many measurements down to a few that capture most of the differences.
**Simple:** Photograph a teapot from the angle that shows the most of its shape.

### covariance matrix
**Meaning:** A symmetric table whose diagonal holds each variable's variance and whose other entries show how pairs vary together. It feeds principal component analysis, uncertainty propagation and multivariate statistics.
**Usage:** "The covariance matrix shows those two fitted parameters are strongly linked."
**Related:** variance, principal component analysis (PCA), symmetric and Hermitian matrix, uncertainty
**Plain:** A table showing how much each quantity varies and which ones move together.
**Simple:** A chart noting that when one child's shoe size goes up, height tends to go up too.

### OpenBLAS
**Meaning:** An open-source, optimized implementation of BLAS and much of LAPACK with kernels tuned for many processors. It commonly backs NumPy installs and runs multithreaded by default.
**Usage:** "This NumPy is linked to OpenBLAS, so set its thread count in the job script."
**Related:** BLAS, Intel MKL (oneMKL), BLIS, NumPy threading (BLAS threads)
**Plain:** A free, very fast engine for basic math on tables of numbers that other programs rely on.
**Simple:** A free tuned engine that many car makers drop into their models.

### Intel MKL (oneMKL)
**Meaning:** Intel's math library, now part of the oneAPI toolkit, with tuned BLAS, LAPACK, FFT, sparse and random number routines. It is tuned mainly for Intel hardware.
**Usage:** "Link against oneMKL on the Intel nodes and compare the solve times."
**Related:** OpenBLAS, BLIS, BLAS, SYCL / oneAPI
**Plain:** A ready-made collection of fast math routines from the chip maker Intel.
**Simple:** A car maker's own tuning kit, which fits its own models best.

### BLIS
**Meaning:** An open-source framework for building high-performance BLAS-like libraries. By writing a small optimized microkernel for a processor, much of the matrix multiplication family gets fast on that hardware.
**Usage:** "BLIS only needed a new microkernel to run well on that chip."
**Related:** BLAS, OpenBLAS, GEMM, cache blocking
**Plain:** A kit for assembling very fast basic matrix math for different processors.
**Simple:** Build one excellent small gear and the rest of the standard machine works quickly around it.

### Armadillo
**Meaning:** A C++ library for linear algebra and scientific computing with syntax similar to MATLAB. It uses templates to combine operations and calls BLAS and LAPACK for the heavy work.
**Usage:** "Port the MATLAB prototype to Armadillo, most lines translate almost directly."
**Related:** Eigen, C and C++, MATLAB, LAPACK
**Plain:** An add-on that makes matrix math in C++ read almost like it does in friendlier tools.
**Simple:** A familiar dashboard fitted onto a race car, so a road driver finds the controls.

### JAX
**Meaning:** A Python library with a NumPy-like interface that can differentiate functions automatically and compile them for CPUs, GPUs and TPUs. In simulation work it is used for differentiable solvers, parameter fitting and running the same calculation over many inputs at once.
**Usage:** "We rewrote the solver in JAX, so now we get gradients with respect to the material parameters for free."
**Related:** automatic differentiation, just-in-time compilation (JIT), NumPy, PyTorch
**Plain:** JAX is a toolkit for fast math in Python. It can run the same code on graphics chips and work out how the result changes when an input changes.
**Simple:** You write the recipe for a calculation once, and it also tells you which ingredient to nudge to improve the result.

### PyTorch
**Meaning:** A Python library for GPU arrays, called tensors, with automatic gradients. Outside AI, scientists use it to speed up array math, fit physical parameters by gradient descent and write differentiable simulations, often without any neural network at all.
**Usage:** "There's no network in this, we just use PyTorch to run the stencil on the GPU and get gradients."
**Related:** automatic differentiation, JAX, CuPy, gradient descent
**Plain:** PyTorch is a math toolkit known for artificial intelligence, but it also works as a fast calculator on graphics chips for other science.
**Simple:** A tool sold for baking that chemists also buy, because it happens to be a very precise and fast scale.

### Matrix Market (.mtx)
**Meaning:** A plain text file format for exchanging matrices, mostly sparse test matrices. A header line states the layout and number type, a size line follows, and in the sparse layout each further line gives a row, column and value, counting from 1.
**Usage:** "Download the .mtx file and load it with scipy.io.mmread before running the benchmark."
**Related:** SuiteSparse Matrix Collection, sparse matrix, COO format
**Plain:** A simple text file that stores a large table of numbers, so different programs can share it. Usually only the non-zero entries are written down.
**Simple:** Instead of drawing a whole chessboard, you list only the squares with pieces: row, column, piece.

### SuiteSparse Matrix Collection
**Meaning:** A public collection of sparse matrices taken from real applications such as structural analysis, circuit simulation and networks. Researchers use it to test solvers and storage formats on realistic sparsity patterns instead of made-up ones.
**Usage:** "The solver looked great on our toy problem, now run it on twenty matrices from the SuiteSparse collection."
**Related:** Matrix Market (.mtx), sparse matrix, sparse direct solver, preconditioner
**Plain:** A free library of large, mostly empty number tables from real science and engineering problems, used to test calculation software.
**Simple:** Like a set of real test roads for car makers, including the bumpy ones a smooth test track would never show.

### microkernel (GEMM kernel)
**Meaning:** The small, highly tuned routine at the center of a fast matrix multiplication. It updates a tiny block of the result held in CPU registers, usually written with vector instructions or assembly, and the rest of the library only packs data and loops around it.
**Usage:** "Porting the BLAS to the new chip is mostly writing a good microkernel."
**Related:** BLAS, cache blocking, register, AVX-512
**Plain:** The tiny piece of code that does most of the actual arithmetic when large number tables are multiplied. Experts tune it by hand for each processor type.
**Simple:** On a tiling job, everything else is carrying boxes around. This is the one hand movement that lays tiles, practiced until it is perfect.

### Strassen algorithm
**Meaning:** A recursive matrix multiplication method that uses seven block multiplications instead of eight, so its cost grows more slowly than the classic cubic method. It pays off only for large matrices and has somewhat weaker error bounds.
**Usage:** "Strassen would save a few percent at this size, but the extra memory and rounding error aren't worth it."
**Related:** matrix multiplication, computational complexity, BLAS
**Plain:** A clever way to multiply large number tables with fewer multiplications, at the price of more additions and a bit less accuracy.
**Simple:** Doing some extra sums on paper so you can skip one of eight expensive steps, then repeating that trick inside every smaller piece.

### expression templates
**Meaning:** A C++ technique where operators on vectors or matrices return lightweight objects describing the calculation instead of computing it at once. The whole expression is evaluated in one loop on assignment, which avoids temporary arrays. Libraries such as Eigen use it.
**Usage:** "Don't store that Eigen expression with auto, expression templates mean it isn't evaluated yet."
**Related:** Eigen, lazy evaluation, operator overloading, template metaprogramming
**Plain:** A programming trick in the C++ language that lets math code read like a formula while still running as fast as a hand-written loop.
**Simple:** Instead of walking to the shop once per item, you write the whole list first and then make one trip.

### LinAlgError (singular matrix error)
**Meaning:** The exception NumPy raises when a linear algebra routine fails, typically "Singular matrix" from solve or inv. It usually points to the model, such as a duplicated equation or a missing boundary condition, although a nearly singular matrix may pass silently with garbage results.
**Usage:** "LinAlgError: Singular matrix. I bet we forgot to fix one node, so the whole structure can float."
**Related:** condition number, rank, least squares, boundary condition
**Plain:** An error saying the computer cannot solve a set of equations, because they do not pin down one single answer.
**Simple:** Being told "two apples and two pears cost 4" twice gives no way to find the price of one apple.
