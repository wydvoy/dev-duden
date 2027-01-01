# Control Systems

## Fundamentals

### Control System
**Meaning:** A system that measures output, computes error against a reference, and actuates to reduce error.
**Usage:** "The motor control system regulates speed using encoder feedback."
**Related:** Feedback, Controller, Actuator, Sensor
**Plain:** A system that measures what is actually happening, compares it with what should happen, and acts to shrink the difference.
**Simple:** A home heater reads the room at 18 degrees, wants 21, and runs until the reading matches.

### Feedback Loop
**Meaning:** A circular path where output is measured and used to adjust input.
**Usage:** "The closed feedback loop corrects position drift every cycle."
**Related:** Closed Loop, Open Loop, Controller
**Plain:** A cycle where a system's result is measured and that measurement is used to adjust what the system does next.
**Simple:** A robot drifts left, its sensor notices, and it steers slightly right, checking again and again as it goes.

### Open Loop
**Meaning:** Control without feedback; input is applied blindly assuming the desired effect.
**Usage:** "Open loop stepper control loses steps under load without detection."
**Related:** Feedback, Feedforward, Blind
**Plain:** Controlling something without checking the result. A command is sent and the system assumes it worked.
**Simple:** A toaster runs for two minutes no matter what, so thin bread burns and thick bread stays pale.

### Closed Loop
**Meaning:** Control incorporating measured output to correct errors.
**Usage:** "Closed loop velocity control rejects load disturbances automatically."
**Related:** Feedback Loop, Controller, Error
**Plain:** A controller measures the actual result, compares it with the goal, and uses that difference to correct its next action.
**Simple:** A shower knob: you feel the water is too cold, turn it warmer, feel again, and keep adjusting.

### Setpoint
**Meaning:** The desired value (reference) the controller aims to achieve.
**Usage:** "The setpoint is 90 degrees; the actual angle oscillates around it."
**Related:** Reference, Target, Goal, Command
**Plain:** The target value a controller is trying to reach, such as a chosen angle, speed or temperature.
**Simple:** You set the oven to 180 degrees. That number is what the oven keeps heating toward.

### Error Signal
**Meaning:** The difference between setpoint and measured output.
**Usage:** "The PID error term drives the actuator until error approaches zero."
**Related:** Setpoint, Feedback, PID
**Plain:** The gap between the target value and what a sensor actually measures. The controller acts to shrink this gap.
**Simple:** The thermostat wants 21 degrees but the room reads 18. That missing 3 degrees is what drives the heater.

### Disturbance
**Meaning:** An external influence that perturbs the output away from the setpoint.
**Usage:** "Wind disturbance pushes the drone off its hover position."
**Related:** Rejection, Feedback, Robustness
**Plain:** An outside push that moves a system away from its target, like wind, a bump or extra weight.
**Simple:** A toy drone hovers still until a gust of wind shoves it sideways off its spot.

### Plant
**Meaning:** The physical system being controlled (motor, arm, vehicle dynamics).
**Usage:** "System identification models the plant transfer function."
**Related:** System, Dynamics, Transfer Function
**Plain:** The physical thing being controlled, such as a motor, a robot arm or a vehicle, including how it naturally moves.
**Simple:** In a cruise control setup, the car itself, with its weight and engine, is the thing being steered toward a speed.

## PID Control

### PID Controller
**Meaning:** A controller combining proportional, integral, and derivative terms acting on error.
**Usage:** "Tune the PID gains until overshoot falls below five percent."
**Related:** Proportional, Integral, Derivative, Tuning
**Plain:** A controller that decides its output from three views of the error: how big it is now, how much has built up over time, and how fast it is changing.
**Simple:** Steering a bike back to the lane line: you lean by how far off you are, how long you've drifted, and how fast you're drifting.

### Proportional Term (P)
**Meaning:** Control output proportional to current error.
**Usage:** "Higher proportional gain speeds response but increases overshoot."
**Related:** PID, Gain, Error
**Plain:** The part of a controller whose push grows with the current error: a big gap gets a big push, a small gap a small one.
**Simple:** Far from the parking spot, you press the gas harder; almost there, you barely touch it.

### Integral Term (I)
**Meaning:** Control output proportional to accumulated error over time, eliminating steady-state error.
**Usage:** "Integral action removes the steady-state offset under constant load."
**Related:** PID, Accumulation, Steady-state, Windup
**Plain:** The part of a controller that adds up error over time, so even a small gap that lingers keeps growing the push until the gap is gone.
**Simple:** A cart stuck just short of the line gets nudged harder each second until it finally reaches it.

### Derivative Term (D)
**Meaning:** Control output proportional to rate of change of error (or measurement), providing damping.
**Usage:** "Derivative gain damps oscillations but amplifies sensor noise."
**Related:** PID, Rate, Damping, Noise
**Plain:** The part of a controller that reacts to how fast the error is changing, easing off when things approach quickly to calm swinging back and forth.
**Simple:** Catching a falling glass, your hand slows as it rushes closer so you don't knock it away.

### PID Tuning
**Meaning:** Selecting gains (Kp, Ki, Kd) for desired performance, e.g., Ziegler-Nichols or manual trial.
**Usage:** "PID tuning by relay auto-tuning found gains in two minutes."
**Related:** Gains, Ziegler-Nichols, Stability
**Plain:** Choosing how strongly each of the three PID parts reacts (the gains) so the system responds the way you want, using set recipes or trial and error.
**Simple:** You keep adjusting three volume sliders until the robot reaches its spot quickly without wobbling past it.

### Integral Windup
**Meaning:** Accumulation of integral error during actuator saturation, causing overshoot on recovery.
**Usage:** "Anti-windup clamping prevents integral buildup while saturated."
**Related:** Saturation, Anti-windup, Overshoot
**Plain:** While a motor is already at full power, the controller keeps piling up remembered error. Once it catches up, that stored push makes it shoot past the target.
**Simple:** A door is stuck, so you lean harder and harder. It suddenly gives way and you stumble far past it.

### Anti-Windup
**Meaning:** A technique limiting integral accumulation when the actuator saturates.
**Usage:** "Back-calculation anti-windup keeps the integrator bounded."
**Related:** Integral Windup, Saturation, Clamping
**Plain:** A technique that stops the controller's stored-up error from growing while the motor or other moving part is already at its limit, avoiding a big overshoot later.
**Simple:** Your cruise control has the pedal floored on a steep hill. It stops tallying the missing speed, so it won't surge past the target later.

### Derivative Kick
**Meaning:** A spike in derivative output when the setpoint changes abruptly.
**Usage:** "Derivative on measurement avoids setpoint kick."
**Related:** Derivative, Setpoint Change, Filtering
**Plain:** When the target suddenly jumps, the part of a controller that reacts to fast change sees a huge sudden change and sends a sharp spike of output.
**Simple:** You change the thermostat from 18 to 25 at once, and the heater blasts in a sudden jolt.

### Cascade Control
**Meaning:** Nested loops where an outer loop sets the setpoint of an inner faster loop.
**Usage:** "Cascade control runs position outer loop commanding velocity inner loop."
**Related:** Nested Loop, Inner Loop, Outer Loop
**Plain:** Two control loops stacked: an outer, slower loop decides a target and hands it to an inner, faster loop that chases it.
**Simple:** A coach shouts "run to the corner," and the runner's legs constantly adjust their pace to get there.

### Feedforward Control
**Meaning:** Using a model of expected load/disturbance to preemptively apply corrective input.
**Usage:** "Gravity feedforward cancels the arm's weight before feedback sees error."
**Related:** Model-based, Prediction, Disturbance
**Plain:** Applying a correction ahead of time, based on a prediction of a known load or push, instead of waiting for an error to appear.
**Simple:** Before lifting a heavy suitcase, you tense your arm so it doesn't drop when you pick it up.

## Advanced Control

### Model Predictive Control (MPC)
**Meaning:** Control optimizing future inputs over a horizon using a dynamics model and constraints.
**Usage:** "MPC for the quadcopter respects thrust limits while tracking aggressive trajectories."
**Related:** Optimization, Horizon, Constraints, NMP C
**Plain:** A controller that uses a model of how the system moves to plan the best inputs several steps ahead, within limits, then applies the first step and plans again.
**Simple:** A driver plans the next few turns ahead, stays under the speed limit, takes one turn, then replans.

### Nonlinear MPC (NMPC)
**Meaning:** MPC with nonlinear dynamics models solved via nonlinear optimization each step.
**Usage:** "NMPC handles the unicycle's nonholonomic constraints directly."
**Related:** MPC, Nonlinear, Optimization
**Plain:** Model predictive control that uses a curved, more realistic model of how the system moves, solving a harder optimization problem at every step.
**Simple:** A skater planning moves accounts for how spinning faster changes every next step, not just a straight-line guess.

### Linear Quadratic Regulator (LQR)
**Meaning:** An optimal state-feedback controller minimizing quadratic cost from the linearized model.
**Usage:** "LQR gains balance stability of the inverted pendulum."
**Related:** Optimal Control, State Feedback, Riccati
**Plain:** A controller that uses a simplified, straight-line model to find feedback gains that best balance staying close to target against using too much effort.
**Simple:** Balancing a broom on your palm, you choose moves that keep it upright without frantic, tiring hand jerks.

### Linear Quadratic Gaussian (LQG)
**Meaning:** LQR combined with Kalman filtering for systems with process and measurement noise.
**Usage:** "LQG separates estimation (Kalman) from control (LQR)."
**Related:** LQR, Kalman Filter, Separation Principle
**Plain:** Combines an LQR controller with a Kalman filter (a method for estimating true values from noisy sensors) so the system can be controlled when measurements and motion are noisy.
**Simple:** Driving in fog, you guess where the road really is from blurry glimpses, then steer smoothly toward that guess.

### State Feedback
**Meaning:** Control law u = -Kx using full (estimated) state vector.
**Usage:** "State feedback places closed-loop poles via the gain matrix K."
**Related:** LQR, Gain, Pole Placement
**Plain:** A control rule that sets the output from the system's full state (all its positions and speeds, measured or estimated), each scaled by a chosen strength.
**Simple:** A tightrope walker adjusts their arms using both how far they lean and how fast they're tipping.

