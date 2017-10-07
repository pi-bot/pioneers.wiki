Lesson 1 explored basic electronics and physics and uses none of capabilities of the Raspberry Pi or the onboard micro-controller.   The PiBot takes advantage of two sophisticated and capable computer systems and both can be used to control and interact with any computer circuit you create. This lesson will cover how to control the LED circuit from both the Raspberry Pi and the embedded micro-controller and also explain a little of how they both work. 

Instead of taking power from the V+ power pin this next step will be to use one of the micro-controller pins as the power source. This then means we can control the power to the LED programmatically that will give a number of advantages as we will see. 

<img src="https://github.com/pi-bot/pioneers/blob/master/imgs/P1-2.png" width="100%" align="center">

## Connecting to the micro-controller
The micro-controller on the PiBot board is interfaced with directly from the Raspberry Pi operating system. The way to access it is to boot-up the Raspberry Pi and open the Arduino IDE from the desktop.  This is found first under the Raspberry Pi Icon (top-left) and then to under the Electronics Icon.(See screenshot below).  

<img src="https://github.com/pi-bot/pioneers/blob/master/imgs/2.png" width="100%" align="center">
 
From here we can open an existing program from going to **File>Examples>01.Basics>Blink**

<img src="https://github.com/pi-bot/pioneers/blob/master/imgs/3.png" width="100%" align="center">

The Sketch should contain the following code:

```
/*
  Blink: Turns an LED on for one second, then off for one second, repeatedly.

  This example code is in the public domain.
*/

int led =13

// the setup function runs once when you press reset or power the board
void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(led, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {
  digitalWrite(led, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(1000);                       // wait for a second
  digitalWrite(led, LOW);    // turn the LED off by making the voltage LOW
  delay(1000);                       // wait for a second
}
```

Whilst its worth looking at the code its really not a problem if you don't know what it all means. The full use and understanding of this code will be made in a follow on course **Learning C++ and programming with the PiBot**.

For now we are simply going to send this code to the PiBot micro-controller and verify that everything is working. To this all we have to do is click the **Upload** button (The right arrow icon, second to the right in the IDE menu bar) or select File>Upload from the drop-down menu.

Now look at the board.  If it's worked then the blue LED in the middle of the PIBot Graphic should be flashing.  If not then try and upload it again.  (Its common to require a couple of attempts to flash the micro).  

<img src="https://github.com/pi-bot/pioneers/blob/master/imgs/blink1.jpg" width="100%" align="center">
 
## Interacting with Components Programmatically 
Now that you have run the blink program and have verified your the Raspberry Pi's connection to the micro it's time to get your own circuit blinking.  

What do you think will be the easiest way to do this?  Like the learning of most technology it often makes a lot of sense to copy and modify rather than trying to do everything yourself.  This principle is at the core of the open-source software movement and is also the dominant principle used in technological development generally. 

You may have noticed that in the code the pin number assigned to the sketch is number 13 that is a standard number for the embedded leds on arduino compatible boards. In our circuit your LED is connected to Pin 20 (marked beside header) so lets try changing the pin number to that and see what happens.**N.B.** The code line that reads `int led =13` should now read `int led =3`. Once you've made the change save the file as a different name (e.g. myBlink1) and re-upload the sketch. 

<img src="https://github.com/pi-bot/pioneers/blob/master/imgs/compiler.png" style="width: 100%; margin: 0 auto;" >

Whilst we're on the subject of uploading now would be a good time to explain differences in the types of code that we'll be using with the PiBot. The code used earlier is a form of the **C++** language that is an universal language used everywhere from the source code for the Chrome Browser to mission critical military software. It is characteristically high performant and described as 'low level' in that it remains closer to the raw machine code used by computer processors. Unlike **Python** and many higher level languages its required to be **compiled** before it can be used. This means that it is essentially translated into something called **assembly language** code before being executed. This is then what happens when you upload a sketch in the Arduino IDE the same as shown in the diagram.

## Blinking with the Raspberry Pi

Whist it is very possible to programming in C++ on the Raspberry Pi (along with many other languages) Python is perhaps the most popular language used and promoted in education. Python is also one of the few truly universal programming languages and learning along with C++ is considered perhaps the best foundation you can receive in learning computer science today. In contrast to C++ Python is described as a *higher-level* language meaning that it is closer to human language than machine code and many consider easier to learn and start making use of.  For completeness then lets interact with our sketch from using Python on the Raspberry Pi.

We'll be using IDLE to write and and save our code on the Raspberry PI and please see this https://www.raspberrypi.org/documentation/usage/python/
guide that serves as a quick primer for this. 


```
import RPi.GPIO as GPIO ## Import GPIO Library
import time ## Import 'time' library.  Allows us to use 'sleep'

GPIO.setmode(GPIO.BOARD) ## Use BOARD pin numbering
GPIO.setup(8, GPIO.OUT) ## Setup GPIO pin 8 to OUT

## Define function named Blink()
def Blink(numTimes, speed):
    for i in range(0,numTimes): ## Run loop numTimes
        print "Iteration " + str(i+1) ##Print current loop
        GPIO.output(8, True) ## Turn on GPIO pin 8
        time.sleep(speed) ## Wait
        GPIO.output(8, False) ## Switch off GPIO pin 8
        time.sleep(speed) ## Wait
    print "Done" ## When loop is complete, print "Done"
    GPIO.cleanup()

## Prompt user for input
iterations = raw_input("Enter the total number of times to blink: ")
speed = raw_input("Enter the length of each blink in seconds: ")

## Start Blink() function. Convert user input from strings to numeric data types and pass to Blink() as parameters
Blink(int(iterations),float(speed))
```







The raspberry Pi has 28 IO pins to control whilst the onboard microcontroller has about 20. This guide will essentially show you how to control both the IP from the Pi And The microcontroller.

Microcontrollers are complete computer systems-on-a-chip designed for measurement, command, and control. In this first step we'll place  an illuminating LED into a circuit and use the microcontroller to control it. 
### Differences between the micro-controllers and full OS computers
Before making a circuit though lets look at the basic differences of the Raspberry Pi and arduino based micro-controller.

<img src="https://github.com/pi-bot/pioneers/blob/master/imgs/boxing-ring.png" width="100%" align="center">

The two computing elements in the PiBot represent two very different kinds of computers. The Raspberry Pi now in its third generation has four processing cores as well as a dedicated GPU (graphics processing unit) and 1 GB of memory. Its capable of being used as a regular desktop computer and feature a full Linux operating system with access to thousands of different software applications for pretty much anything you can think of. The Raspberry Pi system is multi-threaded and flexible running many software languages at several different levels. 

<img src="https://github.com/pi-bot/pioneers/blob/master/imgs/RPiVsArduino.png" width="100%" align="center">

The embedded micro-controller however is a different kind of system altogether. It is single core and only has 32KB of memory. Despite its smaller capacities its simplicity is its strength and there are many other advantages:

- **Robustness**  Micro-controllers are designed to be both stable and robust they can be extremely reliable as a result. The code you give to the micro can run indefinably for hours, months, years ... 
- **Low Power**  Micro-controllers are energy efficient and need far less power resources to run than full featured computers. 
- **Analog Inputs**  Six pins of the micro controller can be used for analog readings. This means it can take discrete readings of voltage instead of the binary digital on or off. This is useful for many sensors that give readings proportional to their voltage. (e.g. temperature sensor) . 



 

 <img src="https://github.com/pi-bot/pioneers/blob/master/imgs/RPi_Arduino_Love.png" width="100%" align="center">

 
   




 

