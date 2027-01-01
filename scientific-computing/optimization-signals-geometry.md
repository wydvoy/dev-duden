# Optimization, signals and geometry

Finding best values, processing signals and working with shapes.

### frequency domain vs time domain
**Meaning:** Two views of the same signal: how its value changes over time, or how strongly each frequency is present. The Fourier transform moves between them. Periodic disturbances and filtering are easier in frequency, transients and timing easier in time.
**Usage:** "In the time domain it's just noise, in the frequency domain there's an obvious spike at 50 Hz."
**Related:** fast Fourier transform, spectrum, inverse Fourier transform, spectrogram (STFT)
**Plain:** You can look at a measurement as a line moving over time, or as a list of which rhythms it contains and how strong they are.
**Simple:** Music as the sound you hear second by second, or as the sheet telling which notes are in the chord.

### sampling (signal sampling)
**Meaning:** Measuring a continuous signal at discrete times, usually at a fixed rate. The rate must be more than twice the highest frequency present, or higher frequencies show up disguised as lower ones.
**Usage:** "Sampling at 100 Hz won't capture that 80 Hz vibration, raise the rate or filter it out first."
**Related:** Nyquist frequency, aliasing, analog-to-digital converter
**Plain:** Taking readings of something that changes continuously, at regular moments, to turn it into a list of numbers.
**Simple:** Taking a photo of a growing plant every morning gives you a record of growth, but not what happened at night.

### zero padding
**Meaning:** Appending zeros to a signal before a Fourier transform, to reach a fast length or to make FFT-based convolution behave as linear instead of circular. It gives more closely spaced frequency points but adds no real resolution.
**Usage:** "Zero pad to at least the sum of both lengths minus one, or the convolution wraps around."
**Related:** fast Fourier transform, convolution, window function, spectral leakage
**Plain:** Adding empty values to the end of data before analyzing it, which avoids wrong overlaps and draws a finer-looking curve.
**Simple:** Leaving blank space at the end of a printed strip so that, rolled into a loop, the end does not cover the start.

### digital filter (FIR and IIR filter)
**Meaning:** A computation on sampled data that boosts or suppresses chosen frequencies. FIR filters use a finite window of inputs and can have exact linear phase. IIR filters also feed back past outputs, which needs fewer coefficients but can become unstable.
**Usage:** "Use an FIR filter there, we can't have the peak timing shifted differently per frequency."
**Related:** low-pass filter, convolution, cutoff frequency, phase delay
**Plain:** A calculation that removes unwanted parts, such as hum or hiss, from recorded measurements. FIR and IIR are two ways of building it.
**Simple:** A coffee filter for data: it holds back the grounds and lets through what you want.

### low-pass filter
**Meaning:** A filter that keeps slow variations and suppresses content above a cutoff frequency. In measurement analysis it removes noise and is applied before downsampling to prevent aliasing. Too low a cutoff flattens real peaks.
**Usage:** "Run a zero-phase low-pass with filtfilt, so the peaks don't shift in time."
**Related:** digital filter (FIR and IIR filter), cutoff frequency, aliasing, smoothing
**Plain:** A filter that lets gradual changes through and removes fast jitter from measurements.
**Simple:** Looking at a daily temperature trend and ignoring the tiny flickers each time a door opens.

### autocorrelation and cross-correlation
**Meaning:** Measures of similarity between signals at different time shifts. Cross-correlation compares two signals, for instance to find the delay between two sensors. Autocorrelation compares a signal with itself to reveal periodicity and how long it stays related to its past.
**Usage:** "Cross-correlate the two microphone channels and the peak gives you the delay."
**Related:** convolution, fast Fourier transform, correlation time, lag
**Plain:** Sliding one recording along another to see at which shift they match best. Doing it with a recording and itself finds repeating patterns.
**Simple:** Sliding two tracing papers with footprints over each other until they line up, then reading how far you moved them.

### spectrogram (STFT)
**Meaning:** A picture of signal strength over time and frequency, made by applying Fourier transforms to short overlapping windows, the short-time Fourier transform. Long windows give fine frequency detail and short windows fine timing, never both at once.
**Usage:** "Plot a spectrogram, you can see the bearing frequency creeping up as the motor speeds up."
**Related:** window function, fast Fourier transform, frequency domain vs time domain, wavelet transform
**Plain:** A colored chart showing which pitches or vibrations are present at each moment.
**Simple:** Like sheet music drawn from a recording: time runs left to right, high notes sit higher, loud ones shine brighter.

