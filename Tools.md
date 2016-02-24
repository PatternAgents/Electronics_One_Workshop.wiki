# Development Tools

In electronics, we use a variety of development tools for different purposes. Some tools convert Schematic representations to Layout representations; others are used to create three-dimensional (3D) representations for mechanical models, used for making 3D printed cases and enclosures. For microprocessor firmware development there are many different tools to chose from. We'll briefly talk about some of the more common tools that you might encounter working on electronics and embedded microprocessor systems.

# Hardware Development Tools

## <a name="Schematics" href="https://en.wikipedia.org/wiki/Schematic">Schematics</a> and Layouts

The three(3) most popular [Schematic](https://en.wikipedia.org/wiki/Schematic) Tools you might encounter in the maker space are:

+ [EagleCad](https://en.wikipedia.org/wiki/EAGLE_(program)) is a popular commercial schematic capture and layout tool that runs on a number of different platforms, including Linux, Windows, and MAC/OS. [EagleCad](https://en.wikipedia.org/wiki/EAGLE_(program)) offers a free version that supports limited number of components and printed circuit board sizes, which makes it very popular with the Open Source Hardware Community, even though [EagleCad](https://en.wikipedia.org/wiki/EAGLE_(program)) itself is a closed source program.  Tools exist within [EagleCad](https://en.wikipedia.org/wiki/EAGLE_(program)) to create a bill of materials, artwork, Gerber files, and 3D views of the PCB and its components.  
  Most of the schematic diagrams you will see from Sparkfun, Adafruit, and others were created using the [EagleCad]  (https://en.wikipedia.org/wiki/EAGLE_(program)) package. If you are interested in learning it, check your local Hacker/Maker Space, they usually have an introductory class every few months. 

+ [KiCad](https://en.wikipedia.org/wiki/KiCad) is an open-source Schematic Capture and PCB Layout system.  It facilitates the design of schematics for electronic circuits and their conversion to PCB designs. [KiCad](https://en.wikipedia.org/wiki/KiCad) was originally developed by Jean-Pierre Charras, and features an integrated environment for schematic capture and PCB layout design. Tools exist within the package to create a bill of materials, artwork, Gerber files, and 3D views of the PCB and its components.

+ [Altium](https://en.wikipedia.org/wiki/Altium) is a popular commercial schematic capture and layout tool that runs on the Windows Operating System. It has a number of higher level, professional grade capabilities, including a better PCB router, mechanical modeling, and simulation support and is correspondingly more expensive to purchase.

# Software Development Tools

## <a name="Arduino" href="https://www.arduino.cc/">Arduino</a>

+ "Arduino" has been used to refer to the company named, [Arduino.cc](https://www.arduino.cc), as well as the [Arduino Hardware](https://www.arduino.cc/en/Main/Products) (Uno, Leo, Pro, Mini, etc.) as well as the [Arduino Software](https://www.arduino.cc/en/Main/Software); which can be very confusing to everyone in a discussion. So, if you want to speak with a bit more precision, please consider using terms like [Arduino Company](https://www.arduino.cc) for the company, [Arduino Software](https://www.arduino.cc/en/Main/Software) or [Arduino IDE](https://www.arduino.cc/en/Main/Software) to refer to the software tools, and call the specific Hardware you are using, such as the [Arduino Uno](https://www.arduino.cc/en/Main/ArduinoBoardUno), or [Arduino Pro](https://www.arduino.cc/en/Main/ArduinoBoardPro), or [Edison](http://www.intel.com/content/www/us/en/do-it-yourself/edison.html), etc.  by name. This is especially important if you are asking for help in an online forum or other dicussion group, so everyone understands exactly what you are asking about.
  
+ The [Arduino Company](https://www.arduino.cc) has already developed an [excellent introduction](https://www.arduino.cc/en/Guide/HomePage) to all things "Arduino".

+ The [Arduino Software](https://www.arduino.cc/en/Main/Software) can now support many different Hardware boards
 and different micro-processor instruction set architectures, beyond the original Atmel AVR microprocessor that it was developed for. In the [Arduino Software](https://www.arduino.cc/en/Main/Software) system, these are referred to as different [Cores](https://www.arduino.cc/en/Guide/Cores). You can add and remove different [Arduino Cores](https://www.arduino.cc/en/Guide/Cores) from the [Arduino Software](https://www.arduino.cc/en/Main/Software)
using the [Arduino Boards Manager](https://www.arduino.cc/en/Guide/Cores).

## <a name="mBed" href="https://www.mbed.com/en/">mBed</a>

+ The name [mbed](https://www.mbed.com/en/) was originally used for both a [hardware platform](https://developer.mbed.org/platforms/) and a [development system](https://www.mbed.com/en/) for internet-connected devices based on 32-bit ARM Cortex-M micro-controllers. The commercial project is collaboratively developed by ARM and its technology partners, and only supports ARM brand microprocessors. Like the [Arduino Software](https://www.arduino.cc/en/Main/Software) is now supports a number of different [hardware boards](https://developer.mbed.org/platforms/), known as [platforms]((https://developer.mbed.org/platforms/)), all of which use ARM brand microprocessors.

## <a name="Eclipse" href="https://en.wikipedia.org/wiki/Eclipse_(software)">Eclipse</a>

+ [Eclipse](https://en.wikipedia.org/wiki/Eclipse_(software)) is an integrated development environment (IDE), mostly written in, and developed for the JAVA Language. Using a Plug-In technology, the [Eclipse](https://eclipse.org/downloads/) IDE can add support for other languages, programming tools, visualization tools, and more. It is a highly extensible software development environment.
  
+ [Eclipse](http://help.eclipse.org/mars/index.jsp?nav=%2F0) has a good [getting started guide](http://help.eclipse.org/mars/index.jsp?nav=%2F0).  
  
+ [GnuArmEclipse](http://gnuarmeclipse.github.io/) plug-ins allow you to create, build, debug and in general to manage ARM and AArch64(PowerPC) projectswith the Eclipse framework. The plug-ins run on Windows, GNU/Linux and Mac OS X. It is being actively developed and used in a number of commercial projects.

## Combinations (Hardware and Software IDE)

One of the reasons that I mention the other [Software Integrated Development Environments](https://en.wikipedia.org/wiki/Integrated_development_environment), like Eclipse, is that you
might often see someone using them with [Arduino Hardware](https://www.arduino.cc/en/Main/Products),
instead of using the [Arduino Software](https://www.arduino.cc/en/Main/Software) to program them.

## [Next ->](https://github.com/PatternAgents/Electronics_One_Workshop/wiki/)

--------------------------------------------------------
## Further (Links) ##
+ [Mikroe - Intro to Microcontrollers](http://www.mikroe.com/chapters/view/64/chapter-1-introduction-to-microcontrollers/)
+ [Texas - Intro to ARM Cortex](http://users.ece.utexas.edu/~valvano/arm/outline1.htm)
+ [Farnell- Intro to ARM Cortex](https://www.youtube.com/watch?v=S2_KtA_6y80)
+ [Udemy - Intro to ARM Cortex M-3](https://www.udemy.com/arm-processor-a-to-z-introduction-part-1/)
+ [Schematic Symbols](https://www.fgc.edu/wp-content/uploads/2012/01/symbols-elect.pdf)
+ [TWSU - Intro to Arduino](https://www.youtube.com/watch?v=gv8oHPmdKMU)
+ [Sparkfun - Intro to Arduino](https://www.youtube.com/watch?v=jRqLFn9rDJs)
+ [JavaScript on Things (JSoT) Glossary](https://github.com/lyzadanger/JSoT)
+ [Sparkfun Starter Tutorials](https://learn.sparkfun.com/tutorials/where-do-i-start#starter-tutorials)
+ [Adafruit Learning System](http://www.ladyada.net/learn/arduino/)
+ [All About Circuits](http://www.allaboutcircuits.com/textbook/direct-current/chpt-1/electric-circuits/)  
+ [Basic Concepts - MIT](https://www.youtube.com/watch?v=AfQxyVuLeCs)  
+ [Basic Concepts - NYU](http://engineering.nyu.edu/gk12/amps-cbri/pdf/Basic%20Electronics.pdf)  
