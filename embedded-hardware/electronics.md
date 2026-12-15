# Electronics

### Voltage (potential difference)
**Meaning:** The electrical potential difference between two points, meaningless without a stated reference. A probe on one node alone can hide the actual stress across a component.
**Usage:** "Measure the gate voltage relative to its source, not relative to a convenient chassis ground."
**Related:** ground reference, current, differential probe

### Current
**Meaning:** The flow of charge through a circuit, with loop paths determined by the complete design rather than by labels. Peak and average values answer different engineering questions.
**Usage:** "The average current looks fine, but the transmit pulse exceeds the regulator's peak capability."
**Related:** voltage, power, inrush current

### Power (P=VI)
**Meaning:** The rate of energy transfer; instantaneous dissipation is the product of local voltage and current. Average input power does not tell you the hot component's dissipation.
**Usage:** "The supply is adequate on watts alone, but the linear regulator dissipates more than its package can shed."
**Related:** thermal resistance, efficiency, current

### Energy vs power
**Meaning:** Energy is accumulated work or charge use over time, while power is its instantaneous rate. Battery capacity and peak-load capability are therefore separate constraints.
**Usage:** "The battery has enough energy for a month but cannot supply the radio's peak power without dropping voltage."
**Related:** power, battery capacity, duty cycle

### Ground reference
**Meaning:** The point or network relative to which voltages are defined and return currents flow. Remote grounds can differ enough to invalidate measurements or exceed input limits.
**Usage:** "The logic is referenced to board ground while the scope clip is on protective earth through a noisy path."
**Related:** return path, ground bounce, voltage

### Return path
**Meaning:** The route current takes back to its source, ideally beneath and close to the forward signal for controlled fields. Broken return paths create radiation and noise even when the forward trace looks short.
**Usage:** "The signal crosses a split plane with no return path, so the logic analyzer misses the real EMC problem."
**Related:** ground reference, ground plane, loop area

### Ground bounce
**Meaning:** Local reference movement caused by transient return current through shared inductance or impedance. It can make internal logic see thresholds differently from an external measurement.
**Usage:** "All outputs switching together caused enough ground bounce to reset the sensor."
**Related:** simultaneous switching, decoupling, return path

### Pull-up resistor
**Meaning:** A resistor defining a released line's high state and contributing to its rise behavior with bus capacitance. It is not simply a generic stronger-is-better component.
**Usage:** "The pull-ups are too weak for that bus capacitance, so the rising edge misses the timing budget."
**Related:** open drain, I2C, pull-down

### Pull-down resistor
**Meaning:** A resistor defining a low state when no driver actively asserts a line. It also prevents undefined states on reset or disconnected inputs.
**Usage:** "Add a pull-down on the enable pin so the motor cannot run while the MCU is unconfigured."
**Related:** pull-up, floating input, bootstrap pins

### Floating input
**Meaning:** An input left without a defined external state, sensitive to leakage, noise and configuration. Internal pulls may be disabled or too weak for the environment.
**Usage:** "The interrupt fires randomly because the input floats when the cable is removed."
**Related:** pull-up, Schmitt trigger, high impedance

### Open drain / open collector
**Meaning:** An output that actively pulls low but releases high, requiring an external or internal pull-up. Multiple devices can share the line without push-pull contention.
**Usage:** "You wired the open-drain reset into a push-pull driver and masked a real contention issue."
**Related:** pull-up, wired-AND, I2C

### Push-pull output
**Meaning:** An output stage able to drive both logic levels actively. Multiple outputs tied together need arbitration or contention avoidance.
**Usage:** "The two push-pull outputs fight during boot until one pin is switched to input."
**Related:** open drain, bus contention, drive strength

### High impedance (Hi-Z)
**Meaning:** A state where a pin presents little loading or drive to the net, often before configuration or during reset. External biasing must define the resulting behavior.
**Usage:** "The gate driver input is Hi-Z during reset, so add a resistor to hold the power stage off."
**Related:** floating input, pull-down, tri-state

### Level shifting
**Meaning:** Translating logic between different voltage domains while respecting direction, thresholds and speed. Passive resistor tricks are not universally safe or fast enough.
**Usage:** "The level shifter works for I2C but distorts the fast SPI clock edges."
**Related:** voltage domain, open drain, logic threshold

