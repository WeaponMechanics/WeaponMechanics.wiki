## Mythic Mobs Entity Condition
The mythic mobs entity condition checks to see if the target entity is a specific 
mythic mob. This required [MythicMobs](https://www.spigotmc.org/resources/5702/) to be installed

| Argument | Description                                                                                                     | Default Value |
|----------|-----------------------------------------------------------------------------------------------------------------|:-------------:|
| `entity` | Which [mythic mob](https://git.mythiccraft.io/mythiccraft/MythicMobs/-/wikis/Mobs/Mobs#internal_name) to target |   *Required   |


## Example 1
```yaml
Mechanics:
  - "Potion{potion=POISON} @World{} ?MythicMobsEntity{entity=Skeleton_King}"
```
This example poisons all skeleton king mythic mobs in the current world