# Robot hardware and building

Motors, electronics and mechanical parts of a robot.

### motor
**Meaning:** An actuator that turns electrical energy into rotation and so drives a robot's wheels, joints or propellers. Builders choose it by torque, speed, voltage and current, usually together with a gearbox, encoder and driver.
**Usage:** "This motor is fast enough but has no torque for the shoulder, we need a higher reduction or a bigger one."
**Related:** gearmotor, Motor Driver, Encoder, torque-speed curve
**Plain:** The part that spins when powered and makes a robot move.
**Simple:** The motor in an electric screwdriver turns battery power into twisting force, just as a robot joint does.

### gearmotor
**Meaning:** A motor and gearbox built and sold as one unit, giving lower speed and higher torque at the output shaft. It saves the builder from aligning gears, and many versions include an encoder.
**Usage:** "Order the gearmotor with the 50 to 1 ratio, the bare motor can't move the chassis."
**Related:** gearbox (reducer), Gear Ratio, DC Brushed Motor, Encoder
**Plain:** A motor with gears already attached, so it turns more slowly but much more strongly.
**Simple:** A car window lifter: a small fast motor with built-in gears slowly pushes up a heavy pane.

### gearbox (reducer)
**Meaning:** A set of gears between motor and load that lowers speed and multiplies torque. Its ratio, backlash, efficiency and shock tolerance strongly affect how precise and safe a robot joint is.
**Usage:** "The reducer in joint two has play, you can feel the arm clunk when it reverses."
**Related:** Gear Ratio, Backlash, Harmonic Drive, Planetary Gearbox
**Plain:** A box of toothed wheels that trades a motor's speed for strength.
**Simple:** A low gear on a bicycle: your legs turn many times, the wheel turns less, and you get up the hill.

### brushless vs brushed motor
**Meaning:** A brushed motor switches its coils with sliding contacts and runs from simple DC, while a brushless motor is switched electronically by a controller. Brushless is more efficient and longer lasting, brushed is cheaper and easier to drive.
**Usage:** "Brushless vs brushed motor comes down to budget here: the toy rover stays brushed, the arm goes brushless."
**Related:** BLDC Motor, DC Brushed Motor, commutation, ESC
**Plain:** Two kinds of electric motor: a simple cheap one with parts that rub and wear, and a smarter one run by electronics.
**Simple:** An old mechanical timer switches through contacts that rub and wear out. A digital timer does the same switching electronically, with nothing to wear.

### motor winding (stator and rotor)
**Meaning:** The copper coils that create a magnetic field when current flows. In most motors the stationary part is the stator and the turning part the rotor, and the winding's resistance and turns set its current, heating and speed per volt.
**Usage:** "The joint smells burnt, measure the motor winding resistance between all three phases."
**Related:** motor phase (three-phase motor), pole pairs, KV rating, Thermal Limit
**Plain:** The coils of wire inside a motor that act as magnets and make the middle or outer part spin.
**Simple:** Wrap wire around a nail and connect a battery: it becomes a magnet. Motors switch many of these in turn.

### outrunner motor
**Meaning:** A brushless motor whose outer shell with the magnets spins around a fixed inner stator. The larger radius gives more torque at lower speed, which suits drone propellers and direct or low-ratio robot joints.
**Usage:** "We switched the leg to a flat outrunner motor so a small planetary stage is enough."
**Related:** BLDC Motor, torque density, quasi-direct drive, KV rating
**Plain:** A motor where the outside turns and the center stays still.
**Simple:** A spinning drone motor: the whole little can on top rotates with the propeller bolted to it.

### frameless motor
**Meaning:** A motor supplied as a bare rotor and stator without housing, shaft or bearings, which the designer builds directly into a joint. This saves space and weight and allows a hollow center for cables, but demands precise mechanical design.
**Usage:** "Using a frameless motor lets us run the harness straight through the middle of the wrist."
**Related:** joint module (integrated joint actuator), torque density, Harmonic Drive, bearing
**Plain:** Only the two working halves of a motor, to be built into the robot's own joint.
**Simple:** Like buying just a clock movement and fitting it into a case you designed yourself.

### coreless motor
**Meaning:** A brushed DC motor whose rotor is a self-supporting coil without an iron core. The very low inertia gives fast, smooth response with little cogging, which suits small robot joints and grippers, though it overheats quickly under sustained load.
**Usage:** "The finger joints use a coreless motor, so don't hold them at full torque for long."
**Related:** DC Brushed Motor, cogging torque, hobby servo, Thermal Limit
**Plain:** A small, light motor that starts and stops very quickly because its spinning part is mostly just wire.
**Simple:** An empty bicycle wheel is easier to spin up and stop than a heavy solid disc.

### joint module (integrated joint actuator)
**Meaning:** A ready-made robot joint combining motor, gearbox, encoders, brake and drive electronics in one housing, connected by power and a data bus. It speeds up building arms and legs and simplifies wiring.
**Usage:** "Each joint module daisy chains over CAN, so the whole arm needs only two cables through it."
**Related:** frameless motor, Harmonic Drive, CAN Bus, holding brake
**Plain:** A single block that contains everything one robot joint needs to move.
**Simple:** Like a complete e-bike hub wheel: motor, gears and electronics arrive together, you just bolt it in.

### pole pairs
**Meaning:** The number of north and south magnet pairs on a motor's rotor. Electrical angle equals mechanical angle times this number, so a wrong value in the controller makes commutation and speed readings fail.
**Usage:** "The motor just twitches and hums, check the pole pairs, it has seven and you entered fourteen."
**Related:** commutation, FOC (Field-Oriented Control), motor calibration (encoder offset calibration), BLDC Motor
**Plain:** A count of the magnets inside a motor that the electronics need to know to spin it correctly.
**Simple:** A clock face repeated seven times around a wheel: one full turn of the wheel passes through seven cycles.

### peak vs continuous torque
**Meaning:** Peak torque is what an actuator can deliver briefly, for example while accelerating. Continuous torque is what it can hold indefinitely without overheating. Designs must keep average load within the continuous rating.
**Usage:** "Check peak vs continuous torque, holding that payload outstretched is a constant load, not a burst."
**Related:** Thermal Limit, torque-speed curve, derating, Current Limit
**Plain:** A motor can push very hard for a moment, but only moderately hard all day without getting too hot.
**Simple:** You can sprint for a few seconds but only jog for an hour.

