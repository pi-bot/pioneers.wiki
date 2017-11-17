# Pushing Buttons 

The button in the Kit represents a basic sensor and human interface device (HID). This guide introduces a circuit that incorporates the stand along button supplied with the E-kit. We'll also look at the topic of **bouncing** with switches. 

Firstly here is a basic circuit that incorporates the switch.

<img src="https://github.com/pi-bot/pioneers/blob/master/imgs/el-buttons1.jpg" width="100%">

The corresponding arduino sketch is found at **Examples>Electronics>Button.ino**

The code ensures that when ever the button is pressed the light comes on.  How might we add a bit more intelligence to this circuit?  Rather than needing to stand there and keep the button pressed why don't we make it so that one press lights the button and another press turns the light out.  This toggle effect is a good basic for lighting and other device control.  Can you think how this can be done in code? 

```
boolean toggleState = false; // initial state

...

if((newState != prevState) and (newState == LOW))
{
    // button has been pressed
    toggleState = !toggleState;
}
```
This snippet of code creates a toggle with the boolean variable of **toggleState** switches from True to False.  See how it works in the complete sketch of **ButtonSmart.ino**

## Contact Bouncing 

Using the ButtonSmart code example you should run into a problem the may surprise you.  This is the as a result of a phenomena called *contact bounce*.  To understand this lets see the voltage readings from a circuit whilst a regular button is pressed. 

<img src="https://github.com/pi-bot/pioneers/blob/master/imgs/switch-bounce-black-panel-mount-2.png" width="100%">

This shows that electrically when a button is pressed there chaotic and unpredictable state changes that happen on either defining edge of a button press.  The problem is that multiple state changes can be detected unless the issue can be negated. The basic technique to overcome bounce is to introduce time delays into the code that effectively filter out the fast transitory instability and at the defining boundaries of each button press. 

[in depth article](https://softsolder.com/2012/07/13/contact-bounce-why-capacitors-dont-fix-it/) on contact bounce and why this cannot be fixed by a capacitor. 

## Debouncing 

See the exercises for the basic sketch that demonstrates debouncing  **Examples>Electronics>ButtonDebounce.ino** and the completed ButtonSmart sketch with the inclusion of debouce: **Examples>Electronics>ButtonSmartDebounce.ino**

# Potentiometers

A potentiometer is another useful input device that gives an variable analogue reading.  The classic use-case you can image with the use of an audio mixing desk.  All the knobs that adjust the various levels can be thought of as potentiometers. In the associated code example the included hardware is used to vary the the brightness of an led (**Potentiometer.ino**) as well as the tone of the Piezo Buzzer (**Potentiometer2.ino**). The circuit for using the potentiometer is given below:

<img src="https://github.com/pi-bot/pioneers/blob/master/imgs/el-pot1.jpg" width="100%">


