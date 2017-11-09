The PiBot has basic audio amplification and implements a re-route of the Raspberry Pi's native stereo output.  You should note that audio is a pretty raw implementation. Interference is evident as well as the physical limits of the speaker. It is in fact possible to an internal. That said the integration of amplifier and tweeter is useful for many different audio applications from rot speech to real-time music and playback.  This guide will guide how to get it working initially as well as configure some of its settings.

First thing to make sure that audio is coming out of the analogue min-jack port of the Raspberry Pi.  By default I have found that the audio is configured to be directed to through the HDMI cable.  

To redirect to analogue output use the following command:
```
sudo amixer cset numid=3 2
```
See [here](https://www.raspberrypi.org/documentation/configuration/audio-config.md) for a full explanation for configuring the audio outputs. 

To confirm the audio is output to the mini-jack I plugged in some headphones and turned the volume up.  Then I ran the test:
```
speaker-test -t wav
```

The next step is to re-assign the GPIO pins to direct audio to the onboard amplifier by: 
```
sudo sh -c "echo 'dtoverlay=pwm-2chan,pin=18,func=2,pin2=19,func2=2' >> /boot/config.txt"
``` 
The uses the **Device Tree** overlay protocol to reroute the the Raspberry Pi's native stereo audio signal to the two BCM pins that feed the amplifier (GPIO 18 and 19).

After a reboot it should be possible to now hear audio through the speaker. N.B. there is a physical micro-switch under the jst-sh connector on the right hand side of the board that needs to be switched towards the center to enable audio. (Warning switch is fragile !). 

## Testing and configuring audio
Audio can now be tested with `speaker-test -t wav`.

Giving the command: `alsamixer' in a terminal will open a sound utility where the overall volume can be adjusted. 

Here's a link to find out more about the audio:
https://www.raspberrypi.org/documentation/usage/audio/

##Robot speach
Espeak is currently the easiest way to get robot speech working.  `sudo apt-get install espeak' 

Speech can then be made from a command line using : `Espeak "hello I am a PiBot" ' 

It works however some warning errors are thrown.  This can be corrected (WIP)