### torque density
**Meaning:** Torque an actuator delivers relative to its mass or volume, often in newton meters per kilogram. It matters in arms and legs, where every gram far from the base must itself be lifted and accelerated.
**Usage:** "The knee needs better torque density, otherwise the extra motor weight eats the gain."
**Related:** peak vs continuous torque, quasi-direct drive, payload rating, Gear Ratio
**Plain:** How much turning strength you get for the weight of the motor.
**Simple:** A small climber who can pull up their own weight easily is stronger for their size than a heavy one who can't.

### torque-speed curve
**Meaning:** A datasheet graph showing how much torque a motor can provide at each speed for a given voltage. Available torque falls as speed rises, so a joint must be checked at both its load and its speed.
**Usage:** "On the torque-speed curve our swing motion sits above the line, so it will lag."
**Related:** Stall Torque, No-Load Speed, back-EMF, peak vs continuous torque
**Plain:** A chart that shows the faster a motor spins, the less hard it can push.
**Simple:** Pedaling a bike: you push hardest from standstill, and once your legs whirl you can barely add force.

### back-EMF
**Meaning:** The voltage a turning motor generates that opposes the supply, roughly proportional to speed. It limits top speed, and when a load drives the motor it can push energy back and raise the bus voltage.
**Usage:** "The arm dropped fast, and back-EMF pushed the bus high enough to trip the drive."
**Related:** Back-EMF Constant (Ke), regenerative braking, No-Load Speed, Bus Voltage
**Plain:** A spinning motor also works as a generator, and the voltage it makes pushes against the power feeding it.
**Simple:** Spin a toy motor by hand with a tiny lamp attached and the lamp glows. A motor running from a battery makes that same voltage, working against the battery.

### inrush current
**Meaning:** The brief, large current drawn at switch-on, mainly while capacitors in motor drives charge. On a robot it can trip fuses, spark at connectors or dip the supply, so pre-charge circuits limit it.
**Usage:** "The connector arcs every time we plug the pack in, add pre-charge to tame the inrush current."
**Related:** contactor, fuse and circuit breaker, battery voltage sag (brownout), stall current
**Plain:** A short, strong surge of electricity right when something is switched on.
**Simple:** Opening a tap into an empty hose: water rushes in hard until the hose is full, then settles.

### stall current
**Meaning:** The current a motor draws when powered but unable to turn, set by supply voltage and winding resistance. Drivers, wires and fuses must survive it or limit it, for example when a wheel hits a wall.
**Usage:** "The gripper motor's stall current is over the driver's rating, set a current limit."
**Related:** Stall Torque, Current Limit, Motor Driver, fuse and circuit breaker
**Plain:** The biggest gulp of electricity a motor takes, which happens when it is jammed.
**Simple:** A blocked kitchen blender hums loudly and heats up fast because the blade can't move.

### motor phase (three-phase motor)
**Meaning:** One of the three winding connections of a brushless motor, which the drive energizes with shifted currents to create a rotating field. Swapping any two phase wires reverses the rotation direction.
**Usage:** "The wheel spins the wrong way, swap two motor phase leads or invert it in the config."
**Related:** BLDC Motor, commutation, motor winding (stator and rotor), FOC (Field-Oriented Control)
**Plain:** One of the three power wires of a brushless motor that take turns to pull it around.
**Simple:** Three people pulling ropes on a merry-go-round one after another keep it turning.

### space vector modulation (SVPWM)
**Meaning:** A way of timing the six switches of a three-phase inverter so the average voltage forms any desired rotating vector. It uses about 15 percent more of the bus voltage than plain sinusoidal PWM.
**Usage:** "Enable space vector modulation and you get a bit more top speed from the same battery."
**Related:** PWM (Pulse Width Modulation), FOC (Field-Oriented Control), Bus Voltage, commutation
**Plain:** A clever switching pattern that lets motor electronics get more out of the same battery.
**Simple:** Packing a suitcase by rolling clothes: same case, same clothes, a bit more fits in.

### Clarke and Park transform
**Meaning:** Two coordinate changes used in field-oriented control. Clarke turns three phase currents into two stationary axes, and Park rotates them with the rotor, giving nearly constant values for torque-producing and flux-producing current that simple controllers can regulate.
**Usage:** "After the Clarke and Park transform the torque current should be flat, ripple there means a bad angle."
**Related:** FOC (Field-Oriented Control), Current Loop, space vector modulation (SVPWM), motor calibration
**Plain:** Math that turns three wavy motor currents into two steady numbers that are easy to control.
**Simple:** Riding on a carousel, a friend riding beside you seems to stand still, although from the ground they move in circles.

### sensorless control
**Meaning:** Running a motor without a position sensor by estimating rotor angle from measured currents and voltages, often through back-EMF. It saves cost and wiring but works poorly at standstill and very low speed.
**Usage:** "Sensorless control is fine for the propellers, but the joints need encoders to hold still."
**Related:** back-EMF, Observer, Encoder, ESC (Electronic Speed Controller)
**Plain:** The electronics guess where the motor is from its electrical behavior, with no sensor to tell them.
**Simple:** Judging how fast a fan spins by its sound. Easy when it's fast, hopeless when it barely moves.

### motor calibration (encoder offset calibration)
**Meaning:** Measuring the angle between the encoder's zero and the rotor's magnetic position, plus direction and pole pairs, before field-oriented control can work. A wrong offset causes weak torque, heating or a runaway motor.
**Usage:** "Redo the encoder offset calibration, you remounted the magnet and it now draws current standing still."
**Related:** FOC (Field-Oriented Control), pole pairs, Absolute Encoder, mastering (robot mastering)
**Plain:** A setup step where the controller learns how the sensor lines up with the magnets inside the motor.
**Simple:** Zeroing a kitchen scale with the bowl on it, so later readings mean what you think.

### step/dir interface
**Meaning:** A two-signal way to command motion: each pulse on the step line moves the motor one step or microstep, and the level on the direction line sets which way. Pulse frequency sets the speed.
**Usage:** "The controller only speaks step/dir, so the drive counts pulses and we watch for missed ones."
**Related:** stepper driver, microstepping, closed-loop stepper, PWM
**Plain:** Two wires tell the motor driver when to take a step and which direction to go.
**Simple:** Calling out dance moves: one clap per step, and a raised hand means go the other way.

### stepper driver
**Meaning:** Electronics that energize a stepper motor's coils in sequence in response to step and direction signals, limiting coil current and dividing full steps into microsteps. Its current setting determines torque and heating.
**Usage:** "The motor skips and the stepper driver is cold, raise the current setting a notch."
**Related:** Stepper Motor, step/dir interface, microstepping, Current Limit
**Plain:** The circuit board that makes a stepper motor move one small click at a time.
**Simple:** A drummer keeping the beat for rowers: each call fires the next group of muscles in order.

