The PiBot has basic audio amplifier and implements a re-route of the Raspberry Pi's native stereo output.  You should note that audio is a pretty raw implementation. Interference is evident as well as the physical limits of the speaker. It is in fact possible to an internal. That said the integration of amplifier and tweeter is useful for many different audio aplications from rot speech to real-time music and playback.  This guide will guide how to get it working initially as well as configure some of its settings.

```
sh -c "echo 'dtoverlay=pwm-2chan,pin=18,func=2,pin2=13,func2=4' >> /boot/config.txt"

``` 

This effectively reroutes the Raspberry Pi's native stereo audio signal to the two GPIO that feed the amplifier.

