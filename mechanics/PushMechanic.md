## Push Mechanic
The push mechanic literally pushes the target entity away from the source of the mechanic. This is great
for shockwave effects, or implosions (if you set speed to a negative number).

| Argument             | Description                                                                              | Default Value |
|----------------------|------------------------------------------------------------------------------------------|:-------------:|
| `speed`              | The speed in m/s that the entity should get pushed away from the target                  |   *Required   |
| `verticalMultiplier` | The y value multiplier. Use 1.0 to move vertically, use 0.0 to cancel vertical movement. |      1.0      |

## Example 1
```yaml
Mechanics:
  - "Push{speed=5} @World{}"
```
This example causes a world-wide shockwave and pushes all entities away from the source.