### closed-loop stepper
**Meaning:** A stepper motor with an encoder, whose drive compares commanded and actual position and corrects the difference or raises an alarm. It catches lost steps and can use less current when the load is light.
**Usage:** "Put a closed-loop stepper on the Z axis, silently losing steps there ruins the whole batch."
**Related:** missed steps, Encoder, step/dir interface, Servo Motor
**Plain:** A step-by-step motor that checks it really moved as far as it was told.
**Simple:** Counting stairs while also watching the floor numbers, so you notice if you miscounted.

### solenoid
**Meaning:** A coil that pulls a metal plunger when energized, used in robots for latches, locking pins, kickers and valves. It has essentially two positions and draws holding current, so it may heat up if left on.
**Usage:** "The tool lock is a solenoid with a flyback diode across it, without that the board resets."
**Related:** relay, pneumatic valve (solenoid valve), digital I/O (robot I/O), inrush current
**Plain:** An electric push or pull: power it and a small metal pin jumps in or out.
**Simple:** The click of a door buzzer releasing the lock is a solenoid pulling back the catch.

### piezo actuator
**Meaning:** An actuator using a material that changes length slightly under voltage. It gives very fine, fast and stiff motion over tiny distances, used for micro-positioning, precision valves and vibration control.
**Usage:** "The piezo actuator handles the last few micrometers after the linear stage gets close."
**Related:** Linear Actuator, Linear Encoder, Hydraulic Actuator, Bandwidth
**Plain:** A special crystal that grows or shrinks a tiny bit when you apply electricity.
**Simple:** The fine focus knob on a microscope, which moves things by amounts you can't see.

### shape memory alloy (SMA, nitinol)
**Meaning:** A metal, often nickel-titanium, that returns to a trained shape when heated. Thin wires contract when current warms them and act as light, silent artificial muscles, but they are slow to cool and inefficient.
**Usage:** "The SMA wire closes the micro gripper quickly, but it takes seconds to cool and open again."
**Related:** Artificial Muscle, soft robotics, soft gripper, Tendon Drive
**Plain:** A wire that shortens when warmed and relaxes when cool, so it can pull like a tiny muscle.
**Simple:** A bent paperclip made of this metal straightens itself when dipped in hot water.

### pneumatic valve (solenoid valve)
**Meaning:** An electrically switched valve that directs compressed air to grippers, cylinders or vacuum generators. Its port and position count decide whether an actuator stays put, returns or vents when power is lost.
**Usage:** "Use a double solenoid valve on the gripper so it stays closed during an emergency stop."
**Related:** solenoid, Pneumatic Actuator, vacuum generator (ejector), digital I/O (robot I/O)
**Plain:** An electric tap for compressed air that tells a gripper or piston when to move.
**Simple:** A garden hose splitter with a lever that sends water to one sprinkler or the other.

### vacuum generator (ejector)
**Meaning:** A device that creates suction for vacuum grippers, often by blowing compressed air through a nozzle so it drags air out of the cup line. It has no moving parts but consumes air while running.
**Usage:** "Mount the ejector close to the cup, long hoses make the pick slow."
**Related:** suction cup, suction grasp, pneumatic valve (solenoid valve), end-of-arm tooling
**Plain:** A small part that turns a stream of compressed air into sucking force.
**Simple:** Blowing across the top of a straw in a drink pulls the liquid up inside it.

### suction cup
**Meaning:** A flexible cup that holds a part when air is pumped out beneath it. Shape, such as flat or bellows, and material are chosen for the surface, and holding force depends on the sealed area and vacuum level.
**Usage:** "Swap to a bellows suction cup, it adapts to the uneven pouches."
**Related:** vacuum generator (ejector), suction grasp, end-of-arm tooling
**Plain:** A soft rubber cup that sticks to a smooth object so the robot can lift it.
**Simple:** The cup that holds a phone mount to a car windshield.

### soft gripper
**Meaning:** A gripper with compliant fingers or membranes, often air-driven or tendon-driven, that wrap around an object. It tolerates position errors and handles fragile or irregular items, with less precision and payload than rigid jaws.
**Usage:** "The soft gripper picks tomatoes without bruising them, even when vision is a centimeter off."
**Related:** soft robotics, gripper, grip force, compliance control
**Plain:** A robot hand with bendy fingers that shape themselves around whatever they pick up.
**Simple:** A padded oven mitt can wrap around an odd-shaped dish without scratching it.

### magnetic gripper
**Meaning:** An end effector that lifts ferromagnetic parts with permanent magnets or electromagnets. It works from one side and on perforated sheets where suction leaks, but can pick up two thin sheets at once and leave residual magnetism.
**Usage:** "The magnetic gripper handles the perforated plates, just watch for double picks."
**Related:** end-of-arm tooling, suction grasp, solenoid
**Plain:** A robot tool that picks up steel parts with a magnet.
**Simple:** A fridge magnet grabbing a paper clip, but strong enough for a steel plate and switchable off.

### robot hand (multi-finger hand)
**Meaning:** An end effector with three or more jointed fingers that can take many grasp shapes and move objects within the hand. It is far more versatile than a two-jaw gripper, but harder to control, costlier and more fragile.
**Usage:** "The robot hand can rotate the cube in place, but we break a tendon about once a week."
**Related:** dexterous manipulation, Tactile Sensor, Tendon Drive, gripper
**Plain:** A mechanical hand with several bending fingers, built to hold things much like ours does.
**Simple:** Your fingers can roll a pen around without setting it down. Kitchen tongs can't.

### gripper finger (fingertip)
**Meaning:** The exchangeable part of a gripper that actually touches the object. Its shape, material and pads are designed for specific parts, changing friction, reach and how well the object is centered.
**Usage:** "Print new fingertips with a V groove so the round parts stop rolling."
**Related:** gripper, grip force, 3D-printed part, tool changer
**Plain:** The tip of the robot's grabbing tool, which can be swapped to suit what it holds.
**Simple:** Different bits for a screwdriver: same handle, but each tip fits its own kind of screw.

### grip force
**Meaning:** The force with which a gripper presses on an object. It must be enough that friction holds the part during acceleration, yet low enough not to damage it, and is often set through motor current or air pressure.
**Usage:** "Lower the grip force for the paper cups, or they fold on every pick."
**Related:** friction, grasp failure (slip detection), Current Limit, force control
**Plain:** How hard the robot squeezes what it holds.
**Simple:** Holding a paper cup of coffee: too loose and it falls, too tight and it spills over your hand.

