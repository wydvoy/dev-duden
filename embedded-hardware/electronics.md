# Electronics

### Voltage (potential difference)
**Meaning:** The electrical potential difference between two points, meaningless without a stated reference. A probe on one node alone can hide the actual stress across a component.
**Usage:** "Measure the gate voltage relative to its source, not relative to a convenient chassis ground."
**Related:** ground reference, current, differential probe
**Plain:** The electrical push between two points; a number only means something when you say what it's measured against. Measuring one spot alone can hide the real strain across a part.
**Simple:** Saying a shelf is "2 meters high" means nothing unless you know whether it's from the floor or the table.

### Current
**Meaning:** The flow of charge through a circuit, with loop paths determined by the complete design rather than by labels. Peak and average values answer different engineering questions.
**Usage:** "The average current looks fine, but the transmit pulse exceeds the regulator's peak capability."
**Related:** voltage, power, inrush current
**Plain:** The flow of charge around a circuit, along paths set by the whole design, not by labels. Peak and average flow answer different questions.
**Simple:** A sink fills fine on average, but a sudden full blast for a second overflows the drain.

### Power (P=VI)
**Meaning:** The rate of energy transfer; instantaneous dissipation is the product of local voltage and current. Average input power does not tell you the hot component's dissipation.
**Usage:** "The supply is adequate on watts alone, but the linear regulator dissipates more than its package can shed."
**Related:** thermal resistance, efficiency, current
**Plain:** The rate energy is transferred; at any moment it equals voltage times current at that spot. Total input power doesn't tell you how hot one particular part gets.
**Simple:** A house uses modest electricity overall, yet one space heater in a small closet still overheats it.

### Energy vs power
**Meaning:** Energy is accumulated work or charge use over time, while power is its instantaneous rate. Battery capacity and peak-load capability are therefore separate constraints.
**Usage:** "The battery has enough energy for a month but cannot supply the radio's peak power without dropping voltage."
**Related:** power, battery capacity, duty cycle
**Plain:** Energy is the total amount used over time; power is how fast it's being used right now. A battery's capacity and its ability to deliver sudden bursts are separate limits.
**Simple:** A big water tank holds a week's supply, but its thin pipe can't fill a bathtub quickly.

### Ground reference
**Meaning:** The point or network relative to which voltages are defined and return currents flow. Remote grounds can differ enough to invalidate measurements or exceed input limits.
**Usage:** "The logic is referenced to board ground while the scope clip is on protective earth through a noisy path."
**Related:** return path, ground bounce, voltage
**Plain:** The point all voltages are measured from and where currents return. Different grounds far apart can differ enough to spoil measurements or exceed input limits.
**Simple:** Two friends measure heights, one from the floor, one from a stair step, and their numbers don't match.

### Return path
**Meaning:** The route current takes back to its source, ideally beneath and close to the forward signal for controlled fields. Broken return paths create radiation and noise even when the forward trace looks short.
**Usage:** "The signal crosses a split plane with no return path, so the logic analyzer misses the real EMC problem."
**Related:** ground reference, ground plane, loop area
**Plain:** The route current takes back to its source, best running right under and close to the outgoing signal. A broken return path creates radiated noise even when the outgoing trace is short.
**Simple:** A delivery van must drive back to the depot; if the direct road is closed, its detour clogs other streets.

### Ground bounce
**Meaning:** Local reference movement caused by transient return current through shared inductance or impedance. It can make internal logic see thresholds differently from an external measurement.
**Usage:** "All outputs switching together caused enough ground bounce to reset the sensor."
**Related:** simultaneous switching, decoupling, return path
**Plain:** When many parts switch at once, the sudden returning current briefly shifts the local zero level. Chips then see on/off levels differently than an outside measurement suggests.
**Simple:** Everyone on a trampoline jumps at once, so the "floor" itself moves and nobody lands where they expected.

### Pull-up resistor
**Meaning:** A resistor defining a released line's high state and contributing to its rise behavior with bus capacitance. It is not simply a generic stronger-is-better component.
**Usage:** "The pull-ups are too weak for that bus capacitance, so the rising edge misses the timing budget."
**Related:** open drain, I2C, pull-down
**Plain:** A resistor that holds a wire high when nothing drives it, and together with the wire's capacitance sets how fast it rises. Stronger isn't automatically better.
**Simple:** A door spring pulls a door shut when nobody holds it; too weak and it closes slowly, too strong and it's hard to open.

### Pull-down resistor
**Meaning:** A resistor defining a low state when no driver actively asserts a line. It also prevents undefined states on reset or disconnected inputs.
**Usage:** "Add a pull-down on the enable pin so the motor cannot run while the MCU is unconfigured."
**Related:** pull-up, floating input, bootstrap pins
**Plain:** A resistor that holds a wire low when no driver is active. It keeps inputs from being undefined during startup or when disconnected.
**Simple:** A light switch with a spring that snaps it to off whenever nobody is pressing it.

### Floating input
**Meaning:** An input left without a defined external state, sensitive to leakage, noise and configuration. Internal pulls may be disabled or too weak for the environment.
**Usage:** "The interrupt fires randomly because the input floats when the cable is removed."
**Related:** pull-up, Schmitt trigger, high impedance
**Plain:** An input with no defined state from outside, so leakage and noise can flip it randomly. Built-in pull resistors may be off or too weak.
**Simple:** A weather vane with no wind direction set spins at random, pointing anywhere with the slightest breeze.

### Open drain / open collector
**Meaning:** An output that actively pulls low but releases high, requiring an external or internal pull-up. Multiple devices can share the line without push-pull contention.
**Usage:** "You wired the open-drain reset into a push-pull driver and masked a real contention issue."
**Related:** pull-up, wired-AND, I2C
**Plain:** An output that can only pull a wire low and lets it go otherwise, needing a pull-up to make it high. Many devices can share one wire without fighting.
**Simple:** A shared bell rope: anyone can pull it down, nobody pushes it up, and a spring returns it when all let go.

### Push-pull output
**Meaning:** An output stage able to drive both logic levels actively. Multiple outputs tied together need arbitration or contention avoidance.
**Usage:** "The two push-pull outputs fight during boot until one pin is switched to input."
**Related:** open drain, bus contention, drive strength
**Plain:** An output that actively drives a wire both high and low. Tying two such outputs together causes them to fight unless they take turns.
**Simple:** Two people grab the same door handle, one pushing and one pulling, and the door strains between them.

### High impedance (Hi-Z)
**Meaning:** A state where a pin presents little loading or drive to the net, often before configuration or during reset. External biasing must define the resulting behavior.
**Usage:** "The gate driver input is Hi-Z during reset, so add a resistor to hold the power stage off."
**Related:** floating input, pull-down, tri-state
**Plain:** A pin state where the pin neither drives nor loads its wire, common before setup or during reset. Outside parts must define what the wire does then.
**Simple:** A player steps off the field without a substitute; someone else must decide what happens in that position.

### Level shifting
**Meaning:** Translating logic between different voltage domains while respecting direction, thresholds and speed. Passive resistor tricks are not universally safe or fast enough.
**Usage:** "The level shifter works for I2C but distorts the fast SPI clock edges."
**Related:** voltage domain, open drain, logic threshold
**Plain:** Translating on/off signals between parts that use different voltages, while respecting direction, thresholds and speed. Simple resistor tricks aren't always safe or fast enough.
**Simple:** A friend translates between two people speaking different languages, but rushes and mumbles when they talk too fast.

### Logic threshold (VIH/VIL/VOH/VOL)
**Meaning:** Guaranteed input recognition and output drive levels under specified conditions. Nominal observed waveforms do not prove worst-case margin.
**Usage:** "The input high minimum is above the sensor's guaranteed output high at that load."
**Related:** noise margin, level shifting, datasheet
**Plain:** Guaranteed voltage levels: what an input will always read as high or low, and what an output will always produce, under stated conditions. A signal that looks fine on the bench doesn't prove worst-case room.
**Simple:** A ride needs riders at least 120 cm tall; a kid who's "usually about" 120 cm might still get turned away.

### Hysteresis
**Meaning:** Different switching thresholds or behavior depending on direction or prior state, reducing chatter near a threshold. It is useful but does not fix every slow-edge problem.
**Usage:** "Use a Schmitt input so the slow rising reset line does not generate repeated interrupts."
**Related:** Schmitt trigger, debounce, noise margin
**Plain:** Using different switching points depending on direction or the previous state, so a signal near the threshold doesn't flicker back and forth. Helpful, but it doesn't fix every slow-edge problem.
**Simple:** A thermostat turns heat on at 19 degrees and off at 21, so it doesn't click on and off constantly.

### Schmitt trigger
**Meaning:** An input or circuit with hysteresis between rising and falling thresholds. It improves noisy or slow edges within its stated input limits.
**Usage:** "The Schmitt trigger cleaned the switch edges, but the debounce still belongs in firmware."
**Related:** hysteresis, debounce, RC filter
**Plain:** An input or circuit with separate rising and falling switching points. It cleans up noisy or slow signals within its stated limits.
**Simple:** A door that only counts as "open" past halfway and "shut" only when fully closed, ignoring rattles in between.

### Debounce
**Meaning:** Suppressing mechanical contact transitions so one actuation produces one logical event. Hardware filtering and software confirmation solve different parts of the problem.
**Usage:** "The button ISR storms because there is no debounce before counting presses."
**Related:** Schmitt trigger, RC filter, interrupt
**Plain:** Ignoring the rapid flickers a mechanical contact makes so one press counts as one event. Hardware filters and software checks each handle part of the problem.
**Simple:** You press a doorbell once, its metal contacts flutter, and the bell still rings just one time because quick repeats are ignored.

### RC filter
**Meaning:** A resistor-capacitor network shaping frequency response or edge behavior with a known time constant. It can delay or distort signals that digital logic expects to be sharp.
**Usage:** "The RC filter removes the glitch but slows the edge beyond the input's recommended transition time."
**Related:** Schmitt trigger, time constant, anti-aliasing
**Plain:** A resistor and capacitor together that smooth or shape a signal with a known time scale. It can delay or soften edges that digital chips expect to be sharp.
**Simple:** A shock absorber on a bike smooths bumps, but also makes the ride respond more slowly to sharp turns.

