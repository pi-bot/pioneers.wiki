Lesson 1 explored basic electronics and physics and uses nothing of the power of the Raspberry Pi or PiBot micro-controller.   The PiBot takes advantage of two sophisticated and capable computer systems however, and both can be used to control and interact with any computer circuit you create. This lesson will cover how to control the LED circuit from both the Raspberry Pi and the embedded micro-controller and also explain a little of how they both work. 

Instead of taking power from the V+ power pin this next step will be to use one of the micro-controller pins as the power source. This then means we can control the power to the LED programmatically that will give a number of advantages as we will see. 

<img src="https://github.com/pi-bot/pioneers/blob/master/imgs/P1-2.png" width="100%" align="center">

### Connecting to the microcoller
The micro-controller on the PiBot board is interfaced with directly from the Raspberry Pi operating system. The way to access it is to but up the Raspberry Pi and open the Arduino IDE from the desktop.  

circuit is connected then to. TO BE CONTINUED

The one change in this lesson is to control the power of the leds from the on-boards computers IO pins instead of a constant power source. 


The raspberry Pi has 28 IO pins to control whilst the onboard microcontroller has about 20. This guide will essentially show you how to control both the IP from the Pi And The microcontroller.

Microcontrollers are complete computer systems-on-a-chip designed for measurement, command, and control. In this first step we'll place  an illuminating LED into a circuit and use the microcontroller to control it. 
### Differences between the micro-controllers and full OS computers
Before making a circuit though lets look at the basic differences of the Raspberry Pi and arduino based micro-controller.

<img src="https://github.com/pi-bot/pioneers/blob/master/imgs/boxing-ring.png" width="100%" align="center">

The two computing elements in the PiBot represent two very different kinds of computers. The Raspberry Pi now in its third generation has four processing cores as well as a dedicated GPU (graphics processing unit) and 1 GB of memory. Its capable of being used as a regular desktop computer and feature a full Linux operating system with access to thousands of different software applications for pretty much anything you can think of. The Raspberry Pi system is multi-threaded and flexible running many software languages at several different levels. 

<img src="https://github.com/pi-bot/pioneers/blob/master/imgs/RPiVsArduino.png" width="100%" align="center">

The embedded micro-controller however is a different kind of system altogether. It is single core and only has 32KB of memory. Despite its smaller capacities its simplicity is its strength and there are many other advantages:

- **Robustness**  Micro-controllers are designed to be both stable and robust they can be extremely reliable as a result. The code you give to the micro can run indefinably for hours, months, years ... 
- **Low Power**  Micro-controllers are energy efficient and need far less power resources to run than full featured computers. 
- **Analog Inputs**  Six pins of the micro controller can be used for analog readings. This means it can take discrete readings of voltage instead of the binary digital on or off. This is useful for many sensors that give readings proportional to their voltage. (e.g. temperature sensor) . 



 

 <img src="https://github.com/pi-bot/pioneers/blob/master/imgs/RPi_Arduino_Love.png" width="100%" align="center">

 
   




 

