## Potion Mechanic
The potion mechanic applies a potion effect to an entity

| Argument    | Description                                                                                                             | Default Value |
|-------------|-------------------------------------------------------------------------------------------------------------------------|:-------------:|
| `potion`    | Which [potion effect](References#potion-effects)                                                                        |   *Required   |
| `time`      | The time, in ticks, that the potion will last                                                                           |      100      |
| `level`     | The level, or strength, of the potion effect.                                                                           |       1       |
| `particles` | How to show particles. `HIDE` -> Hides all particles, `NORMAL` -> Shows normal amount, `EXTRA` -> Shows extra particles |     HIDE      |
| `hideIcon`  | `true` to hide the potion effect icon from the top of the player's screen                                               |     false     |



## Example 1
```yaml
Mechanics:
  - "Potion{potion=POISON} @World{} ?EntityType{entity=PLAYER}"
```
This example gives all players in the current world poison 1 for 5 seconds.

## Example 2
```yaml
Mechanics:
  - "Potion{potion=STRENGTH, level=2, time=200} @Target{}"
```
This examples gives the target entity strength 2 for 10 seconds. 