### gradient descent
**Meaning:** An iterative minimization method that repeatedly moves the variables a small step against the gradient of the objective. It is simple and cheap per step but crawls in narrow curved valleys, where conjugate gradient or quasi-Newton methods do better.
**Usage:** "Plain gradient descent is zigzagging down this valley, switch to L-BFGS."
**Related:** objective function (cost function), line search, conjugate gradient, Hessian
**Plain:** A method for finding a low point by repeatedly taking a step in the direction that goes downhill most steeply.
**Simple:** Walking down a mountain in fog by always stepping where the ground under your feet slopes down most.

### objective function (cost function)
**Meaning:** The single number an optimizer tries to minimize or maximize, computed from the decision variables, such as the misfit between a model and measurements or the weight of a part. Its scaling and smoothness strongly affect which methods work.
**Usage:** "Weight the temperature and pressure errors in the objective, otherwise pressure dominates just because of its units."
**Related:** decision variable and constraint, least squares, optimizer, residual
**Plain:** A score that says how good or bad a candidate solution is. The computer searches for the best score.
**Simple:** Golf strokes: one number per attempt, and the goal is to make it as small as possible.

### local vs global minimum
**Meaning:** A local minimum is lower than everything nearby, while the global minimum is the lowest over the whole allowed region. Gradient-based optimizers generally find only a local one, which depends on the starting point. For convex problems the two coincide.
**Usage:** "Three start points gave three different fits, so we're getting stuck in local minima."
**Related:** global optimization (basin hopping), convex optimization, initial guess, multistart
**Plain:** The lowest point in your neighborhood is not always the lowest point anywhere.
**Simple:** The bottom of a garden pond is low, but the ocean floor is far deeper.

### Hessian
**Meaning:** The square matrix of all second partial derivatives of a function. In optimization it describes curvature, drives Newton steps and shows whether a stationary point is a minimum, and its inverse approximates the uncertainty of fitted parameters.
**Usage:** "Forming the full Hessian is hopeless at this size, use Hessian-vector products."
**Related:** gradient, Newton's method, quasi-Newton method, condition number
**Plain:** A table describing how a surface bends in every direction, which helps find the lowest point faster.
**Simple:** The slope says which way is down. The bending says whether you are in a round bowl or a long narrow ditch.

### line of best fit (linear regression)
**Meaning:** The straight line that minimizes the sum of squared vertical distances to the data points. It is used for calibration curves and for extracting physical constants from slope and intercept, ideally reported with uncertainties.
**Usage:** "Fit a line to the log-log data, the slope is our convergence order."
**Related:** least squares, residual plot, correlation coefficient, polynomial fitting (polyfit)
**Plain:** The straight line that runs as close as possible to all your data points, showing the overall trend.
**Simple:** Laying a ruler through a cloud of dots so it sits as evenly among them as it can.

### residual plot
**Meaning:** A plot of the differences between data and fitted model, against the input or the predicted value. A good fit leaves structureless scatter. Curves, trends or a funnel shape show a wrong model or noise that changes in size.
**Usage:** "The R squared looks fine, but the residual plot is clearly curved."
**Related:** line of best fit (linear regression), least squares, outlier, overfitting
**Plain:** A chart of what the model got wrong at each point. If a pattern shows up there, the model is missing something.
**Simple:** If your kitchen scale is always off more for heavy items, charting the errors shows that slope at once.

### overfitting
**Meaning:** When a fitted model has so much freedom that it follows the noise in the data as well as the real relationship. The fit looks excellent on the points used but predicts badly between them or on new measurements.
**Usage:** "A ninth-degree polynomial through ten points is pure overfitting."
**Related:** regularization, polynomial fitting (polyfit), cross-validation, residual plot
**Plain:** The model memorizes the random wobbles in the data and misses the actual rule.
**Simple:** A suit tailored to fit you while slouching and holding your breath will not fit on any other day.

### regularization
**Meaning:** Adding extra information, typically a penalty on large or rough solutions, to a fitting or inverse problem that noisy data cannot determine well. The penalty weight trades closeness to the data against stability of the solution.
**Usage:** "Without regularization the reconstructed source is pure noise. Try Tikhonov and tune lambda."
**Related:** Tikhonov regularization, ill-posed problem, overfitting, deconvolution
**Plain:** An added preference for smooth or small answers, which stops the calculation from producing wild results to match noisy data.
**Simple:** Asked to draw a route from a few blurry sightings, you prefer a sensible path over frantic zigzags.