### Logic threshold (VIH/VIL/VOH/VOL)
**Meaning:** Guaranteed input recognition and output drive levels under specified conditions. Nominal observed waveforms do not prove worst-case margin.
**Usage:** "The input high minimum is above the sensor's guaranteed output high at that load."
**Related:** noise margin, level shifting, datasheet

### Hysteresis
**Meaning:** Different switching thresholds or behavior depending on direction or prior state, reducing chatter near a threshold. It is useful but does not fix every slow-edge problem.
**Usage:** "Use a Schmitt input so the slow rising reset line does not generate repeated interrupts."
**Related:** Schmitt trigger, debounce, noise margin

### Schmitt trigger
**Meaning:** An input or circuit with hysteresis between rising and falling thresholds. It improves noisy or slow edges within its stated input limits.
**Usage:** "The Schmitt trigger cleaned the switch edges, but the debounce still belongs in firmware."
**Related:** hysteresis, debounce, RC filter

### Debounce
**Meaning:** Suppressing mechanical contact transitions so one actuation produces one logical event. Hardware filtering and software confirmation solve different parts of the problem.
**Usage:** "The button ISR storms because there is no debounce before counting presses."
**Related:** Schmitt trigger, RC filter, interrupt

### RC filter
**Meaning:** A resistor-capacitor network shaping frequency response or edge behavior with a known time constant. It can delay or distort signals that digital logic expects to be sharp.
**Usage:** "The RC filter removes the glitch but slows the edge beyond the input's recommended transition time."
**Related:** Schmitt trigger, time constant, anti-aliasing

### Decoupling capacitor (bypass)
**Meaning:** Local charge storage that supplies fast transient current and reduces supply impedance near a load. Placement and connection inductance matter as much as nominal capacitance.
**Usage:** "The decoupling capacitor is on the schematic but placed too far from the power pins to help the edges."
**Related:** bulk capacitance, PDN, anti-resonance

### Bulk capacitance
**Meaning:** Larger reservoir capacitance supporting slower or larger load transients than small high-frequency decouplers. It does not replace close high-frequency placement.
**Usage:** "Add bulk capacitance for the radio burst, but keep the small decouplers at the MCU pins."
**Related:** decoupling, load transient, ESR

### ESR/ESL (equivalent series resistance/inductance)
**Meaning:** Parasitic series elements limiting capacitor performance at load steps and high frequencies. Capacitance value alone is an incomplete model.
**Usage:** "The high ESR makes the rail sag despite the large nominal capacitance."
**Related:** decoupling, impedance, PDN

### PDN (power delivery network)
**Meaning:** The complete source, regulator, plane, via and capacitor network supplying a load across frequency. Its impedance profile explains transient noise better than a DC voltage reading.
**Usage:** "The PDN resonance aligns with the bursty DMA load and creates the intermittent resets."
**Related:** decoupling, target impedance, anti-resonance

### Target impedance
**Meaning:** The desired supply-network impedance derived from allowed voltage deviation and expected transient current. Meeting it across frequency is the design goal, not merely adding capacitors.
**Usage:** "The rail fails target impedance at the burst frequency even though its DC drop is small."
**Related:** PDN, load transient, decoupling

### Anti-resonance
**Meaning:** A high-impedance peak formed when capacitor networks interact, sometimes worsening noise at a specific band. More capacitor values do not automatically mean smoother impedance.
**Usage:** "The mixed capacitor values created an anti-resonance exactly where the radio draws current."
**Related:** PDN, ESR/ESL, decoupling

### LDO (low-dropout regulator)
**Meaning:** A linear regulator able to maintain regulation with a small input-output difference, limited by dissipation and stability requirements. Dropout alone does not imply cool or efficient operation.
**Usage:** "The LDO stays in regulation, but at that input voltage it exceeds its thermal limit."
**Related:** dropout voltage, thermal resistance, stability

### Dropout voltage
**Meaning:** The minimum input-output headroom needed for regulation under stated load conditions. It rises near the operating edge and invalidates nominal-only expectations.
**Usage:** "The battery sags below the regulator's dropout voltage during transmit, so the rail falls out of regulation."
**Related:** LDO, brownout, load transient

