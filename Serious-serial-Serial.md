


## Multiple Ways of Using Serial
As this page title implies there are several ways of communicating with the MCU over the Rasberry Pi's serial interface. The Arduino IDE has its own dedicated serial console for directing and you should have used this already for receiving serial data. You may have notice though that sending data is cumbersome with the need to press the UI button to send any data serially. 

In actual fact there are several ways to send and receive serial data through the Raspberry Pi's interfaces and we'll cover a couple of new ones here.

### From the Command Line
Any character or data can be sent to the MCU directly from the Linux command line. In order to test this please upload and run the **SerialFeedback.ino** example in the *examples* folder and open the Arduino IDE's serial console window. 

From a command line any textual input can be directed through the serial interface. For example:
```bash
sudo sh -c 'echo -n "Hi from Pi" >/dev/ttyS0'
```
We can also of course *pipe* any return value to the serial interface this way.

```bash
sudo date >/dev/ttyS0
```

We can also use some basic program structures:

```bash
while true;do sudo sh -c 'echo -n "Hello " >/dev/ttyS0';done
```
N.B. Use Ctrl+C to break out of the loop!
or:
```bash
for i in $(seq 1 10);do sudo sh -c 'echo -n "Hello again! " >/dev/ttyS0';sleep 0.5;done
```
Finally we also can easily write to serial in a bash script:

```bash
#!/bin/bash
for i in $(seq 1 5)
do
  echo -n "H" >/dev/ttyS0
  sleep 0.5
done
# Save this code as "sendh.sh", give it execute permissions with "chmod +x sendh.sh" and run with "sudo ./sendh.sh"
```

### Serial with Python 

As is standard with many programming languages reading and writing over serial interfaces in python is straight-forward. 

TBC 
```python
import serial
import time
import pygame

board = serial.Serial("\\.\COM3", 9600, timeout = 1)
time.sleep(2)

screen = pygame.display.set_mode([300,100])
screen.fill([255,255,255])
pygame.display.set_caption("Windows Controller")

def forward():
   board.write("F")
   print("Forward")
def backward():
   board.write("B")
   print("Backward")
def left():
   board.write("L")
   print("Left")
def right():
   board.write("R")
   print("Right")
def stop():
   board.write("S")
   print("Stop")

while 1:
   key = pygame.key.get_pressed()
   for event in pygame.event.get():
       if event.type == pygame.QUIT:
           break
       elif event.type == pygame.KEYDOWN:
           if event.key == pygame.K_w:
                   print"Forward"
                   forward()
           if event.key == pygame.K_a:
                   print"Left"
                   left()
           if event.key == pygame.K_s:
                   print"Backward"
                   backward()
           if event.key == pygame.K_d:
                   print"Right"
                   right()
           if event.key == pygame.K_ESCAPE:
                   break
       elif event.type == pygame.KEYUP:
                   print"Stop"
                   stop()
   pygame.display.update()
pygame.quit
```