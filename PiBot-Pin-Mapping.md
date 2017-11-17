This section will help you know what all the IO pins for both the Raspberry Pi and the MCU are intended and used for. Importantly it will give you all the details you need in order to reference any IO pin in your code.

## Finding each IO pin on the PiBot Board

There are many IO pins for you to use and control on the PiBot and this overview will let you know exactly how to find each pin both physically on the board and also in your code. 

Where possible the the pin numbers as referenced in the software have been marked on the board next to each pin. Where this has not been possible the diagram below can be used to fill in the gaps: 

<img src="https://github.com/pi-bot/pioneers/blob/master/imgs/PinMapping-1.jpg" width="100%">


## Pin Mapping Table Details Explained
The following Pin Mapping Tables will let you know the following:

- **Sys. Addr.** This is the address number of the pin as used from the Operating System and software programs. This is the reference to assign pins in your code. 
- **Where to Find?** This gives you a physical reference to the pin. Each pin is broken out to a specific header. The red ones are for pins coming from the MCU and the red pins are coming from the Raspberry Pi. The **location map** below gives the reference number for each header.  Header 2 for example will be referenced as H2 in the table.  A pin with the location *H2-3* is found on the Header 2 and is the 3rd pin across. The pins may also be connected to specific bits of hardware and this is also indicated in the table.  (e.g. the MCU pin 20 is connected to the left motor encoder etc.) 
- **Intended Use** This is the intended use for each pin.  You will see that many pins can be used generally for either input or outputs and its up to you how and what you use the pin for. 
- **Special Function** Finally many pins have specific special functions and these are also detailed in the tables. This includes specific use in the PiBot such as Audio Output as well as use in I2C or Serial Interfacing.    


## MCU Pin Mappings 

|  **Sys. Addr.** | **Where to find?** | **Intended Use ** | **Special Functions** |
|  :------: | :------: | :------: | :------: |
|  3 | H1-2, (ENC-2A) | Interupt for left encoder + Gen IO | PWM, INT1 |
|  4 | H3-1 | Gen IO +  Serial Inteface |   |
|  5 | Servo2 | Servo (or other 3 pin device) + PWM | PWM |
|  6 | Servo1 | Servo (or other 3 pin device) + PWM | PWM |
|  7 | H2-1, (D-RM) | Direction for Right Motor + Gen IO |  |
|  8 | H1-5, (D-LM) | Direction for Left Motor + Gen IO |  |
|  9 | H1-4, (PWM-LM) | Speed Control Left Motor + Gen IO | PWM |
|  10 | H2-2, (PWM-RM) | Speed Control Right Motor + Gen IO | PWM,SS0 |
|  11 | H3-2(MOSI) | Gen IO +  Serial Inteface | PWM,MOSI0 |
|  12 | H3-3(MISO) | Gen IO +  Serial Inteface | MISO0 |
|  13 | H3-4, (SCK0) | Gen IO +  Serial Inteface | SCK0 |
|  20,A6 | H1-3, (ENC-1B) | left Encoder + Gen IO | Analog |
|  21,A7 | H2-3, (Enc-2B) | right Encoder + Gen IO | Analog |
|  14,A0 | U 3  | Receive pin for ultrasound  + Gen IO | Analog |
|  15,A1 | H5-3, Neopixel | Driviing onboard Neopixels + Gen IO | Analog |
|  16, A2 | H5-2, Button | onboard Button + Gen IO | Analog |
|  17, A3 | U 2  | Send pin for ultrasound  + Gen IO | Analog |
|  18, A4 | H3-5, (SDA0) | Gen IO + I2C interface | SDA0, Analog |
|  19, A5 | H3-6, (SCL0) | Gen IO + I2C interface | SCL0, Analog |
|  - | RST-Button + Pi Pin 7 | MCU Reset Pin (Controlled by button or Pi) | Reset Pin |
|  - | RX0 | Main Serial Interface with Pi | Serial Coms with Pi |
|  - | TX0 | Main Serial Interface with Pi | Serial Coms with Pi |
|  2 | H2-4, INT0(ENC-1A) | Interupt for right encoder + Gen IO | PWM,INT0 |

Please copy/paste or print this table for use as a reference when assigning pins in your code. 

## Raspberry Pi Pin Mappings 

|  **Sys. Addr.** | **Where to Find?** | **Intended Use** | **Special  Function** |
|  :------: | :------: | :------: | :------: |
|  2 | H4-8 | I2C interfacing + General IO | SDA1, I2C |
|  3 | H4-9 | I2C interfacing + General IO | SCL1, I2C |
|  4 | H4-5 | Serial Interfacing + General IO | GPIO_GCLK |
|  14 | - | NOT EXPOSED (coms to MCU) | TXD0 |
|  15 | - | NOT EXPOSED (coms to MCU) | RXD0 |
|  17 | Button 2  | Onboard Button (B1) Input + General O |  |
|  18 | H4-6, Audio Left | Audio Output | PWM0 |
|  27 | Servo 3  | Servo ( or other 3 pin)  + Gen IO |  |
|  22 | Servo 6  | Servo ( or other 3 pin)  + Gen IO |  |
|  23 | Servo 4 | Servo ( or other 3 pin)  + Gen IO |  |
|  24 | Servo 5  | Servo ( or other 3 pin)  + Gen IO |  |
|  10 | H4-3  | Serial Interfacing + General IO | SPI_MOSI |
|  9 | H4-2 | Serial Interfacing + General IO | SPI_MISO |
|  25 | LED, (nr B2) | Controlling onboard LED + General IO |  |
|  11 | H4-4, SCLK | Serial Interfacing + General IO | SPI_CLK |
|  8 | H4-1, CE0 | Serial Interfacing + General IO | SPI_CE0_N |
|  7 | - | NOT EXPOSED  | (Resetting MCU) |
|  5 | S2-2 | Stepper Control (S2) |  |
|  6 | S2-3 | Stepper Control (S2) |  |
|  12 | S2-4 | Stepper Control (S2) |  |
|  13 | S2-5 | Stepper Control (S2) |  |
|  19 | H4-7, Audio Right | Audio Output | PWM1 |
|  16 | S1-2 | Stepper Control (S1) |  |
|  26 | S1-3 | Stepper Control (S1) |  |
|  20 | S1-4 | Stepper Control (S1) |  |
|  21 | S1-5 | Stepper Control (S1) |  |

Please copy/paste or print this table for use as a reference when assigning pins in your code.

* **N.B.** There is a single misprint on the PCB board.  Near the Stepper Motor Header S1 *1* should say *16*.

