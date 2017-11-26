## Robot Speech

One of the most effective ways of human communication is through sound and robot speech has now made it possible to communicate through spoken languages.  Robot speech has advanced significantly in recent years and there are now many options ans solutions for the Raspberry Pi.

**Espeak** is my preferred option for offline and short messages, Google TTS I've found is best for speaking large amounts of text clearly, and there are other options for on-line services such as from google.

### Espeak
Espeak is currently the easiest way to get robot speech working and it has many options for customisation.  
```sudo apt-get install espeak ```

Speech can then be made from a command line using : `Espeak "hello I am a PiBot" ' 
There are many warning messages when used like this on the Raspberry Pi and a way to get rid of this is to direct the warning output to Null. E.G. 
```bash
sudo espeak "I can talk without any annoying messages!" 2>/dev/null
```
A more complete guide for using Espeak can be found [here](https://www.dexterindustries.com/howto/make-your-raspberry-pi-speak/)

### Google TTS 

There is a port to the Android google TTS engine that does a good job of translating text to speech clearly. Currently I can't see any way of customising the voice apart from altering the language settings (see `pico2way -man`)
```bash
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