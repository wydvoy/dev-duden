# Control Systems

## Fundamentals

### Control System
**Meaning:** A system that measures output, computes error against a reference, and actuates to reduce error.
**Usage:** "The motor control system regulates speed using encoder feedback."
**Related:** Feedback, Controller, Actuator, Sensor

### Feedback Loop
**Meaning:** A circular path where output is measured and used to adjust input.
**Usage:** "The closed feedback loop corrects position drift every cycle."
**Related:** Closed Loop, Open Loop, Controller

### Open Loop
**Meaning:** Control without feedback; input is applied blindly assuming the desired effect.
**Usage:** "Open loop stepper control loses steps under load without detection."
**Related:** Feedback, Feedforward, Blind

### Closed Loop
**Meaning:** Control incorporating measured output to correct errors.
**Usage:** "Closed loop velocity control rejects load disturbances automatically."
**Related:** Feedback Loop, Controller, Error

### Setpoint
**Meaning:** The desired value (reference) the controller aims to achieve.
**Usage:** "The setpoint is 90 degrees; the actual angle oscillates around it."
**Related:** Reference, Target, Goal, Command

### Error Signal
**Meaning:** The difference between setpoint and measured output.
**Usage:** "The PID error term drives the actuator until error approaches zero."
**Related:** Setpoint, Feedback, PID

### Disturbance
**Meaning:** An external influence that perturbs the output away from the setpoint.
**Usage:** "Wind disturbance pushes the drone off its hover position."
**Related:** Rejection, Feedback, Robustness

### Plant
**Meaning:** The physical system being controlled (motor, arm, vehicle dynamics).
**Usage:** "System identification models the plant transfer function."
**Related:** System, Dynamics, Transfer Function

## PID Control

### PID Controller
**Meaning:** A controller combining proportional, integral, and derivative terms acting on error.
**Usage:** "Tune the PID gains until overshoot falls below five percent."
**Related:** Proportional, Integral, Derivative, Tuning

### Proportional Term (P)
**Meaning:** Control output proportional to current error.
**Usage:** "Higher proportional gain speeds response but increases overshoot."
**Related:** PID, Gain, Error

### Integral Term (I)
**Meaning:** Control output proportional to accumulated error over time, eliminating steady-state error.
**Usage:** "Integral action removes the steady-state offset under constant load."
**Related:** PID, Accumulation, Steady-state, Windup

### Derivative Term (D)
**Meaning:** Control output proportional to rate of change of error (or measurement), providing damping.
**Usage:** "Derivative gain damps oscillations but amplifies sensor noise."
**Related:** PID, Rate, Damping, Noise

### PID Tuning
**Meaning:** Selecting gains (Kp, Ki, Kd) for desired performance, e.g., Ziegler-Nichols or manual trial.
**Usage:** "PID tuning by relay auto-tuning found gains in two minutes."
**Related:** Gains, Ziegler-Nichols, Stability

### Integral Windup
**Meaning:** Accumulation of integral error during actuator saturation, causing overshoot on recovery.
**Usage:** "Anti-windup clamping prevents integral buildup while saturated."
**Related:** Saturation, Anti-windup, Overshoot

### Anti-Windup
**Meaning:** A technique limiting integral accumulation when the actuator saturates.
**Usage:** "Back-calculation anti-windup keeps the integrator bounded."
**Related:** Integral Windup, Saturation, Clamping

### Derivative Kick
**Meaning:** A spike in derivative output when the setpoint changes abruptly.
**Usage:** "Derivative on measurement avoids setpoint kick."
**Related:** Derivative, Setpoint Change, Filtering

### Cascade Control
**Meaning:** Nested loops where an outer loop sets the setpoint of an inner faster loop.
**Usage:** "Cascade control runs position outer loop commanding velocity inner loop."
**Related:** Nested Loop, Inner Loop, Outer Loop

