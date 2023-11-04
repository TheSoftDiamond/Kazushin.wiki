Once you've installed the bot, you will probably most likely want to do some post-setup.

## Setting up a VTuber/PNGtuber
You will want to have the following for best results:
* Any VTuber/PNGTuber software or anything that is capable to reacting to a specific audio device, or if your streaming software supports image reactions with audio, that could work as well. I personally use [Veadotube-mini](https://olmewe.itch.io/veadotube-mini), but you can pretty much use most softwares.
* Any Virtual audio device software, or an spare audio device that does not pick up any audio itself without audio being manually routed in. I personally use [VB-audio](https://vb-audio.com/Cable/).

On your operating system, you may need to change which audio device the VLC Media Player that Python creates sends audio to. In Windows 10 or above, this can be done in the Volume Mixer settings.

Make sure to have it on its own audio device, otherwise any other separate audio that comes in may activate the vtuber/pngtuber avatar falsely as if it was talking.

## Changing AI's Voice

Refer to [here](https://github.com/TheSoftDiamond/Kazushin/wiki/Changing-Voices) for more information on how to change voices.

## Setting up the Prompt

This is the fun part that allows you to determine how the bot should act when it replies. It can also be used to put information in that the bot should know (such as stream schedules, who you are, etc.). Generally speaking, your prompt should be as short as possible but still get the information you want across.