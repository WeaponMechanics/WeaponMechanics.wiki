## Command Mechanic
The command mechanic forces an entity to run a command, or forces console to run a command. 

| Argument  | Description                                                                   | Default Value |
|-----------|-------------------------------------------------------------------------------|:-------------:|
| `command` | The command to execute                                                        |   *Required   |
| `console` | Use `true` to have the console (OP) perform the command instead of the player |     false     |

## Example 1
```yaml
Mechanics:
  - "Command{command=feed}"
```
This example forces the source entity to run the `/feed` command (From the EssentialsX plugin).
If the entity does not have the correct permissions, the command will not be executed. 

## Example 2
```yaml
Mechanics:
  - "Command{command=feed %shooter%, console=true}"
```
This example forces the console to run the `/feed 'shooter name'` command (From the EssentialsX plugin).
This command will be executed even if the shooter doesn't have permissions for it. 
