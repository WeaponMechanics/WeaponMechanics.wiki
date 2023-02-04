## Biome Condition
The biome condition checks to see if the target location is in a specific biome. If 
you are using [BiomeManager](https://www.spigotmc.org/resources/106419/), you can also
use the [Custom Biome Condition](CustomBiomeCondition). 

| Argument | Description                    | Default Value |
|----------|--------------------------------|:-------------:|
| `biome`  | Which biome should be targeted |   *Required   |


## Example 1
```yaml
Mechanics:
  - "Message{message=Welcome to the server} @World{} ?Biome{biome=PLAINS}"
```
This example sends a message to everyone in the current world who is also in a plains biome.
Anyone in any other biome will not see the message. 

## Example 2
```yaml
Mechanics:
  - "Message{message=CJCrafter is very cool and epic!} @Source{} ?Biome{biome=RIVER, inverted=true}"
```
This example sends a message to the source of the mechanics, except when they are in the
river biome. When the player is in the river biome, they will not see the message.