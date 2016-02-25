# <a name="Computer" href="https://en.wikipedia.org/wiki/Computer_architecture">Computer Architectures</a>

+ There are a wide variety of controller and computer architectures, as they have been refined and improved over time, and with changing technology. The two biggest drivers, IMHO were process technology (chips got smaller), and memory technology (memories got way bigger). In the beginning there was the [Von Neumann](https://en.wikipedia.org/wiki/Von_Neumann_architecture) computer architecture, which keep the programming information and the data itself in the same memory. This is because the amount of memory was small and very expensive (hundreds to thousands of bytes).

![cc](https://upload.wikimedia.org/wikipedia/commons/e/e5/Von_Neumann_Architecture.svg)

+ These early computers were designed with [VLIW](https://en.wikipedia.org/wiki/Very_long_instruction_word)  or Very Long Instruction Words, also know as [CISC](https://en.wikipedia.org/wiki/Complex_instruction_set_computing) or Complex Instruction Set Computers. The thinking at the time was memory was limited and expensive, so make each computer instruction do as much as possible with that limited amount of memory.

+ As memory started to become larger and less expensive, this spawned the [RISC](https://en.wikipedia.org/wiki/Reduced_instruction_set_computing) or Reduced Instruction Set Computers.
The thinking behind [RISC](https://en.wikipedia.org/wiki/Reduced_instruction_set_computing) was to simplify the computer and reduce the number of instruction to make it go faster. This required slightly more memory for the computer program,
but with the trend for increasing memory sizes, and decreasing memory costs, this now made sense.

## <a name="Harvard" href="https://en.wikipedia.org/wiki/Harvard_architecture">Harvard Architecture</a>

+ The Harvard architecture is a computer architecture with physically separate storage and signal pathways for instructions and data. The term originated from the Harvard Mark I relay-based computer, which stored instructions on punched tape (24 bits wide) and data in electro-mechanical relays. These early machines had data storage entirely contained within the central processing unit, and provided no access to the instruction storage as data. Programs needed to be loaded by an operator; the central processing unit could not initialize itself.

+ Today, most processors implement such separate signal pathways for performance reasons, but actually implement a modified Harvard architecture, so they can support tasks like loading a program from disk storage as data and then executing it.

![harvard](https://upload.wikimedia.org/wikipedia/commons/thumb/3/3f/Harvard_architecture.svg/320px-Harvard_architecture.svg.png)

+ Most of the computers, controllers, and micro-controllers we'll be talking about are [Harvard Architecture](https://en.wikipedia.org/wiki/Harvard_architecture), like the Arduino AVR, and the ARM Cortex microcontrollers.
Raspberry Pi, Beaglebone, etc. are all [Harvard Architecture](https://en.wikipedia.org/wiki/Harvard_architecture) processors.

# <a name="Microprocessor" href="https://en.wikipedia.org/wiki/Microprocessor">Microprocessor or Microcontroller</a>

+ There is not really a good distinction between a [Microprocessor](https://en.wikipedia.org/wiki/Microprocessor) and a  [Microcontroller](https://en.wikipedia.org/wiki/Microcontroller) other than size and performance ([Microcontrollers](https://en.wikipedia.org/wiki/Microcontroller) are generally smaller and less expensive). However, they both can run programs and interact with the real world using their input/output pins.

![ARM](http://images.anandtech.com/doci/5567/The_Total_Processor_Overview_Man_Oct11_WEB.jpg)


## <a name="Overview" href="https://en.wikipedia.org/wiki/Microcontroller">Microcontroller Overview</a>

+ A microcontroller is a small computer on a single integrated circuit containing a processor core, memory, and programmable input/output peripherals. Program memory (FLASH) is also often included on chip, as well as a typically small amount of RAM. Microcontrollers are designed for embedded applications, in contrast to the microprocessors used in personal computers or other general purpose applications consisting of various discrete chips and having an order of magnitude more memory.

+ Since this is intended to primarily be an electronics hardware primer for programmers, I'm not going to get into the specifics of the microprocessor Instruction Set Architectures, and how to write programs, as I'm assuming that you have some familiarity with that.  [There are already several good Arduino IDE introduction videos out there to watch](https://www.youtube.com/watch?v=jRqLFn9rDJs).

# <a name="SOC" href="https://en.wikipedia.org/wiki/System_on_a_chip">System-On-Chip</a>

+ A system on a chip or system on chip (SoC or SOC) is an integrated circuit (IC) that integrates all components of a computer or other electronic system into a single chip. It may contain digital, analog, mixed-signal, and often radio-frequency functions—all on a single chip substrate. SoCs are very common in the mobile electronics market because of their low power consumption. A typical application is in the area of embedded systems.
  
+ The contrast with a Microcontroller is one of degree. Microcontrollers typically have under 1MB of RAM (often just a few kilobytes) and often really are single-chip-systems, whereas the term SoC is typically used for more powerful processors, capable of running software such as the desktop versions of Windows and Linux, which need external memory chips (flash, RAM) to be useful, and which are used with various external peripherals

# <a name="SOM" href="https://en.wikipedia.org/wiki/Computer-on-module">System-On-Module</a>

+ [System-On-Module](https://en.wikipedia.org/wiki/Computer-on-module) or [Computer-On-Module](https://en.wikipedia.org/wiki/Computer-on-module) refers to a complete System on a small PCB board or module.
These generally include one or more  [System-On-Chip](https://en.wikipedia.org/wiki/System_on_a_chip) devices.
The new [Raspberry Pi Zero](https://www.raspberrypi.org/products/pi-zero/) is a good example of a [System-On-Module](https://en.wikipedia.org/wiki/Computer-on-module).

![zero](http://zdnet4.cbsistatic.com/hub/i/r/2015/11/30/2935b162-cf12-4153-a8f0-4d08beac88ec/resize/270xauto/bd836add2027339d707756c10181512f/pizero.jpg) 

# <a name="Popular" href="http://hackaday.com/2011/02/01/what-development-board-to-use/">Popular Microprocessor Architectures</a>

+ There are number of popular microprocessor architectures competing for market share in the embedded product and IoT space today, and we'll cover just a few of the most common ones.  
  
  * [AVR](https://en.wikipedia.org/wiki/Atmel_AVR) is a modified Harvard architecture, 8-bit, RISC, single-chip microcontroller, which is produced by Atmel. The AVR was one of the first microcontroller families to use on-chip flash memory for program storage, as opposed to one-time programmable ROM, EPROM, or EEPROM used by other microcontrollers at the time. When the [Arduino IDE](https://en.wikipedia.org/wiki/Arduino) was first introduced, the only microprocessor that it supported was the [AVR](https://en.wikipedia.org/wiki/Atmel_AVR).  For an example schematic using the Atmel AVR, have a look at the [Arduino Pro Board](https://www.arduino.cc/en/uploads/Main/Arduino-Pro-schematic.pdf), a minimal implementation for the Arduino IDE.
  * [ARM Cortex](https://en.wikipedia.org/wiki/List_of_ARM_microarchitectures)  is a modified Harvard architecture, 32-bit (and 64 bit now!), RISC, single-chip microcontroller, which is produced in a number of variations, by a number of chip manufacturers around the world; all of whom licensed the architecture from ARM limited. Atmel, TI, Freescale, Intel, and many others manufacture ARM microcontrollers. For an example schematic using an ARM Cortex, have a look at the [Maple](https://github.com/leaflabs/maple), a minimal implementation, and one of the very first for the Arduino IDE.
  * [X86](https://en.wikipedia.org/wiki/X86) is a modified Harvard architecture, of 8, 16, 32, and 64-bits, RISC, microprocessor, which is produced primarily by Intel and Advanced Micro Devices (AMD). It has been the basis for the IBM PC family, and used in later generation Apple MAC products as well. For an example schematic using the [X86](https://en.wikipedia.org/wiki/X86), have a look at the [Original IBM PC]([X86](http://www.retroarchive.org/dos/docs/ibm5160techref.pdf), one of the most popular personal computers.
  * [Quark](https://en.wikipedia.org/wiki/Intel_Quark) is a modified Harvard architecture, 32-bit, RISC, microprocessor, which is produced primarily by Intel. The Quark lacks support for SIMD instruction sets (such as MMX and SSE) and only supports embedded operating systems. Quark powers the Intel Edison and Galileo boards. Intel has developed the [MRAA](http://iotdk.intel.com/docs/master/mraa/edison.html) for supporting the [Arduino IDE](https://en.wikipedia.org/wiki/Arduino) with the Edison and Galileo boards. For an example schematic using the [X86](https://en.wikipedia.org/wiki/X86), have a look at the [Edison](http://www.intel.com/content/www/us/en/support/boards-and-kits/000005829.html), an [Quark](https://en.wikipedia.org/wiki/Intel_Quark) implementation for the Arduino IDE.
  * [ESP8266](https://en.wikipedia.org/wiki/ESP8266) is a modified Harvard architecture, 32-bit, RISC, microprocessor, which is produced by the Shanghai-based Chinese manufacturer, Espressif Systems. [ESP8266](https://en.wikipedia.org/wiki/ESP8266) is a low-cost Wi-Fi chip with full TCP/IP stack and a Tensilica Xtensa LX106 microprocessor. It is now supported in the Arduino IDE, as well as the Eclipse IDE. For an example schematic using the [ESP8266](https://en.wikipedia.org/wiki/ESP8266), have a look at the [TSOC-ESP8266](http://patternagents.com/projects/TSOC-ESP8266.html), an [ESP8266](https://en.wikipedia.org/wiki/ESP8266) implementation for the Arduino IDE.

## [Next ->](https://github.com/PatternAgents/Electronics_One_Workshop/wiki/Input-Output-Circuits)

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