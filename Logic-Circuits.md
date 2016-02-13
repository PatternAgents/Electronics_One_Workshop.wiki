# [Analog](https://en.wikipedia.org/wiki/Analog_signal) or [Digital](https://en.wikipedia.org/wiki/Digital_signal)  

Up to now, we have been talking primarily about [Analog](https://en.wikipedia.org/wiki/Analog_signal) Signals,
or signals that vary their Voltage or Current over Time. The wires to your headphones are an example of two(2) [Analog](https://en.wikipedia.org/wiki/Analog_signal) Signals, namely, Right and Left Analog Audio Channels.

[Digital](https://en.wikipedia.org/wiki/Digital_signal) Signals are said to one of two states, either "On" or "Off",
in contrast to [Analog](https://en.wikipedia.org/wiki/Analog_signal) Signals, that have many states.

![DAC](http://vignette1.wikia.nocookie.net/bmet/images/d/d4/Digitalsignal.gif/revision/latest?cb=20100606210420)

# [Digital Logic Gates](https://en.wikipedia.org/wiki/Logic_gate)

[Digital Logic Gates](https://en.wikipedia.org/wiki/Logic_gate) are primarily implemented using diodes or transistors acting as electronic switches, but can also be constructed using vacuum tubes, electromagnetic relays (relay logic), fluidic logic, pneumatic logic, optics, molecules, or even mechanical elements. A logic gate is an elementary building block of a digital circuit. 

Logic circuits include such devices as multiplexers, registers, arithmetic logic units (ALUs), and computer memory, all the way up through complete microprocessors, which may contain more than 100 million gates. In modern practice, most gates are made from field-effect transistors (FETs), particularly MOSFETs (metal–oxide–semiconductor field-effect transistors).

An individual function is referred to as a [Logic Gate](https://en.wikipedia.org/wiki/Logic_gate) because the output is "gated" or determined by some logical combination of the inputs. For example, an AND gates output is True only if ALL of it's inputs are True, but an OR gates output is True if ANY of it's inputs are True.

![logic](http://www.multiwingspan.co.uk/images/comp/as2/lgates.gif)

We summarize the operation of Logic gates in something known as a "truth table", the equations of which can be solved using [Boolean Algebra](https://en.wikipedia.org/wiki/Boolean_algebra) 

![truthtable](https://vicgrout.files.wordpress.com/2014/07/truthtables.gif)

# [Logic Thresholds](https://en.wikipedia.org/wiki/Multi-threshold_CMOS)

All Digital Signals are actually Analog Signals also, it is just that there is some agreement as to what Voltage range constitutes "ON", and which Voltage range constitutes "OFF". These Voltages are referred to as the Threshold Voltages, and you will see them abbreviated on data sheets as things like Vil and Vih (the Voltage Input considered to be Low "0", and the Voltage Input considered to be High "1"). That is the difference you will see between different logic families, like CMOS, Low Voltage CMOS, TTL, etc. , what voltages they operate on (3.3 volts of 5 volts) and what Voltages are considered to be "ON' and "OFF".

# [Three State Logic Gates](https://en.wikipedia.org/wiki/Logic_gate#Three-state_logic_gates)

[Three-States](https://en.wikipedia.org/wiki/Three-state_logic) you say? "ON", "OFF", and ?

The third state is "Not Driven". Normally to get an "ON" or an "OFF" one output needs to be active and "driving" that wire. Well, how about if it disconnects from the wire completely? We call that a "third-state", also know as "Tri-State". [Three-State Logic](https://en.wikipedia.org/wiki/Three-state_logic) allows an output port to assume a high impedance state in addition to the 0 and 1 logic levels, effectively removing the output from the circuit.
The control pin of a three-state gate is refered to as the "enable"(EN) pin or "Output Enable"(OE) pin on most devices.

![ts](http://i.stack.imgur.com/z4Z0B.png)

When the the "enable"(EN) pin or "Output Enable"(OE) pin is inactive, then the Gate output is disconnected.
In order to signify this state, we use "Z" to indicate the "Not-Driven" state,

## [Next ->](https://github.com/PatternAgents/Electronics_One_Workshop/wiki/Microcontroller-Circuits)

==========================
## Further (Links)