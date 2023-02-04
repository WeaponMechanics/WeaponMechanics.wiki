## Biome Condition
The custom biome condition checks to see if the target location is in a biome from the
[BiomeManager](https://www.spigotmc.org/resources/106419/) plugin. If you want to check
for a vanilla biome, you should use the [Biome Condition](BiomeCondition). 

| Argument | Description                    | Default Value |
|----------|--------------------------------|:-------------:|
| `biome`  | Which biome should be targeted |   *Required   |


## Example 1
```yaml
Mechanics:
  - "Message{message=Welcome to the server} @World{} ?CustomBiome{biome=biomemanager:test}"
```
This example sends a message to everyone in the current world who is also in 
the `biomemanager:test` biome. Anyone in any other biome will not see the message.

## Example 2
```yaml
Mechanics:
  - "Message{message=CJCrafter is very cool and epic!} @Source{} ?CustomBiome{biome=biomemanager:red_grass_hills, inverted=true}"
```
This example sends a message to the source of the mechanics, except when they are in the
`biomemanager:red_grass_hills` biome. When the player is in the red grass hills biome, 
they will not see the message.