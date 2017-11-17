This section will help you know what all the IO pins for both the Raspberry Pi and the MCU are intended and used for. Importantly it will give you all the details you need in order to reference any IO pin in your code.


## MCU Address Table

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
|  18, A4 | H2-5, (SDA0) | Gen IO + I2C interface | SDA0, Analog |
|  19, A5 | H2-6, (SCL0) | Gen IO + I2C interface | SCL0, Analog |
|  - | RST-Button + Pi Pin 7 | MCU Reset Pin (Controlled by button or Pi) | Reset Pin |
|  - | RX0 | Main Serial Interface with Pi | Serial Coms with Pi |
|  - | TX0 | Main Serial Interface with Pi | Serial Coms with Pi |
|  2 | H2-4, INT0(ENC-1A) | Interupt for right encoder + Gen IO | PWM,INT0 |


## Raspberry Pi Pin Mappings 

|  **Sys. Addr.** | **Where to Find? ** | **Default Config** | **Intended Use** | **Special  Function ** |
|  :------: | :------: | :------: | :------: | :------: |
|  2 | H4-8 | GPIO 2 | I2C interfacing + General IO | SDA1, I2C |
|  3 | H4-9 | GPIO 3 | I2C interfacing + General IO | SCL1, I2C |
|  4 | H4-5 | GPIO 4 | Serial Interfacing + General IO | GPIO_GCLK |
|  14 | - | GPIO 14 | NOT EXPOSED (coms to MCU) | TXD0 |
|  15 | - | GPIO 15 | NOT EXPOSED (coms to MCU) | RXD0 |
|  17 | Button 2  | GPIO 17 | Onboard Button (B1) Input + General O |  |
|  18 | H4-6, Audio Left | PWM0 | Audio Output |  |
|  27 | Servo 3  | GPIO 27 | Servo ( or other 3 pin)  + Gen IO |  |
|  22 | Servo 6  | GPIO 22 | Servo ( or other 3 pin)  + Gen IO |  |
|  23 | Servo 4 | GPIO 23 | Servo ( or other 3 pin)  + Gen IO |  |
|  24 | Servo 5  | GPIO 24 | Servo ( or other 3 pin)  + Gen IO |  |
|  10 | H4-3  | GPIO 19 | Serial Interfacing + General IO | SPI_MOSI |
|  9 | H4-2 | GPIO 9 | Serial Interfacing + General IO | SPI_MISO |
|  25 | LED, (nr B2) | GPIO 25 | Controlling onboard LED + General IO |  |
|  11 | H4-4, SCLK | GPIO 11 | Serial Interfacing + General IO | SPI_CLK |
|  8 | H4-1, CE0 | GPIO 8 | Serial Interfacing + General IO | SPI_CE0_N |
|  7 | - | GPIO 7 | NOT EXPOSED  | (Resetting MCU) |
|  5 | S2-2 | GPIO 5 | Stepper Control (S2) |  |
|  6 | S2-3 | GPIO 6 | Stepper Control (S2) |  |
|  12 | S2-4 | GPIO 12 | Stepper Control (S2) |  |
|  13 | S2-5 | GPIO 13 | Stepper Control (S2) |  |
|  19 | H4-7, Audio Right | PWM1 | Audio Output |  |
|  16 | S1-2 | GPIO 16 | Stepper Control (S1) |  |
|  26 | S1-3 | GPIO 26 | Stepper Control (S1) |  |
|  20 | S1-4 | GPIO 20 | Stepper Control (S1) |  |
|  21 | S1-5 | GPIO 21 | Stepper Control (S1) |  |

* **N.B.** There is a single misprint on the PCB board.  Near the Stepper Motor Header S1 *1* should say *16*.