### Feedforward Control
**Meaning:** Using a model of expected load/disturbance to preemptively apply corrective input.
**Usage:** "Gravity feedforward cancels the arm's weight before feedback sees error."
**Related:** Model-based, Prediction, Disturbance

## Advanced Control

### Model Predictive Control (MPC)
**Meaning:** Control optimizing future inputs over a horizon using a dynamics model and constraints.
**Usage:** "MPC for the quadcopter respects thrust limits while tracking aggressive trajectories."
**Related:** Optimization, Horizon, Constraints, NMP C

### Nonlinear MPC (NMPC)
**Meaning:** MPC with nonlinear dynamics models solved via nonlinear optimization each step.
**Usage:** "NMPC handles the unicycle's nonholonomic constraints directly."
**Related:** MPC, Nonlinear, Optimization

### Linear Quadratic Regulator (LQR)
**Meaning:** An optimal state-feedback controller minimizing quadratic cost from the linearized model.
**Usage:** "LQR gains balance stability of the inverted pendulum."
**Related:** Optimal Control, State Feedback, Riccati

### Linear Quadratic Gaussian (LQG)
**Meaning:** LQR combined with Kalman filtering for systems with process and measurement noise.
**Usage:** "LQG separates estimation (Kalman) from control (LQR)."
**Related:** LQR, Kalman Filter, Separation Principle

### State Feedback
**Meaning:** Control law u = -Kx using full (estimated) state vector.
**Usage:** "State feedback places closed-loop poles via the gain matrix K."
**Related:** LQR, Gain, Pole Placement

### Pole Placement
**Meaning:** Choosing feedback gains to place closed-loop eigenvalues at desired locations.
**Usage:** "Pole placement at -5 ± 3i gives the desired damping and speed."
**Related:** State Feedback, Eigenvalues, Ackermann

### Optimal Control
**Meaning:** Finding inputs minimizing a cost functional over time subject to dynamics and constraints.
**Usage:** "Optimal control via Pontryagin's principle yields bang-bang thrust profiles."
**Related:** MPC, LQR, Calculus of Variations

### Robust Control
**Meaning:** Control guaranteeing performance despite model uncertainty and disturbances (H-infinity).
**Usage:** "Robust control certifies stability against 30 percent inertia variation."
**Related:** H-infinity, Uncertainty, Stability Margin

### Adaptive Control
**Meaning:** Control adjusting its parameters online in response to changing plant dynamics.
**Usage:** "Adaptive control compensates for payload changes mid-operation."
**Related:** Parameter Estimation, MRAC, Self-tuning

### Model Reference Adaptive Control (MRAC)
**Meaning:** Adaptive scheme forcing plant response to match a reference model.
**Usage:** "MRAC adapts the gain when the robot picks up a heavy tool."
**Related:** Adaptive Control, Reference Model

## Estimation and Filtering

### State Estimation
**Meaning:** Inferring unmeasured internal state (pose, velocity, biases) from sensor measurements.
**Usage:** "State estimation fuses IMU and encoders at 200 Hz."
**Related:** Kalman Filter, Observer, Fusion

### Observer
**Meaning:** An estimator reconstructing state from input/output measurements with guaranteed convergence.
**Usage:** "Luenberger observer estimates motor velocity from current and encoder data."
**Related:** State Estimation, Kalman, Luenberger

### Kalman Filter
**Meaning:** Recursive optimal estimator for linear systems with Gaussian noise.
**Usage:** "Kalman filter prediction uses the motion model; update uses encoder data."
**Related:** EKF, UKF, State Estimation

### Extended Kalman Filter (EKF)
**Meaning:** Nonlinear Kalman filter linearizing around the current estimate for prediction and update.
**Usage:** "EKF handles nonlinear unicycle kinematics for localization."
**Related:** Kalman Filter, Nonlinear, Linearization

### Unscented Kalman Filter (UKF)
**Meaning:** Sigma-point filter avoiding Jacobians by propagating sample points through nonlinearity.
**Usage:** "UKF captures orientation nonlinearity better than EKF linearization."
**Related:** Sigma Points, EKF, Nonlinear