### Decoupling capacitor (bypass)
**Meaning:** Local charge storage that supplies fast transient current and reduces supply impedance near a load. Placement and connection inductance matter as much as nominal capacitance.
**Usage:** "The decoupling capacitor is on the schematic but placed too far from the power pins to help the edges."
**Related:** bulk capacitance, PDN, anti-resonance
**Plain:** A small capacitor right next to a chip that supplies quick bursts of current and steadies its power. Where it's placed and how it's connected matter as much as its size.
**Simple:** A water glass on your desk for quick sips works only if it's within reach, not across the room.

### Bulk capacitance
**Meaning:** Larger reservoir capacitance supporting slower or larger load transients than small high-frequency decouplers. It does not replace close high-frequency placement.
**Usage:** "Add bulk capacitance for the radio burst, but keep the small decouplers at the MCU pins."
**Related:** decoupling, load transient, ESR
**Plain:** Larger capacitors that hold more energy for slower or bigger power demands than small decouplers handle. They don't replace small capacitors placed close to the chip.
**Simple:** A big water jug in the kitchen refills everyone's glasses, but you still keep a glass on each desk.

### ESR/ESL (equivalent series resistance/inductance)
**Meaning:** Parasitic series elements limiting capacitor performance at load steps and high frequencies. Capacitance value alone is an incomplete model.
**Usage:** "The high ESR makes the rail sag despite the large nominal capacitance."
**Related:** decoupling, impedance, PDN
**Plain:** Hidden resistance and inductance inside a capacitor that limit how fast it delivers current. A capacitor's labeled value alone doesn't describe how it really behaves.
**Simple:** A huge water tank with a narrow, kinked hose still can't fill your bucket quickly.

### PDN (power delivery network)
**Meaning:** The complete source, regulator, plane, via and capacitor network supplying a load across frequency. Its impedance profile explains transient noise better than a DC voltage reading.
**Usage:** "The PDN resonance aligns with the bursty DMA load and creates the intermittent resets."
**Related:** decoupling, target impedance, anti-resonance
**Plain:** Everything that carries power to a chip: source, regulator, copper layers, connections and capacitors. How it responds at different speeds explains noise better than a steady voltage reading.
**Simple:** A city's water pipes, pumps and tanks together decide whether every tap keeps pressure when everyone showers at once.

### Target impedance
**Meaning:** The desired supply-network impedance derived from allowed voltage deviation and expected transient current. Meeting it across frequency is the design goal, not merely adding capacitors.
**Usage:** "The rail fails target impedance at the burst frequency even though its DC drop is small."
**Related:** PDN, load transient, decoupling
**Plain:** A design goal for how stiff the power supply network must be, worked out from allowed voltage wobble and expected current bursts. The goal is meeting it at all speeds, not just adding capacitors.
**Simple:** A bridge must not sag more than a set amount when trucks cross at any pace, so engineers plan for that limit.

### Anti-resonance
**Meaning:** A high-impedance peak formed when capacitor networks interact, sometimes worsening noise at a specific band. More capacitor values do not automatically mean smoother impedance.
**Usage:** "The mixed capacitor values created an anti-resonance exactly where the radio draws current."
**Related:** PDN, ESR/ESL, decoupling
**Plain:** When capacitors interact, they can create a spike of weak supply at one particular frequency band, raising noise there. Adding more capacitor values doesn't automatically smooth things out.
**Simple:** Two water tanks feed one pipe. Alone each is steady, but together they leave one weak spot where taps sputter at a certain rhythm.

### LDO (low-dropout regulator)
**Meaning:** A linear regulator able to maintain regulation with a small input-output difference, limited by dissipation and stability requirements. Dropout alone does not imply cool or efficient operation.
**Usage:** "The LDO stays in regulation, but at that input voltage it exceeds its thermal limit."
**Related:** dropout voltage, thermal resistance, stability
**Plain:** A simple linear regulator that keeps a steady output even when input is only slightly higher. It still turns excess voltage into heat and needs stability; low dropout doesn't mean cool or efficient.
**Simple:** A faucet valve keeps steady flow even at low water pressure, but at high pressure it rattles and gets hot.

### Dropout voltage
**Meaning:** The minimum input-output headroom needed for regulation under stated load conditions. It rises near the operating edge and invalidates nominal-only expectations.
**Usage:** "The battery sags below the regulator's dropout voltage during transmit, so the rail falls out of regulation."
**Related:** LDO, brownout, load transient
**Plain:** The minimum extra input voltage a regulator needs above its output to keep regulating under given load. It grows near the limits, so nominal numbers can mislead.
**Simple:** A water pump needs the tank a bit above the tap; when the tank drains too low, the tap sputters.

### DC-DC converter (buck/boost)
**Meaning:** A switching regulator trading input and output voltage efficiently with inductors, switches and control loops. Layout and switching noise are part of its function.
**Usage:** "The buck regulator is efficient, but its switch-node ringing couples into the ADC reference."
**Related:** switching noise, inductor, load transient
**Plain:** A switching regulator that efficiently changes voltage up (boost) or down (buck) using inductors, fast switches and feedback. Board layout and switching noise are part of how it works.
**Simple:** A hand pump lifts water high by taking quick small gulps from the supply, but each gulp makes a little splashing noise nearby.

### Load transient
**Meaning:** A rapid change in load current testing regulation and local energy delivery. Firmware activity can create the relevant load profile.
**Usage:** "The flash erase load transient causes a dip that the steady-state power test never shows."
**Related:** PDN, decoupling, brownout
**Plain:** A sudden change in how much current a circuit draws, testing whether the power supply keeps up. Things the program does can create these surges.
**Simple:** Everyone in a building flushes at once and the shower pressure suddenly drops.

### Inrush current
**Meaning:** The startup or connection surge charging capacitance and initializing circuitry, often much higher than operating current. Protection and sequencing must tolerate it.
**Usage:** "The board browns out the supply at plug-in because inrush was not limited."
**Related:** precharge, load switch, power sequencing
**Plain:** A burst of current when a device powers up or plugs in, charging its capacitors, often far above normal draw. Protection and power-up order must handle it.
**Simple:** Turning on all the lights in a stadium at once makes the power flicker for a moment.

### Latch-up
**Meaning:** A parasitic low-impedance state triggered by electrical stress that can persist until power is removed. Pin excursions beyond supply rails can contribute even without an immediate hard failure.
**Usage:** "The hot-plug event latch-ups the I/O until the next full power cycle."
**Related:** power sequencing, ESD, absolute maximum ratings
**Plain:** Electrical stress can trigger a hidden short-circuit-like path inside a chip that stays stuck until power is removed. Pins pushed beyond the supply voltage can cause it even without immediate damage.
**Simple:** A jammed stapler stays stuck after a bad press and only works again once you open it up completely.

### Back-powering
**Meaning:** Feeding an unpowered or partially powered device through signal pins or interfaces. It can defeat power control and create undefined states.
**Usage:** "The debug UART back-powers the MCU and prevents a clean reset."
**Related:** power sequencing, latch-up, level shifting
**Plain:** An unpowered or partly powered device gets fed power through its signal pins or connections. This can defeat power switches and leave it in a strange half-on state.
**Simple:** You switch off a lamp, but it still glows faintly because the neighbor's extension cord sneaks power into it.

### Absolute maximum ratings
**Meaning:** Stress limits that must not be exceeded, not recommended continuous operating targets. Functional survival at a bench condition does not prove margin.
**Usage:** "The pin survives 5 V on the prototype, but that is above its absolute maximum rating in this power state."
**Related:** derating, recommended operating conditions, datasheet
**Plain:** Stress limits a part must never go beyond; they are not safe everyday targets. A part surviving once on the bench doesn't show it has safe room.
**Simple:** A ladder rated to 150 kg might hold 160 once, but that's no reason to stand on it with 160 kg daily.

### Derating
**Meaning:** Operating components below maximum capability to improve margin and reliability under real conditions. The appropriate margin depends on stress, temperature and lifetime goals.
**Usage:** "Derate the capacitor voltage for the hot enclosure instead of designing to its printed limit."
**Related:** absolute maximum ratings, thermal limit, reliability
**Plain:** Running parts below their maximum capacity to leave room for real conditions and longer life. How much room depends on stress, temperature and how long it must last.
**Simple:** A car rated for 200 km/h is driven at 100, especially on hot days, so the engine lasts for years.

### ADC (analog-to-digital converter)
**Meaning:** A converter sampling analog input into digital codes with finite resolution, reference dependence and input requirements. Source impedance and settling behavior can dominate accuracy.
**Usage:** "The ADC code changes with channel order because the source cannot settle before sampling."
**Related:** sample-and-hold, reference voltage, quantization
**Plain:** A converter that samples a continuous voltage and turns it into numbers in fixed steps, relying on a reference voltage. How well the input source settles before sampling can matter most for accuracy.
**Simple:** A thermometer reading rounded to whole degrees, which only reads right if you wait for it to settle.

### DAC (digital-to-analog converter)
**Meaning:** A converter producing analog output from codes with finite resolution, settling and drive limitations. Buffered and unbuffered outputs interact differently with loads.
**Usage:** "The DAC is accurate no-load but sags once the cable capacitance and input load are attached."
**Related:** ADC, settling time, output buffer
**Plain:** A converter that turns numbers into a voltage, with limited steps, settling time and driving strength. Outputs with and without a built-in buffer behave differently when connected to loads.
**Simple:** A dimmer dial with numbered clicks sets the lamp brightness, but dims more when you add extra bulbs.

