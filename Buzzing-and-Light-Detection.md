This guide covers the use of the piezo buzzer actuator and the photo-resistor light sensor that are also included in the E-Kit. 

# Buzzing with a Piezo Buzzer
The piezo electric buzzer was developed mostly in Japan from the 1950's and became prolific in many electronic devices in the 1970's and 1980's. Versions now can be found at very low cost and can be used for signal generation, alarming, as well as very basic audio. What I mean by very basic audio you will be able to understand by following the sketch ** Examples>Electronics>PiezoBuzzer.ino**.

This sketch is an example of referencing the associated constants found in the separate file **pitches.h**

### Pioneer Challenge:
Try and take input from the arduiono's serial interface with the Raspberry Pi.  Keys on your remote keyboard can be used like a piano to play tunes on the robot's buzzer where ever it may be! 

# Light Detection with a Photo-resistor 

> A photoresistor (or light-dependent resistor, LDR, or photo-conductive cell) is a light-controlled variable resistor. The resistance of a photoresistor decreases with increasing incident light intensity; in other words, it exhibits photoconductivity. A photoresistor can be applied in light-sensitive detector circuits, and light-activated and dark-activated switching circuits.[1]

In the sketch **Examples>Electronics>LDR.ino** the photoresistor and potentiometer are used to set a threshold for turning a light on.  In practice many lighting systems can now be triggered or adjusted by light levels as well as time.  

### Pioneer Challenge:
[Here](http://www.instructables.com/id/Arduino-Flashlight-Following-Robot/) is a guide on how to create a light following robot. This requires sourcing and using 3 photo-resistors and 4 potentiometers in all. A great challenge would be for a Pioneer to create a light chasing PiBot and to share this adventure with fellow Pioneers. First Pioneer to post a successful mission to win PiBot points and prizes!



# references

**1** Reference texts have been sourced from [Wikipedia](https://en.wikipedia.org/wiki/Main_Page)