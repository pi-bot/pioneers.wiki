<p align="center">
<img src="https://github.com/pi-bot/pioneers/blob/master/imgs/Serial-Start-Stop-R.gif" width="90%" align="middle">
</p>


## What is serial Communication?

Serial communication is the process of sending data sequentially *one bit at a time* over a communication *bus* or *channel*. The sub-system connecting the MCU and the Raspberry Pi is known as *UART* serial or a *Universal Asynchronous Receiver/Transmitter* device.  It is *asynchronous* as it does not require a clock signal to co-ordinate the sending and receiving of bytes.  Instead it uses a communication structure that employs the use of start and stop bits that are used to co-ordinate the sending and receiving of data. 


<p align="center">
<img src="https://github.com/pi-bot/pioneers/blob/master/imgs/synchronous_transmission1.jpg" width="90%" align="middle">
</p>

Just two signal lines are needed. The TXD **transmission** pin of the MCU is Connected to the RXD **receive** pin of the Raspberry Pi and vice versa.  This way there its possible to send data serially both ways. The **baud rate** is a measure of the data speed and for the PiBot this is set to be the maximum of **115200**. To give that some perspective that is about four A4 sheets of text per second, however, only about 1/10th of what would be required to stream something like audio. This is a reason why serial is generally used to communicate fairly light-weight data like commands and characters, whilst modern high-speed and parallel signal buses are preferred for other forms of data (e.g. audio-visual data and the internet.) 


### Raspberry Flavored Serial
The Raspberry Pi ver. 3 has two UART serial interfaces however one of these is intended for serial communication over bluetooth (/dev/ttyAMA0). In respect to this the PiBots MCU has been hardwired to /dev/ttyS0 UART interface of the Raspberry Pi. This is in fact a *mini-UART* interface and it has does have a couple of limitations. Firstly it does not have parity support (used for error detection) and its *baud rate* is determined from the system clock. (This means that if you configure a change in the CPU clock rate you'll interfere with the serial data coms). Practically speaking though neither of these limitation pose any real issues. 


### Serial on the MCU
We have already started using the serial functions for instance with reading the distances calculated from the Ultrasound sensor. The standard serial examples are provided in the **communications** example folder and please see these for the full use of serial functions for the MCU. As well as reading serial data in this chapter we will send commands over serial in order to interact with the robot. 