### Reference voltage
**Meaning:** The scale against which conversion or comparison is measured, so its noise and drift become measurement error. A clean supply does not guarantee a clean reference.
**Usage:** "The ADC noise follows the reference, not the input signal we have been debugging."
**Related:** ADC, PSRR, decoupling
**Plain:** The yardstick a converter or comparator measures against, so any noise or drift in it becomes measurement error. A clean power supply doesn't guarantee a clean reference.
**Simple:** Measuring with a stretchy ruler: every length you read changes as the ruler stretches.

### Quantization noise
**Meaning:** Uncertainty introduced by mapping continuous values to finite digital levels. More nominal bits do not guarantee better effective noise performance.
**Usage:** "The high-resolution ADC is limited by front-end noise rather than quantization."
**Related:** ENOB, ADC, resolution
**Plain:** Small errors from rounding continuous values to a fixed set of steps. More steps on paper don't guarantee better real accuracy.
**Simple:** A ruler marked only in centimeters forces you to round, so 4.3 and 4.6 both become "about 4" or "about 5."

### ENOB (effective number of bits)
**Meaning:** A performance measure reflecting real conversion noise and distortion rather than nominal code width. It is a better comparison for usable resolution.
**Usage:** "The 16-bit converter has much lower ENOB in this noisy layout."
**Related:** quantization noise, SNR, ADC
**Plain:** A measure of how many steps of resolution a converter really delivers once noise and distortion are counted, not just its advertised count. Better for comparing usable precision.
**Simple:** A camera claims 50 megapixels, but blur means its photos only show detail like a 12-megapixel one.

### Aliasing / anti-aliasing
**Meaning:** Out-of-band signal content folding into the sampled band when sampling and filtering are inadequate. Digital filtering after conversion cannot undo it.
**Usage:** "The interference aliases into the measurement band because the analog filter was omitted."
**Related:** RC filter, Nyquist, sampling rate
**Plain:** When sampling is too slow and unfiltered, fast signals disguise themselves as slower ones in the data. Filtering after conversion can't undo it, so an analog filter must come first.
**Simple:** A filmed car wheel seems to spin backward because the camera snaps too slowly to catch each turn.

### PWM (pulse-width modulation)
**Meaning:** Encoding drive or control by duty cycle at a chosen switching frequency, often with real power-stage consequences. Resolution and frequency trade against each other.
**Usage:** "Raise the PWM frequency out of the audible band, then recheck resolution and switching loss."
**Related:** duty cycle, dead time, gate driver
**Plain:** Controlling power or a signal by switching it fully on and off quickly and varying the share of on-time. Finer control and faster switching trade against each other.
**Simple:** Flicking a light switch on and off very fast, keeping it on longer for brighter, shorter for dimmer.

### Dead time
**Meaning:** Deliberate nonoverlap between complementary power switches to prevent shoot-through. Excess or insufficient dead time changes distortion and losses.
**Usage:** "The bridge overheats because both switches conduct during inadequate dead time."
**Related:** PWM, shoot-through, gate driver
**Plain:** A short deliberate gap between turning off one power switch and turning on its partner, so both are never on together. Too much or too little changes distortion and losses.
**Simple:** At a crossing, all lights stay red briefly before the other direction gets green, so cars never collide.

### Shoot-through
**Meaning:** Simultaneous conduction across a power leg creating a supply-current spike rather than useful load drive. It is a hardware-control fault with thermal consequences.
**Usage:** "The firmware update removed the dead time and caused shoot-through on every transition."
**Related:** dead time, PWM, MOSFET
**Plain:** Both switches on one side of a power circuit conduct at once, causing a current spike straight from supply to ground instead of driving the load. It's a control fault that causes heating.
**Simple:** Both traffic lights turn green together and cars crash in the middle instead of getting anywhere.

### Signal integrity
**Meaning:** Preservation of required waveform timing and amplitude through interconnects and loads. Functional bench operation does not prove adequate margin.
**Usage:** "The protocol trace is correct, but signal integrity margin collapses with the long cable attached."
**Related:** eye diagram, reflection, crosstalk
**Plain:** Keeping a signal's timing and voltage good enough as it travels through wires and into loads. Working on the bench doesn't prove there's enough safety room.
**Simple:** A whisper passed down a long hallway still reaches the end, but one more noise and it's lost.

### Reflection
**Meaning:** Signal energy returned by impedance discontinuities, causing overshoot, ringing or steps that can violate timing and stress pins. Source and load termination strategy depends on topology.
**Usage:** "The unterminated stub creates a reflection that looks like an extra clock edge."
**Related:** characteristic impedance, termination, ringing
**Plain:** Part of a signal bounces back where the wire's electrical character changes, causing overshoot, ringing or steps that can break timing. Where to add matching resistors depends on the wiring layout.
**Simple:** Shout into a hallway that ends in a wall, and the echo comes back sounding like a second shout.

### Characteristic impedance
**Meaning:** The transmission-line relationship a propagating signal sees, set by geometry and materials rather than by DC resistance alone. Controlled routing must match the intended interface.
**Usage:** "The pair is routed as two wires, but its differential impedance is not controlled."
**Related:** reflection, controlled impedance, return path
**Plain:** The electrical character a fast signal sees moving along a wire, set by its shape and materials, not just its resistance. Wires must be routed to match what the connection expects.
**Simple:** A wave travels smoothly down a long rope, but splashes back where the rope suddenly gets thicker.

### Crosstalk
**Meaning:** Unwanted coupling between signals through electric or magnetic fields and shared return structures. Quiet-victim timing and spacing both matter.
**Usage:** "The clock crosstalk appears on the reset trace only during another bus transfer."
**Related:** return path, EMI, aggressor/victim
**Plain:** Unwanted leakage of one signal into a nearby wire through electric or magnetic fields and shared return paths. Spacing and when the quiet wire is read both matter.
**Simple:** At a party you hear the next table's conversation bleeding into yours whenever they talk loudly.

### Jitter
**Meaning:** Timing deviation of edges from their ideal positions, reducing sampling and link margin. Packet timestamps and software timing can add to physical jitter.
**Usage:** "The RTOS jitter is irrelevant to the RF eye problem; the clock source itself is unstable."
**Related:** eye diagram, phase noise, timing margin
**Plain:** Signal edges arriving slightly early or late compared to their ideal times, shrinking timing room. Software timing can add to the physical wobble.
**Simple:** A drummer keeps roughly the beat, but each hit lands a little early or late, confusing the dancers.

### EMI/EMC
**Meaning:** EMI is unwanted electromagnetic disturbance; EMC is the ability to function and coexist within emission and immunity requirements. Passing one does not imply passing the other.
**Usage:** "The product meets emissions but fails EMC immunity when the radio transmits beside the sensor lead."
**Related:** radiated emissions, conducted emissions, immunity
**Plain:** EMI is unwanted electromagnetic disturbance; EMC is a product's ability to work properly near others without causing or suffering too much of it. Passing one test doesn't mean passing the other.
**Simple:** A speaker buzzes when a phone rings nearby; a well-built speaker stays quiet and doesn't disturb others either.

### ESD (electrostatic discharge)
**Meaning:** Fast high-voltage discharge stress requiring controlled current paths and clamping. A device can survive yet still reset or latch up from the event.
**Usage:** "The ESD diode protects the pin, but the discharge return path still resets the core."
**Related:** TVS diode, latch-up, immunity
**Plain:** A sudden static zap needs a controlled path and a clamp to stay safe. A device may survive the zap but still restart or get stuck.
**Simple:** You touch a doorknob after shuffling on carpet and feel a zap; a nearby game console restarts.

### TVS diode
**Meaning:** A transient clamp selected for working voltage, surge handling and capacitance suited to the protected line. Placement determines how much energy reaches the victim.
**Usage:** "The TVS is electrically correct but placed after the stubborn stub, so clamping happens too late."
**Related:** ESD, clamping voltage, signal integrity
**Plain:** A protective part that clamps brief voltage spikes, chosen for normal working voltage, surge size and how little it affects the signal. Its placement decides how much of the spike reaches what it protects.
**Simple:** A goalkeeper stopping shots works only if standing in front of the goal, not halfway down the field.

### Thermal resistance / junction temperature
**Meaning:** Thermal resistance links dissipation and temperature rise along a heat path; junction temperature is the resulting critical die condition. Case or ambient readings are not substitutes.
**Usage:** "The package feels cool, but the calculated junction temperature exceeds the limit in the sealed enclosure."
**Related:** derating, thermal throttling, power
**Plain:** Thermal resistance says how much hotter a part gets for each bit of heat it gives off along its cooling path. Junction temperature is the resulting heat inside the chip itself, which an outside reading can't replace.
**Simple:** A mug feels only warm on the outside, yet the tea inside is still scalding.

### Thermal throttling
**Meaning:** Deliberate performance reduction to limit temperature, changing timing and throughput under sustained load. A fast benchmark can hide its effect.
**Usage:** "The update times out only after thermal throttling slows the verify pass."
**Related:** junction temperature, sustained performance, watchdog
**Plain:** A chip deliberately slows itself down when it gets too hot, so tasks take longer under long, heavy work. A quick speed test may finish before the slowdown ever starts.
**Simple:** A phone game runs smoothly for five minutes, then gets choppy as the phone heats up and slows itself down.

### QFP (quad flat package)
**Meaning:** A gull-wing leaded package whose accessible pins support inspection and hand rework. Lead pitch and exposed thermal features vary by part.
**Usage:** "Use the QFP variant for the prototype so the debug pins can be probed easily."
**Related:** QFN, BGA, pitch
**Plain:** A chip housing with thin metal legs bent outward along all four sides. Because the legs are visible and reachable, people can inspect them and solder or fix them by hand; leg spacing varies by part.
**Simple:** A square chip has thin legs sticking out of all four sides, so you can touch each leg with a probe.

### QFN (quad flat no-leads)
**Meaning:** A compact package with bottom-side pads and often an exposed thermal pad, making joints less directly visible. Thermal and electrical connections can share the same assembly risk.
**Usage:** "The QFN grounds through its exposed pad, so an unsoldered pad affects function as well as heat."
**Related:** thermal pad, X-ray inspection, QFP
**Plain:** A small chip housing with flat contacts underneath instead of legs, often with a large pad in the middle for heat. Its solder joints are hard to see, and one bad joint can hurt both heat and function.
**Simple:** A coaster glued flat to a table: you can't see whether the glue underneath actually stuck.