### Complementary Filter
**Meaning:** A simple fixed-gain fusion blending gyroscope integration with accelerometer correction.
**Usage:** "Complementary filter gives stable roll/pitch without full Kalman tuning."
**Related:** IMU, Gyroscope, Accelerometer, Fusion

### Low-Pass Filter
**Meaning:** A filter attenuating high-frequency components, passing slow signals.
**Usage:** "Low-pass filter at 10 Hz removes encoder quantization noise."
**Related:** Filtering, Cutoff Frequency, Smoothing

### High-Pass Filter
**Meaning:** A filter attenuating low-frequency components, passing fast signals.
**Usage:** "High-pass filter removes drift from double-integrated accelerometer data."
**Related:** Filtering, Drift, Cutoff

### Moving Average Filter
**Meaning:** A finite impulse response filter averaging the last N samples.
**Usage:** "Moving average of encoder counts smooths velocity estimates."
**Related:** FIR Filter, Smoothing, Window

## Stability and Performance

### Stability
**Meaning:** Whether errors decay (asymptotically) or grow (unstable) under feedback.
**Usage:** "Gain margin of 6 dB ensures stability despite modeling errors."
**Related:** BIBO, Lyapunov, Margins, Poles

### BIBO Stability
**Meaning:** Bounded-input bounded-output stability: bounded inputs produce bounded outputs.
**Usage:** "The closed loop is BIBO stable if all poles lie in the left half-plane."
**Related:** Stability, Poles, Bounded

### Lyapunov Stability
**Meaning:** Stability defined by existence of a Lyapunov function decreasing along trajectories.
**Usage:** "Lyapunov analysis proves the controller stabilizes the pendulum upright."
**Related:** Stability, Energy, Lyapunov Function

### Steady-State Error
**Meaning:** Residual error remaining after transients settle under constant setpoint/disturbance.
**Usage:** "Integral action eliminates steady-state error to constant torque loads."
**Related:** Offset, Integral, Type

### Overshoot
**Meaning:** The amount by which the response exceeds the setpoint on first approach.
**Usage:** "Overshoot of 15 percent was reduced by increasing derivative gain."
**Related:** Transient, Damping, Settling

### Settling Time
**Meaning:** Time for the response to stay within a tolerance band around the setpoint.
**Usage:** "Settling time spec is under two seconds within two percent."
**Related:** Transient, Tolerance Band, Response

### Rise Time
**Meaning:** Time to go from 10 percent to 90 percent of setpoint.
**Usage:** "Rise time of 0.3 seconds indicates a fast servo loop."
**Related:** Transient, Bandwidth, Speed

### Bandwidth
**Meaning:** The frequency range over which the closed loop tracks commands with acceptable error.
**Usage:** "Control bandwidth of 20 Hz limits disturbance rejection above that frequency."
**Related:** Frequency Response, Cutoff, Tracking

### Phase Margin
**Meaning:** The phase lag remaining before instability at gain crossover frequency.
**Usage:** "Phase margin above 45 degrees gives well-damped response."
**Related:** Gain Margin, Stability, Bode

### Gain Margin
**Meaning:** How much gain can increase before the loop goes unstable.
**Usage:** "Gain margin of 8 dB tolerates actuator gain variation."
**Related:** Phase Margin, Stability, Robustness

### Damping Ratio
**Meaning:** ζ parameter governing oscillatory decay of second-order response.
**Usage:** "Damping ratio 0.7 balances overshoot and settling time."
**Related:** Overshoot, Second Order, ζ

### Natural Frequency
**Meaning:** The undamped oscillation frequency ωn of a second-order system.
**Usage:** "Natural frequency sets the corner to place closed-loop bandwidth above."
**Related:** ωn, Resonance, Second Order

## Frequency Domain