### Pole Placement
**Meaning:** Choosing feedback gains to place closed-loop eigenvalues at desired locations.
**Usage:** "Pole placement at -5 ± 3i gives the desired damping and speed."
**Related:** State Feedback, Eigenvalues, Ackermann
**Plain:** Choosing feedback gains so the controlled system settles with the exact speed and wobble you pick in advance.
**Simple:** You adjust a door closer so the door shuts quickly and softly, without bouncing back open.

### Optimal Control
**Meaning:** Finding inputs minimizing a cost functional over time subject to dynamics and constraints.
**Usage:** "Optimal control via Pontryagin's principle yields bang-bang thrust profiles."
**Related:** MPC, LQR, Calculus of Variations
**Plain:** Finding the inputs over time that make a chosen cost as small as possible, such as fuel or time, while obeying how the system moves and its limits.
**Simple:** Planning a bike ride to arrive on time while pedaling as little as possible, including when to coast downhill.

### Robust Control
**Meaning:** Control guaranteeing performance despite model uncertainty and disturbances (H-infinity).
**Usage:** "Robust control certifies stability against 30 percent inertia variation."
**Related:** H-infinity, Uncertainty, Stability Margin
**Plain:** Control designed to keep working well even when the model is uncertain or outside pushes occur.
**Simple:** A shopping cart that still rolls straight whether it's empty or loaded with heavy bags.

### Adaptive Control
**Meaning:** Control adjusting its parameters online in response to changing plant dynamics.
**Usage:** "Adaptive control compensates for payload changes mid-operation."
**Related:** Parameter Estimation, MRAC, Self-tuning
**Plain:** A controller that changes its own settings while running when the system's behavior changes, such as after picking up extra weight.
**Simple:** A robot arm lifts a full water jug and quickly starts pushing harder to keep moving smoothly.

### Model Reference Adaptive Control (MRAC)
**Meaning:** Adaptive scheme forcing plant response to match a reference model.
**Usage:** "MRAC adapts the gain when the robot picks up a heavy tool."
**Related:** Adaptive Control, Reference Model
**Plain:** An adaptive controller that keeps adjusting itself so the real system responds the same way as an ideal reference model.
**Simple:** A student copies a teacher's dance moves, adjusting until their movements match the teacher's timing.

## Estimation and Filtering

### State Estimation
**Meaning:** Inferring unmeasured internal state (pose, velocity, biases) from sensor measurements.
**Usage:** "State estimation fuses IMU and encoders at 200 Hz."
**Related:** Kalman Filter, Observer, Fusion
**Plain:** Figuring out hidden values, like position, speed or sensor offsets, by combining the sensor measurements you do have.
**Simple:** A phone guesses where you are inside a tunnel from your last position and how fast you were walking.

### Observer
**Meaning:** An estimator reconstructing state from input/output measurements with guaranteed convergence.
**Usage:** "Luenberger observer estimates motor velocity from current and encoder data."
**Related:** State Estimation, Kalman, Luenberger
**Plain:** An estimator that rebuilds a system's internal state from its inputs and measured outputs, designed so its guess reliably closes in on the true state.
**Simple:** A bike has no speedometer, so you estimate your speed from how hard you pedal and how far you rolled.

### Low-Pass Filter
**Meaning:** A filter attenuating high-frequency components, passing slow signals.
**Usage:** "Low-pass filter at 10 Hz removes encoder quantization noise."
**Related:** Filtering, Cutoff Frequency, Smoothing
**Plain:** A filter that lets slow changes through and weakens fast, jittery changes, smoothing a signal.
**Simple:** A shaky video of a slow walk gets smoothed so tiny jitters vanish but the walk stays.

### High-Pass Filter
**Meaning:** A filter attenuating low-frequency components, passing fast signals.
**Usage:** "High-pass filter removes drift from double-integrated accelerometer data."
**Related:** Filtering, Drift, Cutoff
**Plain:** A filter that lets quick changes through and weakens slow ones, removing gradual drift.
**Simple:** A doorbell app ignores the slow brightening of morning sun but notices a sudden shadow at the door.

### Moving Average Filter
**Meaning:** A finite impulse response filter averaging the last N samples.
**Usage:** "Moving average of encoder counts smooths velocity estimates."
**Related:** FIR Filter, Smoothing, Window
**Plain:** A filter that replaces each reading with the average of the most recent several readings, smoothing out noise.
**Simple:** A game shows your average score from the last five rounds, so one bad round barely changes it.

## Stability and Performance

### Stability
**Meaning:** Whether errors decay (asymptotically) or grow (unstable) under feedback.
**Usage:** "Gain margin of 6 dB ensures stability despite modeling errors."
**Related:** BIBO, Lyapunov, Margins, Poles
**Plain:** Whether errors fade away over time under feedback, or keep growing until the system goes out of control.
**Simple:** A ball in a bowl rolls back to the bottom; a ball on top of a dome rolls away.

### BIBO Stability
**Meaning:** Bounded-input bounded-output stability: bounded inputs produce bounded outputs.
**Usage:** "The closed loop is BIBO stable if all poles lie in the left half-plane."
**Related:** Stability, Poles, Bounded
**Plain:** A system is BIBO stable when any input that stays within limits always produces an output that also stays within limits.
**Simple:** Speaking normally into a microphone never makes the speaker scream louder and louder forever.

### Lyapunov Stability
**Meaning:** Stability defined by existence of a Lyapunov function decreasing along trajectories.
**Usage:** "Lyapunov analysis proves the controller stabilizes the pendulum upright."
**Related:** Stability, Energy, Lyapunov Function
**Plain:** A way to prove stability by finding an energy-like score that keeps shrinking as the system moves, so it must settle.
**Simple:** A marble rolling in a bowl keeps losing height each lap until it rests at the bottom.

### Steady-State Error
**Meaning:** Residual error remaining after transients settle under constant setpoint/disturbance.
**Usage:** "Integral action eliminates steady-state error to constant torque loads."
**Related:** Offset, Integral, Type
**Plain:** The leftover gap between target and actual value that remains after everything has stopped changing.
**Simple:** The cruise control is set to 100, but on a long hill the car settles at 97 and stays there.

### Overshoot
**Meaning:** The amount by which the response exceeds the setpoint on first approach.
**Usage:** "Overshoot of 15 percent was reduced by increasing derivative gain."
**Related:** Transient, Damping, Settling
**Plain:** How far the response goes past the target the first time it reaches it.
**Simple:** You slide your phone across the table to a friend and it glides a bit past their hand.

### Settling Time
**Meaning:** Time for the response to stay within a tolerance band around the setpoint.
**Usage:** "Settling time spec is under two seconds within two percent."
**Related:** Transient, Tolerance Band, Response
**Plain:** How long it takes for the response to get close to the target and stay within a small range around it.
**Simple:** A swinging sign after a gust: the time until it stops swaying and stays nearly still.

### Rise Time
**Meaning:** Time to go from 10 percent to 90 percent of setpoint.
**Usage:** "Rise time of 0.3 seconds indicates a fast servo loop."
**Related:** Transient, Bandwidth, Speed
**Plain:** How quickly the response climbs from a small fraction to most of the way to the target, commonly from 10 percent to 90 percent.
**Simple:** Turning on a kettle, how long the water takes to go from barely warm to almost hot.

### Bandwidth
**Meaning:** The frequency range over which the closed loop tracks commands with acceptable error.
**Usage:** "Control bandwidth of 20 Hz limits disturbance rejection above that frequency."
**Related:** Frequency Response, Cutoff, Tracking
**Plain:** The range of how fast commands can change while the controlled system still follows them closely enough.
**Simple:** You wave a cat toy slowly and the cat follows; wave it too fast and the cat can't keep up.

### Phase Margin
**Meaning:** The phase lag remaining before instability at gain crossover frequency.
**Usage:** "Phase margin above 45 degrees gives well-damped response."
**Related:** Gain Margin, Stability, Bode
**Plain:** A safety cushion measuring how much extra delay a feedback loop could take before it starts swinging out of control.
**Simple:** Pushing a child on a swing, you can be a little late; much later, your pushes fight the swing.

### Gain Margin
**Meaning:** How much gain can increase before the loop goes unstable.
**Usage:** "Gain margin of 8 dB tolerates actuator gain variation."
**Related:** Phase Margin, Stability, Robustness
**Plain:** How much more strongly the controller could react before the feedback loop becomes unstable.
**Simple:** Turning a microphone's volume up a bit is fine; turn it up too far and it starts shrieking.

### Damping Ratio
**Meaning:** ζ parameter governing oscillatory decay of second-order response.
**Usage:** "Damping ratio 0.7 balances overshoot and settling time."
**Related:** Overshoot, Second Order, ζ
**Plain:** A number describing how quickly a system's back-and-forth swinging dies out after a change: low means lots of bouncing, high means slow, smooth settling.
**Simple:** A car with worn shocks bounces several times after a bump; good shocks settle it after one gentle dip.

### Natural Frequency
**Meaning:** The undamped oscillation frequency ωn of a second-order system.
**Usage:** "Natural frequency sets the corner to place closed-loop bandwidth above."
**Related:** ωn, Resonance, Second Order
**Plain:** The rate at which a system would swing back and forth on its own if nothing slowed it down.
**Simple:** Pluck a ruler hanging off a desk edge and it twangs at its own steady speed.

## Frequency Domain

### Transfer Function
**Meaning:** The Laplace-domain ratio of output to input for a linear system.
**Usage:** "Plant transfer function 1/(s²+2s+1) identifies a double pole."
**Related:** Laplace, Pole, Zero, System
**Plain:** A math formula describing how a linear system turns an input into an output, written in a special frequency-based form.
**Simple:** A recipe card that tells you exactly what cake comes out for any amount of flour you put in.

### Pole
**Meaning:** A root of the characteristic polynomial; poles in the RHP imply instability.
**Usage:** "A pole at +2 in the right half-plane makes the plant unstable."
**Related:** Eigenvalue, Stability, Transfer Function
**Plain:** A special value from a system's formula that shapes how its response grows or fades; a pole in the unstable region means the response grows without limit.
**Simple:** A sound system where one setting makes any tiny noise grow into a howl that keeps getting louder.

### Zero
**Meaning:** A root of the numerator; zeros affect transient shape but not stability (except RHP zeros).
**Usage:** "Right-half-plane zero causes inverse response (non-minimum phase)."
**Related:** Transfer Function, Non-minimum Phase
**Plain:** A value where the top part of a system's formula becomes zero; it shapes how the response looks but usually doesn't decide stability.
**Simple:** Steering a long boat: its back first swings the wrong way before the boat turns where you wanted.