### BGA (ball grid array)
**Meaning:** A package using an underside solder-ball array, enabling dense connections but hiding many joints from direct probing. Rework and inspection need suitable processes.
**Usage:** "The BGA boot failure needs boundary scan because the relevant signals are not probe-accessible."
**Related:** X-ray inspection, JTAG, escape routing
**Plain:** A chip housing with a grid of tiny solder balls underneath, fitting many connections into a small area. Most joints are hidden, so checking or fixing them needs special equipment and methods.
**Simple:** A waffle placed face down on a plate: every square touches, but you can't see or poke any of them.

### SOIC / TSSOP
**Meaning:** Small-outline leaded packages commonly used for accessible low- to medium-pin-count components. Similar function does not guarantee compatible footprint or pinout.
**Usage:** "The replacement fits the SOIC footprint but has a different thermal and pinout specification."
**Related:** QFP, footprint, package variant
**Plain:** Families of small chip housings with legs along two sides, common for parts with a modest number of connections. Two parts doing the same job may still differ in size or pin order.
**Simple:** Two phone chargers look alike, but one plug's prongs are swapped, so it won't work in the other's socket.

### 0402 / 0603 passive package
**Meaning:** Imperial size designations for small passive components, affecting assembly, voltage/power capability and rework practicality. Smaller is not automatically better for every design constraint.
**Usage:** "The 0402 capacitor fits, but its derated capacitance at bias is not what the schematic value suggests."
**Related:** footprint, DC bias, reflow
**Plain:** Size codes for tiny basic parts like resistors and capacitors. The size affects how easily they are placed and fixed, and how much voltage or power they handle, so smallest isn't always best.
**Simple:** A tiny sticker fits the spot perfectly, but it's too small to peel off and move when you make a mistake.

### Footprint / land pattern
**Meaning:** The board geometry implementing a package's electrical and mechanical connection requirements. A matching package name alone does not validate it.
**Usage:** "The part number is right, but the footprint swaps two pads and keeps the peripheral from responding."
**Related:** package, pin one, PCB
**Plain:** The exact pattern of metal pads and outlines on a circuit board where a part gets soldered. Having the right part name doesn't prove the pads are arranged correctly.
**Simple:** A puzzle piece has the right picture, but its slot is cut mirror-image, so the piece doesn't fit.

### Net / netlist
**Meaning:** A named electrical connection set and its representation linking components, independent of how neat the schematic looks. Connectivity errors survive visual inspection.
**Usage:** "The labels look identical, but the netlist shows the reset net never reaches the supervisor."
**Related:** schematic, ERC, PCB
**Plain:** A net is one named set of points that are electrically joined; the netlist is the full list of these connections. A drawing can look tidy while a connection is actually missing.
**Simple:** A subway map looks neat, but one station isn't actually linked to any line.

### Schematic / ERC
**Meaning:** The schematic captures intended connectivity and design intent; electrical rule checking flags only configured classes of mistakes. It cannot prove functional correctness.
**Usage:** "ERC passes because the output conflict uses generic pins, not because contention is impossible."
**Related:** netlist, bus contention, design review
**Plain:** A schematic is the drawing of how parts should connect. An electrical rule check scans it for certain known kinds of mistakes, but passing doesn't prove the circuit will work as intended.
**Simple:** A spell checker finds no errors in your essay, yet a sentence still says the opposite of what you meant.

### PCB stackup
**Meaning:** The layer and dielectric construction defining routing, reference planes, impedance and mechanical behavior. Changing it can invalidate signal and EMC assumptions.
**Usage:** "The cheaper stackup moved the reference plane and broke the return path under the high-speed pair."
**Related:** controlled impedance, return path, layer transition
**Plain:** The order and material of the stacked layers that make up a circuit board. It decides where wires can run and how signals behave, so changing it can break earlier signal assumptions.
**Simple:** A city rebuilds its road layers more cheaply, so the delivery routes planned earlier no longer work.

### Via / microvia
**Meaning:** Plated connections between board layers, contributing discontinuity, inductance and thermal or current paths. They are designed features, not free zero-impedance points.
**Usage:** "The decoupling via inductance defeats the capacitor before the clock edge is finished."
**Related:** return path, thermal via, stackup
**Plain:** Small metal-lined holes that connect wiring on different layers of a circuit board. Each one slightly affects the signal, current and heat passing through, so it isn't a perfect free connection.
**Simple:** An elevator links floors of a building, but every trip adds a short wait and limits how many people pass.

### Test point
**Meaning:** A deliberate accessible probing feature tied to a meaningful net, with electrical consequences of its own. A stub created to help debug can hurt the signal being measured.
**Usage:** "Remove the long test-point stub from the production variant; it rings at the interface edge rate."
**Related:** probe access, signal integrity, DFT
**Plain:** A spot deliberately added to a circuit board so a probe can touch an important connection. The extra metal itself can disturb the signal being measured.
**Simple:** Adding a peephole to a door lets you look in, but now a draft leaks through it.

### DFM/DFT/DFA
**Meaning:** Design for manufacture, test and assembly respectively: making the board producible, observable and buildable at scale. These concerns should shape the design before layout is frozen.
**Usage:** "DFT adds access to the boot straps so the test station can recover a bad flash."
**Related:** test point, fixture, production test
**Plain:** Designing a board so it can be made, tested and assembled easily in large numbers. These needs should guide the design before the layout is finalized.
**Simple:** A toy is designed with snap-together parts and a test button so a factory can build and check thousands quickly.

### Fiducial
**Meaning:** A vision reference used by assembly equipment for board alignment, not an electrical test feature. Its placement and clear surroundings affect manufacturing quality.
**Usage:** "The panel lacks usable fiducials, so placement accuracy varies across the array."
**Related:** DFM, PCB panel, assembly
**Plain:** A printed mark on a circuit board that assembly machines' cameras use to line the board up. It's for positioning, not for electrical testing, and needs clear space around it.
**Simple:** Crosshair marks on a sheet of stickers help the cutting machine line up each cut.

### Soldermask / silkscreen
**Meaning:** Mask protects and defines solderable openings, while silkscreen provides human-readable identification. Neither establishes electrical connectivity by itself.
**Usage:** "The silkscreen pin-one mark is wrong and the mask opening shifts the exposed test pad."
**Related:** footprint, assembly, PCB
**Plain:** Soldermask is the protective coating that leaves only the solder spots open; silkscreen is the printed labels people read. Neither one makes an electrical connection.
**Simple:** A stencil decides where paint goes and printed labels say what each spot is, but neither one carries power.

### Net tie / star ground
**Meaning:** Deliberate connection strategies for domains or reference points whose return-current behavior matters. A schematic star label alone does not control physical current flow.
**Usage:** "The star ground exists on the schematic, but the layout bypasses it through the mounting connection."
**Related:** ground reference, return path, net
**Plain:** Planned ways to join separate ground areas (the shared path electricity returns along) at chosen points, so returning current flows where intended. A label on the drawing doesn't control the real board.
**Simple:** A map shows all roads meeting at one roundabout, but drivers cut through a parking lot instead.

### LED (light-emitting diode, current-limiting resistor)
**Meaning:** A diode that emits light when forward current flows through it. Because its current rises steeply with voltage, it is driven through a series resistor sized as (supply voltage minus forward voltage) divided by the target current.
**Usage:** "With 3.3 V, a 2 V red LED and 10 mA, use roughly a 130-ohm resistor."
**Related:** resistor, Ohm's law, GPIO, PWM
**Plain:** LED (light-emitting diode) is a small light that glows when electricity flows through it one way. A resistor is put in line to stop too much current burning it out.
**Simple:** Like a garden hose with a narrow nozzle: the nozzle limits the flow so the delicate sprinkler doesn't burst.

### multimeter (DMM)
**Meaning:** A handheld test instrument that measures voltage, current and resistance, usually also continuity and diode drop. Voltage is measured in parallel, current in series through the meter.
**Usage:** "Check the 3.3 V rail with the multimeter before you plug in the board."
**Related:** Ohm's law, oscilloscope, voltage, continuity test
**Plain:** A handheld tool with probes that measures electrical things like voltage, current and resistance, and can beep to show two points are connected.
**Simple:** Like a thermometer for electricity: touch the probes to a battery and it tells you how charged it is.

### Ohm's law (V = I × R)
**Meaning:** The relationship between voltage, current and resistance in a resistive element: voltage equals current times resistance. Used constantly to size resistors, estimate currents and check power dissipation.
**Usage:** "By Ohm's law, 5 V across 1 kilo-ohm gives 5 mA."
**Related:** resistor, voltage divider, current, power dissipation
**Plain:** A basic rule of electricity: push (voltage) equals flow (current) times how hard it is for electricity to get through (resistance).
**Simple:** Like water in a pipe: more pressure or a wider pipe means more water flows.

### PCB (printed circuit board)
**Meaning:** A rigid or flexible board of insulating material with copper traces, pads and vias that mechanically holds electronic components and connects them electrically. Designed as a schematic and layout, then fabricated and assembled.
**Usage:** "The rev B PCB fixes the swapped TX and RX traces on the debug header."
**Related:** PCB stackup, schematic, soldering, trace
**Plain:** PCB (printed circuit board) is the flat board inside electronics that holds the parts and has thin copper lines connecting them, instead of loose wires.
**Simple:** Like a city road map printed in copper, with each building a chip and roads carrying electricity between them.

### resistor
**Meaning:** A passive component that opposes current flow by a fixed amount, measured in ohms. Used to limit current, divide voltages, set bias points and pull signal lines to a defined level; its power rating limits how much heat it can handle.
**Usage:** "Put a 10 k resistor from the reset pin to 3.3 V so it doesn't float."
**Related:** Ohm's law, voltage divider, pull-up resistor, LED
**Plain:** A small electronic part that slows down the flow of electricity by a set amount, used to protect other parts or set voltage levels.
**Simple:** Like a narrow section in a water pipe that limits how much water can rush through.

