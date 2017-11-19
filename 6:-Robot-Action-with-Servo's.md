Servo's are classic mechanical actuators used for rotations around a 180 degree arc. The servo supplied with the piBot are small and lightweight servo's that were developed originally for hobby aeroplane rudder controls. This serve well to control the tilt mechanism of the camera in our robot. 

Both the Raspberry Pi and MCU can control servo's and this guide will show example code for both. By default the pan and tilt control is given to the Raspberry Pi as it is more straight-forward to co-ordinate with the camera. 

The fist sketch uses direct code to adjust the PWM on the servo's data input to adjust it's angle.  The second sketch uses the the arduino servo library. A library is a set of functions that do the **heavy** lifting for a task and also take care of lower level considerations on your behalf. They are useful as they enable you to focus only on the parameters that you want to change in the device without needing to get involved in underlying details and issues. For the arduino useful libraries are usually open-sourced and public, and take advantage of wide use and corrections to any issues. 

Code for the Raspberry Pi:

```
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