### timing belt (belt drive)
**Meaning:** A toothed belt running on matching pulleys that transfers motion without slipping. Robots use it to place motors away from joints or drive linear axes. Wrong tension causes backlash-like play or extra bearing load.
**Usage:** "The print head rings after every corner, tighten the timing belt."
**Related:** Gear Ratio, linear guide (linear rail), Backlash, shaft coupling
**Plain:** A ridged rubber loop that lets a motor turn something some distance away, without slipping.
**Simple:** A bicycle chain carries pedal motion to the back wheel in the same way.

### bearing
**Meaning:** A machine element that supports a rotating or sliding part with low friction, using balls, rollers or a smooth sleeve. In robot joints it carries the loads so the motor shaft and gearbox don't have to.
**Usage:** "The wheel is bolted straight to the gearmotor shaft, add a bearing before that shaft bends."
**Related:** shaft coupling, linear guide (linear rail), lubrication (robot greasing), wear and tear
**Plain:** A part with little balls or a slick ring that lets things spin easily while holding their weight.
**Simple:** A skateboard wheel keeps rolling for a long time thanks to the bearings in its middle.

### shaft coupling
**Meaning:** A part that joins two shafts, such as a motor and a screw, and passes on torque while tolerating small misalignment. Flexible types protect bearings but add some springiness, and a loose clamp causes drifting position.
**Usage:** "The axis drifts a little every run, check the set screw on the shaft coupling."
**Related:** bearing, ball screw and lead screw, Backlash, Gear Ratio
**Plain:** A connector that links a motor's spinning rod to another rod, forgiving if they aren't perfectly lined up.
**Simple:** The bendy joint on a socket wrench still turns the bolt when you come in at a slight angle.

### linear guide (linear rail)
**Meaning:** A hardened rail with a carriage running on balls or wheels that allows motion along one straight line while resisting sideways loads and twisting. It is used in gantries, slides and seventh axes.
**Usage:** "Bolt the linear rail to a flat surface first, or the carriage binds at one end."
**Related:** gantry robot, ball screw and lead screw, timing belt (belt drive), bearing
**Plain:** A track with a sliding block that keeps a moving part going exactly straight.
**Simple:** A desk drawer runner lets the drawer glide in and out without wobbling.

### worm gear
**Meaning:** A screw-like worm driving a toothed wheel, giving a large reduction in a compact right-angle package. Many can't be driven backwards by the load, which holds position without power, at the cost of low efficiency.
**Usage:** "The camera tilt uses a worm gear, so it doesn't sag when power is off."
**Related:** gearbox (reducer), backdrivability, Efficiency, holding brake
**Plain:** A gear made of a screw turning a wheel, which often stays locked when the motor stops.
**Simple:** A guitar tuning peg turns easily by hand but the string's pull can't unwind it.

### rack and pinion
**Meaning:** A round gear, the pinion, rolling along a straight toothed bar, the rack, to turn rotation into linear motion. Rack segments can be joined for very long travel, as on robot tracks.
**Usage:** "The seventh axis is rack and pinion, because a ball screw that long would whip."
**Related:** linear guide (linear rail), Backlash, Linear Actuator, ball screw and lead screw
**Plain:** A toothed wheel walking along a toothed strip, turning spinning into straight movement.
**Simple:** A sliding gate opens as a small motor gear crawls along the toothed bar fixed to it.

### clutch (torque limiter)
**Meaning:** A coupling that slips or disengages when torque exceeds a set value, or disconnects on command. It protects gearboxes and people from impacts, for example in a robot finger or neck joint.
**Usage:** "The slip clutch saved the gearbox when the arm caught on the table."
**Related:** gearbox (reducer), backdrivability, Torque Limit, Series Elastic Actuator (SEA)
**Plain:** A safety link that gives way when something pushes too hard, so the gears don't break.
**Simple:** A cordless drill's clutch rattles and stops driving once the screw is tight enough, so the head isn't ruined.

### wear and tear
**Meaning:** The gradual degradation of gears, bearings, belts, cables and pads through normal use. In robots it shows as growing backlash, drifting accuracy, noise or higher motor current, long before anything actually breaks.
**Usage:** "Repeatability got worse over the year, mostly wear and tear in the wrist."
**Related:** preventive maintenance, Backlash, predictive maintenance, lubrication (robot greasing)
**Plain:** Parts slowly wearing out from being used, which makes the robot less precise.
**Simple:** Old office chair wheels start to squeak and wobble after years of rolling.

### lubrication (robot greasing)
**Meaning:** Replacing or topping up the grease or oil in gearboxes, bearings and screws at intervals set by the manufacturer, using the specified type and amount. Wrong grease or too much of it can damage seals.
**Usage:** "Put robot greasing on the schedule, and open the relief plug or you'll blow a seal."
**Related:** preventive maintenance, wear and tear, bearing, gearbox (reducer)
**Plain:** Regularly putting grease into the moving joints so the metal parts don't grind each other down.
**Simple:** A drop of oil on a squeaky door hinge, done before it starts to rust.

### aluminum extrusion (T-slot profile)
**Meaning:** Standardized aluminum bars with grooves along their sides that accept special nuts, so frames, cells and sensor mounts can be bolted together and adjusted without drilling or welding.
**Usage:** "Build the camera stand from T-slot profile so we can slide it until the view is right."
**Related:** mounting bracket, robot cell (workcell), linear guide (linear rail)
**Plain:** Metal bars with slots that you can screw together in any arrangement, like a construction kit.
**Simple:** Shelving with rails where you can move a shelf to any height without new holes.

### 3D-printed part
**Meaning:** A component made layer by layer from a CAD model, common on robots for brackets, fingertips, covers and prototypes. Layer direction affects strength, and plastic can creep or soften near warm motors.
**Usage:** "The 3D-printed part cracked along the layers, print it lying flat this time."
**Related:** CAD model (STEP, STL), mounting bracket, gripper finger (fingertip)
**Plain:** A piece built up by a printer from melted plastic or other material, quick to design and replace.
**Simple:** Stacking thin slices of clay to build a cup. It is weakest where two slices meet.

### mounting bracket
**Meaning:** A rigid part that fixes a sensor, motor or board to the robot frame. Its stiffness and repeatability matter: a bracket that flexes or shifts makes sensor calibration wrong.
**Usage:** "The lidar mounting bracket wobbles on bumps, that's why the scans smear."
**Related:** Extrinsic Calibration, aluminum extrusion (T-slot profile), 3D-printed part
**Plain:** The holder that keeps a part firmly in its place on the robot.
**Simple:** A TV wall mount: if it sags, the screen no longer points where you set it.