### DC-DC converter (buck/boost)
**Meaning:** A switching regulator trading input and output voltage efficiently with inductors, switches and control loops. Layout and switching noise are part of its function.
**Usage:** "The buck regulator is efficient, but its switch-node ringing couples into the ADC reference."
**Related:** switching noise, inductor, load transient

### Load transient
**Meaning:** A rapid change in load current testing regulation and local energy delivery. Firmware activity can create the relevant load profile.
**Usage:** "The flash erase load transient causes a dip that the steady-state power test never shows."
**Related:** PDN, decoupling, brownout

### Inrush current
**Meaning:** The startup or connection surge charging capacitance and initializing circuitry, often much higher than operating current. Protection and sequencing must tolerate it.
**Usage:** "The board browns out the supply at plug-in because inrush was not limited."
**Related:** precharge, load switch, power sequencing

### Latch-up
**Meaning:** A parasitic low-impedance state triggered by electrical stress that can persist until power is removed. Pin excursions beyond supply rails can contribute even without an immediate hard failure.
**Usage:** "The hot-plug event latch-ups the I/O until the next full power cycle."
**Related:** power sequencing, ESD, absolute maximum ratings

### Back-powering
**Meaning:** Feeding an unpowered or partially powered device through signal pins or interfaces. It can defeat power control and create undefined states.
**Usage:** "The debug UART back-powers the MCU and prevents a clean reset."
**Related:** power sequencing, latch-up, level shifting

### Absolute maximum ratings
**Meaning:** Stress limits that must not be exceeded, not recommended continuous operating targets. Functional survival at a bench condition does not prove margin.
**Usage:** "The pin survives 5 V on the prototype, but that is above its absolute maximum rating in this power state."
**Related:** derating, recommended operating conditions, datasheet

### Derating
**Meaning:** Operating components below maximum capability to improve margin and reliability under real conditions. The appropriate margin depends on stress, temperature and lifetime goals.
**Usage:** "Derate the capacitor voltage for the hot enclosure instead of designing to its printed limit."
**Related:** absolute maximum ratings, thermal limit, reliability

### ADC (analog-to-digital converter)
**Meaning:** A converter sampling analog input into digital codes with finite resolution, reference dependence and input requirements. Source impedance and settling behavior can dominate accuracy.
**Usage:** "The ADC code changes with channel order because the source cannot settle before sampling."
**Related:** sample-and-hold, reference voltage, quantization

### DAC (digital-to-analog converter)
**Meaning:** A converter producing analog output from codes with finite resolution, settling and drive limitations. Buffered and unbuffered outputs interact differently with loads.
**Usage:** "The DAC is accurate no-load but sags once the cable capacitance and input load are attached."
**Related:** ADC, settling time, output buffer

### Reference voltage
**Meaning:** The scale against which conversion or comparison is measured, so its noise and drift become measurement error. A clean supply does not guarantee a clean reference.
**Usage:** "The ADC noise follows the reference, not the input signal we have been debugging."
**Related:** ADC, PSRR, decoupling

### Quantization noise
**Meaning:** Uncertainty introduced by mapping continuous values to finite digital levels. More nominal bits do not guarantee better effective noise performance.
**Usage:** "The high-resolution ADC is limited by front-end noise rather than quantization."
**Related:** ENOB, ADC, resolution

### ENOB (effective number of bits)
**Meaning:** A performance measure reflecting real conversion noise and distortion rather than nominal code width. It is a better comparison for usable resolution.
**Usage:** "The 16-bit converter has much lower ENOB in this noisy layout."
**Related:** quantization noise, SNR, ADC

### Aliasing / anti-aliasing
**Meaning:** Out-of-band signal content folding into the sampled band when sampling and filtering are inadequate. Digital filtering after conversion cannot undo it.
**Usage:** "The interference aliases into the measurement band because the analog filter was omitted."
**Related:** RC filter, Nyquist, sampling rate

### PWM (pulse-width modulation)
**Meaning:** Encoding drive or control by duty cycle at a chosen switching frequency, often with real power-stage consequences. Resolution and frequency trade against each other.
**Usage:** "Raise the PWM frequency out of the audible band, then recheck resolution and switching loss."
**Related:** duty cycle, dead time, gate driver

