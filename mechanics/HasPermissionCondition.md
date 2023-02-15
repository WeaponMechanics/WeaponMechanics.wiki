## Has Permission Condition
The has permission condition checks to see if the target entity has the permission.

| Argument     | Description                   | Default Value |
|--------------|-------------------------------|:-------------:|
| `permission` | Which permission to check for |   *Required   |

Note that **ALL ENTITIES** can use permissions. Add `?EntityType{entity=PLAYER}` to make
sure that the entity is a player. 

## Example 1
```yaml
Mechanics:
  - "Potion{potion=WITHER} @World{} ?HasPermission{permission=essentials.god, negate=true}"
```
This example poisons all entities in the world who do not have access to essential's `/god` command.

## Example 2
```yaml
Mechanics:
  - "Message{message=Damn you are op} @World{} ?HasPermission{permission=essentials.op} ?EntityType{entity=PLAYER}"
```
This examples sends a message to all players in the world with the `essentials.op` permission.