### Bode Plot
**Meaning:** Frequency response plots (magnitude and phase vs frequency) for stability analysis.
**Usage:** "Bode plot crossover at 5 Hz with 50 degree phase margin looks good."
**Related:** Gain Margin, Phase Margin, Frequency Response
**Plain:** A pair of graphs showing how much a system boosts or shrinks a signal, and how much it delays it, at each input speed, used to check stability.
**Simple:** A music equalizer screen showing which pitches come out louder or quieter, and which come out late.

### Nyquist Plot
**Meaning:** A polar plot of frequency response used to assess closed-loop stability via encirclements.
**Usage:** "Nyquist criterion confirms stability without computing poles."
**Related:** Stability, Encirclement, Frequency Response
**Plain:** A single curved graph of how a system responds at every input speed, used to judge stability by counting how many times it loops around a key point.
**Simple:** Tracing a looping path on a map and checking whether it circles a marked tree.

### Frequency Response
**Meaning:** System output as a function of sinusoidal input frequency.
**Usage:** "Frequency response testing sweeps chirp signals across the bandwidth."
**Related:** Bode, Nyquist, Sinusoid
**Plain:** How a system's output changes in size and timing when you feed it steady back-and-forth inputs at different speeds.
**Simple:** Shaking a tree branch slowly it follows your hand; shake it fast and it barely moves.

### Lead Compensator
**Meaning:** A compensator adding phase lead to increase stability margin and bandwidth.
**Usage:** "Lead network adds 40 degrees phase at crossover."
**Related:** Compensation, Phase Lead, Lag
**Plain:** An add-on to a controller that makes it react earlier, increasing the safety cushion against instability and letting it respond faster.
**Simple:** A goalkeeper starts moving as soon as the kicker swings, not when the ball arrives.

### Lag Compensator
**Meaning:** A compensator adding gain at low frequencies to reduce steady-state error.
**Usage:** "Lag compensation improves steady-state accuracy with minimal phase loss at crossover."
**Related:** Compensation, Phase Lag, Steady-state
**Plain:** An add-on to a controller that strengthens its response to slow, lasting errors, reducing the leftover gap at rest.
**Simple:** A thermostat that keeps gently nudging heat until the room hits exactly the set temperature, not almost.

## Multivariable and Coordination

### MIMO Control
**Meaning:** Multi-input multi-output control coordinating coupled actuators (e.g., quadrotor).
**Usage:** "MIMO controller decouples roll/pitch/yaw for the drone."
**Related:** SISO, Decoupling, Multivariable
**Plain:** Control of a system with several inputs and several outputs that affect each other, coordinating them together, like the motors of a quadcopter.
**Simple:** A drone's four propellers change speed together so it can tilt, turn and climb at once.

### SISO Control
**Meaning:** Single-input single-output control of one actuator/output pair.
**Usage:** "Each wheel uses independent SISO speed loops."
**Related:** MIMO, Decoupled, Single Loop
**Plain:** Control of a single input driving a single output, such as one motor controlling one speed.
**Simple:** A ceiling fan's dial sets one thing only: how fast that fan spins.

### Decoupling
**Meaning:** Designing controllers so one input affects only its assigned output.
**Usage:** "Feedforward decoupling cancels cross-coupling between joints."
**Related:** MIMO, Interaction, Feedforward
**Plain:** Designing control so each input changes only the output it's meant to, cancelling the side effects on others.
**Simple:** A mixer tap where the hot knob changes only temperature and the other only flow, not both.

### Coordinated Control
**Meaning:** Synchronizing multiple actuators to follow a coupled trajectory (e.g., dual-arm).
**Usage:** "Coordinated control maintains grasp pose while carrying a tray with two arms."
**Related:** Multi-arm, Synchronization, Formation
**Plain:** Keeping several motors or arms moving in sync so together they follow a shared path.
**Simple:** Two people carrying a full tray step together so nothing spills.

## Implementation

### Control Frequency
**Meaning:** The rate at which the controller samples sensors and updates actuators (Hz).
**Usage:** "Moving arm control from 50 Hz to 200 Hz halved tracking lag."
**Related:** Loop Rate, Sample Rate, Delay
**Plain:** How many times per second a controller reads its sensors and updates its motors.
**Simple:** A game that checks your controller sixty times a second feels smoother than one checking ten times.

### Sample Time
**Meaning:** The period between successive control computations.
**Usage:** "Sample time of 5 ms sets the discrete-time stability limits."
**Related:** Control Frequency, Discrete, Period
**Plain:** The amount of time between one control calculation and the next.
**Simple:** A lifeguard glancing at the pool every few seconds: the pause between glances.

### Discretization
**Meaning:** Converting a continuous-time controller to discrete-time (e.g., Tustin, zero-order hold).
**Usage:** "Tustin discretization preserves frequency response better than Euler."
**Related:** Discrete, ZOH, Bilinear Transform
**Plain:** Turning a controller designed for smooth, continuous time into one that runs in separate steps on a computer, using a chosen conversion method.
**Simple:** A smooth hand-drawn curve turned into a flipbook of separate pages that still shows the same motion.

### Computational Delay
**Meaning:** Latency introduced by sensor reading, computation, and communication in the loop.
**Usage:** "Computational delay of 8 ms adds phase lag eroding phase margin."
**Related:** Latency, Phase Margin, Loop Delay
**Plain:** The time lost reading sensors, calculating and sending commands, so the controller always acts on slightly old information.
**Simple:** Video calls with lag: you nod at something your friend said a moment ago.

### Actuator Saturation
**Meaning:** Actuator hitting its physical limit (max torque, voltage, force).
**Usage:** "Actuator saturation during aggressive moves causes integral windup."
**Related:** Limit, Windup, Anti-windup
**Plain:** When a motor or other moving part hits its physical limit, such as maximum force or voltage, and can't push any harder.
**Simple:** Pressing the gas pedal to the floor going uphill: the car can't speed up any more.

### Rate Limit
**Meaning:** A bound on how fast an actuator command can change per second.
**Usage:** "Slew rate limit of 30 degrees per second protects the gearbox."
**Related:** Slew Rate, Actuator Limit, Smoothness
**Plain:** A cap on how fast a command to a motor is allowed to change each second.
**Simple:** A volume knob that only turns up gradually, so music can't suddenly jump to full blast.

### Deadband
**Meaning:** A small error region where no control action is applied to avoid chatter.
**Usage:** "Deadband of 0.5 mm prevents motor hunting at rest."
**Related:** Chatter, Hysteresis, Threshold
**Plain:** A small zone around the target where tiny errors are ignored, so the motor doesn't keep twitching back and forth.
**Simple:** A thermostat that doesn't switch on until the room is a degree too cold, avoiding constant clicking.

### Quantization
**Meaning:** Discretization of continuous values by finite sensor/actuator resolution.
**Usage:** "Encoder quantization introduces limit-cycle oscillation in velocity control."
**Related:** Resolution, Encoder, Limit Cycle
**Plain:** Smooth real values get rounded to the nearest step a sensor or motor can actually represent, losing tiny differences.
**Simple:** A step counter only counts whole steps, so half a step is never recorded.

### Limit Cycle
**Meaning:** Sustained oscillation caused by nonlinearities (deadband, quantization, saturation).
**Usage:** "Quantization limit cycle makes the servo buzz at standstill."
**Related:** Oscillation, Nonlinear, Quantization
**Plain:** A steady, never-ending wobble caused by uneven behavior like rounding, ignored zones or hitting limits.
**Simple:** A toy robot keeps rocking back and forth around its spot, never quite settling still.

## Safety in Control

### Failsafe Mode
**Meaning:** A degraded safe behavior entered on fault detection (hold, brake, return).
**Usage:** "Communication loss triggers failsafe hover, then landing."
**Related:** Safety, Fault, Degradation
**Plain:** A safer, limited behavior a machine switches to when it detects a fault, such as holding still, braking or returning home.
**Simple:** A toy drone loses its remote signal, so it stops, hovers, then lands gently.

### Watchdog Timer
**Meaning:** A hardware timer resetting the controller if software fails to service it.
**Usage:** "Watchdog resets the motor controller if the main loop hangs."
**Related:** Safety, Timeout, Reset
**Plain:** A hardware timer that restarts the controller if the software stops checking in on time, such as when it freezes.
**Simple:** A guard expects a wave every minute; when none comes, they restart the frozen machine.

### Torque Limit
**Meaning:** Maximum allowable joint/motor torque enforced by the drive.
**Usage:** "Torque limit of 40 Nm protects the wrist gearbox."
**Related:** Actuator Limit, Safety, Saturation
**Plain:** The maximum twisting force a motor or joint is allowed to apply, enforced by its motor driver.
**Simple:** A power drill clutch that slips instead of twisting harder once the screw is tight.

### Velocity Limit
**Meaning:** Maximum allowed joint or Cartesian speed.
**Usage:** "Velocity limit ensures the arm cannot exceed safe collaborative speed."
**Related:** Speed Limit, Safety, ISO 15066
**Plain:** The fastest a joint or the robot's tool is allowed to move.
**Simple:** A robot arm working near people is capped so it never swings faster than a slow walk.

### Gain Scheduling
**Meaning:** Switching controller gains based on operating point (speed, payload, configuration).
**Usage:** "Gain scheduling raises gains at high speed for tighter tracking."
**Related:** Adaptive, Operating Point, Scheduling
**Plain:** Switching a controller's settings depending on the current situation, such as speed, load or position.
**Simple:** A bike rider steers gently at high speed but makes bigger turns of the handlebars when going slowly.

## Identification and Tuning

### System Identification
**Meaning:** Estimating a mathematical model from input/output data.
**Usage:** "System identification fits ARX model from chirp excitation tests."
**Related:** Modeling, ARX, Experiment
**Plain:** Building a math model of how a system behaves from recorded inputs and the outputs that followed.
**Simple:** You test a new oven by setting different temperatures and noting how fast it heats, learning its habits.

