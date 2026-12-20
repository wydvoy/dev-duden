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