### L1 and L2 norm
**Meaning:** Two ways to measure the size of a vector: the L1 norm adds the absolute values, the L2 norm takes the square root of the summed squares. In fitting, L2 is sensitive to outliers, L1 resists them, and L1 penalties favor solutions with many zeros.
**Usage:** "One bad sensor is dragging the L2 fit around, try minimizing the L1 norm."
**Related:** least squares, regularization, outlier, max norm
**Plain:** Two ways to turn many errors into one size: add them up plainly, or square them first so big ones count much more.
**Simple:** L1 is walking city blocks between two corners. L2 is the straight line a bird would fly.

### derivative-free optimization
**Meaning:** Methods that minimize a function using only its values, such as Nelder-Mead, pattern search or surrogate methods. They suit noisy simulations or black-box programs without gradients, but scale poorly as the number of variables grows.
**Usage:** "The solver output is too noisy for finite differences, go derivative-free with Nelder-Mead."
**Related:** Nelder-Mead method, Bayesian optimization, particle swarm optimization
**Plain:** Finding the best setting by trying values and comparing results, without knowing which direction is downhill.
**Simple:** Tuning an old radio by turning the knob, listening and turning again.

### Bayesian optimization
**Meaning:** A method for optimizing expensive functions, such as a simulation that takes hours. It fits a cheap probabilistic surrogate, often a Gaussian process, to the runs so far and picks the next input by balancing promising regions against unexplored ones.
**Usage:** "Each CFD run takes six hours, so let Bayesian optimization choose the next design."
**Related:** Gaussian process, surrogate model, acquisition function, derivative-free optimization
**Plain:** A smart way to choose the next experiment when each one is costly, using what earlier tries have taught you.
**Simple:** Drilling for water: after a few holes you pick the next spot where success looks likely or nothing is known yet.

### particle swarm optimization
**Meaning:** A population-based search where many candidate solutions move through parameter space, each pulled toward its own best position and the best found by the group. It needs no derivatives but many evaluations, and does not guarantee the optimum.
**Usage:** "We threw a particle swarm at the calibration since the landscape is full of local minima."
**Related:** genetic algorithm, derivative-free optimization, global optimization (basin hopping), heuristic
**Plain:** A search where many trial answers wander around and tell each other where they found the best results.
**Simple:** Friends searching a park for the best picnic spot, each drifting toward their own favorite and the group's favorite.

### heuristic
**Meaning:** A practical rule or strategy that finds good answers quickly without a proof that they are the best. In optimization it is used for huge combinatorial problems and inside exact solvers to find good starting solutions early.
**Usage:** "The greedy heuristic is within a few percent and takes seconds, the exact solve takes all night."
**Related:** greedy algorithm, metaheuristic, particle swarm optimization, optimality gap
**Plain:** A sensible shortcut or rule of thumb that usually works well but cannot promise the best result.
**Simple:** Packing a suitcase by putting big things in first. It works nicely, though a better arrangement may exist.

### global optimization (basin hopping)
**Meaning:** Methods that search for the lowest value over the whole domain rather than the nearest valley. Basin hopping, for example, repeatedly perturbs the current point, runs a local minimizer and accepts or rejects the new minimum.
**Usage:** "Use basinhopping from SciPy, a single local run just finds whatever molecule shape is closest."
**Related:** local vs global minimum, simulated annealing, multistart, particle swarm optimization
**Plain:** Searching for the very best answer among many good-looking ones, by deliberately jumping around and checking new areas.
**Simple:** Exploring a mountain range valley by valley, hopping over the ridges, and remembering the deepest one you visited.

### finite-difference gradient check
**Meaning:** A test that compares a hand-coded or adjoint gradient with a finite-difference estimate, usually along a few random directions. The mismatch should shrink as the step shrinks until rounding error takes over.
**Usage:** "The optimizer stalls, run a gradient check before blaming the method."
**Related:** central difference, complex-step derivative, automatic differentiation, adjoint method
**Plain:** Double-checking a formula for slopes by nudging the input a tiny bit and seeing how much the output really changes.
**Simple:** The sign says the road climbs 5 percent, so you measure the height at two points to see if that is true.

### complex-step derivative
**Meaning:** A derivative estimate that evaluates a function at x plus a tiny imaginary step ih and takes the imaginary part divided by h. It involves no subtraction of close numbers, so the step can be extremely small. The code must accept complex inputs.
**Usage:** "With a complex step of 1e-30 the derivative matches to machine precision."
**Related:** finite-difference gradient check, catastrophic cancellation, automatic differentiation
**Plain:** A neat math trick using imaginary numbers to measure a slope almost perfectly.
**Simple:** Instead of weighing a truck with and without a feather and subtracting, you get a separate dial that shows only the feather.

