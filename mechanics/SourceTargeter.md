## Source Targeter
The source targeter always targets the source entity. The source entity is always
the entity that "triggered" the mechanics. For example, if you were using `Shoot.Mechanics`,
then the source will always be the entity who shot the gun. 

## Example 1
```yaml
Mechanics:
  - "Message{message=Is your hand bigger then your face\\?} @Source{}"
```
This example sends a message to the source of the mechanics
