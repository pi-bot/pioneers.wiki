These pages are for Pioneers who have received a Pioneers E-Kit. 

The E-Kit has been the most recent development in the project.  It enables the teaching and understanding of robotics from the very beginning and to integrate this known along with developing programming and more advanced robotic skills. It also enables anyone to easily create their own circuits and modifications with their PiBot and to extend and customise the system at will.

By going through the E-Kit you will learn about each component as well as its use in a circuit and significance to robotics. These wiki pages are not a complete learning course though they give useful tips and links to how to learn more from other sources.  







### Diodes
Diodes are an important building block used in electronics and also have practical uses as individual components. As they are relatively simple it's good to know and understand how they work first before trying to understand the more complicated transistor components. A basic introduction can be given as:

> A diode is a two-terminal electronic component that conducts current primarily in one direction (asymmetric conductance); it has low (ideally zero) resistance in one direction, and high (ideally infinite) resistance in the other. A semiconductor diode, the most common type today, is a crystalline piece of semiconductor material with a p–n junction connected to two electrical terminals. Semiconductor diodes were the first semiconductor electronic devices.[1](Electronics#references) 

In the water flow analogy it is similiar to a dam.
#### Logic Gates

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

# references

**1** Reference texts have been sourced from [Wikipedia](https://en.wikipedia.org/wiki/Main_Page)
