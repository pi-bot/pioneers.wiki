Lesson 1 explored basic electronics and physics only. Lets now tap into some of the capabilities of the Raspberry Pi and the onboard micro-controller.   The PiBot takes advantage of two sophisticated and capable computer systems and both can be used to control and interact with any elctronics circuit you create. This lesson will cover how to control the LED circuit from both the Raspberry Pi and the embedded micro-controller and also explain a little of how they both work. 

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

Now look at the board.  If it's worked then the blue LED in the middle of the PIBot Graphic should be flashing.  If not then try and upload it again.  (Its common to require a couple of attempts to flash the micro (if it still doesn't work please troubleshoot in the forum)).  

<img src="https://github.com/pi-bot/pioneers/blob/master/imgs/blink1.jpg" width="100%" align="center">
 
## Interacting with Components Programmatically 
Now that you have run the blink program and have verified your the Raspberry Pi's connection to the micro it's time to get your own circuit blinking.  

What do you think will be the easiest way to do this?  Like the learning of most technology it often makes a lot of sense to copy and modify rather than trying to do everything yourself.  This principle is at the core of the open-source software movement and is also the dominant principle used in technological development generally. 

You may have noticed that in the code the pin number assigned to the sketch is number 13 that is a standard number for the embedded leds on arduino compatible boards. In our circuit your LED is connected to Pin 20 (marked beside header) so lets try changing the pin number to that and see what happens.**N.B.** The code line that reads `int led =13` should now read `int led =3`. Once you've made the change save the file as a different name (e.g. myBlink1) and re-upload the sketch. 

<img src="https://github.com/pi-bot/pioneers/blob/master/imgs/compiler.png" style="width: 100%; margin: 0 auto;" >

Whilst we're on the subject of uploading now would be a good time to explain differences in the types of code that we'll be using with the PiBot. The code used earlier is a form of the **C++** language that is an universal language used everywhere from the source code for the Chrome Browser to mission critical military software. It is characteristically high performant and described as 'low level' in that it remains closer to the raw machine code used by computer processors. Unlike **Python** and many higher level languages it is required to be **compiled** before it can be used. This means that it is essentially translated into something called **assembly language** code before being executed. This is what happens when you upload a sketch in the Arduino IDE just the same as shown in the diagram.

<img src="https://github.com/pi-bot/pioneers/blob/master/imgs/compiler.png" style="width: 100%; margin: 0 auto;" >



 