### cable management (cable routing)
**Meaning:** Planning how wires and hoses run through a robot so joints can move through their full range without pinching, stretching or fatiguing them. It includes strain relief, slack and separating power from signal lines.
**Usage:** "Fix the cable routing at the elbow, the USB cable drops out whenever it folds fully."
**Related:** drag chain (cable carrier), slip ring, dress pack, connector (wire harness)
**Plain:** Guiding and tying down wires so moving parts don't break or tangle them.
**Simple:** Headphone wires that keep bending at the same spot by the plug eventually fail there.

### drag chain (cable carrier)
**Meaning:** A linked plastic or metal channel that guides cables and hoses along a moving linear axis, keeping a minimum bend radius and stopping them from snagging.
**Usage:** "The cables in the drag chain need to be flex rated, normal ones break inside after a few months."
**Related:** cable management (cable routing), linear guide (linear rail), gantry robot
**Plain:** A flexible protective track that holds wires while a part of the machine travels back and forth.
**Simple:** The caterpillar-like sleeve that follows the moving head of a large printer.

### dress pack
**Meaning:** The bundle of hoses, cables and protective conduit with clamps and retractors that supplies a tool along an industrial arm. It is a common wear item and can limit wrist motion.
**Usage:** "The dress pack snags on the fixture in that pose, reteach with the wrist flipped."
**Related:** cable management (cable routing), end-of-arm tooling, offline programming, wear and tear
**Plain:** The wrapped set of wires and tubes running along a factory robot arm to its tool.
**Simple:** The hose and cord of a dentist's drill, which must follow the hand without getting in the way.

### connector (wire harness)
**Meaning:** The plugs, sockets and bundled wiring that link a robot's boards, sensors and motors. Vibration and movement loosen pins and break crimps, so intermittent faults often start here and locking connectors are preferred.
**Usage:** "Wiggle the harness while watching the encoder values, I suspect a loose connector."
**Related:** cable management (cable routing), dress pack, shielded cable, CAN Bus
**Plain:** The robot's plugs and wire bundles, a frequent cause of faults that come and go.
**Simple:** A lamp that flickers when you touch the cord usually has a loose contact.

### battery pack (LiPo, Li-ion)
**Meaning:** Lithium cells wired in series and parallel to power a mobile robot. Lithium polymer packs give high current at low weight, other lithium-ion cells are often sturdier. Both need protection against over-discharge, overcharge, damage and heat.
**Usage:** "Never run the LiPo battery pack flat, set the low-voltage alarm before field tests."
**Related:** battery management system, C-rating, runtime (battery runtime), battery voltage sag (brownout)
**Plain:** The rechargeable battery block that powers a robot, which can catch fire if mistreated.
**Simple:** A larger, stronger version of the battery in your phone, charged with a matching charger.

### C-rating
**Meaning:** A battery figure for how fast it can be discharged or charged relative to its capacity. A 5 amp-hour pack rated 20C claims up to 100 amps. Printed values can be optimistic.
**Usage:** "The C-rating is too low for four drive motors at once, the pack gets hot and sags."
**Related:** battery pack (LiPo, Li-ion), stall current, battery voltage sag (brownout)
**Plain:** A number saying how quickly a battery can safely give out its energy.
**Simple:** Two bottles hold the same water, but the wide-necked one can pour it out much faster.

### battery voltage sag (brownout)
**Meaning:** A drop in supply voltage when motors draw heavy current, caused by battery and wiring resistance. If it falls below what computers or controllers need, they reset. Separate regulators, capacitors and current limits help.
**Usage:** "The Raspberry Pi reboots whenever we accelerate, that's battery voltage sag."
**Related:** voltage regulator (buck converter), stall current, inrush current, C-rating
**Plain:** The power dips when the motors work hard, and the robot's computer may switch off and restart.
**Simple:** Lights in an old house dim for a moment when a big appliance starts.

### power distribution board (PDB)
**Meaning:** A board that splits battery power into branches for motor drives, regulators and sensors, often with fuses, current measurement and switching per branch.
**Usage:** "Put the lidar on its own fused output of the power distribution board."
**Related:** fuse and circuit breaker, voltage regulator (buck converter), battery pack (LiPo, Li-ion)
**Plain:** A central board that shares the battery's power out to all parts of the robot.
**Simple:** A power strip with a separate safety switch for every socket.

### voltage regulator (buck converter)
**Meaning:** A circuit that turns a varying battery voltage into a stable lower one, such as 12 or 5 volts, for computers and sensors. A buck converter does this by fast switching, with little wasted heat.
**Usage:** "Give the onboard computer its own buck converter so motor spikes don't reach it."
**Related:** battery voltage sag (brownout), power distribution board (PDB), Bus Voltage, electromagnetic interference (EMI)
**Plain:** A part that steps the battery's voltage down to a steady level that electronics can safely use.
**Simple:** A phone car charger takes the car's 12 volts and gives your phone the gentle 5 it expects.

### power budget
**Meaning:** A tally of average and peak power drawn by motors, computers and sensors, checked against what battery, wiring and regulators can supply. It determines runtime and reveals overloads before the robot is built.
**Usage:** "The new GPU blows the power budget, we lose an hour of runtime."
**Related:** runtime (battery runtime), battery pack (LiPo, Li-ion), voltage regulator (buck converter), stall current
**Plain:** A sum of how much electricity every part uses, to see if the battery can handle it.
**Simple:** Adding up what all your appliances draw before plugging them into one extension cord.

### runtime (battery runtime)
**Meaning:** How long a mobile robot can work on one charge, roughly usable battery energy divided by average power draw. Driving, payload, terrain, temperature and battery age all change it.
**Usage:** "Battery runtime drops by a third on the ramp route, schedule charging earlier there."
**Related:** power budget, battery management system, autonomous docking, battery pack (LiPo, Li-ion)
**Plain:** How many hours the robot can keep going before it must recharge.
**Simple:** A flashlight lasts longer on low than on high with the same batteries.

### hot-swappable battery
**Meaning:** A battery that can be exchanged while the robot stays powered, using a second pack or a buffer that carries the load during the swap. Circuitry prevents sparks and current rushing between packs.
**Usage:** "With a hot-swappable battery the robot keeps its map and localization through the change."
**Related:** runtime (battery runtime), inrush current, battery pack (LiPo, Li-ion)
**Plain:** A battery you can replace without switching the robot off.
**Simple:** A laptop with two batteries lets you change one while you keep typing.

### wireless charging (contactless charging)
**Meaning:** Transferring power to a robot's battery through magnetic coupling between coils in the dock and the robot, without touching contacts. It avoids wear and sparks but loses some energy and needs reasonable alignment.
**Usage:** "Contactless charging lets the AGV top up at every stop without bare contacts collecting dust."
**Related:** autonomous docking, runtime (battery runtime), power budget
**Plain:** The robot charges just by parking close to a pad, with no plug or metal contacts.
**Simple:** An electric toothbrush charging on its stand, although nothing metal touches.

