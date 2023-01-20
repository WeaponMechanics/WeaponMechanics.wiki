## Custom Sound Mechanic
The custom sound mechanic can be used to play a custom sound from your resource pack.
Very similar to the [SoundMechanic](SoundMechanic), which plays vanilla sound effects.

For more help with custom sounds, I suggest seeing:
1. The [sounds.json wiki](https://minecraft.fandom.com/wiki/Sounds.json)
2. The sounds.json file included in the WeaponMechanicsResourcePack.zip file.
3. The [sound file conversion tutorial](Resource-Pack#converting-sounds)
4. Other [online tutorials](https://www.minecraftforum.net/forums/minecraft-java-edition/redstone-discussion-and/commands-command-blocks-and/2591859-custom-sounds-tutorial)
5. Please ask google for help before asking in discord!

| Argument             | Description                                                                                                                                                                              | Default Value |
|----------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------:|
| `sound`              | Which custom sound to play                                                                                                                                                               |   *Required   |
| `volume`             | Volumes 0.0 -> 1.0 effect the volume, volumes 1.0+ just increase the distance players can hear the sound                                                                                 |      1.0      |
| `pitch`              | Effects how quickly the sound is played. `0.5` is the lowest pitch, `2.0` is the highest pitch                                                                                           |      1.0      |
| `noise`              | Adds randomness to the pitch so it is less repetitive, I recommend a value less then 0.2                                                                                                 |      0.0      |
| `category`           | Defines which [sound settings category](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/SoundCategory.html) is used. This lets players turn down the sound effect in sound settings. |    PLAYERS    |
| `listeners`          | This is a [Mechanics#Targeters] that defines who can hear the sound. Do not use the `@` symbol, remove it for this.                                                                      |    World()    |
| `listenerConditions` | This is a [Mechanics#Conditions] that defines who can hear the sound. Used to make per-player sound effects. Do not use the `?` symbol, remove it for this.                              |  empty list   |

The `category` option is only available in Minecraft 1.11 and higher. 

Volumes below 1.0 actually change the volume of the sound. Volumes above 1.0
don't increase the volume, instead the distance travels further and further away.
For every addition 1 volume, the distance increases by 16 blocks.
Here is a quick chart of example values:

| Sound Value | Volume Percentage | Distance Heard |
|-------------|-------------------|----------------|
| `0.1`       | 10%               | 16             |
| `0.5`       | 50%               | 16             |
| `1.0`       | 100%              | 16             |
| `2.0`       | 100%              | 32             |
| `4.0`       | 100%              | 64             |


## Example 1
```yaml
Mechanics:
  - CustomSound(sound=shoot.ak47, volume=6)
```
This example plays the shoot.ak47 sound from the resource pack's [sounds.json](https://minecraft.fandom.com/wiki/Sounds.json).
The sound can be heard at full volume from `6 * 16 = 96` blocks away. 

## Example 2
```yaml
Mechanics:
  - CustomSound(sound=shoot.ak47, volume=6, noise=0.05, listenerConditions=[Range(max=40)])
  - CustomSound(sound=shoot.ak47far, volume=6, noise=0.05, listenerConditions=[Range(min=40)])
```
This example plays the shoot.ak47 sound from the resource pack's [sounds.json](https://minecraft.fandom.com/wiki/Sounds.json).
The sound can be heard from the range `[0, 40)` blocks. For players further than 40 blocks away,
they hear the shoot.ak47far sound. The sound can be heard from the range `[0, 96)` blocks. This
can be used to make custom "distance dropoff effects"

## Example 3
```yaml
Mechanics:
  - CustomSound(sound=shoot.ak47, volume=6, noise=0.05, listenerConditions=[MaterialCategory(category=AIR)])
  - CustomSound(sound=shoot.ak47underwater, volume=6, noise=0.05, listenerConditions=[MaterialCategory(category=FLUID)])
  - CustomSound(sound=shoot.ak47indoor, volume=6, noise=0.05, listenerConditions=[MaterialCategory(category=CAVE_AIR)])
  - CustomSound(sound=shoot.ak47narrowhallway, volume=6, noise=0.05, listenerConditions=[MaterialCategory(category=VOID_AIR)])
```
This example plays different sounds for each listening player depending on where that player is.
If the player is:
* in normal air, they hear shoot.ak47
* in water, they hear shoot.ak47underwater
* in cave_air, they hear shoot.ak47indoor
* in void_air, they hear shoot.ak47narrowhallway