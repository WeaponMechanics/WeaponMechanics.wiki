## SoundMechanic
The sound mechanic can be used to play a [sound](References#sounds) at
a location. Not to be confused with [CustomSound](CustomSoundMechanic),
which plays a resource pack sound. 

| Argument | Description                                                                                               | Default Value |
|----------|-----------------------------------------------------------------------------------------------------------|:-------------:|
| `sound`  | Which [sound](References#sounds) to play                                                                  |   *Required   |
| `volume` | Volumes 0.0 -> 1.0 effect the volume, volumes 1.0+ just increase the distance players can hear the sound  |      1.0      |
| `pitch`  | Effects how quickly the sound is played. `0.5` is the lowest pitch, `2.0` is the highest pitch            |      1.0      |
| `noise`  | Adds randomness to the pitch so it is less repetitive, I recommend a value less then 0.2                  |      0.0      |


## Example 1
```yaml
Mechanics:
  - Sound(sound=ENTITY_ENDERMAN_HURT)
```
This example plays the enderman hurt sound at the source of the mechanics.

```yaml
Mechanics:
```