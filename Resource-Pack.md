## Contents
* [Buying Models]()
* [Making Models]()
* [Converting Sounds]()
* [Combining Resource Packs]()


## Buying Models
I'll compile a list of links to models/modellers

## Making Models
Tutorial by Darkman_Bree

## Converting Sounds
Please follow the step CAREFULLY. Wrong file conversion can cause immediate CTD or can't work at all. Older version of Minecraft were loading sounds even you didn't follow the right step, but it's no longer true on newer version (v1.13+) of Minecraft.

Firstly, the sound file you are going to add must be:
* Ogg files (Don't worry, we will convert your .wav or .np3 anyway)
* Longer than 0.5 seconds (if the sound is < 0.5 seconds, try use audacity to add blank sounds to make it longer)
* Lowest bitrate possible
* The start of the sound file has to be NOT silent

We recommend using [Helium Converter](https://www.imploded.com/). Once you install, drag and drop your sound file(s) into the window, and hit "Output format" pull-down menu then select "Ogg". After that, hit "Encoder options..." button next to the pull-down menu, set "Compression" level to highest possible (in other words, worst quality/lowest bitrate), tick "Use normalization" and "Track normalization". The setting right before hit convert button should look like this:
![](https://i.imgur.com/ScGMMao.png)

## Adding Custom Sounds Into Resource Pack
Assuming you are using WeaponMechanics's resource pack, there should be "sounds" folder in assets/minecraft/sounds. In this tutorial, we are going to add another "shoot" sound so open up assets/minecraft/sounds/shoot folder and put the file(s) in there.

We also have to define the name of sound used in WeaponMechanics, Minecraft's vanilla commands, etc in order to make it work. Once you add the sound files(s), navigate to sounds.json (found in assets/minecraft). Open it using your prefered editor or even notepad. It should be look like this:
![](https://i.imgur.com/iA55ic5.png)



