Servo's are classic mechanical actuators used for rotations around a 180 degree arc. The servo supplied with the piBot are small and lightweight servo's that were developed originally for hobby aeroplane rudder controls. This serve well to control the tilt mechanism of the camera in our robot. 

Both the Raspberry Pi and MCU can control servo's and this guide will show example code for both. By default the pan and tilt control is given to the Raspberry Pi as it is more straight-forward to co-ordinate with the camera. 

The fist sketch uses direct code to adjust the PWM on the servo's data input to adjust it's angle.  The second sketch uses the the arduino servo library. A library is a set of functions that do the **heavy** lifting for a task and also take care of lower level considerations on your behalf. They are useful as they enable you to focus only on the parameters that you want to change in the device without needing to get involved in underlying details and issues. For the arduino useful libraries are usually open-sourced and public, and take advantage of wide use and corrections to any issues. 


