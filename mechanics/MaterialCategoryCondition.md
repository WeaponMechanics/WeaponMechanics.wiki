## Material Category Condition
The material category condition checks to see if the location is in a "type" of
a block, like fluid, air, cave_air, etc...

| Argument   | Description                                                                                            | Default Value |
|------------|--------------------------------------------------------------------------------------------------------|:-------------:|
| `category` | Which category, choose from `AIR`, `CAVE_AIR`, `VOID_AIR`, or `FLUID` (see below for more information) |   *Required   |

Material categories are best used for [sounds](SoundMechanic) and [custom sounds](CustomSoundMechanic) to
play different sounds in different locations. For example, you can play a reverb sound while in a cave
and a muffled sound while underwater.

| Category   | Description                                                                 |
|------------|-----------------------------------------------------------------------------|
| `AIR`      | When the block is NOT a fluid, cave_air, or void_air block                  |
| `CAVE_AIR` | When the block is a [cave_air](https://minecraft.fandom.com/wiki/Air) block |
| `VOID_AIR` | When the block is a [void_air](https://minecraft.fandom.com/wiki/Air) block |
| `FLUID`    | The block is a water or lava block                                          |

## Example 1
```yaml
Mechanics:
  - "Sound{sound=ENTITY_ENDERMAN_HURT, pitch=0.5, listenerConditions=[MaterialCategory{category=FLUID}]} @Target{}"
  - "Sound{sound=ENTITY_ENDERMAN_HURT, pitch=2.0, listenerConditions=[MaterialCategory{category=FLUID, inverted=true}]} @Target{}"
```
This example plays the enderman hurt sound at the targeted location. Players who are underwater will
hear a very low-pitched sound, but players above water will hear a high-pitched sound. 