### Transfer Function
**Meaning:** The Laplace-domain ratio of output to input for a linear system.
**Usage:** "Plant transfer function 1/(s²+2s+1) identifies a double pole."
**Related:** Laplace, Pole, Zero, System

### Pole
**Meaning:** A root of the characteristic polynomial; poles in the RHP imply instability.
**Usage:** "A pole at +2 in the right half-plane makes the plant unstable."
**Related:** Eigenvalue, Stability, Transfer Function

### Zero
**Meaning:** A root of the numerator; zeros affect transient shape but not stability (except RHP zeros).
**Usage:** "Right-half-plane zero causes inverse response (non-minimum phase)."
**Related:** Transfer Function, Non-minimum Phase

### Bode Plot
**Meaning:** Frequency response plots (magnitude and phase vs frequency) for stability analysis.
**Usage:** "Bode plot crossover at 5 Hz with 50 degree phase margin looks good."
**Related:** Gain Margin, Phase Margin, Frequency Response

### Nyquist Plot
**Meaning:** A polar plot of frequency response used to assess closed-loop stability via encirclements.
**Usage:** "Nyquist criterion confirms stability without computing poles."
**Related:** Stability, Encirclement, Frequency Response

### Frequency Response
**Meaning:** System output as a function of sinusoidal input frequency.
**Usage:** "Frequency response testing sweeps chirp signals across the bandwidth."
**Related:** Bode, Nyquist, Sinusoid

### Lead Compensator
**Meaning:** A compensator adding phase lead to increase stability margin and bandwidth.
**Usage:** "Lead network adds 40 degrees phase at crossover."
**Related:** Compensation, Phase Lead, Lag

### Lag Compensator
**Meaning:** A compensator adding gain at low frequencies to reduce steady-state error.
**Usage:** "Lag compensation improves steady-state accuracy with minimal phase loss at crossover."
**Related:** Compensation, Phase Lag, Steady-state

## Multivariable and Coordination

### MIMO Control
**Meaning:** Multi-input multi-output control coordinating coupled actuators (e.g., quadrotor).
**Usage:** "MIMO controller decouples roll/pitch/yaw for the drone."
**Related:** SISO, Decoupling, Multivariable

### SISO Control
**Meaning:** Single-input single-output control of one actuator/output pair.
**Usage:** "Each wheel uses independent SISO speed loops."
**Related:** MIMO, Decoupled, Single Loop

### Decoupling
**Meaning:** Designing controllers so one input affects only its assigned output.
**Usage:** "Feedforward decoupling cancels cross-coupling between joints."
**Related:** MIMO, Interaction, Feedforward

### Coordinated Control
**Meaning:** Synchronizing multiple actuators to follow a coupled trajectory (e.g., dual-arm).
**Usage:** "Coordinated control maintains grasp pose while carrying a tray with two arms."
**Related:** Multi-arm, Synchronization, Formation

## Implementation

### Control Frequency
**Meaning:** The rate at which the controller samples sensors and updates actuators (Hz).
**Usage:** "Moving arm control from 50 Hz to 200 Hz halved tracking lag."
**Related:** Loop Rate, Sample Rate, Delay

### Sample Time
**Meaning:** The period between successive control computations.
**Usage:** "Sample time of 5 ms sets the discrete-time stability limits."
**Related:** Control Frequency, Discrete, Period

### Discretization
**Meaning:** Converting a continuous-time controller to discrete-time (e.g., Tustin, zero-order hold).
**Usage:** "Tustin discretization preserves frequency response better than Euler."
**Related:** Discrete, ZOH, Bilinear Transform

### Computational Delay
**Meaning:** Latency introduced by sensor reading, computation, and communication in the loop.
**Usage:** "Computational delay of 8 ms adds phase lag eroding phase margin."
**Related:** Latency, Phase Margin, Loop Delay