### fuse and circuit breaker
**Meaning:** Protective parts that open a circuit when current stays too high, preventing wires from overheating. A fuse melts and is replaced, a breaker trips and can be reset. Rating and speed must match the wiring and load.
**Usage:** "Place the main fuse right at the battery, otherwise the long lead is unprotected."
**Related:** power distribution board (PDB), contactor, stall current, inrush current
**Plain:** Safety parts that cut the power before a short or overload can start a fire.
**Simple:** The box in your home that switches off when too many heaters run at once.

### contactor
**Meaning:** A heavy-duty electrically operated switch that connects or disconnects motor power. Safety circuits and emergency stops use it, often two in series with monitoring, to detect contacts that have welded shut.
**Usage:** "The drives stayed live after the stop, one contactor is welded and the feedback should have caught it."
**Related:** relay, Emergency Stop (E-Stop), Safe Torque Off (STO), inrush current
**Plain:** A big remote-controlled switch that cuts power to a robot's motors.
**Simple:** A master switch in a workshop that a small button elsewhere can trip.

### relay
**Meaning:** A switch operated by a small control signal, used to turn lights, valves, brakes or supplies on and off and to isolate the controller from the switched circuit. Mechanical relays click and wear, solid-state ones don't.
**Usage:** "Drive the warning lamp through a relay, the output pin can't supply that current."
**Related:** contactor, GPIO pin, digital I/O (robot I/O), solenoid
**Plain:** A switch that electronics can flip, so a weak signal can control something stronger.
**Simple:** Asking someone to flip the big light switch for you: a quiet word controls a large lamp.

### common ground (ground loop)
**Meaning:** Devices exchanging electrical signals need a shared voltage reference. A missing ground causes erratic readings, while several ground paths can form a loop in which motor currents add noise or even damage ports.
**Usage:** "The servo jitters because the controller and servo supply have no common ground."
**Related:** electromagnetic interference (EMI), shielded cable, UART, power distribution board (PDB)
**Plain:** Connected electronics must agree on what counts as zero volts, and wiring this wrongly causes strange faults.
**Simple:** Two people measuring a child's height must start from the same floor, or their numbers disagree.

### electromagnetic interference (EMI)
**Meaning:** Electrical noise, mostly from motor drives and switching regulators, that disturbs sensors and data links. Typical remedies are twisted and shielded cables, distance from power wiring, filtering and proper grounding.
**Usage:** "The encoder counts jump only when the motors are enabled, classic EMI."
**Related:** shielded cable, common ground (ground loop), PWM, CAN Bus
**Plain:** Invisible electrical noise from motors that garbles the signals of sensors nearby.
**Simple:** A radio crackles when a blender runs next to it.

### shielded cable
**Meaning:** A cable whose conductors are wrapped in foil or braid that carries interference away from the signals. The shield must be connected to ground as the device documentation specifies, or it does little good.
**Usage:** "Use shielded cable for the resolver and keep it out of the motor power bundle."
**Related:** electromagnetic interference (EMI), common ground (ground loop), connector (wire harness)
**Plain:** A wire with a metal wrapper that protects its signals from electrical noise.
**Simple:** An umbrella over a letter keeps the rain off the writing.

### pull-up resistor
**Meaning:** A resistor that holds a signal line at the supply voltage when nothing drives it, so a switch or open-drain output reads a defined value. I2C sensor buses depend on them.
**Usage:** "The bumper input triggers randomly, enable the internal pull-up resistor."
**Related:** GPIO pin, I2C, digital I/O (robot I/O)
**Plain:** A small part that keeps an idle wire from floating between on and off.
**Simple:** A spring that keeps a gate closed unless someone pushes it open.

### GPIO pin
**Meaning:** A general-purpose pin on a robot's board that software sets as input or output, for reading bumpers, limit switches and buttons or driving LEDs and enable lines. It carries only small currents at a fixed logic voltage.
**Usage:** "Wire the limit switch to a GPIO pin, but not directly, the signal is 24 volts."
**Related:** pull-up resistor, digital I/O (robot I/O), relay, analog-to-digital converter (ADC)
**Plain:** A connection point on a circuit board that a program can use to sense or switch something simple.
**Simple:** A doorbell button and a porch light each need one such wire: one to listen, one to switch.

### analog-to-digital converter (ADC)
**Meaning:** A circuit that samples a voltage and turns it into a number, used for battery level, current sense, potentiometers and analog sensors. Resolution, sampling rate and noise limit what can be measured.
**Usage:** "The ADC reading of the battery is noisy, average a few samples before deciding to dock."
**Related:** Quantization, Sample Time, Potentiometer, Low-Pass Filter
**Plain:** A part that translates an electrical level from a sensor into a number the computer can read.
**Simple:** A digital thermometer turns warmth, which changes smoothly, into a figure on a screen.

### digital I/O (robot I/O)
**Meaning:** On and off signals between a robot controller and its gripper, sensors, conveyors and machines, commonly at 24 volts in industry. Programs set outputs and wait for inputs to handshake each step.
**Usage:** "The program hangs waiting on digital input 3, the part-present sensor never fires."
**Related:** GPIO pin, fieldbus, Teach Pendant, machine tending
**Plain:** Simple yes or no wires through which a robot and other machines tell each other what's happening.
**Simple:** A green lamp from the machine means "door open", so the robot may reach in.

### heat sink (motor cooling)
**Meaning:** Finned or solid metal that draws heat from drive transistors or motor housings and releases it to air, sometimes helped by a fan. Better cooling raises the torque a joint can hold continuously.
**Usage:** "Bolt the drive to the frame as a heat sink, it throttles after ten minutes."
**Related:** Thermal Limit, derating, peak vs continuous torque
**Plain:** A piece of metal that carries heat away so motors and electronics don't overheat.
**Simple:** A metal spoon in hot tea quickly warms at the handle, carrying heat out of the cup.

### derating
**Meaning:** Lowering the allowed torque, current or speed below nominal values when conditions such as high ambient temperature, altitude or a poorly cooled mount reduce how much heat can be removed.
**Usage:** "The cell gets hot in summer, so apply derating or the drives will fault mid shift."
**Related:** Thermal Limit, heat sink (motor cooling), peak vs continuous torque
**Plain:** Asking less of a machine when heat or thin air make it harder for it to stay cool.
**Simple:** On a very hot day you walk the route you would normally run.

