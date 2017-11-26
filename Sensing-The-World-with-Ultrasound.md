An Ultrasound Module measures distance by *pinging* out a signal from one if its cone devices and detecting a reflection from its other cone. The **HC-SR04** unit supplied with the PiBot can measure distance from 2 to 400 cm and can be used for many kinds of robotics applications. 

<img src="https://github.com/pi-bot/pioneers/blob/master/imgs/ultra.jpg" width="100%" align="center">


The code example in the **01PiBotBasics** example folder demonstrates how to use the ultrasound from first principles. Meanwhile the **NewPing** Library examples shows how to use the module more simply taking advantage of the **NewPing** library.   

N.B. If you get strange output from the Serial monitor try and adjust the Baud rate. This needs to be the same in the monitor as has been set in the sketch. (either 9600 or 112000).

This [guide on instructables](http://www.instructables.com/id/Simple-Arduino-and-HC-SR04-Example/) demonstrates one useful way of using the ultrasound module in a robot. 

It would be great if a pioneer wanted to port and share the Instructables project specifically implemented on the PiBot. ( anyone?)

In the past I've used the sensor to demonstrate obstacle avoidance as a classic autonomous behavior example in robotics. This works by taking values of the sensor and forcing either turning or reversing motion when the distance value falls below a defined threshold.  If any Pioneer wants to give this ago as well and share their experience on this page that would be amazing!


