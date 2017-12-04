
Machine vision (MV) uses the automated analysis of pixels to extract useful data. In robotics typical applications can be for face recognition (inc the reading of emotions),  object identification and tracking, and obstacle avoidance and navigation.  Machine vision is a term encompassing a large number of technologies, software and hardware products, integrated systems, actions, methods and expertise.[1](https://en.wikipedia.org/wiki/Machine_vision).

There are two main approaches for implementing Machine Vision on the PiBot
- Using [open cv](https://www.opencv.org) directly on the Raspberry Pi.
- Connecting with independent Machine Vision Modules 

Implementing machine vision is a big topic and is pretty involving if the subject is to be understand in any detail.  An aim is to implement a few couple of useful applications on the PiBot and please get involved if you would like to Pioneer these for the PiBot project. One example would be to have the robot follow a colored object. (involves basic identification of the object, extract its position in the image frame, and use this data to rotate the robot until the object is moved toward the center.)

## Machine vision with Open CV 
Open CV is a set of open source modules and libraries for implementing machine vision on the Raspberry Pi 3 and its HD camera. There are several guides on-line for installing and using this for things like face recognition.
 - [Raspbian Stretch: Install OpenCV 3 + Python on your Raspberry Pi](https://www.pyimagesearch.com/2017/09/04/raspbian-stretch-install-opencv-3-python-on-your-raspberry-pi/)
 - Ben Heck’s Guide to Auto Tracking Camera - [Pt1]()[pt1](https://www.youtube.com/watch?v=NxlqawCnX3s)
 [pt2](https://www.youtube.com/watch?v=ljNE1D995Wo),
 - [Raspberry Pi 3 For Computer Vision](http://bennycheung.github.io/raspberry-pi-3-for-computer-vision)

## Machine Vision using dedicated vision modules

Google is planning to release an impressive AIY project for machine vision that can be used to detect 
- people and pets
- facial emotions 
- 1001 common objects

This is available in the US only though the first release is limited. See [here]() if you'd like to get one. 

the Pixy is the best open source option out there and with its aim of being **robot vision made simple** it does a great job of that. [The website](http://www.cmucam.org/projects/cmucam5) is the best place to find out what it can o and how to integrate it with the arduino IO of the PiBot MCU or the Raspberry Pi. 

- [Object following with MBot](http://www.instructables.com/id/Object-Follower-Robot-with-MBot-Pixy/) can be learnt from and would be great it someone could port a similar approach for this to the PiBot.
- [Raspberry Pi Geek guide to Pixy](http://www.raspberry-pi-geek.com/Archive/2015/11/Exploring-the-Pixy-sensor-with-Mathematica)
- Using the same tech as the google aiy kit for machine vision through a usb module [movidius](https://www.techrepublic.com/article/how-to-give-your-raspberry-pi-state-of-the-art-computer-vision-using-intels-neural-compute-stick/)


