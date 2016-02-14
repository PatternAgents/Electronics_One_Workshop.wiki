
![AC~DC](http://mikesdailyjukebox.com/wp-content/uploads/2012/02/homer-simpson-acdc.jpg)

No, not that [AC~DC](https://en.wikipedia.org/wiki/AC/DC), I'm talking about [Alternating Current](https://en.wikipedia.org/wiki/Alternating_current) and [Direct Current](https://en.wikipedia.org/wiki/Direct_current).

+ In our examples up to now, we have only considered [Direct Current](https://en.wikipedia.org/wiki/Direct_current). which is current moving in only one direction along the wire, from positive to negative, just like a car battery. However, the current can also reverse direction along a wire, and then we call it [Alternating Current](https://en.wikipedia.org/wiki/Alternating_current). 

+ For example, in the U.S.A., the [Alternating Current](https://en.wikipedia.org/wiki/Alternating_current) that we get from our domestic wall sockets reverses direction with a frequency of  sixty (60) times every second, all day long. We refer to that as [60 Hertz](https://en.wikipedia.org/wiki/Hertz) [Alternating Current](https://en.wikipedia.org/wiki/Alternating_current)

+ We refer to current that reverses polarity with a regular [periodicity](https://en.wikipedia.org/wiki/Periodic_function) as [Alternating Current](https://en.wikipedia.org/wiki/Alternating_current), if it is not regular, we refer to it as Pulsating, or just variable current.

## Types of Current Flow
+ When looking at a [Waveform](https://en.wikipedia.org/wiki/Waveform) plot, like the one below, you will see the magitude (either Current or Voltage) on the [Y-Axis](https://en.wikipedia.org/wiki/Cartesian_coordinate_system) and the passage of [Time](https://en.wikipedia.org/wiki/Time) on the [X-Axis](https://en.wikipedia.org/wiki/Cartesian_coordinate_system)

![ACurrentAffair](https://upload.wikimedia.org/wikipedia/commons/3/38/Types_of_current.svg)

+ You will see that the green [Alternating Current](https://en.wikipedia.org/wiki/Alternating_current) waveform above is a [Sine, or Sinusoidal](https://en.wikipedia.org/wiki/Sine_wave) [Waveform](https://en.wikipedia.org/wiki/Waveform). Most power systems attempt to provide pure sine waves for powering equipment.  

 
[Listen to a 220 Hertz Sine Wave](https://upload.wikimedia.org/wikipedia/commons/d/d1/220_Hz_sine_wave.ogg)

+ There are many other types of [Alternating Current](https://en.wikipedia.org/wiki/Alternating_current) (or A.C.) [Waveforms](https://en.wikipedia.org/wiki/Waveform) other than the [Sine](https://en.wikipedia.org/wiki/Sine_wave) [Waveform](https://en.wikipedia.org/wiki/Waveform) 
+ One key to understanding electronics is learning how different [Alternating Current](https://en.wikipedia.org/wiki/Alternating_current) [Waveforms](https://en.wikipedia.org/wiki/Waveform) are used for different purposes, like powering things, controlling things, and making sounds.
+ We'll show how all of these different [Waveforms](https://en.wikipedia.org/wiki/Waveform) can be generated using a circuit or a small microcontroller like an Arduino.

![Waveforms](https://upload.wikimedia.org/wikipedia/commons/7/77/Waveforms.svg)

# [Duty Cycle](https://en.wikipedia.org/wiki/Duty_cycle)

+ In an [Alternating Current](https://en.wikipedia.org/wiki/Alternating_current) [Waveform](https://en.wikipedia.org/wiki/Waveform) the ratio of "On" time to "Off" time (or positive time to negative time) is known as the [Duty Cycle](https://en.wikipedia.org/wiki/Duty_cycle). Changing the [Duty Cycle](https://en.wikipedia.org/wiki/Duty_cycle) modifies the width of the pulses, and is also called [Pulse Width Modulation](https://en.wikipedia.org/wiki/Pulse-width_modulation). We'll be using [Pulse Width Modulation](https://en.wikipedia.org/wiki/Pulse-width_modulation) (or PWM for short) later on, to control things like motors and dim lights using micro-controllers like the Arduino.

  ![DutyCycle](https://upload.wikimedia.org/wikipedia/commons/0/02/PWM_duty_cycle_with_label.gif)

# [Impedance](https://en.wikipedia.org/wiki/Electrical_impedance)

Up to this point we have really only talked about Ohm's Law in term of [Direct Current](https://en.wikipedia.org/wiki/Direct_current) circuits, and of course, things get more complicated as you apply [Alternating Current](https://en.wikipedia.org/wiki/Alternating_current) to a circuit. Because the circuit can react differently depending on the frequency of the [Alternating Current](https://en.wikipedia.org/wiki/Alternating_current) applied, we use the term [Impedance](https://en.wikipedia.org/wiki/Electrical_impedance) to describe it.

In quantitative terms, it is the complex ratio of the voltage to the current in an alternating current (AC) circuit. Impedance extends the concept of resistance to AC circuits, and possesses both magnitude and phase, unlike resistance, which has only magnitude. When a circuit is driven with direct current (DC), there is no distinction between impedance and resistance; the latter can be thought of as impedance with zero phase angle.

It is necessary to introduce the concept of impedance in AC circuits because there are two additional impeding mechanisms to be taken into account besides the normal resistance of DC circuits: the induction of voltages in conductors self-induced by the magnetic fields of currents (inductance), and the electrostatic storage of charge induced by voltages between conductors (capacitance). The impedance caused by these two effects is collectively referred to as reactance and forms the imaginary part of complex impedance whereas resistance forms the real part.

The symbol for impedance is usually Z and it may be represented by writing its magnitude and phase in the form |Z|∠θ. However, cartesian complex number representation is often more powerful for circuit analysis purposes.

-----------------------------------------
# Historical
+ In the [War of Currents](https://en.wikipedia.org/wiki/War_of_Currents) Thomas Edison and Nikola Tesla (and their proxies - Westighouse and General Electric) waged commercial war to see if America would have DC (Edison) or AC (Tesla) electricity wired to every home. As you likely know, AC won the war, as DC is more lossy to distribute over long distances. Tesla was an amazing engineer, as he could hold complete, complex designs and simulations in his head before ever putting them down on paper.

![CurrentWars](http://s3.amazonaws.com/ksr/projects/204257/photo-full.jpg)

## [Next ->](https://github.com/PatternAgents/Electronics_One_Workshop/wiki/More-Schematic-Symbols)

--------------------------------------------------------
## Further (Links) ##
+ [Sparkfun AC-DC](https://learn.sparkfun.com/tutorials/alternating-current-ac-vs-direct-current-dc)
+ [Sparkfun Starter Tutorials](https://learn.sparkfun.com/tutorials/where-do-i-start#starter-tutorials)
+ [Adafruit Learning System](http://www.ladyada.net/learn/arduino/)
+ [All About Circuits](http://www.allaboutcircuits.com/textbook/direct-current/chpt-1/electric-circuits/)  
+ [Basic Concepts - MIT](https://www.youtube.com/watch?v=AfQxyVuLeCs)  
+ [Basic Concepts - NYU](http://engineering.nyu.edu/gk12/amps-cbri/pdf/Basic%20Electronics.pdf)  