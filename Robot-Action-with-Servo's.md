Servo's are classic mechanical actuators used for rotations around a 180 degree arc. The servo supplied with the piBot are small and lightweight servo's that were developed originally for hobby aeroplane rudder controls. This servo works well to control the tilt mechanism of the camera in our robot. 
<p align="center">
<img src="https://github.com/pi-bot/pioneers/blob/master/imgs/servos.jpg" width="80%" align="center">
</p>

Both the Raspberry Pi and MCU can control servo's and this guide will show example code for both. By default the pan and tilt control is given to the Raspberry Pi as it is more straight-forward to co-ordinate with the camera. 

There are two sketches to demonstrate the control of the serve:
- **Servo1** uses the arduino **Servo library** for easy set up and control of the servo.
- **ServoControl** does not use a library and controls the servo from first principles using something called Pulse Width Modulation (PWM)

## Note on Using Libraries
A library is a set of functions that do the **heavy lifting** for a task and also take care of lower level considerations on your behalf. They are useful as they enable you to focus only on the parameters that you want to change in the device without needing to get involved in underlying details and issues. For the arduino useful libraries are usually open-sourced and public, and take advantage of wide use and tried and tested code. 

## Note on Using PWM
PWM or Pulse Width Modulation is the technique for altering the time that a digital pin remains on for signal control as well as the control of electrical power. Each digital pin can turn on or off very quickly and by turning the pin off and on for specific time periods and cycles.  The servo is one such device that uses the PWM value to determine the power and resultant angle turn of its motor and mechanism.  See [here](https://learn.sparkfun.com/tutorials/pulse-width-modulation) for a more complete explanation with illustrations. 
<p align="center">
<img src="https://github.com/pi-bot/pioneers/blob/master/imgs/pwm.JPG" width="80%" align="center">
</p>

## PWM on the Raspberry Pi
Where as most multi process general purpose CPU's would struggle to deliver consistent PWM signals specific techniques can be used with the Raspberry Pi in order for it to deliver PWM accurately.  Libraries and low level functions can be used to make this simple.  

For controlling the camera it makes sense to alter the tilt using Python so that the camera can be controlled at the same time.

```python
import RPi.GPIO as GPIO
import time

servo_pin = 18

# Tweak these values to get full range of servo movement
deg_0_pulse = 0.5   # ms (1)
deg_180_pulse = 2.5 # ms
f = 50.0   #50Hz = 20ms between pulses (2)

# Do some calculations on the pulse width parameters
period = 1000 / f # 20ms  (3)
k = 100 / period         # duty 0..100 over 20ms (4)
deg_0_duty = deg_0_pulse * k  # (5)
pulse_range = deg_180_pulse - deg_0_pulse
duty_range = pulse_range * k  # (6)

# Initialize the GPIO pin
GPIO.setmode(GPIO.BCM)
GPIO.setup(servo_pin, GPIO.OUT)  # (7)
pwm = GPIO.PWM(servo_pin, f)      
pwm.start(0)

def set_angle(angle):   # (8)
    duty = deg_0_duty + (angle / 180.0) * duty_range
    pwm.ChangeDutyCycle(duty)

try:
    while True:    # (9)
        angle = input("Enter angle (0 to 180): ")
        set_angle(angle)
finally:
    print("Cleaning up")
    GPIO.cleanup()
```
