**P**ulse **W**idth **M**odulation or **PWM** is both a practical and general technique of electronics, as well as a common control mechanism for both sensors and actuators in robotics. 

For electronics PWM is used to control the amount of electrical power by reducing varying the amount of time that a signal is easier high(on) or low (off).  Its best described by way of a graphs:

<img src="https://github.com/pi-bot/pioneers/blob/master/imgs/Arduino-PWM-2.png" width="100%">

N.B. The PiBot is running at 3.3V (not the 5v indicated in the graphs above).

First thing to notice is that the **Duty Cycle** is used to describe the proportion of the cycle that the signal remains in the **on** or **high** position.  This means that it is exactly related to the power deliver.  (e.g. 25% duty cycle will be delivering 25% of power).

The speed that the signals move from on to off are faster than can be detected by the human eye and run at 490 Hz for the PiBots MCU.  (490 PWM cycles per second).  Only a few of the MCU can actually deliver PWM and see the [PiBot pin mapping and Pin assignment reference](https://github.com/pi-bot/pioneers/wiki/PiBot-Pin-Mapping-%26amp%3B-Pin-Assignment) that identifies all pins used for PWM.  

For the PiBot PWM is used for controlling several pieces of hardware including LED's, the DC motors, the robots servos as as well the audio interface. For the servo's specific PWM signals are used to give a specific angular rotation. 

Finally the above graphic shows how PWM is used to generate **analogue** values that are approximate voltages between V+ and Gnd.   Whilst this page has given a basic introduction to PWM please see a more comprehensive explanation on [wikipedia](https://en.wikipedia.org/wiki/Pulse-width_modulation). 

