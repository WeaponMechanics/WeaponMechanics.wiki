## Sound Mechanic
The sound mechanic can be used to play a [sound](References#sounds) at
a location. Not to be confused with [CustomSound](CustomSoundMechanic),
which plays a resource pack sound. 

| Argument             | Description                                                                                                                                                                              | Default Value |
|----------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------:|
| `sound`              | Which [sound](References#sounds) to play                                                                                                                                                 |   *Required   |
| `volume`             | Volumes 0.0 -> 1.0 effect the volume, volumes 1.0+ just increase the distance players can hear the sound                                                                                 |      1.0      |
| `pitch`              | Effects how quickly the sound is played. `0.5` is the lowest pitch, `2.0` is the highest pitch                                                                                           |      1.0      |
| `noise`              | Adds randomness to the pitch so it is less repetitive, I recommend a value less then 0.2                                                                                                 |      0.0      |
| `category`           | Defines which [sound settings category](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/SoundCategory.html) is used. This lets players turn down the sound effect in sound settings. |    PLAYERS    |
| `listeners`          | This is a [Targeter](Mechanics#Targeters) that defines who can hear the sound. Do not use the `@` symbol, remove it for this. [What is this option?](https://youtu.be/pFsVM4fQNHo)       |    World()    |
| `listenerConditions` | This is a [list of conditions](Mechanics#Conditions) that defines who can hear the sound. Used to make per-player sound effects. Do not use the `?` symbol, remove it for this.          |  empty list   |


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
  - Sound{sound=ENTITY_ENDERMAN_HURT}
```
This example plays the enderman hurt sound at the source of the mechanics.

## Example 2
```yaml
Mechanics:
  - Sound{sound=ENTITY_ENDERMAN_HURT, noise=0.1, category=HOSTILE, listeners=Source, listenerConditions=[MaterialCategory{category=FLUID}]} @Target{}
```
This example plays the enderman hurt sound at the targeted location. The pitch will vary by about 10%
up and down randomly. Players can mute the sound by turning down the `Hostile` sound setting. The only
player who can hear the sound is the `Source` of the mechanic, and only if they are in water/lava.

## Example 3
```yaml
Mechanics:
  - Sound{sound=ENTITY_ENDERMAN_HURT, pitch=0.5, listenerConditions=[MaterialCategory{category=FLUID}]} @Target{}
  - Sound{sound=ENTITY_ENDERMAN_HURT, pitch=2.0, listenerConditions=[MaterialCategory{category=FLUID, inverted=true}]} @Target{}
```
This example plays the enderman hurt sound at the targeted location. Players who are underwater will
hear a very low-pitched sound, but players above water will hear a high-pitched sound. 

## Example 4
```yaml
Mechanics:
  - Sound{sound=ENTITY_ENDERMAN_HURT, delayBeforePlay=5} @Target{}
  - Sound{sound=ENTITY_ENDERMAN_HURT, delayBeforePlay=20, repeatAmount=5, repeatInterval=19} @Target{}
```
This example plays the enderman hurt sound after 5 ticks (1/4 of a second). 15 ticks after that,
the sound plays again 5 times (1 time every second).

## Example 5
```yaml
Mechanics:
  - Sound{sound=ITEM_FLINTANDSTEEL_USE, volume=1, pitch=1, delayBeforePlay=5}
  - Sound{sound=BLOCK_IRON_TRAPDOOR_CLOSE, volume=1, pitch=1.3, delayBeforePlay=5}
  - Sound{sound=ENTITY_SHEEP_SHEAR, volume=1, pitch=2, delayBeforePlay=6}
  - Sound{sound=BLOCK_WOODEN_TRAPDOOR_OPEN, volume=1, pitch=1.6, delayBeforePlay=6}
  - Sound{sound=BLOCK_IRON_TRAPDOOR_CLOSE, volume=1, pitch=1.35, delayBeforePlay=6}
  - Sound{sound=BLOCK_WOODEN_TRAPDOOR_CLOSE, volume=1, pitch=1.4, delayBeforePlay=6}
  - Sound{sound=BLOCK_WOODEN_TRAPDOOR_CLOSE, volume=1, pitch=1.4, delayBeforePlay=6}
  - Sound{sound=BLOCK_WOODEN_TRAPDOOR_CLOSE, volume=1, pitch=1.5, delayBeforePlay=6}
  - Sound{sound=BLOCK_WOODEN_TRAPDOOR_CLOSE, volume=1, pitch=1.7, delayBeforePlay=6}
  - Sound{sound=BLOCK_IRON_TRAPDOOR_CLOSE, volume=1, pitch=1.25, delayBeforePlay=6}
  - Sound{sound=BLOCK_IRON_DOOR_CLOSE, volume=1, pitch=2, delayBeforePlay=6}
  - Sound{sound=ITEM_FLINTANDSTEEL_USE, volume=1, pitch=1.2, delayBeforePlay=9}
  - Sound{sound=BLOCK_IRON_TRAPDOOR_CLOSE, volume=1, pitch=1.15, delayBeforePlay=9}
  - Sound{sound=ITEM_ARMOR_EQUIP_IRON, volume=1, pitch=1.4, delayBeforePlay=10}
  - Sound{sound=BLOCK_IRON_TRAPDOOR_OPEN, volume=1, pitch=1.45, delayBeforePlay=10}
  - Sound{sound=BLOCK_WOODEN_TRAPDOOR_CLOSE, volume=1, pitch=1.55, delayBeforePlay=10}
  - Sound{sound=BLOCK_WOODEN_TRAPDOOR_CLOSE, volume=1, pitch=1.45, delayBeforePlay=10}
  - Sound{sound=BLOCK_WOODEN_TRAPDOOR_CLOSE, volume=1, pitch=1.5, delayBeforePlay=10}
  - Sound{sound=BLOCK_WOODEN_TRAPDOOR_CLOSE, volume=1, pitch=1.5, delayBeforePlay=10}
  - Sound{sound=BLOCK_IRON_TRAPDOOR_CLOSE, volume=1, pitch=1.45, delayBeforePlay=10}
  - Sound{sound=BLOCK_IRON_DOOR_CLOSE, volume=1, pitch=2, delayBeforePlay=10}
  - Sound{sound=BLOCK_IRON_TRAPDOOR_CLOSE, volume=1, pitch=1.15, delayBeforePlay=10}
  - Sound{sound=ENTITY_SHEEP_SHEAR, volume=1, pitch=2, delayBeforePlay=10}
```
This example plays *a few* sounds using the `delayBeforePlay` feature. This was done to create a reload sound.