### Step Response
**Meaning:** Output response to a sudden step input, revealing speed, overshoot, steady-state.
**Usage:** "Step response shows 20 percent overshoot and 1 s settling."
**Related:** Transient, Characterization
**Plain:** How a system's output behaves after its input suddenly jumps to a new value, showing its speed, overshoot and where it settles.
**Simple:** Flip a lamp's dimmer straight to full and watch how it brightens and settles.

### Impulse Response
**Meaning:** Output response to an impulsive input; its integral gives step response.
**Usage:** "Impulse response decay time indicates the dominant pole."
**Related:** Convolution, Green's Function
**Plain:** How a system's output behaves after a single sharp, brief kick to its input; adding it up over time gives the step response.
**Simple:** Strike a bell once and listen to how the ring fades away.

### Chirp Signal
**Meaning:** A swept-frequency sinusoid used to measure frequency response.
**Usage:** "Chirp from 0.1 to 50 Hz excited the servo for Bode identification."
**Related:** Frequency Sweep, Excitation, Bode
**Plain:** A back-and-forth test signal whose speed steadily sweeps from slow to fast, used to see how a system responds at each speed.
**Simple:** A siren sweeping from a low hum to a high whistle while you watch a speaker cone shake.

### Ziegler-Nichols Method
**Meaning:** Heuristic PID tuning rules from open-loop step or closed-loop ultimate gain experiments.
**Usage:** "Ziegler-Nichols gave initial gains, hand-tuned thereafter."
**Related:** PID Tuning, Ultimate Gain, Heuristic
**Plain:** A set of rules of thumb for choosing starting PID gains from simple tests of how the system responds.
**Simple:** A recipe guide gives starting oven settings from a quick test bake; you fine-tune afterward.

### Relay Auto-Tuning
**Meaning:** Auto-tuning inducing controlled oscillations to find ultimate gain and period.
**Usage:** "Relay auto-tuning sets PID gains without manual iteration."
**Related:** Auto-tuning, Ultimate Gain, Oscillation
**Plain:** An automatic tuning method that switches the output on and off to make the system wobble steadily, then uses that wobble to choose controller gains.
**Simple:** Tapping a swing on and off until it rocks evenly, then using its rhythm to set your pushes.

### impedance control
**Meaning:** A control strategy that regulates the dynamic relationship between a robot's motion and contact force, making it behave like a programmable mass-spring-damper. It allows safe, compliant interaction with people and the environment.
**Usage:** "Use impedance control for the insertion so the arm gives a little instead of jamming the peg."
**Related:** force control, admittance control, compliance, joint torque
**Plain:** A way of controlling a robot so it pushes back gently, like a spring, when it touches something, instead of forcing its way.
**Simple:** Like a hand that yields softly when someone bumps it, instead of a stiff, locked arm.

### position / velocity / torque control (control modes)
**Meaning:** The command interfaces a joint or motor controller accepts: a target position, a target velocity, or a target torque (effort). Higher-level controllers choose the mode; torque control enables compliant and force-based behaviors.
**Usage:** "Switch the joints to torque control; position mode fights the contact too hard."
**Related:** PID Controller, Joint Torque, impedance control, ros2_control
**Plain:** The different kinds of orders a robot's motor can take: go to this angle, move at this speed, or push with this strength.
**Simple:** Telling a driver "park at that spot", "drive at 50", or "press the pedal halfway".

### state-space model (state-space representation)
**Meaning:** A model of a dynamic system as first-order differential equations in a state vector, in linear form ẋ = Ax + Bu and y = Cx + Du relating state, inputs and outputs. It is the basis for modern control and estimation such as LQR and Kalman filters.
**Usage:** "Linearize the arm around hover and write it as a state-space model before designing the LQR."
**Related:** State Feedback, Kalman filter, LQR, State Estimation
**Plain:** A math description of a system using a short list of numbers that capture its current condition and rules for how they change.
**Simple:** A car described by its position and speed, plus how pressing pedals changes them.

### trajectory tracking control
**Meaning:** Control that makes a robot follow a time-parameterized reference trajectory, correcting position and velocity errors along the way, typically with feedforward from the reference plus feedback such as PID or MPC.
**Usage:** "Tracking error spikes in the corners, so add velocity feedforward to the trajectory tracking control."
**Related:** Trajectory, Feedforward Control, Model Predictive Control (MPC), PID Controller
**Plain:** Steering a robot so it stays on a planned path at the planned times, constantly fixing small errors.
**Simple:** Like a runner pacing alongside a moving pace car, speeding up or slowing down to stay level with it.

### admittance control
**Meaning:** An interaction control method that measures external force, usually with a force-torque sensor, and converts it into a motion command through a virtual mass-spring-damper model. Suited to stiff, position-controlled industrial arms.
**Usage:** "Use admittance control for hand guiding; the arm moves in the direction you push it."
**Related:** impedance control, Force-Torque Sensor, compliant control (compliance control), hand guiding
**Plain:** A way of controlling a robot so it moves smoothly in response to how hard it is pushed, based on a force measurement.
**Simple:** Like a shopping trolley that glides further the harder you push it.

### attitude control
**Meaning:** Controlling a vehicle's orientation, its roll, pitch and yaw, using feedback from sensors such as IMUs, typically as the fast inner loop in drones, aircraft and spacecraft that higher-level position control depends on.
**Usage:** "The drone wobbles because the attitude controller's D gain is too low."
**Related:** AHRS (Attitude and Heading Reference System), Quaternion, PID controller, IMU (inertial measurement unit)
**Plain:** Keeping a flying or floating vehicle tilted and pointed the right way, by constantly measuring its angle and correcting it.
**Simple:** Like keeping a tray level while walking, making tiny wrist adjustments all the time.

### compliant control (compliance control)
**Meaning:** Control strategies that let a robot yield in a controlled way to external forces instead of rigidly holding position, through active methods such as impedance or admittance control or passive elastic elements, for safe contact and assembly.
**Usage:** "Peg-in-hole needs compliant control, or tiny misalignments jam the part."
**Related:** impedance control, admittance control, series elastic actuator, force control
**Plain:** Making a robot give way gently when something pushes on it, instead of resisting stiffly, so it can touch things and people safely.
**Simple:** Like a handshake that adjusts to the other person's grip instead of crushing it.

### computed torque control (CTC, feedback linearization for manipulators)
**Meaning:** A model-based control method that uses the robot's dynamic model to compute the joint torques that cancel gravity, inertia and Coriolis effects, leaving simple linear error dynamics that a PD loop tracks precisely.
**Usage:** "Computed torque control only works if the inertia parameters are right; identify the payload first."
**Related:** Inverse Dynamics, feedback linearization, PID controller, Joint Torque
**Plain:** A robot control method that uses a precise physics model of the arm to work out exactly how much force each joint needs, so motions follow the plan closely.
**Simple:** Like an experienced weightlifter who knows exactly how hard to push for each weight before lifting.

### controllability and observability
**Meaning:** Two properties of a state-space system: controllable means the inputs can steer the state to any value in finite time, observable means the full state can be reconstructed from the measured outputs over time.
**Usage:** "The tilt angle isn't observable from the wheel encoders alone, so we added an IMU."
**Related:** State Feedback, Observer, state-space model (state-space representation), Pole Placement
**Plain:** Controllable means you can push the system into any state you want. Observable means you can work out its full condition just from what the sensors show.
**Simple:** A car with a steering wheel is controllable; a car with only a speedometer can't tell you which way it faces, so heading isn't observable.

### flight controller (autopilot, PX4, ArduPilot)
**Meaning:** The onboard computer and firmware that stabilizes a drone or aircraft by reading IMU, barometer and GNSS data and running attitude, rate and position control loops, plus flight modes and failsafes. PX4 and ArduPilot are the main open-source autopilot stacks.
**Usage:** "Run the mission in PX4 SITL first, then flash the same build to the flight controller."
**Related:** drone, MAVLink, IMU (Inertial Measurement Unit), Failsafe
**Plain:** The small computer on a drone that keeps it level and flying where it should, reading its motion sensors hundreds of times a second and adjusting the motors.
**Simple:** Like an invisible pilot constantly nudging the controls so the drone hovers still even when the wind gusts.

### force control (hybrid force/position control)
**Meaning:** Control that regulates the contact force a robot applies rather than only its position. Hybrid force/position control splits task-space axes, controlling force along constrained directions and position along free ones, for tasks like polishing or insertion.
**Usage:** "Use hybrid control: hold 10 newtons along Z and track the path in X and Y."
**Related:** impedance control, Force-Torque Sensor, Task Space, wrench (force-torque vector)
**Plain:** Instead of only moving to exact positions, the robot controls how hard it presses on something, while still following a path sideways.
**Simple:** Wiping a table: you press down with steady pressure while your hand moves across the surface.

### gravity compensation
**Meaning:** Adding the joint torques needed to cancel the weight of a robot's links and payload, computed from its dynamic model, so the controller only handles the remaining motion. It also lets an arm float freely for hand guiding.
**Usage:** "With gravity compensation on, the arm just floats and you can push it around by hand."
**Related:** Gravity Vector, Inverse Dynamics, Feedforward Control, Hand Guiding
**Plain:** The robot's motors push up just enough to cancel out the weight of its own arm, so it neither sags nor needs constant correction.
**Simple:** Like a desk lamp with springs that stays wherever you leave it instead of flopping down.

### linearization (Jacobian linearization)
**Meaning:** Approximating nonlinear system dynamics by a linear model around an operating point, using the Jacobians of the dynamics with respect to state and input. It enables linear tools like LQR, EKF and stability analysis near that point.
**Usage:** "We linearize the pendulum around upright and design the LQR gains from that model."
**Related:** Linear Quadratic Regulator (LQR), Extended Kalman Filter (EKF), Jacobian, state-space model (state-space representation)
**Plain:** Replacing a complicated curved behavior with a straight-line approximation that is accurate as long as you stay close to one chosen situation.
**Simple:** The Earth looks flat when you only walk around your street, so a flat map works fine locally.

### PD controller (proportional-derivative control)
**Meaning:** A feedback controller that outputs a weighted sum of the error and its rate of change, omitting the integral term. It is common for joint position control and spring-damper behavior, often paired with gravity compensation to remove steady-state error.
**Usage:** "Joint-level PD with gravity compensation is enough here; we don't need an integral term."
**Related:** PID Controller, Proportional Term (P), Derivative Term (D), gravity compensation
**Plain:** A controller that reacts to how far off the target you are and how fast that gap is changing, to move quickly without overshooting.
**Simple:** Parking a car: you steer harder the farther off you are, and ease off as you approach quickly.

