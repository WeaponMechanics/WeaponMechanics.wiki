## Mythic Mobs Faction Condition
The mythic mobs faction condition checks to see if the target entity is a part of a
specific faction. This required [MythicMobs](https://www.spigotmc.org/resources/5702/) to be installed.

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