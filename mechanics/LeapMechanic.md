## Leap Mechanic
The leap mechanic causes the source entity to be "pushed" towards (or away if you use a negative speed)
from a target. This can be used to create rocket jumps, jetpacks, implosions, explosions, etc.

| Argument             | Description                                                                                                                   | Default Value |
|----------------------|-------------------------------------------------------------------------------------------------------------------------------|:-------------:|
| `speed`              | The speed in m/s that the entity should "leap" towards the targeted location. Use negative numbers to go away from the target |   *Required   |
| `verticalMultiplier` | The y value multiplier. Use 1.0 to move vertically, use 0.0 to not move vertically.                                           |      1.0      |

Note: Your targeter needs to target exactly 1 location. Something like `@World{}` will not work since it
targets many locations. 

## Example 1
```yaml
Mechanics:
  - "Leap{speed=5} @Source{offset=~1 1 0}"
```
This example will move the source entity upwards and forwards.

## Example 2
```yaml
Mechanics:
  - "Leap{speed=10} @Target{}"
```
This examples will move the source entity towards the target at a high rate of speed.