### Dead time
**Meaning:** Deliberate nonoverlap between complementary power switches to prevent shoot-through. Excess or insufficient dead time changes distortion and losses.
**Usage:** "The bridge overheats because both switches conduct during inadequate dead time."
**Related:** PWM, shoot-through, gate driver

### Shoot-through
**Meaning:** Simultaneous conduction across a power leg creating a supply-current spike rather than useful load drive. It is a hardware-control fault with thermal consequences.
**Usage:** "The firmware update removed the dead time and caused shoot-through on every transition."
**Related:** dead time, PWM, MOSFET

### Signal integrity
**Meaning:** Preservation of required waveform timing and amplitude through interconnects and loads. Functional bench operation does not prove adequate margin.
**Usage:** "The protocol trace is correct, but signal integrity margin collapses with the long cable attached."
**Related:** eye diagram, reflection, crosstalk

### Reflection
**Meaning:** Signal energy returned by impedance discontinuities, causing overshoot, ringing or steps that can violate timing and stress pins. Source and load termination strategy depends on topology.
**Usage:** "The unterminated stub creates a reflection that looks like an extra clock edge."
**Related:** characteristic impedance, termination, ringing

### Characteristic impedance
**Meaning:** The transmission-line relationship a propagating signal sees, set by geometry and materials rather than by DC resistance alone. Controlled routing must match the intended interface.
**Usage:** "The pair is routed as two wires, but its differential impedance is not controlled."
**Related:** reflection, controlled impedance, return path

### Crosstalk
**Meaning:** Unwanted coupling between signals through electric or magnetic fields and shared return structures. Quiet-victim timing and spacing both matter.
**Usage:** "The clock crosstalk appears on the reset trace only during another bus transfer."
**Related:** return path, EMI, aggressor/victim

### Jitter
**Meaning:** Timing deviation of edges from their ideal positions, reducing sampling and link margin. Packet timestamps and software timing can add to physical jitter.
**Usage:** "The RTOS jitter is irrelevant to the RF eye problem; the clock source itself is unstable."
**Related:** eye diagram, phase noise, timing margin

### EMI/EMC
**Meaning:** EMI is unwanted electromagnetic disturbance; EMC is the ability to function and coexist within emission and immunity requirements. Passing one does not imply passing the other.
**Usage:** "The product meets emissions but fails EMC immunity when the radio transmits beside the sensor lead."
**Related:** radiated emissions, conducted emissions, immunity

### ESD (electrostatic discharge)
**Meaning:** Fast high-voltage discharge stress requiring controlled current paths and clamping. A device can survive yet still reset or latch up from the event.
**Usage:** "The ESD diode protects the pin, but the discharge return path still resets the core."
**Related:** TVS diode, latch-up, immunity

### TVS diode
**Meaning:** A transient clamp selected for working voltage, surge handling and capacitance suited to the protected line. Placement determines how much energy reaches the victim.
**Usage:** "The TVS is electrically correct but placed after the stubborn stub, so clamping happens too late."
**Related:** ESD, clamping voltage, signal integrity

### Thermal resistance / junction temperature
**Meaning:** Thermal resistance links dissipation and temperature rise along a heat path; junction temperature is the resulting critical die condition. Case or ambient readings are not substitutes.
**Usage:** "The package feels cool, but the calculated junction temperature exceeds the limit in the sealed enclosure."
**Related:** derating, thermal throttling, power

### Thermal throttling
**Meaning:** Deliberate performance reduction to limit temperature, changing timing and throughput under sustained load. A fast benchmark can hide its effect.
**Usage:** "The update times out only after thermal throttling slows the verify pass."
**Related:** junction temperature, sustained performance, watchdog

### QFP (quad flat package)
**Meaning:** A gull-wing leaded package whose accessible pins support inspection and hand rework. Lead pitch and exposed thermal features vary by part.
**Usage:** "Use the QFP variant for the prototype so the debug pins can be probed easily."
**Related:** QFN, BGA, pitch

