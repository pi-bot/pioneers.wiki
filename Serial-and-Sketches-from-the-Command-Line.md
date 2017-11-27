WIP !!!!!

Whilst the previous guide showed how to send serial to the PiBot MCU without the Arduino IDE this guide will demonstrate how to also upload sketches without the Arduino IDE. 


<p align="center">
<img src="https://github.com/pi-bot/pioneers/blob/master/imgs/gui-vs-command-line-800x400.jpg" width="90%" align="middle">
</p>


### Why no IDE?
As learners progress with the Raspberry Pi a typical progression is to start using window Graphical User Interfaces *less* and command line interfaces *more*.  One advantage of this is that actions can be completed over light-weight interfaces remotely (.e.g. over SSH) and this, in itself,  can be useful for controlling robots. Another key advantage is **automation**.  This is because whatever commands are given in the **CLI** can also be transposed and run in scripts. In addition, dynamic variables as well as programmatic structures, can be used in scripts, and this can further add automation or artificial intelligence.  We can now consider what implications this may have for creating and uploading firmware to the PiBot.

Firstly, as suggested it means that the firmware can be created and edited remotely over SSH.  Beyond though it also adds the plausibility of creating and uploading the MCU's firmware problematically. Whilst you may not see how this could be useful at this point, as you develop and understand your robot's firmware more I hope you can begin to see useful reasons that you may want to do this in the future. As an example for my current PiBot I've been considering various firmware modes that could be uploaded dynamically, perhaps through selection through a web interface, or perhaps as as result of sensor feedback that the MCU itself collects and passes on to the Raspberry Pi.

### Using Minicom

Minicom is a text-best serial User Interface that is popular and easy to use for both sending and receiving serial data.  Another benefit beyond the Arduino IDE's serial console is that it also has additional options available that can be  useful.  

before launching it upload the **SerialFeebackLoop.ino** to the MCU.  As an alternative from the Arduino IDE let's also do this from the command line. 


## Uploading Sketches from the Command Line


```bash 
sudo apt-get install arduino-mk && sudo pip install ino;
```
Here we will be using [ino](https://github.com/amperka/ino) in order to upload sketches from the command line. See [ino's quick start guide](http://inotool.org/quickstart) for further details. 

```bash
mkdir beep
cd beep
ino init -t blink
``` 
This builds a template taken from blink. Don't worry about doing this you'll see how to customise the firmware in the second sketch.
```bash
ino build
```
This prepares and builds the firmware files ready for upload. 
```bash
ino upload -p /dev/ttyS0
```
This uploads the sketch to the MCU.  Success will be confirmed by a blinking LED. 

#### Change the Sketch file
The firmware source file can now be edited:
```bash
nano src/sketch.ino
```

This can now be changed to the contents of **SerialFeebackLoop.ino**

```bash
sudo mv ~/pioneers/examples/03-ExtendingRobotPowers/SerialFeebackLoop.ino ~/sketchbook/beep/src/sketch.ino
```

The sketch can now be re-uploaded.
```bash
ino upload -p /dev/ttyS0
```