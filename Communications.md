+ Most Microprocessors have one or more dedicated Communications blocks, for more efficient data transfer than using the [General Purpose Input Output pins (GPIO) to communicate](https://en.wikipedia.org/wiki/Programmed_input/output).

## <a name="UART" href="https://en.wikipedia.org/wiki/Universal_asynchronous_receiver/transmitter">UART</a> 

+ A universal asynchronous receiver/transmitter, abbreviated UART, is a computer hardware device that translates data between parallel and serial formats. UARTs are commonly used in conjunction with communication standards such as RS-232, or RS-485. The universal designation indicates that the data format and transmission speeds are configurable.

+ A UART is usually an individual (or part of an) integrated circuit (IC) used for serial communications over a computer or peripheral device serial port. UARTs are now commonly included in microcontrollers.

+ UARTs can be used in one of several wiring configurations:
  * [Simplex]() - communication in one direction only.
  * [Full-Duplex](https://en.wikipedia.org/wiki/Duplex_(telecommunications)#Full-duplex) communication in both directions, at the same time. 
  * [Half-Duplex](https://en.wikipedia.org/wiki/Duplex_(telecommunications)#Half-duplex) - communication in both directions, but only one direction at a time.

![duplex](http://whatsupnew.com/wp-content/uploads/transmission-modes.jpg?w=320)


+ UARTs send their data in a serial stream, initiated by one or more "Start Bits", followed by 7,8, or 9 bits of data, and the one or more "Stop" Bits.

  ![tx](http://old.myhdl.org/lib/exe/fetch.php/projects:rs232image.png?w=320)

+ The speed at which the UART sends and receives data is referred to as the [Baud Rate](https://en.wikipedia.org/wiki/Symbol_rate), typically baud rates are 9600, 19200, 56700, and 115200; although almost any rate can be used, these rates correspond to multiples of common computer clock frequencies.

![baud](http://www.fiz-ix.com/wp-content/uploads/2013/02/SerialCommunication.png?w=320)

+ An Example connecting an Arduino UART to a Bluetooth Radio:
  ![](https://alselectro.files.wordpress.com/2014/10/ard.png)

## <a name="I2C" href="https://en.wikipedia.org/wiki/I%C2%B2C">I2C</a>

+ I²C (Inter-Integrated Circuit), pronounced I-squared-C, is a multi-master, multi-slave, single-ended, serial computer bus [invented by Philips/NXP](https://www.youtube.com/watch?v=qeJN_80CiMU). It is typically used for attaching lower-speed peripheral ICs to processors and microcontrollers.

+ I²C uses only two bidirectional open-drain lines, Serial Data Line (SDA) and Serial Clock Line (SCL), pulled up with resistors. Typical voltages used are +5 V or +3.3 V although systems with other voltages are permitted.

![i2cb](http://i.cmpnet.com/planetanalog/2009/08/C0442-Figure1.gif?w=320)

+ The I²C bus has either a 7-bit or a 10-bit (depending on the device used) address space. In Arduino, we will generally be using only 7 bit I2C addressing. 

+ Common I²C bus speeds are the 100 kbit/s standard mode and the 10 kbit/s low-speed mode, but arbitrarily low clock frequencies are also allowed. Recent revisions of I²C can host more nodes and run at faster speeds (400 kbit/s Fast mode, 1 Mbit/s Fast mode plus or Fm+, and 3.4 Mbit/s High Speed mode). 

+ [An Example connecting two Arduinos using I2C](https://www.arduino.cc/en/Tutorial/MasterReader):
  ![](https://www.arduino.cc/en/uploads/Tutorial/Master_Sender_bb.png)

+ Remember, I2C needs Pull-Up Resistors to work correctly. If the board or device you are using deosn't include them, you will need to add them to make the I2C bus function correctly. [Typically 4,700 Ohm resistors are used](http://www.ti.com.cn/cn/lit/an/slva689/slva689.pdf):

  ![](http://jvsoft.ru/xwiki/bin/download/Arduino/i2c+arduino+expansion/i2c.PNG)

## <a name="SPI" href="https://en.wikipedia.org/wiki/Serial_Peripheral_Interface_Bus">SPI</a> 

+ The [Serial Peripheral Interface](https://learn.sparkfun.com/tutorials/serial-peripheral-interface-spi) (SPI) bus is a synchronous serial communication interface specification used for short distance communication, primarily in embedded systems. The interface was developed by Motorola and has become a de facto standard. Typical applications include Secure Digital cards and liquid crystal displays.

![SPI](https://cdn.sparkfun.com/assets/f/f/e/5/8/52ddb2dbce395fae408b4568.png)

+ SPI devices communicate in full duplex mode using a master-slave architecture with a single master. The master device originates the frame for reading and writing. Multiple slave devices are supported through selection with individual slave select (SS) lines.

![](https://cdn.sparkfun.com/assets/8/f/f/6/5/50e5d529ce395f2f7a000000.png)

+ [An example connecting two Arduinos using the SPI bus](http://arduino-er.blogspot.com/2014/09/communication-betweeen-arduinos-using.html):
  ![](http://1.bp.blogspot.com/-zU87f12PPUk/VBsj5FQddcI/AAAAAAAALjk/pgTwDSbE5AY/s1600/Two_Uno_bb.png)

+ Remember to [place a pull-up resistor on the Chip Select](http://www.dorkbotpdx.org/blog/paul/better_spi_bus_design_in_3_steps) (CS), when using multiple slave devices.

## <a name="I2S" href="https://en.wikipedia.org/wiki/I%C2%B2S">I2S</a> 

+ I²S, also known as Inter-IC Sound, Integrated Interchip Sound, or IIS, is an electrical serial bus interface standard used for connecting digital audio devices together. It is used to communicate PCM audio data between integrated circuits in an electronic device. The I²S bus separates clock and serial data signals, resulting in a lower jitter than is typical of communications systems that recover the clock from the data stream. Despite the name, it is unrelated to the bidirectional I²C bus.

+ There isn't a lot of support for I2S on the original AVR (Arduino), but it is well supported by the [Teensy Audio](http://www.pjrc.com/teensy/td_libs_Audio.html), which I highly recommend if you want to work with audio.

## <a name="USB" href="https://en.wikipedia.org/wiki/USB">USB</a> 

+ USB, short for Universal Serial Bus, is an industry standard developed in the mid-1990s that defines the cables, connectors and communications protocols used in a bus for connection, communication, and power supply between computers and electronic devices. It is currently developed by the USB Implementers Forum.

+ USB was designed to standardize the connection of computer peripherals (including keyboards, pointing devices, digital cameras, printers, portable media players, disk drives and network adapters) to personal computers, both to communicate and to supply electric power. It has become commonplace on other devices, such as smartphones, PDAs and video game consoles. USB has effectively replaced a variety of earlier interfaces, such as serial and parallel ports, as well as separate power chargers for portable devices.

## [Next](https://github.com/PatternAgents/Electronics_One_Workshop/wiki/Protocols)

==========================
## Further (Links)

+ [NXP - Easy I2C Video](https://www.youtube.com/watch?v=qeJN_80CiMU)
+ [Sparkfun - Learn I2C](https://learn.sparkfun.com/tutorials/i2c)