### QFN (quad flat no-leads)
**Meaning:** A compact package with bottom-side pads and often an exposed thermal pad, making joints less directly visible. Thermal and electrical connections can share the same assembly risk.
**Usage:** "The QFN grounds through its exposed pad, so an unsoldered pad affects function as well as heat."
**Related:** thermal pad, X-ray inspection, QFP

### BGA (ball grid array)
**Meaning:** A package using an underside solder-ball array, enabling dense connections but hiding many joints from direct probing. Rework and inspection need suitable processes.
**Usage:** "The BGA boot failure needs boundary scan because the relevant signals are not probe-accessible."
**Related:** X-ray inspection, JTAG, escape routing

### SOIC / TSSOP
**Meaning:** Small-outline leaded packages commonly used for accessible low- to medium-pin-count components. Similar function does not guarantee compatible footprint or pinout.
**Usage:** "The replacement fits the SOIC footprint but has a different thermal and pinout specification."
**Related:** QFP, footprint, package variant

### 0402 / 0603 passive package
**Meaning:** Imperial size designations for small passive components, affecting assembly, voltage/power capability and rework practicality. Smaller is not automatically better for every design constraint.
**Usage:** "The 0402 capacitor fits, but its derated capacitance at bias is not what the schematic value suggests."
**Related:** footprint, DC bias, reflow

### Footprint / land pattern
**Meaning:** The board geometry implementing a package's electrical and mechanical connection requirements. A matching package name alone does not validate it.
**Usage:** "The part number is right, but the footprint swaps two pads and keeps the peripheral from responding."
**Related:** package, pin one, PCB

### Net / netlist
**Meaning:** A named electrical connection set and its representation linking components, independent of how neat the schematic looks. Connectivity errors survive visual inspection.
**Usage:** "The labels look identical, but the netlist shows the reset net never reaches the supervisor."
**Related:** schematic, ERC, PCB

### Schematic / ERC
**Meaning:** The schematic captures intended connectivity and design intent; electrical rule checking flags only configured classes of mistakes. It cannot prove functional correctness.
**Usage:** "ERC passes because the output conflict uses generic pins, not because contention is impossible."
**Related:** netlist, bus contention, design review

### PCB stackup
**Meaning:** The layer and dielectric construction defining routing, reference planes, impedance and mechanical behavior. Changing it can invalidate signal and EMC assumptions.
**Usage:** "The cheaper stackup moved the reference plane and broke the return path under the high-speed pair."
**Related:** controlled impedance, return path, layer transition

### Via / microvia
**Meaning:** Plated connections between board layers, contributing discontinuity, inductance and thermal or current paths. They are designed features, not free zero-impedance points.
**Usage:** "The decoupling via inductance defeats the capacitor before the clock edge is finished."
**Related:** return path, thermal via, stackup

### Test point
**Meaning:** A deliberate accessible probing feature tied to a meaningful net, with electrical consequences of its own. A stub created to help debug can hurt the signal being measured.
**Usage:** "Remove the long test-point stub from the production variant; it rings at the interface edge rate."
**Related:** probe access, signal integrity, DFT

### DFM/DFT/DFA
**Meaning:** Design for manufacture, test and assembly respectively: making the board producible, observable and buildable at scale. These concerns should shape the design before layout is frozen.
**Usage:** "DFT adds access to the boot straps so the test station can recover a bad flash."
**Related:** test point, fixture, production test

### Fiducial
**Meaning:** A vision reference used by assembly equipment for board alignment, not an electrical test feature. Its placement and clear surroundings affect manufacturing quality.
**Usage:** "The panel lacks usable fiducials, so placement accuracy varies across the array."
**Related:** DFM, PCB panel, assembly

### Soldermask / silkscreen
**Meaning:** Mask protects and defines solderable openings, while silkscreen provides human-readable identification. Neither establishes electrical connectivity by itself.
**Usage:** "The silkscreen pin-one mark is wrong and the mask opening shifts the exposed test pad."
**Related:** footprint, assembly, PCB

### Net tie / star ground
**Meaning:** Deliberate connection strategies for domains or reference points whose return-current behavior matters. A schematic star label alone does not control physical current flow.
**Usage:** "The star ground exists on the schematic, but the layout bypasses it through the mounting connection."
**Related:** ground reference, return path, net