### transistor (MOSFET, BJT)
**Meaning:** A semiconductor device in which a small signal controls a larger current, used as a switch or amplifier. A BJT is current-controlled via its base; a MOSFET is voltage-controlled via its gate and is common for switching loads from logic pins.
**Usage:** "A GPIO can't drive the motor directly, so switch it through a logic-level MOSFET."
**Related:** GPIO, logic gate, flyback diode, amplifier
**Plain:** A tiny electronic part that works as a switch or amplifier, where a small signal controls a much bigger flow of electricity.
**Simple:** Like a tap where a light touch on the handle controls a powerful flow of water.

### voltage divider
**Meaning:** Two resistors in series across a voltage, with the output taken from the middle node, giving Vout = Vin × R2 / (R1 + R2). Used to scale voltages for an ADC or set reference levels, but not to power loads.
**Usage:** "Use a voltage divider to bring the 12 V battery down into the ADC's 3.3 V range."
**Related:** resistor, Ohm's law, ADC, reference voltage
**Plain:** Two resistors connected in a line that produce a smaller, fixed fraction of a voltage at the point between them.
**Simple:** Like pouring a jug into two cups in a set ratio so one cup always gets exactly a third.

### battery (Li-ion, coin cell)
**Meaning:** A device's energy store, characterized by capacity, voltage curve, internal resistance and peak current. Li-ion cells need protected charging and temperature limits; coin cells hold little energy and sag under pulse loads such as radio bursts.
**Usage:** "The coin cell can't source the radio's 15 mA burst; add a bulk capacitor."
**Related:** Energy vs power, Brownout, power profiling (current measurement), USB Power Delivery (USB-C PD)
**Plain:** The stored energy that powers a portable device. Different types differ in how much they hold, how fast they can deliver it and how they must be charged.
**Simple:** A watch battery runs a clock for years but can't light a torch brightly even for a minute.

### bench power supply (current limit)
**Meaning:** An adjustable lab supply with set voltage and current limit; when the load tries to draw more, it switches to constant current. Setting a low limit during bring-up protects boards from shorts and shows the current draw.
**Usage:** "Power the new board at 100 mA limit; if it hits the limit immediately, there's a short."
**Related:** board bring-up (hardware bring-up), Current, power profiling (current measurement)
**Plain:** A lab power box where you set the voltage and a maximum current, so a faulty board can't draw too much and burn.
**Simple:** Like a tap with a flow limiter: a burst pipe only leaks a trickle instead of flooding the room.

### breadboard (solderless breadboard)
**Meaning:** A reusable prototyping board with spring contacts in connected rows, letting components and wires be plugged in without soldering. Its stray capacitance and loose contacts make it poor for high-speed or high-current circuits.
**Usage:** "It works on the breadboard but the 20 MHz SPI is flaky; wait for the PCB."
**Related:** PCB (printed circuit board), Arduino, soldering (reflow, rework)
**Plain:** A plastic board full of holes where you push electronic parts and wires together to test a circuit without soldering.
**Simple:** Like building with toy bricks before gluing anything: easy to change, not meant to be permanent.

### crystal oscillator (HSE, LSE)
**Meaning:** A quartz crystal resonator, with load capacitors, giving a precise clock; on MCUs the high-speed external (HSE) drives the system clock and the low-speed 32.768 kHz (LSE) drives the RTC. Wrong load capacitance shifts frequency or prevents start-up.
**Usage:** "UART baud is off by 2 percent because we're on the internal RC, not the HSE crystal."
**Related:** prescaler (clock divider), RTC (real-time clock), Capacitor
**Plain:** A tiny part with a vibrating quartz crystal that keeps a chip's timing accurate.
**Simple:** The same reason a quartz wristwatch keeps good time: the crystal vibrates at a very steady rate.

### diode (flyback diode, Zener)
**Meaning:** A component that conducts current mainly in one direction. Flyback diodes across relays and motors absorb the voltage spike when current is switched off; Zener diodes conduct in reverse at a set voltage for clamping or simple references.
**Usage:** "The MOSFET died because the relay coil has no flyback diode."
**Related:** LED (light-emitting diode, current-limiting resistor), TVS diode, inductor (ferrite bead)
**Plain:** An electronic part that lets electricity flow one way only. Some kinds protect circuits from sudden voltage spikes.
**Simple:** Like a one-way valve in a pipe that lets water through forward but blocks it coming back.

### FIR / IIR filter (digital filter)
**Meaning:** Digital filters for sampled signals: FIR filters use only current and past inputs, are always stable and can have linear phase; IIR filters also feed back past outputs, achieving sharp responses with fewer coefficients but risking instability and phase distortion.
**Usage:** "Use a short IIR low-pass on the sensor; an FIR with that cutoff needs 200 taps."
**Related:** Nyquist frequency (sampling theorem), ADC (analog-to-digital converter), Moving Average Filter
**Plain:** Calculations that clean up a measured signal, for example removing noise, either from recent inputs only or also reusing their own earlier results.
**Simple:** Like smoothing a shaky hand-drawn line by averaging nearby points.

### Gerber files
**Meaning:** The standard file format describing each PCB layer's copper, solder mask, silkscreen and outline for fabrication, usually sent with drill files. Reviewing them in a viewer catches export errors before ordering boards.
**Usage:** "Check the Gerbers in a viewer; the board outline layer didn't export."
**Related:** PCB (printed circuit board), Soldermask / silkscreen, BOM (bill of materials)
**Plain:** The set of files you send to a factory to make a circuit board, describing each layer of the board.
**Simple:** Like the printing plates for each colour of a poster, given to the print shop.

### inductor (ferrite bead)
**Meaning:** A component storing energy in a magnetic field and opposing changes in current, used in switching regulators and filters. A ferrite bead is a lossy inductor that turns high-frequency noise into heat on power and signal lines.
**Usage:** "Add a ferrite bead on the analog supply to keep switching noise out of the ADC."
**Related:** voltage regulator (linear vs switching), Capacitor, Decoupling capacitor (bypass)
**Plain:** A coil-like part that resists sudden changes in electricity. Small bead versions soak up electrical noise.
**Simple:** Like a heavy flywheel that resists speeding up or slowing down suddenly.

### Kirchhoff's laws (KCL, KVL)
**Meaning:** Two circuit laws: currents entering a node sum to zero (KCL), and voltages around any closed loop sum to zero (KVL). They underpin circuit analysis, from voltage dividers to debugging unexpected current paths.
**Usage:** "By KCL that extra 3 mA has to go somewhere; the leak is through the ESD diode."
**Related:** Voltage (potential difference), Current, Ohm's law (V = I × R)
**Plain:** Two basic rules of electricity: the current flowing into a point equals what flows out, and voltage gains and drops around any loop cancel out.
**Simple:** Water flowing into a pipe junction must all flow out; going around a loop of hills, you end at the same height.

### logic level (3.3 V vs 5 V)
**Meaning:** The voltage thresholds that define a digital high and low for a chip family, such as 3.3 V or 1.8 V CMOS. Connecting mismatched levels can misread signals or damage inputs unless pins are tolerant or levels are shifted.
**Usage:** "The sensor is 5 V logic and the MCU pins aren't 5 V tolerant, so add a level shifter."
**Related:** Level shifting, GPIO (general-purpose input/output), Absolute maximum ratings
**Plain:** The voltage a chip treats as 'on' or 'off'. Chips using different voltages can misunderstand or damage each other if connected directly.
**Simple:** Like two people with different hearing ranges: shout too loud and it hurts, whisper too quietly and nothing is heard.

### multiplexer (mux, analog switch)
**Meaning:** A circuit that connects one of several inputs to a single output based on select lines; analog switches pass analog signals, digital muxes route logic. Used to share an ADC or bus among many sensors.
**Usage:** "Put the eight thermistors behind an analog mux and read them on one ADC channel."
**Related:** ADC (analog-to-digital converter), GPIO (general-purpose input/output), shift register (74HC595)
**Plain:** A switch chip that picks one of several signals and passes it through, so many sensors can share one input.
**Simple:** Like a TV input button that picks which device's picture you see.

### Nyquist frequency (sampling theorem)
**Meaning:** Half the sampling rate; the sampling theorem says signals must contain no energy above it to be captured without aliasing. In practice designers sample well above twice the highest frequency and add an anti-aliasing filter.
**Usage:** "At 1 kHz sampling the Nyquist frequency is 500 Hz, so that 800 Hz vibration aliases to 200 Hz."
**Related:** aliasing (spectral aliasing), ADC (analog-to-digital converter), FIR / IIR filter (digital filter)
**Plain:** To measure a signal correctly, you must take samples more than twice as fast as its fastest change; otherwise you see false patterns.
**Simple:** Like filming a spinning wheel too slowly so it looks like it's turning backwards.

### op-amp (operational amplifier)
**Meaning:** A high-gain differential amplifier used with feedback resistors and capacitors to build amplifiers, buffers, filters and comparators. Its behavior depends on supply range, bandwidth, input offset and whether it is rail-to-rail.
**Usage:** "Buffer the sensor with an op-amp so the ADC doesn't load it down."
**Related:** ADC (analog-to-digital converter), comparator (analog comparator), FIR / IIR filter (digital filter)
**Plain:** A basic electronic building block that amplifies the difference between two signals, used to boost or clean sensor signals.
**Simple:** Like a microphone amplifier making a faint voice loud enough for the speakers.

### optocoupler (galvanic isolation)
**Meaning:** A component that passes a signal using light from an LED to a photodetector, with no electrical connection between sides. This galvanic isolation protects low-voltage logic from mains or noisy grounds; digital isolators do the same with capacitive or magnetic coupling.
**Usage:** "The mains-side zero-cross detector goes through an optocoupler so the MCU never touches line voltage."
**Related:** ground loop, LED (light-emitting diode, current-limiting resistor), Safety isolation
**Plain:** A part that sends a signal across a gap using light, so two circuits can talk without being electrically connected.
**Simple:** Like signalling with a torch across a river instead of stretching a wire over it.