### ingress protection (IP rating)
**Meaning:** A code such as IP65 that states how well an enclosure resists dust and water: the first digit covers solids, the second water. It guides whether a robot suits washdown, outdoor or dusty work.
**Usage:** "The arm is IP54 but the camera isn't rated at all, so that's the weak point in the washdown area."
**Related:** cleanroom robot, connector (wire harness), explosion-proof robot (ATEX)
**Plain:** A grade telling you how well a robot is sealed against dust and water.
**Simple:** One watch survives a splash of rain, another is made for swimming. The rating tells them apart.

### cleanroom robot
**Meaning:** A robot designed to release very few particles, with smooth sealed surfaces, special grease and often internal vacuum extraction. It is used in chip, pharmaceutical and medical device production and rated by cleanroom class.
**Usage:** "A standard arm sheds from its seals, the wafer line needs a cleanroom robot."
**Related:** ingress protection (IP rating), robot arm, SCARA
**Plain:** A robot built so it hardly gives off any dust, for places where one speck can ruin a product.
**Simple:** Like a surgeon's gown and gloves, it keeps its own dirt from reaching the work.

### explosion-proof robot (ATEX)
**Meaning:** A robot certified for areas with flammable gas, vapor or dust, such as paint booths. Electrical parts are enclosed or limited so they can't ignite the atmosphere. ATEX is the European framework for such equipment.
**Usage:** "The spray cell needs an explosion-proof robot, a normal motor spark could light the solvent."
**Related:** ingress protection (IP rating), CE Marking, Hazard Analysis
**Plain:** A robot made so it cannot set off a fire where the air contains flammable fumes.
**Simple:** A special lamp for a fuel depot has its sparks sealed safely inside.

### preventive maintenance
**Meaning:** Servicing a robot on a fixed schedule of hours, cycles or months, such as greasing, replacing batteries and checking belts and cables, before failures occur.
**Usage:** "Preventive maintenance is Saturday: encoder backup battery and gearbox grease."
**Related:** predictive maintenance, lubrication (robot greasing), wear and tear, Availability
**Plain:** Regular check-ups and part changes done before anything breaks.
**Simple:** Changing a car's oil at set intervals, even though the engine still sounds fine.

### predictive maintenance
**Meaning:** Estimating from motor current, vibration, temperature or position error when a robot part is likely to fail, and servicing it then instead of on a fixed calendar.
**Usage:** "Predictive maintenance flagged rising current on axis 4, weeks before the gearbox got loud."
**Related:** preventive maintenance, wear and tear, Health Monitoring, Mean Time Between Failures (MTBF)
**Plain:** Watching the robot's own signals to spot trouble early and fix it just in time.
**Simple:** A new rattle in your bike tells you to fix the chain before it snaps.

### mastering (robot mastering)
**Meaning:** Restoring the relationship between each joint's encoder reading and its true mechanical zero, needed after replacing a motor, losing encoder backup power or a collision. Wrong mastering shifts all taught positions.
**Usage:** "The encoder battery died, so we have to do mastering before running any program."
**Related:** Zero Position, Kinematic Calibration, Absolute Encoder, Homing
**Plain:** Teaching the robot again where the zero position of each joint is.
**Simple:** Resetting a clock after a power cut: it runs fine but shows wrong times until you set it.

### bill of materials (BOM)
**Meaning:** The list of all parts needed to build a robot, with quantities, part numbers, suppliers and often cost. It is versioned with the design so builds can be repeated.
**Usage:** "Update the BOM, revision two uses a different encoder and longer screws."
**Related:** CAD model (STEP, STL), 3D-printed part, connector (wire harness)
**Plain:** The complete shopping list for building the robot.
**Simple:** The parts list in a flat-pack furniture manual, down to the number of screws.

### CAD model (STEP, STL)
**Meaning:** A 3D design of a part or robot. STEP keeps exact surfaces and assemblies for engineering, while STL stores only a triangle mesh, used for printing and for visual or collision meshes in robot descriptions.
**Usage:** "Export the gripper CAD model as STL for the URDF, and simplify it for collision."
**Related:** URDF (Unified Robot Description Format), 3D-printed part, collision geometry
**Plain:** A computer drawing of the robot in three dimensions, used to build and to simulate it.
**Simple:** An architect's model of a house that you can turn around and measure before anything is built.

### CANopen
**Meaning:** A standard higher-level protocol on CAN that defines how devices are addressed, configured through an object dictionary and exchange cyclic and on-demand data. Many motor drives and encoders support it.
**Usage:** "The drive ignores us because it's still pre-operational, send the CANopen start command."
**Related:** CAN Bus, CiA 402 (drive profile), fieldbus, EtherCAT
**Plain:** A shared set of rules so motors and sensors from different makers can talk over the same wiring.
**Simple:** CAN is the phone line, and CANopen is the agreed language and etiquette spoken on it.

### CiA 402 (drive profile)
**Meaning:** A standard from CAN in Automation defining the state machine, control and status words and operating modes of motion drives. It is used with CANopen and also over EtherCAT.
**Usage:** "The servo won't enable until you walk it through the CiA 402 states and clear the fault."
**Related:** CANopen, EtherCAT, Servo Drive, finite state machine
**Plain:** A common rulebook for how motor controllers are switched on and told what to do.
**Simple:** Cars from different makers still put pedals and steering in the same places.

### CAN FD
**Meaning:** CAN with flexible data rate: frames carry up to 64 bytes instead of 8, and the data part can run at a higher bit rate. It lets more joints report and receive commands on one bus.
**Usage:** "Twelve motors saturate classic CAN at our loop rate, move the legs to CAN FD."
**Related:** CAN Bus, CANopen, termination resistor, Control Frequency
**Plain:** A newer, faster version of a common wiring system that lets robot parts send bigger messages.
**Simple:** The same road, but trucks now carry more boxes and drive faster once they're on it.

### PROFINET
**Meaning:** An industrial Ethernet standard widely used to link PLCs with robots, drives and I/O. It exchanges cyclic process data with predictable timing, and devices are described to the engineering tool by GSDML files.
**Usage:** "The PLC can't see the robot, check the PROFINET device name matches."
**Related:** EtherNet/IP, fieldbus, Human-Machine Interface (HMI), OPC UA
**Plain:** A kind of factory network that lets the machine controller and robots exchange signals reliably.
**Simple:** An intercom where every station reports in on a strict, regular rhythm.

