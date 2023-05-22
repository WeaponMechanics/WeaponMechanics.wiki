## On Ground Condition
The On Ground Condition checks if a player is currently touching a block beneath their feet.

| Argument | Description                                                            | Default Value |
|----------|------------------------------------------------------------------------|:-------------:|
| `blocks` | Which [materials](References#materials) can the entity be standing on. |  All blocks   |

You can use the `$` wildcard to match any material that contains a word. For example, `$GLASS` will
match all glass blocks and `$WOOL` will match all wool blocks. 

## Example 1
```yaml
Mechanics:
  - "Potion{potion=LEVITATION} @World{} ?OnGround{}"
```
This example makes all mobs standing on any block the world levitate.

## Example 2
```yaml
Mechanics:
  - "Potion{potion=LEVITATION} @World{} ?OnGround{blocks=[$GLASS, ICE]}"
```
This example makes all entities who are currently on the ground AND standing on either
glass or ice levitate.