## Fake Item Mechanic
The fake item mechanic can be used to spawn fake items. These can be used for bullet shells,
blood, and anything else you can think of. This requires
[WeaponMechanicsCosmetics](https://www.spigotmc.org/resources/104539/) (PREMIUM) to be installed.

| Argument           | Description                                                                                                                                                                          | Default Value |
|--------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------:|
| `type`             | The [material](References#materials) to use as the item.                                                                                                                             |   *Required   |
| `customModelData`  | The custom model data changes the item's model.                                                                                                                          |               |
| `time`             | The time in ticks before the item disappears.                                                                                                                                        |               |
| `velocity`         | The velocity to spawn the dropped item with. It gives a direction to start moving.                                                                                                      |               |
| `viewers`          | This is a [targeter](Mechanics#Targeters) that defines who can see the particle. Do not use the `@` symbol; remove it for this. [What is this option?](https://youtu.be/pFsVM4fQNHo) |    World()    |
| `viewerConditions` | This is a [list of conditions](Mechanics#Conditions) that defines who can see the particle. Used to make per-player sound effects. Do not use the `?` symbol; remove it for this.    |  empty list   |

Players cannot pick up the dropped item since it is a **fake** item. You do not need
to worry about hoppers or anything else. 

## Example 1
```yaml
Mechanics:
  - "FakeItem{type=IRON_NUGGET, velocity=~-1.1 0.1 0} @Source{eye=true, offset=~-0.12 -0.38 1}"
```
This example spawns one iron nugget in front of the eyes of the player. The iron nugget will
move to the right (and a little up) when it spawns. This can be used as a bullet shell ejection. 
