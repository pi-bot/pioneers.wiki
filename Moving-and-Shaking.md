## Direct Control of the DC motors
The PiBot uses a dedicated **IC** that integrates an [H-Bridge](https://en.wikipedia.org/wiki/H_bridge) and allows simple control of the left and right motors.  The table shows the assignment of the MCU's pins to the motor controller:

|  **MCU pin** | **Spec. Pin Use** |  **Motor Controller Function** | **Signal** |
|  :------: | :------: | :------: | :------: |
|  8 | - | Direction for Left Motor | 0=Forward, 1=Backwards |
|  9 | PWM | Speed Control for Left Motor | 0-254(full speed) |
|  7 | - | Direction for Right Motor | 0=Forward, 1=Backwards |
|  10 | PWM | Speed Control Right Motor | 0-254(full speed) |

Motor control is therefore achieved through switching the direction pins on and off and sending varied PWM signals to the speed control pins to adjust each motors speed. In terms of code this will look something like: 

```c++
digitalWrite(8, HIGH);  // puts left motor is the forward direction
digitalWrite(7, LOW);   // puts right motor is the forward direction
analogueWrite(9, 255);  //  powers the left motor for maximum speed
analogueWrite(9, 0);    //  turns the power off to the left motor to stop its movement 
```

In the Arduino IDEs **examples** directory the **NoLib** example in the **PBmotorDriver** Library gives a full example of how movement to the robot can be given.  

The aim of this guide is to build on this knowledge and develop a way of the controlling the robots movement through key presses from the Raspberry Pi. 

## Creating a UI

The issue with the simple PiBot Motor Library examples is that the motion of the robot is hard-wired into MCU's firmware. 
How about we now create a UI that takes user input to move the robot around. In this way you will be able to navigate your robot much as you would a radio controlled car. 

The first step for this is to review the existing library functions and decide how to capture commands that will dictate the PiBot's movement.  

From the [PBmotorDrivers Documentation](https://github.com/pi-bot/PBmotorDriver) its clear that there are six functions for creating movement:

- `setLMpwr(int pwr)` Set the power factor and direction for the left motor.
  N.B. Power factors should be between -255 and 255. Reverse direction is achieved through negative values. The motors brake at supplied values of 0. 
- `setRMpwr(int pwr)` Set the power factor and direction for the right motor.
- `setPwrs(int LMpwr, int RMpwr)` Set power and direction for both motors.
- `stopLM()` Stops the left motor and is equivalent to setLMpwr(0).
- `stopRM()` Stops the right motor and is equivalent to setRMpwr(0).
- `stopM()` Stops both motor and is equivalent to setPwrs(0,0).

The purpose of the functions should be clear and you'll notice that the control of each motors direction has been abstracted through the use of negative values.  This means that any positive number will set motors in the forward direction and any negative numbers will set the motors in the reverse direction.  

We can then create a sketch that calls these functions based on character bytes received over the robots serial interface. A key map for control can be given as:

- **a** used to turn the robot to the left
- **d** used to turn the robot to the right
- **w** used to move the robot forward 
- **x** used to move the robot backward
- **s** used to STOP the robot 

The **examples>02_Robo2Life>MovingAndShaking1>MovingAndShaking1.ino** sketch shows a basic implementation of this simple UI.  Send it to your PiBot's MCU, open the IDE's serial console and see what you can do!

**N.B.** For obvious reasons this sketch is best run on battery power and through a remote desktop session to your PiBot. 

If you try this sketch you may notice a couple of issue with the UI.  Firstly in order to send the character commands you need to type command letters into the serial console input field and manually click send or press enter. You'll also see the robot will execute each command until it receives a new one.  For practical purposes you can see that a press of the **q** key can be used to escape the interactive loop of the sketch.  

In the next guide will look at other way of sending serial commands to the MCU and independent of the Arduino IDE's console. 


  