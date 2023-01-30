## Entity Type Condition
The entity type condition checks to see if the target entity is a specific 
entity type. This can be used to check if an entity is a player. 

| Argument | Description                                                                                         | Default Value |
|----------|-----------------------------------------------------------------------------------------------------|:-------------:|
| `entity` | Which [entity](https://github.com/WeaponMechanics/MechanicsMain/wiki/References#entities) to target |   *Required   |


## Example 1
```yaml
Mechanics:
  - Message{message=Welcome to the server} @World{} ?EntityType{entity=PLAYER}
```
This example sends a message to all players in the current world.