### H-infinity control (H∞ control)
**Meaning:** A robust control design method that chooses a controller minimizing the worst-case gain from disturbances to errors across all frequencies, guaranteeing performance despite bounded model uncertainty.
**Usage:** "The H-infinity design keeps the arm stable even with a 30 percent payload mismatch."
**Related:** Robust Control, Transfer Function, Frequency Response, Linear Quadratic Gaussian (LQG)
**Plain:** A way of designing a controller that plans for the worst case, so the system still behaves well even when the model or conditions are wrong.
**Simple:** Building a bridge for the heaviest possible truck and strongest wind, not just an average day.

### Luenberger observer
**Meaning:** A linear state observer that runs a copy of the system model and corrects it with a gain times the difference between measured and predicted outputs. The gain is chosen, for example by pole placement, so the estimation error converges quickly.
**Usage:** "Velocity isn't measured, so a Luenberger observer estimates it from the encoder position."
**Related:** Observer, Kalman Filter, Pole Placement, controllability and observability
**Plain:** A software estimate of the hidden parts of a system, kept on track by constantly comparing its predictions with what the sensors actually read.
**Simple:** Guessing a runner's speed from their lap times, adjusting your guess each time they pass the finish line.

### whole-body control (operational space control)
**Meaning:** Control that computes joint torques for all joints of a redundant or floating-base robot to achieve several task-space goals at once, such as hand pose, balance and posture, usually by prioritized or weighted optimization subject to contact constraints.
**Usage:** "Whole-body control keeps the humanoid balanced while the arm reaches for the shelf."
**Related:** Task Space, Null Space, floating base, humanoid robot
**Plain:** A way of controlling every joint of a complex robot together so it can do several things at once, like reaching while staying balanced.
**Simple:** Like a person leaning back with their hips while stretching to grab something from a high shelf.

### sliding mode control
**Meaning:** A robust nonlinear control method that drives the system state onto a chosen surface and keeps it there with switching control, making it insensitive to matched disturbances and model errors. Its high-frequency switching can cause chattering.
**Usage:** "Sliding mode control rejects the friction well, but we need a boundary layer to stop the chattering."
**Related:** Robust Control, Lyapunov Stability, Bang-Bang Control, Disturbance
**Plain:** A tough controller that forces the system onto a target path and pushes hard back whenever it strays, ignoring many errors in the model.
**Simple:** Like a ball rolling in a V-shaped gutter: whenever it drifts up one side, it is pushed straight back to the middle.

### visual servoing (vision-based control)
**Meaning:** Closing a robot's control loop directly on camera measurements, moving to drive image features (image-based) or an estimated pose (position-based) toward their desired values, so it tolerates calibration and model errors.
**Usage:** "With visual servoing the gripper keeps lining up on the marker even if the part shifts."
**Related:** Camera Calibration, Hand-Eye Calibration, Jacobian, Feature
**Plain:** The robot steers its movements by watching a camera image continuously and correcting until things look right, instead of trusting precomputed positions.
**Simple:** Threading a needle by watching the thread and nudging your hand until it lines up with the hole.

### zero moment point (ZMP)
**Meaning:** The point on the ground where the net moment from gravity and inertial forces has no horizontal component. A legged robot is dynamically balanced when its ZMP stays inside the support polygon of its feet, a classic criterion for walking control.
**Usage:** "The planner keeps the ZMP inside the support polygon so the humanoid doesn't tip over mid-step."
**Related:** center of mass (CoM), humanoid robot, gait (locomotion gait), legged robot
**Plain:** A point under a walking robot used to check balance: as long as that point stays under its feet, the robot won't tip over.
**Simple:** Like carrying a full tray while walking: you stay steady as long as the weight stays over your feet.

### control barrier function (CBF)
**Meaning:** A mathematical condition that keeps a system inside a safe set, usually enforced by minimally adjusting the desired command at every step. It can sit as a filter behind any controller, but its guarantee relies on the model being right.
**Usage:** "Put a control barrier function behind the learned policy so it can't hit the table."
**Related:** Lyapunov Stability, Model Predictive Control, Safe State, Constraint
**Plain:** A safety filter that changes a robot's command just enough to keep it out of danger.
**Simple:** The bumpers in a bowling lane: you throw as you like, but the ball can't reach the gutter.

### disturbance observer (DOB)
**Meaning:** An estimator that compares the expected with the measured response of a system and treats the difference as a disturbance to cancel. It improves rejection of friction or load changes, though too high a bandwidth amplifies noise.
**Usage:** "The disturbance observer picks up the extra payload and compensates for it."
**Related:** Observer, Feedforward Control, Disturbance, Friction
**Plain:** It notices when something is pushing against the machine and adds just enough counterforce.
**Simple:** Leaning into a crosswind on your bike without thinking about it.

### iterative learning control (ILC)
**Meaning:** A method that improves a repeated motion by using the error of the last run to correct the next one. It works very well for identical cycles, but does not carry over to new trajectories.
**Usage:** "After ten cycles with ILC the corner overshoot is gone."
**Related:** Feedforward Control, trajectory tracking control, cycle time, Overshoot
**Plain:** A machine repeating the same movement gets better each time by learning from its last attempt.
**Simple:** A bowler who shifts their aim a little after every throw.

### bumpless transfer
**Meaning:** Switching between controllers, gains or manual and automatic mode without a jump in the output, usually by initializing the new controller's internal state to the current output. Without it the machine jerks at the switch.
**Usage:** "It kicks when you leave manual mode, preload the integrator for a bumpless transfer."
**Related:** Integral Windup, Mode Switching, Gain Scheduling, PID Controller
**Plain:** Changing from one way of controlling to another without a sudden jerk.
**Simple:** A relay runner already at full speed when the baton changes hands.

### stiction (static friction, Stribeck effect)
**Meaning:** The extra force needed to start a joint moving compared with keeping it moving. Combined with integral action it causes stick-slip: the joint waits, breaks loose, overshoots and sticks again.
**Usage:** "At low speed the joint moves in tiny jumps, that's stiction."
**Related:** Coulomb Friction, Limit Cycle, Integral Term, Backlash
**Plain:** Things need a stronger push to start moving than to keep moving. In machines this causes small jerks.
**Simple:** A stuck drawer that won't budge, then suddenly flies open.

### inverted pendulum (cart-pole, self-balancing robot)
**Meaning:** A pole balanced above its pivot, the classic unstable system for teaching and testing controllers. Self-balancing scooters and walking robots are often modeled as one, because they fall without constant correction.
**Usage:** "Treat the balancing robot as an inverted pendulum and start with LQR."
**Related:** Linear Quadratic Regulator, zero moment point, Stability, State Feedback
**Plain:** Something that stands upright only because it is constantly corrected.
**Simple:** Balancing a broomstick on your palm.

### control loop
**Meaning:** The cycle a robot controller repeats at a fixed rate: read the sensors, compare with the target, compute a correction and command the actuators. Late or irregular cycles degrade the motion and can make it unstable.
**Usage:** "The control loop runs at 1 kHz, so no file logging inside it."
**Related:** Closed Loop, Control Frequency, Setpoint, Error Signal
**Plain:** The robot keeps checking where it is, comparing that with where it should be and adjusting, many times each second.
**Simple:** Filling a glass, you watch the level and ease off as it nears the top.

### gain (controller gain)
**Meaning:** A number that sets how strongly a controller reacts to an error or a signal, such as the proportional gain of a joint position loop. Higher gains give a stiffer, faster response but amplify noise and can cause oscillation.
**Usage:** "The wrist buzzes, drop the position gain on joint six a bit."
**Related:** PID Tuning, Gain Scheduling, Gain Margin, oscillation
**Plain:** A setting for how hard the robot pushes back when it is off target. Too low is sluggish, too high makes it jittery.
**Simple:** A shower mixer that reacts strongly to a tiny twist makes it easy to swing between freezing and scalding.

### tuning (controller tuning)
**Meaning:** Adjusting controller gains and filters until the robot follows commands quickly without overshooting, vibrating or saturating the motors. It is done step by step on the real machine or a good model, and repeated when payload or mechanics change.
**Usage:** "New gripper is twice as heavy, plan an afternoon for tuning the shoulder again."
**Related:** PID Tuning, autotune (servo autotuning), Step Response, Overshoot
**Plain:** Fiddling with the settings until the robot moves briskly but smoothly.
**Simple:** Adjusting a new office chair: height, then backrest tension, trying it after each change until it feels right.

### oscillation
**Meaning:** A joint or whole robot swinging back and forth around its target instead of settling, often from too much gain, delay in the loop or a flexible structure. Growing oscillation means the system is unstable and should be stopped.
**Usage:** "The heading oscillation started after we added the filter, probably the extra delay."
**Related:** damping, Overshoot, Stability, gain (controller gain)
**Plain:** The robot keeps overshooting one way, correcting, and overshooting the other way.
**Simple:** A child pushed on a swing goes past the middle again and again. Push in rhythm and the swings grow.

### hunting
**Meaning:** A small, slow, never-ending movement of a drive around its setpoint, often because friction or backlash holds it until the integral term builds up enough to jump past the target. A deadband or friction compensation can reduce it.
**Usage:** "The pan axis is hunting by a few encoder counts when it should sit still."
**Related:** stiction (static friction, Stribeck effect), Backlash, Deadband, Limit Cycle
**Plain:** A motor that never quite rests: it keeps creeping back and forth around the spot it should hold.
**Simple:** Pushing a sticky drawer to an exact mark, it jumps too far, you pull back, and it jumps too far again.

### chattering
**Meaning:** Very fast back-and-forth switching of a control output, typical when sliding mode or on-off logic sits right at its switching point. It heats motors and wears gears. A boundary layer, hysteresis or smoother switching function reduces it.
**Usage:** "You can hear the chattering, widen the boundary layer on the sliding mode controller."
**Related:** sliding mode control, hysteresis, Deadband, Actuator Saturation
**Plain:** The controller flips its command rapidly to and fro, which makes noise and wears out parts.
**Simple:** Flicking a light switch on and off many times a second because you can't decide if it is dark enough.