### EtherNet/IP
**Meaning:** An industrial protocol that carries the Common Industrial Protocol over standard Ethernet. Controllers exchange cyclic I/O with robots and drives and send configuration messages. Here IP stands for Industrial Protocol.
**Usage:** "Import the robot's EDS file into the PLC project to set up the EtherNet/IP connection."
**Related:** PROFINET, fieldbus, Modbus, digital I/O (robot I/O)
**Plain:** A way for factory controllers and robots to talk over ordinary network cables.
**Simple:** Using the office network's cables, but with a fixed form that every machine fills in the same way.

### Modbus
**Meaning:** A simple, open protocol in which a client reads and writes numbered coils and registers on devices, over serial lines or TCP. Grippers, drives and sensors often expose settings and status this way.
**Usage:** "Write the grip width to the gripper's Modbus register, then poll the status bit."
**Related:** RS-485, fieldbus, UART, OPC UA
**Plain:** A very basic way to ask a device for numbers or tell it new ones.
**Simple:** A wall of numbered pigeonholes: you look into one to read a value or put a new one in.

### OPC UA
**Meaning:** A vendor-neutral industrial standard for exchanging structured, described data securely between machines and higher-level factory systems. Robots use it to publish state, counts and alarms and accept some commands.
**Usage:** "The dashboard reads cycle counts from the robot controller over OPC UA."
**Related:** PROFINET, Modbus, Digital Twin, Human-Machine Interface (HMI)
**Plain:** A common language for factory machines to report what they're doing to other software.
**Simple:** Every machine fills in the same kind of labeled report card, so one screen can read them all.

### IO-Link
**Meaning:** A standardized point-to-point link between a port on an IO-Link master and one sensor or actuator, carrying process values, parameters and diagnostics over a plain three-wire cable.
**Usage:** "With IO-Link we change the gripper sensor's thresholds from the controller instead of turning a screw."
**Related:** fieldbus, digital I/O (robot I/O), end-of-arm tooling
**Plain:** A simple cable connection that lets a factory sensor send readings and details about itself.
**Simple:** An old switch can only say on or off. This sensor can also say it is getting dirty.

### fieldbus
**Meaning:** A family of industrial networks that connect a controller with drives, sensors and I/O over shared cabling with predictable timing, replacing many individual wires.
**Usage:** "Which fieldbus does the gripper speak? The cell controller only has two options installed."
**Related:** EtherCAT, PROFINET, CANopen, Modbus
**Plain:** One shared network cable system that connects all the devices of a machine.
**Simple:** Instead of a separate phone line to every room, one line runs past them all and calls each by name.

### distributed clocks
**Meaning:** An EtherCAT mechanism that synchronizes the clocks in the devices to a reference clock and compensates line delays, so all drives sample and apply values at the same instant.
**Usage:** "Enable distributed clocks, without them the two gantry motors update at slightly different moments."
**Related:** EtherCAT, Time Synchronization, Control Frequency, Coordinated Control
**Plain:** All the motor controllers set their watches together so they act at exactly the same moment.
**Simple:** An orchestra following one conductor: every musician starts the note together, wherever they sit.

### daisy chain
**Meaning:** Wiring devices such as smart servos or drives one after another on a shared line, each passing power and data to the next. It saves cables, but one bad connector can cut off everything downstream.
**Usage:** "Servos four to six vanished, check the daisy chain between three and four."
**Related:** smart servo, RS-485, connector (wire harness), termination resistor
**Plain:** Connecting parts in a line, one plugged into the next.
**Simple:** Strings of holiday lights plugged end to end: if one plug comes loose, all after it go dark.

### baud rate mismatch
**Meaning:** The two ends of a serial link are set to different symbol rates, so the receiver samples at the wrong moments and reads garbage or nothing. Both sides must be configured to the same value.
**Usage:** "The GPS prints random symbols, probably a baud rate mismatch."
**Related:** UART, serial port permission denied (/dev/ttyUSB0), RS-485
**Plain:** Two devices talking at different speeds, so the messages arrive as nonsense.
**Simple:** Playing a voice recording at double speed: the words are there, but you can't make them out.

### termination resistor
**Meaning:** A resistor, typically 120 ohms on CAN, placed across the lines at both ends of a bus so signals don't reflect back and corrupt data. Missing or extra terminators cause errors, often only at higher speeds.
**Usage:** "Measure between CAN high and low with power off, 60 ohms means both termination resistors are there."
**Related:** CAN Bus, CAN FD, RS-485, daisy chain
**Plain:** A small part at each end of a data cable that stops signals from bouncing back.
**Simple:** Soft padding at the end of an echoing hallway keeps your words from coming back and muddling the next ones.

### serial port permission denied (/dev/ttyUSB0)
**Meaning:** A Linux error when a program may not open a robot's serial device. The usual fix is adding the user to the group that owns the port, often dialout, then logging in again, or adding a udev rule.
**Usage:** "The lidar node dies with permission denied on /dev/ttyUSB0, you're not in dialout."
**Related:** udev rule, UART, baud rate mismatch
**Plain:** The computer refuses to let your program talk to a plugged-in device until your user account is allowed to.
**Simple:** A locked meeting room: it is there and working, but your badge hasn't been enabled for it.

### udev rule
**Meaning:** A Linux configuration line that acts when a device appears, for example giving a robot's USB lidar or motor board a fixed name and access permissions based on its vendor, product or serial number.
**Usage:** "Add a udev rule so the lidar is always /dev/lidar, whichever port enumerates first."
**Related:** serial port permission denied (/dev/ttyUSB0), UART, launch file
**Plain:** An instruction to the computer on how to name and treat a particular device whenever it is plugged in.
**Simple:** Your phone recognizes your own headphones and gives them the same name and settings every time.

### ODrive
**Meaning:** A motor controller family with its own firmware and tools for driving brushless motors with encoder feedback as precise servos, popular in research and hobby robots and commanded over USB, CAN or serial.
**Usage:** "Calibrate the motor in the ODrive tool first, then switch it to closed loop control."
**Related:** FOC (Field-Oriented Control), BLDC Motor, CAN Bus, motor calibration (encoder offset calibration)
**Plain:** A circuit board that turns powerful drone-style motors into precise robot joints.
**Simple:** It gives a fast, dumb fan-like motor the ability to stop exactly where you tell it.

### motor controller vs motor driver
**Meaning:** A motor driver is the power stage that switches current into the motor from low-power signals. A motor controller adds the logic that closes position, speed or current loops. Many products combine both, and sellers mix the terms.
**Usage:** "Motor controller vs motor driver matters here: this board only has H-bridges, so we write the speed loop ourselves."
**Related:** Motor Driver, H-Bridge, Servo Drive, PID Controller
**Plain:** One part supplies the muscle to turn a motor, the other decides how it should turn.
**Simple:** In a rowing boat, the rowers provide the power and the cox decides how hard and when.
