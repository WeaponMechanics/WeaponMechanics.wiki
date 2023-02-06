## Light Level Condition
The light level condition checks the [block light level](https://minecraft.fandom.com/wiki/Light#Block_light) 
(or [skylight level](https://minecraft.fandom.com/wiki/Light#Sky_light)). 
This can be used to check if mobs can spawn in the area. It can also be used
as a simple "am I inside" check for [indoor sounds](CustomSoundMechanic#Example-3).

| Argument | Description                     | Default Value |
|----------|---------------------------------|:-------------:|
| `min`    | The minimum light level         |       0       |
| `max`    | The maximum maximum light level |      15       |
| `mode`   | Either `BLOCK` or `SKY`         |     BLOCK     |

`BLOCK`, or [block light level](https://minecraft.fandom.com/wiki/Light#Block_light),
is the light level of sources (torches, glowstone, lava, etc.) AND the skylight level.
This means that there **can** be light underground.

`SKY`, or [skylight level](https://minecraft.fandom.com/wiki/Light#Sky_light) is the
light level of the sky. This means that there **cannot** be light underground.

For reference, mobs do not at or above light level `8`.

## Example 1
```yaml
Mechanics:
  - "CustomSound{sound=shoot.ak47, volume=6, noise=0.05, listenerConditions=[LightLevel{min=6, mode=SKY}]}"
  - "CustomSound{sound=shoot.ak47indoor, volume=6, noise=0.05, listenerConditions=[LightLevel{max=5, mode=SKY}]}"
```
This example plays different sounds for each listening player depending on where that player is.
If the player is:
* under a roof/cave, they hear `shoot.ak47indoor`
* exposed to the sky, they hear `shoot.ak47`