### damping
**Meaning:** Anything that removes energy from motion so that swinging dies out, whether friction in the joints or a velocity term added by the controller. Too little lets the arm ring after a stop, too much makes it slow to respond.
**Usage:** "Add some damping in the impedance controller, the end effector bounces on contact."
**Related:** Damping Ratio, Derivative Term (D), oscillation, impedance control
**Plain:** Resistance against motion that helps a wobbling robot come to rest.
**Simple:** A door closer slows the door so it shuts quietly instead of banging and bouncing.

### resonance
**Meaning:** A frequency at which the arm, gearbox or frame vibrates strongly in response to small inputs. If the controller excites it, motion gets noisy or unstable, which limits how high gains and bandwidth can go.
**Usage:** "There's a resonance in the long link, as soon as we raise the gain it starts to howl."
**Related:** Natural Frequency, notch filter, Bandwidth, setpoint filter (input shaping)
**Plain:** Every structure has a rhythm it likes to shake at. Pushing it in that rhythm makes the shaking large.
**Simple:** Carrying a full bowl of soup, one walking pace makes it slosh wildly while others leave it calm.

### notch filter
**Meaning:** A filter that strongly weakens a narrow band of frequencies and passes the rest, placed in a motor command or feedback path so the controller stops exciting a known mechanical resonance. If the resonance shifts with payload or pose, the notch can miss it.
**Usage:** "Put a notch filter at the measured peak and then you can raise the velocity gain."
**Related:** resonance, Low-Pass Filter, Bode Plot, setpoint filter (input shaping)
**Plain:** A filter that removes just one particular vibration from the signal driving a motor.
**Simple:** Earplugs made to mute one annoying whistle while you still hear people talking.

### noise (sensor noise)
**Meaning:** Random variation in readings from encoders, IMUs or force sensors that does not reflect real motion. The controller must filter or tolerate it, because differentiating noisy signals or using high gains turns it into motor jitter.
**Usage:** "The D term is amplifying sensor noise, you can hear it in the motors."
**Related:** IMU Noise Density, derivative filter, Low-Pass Filter, Kalman Filter
**Plain:** Small random errors in what a sensor reports, even when nothing is actually changing.
**Simple:** A kitchen scale whose last digit flickers although the flour is sitting perfectly still.

### hysteresis
**Meaning:** Using different thresholds for switching on and switching off, so a noisy value near a limit does not toggle a behavior repeatedly. Robots use it for battery docking, obstacle stop distances and mode switches. The word also describes history-dependent error in actuators.
**Usage:** "Stop at half a meter but resume only at 0.7, that hysteresis ends the stutter."
**Related:** chattering, Deadband, Mode Switching
**Plain:** Turning something on at one level and off at another, so it does not flicker in between.
**Simple:** You put a sweater on when it feels cool and take it off only once you are clearly warm.

### reference signal (reference trajectory)
**Meaning:** The target values a controller should follow over time, such as the planned joint positions and velocities for each control cycle. Jumps or impossible accelerations in the reference cause jerks and large errors, however well the controller is tuned.
**Usage:** "The tracking is fine, the reference trajectory itself has a step in velocity."
**Related:** Setpoint, trajectory tracking control, tracking error (following error), Velocity Profile
**Plain:** The plan of where the robot should be at every moment, which the controller tries to match.
**Simple:** The bouncing dot on karaoke lyrics shows where your voice should be right now.

### controller output (control effort)
**Meaning:** The command a controller sends to the actuator each cycle, such as a torque, current, velocity or PWM duty cycle. Its size shows how hard the system is working, and hitting the limit means the controller can no longer do what it calculated.
**Usage:** "Plot the control effort too, the error looks small but the shoulder is pinned at max current."
**Related:** Actuator Saturation, Torque Limit, Integral Windup, cost weights (Q and R matrices)
**Plain:** What the controller tells the motor to do right now, and how much push that takes.
**Simple:** How far you press the pedal. Floored all the way up a hill means you have nothing left to give.

### process variable
**Meaning:** The measured quantity a control loop is trying to hold at its setpoint, such as wheel speed, joint angle or gripping force. The error is the difference between the setpoint and this value.
**Usage:** "In the force loop the process variable is the load cell reading, not the motor position."
**Related:** Setpoint, Error Signal, Plant, control loop
**Plain:** The thing being controlled, as the sensor currently reads it.
**Simple:** When you adjust an oven to reach 200 degrees, the temperature shown by its thermometer is the value being controlled.

### tracking error (following error)
**Meaning:** The difference between where the planned motion says an axis or robot should be and where it actually is at that moment. Servo drives stop with a fault when it exceeds a limit, which often points to a collision, overload or poor tuning.
**Usage:** "Joint two faulted on following error right as it swung the part upward."
**Related:** reference signal (reference trajectory), Servo Drive, Steady-State Error, on-target tolerance (settle tolerance)
**Plain:** How far the robot lags behind or strays from where it should be right now.
**Simple:** Walking a dog on a route, it is the gap between you and where the dog actually wandered.

### steady state
**Meaning:** The condition after start-up effects have faded, when the controlled value and the control effort no longer change in character. Any error that remains there, such as an arm sagging under gravity, is a steady-state error.
**Usage:** "In steady state the elbow still sits one degree low, add gravity compensation."
**Related:** Steady-State Error, transient response, Settling Time, Integral Term (I)
**Plain:** What the system does once it has calmed down after a change.
**Simple:** A car after it has finished speeding up and is cruising at an even pace.

### transient response
**Meaning:** How a controlled system behaves just after a command or disturbance changes, before it settles. Engineers describe it with rise time, overshoot and settling time, and read from it whether the loop is too sluggish or too aggressive.
**Usage:** "The final position is fine, it's the transient response that knocks the cup over."
**Related:** Step Response, Rise Time, Overshoot, steady state
**Plain:** The short, lively phase right after something changes, before things calm down.
**Simple:** The sway of a standing passenger just after the bus starts moving.

### time constant
**Meaning:** A measure of how fast a simple first-order system, such as a motor's speed after a voltage step, responds: after one time constant it has covered about 63 percent of the change. The control rate should be much faster than it.
**Usage:** "The wheel motor's time constant is around 100 milliseconds, so a 100 Hz loop is comfortable."
**Related:** Step Response, Rise Time, Bandwidth, dead time (transport delay)
**Plain:** A number saying how quickly something catches up after you change what you ask of it.
**Simple:** Hot coffee cools quickly at first, then ever more slowly. The time constant tells how fast that happens for your cup.

### dead time (transport delay)
**Meaning:** The delay between sending a command and seeing any effect at the sensor, caused by communication, processing or material traveling, as on a conveyor. It eats phase margin, so controllers must be gentler or predict ahead.
**Usage:** "There's 80 milliseconds of dead time over Wi-Fi, no wonder the steering weaves."
**Related:** Computational Delay, phase lag, Phase Margin, Model Predictive Control (MPC)
**Plain:** The wait during which nothing visibly happens after you give a command.
**Simple:** Turning the tap in an old building, the water takes a while to get warm, and it is easy to turn too far.

### phase lag
**Meaning:** How far a system's output trails its input for a periodic signal, measured as an angle of the cycle. Filters, motor dynamics and delays add it up, and once the total gets too large, feedback reinforces the motion instead of correcting it.
**Usage:** "That heavy low-pass adds so much phase lag that the loop starts to ring."
**Related:** Phase Margin, dead time (transport delay), Bode Plot, Low-Pass Filter
**Plain:** The response comes behind the command. If it comes far too late, corrections push at the wrong moment.
**Simple:** Talking over a laggy video call, both people start at once, pause at once and keep tripping over each other.

### loop shaping
**Meaning:** Designing a controller by adjusting how the loop gain varies with frequency: high gain at low frequencies for accuracy, low gain at high frequencies to ignore noise and resonances, and enough margin where it crosses over.
**Usage:** "We did loop shaping with a lead compensator to get more bandwidth without losing margin."
**Related:** Bode Plot, Lead Compensator, Lag Compensator, Phase Margin
**Plain:** Designing the controller so it reacts strongly to slow changes and calmly to fast jitter.
**Simple:** A sound equalizer: you raise some pitches and lower others until it sounds right.

### root locus
**Meaning:** A plot showing how the closed-loop poles move in the complex plane as one parameter, usually a gain, increases. It shows at which setting the response becomes oscillatory or unstable.
**Usage:** "The root locus shows the poles crossing into the right half-plane if we double that gain."
**Related:** Pole, gain (controller gain), Transfer Function, Stability
**Plain:** A chart that shows how the robot's behavior changes as you turn one setting up.
**Simple:** Like drawing the path a marker takes as you slowly turn a knob, with a line on the paper you must not cross.

### nonlinear system
**Meaning:** A system whose response is not proportional to its input and cannot be built by adding separate responses. Robot arms are nonlinear because gravity, inertia and friction change with pose and speed, so a controller tuned at one pose may behave differently at another.
**Usage:** "It's a nonlinear system, gains that work folded up will not hold with the arm stretched out."
**Related:** linearization (Jacobian linearization), Nonlinear MPC (NMPC), operating point, Gain Scheduling
**Plain:** A system where doing twice as much does not give twice the result.
**Simple:** Pushing a heavy box: a small push does nothing at all, then a bit more and it suddenly slides.

### operating point
**Meaning:** The particular state, such as a pose, speed and load, around which a model is linearized or a set of gains was tuned. The further the robot moves from it, the less the model and tuning can be trusted.
**Usage:** "These gains were found at the hover operating point, expect trouble in fast forward flight."
**Related:** linearization (Jacobian linearization), Gain Scheduling, nonlinear system
**Plain:** The usual situation that the settings were designed for.
**Simple:** A bicycle seat set for your height is right for you and gets worse the more the rider differs.

### linear time-invariant system (LTI)
**Meaning:** A model in which outputs scale and add with inputs and the behavior does not change over time. Transfer functions, Bode plots and LQR rest on it, and robot dynamics are often approximated this way around one operating point.
**Usage:** "Treat the joint as LTI near this pose and the standard tools apply."
**Related:** state-space model (state-space representation), Transfer Function, nonlinear system, operating point
**Plain:** A simplified description where double the push gives double the response, today just as tomorrow.
**Simple:** An ideal spring: twice the weight stretches it twice as far, every single time.

