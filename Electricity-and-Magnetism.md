I was hooked on electronics at a very young age, and one of things that always amazed me was the relationship between [Electricity and Magnetism](https://en.wikipedia.org/wiki/Electromagnetism). It's as close to magic as electronics gets, and is the fun behind any amusement ride that you have ever been on.

+ The basic idea here, is that when [current{I}](https://en.wikipedia.org/wiki/Direct_current) (i.e. electrons) flow though a [conductor](https://en.wikipedia.org/wiki/Electrical_conductor) (i.e. wire) they generate a [magnetic field](https://en.wikipedia.org/wiki/Magnetic_field), and the more [current{I}](https://en.wikipedia.org/wiki/Direct_current) that flows though the [conductor](https://en.wikipedia.org/wiki/Electrical_conductor), the larger the [magnetic field](https://en.wikipedia.org/wiki/Magnetic_field) generated.

![MagField](https://upload.wikimedia.org/wikipedia/commons/0/0d/VFPt_Solenoid_correct2.svg)

+ The electric [current{I}](https://en.wikipedia.org/wiki/Direct_current) flowing through a wire creates a corresponding circular  [magnetic field](https://en.wikipedia.org/wiki/Magnetic_field) outside the wire. 

+ The direction of the magnetic field (clockwise-north pole or counter-clockwise-south pole) depends on the direction of the current flowing in the wire.

![MagDirection](https://upload.wikimedia.org/wikipedia/commons/9/91/Electromagnetism.svg)

+ It works the other way also, if a conductor (i.e. a wire) is passed through a magnetic field, then a current is induced to flow in that conductor. That's how your wireless phone charging pad works.

![WirelessCharger](http://29gehj45utv0sltp8ix9e91q.wpengine.netdna-cdn.com/wp-content/uploads/2013/08/how-wireless-charging-works-resonant.jpg)

+ When you make a coil of wire, by wrapping it around itself (air) or an [Iron](https://en.wikipedia.org/wiki/Ferrous) core, you create what we call an [Inductor](https://en.wikipedia.org/wiki/Inductor).  Energy is stored in a magnetic field in the [Inductor](https://en.wikipedia.org/wiki/Inductor) for only as long as current flows though it. When the current flowing through an [Inductor](https://en.wikipedia.org/wiki/Inductor) stops, or changes, the collapsing (or expanding) magnetic field induces a voltage in the [Inductor](https://en.wikipedia.org/wiki/Inductor), according to Faraday’s law of electromagnetic induction. A large collapsing magnetic field in an [Inductor](https://en.wikipedia.org/wiki/Inductor) can create a significant amount of current, in electronics, we often call that "flyback" or "kickback" and we often include circuitry to protect other electronics from damage from it.  
  The schematic symbol for an [Inductor](https://en.wikipedia.org/wiki/Inductor) is :

![Inductor](http://dtzone.com/electronics/electronics_images/theory_circuit_symbols/circ_sym_inductor.gif)

+ Making a coil of wire around an [Iron](https://en.wikipedia.org/wiki/Ferrous) core and passing a current through it creates an [Electromagnet](https://en.wikipedia.org/wiki/Electromagnet). These can be extremely powerful, large enough to lift tons of metal, even whole cars and buses.

![Electromagnet](http://www.ceeindustrial.com/public/data/companyProduct1212755592.jpg)

+ [Electromagnets](http://www.ceeindustrial.com/public/data/companyProduct1212755592.jpg) are also behind the operation of [Relays](https://en.wikipedia.org/wiki/Relay). A [Relay](https://en.wikipedia.org/wiki/Relay) is basically an electrically operated switch. An [Electromagnet](http://www.ceeindustrial.com/public/data/companyProduct1212755592.jpg) is used to pull the switch contact of the [Relay](https://en.wikipedia.org/wiki/Relay) either on or off.

![Relay](http://www.electronics-tutorials.ws/io/io23.gif)

The schematic symbol for a relay shows the electromagnet as a box, operating a switch, where COM is the common connection, and NO means Normally Open, while NC means Normally Closed. The :

![relay](http://dtzone.com/electronics/electronics_images/theory_circuit_symbols/circ_sym_relay.gif)

## Sensing Magnetic Fields
+ There are a number of different ways to sense and measure magnetic fields, the most simple being a coil of wire brought in close proximity to the magnetic field. These are referred to as [Hall Sensors](https://en.wikipedia.org/wiki/Hall_effect_sensor) and they measure the current induced to flow in the coil of wire as a measure of the strength of the magnetic field surrounding the coil of wire.

![Hall Sensor](https://upload.wikimedia.org/wikipedia/commons/0/06/RAZC-GENARRv1.jpg)

The schematic symbol for a [Hall Sensor)() is as follows:

![Halls](https://upload.wikimedia.org/wikipedia/commons/1/1e/Common_Hall_Sensor_Symbol.png)

+ [Hall Sensors](https://en.wikipedia.org/wiki/Hall_effect_sensor) are very useful for robotics and automation. For example any time you'd like a mechanical arm to travel only so far, you can place a magnet and a hall sensor at that location, and the signal from hall sensor can be used to stop the arm movement. Most laptops (or the older flip phones) use a hall sensor and magnet to know whether the lid is open or closed. 

+ Why do we want to measure Magnetic Fields? There are a number of uses, including measuring the amount of current flowing in another wire, or what direction you are facing on the Earth. Yes, the Earth itself has magnetic field that we can measure, which is how the magnetic compass in your phone or your car works.

![EarthsField](http://www.nasa.gov/sites/default/files/thumbnails/image/geomagnetic-field-orig_full.jpg)

# [Ground](https://en.wikipedia.org/wiki/Ground_(electricity)) Zero...

Which brings me to Ground, and I do mean literally, as the Earth is considered Ground.

In electronics, ground or earth is the reference point in an electrical circuit from which voltages are measured, a common return path for electric current, or a direct physical connection to the Earth.

![ground](http://i.stack.imgur.com/fuPYB.png)

## [Next ->](https://github.com/PatternAgents/Electronics_One_Workshop/wiki/Conductors,-Insulators,-and-Semiconductors)
==================================================
## Further (Links)
+ [Physics for Kids](http://www.physics4kids.com/files/elec_intro.html)  
+ [MIT OpenCourse](http://ocw.mit.edu/courses/physics/8-02t-electricity-and-magnetism-spring-2005/)  
+ [Dr. Magneto Videos](https://www.youtube.com/watch?v=bht9AJ1eNYc)
+ [Dr. Lewin Videos](https://www.youtube.com/watch?v=5aQdZ26uR7E)