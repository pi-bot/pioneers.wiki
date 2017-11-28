## Intro to Audio
Sound is an immersive and diverse topic for robotics and covers everything from the capture and mimicry of human speech to the programatic creation of music.  On the subject of music creation I really want to promote [Sonic Pi](http://sonic-pi.net/) project, that uses the creation of sound in order to teach and learn programming. I aim to specific guides on sonic pi with the PiBot in the future. 

### Sound on the PiBot
The PiBot has basic audio amplification and implements a re-route of the Raspberry Pi's native stereo output.  You should note that audio has been included as a pretty raw implementation. Interference is evident as well as the physical limits of the speaker.  That said the integration of amplifier and tweeter is useful for many different audio applications from robot speech to real-time music and playback.  This guide will guide how to get it working initially as well as configure some of its settings.

N.B. audio-configuration is now automated using the **pioneers/config/configureArduino.sh** script. See this if you want to know how the Raspberry Pi is configured step by step. Also see  [here(https://www.raspberrypi.org/documentation/configuration/audio-config.md) for a full explanation for configuring the audio outputs. 


### Testing and configuring audio
Audio can now be tested with `speaker-test -t wav` in the **CLI** - command line interface.

Giving the command: `alsamixer' in a terminal window will also open a sound utility where the overall volume can be adjusted. 

## Robotic Sound

Various projects and technologies have been used to bring the streaming of music and music generally to the Raspberry Pi. Like the [Pi Music Box](http://www.pimusicbox.com/) (also see this related [Wired Article](http://www.wired.co.uk/article/tutorial-raspberry-pi-vintage-radio)on the Pi Music Box).  See [this](https://www.raspberrypi.org/documentation/usage/audio/) link also to find out more about the audio from the Raspberry Pi foundation. 

For simple robotic applications alot can be done by playing back snippets of sound programmatically and I let Pioneers find out about this apart from this guide. Some of the most interesting possibilities exist in robotic speech however and this is covered next. 