### discrete-time control (digital control)
**Meaning:** Control computed by a processor that samples sensors and updates outputs at separate instants instead of continuously. The sample time, delays and number resolution affect stability, so a design made in continuous time must be converted and checked.
**Usage:** "It was stable in the continuous simulation, but not as digital control at 50 Hz."
**Related:** Discretization, Sample Time, zero-order hold (ZOH), Quantization
**Plain:** The computer looks and reacts in separate steps, not all the time.
**Simple:** Driving while opening your eyes only once per second. Fine in a parking lot, risky at high speed.

### zero-order hold (ZOH)
**Meaning:** The behavior of keeping an output constant from one control update until the next, turning a series of computed values into a staircase signal. It is the usual assumption when discretizing a robot model and adds about half a sample of delay.
**Usage:** "Discretize with zero-order hold, that's what the motor driver actually does between packets."
**Related:** Discretization, Sample Time, discrete-time control (digital control), Computational Delay
**Plain:** The last command stays in force until a new one arrives.
**Simple:** A thermostat dial stays where you left it until you turn it again.

### control horizon and prediction horizon
**Meaning:** Two lengths set in model predictive control. The prediction horizon is how far ahead the model simulates the outcome, and the control horizon is how many future commands are optimized freely, usually fewer. Longer horizons see further but cost more computation.
**Usage:** "Lengthen the prediction horizon so it brakes before the corner, but keep the control horizon short."
**Related:** Model Predictive Control (MPC), receding horizon, cost weights (Q and R matrices)
**Plain:** One says how far into the future the controller looks, the other how many moves it plans in detail.
**Simple:** In chess you may imagine the next ten turns but only choose your own first three moves carefully.

### cost weights (Q and R matrices)
**Meaning:** The penalty settings in LQR and MPC: Q weighs how much state error matters and R how much control effort matters. Raising Q relative to R gives tighter, more aggressive motion, and raising R gives gentler motion.
**Usage:** "The legs are slamming the motors, increase R in the cost weights."
**Related:** Linear Quadratic Regulator (LQR), Model Predictive Control (MPC), Cost Function, controller output (control effort)
**Plain:** Numbers that tell the controller what to care about more: being exact or going easy on the motors.
**Simple:** Choosing a route, you decide how much a saved minute is worth compared with the extra fuel.

### Riccati equation
**Meaning:** A matrix equation whose solution gives the optimal feedback gains for LQR and, in its dual form, the steady gains of a Kalman filter. Libraries solve it numerically from the system model and the cost weights.
**Usage:** "The Riccati solver fails to converge, check that the system is actually controllable."
**Related:** Linear Quadratic Regulator (LQR), Kalman Filter, cost weights (Q and R matrices), controllability and observability
**Plain:** A piece of math that works out the best controller settings from a model of the robot and your priorities.
**Simple:** A recipe calculator: you enter ingredients and how sweet you like it, and it returns the right amounts.

### quadratic program (QP controller)
**Meaning:** An optimization with a quadratic cost and linear constraints, solved anew every control cycle to find joint commands or contact forces that best meet the goals while respecting limits. Legged and whole-body controllers rely on it because it solves fast.
**Usage:** "The QP goes infeasible when the foot slips, relax the friction constraint with a slack variable."
**Related:** whole-body control (operational space control), Model Predictive Control (MPC), control barrier function (CBF), friction cone
**Plain:** A quick calculation, repeated constantly, that picks the best command allowed by the robot's limits.
**Simple:** Packing a bag for the best use of space without exceeding the airline weight limit, redone many times a second.

### receding horizon
**Meaning:** The strategy of planning several steps ahead, executing only the first command, then planning again from the newly measured state. The planning window slides forward, so errors and new obstacles are corrected continually.
**Usage:** "It's receding horizon, so don't worry that the end of the predicted path looks odd."
**Related:** Model Predictive Control (MPC), control horizon and prediction horizon, replanning
**Plain:** Plan a bit ahead, take one step, look again and plan once more.
**Simple:** Night driving: your headlights show a stretch of road, and that stretch moves forward as you go.

### soft start
**Meaning:** Raising motor voltage, current or commanded torque gradually when a robot is enabled, instead of all at once. It avoids jerks, inrush current and gear shock, especially when the joint is not yet exactly at its commanded position.
**Usage:** "Add a soft start on enable, the arm kicks when the gains come on at full strength."
**Related:** Rate Limit, Current Limit, Jerk Limit, arming (motor arming)
**Plain:** Powering the motors up gently so nothing jumps.
**Simple:** Easing out the clutch slowly rather than dumping it, so the car does not lurch.

### setpoint filter (input shaping)
**Meaning:** Reshaping the commanded target before it reaches the controller so that the motion does not excite vibration. Input shaping splits a command into timed pulses that cancel a known oscillation, while a setpoint filter smooths sudden changes.
**Usage:** "With input shaping the gantry stops without the camera wobbling for a second."
**Related:** resonance, notch filter, Jerk Limit
**Plain:** Softening or timing the orders to the robot so it does not start wobbling.
**Simple:** A crane operator moves in two gentle nudges so the hanging load comes to rest instead of swinging.

### derivative filter
**Meaning:** A low-pass filter on the derivative term of a PID or PD controller that keeps rapid sensor noise from being amplified into large, jittery commands. Too much filtering adds lag and reduces the damping the term provides.
**Usage:** "Lower the derivative filter cutoff a bit, the motor is whining from encoder noise."
**Related:** Derivative Term (D), noise (sensor noise), Low-Pass Filter, phase lag
**Plain:** Smoothing applied to the part of the controller that watches how fast the error changes, so random jitter does not upset it.
**Simple:** Judging whether a line is moving faster by watching for a few seconds, not by each tiny shuffle.

### on-target tolerance (settle tolerance)
**Meaning:** The error band within which a controller or drive reports that a move has finished, often requiring the axis to stay inside it for a set time. Too tight and the program waits or times out, too loose and parts are misplaced.
**Usage:** "The cycle stalls at every place move, relax the settle tolerance from 0.01 to 0.05 millimeters."
**Related:** Settling Time, tracking error (following error), goal tolerance, Deadband
**Plain:** How close is close enough before the robot says it has arrived.
**Simple:** Parking: you stop adjusting once the car is within the lines, not exactly in the middle.

### velocity feedforward
**Meaning:** Adding the planned velocity directly to the command of an inner loop, so the drive moves at the right speed without first waiting for a position error to build up. It sharply reduces lag during steady motion.
**Usage:** "Turn on velocity feedforward and the following error during the sweep almost disappears."
**Related:** Feedforward Control, Cascade Control, tracking error (following error), Servo Drive
**Plain:** The motor is told in advance how fast to go instead of only reacting once it has fallen behind.
**Simple:** Running beside a friend, you match their pace from the start rather than sprinting each time a gap opens.

### friction compensation
**Meaning:** Adding extra motor torque, estimated from a friction model using the direction and speed of motion, to cancel friction in gears and bearings. It improves accuracy at low speed and makes hand guiding lighter. Overcompensating causes creeping or oscillation.
**Usage:** "Friction compensation made the arm much easier to guide, but joint four now drifts."
**Related:** stiction (static friction, Stribeck effect), Viscous Friction, Coulomb Friction, Hand Guiding
**Plain:** Giving the motor a little extra push to make up for the rubbing inside the joint.
**Simple:** Leaning slightly harder on a shopping cart with a sticky wheel so it rolls as smoothly as the others.

### load torque
**Meaning:** The torque that the payload, linkage, gravity and external forces require from a motor at its shaft, after accounting for the gear ratio. Motor and gearbox are sized so continuous and peak load torque stay within their ratings.
**Usage:** "The load torque at full reach is above the continuous rating, it will overheat."
**Related:** Gear Ratio, Stall Torque, Thermal Limit, inertia ratio (load-to-motor inertia)
**Plain:** The twisting effort a motor has to deliver to move or hold what is attached to it.
**Simple:** Holding a grocery bag close to your body is easy. With your arm stretched out, your shoulder must work far harder.

### inertia ratio (load-to-motor inertia)
**Meaning:** The moment of inertia of the load, as seen at the motor through the gearing, divided by the motor's own rotor inertia. A high ratio, especially with compliance or backlash, makes a servo axis harder to tune and slower to respond.
**Usage:** "The inertia ratio is 30 to 1, add a gearbox before you try to raise the gains."
**Related:** moment of inertia, Gear Ratio, tuning (controller tuning), resonance
**Plain:** How hard the attached load is to set in motion compared with the motor's own spinning part.
**Simple:** A small dog pulling a big sled has trouble both getting it going and stopping it neatly.

### autotune (servo autotuning)
**Meaning:** A drive or flight controller function that moves the axis with test signals, measures the response and calculates controller gains and filters itself. The result is a starting point, and it should be run with the real payload and enough free travel.
**Usage:** "Run autotune with the gripper mounted, then soften the result if it still rings."
**Related:** tuning (controller tuning), Relay Auto-Tuning, System Identification, Servo Drive
**Plain:** The machine wiggles itself, watches what happens and picks its own control settings.
**Simple:** Noise-canceling headphones play a test sound when you put them on and adjust to your ears.

### electronic gearing (camming)
**Meaning:** Making one axis follow another in software instead of through mechanical parts. Gearing keeps a fixed ratio between them, while camming maps the master position to follower positions through a table, copying the action of a mechanical cam.
**Usage:** "The cutter is cammed to the conveyor encoder, so it stays in step at any line speed."
**Related:** synchronized axes, Coordinated Control, conveyor tracking (line tracking), Servo Drive
**Plain:** One motor copies the movement of another according to a rule set in software.
**Simple:** On a tandem bike the pedals are tied by a chain. Here the link is a program, and you can change the rule.

### synchronized axes
**Meaning:** Several joints or linear axes planned so they start and finish together, with slower ones setting the pace and the others scaled down. In gantries with two motors on one beam, it also means keeping both sides aligned all the time.
**Usage:** "With synchronized axes the tool goes in a clean line instead of one joint finishing early."
**Related:** electronic gearing (camming), Time Parameterization, PTP and linear motion (MoveJ, MoveL), gantry robot (gantry system)
**Plain:** Several motors move in step so they all reach their goals at the same moment.
**Simple:** Two people carrying a long table walk at the slower one's pace so it does not twist.

