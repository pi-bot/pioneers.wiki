## Serial with Python 

As is standard with many programming languages reading and writing over serial interfaces in python is straight-forward. In this next step we will develop our robot navigation interface with the help of python. This will be to both improve the way commands for navigation are captured, as well as how they are sent using serial. 
 
### Improvements to navigation key capture

A better interface for moving the robot will be have the movement modes implemented (e.g. left, right, forward, back) whilst specific keys remain pressed down.  An obvious choice for this will be the directions keys of the keyboard. 

- **left arrow key** Whilst this key is pressed down the robot will turn to the left
- **right arrow key** Whilst this key is pressed down the robot will turn to the right
- **forward arrow key** Whilst this key is pressed down the robot will move forward 
- **backward arrow key** Whilst this key is pressed down the robot will move backwards 

In order to do this we will take advantage of the **pygame** python library.  Pygame is a set of modules for creating games in python. It is widely used and often because its libraries also have many uses outside of gaming.  Two general areas in which it excels worth mentioning is the creation of simple graphical user interfaces, and the capturing and use of tactile feedback.  For this guide we will focus on the latter. 

As you can imagine key-capture is an important area of computer game creation and the *Pygame* modules will be the simplest way for creating our robot navigation interface. As well as the key behavior described our more developed interface will also add some speed control into the U! through a selectible **speed multiplier**:
  
- *z* single speed 
- *x* double speed
- *c* triple speed 
- *d* FULL Speed 

The plan will be to be able to change the *speed mode* independently of the direction commands. 
TBC 

Code working just need to implement the sending of modes:


See [here](http://forum.arduino.cc/index.php?topic=196023.0) For someone wishing to do the same with the arduino and Raspberry Pi
