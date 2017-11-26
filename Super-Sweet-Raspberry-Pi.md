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



The raspberry Pi has 28 IO pins to control whilst the on-board micro-controller has about 20. See the [PiBot pin mapping and Pin assignment reference](https://github.com/pi-bot/pioneers/wiki/PiBot-Pin-Mapping-%26amp%3B-Pin-Assignment) for a complete diagram and table of all the PiBots' IO.

Now that you have used both systems to operate an LED its worth looking at the key differences and advantages of each system.
 
   


