## Step 1: Connection
Place the breadboard in the center of the PiBot board then begin this exercise by connecting the **V+** power pin (indicated by a (+) on the top-left pin-out) to the top-left pin of the breadboard. 
[[https://github.com/pi-bot/pioneers/blob/master/imgs/Pioneer0_bb.png|alt=piBot-step-0]]

### How does a breadboard work?
A breadboard allows you to make electronic circuits without soldering or making any permanent connections. It is ideal for making prototypes and testing designs. Underneath the cover of the breadboard are a number of metal strips that the pins of devices slot into.

<img src="https://github.com/pi-bot/pioneers/blob/master/imgs/breadBoard-1.gif" width="100%" alt="breadboard-construction-1">
Notice that the conductive strips of the breadboard repeat in vertical columns and that there is also an electrical break between the top of the breadboard and the bottom.  Each point of the breadboard can be addressed with the top rows being assigned the letter 'A' and rows descending through the alphabet all the way through to the last row represented by  'J'.  The columns are addressed from '1' on the far left all the way to '17'on the far right. 

## Step 2: Complete Connections 

Now that you understand how a breadboard works complete your first circuit with the following connections:
  
- a resistor connected from node B1 to B5. 
- an LED connected from C5 to C6 
- a black wire connected from D5 to F8 
- finally a wire connected from J8 to the Gnd Pin.

[[https://github.com/pi-bot/pioneers/blob/master/imgs/P1-1.png|alt=piBot-step-1]]

The V+ is the power supply pin for our circuit and if measured will be at a regulated 3.3V.  
The circuit [ground](https://en.wikipedia.org/wiki/Ground_(electricity)) marked **GND** completes the return path for the electric current and has a reference point of 0V. 

Before you add power and test the circuit please make sure that your LED is connected the right way round.  You may have noticed that each LED has a longer leg and this indicates it's positive pole. It's important to connected its longer leg (positive) to the **V+** side of the circuit and its shorter leg (negative) to **Gnd** side of the circuit.  The reason for this is in the components name- Diode. (LED an acronym for Light Emitting Diode). Diodes allow current to pass in  only one direction and we'll cover this in more detail later.  For now providing you LED's connected right your ready to turn your circuit on.   

#### Notes on Power 
The board can be powered either from: 
1. Its battery. Battery needs to be connected and charged and the switch moved to the right. 
2. Power through its onboard connector (5V supply to the mini- usb connector) 
3. Power through the Raspberry Pi (possible but NOT recommended)

The best option for these exercises is to power from its on-board connector. 

## So what's going on? 
Before moving ahead to more complex circuits there's already a great worth knowing about what you've created so far.    We'll look at this now as it will form the basic understanding of electronics that we can then progress from.  Firstly let's consider some of the basics on electricity itself.  Whist the true nature of electricity is actually very mysterious the technical description is that Electricity is the *flow of electric charge*. This typically means the flow of electrons through a metal conductor. Our circuit, for example, carries electricity with a continuous passage for electrons to flow through all its wires and components.  

Apart from having a continuous conductive route the other essential requirement for electrons to flow is having a voltage difference, or *electrical potential difference*,  between one side of the circuit and the other.  The purpose of the battery is to deliver a positively charged source that has an electrical potential difference and voltage difference in relation to the **Ground**. The Ground (**GND** for short) has a potential difference of 0V whilst the **V+** source has a electrical potential of ~ 3.3V.  When a circuit is then made between the **V+** and **GND** a flow of electrons is attracted to to the positively charged battery and a **current** of *electrical charge* will flow. 

A flow of electrons is useful because along the way all kinds of useful effects and changes can be made.  In our case the flow of electrons is causing the led to emit light but it could as easily be used to create sound, induce motion through magnetic fields, embody logic states and processing operations, channel communications, and many other kinds of physical effects. 

In robotics electrical flow can create all kinds of artificial intelligence and changes to the world that can be a lot of fun as well as useful. Lets now look at creating some basic artificial intelligence with lesson 2. 