### shift register (74HC595)
**Meaning:** A chip that clocks bits in serially and presents them in parallel, or the reverse, letting a few GPIO pins drive or read many signals. Several can be chained, as with the common 74HC595 output expander.
**Usage:** "Drive the 24 LEDs from three chained 74HC595s using three pins."
**Related:** GPIO (general-purpose input/output), SPI (serial peripheral interface), multiplexer (mux, analog switch)
**Plain:** A chip that takes data one bit at a time and sets many outputs at once, so a few wires can control lots of lights or switches.
**Simple:** Like loading train cars one by one through a single gate, then sending them all out side by side.

### soldering (reflow, rework)
**Meaning:** Joining components to a PCB with molten solder: reflow melts paste on pads in an oven for SMD assembly, hand soldering suits through-hole and fixes, and rework replaces parts with hot air or irons. Bad joints cause intermittent faults.
**Usage:** "The intermittent reset was a cold solder joint on the crystal; reflow it."
**Related:** PCB (printed circuit board), through-hole vs SMD (surface mount), breadboard
**Plain:** Fixing electronic parts onto a board by melting a metal that sets hard and conducts electricity.
**Simple:** Like using hot glue to fix parts, except the glue is metal and also carries electricity.

### through-hole vs SMD (surface-mount device)
**Meaning:** Two component mounting styles: through-hole parts have leads inserted through drilled holes, strong and easy to hand-solder; surface-mount parts sit on pads, are smaller, cheaper to assemble by machine and dominate modern boards.
**Usage:** "Keep the connectors through-hole for strength; everything else is SMD."
**Related:** soldering (reflow, rework), PCB (printed circuit board), breadboard
**Plain:** Two ways to attach parts to a circuit board: pushing their legs through holes, or sitting tiny parts flat on its surface.
**Simple:** Like nailing a picture through the wall versus sticking it on with tape.

### voltage regulator (linear vs switching)
**Meaning:** A circuit that holds an output voltage steady despite input and load changes. Linear regulators such as LDOs are simple and quiet but waste the voltage difference as heat; switching regulators are efficient but add ripple and EMI.
**Usage:** "Dropping 12 V to 3.3 V at 500 mA needs a buck regulator; a linear part would cook."
**Related:** LDO (low-dropout regulator), inductor (ferrite bead), PDN (power delivery network)
**Plain:** A part that keeps a device's supply voltage steady, either simply by burning off the extra as heat or more efficiently by switching rapidly.
**Simple:** Like a tap that always gives the same gentle flow, whether the water pressure behind it is high or low.

### comparator (analog comparator)
**Meaning:** A circuit, standalone or built into an MCU, whose output switches depending on which of two input voltages is higher. Hysteresis is added to avoid chatter near the threshold; it can wake the MCU without running the ADC.
**Usage:** "Use the internal comparator on the battery voltage to wake the MCU when it drops below 3.0 V."
**Related:** op-amp (operational amplifier), ADC (analog-to-digital converter), hysteresis
**Plain:** A part that compares two voltages and outputs a simple yes or no for which one is higher.
**Simple:** Like a thermostat that only cares whether the room is above or below the set temperature.

### energy harvesting
**Meaning:** Powering a device from ambient sources such as light, vibration, heat differences or radio waves, usually storing the trickle in a capacitor or small battery. It requires extremely low average power and careful duty cycling.
**Usage:** "The solar cell harvests 50 microwatts indoors, so the sensor can only report every ten minutes."
**Related:** duty cycling (radio duty cycle), battery (Li-ion, coin cell), Low-power sleep modes
**Plain:** Powering a small device from energy already around it, like room light or vibration, instead of a battery that needs replacing.
**Simple:** Like a solar garden light that charges by day and glows at night with no wires.

### ground loop
**Meaning:** An unintended current path formed when two devices are connected through more than one ground route, so differing ground potentials push current through signal references. It shows up as hum, noise or corrupted communication.
**Usage:** "The noise disappears when the laptop runs on battery, so it's a ground loop through the USB cable."
**Related:** optocoupler (galvanic isolation), Voltage (potential difference), ground plane
**Plain:** Unwanted electrical noise caused when connected devices share ground through several paths at slightly different voltages.
**Simple:** Like the hum you hear when an amplifier and computer are plugged into different sockets and connected together.

### USB Power Delivery (USB-C PD)
**Meaning:** A protocol on the USB-C configuration channel letting source and sink negotiate voltage and current beyond the 5 V default, up to 48 V and 240 W in extended power range. A device needs a PD controller or sink chip to request higher power.
**Usage:** "The board only gets 5 V because nothing on it negotiates PD; add a sink controller for 20 V."
**Related:** battery (Li-ion, coin cell), voltage regulator (linear vs switching), USB device/host/OTG
**Plain:** A system where a USB-C charger and device agree on how much power to send, so larger devices like laptops can charge over USB.
**Simple:** Like a waiter asking how hungry you are before deciding the portion size.

### capacitor (farad, capacitance)
**Meaning:** A component that stores charge between two conductors and resists sudden voltage changes. It is used for smoothing, timing and coupling; electrolytic types are polarized, and ceramic types lose capacitance as DC voltage rises.
**Usage:** "The 10 uF ceramic is closer to 4 uF at that voltage, so add another capacitor."
**Related:** Decoupling capacitor, RC filter, Bulk capacitance, ESR/ESL
**Plain:** A part that stores a little electricity and releases it quickly. It helps keep the supply steady.
**Simple:** A water tank on the roof that keeps the shower running evenly when the mains pressure dips.

### AC vs DC (alternating current, direct current)
**Meaning:** Direct current flows in one direction, as from a battery, while alternating current reverses periodically, as in mains power. Electronics run on DC, so mains devices contain a converter that rectifies and regulates the supply.
**Usage:** "That adapter outputs AC, so the board needs a rectifier or a different supply."
**Related:** Voltage, bridge rectifier, voltage regulator, transformer
**Plain:** Battery electricity always flows one way. Wall socket electricity changes direction many times a second.
**Simple:** A river flows one way; a saw blade moves back and forth. Both can get work done.

### series vs parallel circuit
**Meaning:** In series, components share one path, so the same current flows through each and the voltage divides. In parallel, they share the same voltage and the current splits; resistances add in series, capacitances add in parallel.
**Usage:** "Put the two cells in series for more voltage, in parallel for more runtime."
**Related:** Kirchhoff's laws, voltage divider, battery, resistor
**Plain:** Parts can be connected one after another or side by side. This changes how voltage and current are shared.
**Simple:** One checkout queue passing every till in turn, versus several tills open side by side.

### short circuit vs open circuit
**Meaning:** A short circuit is an unintended low-resistance path that lets excessive current flow. An open circuit is a broken path in which no current flows; a multimeter's continuity test helps find both with the power off.
**Usage:** "The rail reads two ohms to ground, there's a short circuit under that chip."
**Related:** multimeter, fuse, Current, soldering
**Plain:** In a short circuit, electricity takes a dangerous shortcut. In an open circuit, the path is broken and nothing flows.
**Simple:** A burst pipe versus a closed valve: far too much water, or none at all.

### fuse (polyfuse, resettable PTC fuse)
**Meaning:** A protective part that interrupts the circuit when current stays too high. A classic fuse melts and must be replaced, while a polyfuse rises sharply in resistance and recovers after cooling; both react too slowly to protect most chips.
**Usage:** "Put a polyfuse on the USB input so a shorted cable can't cook the board."
**Related:** short circuit vs open circuit, Inrush current, TVS diode, eFuse
**Plain:** A part that cuts the electricity when too much flows, so nothing overheats or burns.
**Simple:** The safety binding on a ski that lets go before your leg breaks.

### relay (electromechanical relay, solid-state relay)
**Meaning:** An electrically controlled switch that lets a low-power signal switch a separate, larger load. Mechanical relays use a coil and contacts, need a flyback diode and wear out; solid-state relays are silent but leak slightly and get warm.
**Usage:** "Never drive the relay coil straight from a GPIO, use a transistor and a flyback diode."
**Related:** optocoupler, diode, transistor, low-side switch
**Plain:** A switch that is flipped by a small electrical signal. It lets a tiny chip turn a big lamp on and off.
**Simple:** A light finger on the elevator button moves a cabin that weighs tons.

### low-side switch (high-side switch, load switch)
**Meaning:** A transistor that turns a load on or off. A low-side switch sits between load and ground and is easy to drive from logic; a high-side switch sits between supply and load, keeping the load's ground connected.
**Usage:** "Use a high-side switch for the sensor, otherwise it back-powers through the data lines."
**Related:** transistor, logic level, Back-powering, gate driver
**Plain:** An electronic switch placed either before or after the device it controls. The position affects safety and wiring.
**Simple:** You can stop a garden hose at the tap or by blocking the nozzle end.

### gate driver
**Meaning:** A chip that supplies the short, strong current pulses needed to switch power MOSFETs or IGBTs quickly. Without enough drive current, the transistors linger half-on and overheat; many drivers also add dead time and high-side supply.
**Usage:** "The FETs run hot because the GPIO is too weak, add a gate driver."
**Related:** transistor, Dead time, H-Bridge, IGBT
**Plain:** A helper chip that pushes big electronic switches on and off fast enough so they don't overheat.
**Simple:** A stagehand yanking the heavy curtain open in one pull instead of inch by inch.

### IGBT (insulated-gate bipolar transistor)
**Meaning:** A power transistor with a voltage-controlled gate that handles high voltages and currents, used in motor drives, inverters and induction cookers. It switches more slowly than MOSFETs, and silicon carbide MOSFETs increasingly replace it.
**Usage:** "At 800 volts and that current we compare IGBT modules with SiC."
**Related:** transistor, gate driver, Servo Drive, H-Bridge
**Plain:** A heavy-duty electronic switch for strong motors and high voltages.
**Simple:** A lock gate on a canal: slower than a door, but it holds back a whole river.

