
## Capacitors 
The capacitor is perhaps the second most fundamental and common component used in electronics (second only to the resistor).  If you look at any exposed printed circuit board, for instance the Raspberry Pi, it is likely that you will see capacitors of various sizes peppered all over it.  Essentially the capacitor stores electrical charge and is therefore used to regulate and filter the flow of current as well as voltage levels.  I'll leave other sources to go into the physics and applications in greater detail. The example script shows the charge carrying capacity in its use with a single led.  

There are many times of capacitors of various shapes and sizes.  The one supplied is know as an **electrolytic** capacitor and has a value of 22 uF (Micro Farads).


(https://en.wikipedia.org/wiki/Capacitor) 

(https://learn.sparkfun.com/tutorials/capacitors)



### Diodes
Diodes are an important building block used in electronics and also have practical uses as individual components. As they are relatively simple it's good to know and understand how they work first before trying to understand the more complicated transistor components. A basic introduction can be given as:

> A diode is a two-terminal electronic component that conducts current primarily in one direction (asymmetric conductance); it has low (ideally zero) resistance in one direction, and high (ideally infinite) resistance in the other. A semiconductor diode, the most common type today, is a crystalline piece of semiconductor material with a p–n junction connected to two electrical terminals. Semiconductor diodes were the first semiconductor electronic devices.[1](Electronics#baz) 

[create an anchor](#anchors-in-markdown)
 
[create an anchor](##anchors-in-markdown)

####Logic Gates

Simple digital logic gates, like the AND or the OR, can be built out of diodes.

For example, a diode two-input OR gate can be constructed out of two diodes with shared cathode nodes. The output of the logic circuit is also located at that node. Whenever either input (or both) is a logic 1 (high/5V) the output becomes a logic 1 as well. When both inputs are a logic 0 (low/0V), the output is pulled low through the resistor.



## Diode 2-input OR gate schematic

An AND gate is constructed in a similar manner. The anodes of both diodes are connected together, which is where the output of the circuit is located. Both inputs must be logic 1 forcing current to run towards the output pin and pull it high also. If either of the inputs are low, current from the 5V supply runs through the diode.

## Diode 2-input AND gate schematic

For both logic gates, more inputs can be added by adding just a single diode.

(https://learn.sparkfun.com/tutorials/diodes)


[![Link to diode video](https://img.youtube.com/vi/JNi6WY7WKAI/0.jpg)](https://www.youtube.com/watch?v=JNi6WY7WKAI)


## Potentiometer

A potentiometer is a useful input device that gives an variable analogue reading.  The classic use-case you can think of as as an audio mixing desk.  All the knobs that adjust the various levels can be thought of as potentiometers. In the associated code example the included hardware is used to vary the the brightness of an led (**Potentiometer.ino**) as well as the tone of the Piezo Buzzer (**Potentiometer2.ino**) . 
```
Potentiometer.ino
```


## Piezo Buzzer

```
PiezoBuzzer.ino
```
Also uses the tone constants defined in pitches.h.


### Transistors 

Transistors are rightly referred to as one of most significant inventions of the last century with their development enabling the explosive growth of computing and many other electronic technologies. Before transistors electronic amplification was made by valve components that were large, expensive to make, and relatively efficient. With the transistor electronic amplification and switching has become low-cost and miniaturized and they now represent the fundamental building block of modern electronics. (The latest iphone for example has over four billion transistors!)

The single transistor also remains useful in its own right and is commonly used for many applications of electrical amplification.  We will look at couple of examples in driving a high current LED as well as as DC motor. 

A transistor is a semiconductor device used to amplify or switch electronic signals and electrical power. It is composed of semiconductor material usually with at least three terminals for connection to an external circuit. A voltage or current applied to one pair of the transistor's terminals controls the current through another pair of terminals. Because the controlled (output) power can be higher than the controlling (input) power, a transistor can amplify a signal. Today, some transistors are packaged individually, but many more are found embedded in integrated circuits.


[![Link to transistor video](https://img.youtube.com/vi/sRVvUkK0U80/0.jpg)](https://www.youtube.com/watch?v=sRVvUkK0U80)


# baz

This is a test

# anchors in markdown

ther

## anchors in markdown

ther