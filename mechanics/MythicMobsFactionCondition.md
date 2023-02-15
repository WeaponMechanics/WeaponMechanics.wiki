## Mythic Mobs Faction Condition
The mythic mobs faction condition checks to see if the target entity is a part of a
specific faction. This required [MythicMobs](https://www.spigotmc.org/resources/5702/) to be installed.

| Argument  | Description                                                                                        | Default Value |
|-----------|----------------------------------------------------------------------------------------------------|:-------------:|
| `faction` | Which [faction](https://git.mythiccraft.io/mythiccraft/MythicMobs/-/wikis/Mobs/Factions) to target |   *Required   |


## Example 1
```yaml
Mechanics:
  - "Potion{potion=LEVITATION} @World{} ?MythicMobsFaction{faction=undead}"
```
This example makes all undead mobs in the world levitate. 

## Example 2
```yaml
Mechanics:
  - "Potion{potion=LEVITATION} @World{} ?MythicMobsFaction{}"
```
This example makes all mobs who **ARE** a MythicMob but **ARE NOT** a part of a faction
levitate. 