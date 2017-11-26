### Using Minicom

Minicom is a text-best serial User Interface that is popular and easy to use.  Instead of using the Arduino IDE's serial interface the advantage of minicom is that it can be run over a command line interface remotely (over SSH) and also has a number of useful additional settings. 

before launching it upload the **SerialFeebackLoop.ino** to the MCU.  As an alternative from the Arduino IDE let's also do this from the command line. 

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