### forward vs reverse mode AD
**Meaning:** The two ways to apply automatic differentiation. Forward mode carries derivatives along with the computation, costing roughly one pass per input. Reverse mode records it and propagates backward, costing roughly one pass per output but needing memory for intermediates.
**Usage:** "We have a million parameters and one loss, so it has to be reverse mode."
**Related:** automatic differentiation, adjoint method, checkpointing, JAX
**Plain:** Two directions for calculating how outputs depend on inputs. Which is cheaper depends on whether there are fewer inputs or fewer outputs.
**Simple:** Tracing a river from one spring downstream to all its mouths, or from one mouth back up to all its springs.

### chaos (sensitive dependence, butterfly effect)
**Meaning:** Behavior of a deterministic system where tiny differences in starting values grow exponentially, so long-range prediction of exact states fails. In simulations even rounding or a different core count can change the trajectory, while statistics often stay meaningful.
**Usage:** "The two runs diverge after day ten because the system is chaotic, compare the averages instead."
**Related:** Lyapunov exponent, attractor (Lorenz system), forecast ensemble spread
**Plain:** The rules are fixed, yet a tiny change at the start leads to a completely different outcome later.
**Simple:** Two leaves dropped side by side into a rushing stream soon end up far apart.

### attractor (Lorenz system)
**Meaning:** A set of states that a system's trajectories settle toward over time, such as a point, a loop or a fractal strange attractor. The Lorenz system, a three-variable model of convection, produces the well-known butterfly-shaped one and is a standard test case.
**Usage:** "Integrate the Lorenz system and plot it in 3D, you should see the two-lobed attractor."
**Related:** chaos (sensitive dependence, butterfly effect), Lyapunov exponent, phase space, dynamical system
**Plain:** A shape or place that a changing system keeps drifting back to, even if it never repeats exactly.
**Simple:** A marble in a bowl always ends up circling near the bottom, wherever you let it go.

### Lyapunov exponent
**Meaning:** The average exponential rate at which two very close trajectories separate. A positive largest exponent signals chaos, and its inverse gives a rough time scale beyond which detailed predictions are lost.
**Usage:** "With that Lyapunov exponent, better initial data only buys a few more time units of forecast."
**Related:** chaos (sensitive dependence, butterfly effect), attractor (Lorenz system), predictability
**Plain:** A number saying how quickly two almost identical starting situations drift apart.
**Simple:** Like a doubling time for a small disagreement: the shorter it is, the sooner a forecast becomes useless.

### nearest-neighbor interpolation
**Meaning:** Estimating a value by copying the closest sample. It is fast, invents no new values and so suits labels and category maps, but gives blocky, discontinuous results for smooth fields.
**Usage:** "Resample the segmentation mask with nearest neighbor, linear would create labels that don't exist."
**Related:** linear interpolation, spline interpolation, resampling, k-d tree
**Plain:** To fill in a missing spot, just use the value of the closest known point.
**Simple:** Not knowing the price of one house, you assume it matches the house right next door.

### polynomial fitting (polyfit)
**Meaning:** Least-squares fitting of a polynomial of chosen degree to data, for example with NumPy's Polynomial.fit or the older polyfit. High degrees become ill-conditioned and swing wildly, especially outside the data range.
**Usage:** "A degree-two polyfit is enough for the calibration, don't extrapolate it past the last point."
**Related:** line of best fit (linear regression), least squares, overfitting, spline interpolation
**Plain:** Finding a smooth curve of a simple mathematical type that follows your data points closely.
**Simple:** Bending a wire into one smooth arc that passes near all the dots without having to touch each one.

### k-d tree
**Meaning:** A binary tree that splits points along one coordinate at a time, making nearest-neighbor and radius searches much faster than checking every point. It is used in particle methods, interpolation between meshes and point clouds, and loses its advantage in high dimensions.
**Usage:** "Build a k-d tree with scipy.spatial once, then query it for every target point."
**Related:** nearest-neighbor interpolation, octree, neighbor search, point cloud
**Plain:** A way of organizing points in space so the closest one can be found quickly.
**Simple:** Finding a seat number by first choosing the half of the hall, then the row, instead of checking every chair.

