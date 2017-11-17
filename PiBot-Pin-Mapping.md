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