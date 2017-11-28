<img src="https://github.com/pi-bot/pioneers/blob/master/imgs/PID-quad.jpg" width="100%">

A **P**roportional **I**ntegral **D**erivative controller is a common method for controlling robots and it's particulary important for people without knowledge of control theory.  The PID controller calculation/algorithm incorporates three constant parameters, and accordingly is sometimes called three-term control: 

- **Proportional** (P) The proportional term is typically the error. This is usually the distance you want the robot to travel, or perhaps a temperature you want something to be at. The robot is at position A, but wants to be at B, so the P term is A – B.
- **Integral** (I) The integral term is the accumulation of past errors over time (t). For example, your robot continually is on average off by a certain amount all the time, the **I** term will catch this. Lets say at **t1** (time 1) the error was *A*, at **t2** it was *B*, and at **t3** it was *C*. The integral term would be **A/t1 + B/t2 + C/t3**.
- **Derivative** (D) The derivative term is the change of error over time (t). For example, the error was **C** before and now its **D**, and *t* time has passed, then the derivative term is **(C-D)/t**. (tip: Use the timer on your micro-controller to calculate the time passed.)

The weighted sum of these three actions is used to adjust the process via a control element such as the position of a control valve, a damper, or the power supplied to a heating element.  For the piBot's navigation the control factor is the power supplied to the left and right motor. 

### PID Controller Explained
There are a few terminology you should know before we proceed.

**Error** – The error is the *measured amount* at which your system is away from a target value. For example, if your robot is going 3 mph but you want it to go 2 mph, the error is 3 mph-2 mph = 1 mph. Or suppose your robot is located at x=5 but you want it at x=7, then the error is 2. A control system cannot do anything if there is no error – think about it, if your robot is doing what you want, it would not need control!

**Constant (gain)** – Each term (P, I, D) needs to be tweaked in your code. There are many variables about your robot that may be difficult to model mathematically. This is typical of many dynamic systems and the point with PID is that you don't have to model the variables mathematically, you just need to discover the values that make it work.  Ground friction, motor inductance and noise , gear friction, etc.). Often it gives better results to just build a closed loop system, implement a control equation, then tweak the equation until it works properly. A tweak constant is just a guessed number that you multiple each term with. For example, **Kd** is the derivative constant. Ideally you want the tweak constant high enough that your settling time is minimal but low enough so that there is no overshoot.

#### Basic Equation

`Control Output = P*Kp + I*Ki + D*Kd`

#### programming_PID_curve
<img src="https://github.com/pi-bot/pioneers/blob/master/imgs/pid_stepres.jpg" width="100%">
The above curve shows what happens with varied  Integral constants and the below image for other various constants.
<img src="https://github.com/pi-bot/pioneers/blob/master/imgs/320px-Change_with_Kd.png" width="100%">

The graphic shows the classic PID behavior as its constants are adjusted and improved. The most optimal setting is the one that *settles* in the leas amount of time.  

The time it takes for this to happen is called the settling time. Shorter settling times are almost always better. Often times you might not design the system properly and the system will change so fast that it overshoots (bad!), causing some oscillation until the system settles.

There will also usually be some error band. The error band is dependent on how fine a control your design is capable of – you will have to program your robot to ignore error within the error band or it will probably oscillate. There will always be an error band, no matter how advanced the system.

To ignore acceptable error band, for example you can do this:
```
if error <= .000001 //subjectively determined acceptable
    then error = 0; //ignore it
The Effect of the Gains will result in something like this:
```

#### Complete PID Equation

Combining everything from above, here is the complete PID equation:

Actuator_Output = Kp*P + Ki*I + Kd*D

or in easy to understand terms:
```
Actuator_Output =
    Kp * (distance from goal) 
  + Ki * (accumulative error)
  + Kd* (change in error)
```

### Simplification
Often it is possible to create effective control systems without the Integral term or the Derivative term and its good practice to simplify systems if you can and it works practically. Often you may not need the integral term so you can just delete and ignore it. The only time you will need this term is when acceleration plays a big factor with your robot. If your robot is really heavy, or gravity is not on it’s side (such as steep hills), then you will need the integral term. Control without the integral term is commonly referred to as simply PD control.

There are also times when you do not require a derivative term, but usually only when the device mechanical stabilizes itself, works at very low speeds so that overshoot just does not happen, or you simply do not require good precision.

### Sampling Rate Issues
The sampling rate is the speed at which your control algorithm can update itself. The faster the sampling rate, the higher precision control your robot will have. Slower sampling rates will result in higher settling times and an increased chance of overshoot (bad). Sampling Rate is largely to do with micro-controller timer.

To increase sampling rate, you want an even faster update of sensor readings, and minimal delay in your program loop. It is good to have the robot react to a changing environment before it drives off the table, anyway.

The rule of thumb is that the sample time should be between 1/10th and 1/100th of the desired system settling time.

## The PID system in practice 

Enough theory! Please see the examples for working code examples for the PiBot. Be aware that you may need to tweak these for your own robot and at times the system may need to be tuned to stay accurate.  One common change is the difference in voltages as the battery is drained and different PID constant values may be needed dependent on the charge level. 
