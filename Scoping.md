```yaml
  Scope:
    Trigger: <trigger serializer>
    Night_Vision: <true/false>
    Pumpkin_Overlay: <true/false> # This is a WMC (Paid) feature
    Zoom_Amount: <1-10>
    Mechanics: <MechanicsSerializer>
    Shoot_Delay_After_Scope: <ticks>
    Zoom_Off:
      Trigger: <trigger serializer>
      Mechanics: <MechanicsSerializer>
    Zoom_Stacking:
      Stacks: <list of zoom stacks>
      Mechanics: <MechanicsSerializer>
```

#### `Trigger`: \<Trigger\>
This is the trigger used to actually use scope. See [the wiki for trigger](General#trigger)

#### `Night_Vision`: \<true/false\>
Whether to give entity night vision effect during scoping. The night vision
potion is given via packets.

#### `Pumpkin_Overlay`: \<true/false\>
```diff
- **This is a WeaponMechanicsCosmetics (Paid) feature**
```
[Buy WeaponMechanicsCosmetics](https://www.spigotmc.org/resources/104539/).  

When this is a true, a *"fake"* pumpkin will be put on the player's head. This can be used to
create a scope reticle. Check `WeaponMechanicsCosmetics > config.yml` to change the name/lore of the pumpkin.
Note that this feature doesn't work for players in Creative mode! Since creative players
can duplicate items, the pumpkin sometimes stays on the head even after leaving the scope. For survival players,
this is only a visual effects. If they were previously wearing a helmet, the server (and every other player) still
thinks the shooter is wearing a helmet. 

<details>
<summary>Scope Reticle Image</summary>

![reticle](https://user-images.githubusercontent.com/43940682/189747433-f1c82f3e-c757-47c7-9845-121146f15db8.png)
</details>


#### `Zoom_Amount`: \<Double\>
Defines the zoom amount. The value has to be between `1` and `10`.
Where `1` is lowest and `10` is the highest zoom.
You can also use decimals like `2.6`, `4.8`, etc.

#### `Mechanics`: \<Mechanics\>
These mechanics are run when entity zooms in.
See [the wiki for mechanics](General#mechanics)

#### `Shoot_Delay_After_Scope`: \<Integer\>
If this gun zooms in, this is the time in ticks (20 ticks = 1 second) after the entity is able to fire the gun.  

**Developers:** This value is multiplied by 50 during serialization because it is stored as milliseconds.

#### `Zoom_Off`:

* `Trigger`: \<Trigger\>
  * If you want unscoping to use a different trigger, you can define that here.
  * For most use cases, you can just delete this line.
  * See [the wiki for trigger](General#trigger).
* `Mechanics`: \<Mechanics\>
  * These mechanics are run when entity zooms out.
  * See [the wiki for mechanics](General#mechanics).

#### `Zoom_Stacking`:
Zoom stacking allows you to create multiple "levels" to zoom to. After the stacking reaches
a maximum value, it will zoom out. Using the `Zoom_Off.Trigger`, you can exit zoom stacking
prematurely.  

* `Stacks`: \<DoubleList\>
  * Defines the list of zoom stacks
  * After initial `Zoom_Amount` this list is used in given order
* `Mechanics`: \<Mechanics\>
  * These mechanics are run when entity stacks zoom.
  * See [the wiki for mechanics](General#mechanics).

In this example there is 2 stacks, and `1.5` is the first zoom amount. Basically the order here is `1.5` -> `3.0` -> `7.0` -> zoom out
```yml
  Scope:
    Trigger:
      Main_Hand: "LEFT_CLICK"
      Off_Hand: "LEFT_CLICK"
    Zoom_Amount: 1.5
    Zoom_Stacking:
      Stacks:
        - 3.0
        - 7.0
```