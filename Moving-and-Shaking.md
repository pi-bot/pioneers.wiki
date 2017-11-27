## Direct Control of the DC motors
The PiBot uses a dedicated **IC** that integrates an [H-Bridge](https://en.wikipedia.org/wiki/H_bridge) and allows simple control of the left and right motors.  The table shows the assignment of the MCU's pins to the motor controller:

|  **MCU pin** | **Spec. Pin Use** |  **Motor Controller Function** | **Signal** |
|  :------: | :------: | :------: | :------: |
|  8 | - | Direction for Left Motor | 0=Forward, 1=Backwards |
|  9 | PWM | Speed Control for Left Motor | 0-254(full speed) |
|  7 | - | Direction for Right Motor | 0=Forward, 1=Backwards |
|  10 | PWM | Speed Control Right Motor | 0-254(full speed) |



## Arduino Sketch for motor control

The idea is to crate a sketch that controls the movement of the robot according to key presses on the keyboard.  The DC motor library is to be used and this can take speed values for each motor from **-400** to **+400**. Negative numbers represent going backwards and **0** represents the stationary motor.

As a simple User Interface I decided that a the group of direction keys as well as the shift key above could be used in the following ways:

- **left arrow key** used to turn the robot to the left
- **right arrow key** used to turn the robot to the right
- **forward arrow key** used to move the robot forward 
- **backward arrow key** used to move the robot backward
- **shift key** used to STOP the robot 

A simple implementation of the user interface is found in sketch:

A more developed implementation is to add some speed control into the UI. This can be done by introducing a **speed multiplier**.  
- *z* single speed 
- *x* double speed
- *c* triple speed 
- *d* quadruple speed 


See [here](http://forum.arduino.cc/index.php?topic=196023.0) For someone wishing to do the same with the arduino and Raspberry Pi

Here is a piece of sketch that translates the input:
```c++
void loop()
{
 input = Serial.read();

 if (input == 'F') 
 {
     forward(); 
 }
 if (input == 'B')
 {
     backward();
 }
 if (input == 'L') 
 {
     left();
 }
 if(input == 'R')
 {
     right();
 }
 else
   stop();
}
```
This is where you can define the functions:

```
void forward()
{
 analogWrite(speedpinA,spead);//input a simulation value to set the speed
 analogWrite(speedpinB,spead);
 digitalWrite(pinI4,HIGH);//turn DC Motor B move clockwise
 digitalWrite(pinI3,LOW);
 digitalWrite(pinI2,LOW);//turn DC Motor A move anticlockwise
 digitalWrite(pinI1,HIGH);
}
```
  