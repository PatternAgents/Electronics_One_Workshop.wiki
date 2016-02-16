# [Volatile and Non-Volatile Memory](https://en.wikipedia.org/wiki/Volatile_memory)

[Volatile Memory](https://en.wikipedia.org/wiki/Volatile_memory) is memory that needs to have power to function(to remember),
where [Non-Volatile Memory](https://en.wikipedia.org/wiki/Non-volatile_memory) is able to remember and retain it's contents without power.

Most computer memory systems use [Volatile Memory](https://en.wikipedia.org/wiki/Volatile_memory) as their main memory system, and they store a copy of that main memory on a hard disk or other [Non-Volatile Memory](https://en.wikipedia.org/wiki/Non-volatile_memory) when they go to [sleep or hibernate](https://en.wikipedia.org/wiki/Hibernation_(computing)). Most computer systems systems also contain some [Non-Volatile Memory](https://en.wikipedia.org/wiki/Non-volatile_memory), which they use to tell them what to do when they first get powered on. This [Non-Volatile Memory](https://en.wikipedia.org/wiki/Non-volatile_memory) usually contains the [BIOS](https://en.wikipedia.org/wiki/BIOS) (Basic Input Output System), that tells the computer how to read it's hard disk, and how to ["Boot"](https://en.wikipedia.org/wiki/Bootstrapping#Computing) the system.

[Non-Volatile Memory](https://en.wikipedia.org/wiki/Non-volatile_memory) types include [Flash Memory](https://en.wikipedia.org/wiki/Flash_memory),  [EEPROM](https://en.wikipedia.org/wiki/EEPROM), [SDCards](https://en.wikipedia.org/wiki/Secure_Digital), [FRAM](https://en.wikipedia.org/wiki/Ferroelectric_RAM), and [NVSRAM](https://en.wikipedia.org/wiki/NvSRAM). Most microcontrollers have some small amount of [Non-Volatile Memory](https://en.wikipedia.org/wiki/Non-volatile_memory), typically [Flash Memory](https://en.wikipedia.org/wiki/Flash_memory).

![mem](http://cdn.iopscience.com/images/0034-4885/75/7/076502/Full/rpp405779f01_online.jpg)

So what do some of these memory acronyms mean?

+ [RAM](https://en.wikipedia.org/wiki/Random-access_memory) Random Access Memory, reads and writes, typically volatile.
+ [ROM](https://en.wikipedia.org/wiki/Read-only_memory) Read-Only-Memory, non-volatile.

Then we have subtypes, that usually are based on a different manufacturing process.

+ [OTP](https://en.wikipedia.org/wiki/Programmable_read-only_memory) One-Time Programmable, you can write it exactly once, better get it right!
+ [UV]() Erases with Ultraviolet Light
+ [S or D](https://en.wikipedia.org/wiki/Random-access_memory#Types_of_RAM) Static or Dynamic(which needs to be ["refreshed"](https://en.wikipedia.org/wiki/Dynamic_random-access_memory#Refresh_rate))
+ [F](https://en.wikipedia.org/wiki/Ferroelectric_RAM) Ferrous - uses magnetic fields
+ [M](https://en.wikipedia.org/wiki/Magnetoresistive_random-access_memory) Magnetic - a different variety of magnetic storage
+ [P](https://en.wikipedia.org/wiki/Phase-change_memory) Phase Change Memory

As we get into more complex components, or chips, you will notice that their schematic symbols
are usually just a simple box or rectangle, with each of the pins labeled. In order to determine
the function, you'll need to refer to the [Data Sheet](https://en.wikipedia.org/wiki/Datasheet) for the actual component. Each component's function can be found by referencing the  [Data Sheet](https://en.wikipedia.org/wiki/Datasheet) for that part number. Check below if you would like some good tutorials about reading a [Data Sheet](https://en.wikipedia.org/wiki/Datasheet).

![memsym](https://www.ibiblio.org/kuphaldt/electricCircuits/Digital/04215.png)

# [Bits, Nibble, Bytes, and more](https://en.wikipedia.org/wiki/Byte)

A [bit](https://en.wikipedia.org/wiki/Bit), also known as a [Shannon](https://en.wikipedia.org/wiki/Information_theory), is the basic unit of information in computing and digital communications. A [bit](https://en.wikipedia.org/wiki/Bit) can have only one of two values, and may therefore be physically implemented with a two-state device. These values are most commonly represented as either a 0 or 1 (or LOW & HIGH, or FALSE and TRUE, etc.). The term [bit](https://en.wikipedia.org/wiki/Bit) is a [portmanteau](https://en.wikipedia.org/wiki/Portmanteau) of binary digit.

The byte is a unit of digital information that consists of eight bits.
 
![Bite](http://www.plcdev.com/files/plcdev/images/01-05%20word%20bytes%20bits.gif)


# [Lookup Tables](https://en.wikipedia.org/wiki/Lookup_table)

A telephone directory book is a large [Lookup Table](https://en.wikipedia.org/wiki/Lookup_table),
we access the phone number by looking up the person's name. In a electronic lookup table,
we program a memory to hold some function, and we use the address of the memory to access that function.

[Lookup Tables](https://en.wikipedia.org/wiki/Lookup_table) are very useful for creating functions using just basic components. For example, we can program a memory to act as a [Lookup Table](https://en.wikipedia.org/wiki/Lookup_table) for a [Sine Wave function](http://www.daycounter.com/Calculators/Sine-Generator-Calculator.phtml), an alternating current waveform. 

![sinewave](https://upload.wikimedia.org/wikipedia/commons/thumb/0/02/Simple_sine_wave.svg/320px-Simple_sine_wave.svg.png)

The amount of memory we can devote to holding a function, and the maximum speed we can read out that memory will determine how accurately we can create any arbitrary function. We' cover this more under Analog-to-Digital, and Digtial-to-Analog conversion. However, below you can see graphically how different a higher precision (16-bit) lookup table is from the blocky approximation of a low precision (3-bit) lookup table.

![digiwave](http://www.ni.com/cms/images/devzone/tut/1fig_qual.gif)

If we wanted to produce a Sine Waveform,
we would just need to count out the locations of the [Lookup Tables](https://en.wikipedia.org/wiki/Lookup_table) in order,
and send them to a Digital-to-Analog converter, which converts the raw digital numbers into an output voltage.

![DAC](http://image1.slideserve.com/2999751/example-function-generator-using-a-rom-and-a-dac-n.jpg)

This was exactly how early digital drum machines, like the [Linn Drum](https://en.wikipedia.org/wiki/LinnDrum) and the [Drumulator](https://en.wikipedia.org/wiki/E-mu_Drumulator) worked to make those great drum sounds of the '80's.
 
## [Next ->](https://github.com/PatternAgents/Electronics_One_Workshop/wiki/Microcontroller-Circuits)

-----------------------------------------------------
## Further (Links) ##
+ [Sparkfun Reading Data Sheets](https://www.sparkfun.com/tutorials/223)
+ [LogicHeads - Read a Data Sheet](https://www.youtube.com/watch?v=DZIFlV6wAZA)
+ [StackExahnge - Read a Data Sheet](http://electronics.stackexchange.com/questions/66643/how-to-read-and-understand-a-data-sheet)
+ [Ohm's Law - Animated](https://www.youtube.com/watch?v=axyT2TFvH_U)
+ [Ohms Law - Calculator](http://hyperphysics.phy-astr.gsu.edu/hbase/electric/ohmlaw.html#c1)
+ [Watts Law - Calculator](http://www.rapidtables.com/calc/electric/watt-volt-amp-calculator.htm)  
+ [Sparkfun Ohm's Law Tutorial](https://learn.sparkfun.com/tutorials/voltage-current-resistance-and-ohms-law)
+ [Sparkfun Starter Tutorials](https://learn.sparkfun.com/tutorials/where-do-i-start#starter-tutorials)
+ [Adafruit Learning System](http://www.ladyada.net/learn/arduino/)