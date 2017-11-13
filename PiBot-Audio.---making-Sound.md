The PiBot has basic audio amplification and implements a re-route of the Raspberry Pi's native stereo output.  You should note that audio is a pretty raw implementation. Interference is evident as well as the physical limits of the speaker. It is in fact possible to an internal. That said the integration of amplifier and tweeter is useful for many different audio applications from rot speech to real-time music and playback.  This guide will guide how to get it working initially as well as configure some of its settings.

First thing to make sure that audio is coming out of the analogue min-jack port of the Raspberry Pi.  By default I have found that the audio is configured to be directed to through the HDMI cable.  

To redirect to analogue output use the following command:
```
sudo amixer cset numid=3 1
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

##Robot speech
There are several ways to implement robot speech on the PiBot. **Espeak** is my preferred option for offline and short messages, Google TTS I've found is best for speaking large amounts of text clearly, and there are other options for on-line services such as 

### Espeak
Espeak is currently the easiest way to get robot speech working and it has many options for customisation.  
```sudo apt-get install espeak ```

Speech can then be made from a command line using : `Espeak "hello I am a PiBot" ' 
There are many warning messages when used like this on the Raspberry Pi and a way to get rid of this is to direct the warning output to Null. E.G. 
```
sudo espeak "I can talk without any annoying messages!" 2>/dev/null
```
A more complete guide for using Espeak can be found [here](https://www.dexterindustries.com/howto/make-your-raspberry-pi-speak/)

### Google TTS 

There is a port to the Android google TTS engine that does a good job of translating text to speech clearly. Currently I can't see any way of customising the voice apart from altering the language settings (see `pico2way -man`)
```
sudo apt-get install libttspico-utils
pico2wave -w botSpeech.wav "Twiddledum Twiddle deee, I'm a robot 1 2 3." && aplay botSpeech.wav
```
You will notice that this software creates a wav file for every piece of speech uttered. This can be useful for repeated playbacks though may soon take up valueble space in other applications. It would be possible to store the files in memory or elsewhere and discard programmatically if needs be.

### next steps...
Google Assistant and Alexa systems from amazon can be implemented on the robot that can give good quality speech. What's more it can be used to control the system through speech. 

-  [Google SDK](https://developers.google.com/assistant/sdk/develop/python/)
-  [Alexa guide here] (https://lifehacker.com/the-simplest-way-to-build-a-raspberry-pi-powered-amazon-1794218212)
- https://oscarliang.com/raspberry-pi-voice-recognition-works-like-siri/
- https://github.com/cmusphinx/pocketsphinx-python
- https://www.raspberrypi.org/forums/viewtopic.php?t=166883
- https://github.com/watson-developer-cloud/raspberry-pi-speech-to-text
Be great if any pioneers wanted to tackle any of the above!




