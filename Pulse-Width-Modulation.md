**P**ulse **W**idth **M**odulation or **PWM** is both a practical and general technique of electronics, as well as a common control mechanism for both sensors and actuators. 

For electronics PWM is used to control the amount of electrical power by reducing varying the amount of time that a signal is easier high(on) or low (off).  Its best described by way of a graph:

<img src="https://github.com/pi-bot/pioneers/blob/master/imgs/ pwm.JPG" width="100%">

The speed that the signals move from on to off are faster than can be detected by the human eye and run at 490 Hz for the PiBots MCU.  (490 PWM cycles per second).  Only a few of the MCU can actually deliver PWM and see the [PiBot pin mapping and Pin assignment reference](https://github.com/pi-bot/pioneers/wiki/PiBot-Pin-Mapping-%26amp%3B-Pin-Assignment) that identifies all pins used for PWM.  

For the PiBot PWM is used for controlling several pieces of hardware including LED's, the DC motors, the robots servos as as well the audio interface. For the servo's specific PWM signals are used to give a specific angular rotation. 

