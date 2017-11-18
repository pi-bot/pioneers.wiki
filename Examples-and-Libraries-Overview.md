
# Examples 
This replaces the default Arduino Examples Folder and focused on learning and development specifically with the PiBot. 

-**01-PiBotBasics** 
-**02-Electronics**
-**03-Analog**
-**04-Programming**
-**05-Communication**
-**06-PiBot-API**


The benefit is with creating an API between the Raspberry Pi and the MCU. The high speed serial interface can then be used to transport large amounts of data and commands. An obvious use case for this is to delegate navigation and position control to the MCU. From the Raspberry rather than sending low level commands to hardware (e.g. put left/right on for a given time interval, read encoder values, adjust speed and power to each motor etc) clean and simple higher level commands can be given. 
For instance (move forward 3 meters at 50% speed, and at a 14 degree angle, - let me know when you get there).




(https://playground.arduino.cc/Interfacing/Python)


## PyCmdMessenger

The message format is:

Cmd Id, param 1, [...] , param N;
Although the field separator ',' and command separator ';' can be changed

The library can

both send and receive of commands
Both write and read multiple arguments
Both write and read all primary data types
Attach callback functions any received command
The library supports any primary data types, and zero to many multiple arguments. Arguments can either be sent in plain text (to be human readable) or in binary form (to be efficient).