### bridge rectifier (full-wave rectifier)
**Meaning:** Four diodes arranged so that current leaves in one direction whichever way the input swings, turning AC into pulsing DC. A capacitor then smooths the ripple, and two diode drops are lost along the way.
**Usage:** "After the bridge rectifier there's still ripple, make the bulk capacitor bigger."
**Related:** AC vs DC, diode, Bulk capacitance, transformer
**Plain:** Four one-way valves for electricity. They turn back-and-forth current into current that flows one way.
**Simple:** A ratchet screwdriver: your hand twists both ways, the screw turns only one.

### transformer (isolation transformer)
**Meaning:** Two or more coils coupled by a magnetic field that convert AC voltage by their turns ratio and can isolate the two sides electrically. It does not pass steady DC, so switching supplies chop DC into fast pulses first.
**Usage:** "The flyback transformer gives us both the 5 V rail and the mains isolation."
**Related:** AC vs DC, inductor, optocoupler, DC-DC converter
**Plain:** Two coils that pass energy to each other without touching. They can raise or lower the voltage.
**Simple:** Bicycle gears: the chain wheel sizes trade speed against force.

### 555 timer
**Meaning:** A classic chip that generates delays or a steady square wave using a few resistors and capacitors. It is still a favorite in teaching and simple circuits, although a small microcontroller now does the same with better accuracy.
**Usage:** "You don't need firmware for a blinker, a 555 timer does it."
**Related:** RC filter, comparator, hardware timer, duty cycle
**Plain:** A simple, decades-old chip that makes things blink, beep or wait. No programming is needed.
**Simple:** A metronome: wind it up, set the speed, and it ticks by itself.

### duty cycle (on-time ratio)
**Meaning:** The share of each period in which a signal is on, given in percent. With PWM it sets the average power, so 25% duty at 12 V behaves like roughly 3 V for a load that is slow enough to average it.
**Usage:** "Cap the fan at 80% duty cycle, it's too loud above that."
**Related:** PWM, prescaler, Motor Driver, LED
**Plain:** How much of the time something is switched on. Half on and half off means 50 percent.
**Simple:** Pedaling for one minute and coasting for three still keeps the bike rolling, just more slowly.

### active-low signal (nRESET, CS#)
**Meaning:** A signal that counts as asserted when it is at the low voltage level. Names carry a bar, an n prefix or a # suffix, and overlooking it inverts the logic, for example by holding a chip in reset forever.
**Usage:** "Reset is active-low, so driving it to zero keeps the chip off."
**Related:** logic level, Chip select, Pull-up resistor, Open drain
**Plain:** A signal that means "yes" when the voltage is low, not high. It is easy to get backwards.
**Simple:** A fridge light switch: pressing it in turns the light off, letting go turns it on.

### quiescent current (Iq, standby current)
**Meaning:** The current a regulator or chip draws just to stay powered, with no load. In battery devices that sleep most of the time it can dominate total consumption, more than the active bursts.
**Usage:** "The LDO's quiescent current alone empties the coin cell in four months."
**Related:** LDO, Low-power sleep modes, power profiling, battery
**Plain:** The small amount of electricity a part uses while doing nothing. Over months it can drain a battery.
**Simple:** A dripping tap that wastes more in a year than one bath.

### current sensing (shunt resistor, current-sense amplifier)
**Meaning:** Measuring current through the tiny voltage drop across a very low resistance, usually with a dedicated amplifier. A larger shunt gives a clearer signal but wastes more power; Hall sensors are a contactless alternative.
**Usage:** "Raise the current-sense gain, the shunt only gives us two millivolts at idle."
**Related:** Ohm's law, op-amp, Current Loop, power profiling
**Plain:** Measuring how much electricity flows by watching the tiny effect it has on a very small resistor.
**Simple:** Guessing a river's flow from how much the water rises behind a low stone sill.

### snubber (RC snubber)
**Meaning:** A small circuit, often a resistor and capacitor in series, placed across a switch or coil to damp voltage spikes and ringing. It reduces interference and stress on the switch but turns some energy into heat.
**Usage:** "There's 40 volts of ringing on the switch node, try an RC snubber."
**Related:** EMI/EMC, diode, DC-DC converter, inductor
**Plain:** A small add-on that calms the voltage spikes that occur when something is switched off suddenly.
**Simple:** The soft-close damper that stops a kitchen drawer from slamming.

### reverse polarity protection
**Meaning:** A circuit that prevents damage when power is connected the wrong way round. A series diode is simple but wastes voltage, so many designs use a P-channel MOSFET as a nearly lossless one-way switch.
**Usage:** "Someone will plug that battery in backwards, so add reverse polarity protection."
**Related:** diode, transistor, fuse, Dropout voltage
**Plain:** A safeguard so nothing breaks if plus and minus are swapped by mistake.
**Simple:** A plug shaped so that it only fits the socket one way.

### battery capacity and C-rate (mAh)
**Meaning:** Capacity in milliamp-hours says how much charge a cell holds; the C-rate relates current to that capacity, so 1C empties a 2000 mAh cell in about an hour at 2 A. Usable capacity shrinks at high current and low temperature.
**Usage:** "That's a 5C load on a small cell, no wonder the voltage collapses."
**Related:** battery, battery fuel gauge, Current, Energy vs power
**Plain:** One number says how much a battery holds. The other says how fast it is being emptied or charged.
**Simple:** The size of a water bottle versus how hard you squeeze it.

### CC/CV charging (constant current, constant voltage)
**Meaning:** The standard way to charge lithium-ion cells: a fixed current until the voltage limit is reached, commonly 4.2 V per cell, then a fixed voltage while the current tapers off. Exceeding the limit damages the cell and can cause fire.
**Usage:** "The last 20% takes ages because the charger is in the constant voltage phase."
**Related:** battery, battery management system, battery fuel gauge, USB Power Delivery
**Plain:** Lithium batteries are charged fast at first and then gently until full. Overdoing it is dangerous.
**Simple:** Pouring a beer: quickly at first, then slowly near the rim so it doesn't spill.

### battery fuel gauge (coulomb counter)
**Meaning:** A chip or algorithm that estimates a battery's remaining charge by counting current in and out, usually corrected by a voltage model. Reading voltage alone is misleading because lithium cells stay nearly flat for most of their discharge.
**Usage:** "The percentage jumps because we only read voltage, we need a real fuel gauge."
**Related:** battery capacity and C-rate, current sensing, battery management system
**Plain:** A part that works out how full the battery is by tracking what goes in and out.
**Simple:** Knowing your bank balance by noting every deposit and payment, not by weighing your wallet.

### supercapacitor (ultracapacitor)
**Meaning:** A capacitor with very high capacitance that charges in seconds and lasts for a huge number of cycles, but stores far less energy than a battery of the same size. It often bridges short power losses, such as while saving data.
**Usage:** "The supercapacitor gives us two seconds to write the log after power is pulled."
**Related:** capacitor, Power-loss safety, battery, energy harvesting
**Plain:** A part between a capacitor and a battery. It charges very fast but does not hold much.
**Simple:** A sprinter: explosive for ten seconds, no use for a marathon.

### solenoid (solenoid valve)
**Meaning:** A coil that pulls a metal plunger when energized, producing a short linear push or pull for locks, valves and latches. It needs a driver transistor and a flyback diode, and overheats if held on beyond its duty rating.
**Usage:** "Drop to holding current after 100 ms or the lock solenoid will overheat."
**Related:** low-side switch, diode, Linear Actuator, duty cycle
**Plain:** A coil that turns electricity into a quick push or pull. Electric door locks often use one.
**Simple:** The click of an apartment door when someone buzzes you in.

### buzzer (piezo, active vs passive buzzer)
**Meaning:** A simple sound maker. An active buzzer has a built-in oscillator and beeps when powered, while a passive one needs a square wave from the microcontroller and can therefore play different tones.
**Usage:** "It only clicks because that's a passive buzzer, feed it a PWM tone."
**Related:** PWM, duty cycle, hardware timer, GPIO
**Plain:** A small part that beeps. One kind beeps by itself, the other has to be told which tone to make.
**Simple:** A doorbell with one fixed chime versus a whistle you have to blow yourself.

### seven-segment display
**Meaning:** A numeric display with seven bars per digit, each lit separately. Several digits usually share segment lines and are refreshed one after another so quickly that the eye sees them all lit.
**Usage:** "The digits flicker because the seven-segment refresh is only 30 Hz."
**Related:** LED, multiplexer, shift register, display module
**Plain:** The classic digital clock display, where each number is made of up to seven glowing bars.
**Simple:** Laying out numbers with matchsticks.

### addressable LED (WS2812, NeoPixel)
**Meaning:** An LED with a built-in controller, chained so that one data line sets the color of each one separately. WS2812 types need tightly timed pulses and long strips need power fed in at several points.
**Usage:** "The end of the strip turns orange, inject 5 V there as well."
**Related:** LED, PIO, SPI, logic level
**Plain:** A light strip where every lamp can have its own color, controlled through a single wire.
**Simple:** A line of people passing notes: each takes the top one and hands the rest on.

### rotary encoder (knob encoder)
**Meaning:** A knob that turns without end stops and outputs two offset signals, so software can count steps and detect direction. Cheap mechanical ones bounce, so they need filtering or a timer's encoder mode.
**Usage:** "The menu skips entries because the rotary encoder isn't debounced."
**Related:** Quadrature Encoder, Debounce, Potentiometer, hardware timer
**Plain:** A knob you can turn forever. The device counts the clicks and notices which way you turn.
**Simple:** A combination lock dial that clicks past each number in either direction.