### convex hull
**Meaning:** The smallest convex shape containing a set of points, like a rubber band stretched around them. In data work it bounds the region where interpolation is possible, since methods such as SciPy's griddata give no linear value outside it.
**Usage:** "Those NaNs are query points outside the convex hull of the measurements."
**Related:** Delaunay triangulation, extrapolation, computational geometry
**Plain:** The tightest outline without dents that fits around a group of points.
**Simple:** A rubber band snapped around a handful of pins on a board.

### NURBS
**Meaning:** Non-uniform rational B-splines, a mathematical way to describe curves and surfaces with control points, weights and knots. CAD systems use them because they represent free-form shapes and exact circles alike. Simulation meshers have to approximate them with elements.
**Usage:** "The mesher struggles because the CAD surface is hundreds of tiny NURBS patches."
**Related:** B-spline, geometry clean-up (defeaturing), surface triangulation (STL mesh), isogeometric analysis
**Plain:** The math behind smooth shapes in design software, where a few handle points control how a surface bends.
**Simple:** Shaping a car hood by pulling a few magnets that tug a smooth flexible sheet.

### Brownian motion (Wiener process)
**Meaning:** A continuous random process whose increments are independent and normally distributed, with variance proportional to elapsed time. It is the noise source in stochastic differential equations for diffusing particles and financial prices.
**Usage:** "Scale the noise with the square root of dt, that's how Brownian motion increments behave."
**Related:** stochastic differential equation, random walk, Euler-Maruyama method, diffusion
**Plain:** The jittery, random wandering of something that gets nudged constantly, such as a dust grain in water.
**Simple:** A beach ball in a crowd, tapped from all sides, drifting with no goal.

### signal processing
**Meaning:** The methods for cleaning, transforming and extracting information from sampled measurements, such as filtering, Fourier analysis and peak detection. In research it turns raw instrument or sensor recordings into quantities that can be analyzed.
**Usage:** "Most of the experiment code is signal processing: detrend, filter, then find the peaks."
**Related:** sampling (signal sampling), digital filter (FIR and IIR filter), fast Fourier transform, deconvolution
**Plain:** Working on recorded measurements with a computer to remove noise and pull out the useful part.
**Simple:** Cleaning up an old crackly recording so you can clearly hear what was said.

### deconvolution
**Meaning:** Estimating the original signal or image from one blurred by a known or estimated instrument response, such as a point spread function. Direct division in Fourier space amplifies noise badly, so regularized or iterative methods are used.
**Usage:** "Deconvolve with the measured point spread function, and use Richardson-Lucy so the noise stays tame."
**Related:** convolution, point spread function, regularization, ill-posed problem
**Plain:** Computing what the sharp picture or signal looked like before the measuring device smeared it.
**Simple:** Knowing exactly how a shaky camera moved, you work backwards to sharpen the photo.

### inverse Fourier transform
**Meaning:** The operation that rebuilds a signal from its frequency components. A common workflow is to transform, remove or scale some frequencies, and transform back. Libraries differ in where they put the 1/N normalization.
**Usage:** "Call irfft with the original length, otherwise an odd-sized signal comes back one sample short."
**Related:** fast Fourier transform, frequency domain vs time domain, digital filter (FIR and IIR filter)
**Plain:** The step that turns a list of rhythms and their strengths back into the original signal.
**Simple:** Playing all the listed notes together at the right loudness to hear the chord again.

### decision variable and constraint
**Meaning:** The two ingredients that frame an optimization problem besides the objective. Decision variables are the quantities the optimizer may change, such as dimensions or production amounts, and constraints are the equations or limits any acceptable choice must satisfy.
**Usage:** "Wall thickness is a decision variable, maximum stress is a constraint."
**Related:** objective function (cost function), feasible region, infeasible problem, Lagrange multiplier
**Plain:** The things you are free to choose, and the rules your choice has to obey.
**Simple:** Planning dinner: how much of each dish is your choice, and the budget is the limit.

### infeasible problem
**Meaning:** An optimization problem with no point that satisfies all constraints at once. It usually means conflicting limits or a modeling or unit mistake. Solvers can help by computing a small set of constraints that cannot hold together.
**Usage:** "The model is infeasible, ask the solver for the IIS and see which constraints clash."
**Related:** decision variable and constraint, feasible region, irreducible infeasible set, slack variable
**Plain:** The rules contradict each other, so no answer can exist.
**Simple:** Wanting a meeting after 3 pm that also ends before 2 pm.

