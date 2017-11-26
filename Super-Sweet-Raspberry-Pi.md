Whist it is very possible to program in C++ on the Raspberry Pi (along with many other languages), Python is perhaps the most popular language that is used and promoted for education with the Raspberry Pi. Python is also one of the few universal programming languages, and learning python along with C++, is considered an ideal foundation for learning computer science today. 

In contrast to C++, Python is described as a *higher-level* language, - meaning that it is closer to human language than machine code with a higher degree of technical abstraction. Many consider higher level languages such as python to be easier to learn and more effective for making useful applications quickly. 

With an environment for learning physical computing, robotics, and programming at both high and low levels the benefit with the PiBot is to offer a complete educational foundation and spring board for play.   

Let's now interact with our circuit by using Python on the Raspberry Pi.

## Blinking with the Raspberry Pi

<img src="https://github.com/pi-bot/pioneers/blob/master/imgs/step3.jpg" width="100%" align="center">

You can see that the only difference here is that the input signal is now coming from the red Raspberry Pi output labelled number **8**.
 
We'll be using IDLE to write and save our code on the Raspberry PI and please see this https://www.raspberrypi.org/documentation/usage/python/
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



The raspberry Pi has 28 IO pins to control whilst the on-board micro-controller has about 20. See the [PiBot pin mapping and Pin assignment reference] (https://github.com/pi-bot/pioneers/wiki/PiBot-Pin-Mapping-%26amp%3B-Pin-Assignment) for a complete diagram and table of all the PiBots' IO.

Now that you have used both systems to operate an LED its worth looking at the key differences and advantages of each system.

### Micro-Controllers Vs General Purpose Computing Systems

Micro-controllers are complete computer systems-on-a-chip designed for measurement, command, and control. Their use and needs are then very different from the kind of computer systems you'll find in a mobile phone, laptop, desktop or little computer like the Raspberry Pi.  These are all general purpose computers that aim be flexible in how they are used and what they are used for. 

<img src="https://github.com/pi-bot/pioneers/blob/master/imgs/boxing-ring.png" width="100%" align="center">

The two computing elements in the PiBot then represent two very different kinds of computers. The Raspberry Pi now in its third generation has four processing cores as well as a dedicated GPU (graphics processing unit) and 1 GB of memory. Its capable of being used as a regular desktop computer and feature a full Linux operating system with access to thousands of different software applications for pretty much anything you can think of. The Raspberry Pi system is multi-threaded and flexible running many software languages at several different levels. 

<img src="https://github.com/pi-bot/pioneers/blob/master/imgs/RPiVsArduino.png" width="100%" align="center">

The embedded micro-controller however is a different kind of system altogether. It is single core and only has 32KB of memory. Despite its smaller capacities its simplicity is its strength and there are many other advantages:

- **Robustness**  Micro-controllers are designed to be both stable and robust they can be extremely reliable as a result. The code you give to the micro can run indefinably for hours, months, years ... 
- **Low Power**  Micro-controllers are energy efficient and need far less power resources to run than full featured computers. 
- **Analog Inputs**  Six pins of the micro controller can be used for analog readings. This means it can take discrete readings of voltage instead of the binary digital on or off. This is useful for many sensors that give readings proportional to their voltage. (e.g. temperature sensor) . 

For robotic applications micro-controllers have always played an important role and for obvious reasons. At this time however more robot like systems are becoming viable replacements for multi-purpose systems and this trend is likely to make the combination or systems more and more normal.  Advances in voice and face recognition for example are making natural forms of communication work for general computing applications.  Mobile phones are also moving in this direction and its now standard for them to have dedicated micro-controllers inside to take care of specific sensor/actuator controls. 

Having both systems in the PiBot makes it possible to learn both these main areas of IT and computing as well as take advantage of them in many kinds of applications. The rest of the guide will now complete a command of the code and technology for the rest of the PiBot's Hardware. 
  
 <img src="https://github.com/pi-bot/pioneers/blob/master/imgs/RPi_Arduino_Love.png" width="100%" align="center">

 
   


