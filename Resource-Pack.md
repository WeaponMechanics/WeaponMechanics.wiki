## Contents
* [Buying Models]()
* [Making Models]()
* [Converting Sounds]()
* [Combining Resource Packs]()


## Buying Models
I'll compile a list of links to models/modellers

## Making Models
Tutorial by Darkman_Bree

## Adding Custom Sounds
You can add your very own custom sounds into resource pack to use it via Minecraft's vanilla commands, WeaponMechanics, or even other plugin. To do so, you have to convert the sound you own into usable format in Minecraft.

Please read the steps CAREFULLY, as adding custom sounds is rather troublesome in some way.

## Converting Sounds
We recommend using [Helium Converter](https://www.imploded.com/). Once you install, drag and drop your sound file(s) into the window, and hit "Output format" pull-down menu then select "Ogg". After that, hit "Encoder options..." button next to the pull-down menu, set "Compression" level to highest possible (in other words, worst quality/lowest bitrate), tick "Use normalization" and "Track normalization". The setting right before hit "Convert" button should look like this:
![](https://i.imgur.com/ScGMMao.png)

## Adding Custom Sounds Into Resource Pack
Assuming you are using WeaponMechanics's resource pack, there should be "sounds" folder in assets/minecraft/sounds. In this tutorial, we are going to add another "shoot" sound so open up assets/minecraft/sounds/shoot folder and put the file(s) in there.

We also have to define the name of sound used in WeaponMechanics, Minecraft's vanilla commands, etc in order to make it work. Once you add the sound files(s), navigate to sounds.json (found in assets/minecraft). Open it using your prefered editor or even notepad. It should be look like this:
![](https://i.imgur.com/iA55ic5.png)

Let's say you made F2000 assault rifle and want to add "f2000.ogg" as firing sound and call the sound "shoot.f2000". You should write like this:
`
  "shoot.f2000":{
    "category": "master",
  "sounds": [ "shoot/f2000" ]
  }
`
So it should look like this:
![](https://i.imgur.com/8jEzCSx.png)

If you are new to messing around .json files, make sure each section is ending with }, with final section in }

## Troubleshooting For Adding Sounds

### I followed the steps but nothing happens
Firstly, try play the sound using vanilla commands (The /playsound command). If it triggers the sound, it's your WeaponMechanics's config so do not mess around the custom sounds. It's fine.

However, if /playsound does not play the sound, try check those;
1. The starting point of the sound file is NOT silent
Install audio editor like Audacity and try zoom the very first part of the sound. If it has no level of sounds, Minecraft somehow treat it as "silent" sound files. Usually, removing first bit of sound will solve the problem.
2. Check the file name and/or sounds.json
This one is rather commonly happening and in fact one of many famous trouble in resource pack, but try double check if your sound.ogg file name and sounds.json name is NOT using upper case letters or any symbols. Minecraft cannot recognize the file and name if you do. I know this is elemental, but surprisingly a lot of people uses upper case letters unintentionally and never even notice the mistake.

### Tried to play the sound, Minecraft crashes
Try check those.
1. The sound is not shorter than 0.5 seconds
This is biggest trap for us, as I can easily assume you are going to add a lor of short sounds. Try check the length of sound files, and if you found a file in doubt, use [Audacity](https://www.audacityteam.org/) or something and add useless blank silent data into the sound file.
2. Make sure you converted the sound file using option of "lowest bitrate possible"
We have explained in [Converting Sounds]() but here we go again; make sure the bitrate is lowest possible.

### I updated Minecraft and resource packs, my sounds are now broken
Mojang is tend to mess up how to treat sounds without a notice. For example, we could play higher bitrate sounds or 0.1 second sounds without issue until v1.12.x but they have applied to more strict rule on custom sounds. It's undocumented change so almost nobody noticed, including you, until now.

If you are absolutely sure that you have followed exact steps but still not make it work, [visit our Discord](https://discord.com/invite/ERVgpfg) and ping me (Dotoo#2645). We will see what we can do it for you.