### Actuator Saturation
**Meaning:** Actuator hitting its physical limit (max torque, voltage, force).
**Usage:** "Actuator saturation during aggressive moves causes integral windup."
**Related:** Limit, Windup, Anti-windup

### Rate Limit
**Meaning:** A bound on how fast an actuator command can change per second.
**Usage:** "Slew rate limit of 30 degrees per second protects the gearbox."
**Related:** Slew Rate, Actuator Limit, Smoothness

### Deadband
**Meaning:** A small error region where no control action is applied to avoid chatter.
**Usage:** "Deadband of 0.5 mm prevents motor hunting at rest."
**Related:** Chatter, Hysteresis, Threshold

### Quantization
**Meaning:** Discretization of continuous values by finite sensor/actuator resolution.
**Usage:** "Encoder quantization introduces limit-cycle oscillation in velocity control."
**Related:** Resolution, Encoder, Limit Cycle

### Limit Cycle
**Meaning:** Sustained oscillation caused by nonlinearities (deadband, quantization, saturation).
**Usage:** "Quantization limit cycle makes the servo buzz at standstill."
**Related:** Oscillation, Nonlinear, Quantization

## Safety in Control

### Failsafe Mode
**Meaning:** A degraded safe behavior entered on fault detection (hold, brake, return).
**Usage:** "Communication loss triggers failsafe hover, then landing."
**Related:** Safety, Fault, Degradation

### Watchdog Timer
**Meaning:** A hardware timer resetting the controller if software fails to service it.
**Usage:** "Watchdog resets the motor controller if the main loop hangs."
**Related:** Safety, Timeout, Reset

### Emergency Stop (E-Stop)
**Meaning:** A hardwired mechanism immediately cutting actuator power on demand.
**Usage:** "Pressing the E-stop dumps torque within 10 milliseconds."
**Related:** Safety, Stop Category, Power Cut

### Torque Limit
**Meaning:** Maximum allowable joint/motor torque enforced by the drive.
**Usage:** "Torque limit of 40 Nm protects the wrist gearbox."
**Related:** Actuator Limit, Safety, Saturation

### Velocity Limit
**Meaning:** Maximum allowed joint or Cartesian speed.
**Usage:** "Velocity limit ensures the arm cannot exceed safe collaborative speed."
**Related:** Speed Limit, Safety, ISO 15066

### Gain Scheduling
**Meaning:** Switching controller gains based on operating point (speed, payload, configuration).
**Usage:** "Gain scheduling raises gains at high speed for tighter tracking."
**Related:** Adaptive, Operating Point, Scheduling

## Identification and Tuning

### System Identification
**Meaning:** Estimating a mathematical model from input/output data.
**Usage:** "System identification fits ARX model from chirp excitation tests."
**Related:** Modeling, ARX, Experiment

### Step Response
**Meaning:** Output response to a sudden step input, revealing speed, overshoot, steady-state.
**Usage:** "Step response shows 20 percent overshoot and 1 s settling."
**Related:** Transient, Characterization

### Impulse Response
**Meaning:** Output response to an impulsive input; its integral gives step response.
**Usage:** "Impulse response decay time indicates the dominant pole."
**Related:** Convolution, Green's Function

### Chirp Signal
**Meaning:** A swept-frequency sinusoid used to measure frequency response.
**Usage:** "Chirp from 0.1 to 50 Hz excited the servo for Bode identification."
**Related:** Frequency Sweep, Excitation, Bode

### Ziegler-Nichols Method
**Meaning:** Heuristic PID tuning rules from open-loop step or closed-loop ultimate gain experiments.
**Usage:** "Ziegler-Nichols gave initial gains, hand-tuned thereafter."
**Related:** PID Tuning, Ultimate Gain, Heuristic

### Relay Auto-Tuning
**Meaning:** Auto-tuning inducing controlled oscillations to find ultimate gain and period.
**Usage:** "Relay auto-tuning sets PID gains without manual iteration."
**Related:** Auto-tuning, Ultimate Gain, Oscillation
