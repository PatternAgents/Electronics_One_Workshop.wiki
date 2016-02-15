+ A computer system is not very much use unless we can get [data in and out of it](https://en.wikipedia.org/wiki/Input/output). We do that with [General Purpose Inputs and Outputs](https://en.wikipedia.org/wiki/General-purpose_input/output), which allow us to interact with the outside world.

# [Pin Modes - In or Out?](https://www.arduino.cc/en/Reference/PinMode)

On most modern microprocessors, the pins can share a number of functions, they can often be [Analog](https://en.wikipedia.org/wiki/Analog_signal), [Digital](https://en.wikipedia.org/wiki/General-purpose_input/output), or one of several dedicated functions, like USB or Serial. Inside the Microprocessor address space, we have locations for Control Registers that control the operation of the device pins. The [Pin Mode](https://www.arduino.cc/en/Reference/PinMode) register of a pin determines what (internally to the microprocessor) connects to that pin. The [Pin Mode](https://www.arduino.cc/en/Reference/PinMode) register of a pin determines whether that pin acts as an input or an output or as some other function.

# [Pull-Up / Pull-Down]([internal pull-up resistor](https://en.wikipedia.org/wiki/Pull-up_resistor))

Most GPIO have the ability to enable an [internal pull-up resistor](https://en.wikipedia.org/wiki/Pull-up_resistor),
[internal pull-down resistor](https://en.wikipedia.org/wiki/Pull-down_resistor), or both. This allows us to use a simple switch or push-button to provide an input control to the microprocessor.

![pu](https://upload.wikimedia.org/wikipedia/commons/thumb/5/5a/Pullup_Resistor.png/220px-Pullup_Resistor.png)



## [Next](https://github.com/PatternAgents/Electronics_One_Workshop/wiki/Communications)

==========================
## Further (Links)

+ [pinMode Port Tip](http://allaboutee.com/2011/07/04/arduino-tip-1-data-direction-registers/)