### Gurobi and CPLEX
**Meaning:** Two widely used commercial solvers for linear, integer and quadratic optimization. Models are passed to them from Python, C++ or modeling languages, and they require a license, with free options for academics under certain conditions.
**Usage:** "The open-source solver needs an hour on this schedule, Gurobi closes the gap in two minutes."
**Related:** mixed-integer programming (MIP, MILP), Pyomo and JuMP, branch and bound, optimality gap
**Plain:** Paid programs that solve large planning problems, such as finding the cheapest delivery schedule.
**Simple:** Professional route planners you hire when working out every option by hand would take forever.

### Pyomo and JuMP
**Meaning:** Modeling tools for writing optimization problems in terms of variables, objective and constraints, Pyomo in Python and JuMP in Julia. They translate the model for a separate solver, so solvers can be swapped without rewriting it.
**Usage:** "We prototype in JuMP with an open solver and switch to the commercial one for the big instances."
**Related:** Gurobi and CPLEX, decision variable and constraint, objective function (cost function), solver
**Plain:** Tools that let you describe a planning problem in readable code, which another program then solves.
**Simple:** You write the order in plain terms, and any of several kitchens can cook it.

### knapsack and scheduling problems
**Meaning:** Two classic families of combinatorial optimization. Knapsack chooses items of highest total value within a capacity limit. Scheduling assigns jobs to machines and times under precedence and resource rules. Both are generally NP-hard and often modeled as integer programs.
**Usage:** "Packing jobs onto the nodes is really a knapsack problem in disguise."
**Related:** mixed-integer programming (MIP, MILP), heuristic, branch and bound, dynamic programming
**Plain:** Puzzles about what to pick when space is limited, and who does which task when.
**Simple:** Choosing what fits in one hiking backpack, or arranging shifts so every hour is covered.

### traveling salesman problem
**Meaning:** Finding the shortest closed tour that visits each of a set of places exactly once. It is NP-hard and a standard benchmark for exact methods and heuristics, and the same structure appears in drilling paths, sequencing and instrument scheduling.
**Usage:** "Ordering the telescope targets to minimize slewing is basically a traveling salesman problem."
**Related:** heuristic, mixed-integer programming (MIP, MILP), simulated annealing
**Plain:** Finding the shortest round trip through many places. The number of possible routes explodes as places are added.
**Simple:** Running ten errands and getting home with the least walking.

### stochastic gradient descent (SGD)
**Meaning:** A variant of gradient descent that estimates the gradient from a random subset of the data at each step. Steps are cheap but noisy, which suits very large fitting problems. The step size schedule strongly affects convergence.
**Usage:** "The dataset doesn't fit in memory, so fit it with SGD in small batches."
**Related:** gradient descent, learning rate, mini-batch
**Plain:** Improving a model step by step while looking at only a small random sample of the data each time.
**Simple:** Adjusting a soup recipe after tasting a spoonful, not after finishing the whole pot.

### surface triangulation (STL mesh)
**Meaning:** A description of an object's surface as connected triangles. STL files store only the triangles and their normals, with no units or shared topology, so simulation tools often need them checked and repaired before volume meshing.
**Usage:** "The STL isn't watertight, the volume mesher leaks through a gap near the inlet."
**Related:** geometry clean-up (defeaturing), Delaunay triangulation, NURBS, mesh generation
**Plain:** Representing the outside of a 3D object with lots of small flat triangles.
**Simple:** A paper model of a globe folded from many flat pieces looks round enough if the pieces are small.

### point-in-polygon test
**Meaning:** A check whether a point lies inside a closed outline, commonly by counting how often a ray from the point crosses the edges: an odd count means inside. It is used to assign measurements to regions and to mask grid cells.
**Usage:** "Run a point-in-polygon test to drop all samples that fall outside the catchment boundary."
**Related:** ray casting, winding number, geographic information system (GIS)
**Plain:** Working out whether a location is inside or outside a drawn area.
**Simple:** Walking straight away from where you stand: cross the fence once and you started inside, twice and you started outside.

### geographic information system (GIS)
**Meaning:** Software for storing, analyzing and mapping data tied to locations, combining vector features and raster grids in defined coordinate reference systems. Environmental and earth scientists use it to overlay measurements, terrain and model output.
**Usage:** "Reproject both layers to the same CRS in the GIS before you intersect them."
**Related:** coordinate reference system, raster data, point-in-polygon test, satellite remote sensing data
**Plain:** A program that puts information on maps and lets you compare layers, such as rainfall on top of soil types.
**Simple:** Stacking see-through map sheets to find where flood zones and houses overlap.
