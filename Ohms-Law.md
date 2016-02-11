We're not going to get too heavy into the math here, but a basic understanding of the physics involved will help you to understand some the choices that need to be made in working with simple electronics. Consider the most simple [Schematic Diagram](https://en.wikipedia.org/wiki/Schematic), a single [Resistor {R}](https://en.wikipedia.org/wiki/Resistor), with an attached power source (i.e. a Voltage).

  ![SimpleCircuit](https://upload.wikimedia.org/wikipedia/commons/thumb/d/de/OhmsLaw.svg/150px-OhmsLaw.svg.png)  
   
+ The basic [Schematic Diagram](https://en.wikipedia.org/wiki/Schematic)  (shown above), depicts a [Voltage {V}](https://en.wikipedia.org/wiki/Voltage) being applied across a [Resistor {R}](https://en.wikipedia.org/wiki/Resistor), causing a [direct current {I}](https://en.wikipedia.org/wiki/Direct_current) to flow from the positive (+) terminal through the [Resistor {R}](https://en.wikipedia.org/wiki/Resistor)  and to the negative (-) terminal. Just think of it as a Route Map with only one bus and only one station (the Resistor).  
+ The relationship between Voltage, Current, and Resistance is described by [Ohm's Law](https://en.wikipedia.org/wiki/Ohm%27s_law), where:   
  
  * Voltage (V) 	- electric potential (in Volts) 
  * Current (I)   	- electric charge (in Amperes)
  * Resistance (R)     - material opposition (in Ohms)  

+ So, One (1) Ampere of Current flows when One (1) Volt of electric potential is applied across a resistance of One (1) Ohm
+ Many people find this easier to remember when visualized as a triangle:

![ohms-law](https://s-media-cache-ak0.pinimg.com/736x/99/6d/21/996d21cc8f1823411b3d91d00f9782b2.jpg)

## 1 Ampere = 1 Volt / 1 Ohm

Power (measured in Watts) is also a simple relationship between current and voltage

## 1 Watt = 1 Ampere * 1 Volt

Again, many people find this easier to remember when visualized as a wheel of triangles:

![wheel-of-ohm](https://upload.wikimedia.org/wikipedia/en/2/2a/Ohm%27s_law_formula_wheel.JPG)

+ A practical application example? You just bought a new Toaster that the box says is 1600 Watts, and a new hot water kettle that the box says is 1200 Watts. When you try to use them both at the same time, your circuit breaker pops and needs to be reset, why? Well, circuits (wires and components) always have a maximum current rating - how much current they can safely handle before overload or failure.  A typical domestic plug in your home provides 120 Volts at around 15 Amperes of current. So how much are we demanding with both units switched on at the same time ?

## Toaster = 1600 Watts / 120 Volts = 13.333 Amperes
## Kettle  = 1200 Watts / 120 Volts = 10.000 Amperes
## Toaster + Kettle = 23.333 Amperes

+ So, when you turn on both at the same time, you are demanding 23 Amperes of current from a plug that can only provide 15 Amperes of current; that causes the circuit breaker to trip, in order to prevent the wires from getting too hot and possibly melting or causing damage to your home wiring. So, either use them one at a time, or move them to separate circuits (i.e. different wires) that can provide 15 Amps to each appliance independently.

## [Next ->](https://github.com/PatternAgents/Electronics_One_Workshop/wiki/AC-DC)

-----------------------------------------------------
## Further (Links) ##

+ [Ohm's Law - Animated](https://www.youtube.com/watch?v=axyT2TFvH_U)
+ [Ohms Law - Calculator](http://hyperphysics.phy-astr.gsu.edu/hbase/electric/ohmlaw.html#c1)
+ [Watts Law - Calculator](http://www.rapidtables.com/calc/electric/watt-volt-amp-calculator.htm)  
+ [Sparkfun Ohm's Law Tutorial](https://learn.sparkfun.com/tutorials/voltage-current-resistance-and-ohms-law)
+ [Sparkfun Starter Tutorials](https://learn.sparkfun.com/tutorials/where-do-i-start#starter-tutorials)
+ [Adafruit Learning System](http://www.ladyada.net/learn/arduino/)