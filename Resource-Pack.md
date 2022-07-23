## Contents
* [Buying Models](#Buying-Models)
* [Making Models](#Making-Models)
* [Converting Sounds](#Converting-Sounds)
* [Troublingshooting Sounds](#Troubleshooting-Sounds)

## Buying Models
I'll compile a list of links to models/modellers

## Making Models
Click on the following to be taken to a youtube video explaining how to create models using BlockBench, and
how to add them to a resource pack. 
[![image](https://user-images.githubusercontent.com/43940682/180582090-8082915e-a2d0-4b94-baa5-7b4eb7e1fe51.png)
](https://www.youtube.com/watch?v=g1dD7EGl99c)

## Converting Sounds
We recommend using [Helium Converter](https://www.imploded.com/). Once you install, drag and drop your sound file(s) into the window, and hit `Output format` pull-down menu then select `Ogg`. After that, hit `Encoder options...` button next to the pull-down menu, set `Compression` level to highest possible (in other words, worst quality/lowest bitrate), tick `Use normalization` and `Track normalization`. The setting right before hit `Convert` button should look like this:

![](https://i.imgur.com/ScGMMao.png)

## Adding Custom Sounds Into Resource Pack
Assuming you are using WeaponMechanics's resource pack, there should be "sounds" folder in assets/minecraft/sounds. In this tutorial, we are going to add another "shoot" sound so open up assets/minecraft/sounds/shoot folder and put the file(s) in there.

In order to use the sound in Minecraft and WeaponMechanics, we need to define a name for it. Once you add the sound files(s), navigate to sounds.json (found in assets/minecraft). Open it using your preferred editor or even notepad (Consider using 
[Visual Studio Code](https://code.visualstudio.com/download)). It should be look like this:

![](https://i.imgur.com/iA55ic5.png)

Let's say you made F2000 assault rifle and want to add `f2000.ogg` as firing sound and call the sound `shoot.f2000`. You should add:
```json
  "shoot.f2000":{
    "category": "master", 
  "sounds": [ "shoot/f2000" ]
  }
```
So it should look like this:

![](https://i.imgur.com/8jEzCSx.png)

If you are new to messing around .json files, make sure each section is ending with }, with final section in }. Using 
[Visual Studio Code](https://code.visualstudio.com/download) will help you do this automatically. 

## Troubleshooting Sounds
Firstly, try to play the sound using vanilla commands (The `/playsound` command). If you can hear you sound from `/playsound`, then the issue is probably in your config, not the sound itself. 

However, if `/playsound` does not play the sound:

1. Ensure the starting point of the sound file is NOT silent.
Install an audio editor like Audacity, and try zoom the very first part of the sound. If it has no level of sounds, Minecraft somehow treat it as "silent" sound files. Usually, removing first bit of sound will solve the problem.

2. Check the file name and/or sounds.json.
This one is rather commonly happening and in fact one of many famous trouble in resource pack, but try double check if your sound.ogg file name and sounds.json name is NOT using upper case letters or any symbols. Minecraft cannot recognize the file and name if you do. I know this is elemental, but surprisingly a lot of people uses upper case letters unintentionally and never even notice the mistake.

3. Make sure the sound is not shorter than 0.5 seconds. This is biggest trap for us, as I can easily assume you are going to add a lot of short sounds. Try check the length of sound files, and if you found a file in doubt, use [Audacity](https://www.audacityteam.org/) or something and add useless blank silent data into the sound file.

4. You converted the sound file using option of "lowest bitrate possible"
We have explained in [Converting Sounds]() but here we go again; make sure the bitrate is lowest possible.

### I updated Minecraft and resource packs, my sounds are now broken
Mojang likes to change how sounds work without telling anyone. For example, we could play higher bitrate sounds or 0.1 second sounds without issue until v1.12.x but they have applied more strict rules on custom sounds. It's an undocumented change so almost nobody noticed, including you, until now. We'll be sure to update this page for future updates (Last updated for 1.19). 

If you are absolutely sure that you have followed exact steps but still not make it work, [visit our Discord](https://discord.com/invite/ERVgpfg) and ping me (`Dotoo#2645`). We will see what we can do for you.