## Serial with Python 

As is standard with many programming languages reading and writing over serial interfaces in python is straight-forward. In this next step we will develop our robot navigation interface with the help of python. This will be to both improve the way commands for navigation are captured, as well as how they are sent using serial. 
 
### Improvements to navigation key capture

A better interface for moving the robot will be have the movement modes implemented (e.g. left, right, forward, back) whilst specific keys remain pressed down.  An obvious choice for this will be the directions keys of the keyboard. 

- **left arrow key** Whilst this key is pressed down the robot will turn to the left
- **right arrow key** Whilst this key is pressed down the robot will turn to the right
- **forward arrow key** Whilst this key is pressed down the robot will move forward 
- **backward arrow key** Whilst this key is pressed down the robot will move backwards 

In order to do this we will take advantage of the **pygame** python library.  Pygame is a set of modules for creating games in python. It is widely used and often because its libraries also have many uses outside of gaming.  Two general areas in which it excels worth mentioning is the creation of simple graphical user interfaces, and the capturing and use of tactile feedback.  For this guide we will focus on the latter. 

As you can imagine key-capture is an important area of computer game creation and the *Pygame* modules will be the simplest way for creating our robot navigation interface. As well as the key behaviour described our more developed interface will also add some speed control into the U1 through four selectable **speed modes**:
  
- **1** *25% power*: slow 
- **2** *50% power*: mid speed (default)
- **3** *75% power*: fast 
- **4** *100% power*: FULL Speed 

Review the commented **MovingAndShaking2.ino** sketch for the full details.  With this there are four more commands for now controlling the speed. There are also variables for balancing the speeds of the left and right motor. This is done by *trial and error* and by testing things out in practice you'll learn more about the control and behaviour of the motors. 

The corresponding python script: **pioneers/python/roboNavigator2.py** can be for an improved interface.

We will go back to controlling the motors in the next chapter.  This will be to use the in-built encoders to develop a sophisticated automated control system for navigation. For now this guide will continue to help you bring your robot to life with a guide to using **sound** with your robot. 