### photoresistor and photodiode (light sensor, LDR)
**Meaning:** Two basic light sensors. A photoresistor changes resistance slowly with brightness and is fine for day or night detection; a photodiode turns light into a small current and reacts fast enough for communication and pulse measurement.
**Usage:** "An LDR is too slow for that, use a photodiode with an amplifier."
**Related:** ADC, voltage divider, op-amp, infrared proximity sensor
**Plain:** Parts that notice how bright it is. One is cheap and slow, the other fast and precise.
**Simple:** Someone slowly squinting awake versus a goalkeeper reacting to the shot.

### PIR sensor (passive infrared motion sensor)
**Meaning:** A motion detector that reacts to changes in infrared heat across its field of view, typically from a moving person. It uses little power, but misses someone sitting still and can be triggered by warm air.
**Usage:** "The lights go out in meetings because the PIR sensor can't see people sitting still."
**Related:** thermal camera, infrared proximity sensor, wake-up source, radar
**Plain:** A sensor that notices moving body heat. It switches on many hallway and outdoor lights.
**Simple:** A guard who spots anyone walking past but overlooks a person standing like a statue.

### thermocouple
**Meaning:** A temperature sensor made of two different metals joined at a tip, which creates a tiny voltage depending on the temperature difference to the other end. It covers very high temperatures but needs an amplifier and cold-junction compensation.
**Usage:** "Use a type K thermocouple for the kiln, a thermistor would melt."
**Related:** thermistor, ADC, op-amp, current loop signal
**Plain:** Two joined metal wires that produce a tiny voltage when heated. They can measure very hot things such as ovens.
**Simple:** The probe a blacksmith can leave in the forge, where a fever thermometer would be ruined.

### MEMS sensor (micro-electromechanical system)
**Meaning:** A sensor with microscopic moving parts etched into silicon, such as the accelerometers, gyroscopes and microphones in phones. It is small and cheap, but drifts with temperature and can be disturbed by vibration or board stress.
**Usage:** "The MEMS gyro offset moved after reflow, so calibrate after assembly."
**Related:** IMU, Accelerometer, IMU Bias, barometer
**Plain:** A sensor with moving parts so tiny that they fit inside a chip. Phones use them to sense motion and sound.
**Simple:** A seismograph shrunk until it fits on a grain of rice.

### sigma-delta vs SAR ADC
**Meaning:** Two common ADC designs. A SAR converter finds each sample by binary search, quickly and with little delay; a sigma-delta converter oversamples and filters, giving high resolution at lower speed and more latency.
**Usage:** "For the load cell take a 24-bit sigma-delta, the internal SAR ADC is too coarse."
**Related:** ADC, ENOB, Load Cell, oversampling
**Plain:** Two ways of turning a voltage into a number. One is quick, the other slower but finer.
**Simple:** A rapid higher-or-lower guessing game versus averaging a thousand careful looks.

### oversampling (ADC oversampling and decimation)
**Meaning:** Sampling faster than needed and averaging the results to reduce noise and gain effective resolution. Four times the samples yields about one extra bit, but only if the signal contains enough random noise.
**Usage:** "Turn on 16x oversampling and we get roughly two more usable bits."
**Related:** ADC, ENOB, Quantization noise, sigma-delta vs SAR ADC
**Plain:** Measuring many times and taking the average, so the result is steadier and finer.
**Simple:** Weighing a wriggling puppy ten times and taking the average.

### differential signaling (differential pair)
**Meaning:** Sending a signal as the voltage difference between two opposite lines, so noise that hits both cancels out at the receiver. USB, Ethernet, CAN and RS-485 use it; on a PCB the two traces should run close together with matched length.
**Usage:** "Keep the USB differential pair together and don't route it across a split ground plane."
**Related:** RS-485, CAN, Characteristic impedance, Crosstalk
**Plain:** A signal is sent over two wires as opposites. Interference affects both equally, so it can be removed.
**Simple:** Two people in the same rocking boat still see clearly which of them is taller.

### wire gauge (AWG, cross-section)
**Meaning:** The thickness of a wire, given as an AWG number, where a smaller number means thicker wire, or in square millimeters. Too thin a wire drops voltage and heats up under load.
**Usage:** "That motor pulls 20 amps, 24 AWG will melt, use 12 AWG."
**Related:** Current, Ohm's law, fuse, Power
**Plain:** How thick a wire is. Strong currents need thick wires, or the wire gets hot.
**Simple:** A crowd leaving a stadium through one narrow door versus a wide gate.

### JST connector (JST-PH, JST-XH)
**Meaning:** A loose name for several small wire-to-board connector series from the company JST, used for batteries, sensors and fans. The series differ in pin spacing, and battery polarity is not standardized, so check before plugging in.
**Usage:** "Check the polarity first, this battery's JST is wired the other way round."
**Related:** battery, reverse polarity protection, breakout board, Qwiic / STEMMA QT
**Plain:** Small plastic plugs for cables in gadgets. They look alike, but not all of them fit or are wired the same.
**Simple:** Zippers look the same until you try joining halves from two different jackets.

### EDA software (KiCad, Altium, electronic design automation)
**Meaning:** Programs for drawing schematics, laying out circuit boards and checking them before manufacture. KiCad is the leading open-source option, Altium Designer a common commercial one; chip design uses its own EDA tools.
**Usage:** "The project is in KiCad, so review the schematic there before I order boards."
**Related:** Schematic / ERC, PCB, Gerber files, design rule check
**Plain:** Software for drawing circuits and planning circuit boards on the computer.
**Simple:** What a word processor is for letters, but for circuit boards.

### SPICE simulation (LTspice, ngspice)
**Meaning:** Computing a circuit's voltages and currents from component models before building it. It is good for filters, amplifiers and power stages, but its results are only as good as the models and leave out layout effects.
**Usage:** "Run the filter through LTspice before you order those inductors."
**Related:** EDA software, Kirchhoff's laws, RC filter, op-amp
**Plain:** Trying out a circuit on the computer to see how it behaves before soldering anything.
**Simple:** A dress rehearsal that shows missed cues before the audience arrives.

### design rule check (DRC, PCB)
**Meaning:** An automatic check that a board layout keeps the manufacturer's limits, such as minimum trace width, spacing and hole size. A clean result means the board can be made, not that the circuit works.
**Usage:** "DRC is clean, but load the fab's own rules before you export the Gerbers."
**Related:** Schematic / ERC, DFM/DFT/DFA, Gerber files, EDA software
**Plain:** The software checks that nothing on the board is too thin or too close together to be manufactured.
**Simple:** A spell checker: it catches typos, not a silly argument.

### trace width (current capacity of a PCB trace)
**Meaning:** How wide a copper track on a PCB is. Width, copper thickness and allowed temperature rise set how much current it can carry, and together with the stackup it sets the impedance of fast signals.
**Usage:** "That 3-amp rail is on a 0.2 mm trace, widen it or use a pour."
**Related:** copper pour, Characteristic impedance, PCB stackup, wire gauge
**Plain:** How wide the copper lines on a circuit board are. Lines carrying more current need to be wider.
**Simple:** A footpath is fine for hikers, but trucks need a road.

### copper pour (ground plane, polygon)
**Meaning:** A large filled copper area on a PCB layer, usually connected to ground. It gives currents a short return path, reduces noise and spreads heat; thermal relief spokes keep connected pads solderable.
**Usage:** "Pour ground on the bottom layer and don't cut it with that one long trace."
**Related:** Return path, PCB stackup, EMI/EMC, thermal vias
**Plain:** Filling empty areas of a circuit board with copper so electricity and heat can spread easily.
**Simple:** A wide town square where people can cross directly instead of squeezing through alleys.

### solder paste and stencil
**Meaning:** Paste made of solder powder and flux is spread through openings in a thin metal stencil onto the pads, then parts are placed and the board is heated. Too much or too little paste is a leading cause of assembly defects.
**Usage:** "The QFN floats because the stencil opening on the center pad is too big."
**Related:** soldering, QFN, Footprint / land pattern, PCBA
**Plain:** A gray paste is wiped through a template onto the board. When heated, it melts and holds the parts.
**Simple:** Dusting sugar through a paper template to make a pattern on a cake.

### PCBA (PCB assembly, pick-and-place assembly)
**Meaning:** A circuit board with its components mounted, or the service that does it. The factory needs Gerbers, a bill of materials and a placement file; wrong part rotation in that file is a classic first-order mistake.
**Usage:** "The PCBA house asks if U3 is rotated, check the placement file."
**Related:** PCB, Gerber files, solder paste and stencil, bill of materials
**Plain:** The finished board with all parts soldered on, or the service of having that done by a factory.
**Simple:** Buying the wardrobe already assembled instead of as a box of panels.

### conformal coating
**Meaning:** A thin protective layer of acrylic, silicone or similar over an assembled board that keeps out moisture, dust and corrosion. Connectors and test points must be masked, and it makes later repair harder.
**Usage:** "The outdoor units corrode, so let's add conformal coating but mask the connectors."
**Related:** PCBA, IP rating, Accelerated life test, Test point
**Plain:** A thin clear layer painted over the electronics to protect them from damp and dirt.
**Simple:** Clear nail varnish for a circuit board.

### heat sink (thermal pad, thermal vias)
**Meaning:** A metal part with a large surface that carries heat away from a component into the air. On small boards copper areas and thermal vias do the same job; the contact layer between chip and metal matters as much as the metal itself.
**Usage:** "Without a heat sink the regulator hits 110 degrees at full load."
**Related:** Thermal resistance / junction temperature, Thermal throttling, copper pour, LDO
**Plain:** A piece of metal that draws heat out of a hot part and gives it off to the air.
**Simple:** An elephant's big ears, which help it cool down.

### bill of materials (BOM, hardware parts list)
**Meaning:** The list of every component on a board, with manufacturer part numbers, quantities and approved alternatives. It drives cost and purchasing, and one obsolete or long-lead part on it can delay the whole product.
**Usage:** "One BOM line has a 40-week lead time, find a second source."
**Related:** PCBA, Schematic / ERC, DFM/DFT/DFA, Footprint / land pattern
**Plain:** The shopping list for building a device, with every single part on it.
**Simple:** A recipe's ingredient list: one missing spice and dinner has to wait.
