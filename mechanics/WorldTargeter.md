## World Targeter
The world targeter targets every single entity in the world. 

| Argument | Description                    |   Default Value   |
|----------|--------------------------------|:-----------------:|
| `world`  | Which world should be targeted | \<current world\> |


## Example 1
```yaml
Mechanics:
  - "Message{message=CJCrafter is very cool and epic!} @World{}"
```
This example sends a very based message to everyone in the world

## Example 2
```yaml
Mechanics:
  - "Message{message=CJCrafter is very cool and epic!} @World{world=world_nether}"
```
This example sends a message to everyone in the default nether world. 