### jogging (jog mode)
**Meaning:** Moving a single joint, axis or the tool in small increments or at low speed by pressing buttons or a joystick, used for setup, teaching points and recovering from faults. Motion stops when the control is released.
**Usage:** "Jog the tool down in world Z until it just touches the fixture, then save the point."
**Related:** Teach Pendant, hold-to-run control, touch-up (point teaching), manual mode T1 and T2
**Plain:** Nudging the robot around by hand controls, a little at a time.
**Simple:** Tapping the arrow keys to move a picture on screen into exactly the right spot.

### homing switch (limit switch)
**Meaning:** A sensor or switch at a known place on an axis. A homing switch gives the position reference after power-up, and a limit switch marks the end of travel and stops motion before hitting the mechanical stop. One device sometimes does both.
**Usage:** "The printer grinds into the frame, check the wiring of that limit switch."
**Related:** Homing, Zero Position, soft limits, Incremental Encoder
**Plain:** A small switch that tells the machine it has reached a certain spot or the end of its path.
**Simple:** Reversing until your tire gently touches the curb tells you exactly where you are.

### soft limits
**Meaning:** Position boundaries set in software that an axis or tool may not cross, checked before and during motion. They sit inside the hard stops and limit switches, are only valid after homing, and are not a certified safety function unless implemented as one.
**Usage:** "The move was rejected because the goal is past the soft limits on joint five."
**Related:** Joint Limit, homing switch (limit switch), Safely Limited Position (SLP), Virtual Barrier
**Plain:** Invisible end points programmed into the robot so it turns back before hitting anything solid.
**Simple:** You stop filling the tank a bit before the brim, by your own rule, long before it overflows.

### balance control
**Meaning:** Keeping a legged or two-wheeled robot upright by adjusting wheel motion, ankle torque, body posture or foot placement based on estimated tilt and motion. It runs fast, because an upright body starts falling on its own.
**Usage:** "Balance control recovers from a shove by stepping, not just by stiffening the ankles."
**Related:** inverted pendulum (cart-pole, self-balancing robot), zero moment point (ZMP), IMU (Inertial Measurement Unit), footstep planning
**Plain:** What keeps a walking or two-wheeled robot from toppling over.
**Simple:** Balancing a broom on your palm, you keep moving your hand under it as it starts to tip.

### thrust vectoring
**Meaning:** Steering a vehicle by changing the direction its thrust points, using tilting rotors, gimbaled nozzles or movable vanes. It lets some drones and underwater robots push sideways or turn without first tilting the whole body.
**Usage:** "With tilting motors and thrust vectoring the drone can hover level while pushing against the wall."
**Related:** motor mixing (control allocation), attitude control, overactuated robot
**Plain:** Aiming the push of a propeller or jet in different directions to steer.
**Simple:** Pointing a garden hose sideways pushes your hand the other way. Change the aim and the push changes.

### altitude hold
**Meaning:** A flight mode in which the drone keeps its height automatically, using a barometer, rangefinder or GNSS, while the pilot still controls the horizontal motion. It may drift sideways, and near the ground or indoors the height reading can be disturbed.
**Usage:** "Altitude hold is jumping indoors, the barometer reacts to the prop wash."
**Related:** position hold (loiter), barometer (barometric altimeter), flight controller (autopilot, PX4, ArduPilot)
**Plain:** The drone stays at the same height by itself while you steer it around.
**Simple:** Cruise control keeps a car's speed while you still turn the wheel. Here the height is what stays fixed.

### position hold (loiter)
**Meaning:** A flight mode that keeps a drone over one spot and at one height, correcting for wind using GNSS, optical flow or other position estimates. Moving the sticks shifts the target, and releasing them makes it hold again. Fixed-wing aircraft loiter by circling.
**Usage:** "Switch to loiter if you lose orientation, it will just sit there."
**Related:** altitude hold, Visual Odometry, RTK GNSS (real-time kinematic positioning), return to home (RTH)
**Plain:** The drone stays put in the air even when the wind pushes it.
**Simple:** A swimmer treading water in a river, constantly stroking just enough to stay next to the same tree.

### stabilized mode (angle mode)
**Meaning:** A flight mode where stick position sets the tilt angle of the drone, and releasing the sticks returns it to level. The controller limits the angle but does not hold position, so the drone still drifts with wind and momentum.
**Usage:** "Start beginners in angle mode, letting go at least puts the quad flat again."
**Related:** rate mode (acro mode), attitude control, position hold (loiter)
**Plain:** The drone flattens itself out when you let go of the controls. It may still slide sideways.
**Simple:** A rocking chair returns to upright when you stop leaning.

### rate mode (acro mode)
**Meaning:** A flight mode where the sticks command how fast the drone rotates about each axis, and it keeps whatever angle it has when the sticks are centered. There is no self-leveling, which allows flips and racing but needs practice.
**Usage:** "In acro mode the quad stays tilted until you correct it yourself."
**Related:** stabilized mode (angle mode), Gyroscope, yaw control
**Plain:** The controls set how fast the drone turns, and it never straightens itself up for you.
**Simple:** An office swivel chair: you spin it, and it stays facing wherever it stopped instead of turning back.

### yaw control
**Meaning:** Controlling a robot's rotation about its vertical axis, which is its heading. A multirotor does it by speeding up the rotors spinning one way and slowing the others, and a differential drive by running its wheels at different speeds.
**Usage:** "Yaw control is drifting, recalibrate the magnetometer away from the steel table."
**Related:** Roll Pitch Yaw (RPY), attitude control, Magnetometer, motor mixing (control allocation)
**Plain:** Controlling which way the robot faces, turning left or right on the spot.
**Simple:** Shaking your head to say no turns your face left and right without tilting it.

### arming (motor arming)
**Meaning:** A deliberate step that enables a drone's motors to spin, done by a switch or stick combination after pre-arm checks pass. While disarmed, throttle input does nothing. Treat an armed vehicle as live and keep people clear of the propellers.
**Usage:** "It refuses arming because the compass check fails next to the car."
**Related:** kill switch (RC kill), ESC (Electronic Speed Controller), flight controller (autopilot, PX4, ArduPilot), Power-On Self-Test (POST)
**Plain:** An extra confirmation before the propellers are allowed to turn, so they do not start by accident.
**Simple:** A gas stove knob you must push in before turning it, so a bump does not light the flame.

### fault-tolerant control
**Meaning:** Control that keeps a robot stable and useful after an actuator or sensor fails, by detecting the fault and redistributing the work or switching estimator or controller. A hexacopter, for example, may continue with reduced maneuverability after losing a motor.
**Usage:** "The fault-tolerant controller gave up yaw so the drone could still land level."
**Related:** fault detection and isolation (FDI), Fail-Operational, Redundancy, motor mixing (control allocation)
**Plain:** The robot keeps itself under control even when one of its parts stops working.
**Simple:** A rower with one broken oar adjusts the strokes to still reach the shore, just less gracefully.

### event-triggered control
**Meaning:** Control that computes or sends a new command only when a condition is met, such as the error growing past a threshold, instead of on a fixed clock. It saves computation and network traffic in multi-robot and wireless setups.
**Usage:** "With event-triggered control the robots only transmit when their state actually changes enough."
**Related:** control loop, Deadband, Sample Time, decentralized control (distributed coordination)
**Plain:** The controller acts when something needs attention, not on a fixed schedule.
**Simple:** You water a plant when the soil feels dry rather than every day at noon.

### learning-based control
**Meaning:** Control in which part of the controller or model is learned from data, such as a network that predicts unmodeled friction or a trained locomotion policy. It handles effects that are hard to model, but its behavior outside the training conditions is harder to guarantee.
**Usage:** "Learning-based control fixed the slip on gravel, but we keep a hard torque limit around it."
**Related:** residual policy learning, Simulation-to-Real Transfer (Sim2Real), Adaptive Control, Domain Randomization
**Plain:** Instead of writing every rule by hand, parts of the robot's control are learned from examples or practice.
**Simple:** You learn to ride a bike by trying and wobbling, not by solving the physics first.

### Lyapunov function
**Meaning:** A scalar function of the robot's state, like an energy, that is positive away from the goal and shown to keep decreasing under the controller. Finding one proves stability without solving the motion equations.
**Usage:** "We can't find a Lyapunov function for the switching case, so that part is only tested, not proven."
**Related:** Lyapunov Stability, Stability, control barrier function (CBF), sliding mode control
**Plain:** A mathematical score of how far from rest a system is. If the score can only go down, the system will settle.
**Simple:** A marble in a bowl keeps losing height as it rolls, so you know it will end up near the bottom.

### minimum-phase (non-minimum phase)
**Meaning:** A property of a system's zeros and delays. A non-minimum-phase system, such as one with a right half-plane zero, can first move the wrong way before heading to the target, which limits how aggressive the controller can be.
**Usage:** "The balancing robot is non-minimum phase: to drive forward it first rolls back a little."
**Related:** Zero, Transfer Function, Bandwidth, inverted pendulum (cart-pole, self-balancing robot)
**Plain:** Some systems first go in the opposite direction before doing what you asked. That makes them harder to control.
**Simple:** To turn a bicycle left, riders first nudge the handlebar slightly right so the bike leans into the turn.

### separation principle
**Meaning:** A result for linear systems stating that the state estimator and the state feedback can be designed independently and then combined, with stability preserved. In LQG it justifies pairing a Kalman filter with LQR. It does not generally hold for nonlinear robots.
**Usage:** "By the separation principle we tune the filter and the regulator apart, then check the combined margins."
**Related:** Observer, Linear Quadratic Gaussian (LQG), State Feedback, Kalman Filter
**Plain:** In simple cases you can design the part that guesses the robot's state and the part that steers it separately.
**Simple:** One person reads the map and another drives. Each can practice their job alone, then team up.

### noise covariance tuning
**Meaning:** Choosing the process and measurement noise matrices of a Kalman filter, which set how much it trusts its motion model versus each sensor. Wrong values make the estimate either jumpy or sluggish and overconfident.
**Usage:** "The pose snaps to every GPS fix, that's noise covariance tuning, raise the measurement noise."
**Related:** Extended Kalman Filter (EKF), Covariance, robot_localization (EKF node), noise (sensor noise)
**Plain:** Telling the filter how much to believe each source of information.
**Simple:** Asking for directions, you weigh a local's answer more heavily than a guess from another tourist.
