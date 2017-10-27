**Work in Progress**

Here is as overview of how the software systems work together. A big focus in 2018 is testing, and as a result we need a software system that supports testing easily and is moduler enough that the majority of components can be developed early on before the whole framework is completed.

Below is the currently proposed framework:

![test](https://github.com/UofSSpaceTeam/usst-docs/blob/master/software-arch/softwareArch.png?raw=true)

As you can see there are four conceptual layers to the system. First at the bottom is the "physical" layer which isn't software at all, just what I'm calling all physical devices that our software interacts with. That can be sensors, cameras, motors, servos, etc.

Because we want it to be easy to develop software components from a standard computer, we need another layer between the high level software and physical devices. This second layer is the "microcontroller" layer. Microcontrollers typically have built in hardware for measuring analog voltages or communicating over SPI or I2C, so are more suited to interacting with sensors and actuaters than your laptop. Microcontrollers will do the job of reading raw data from sensors, optionally doing preprocessing on the values, and sending that up to the next layer. Starting from this next layer, we are now dealing with software that runs on a standard computer (laptop, desktop, raspberry pi). Most of our microcontrollers will be connected to main computers with USB cables.

The third layer is the driver layer. This takes low level data from the microcontrollers and translates it to the robocluster system. Any interaction with devices that doesn't require a microcontroller can also happen here.

Finally, the "logic" layer is what handles most of the control and information processing. Data from sensors are fed into this layer in a format that is most convenient for the particular task that uses that sensor information.
TODO: finish explanation...