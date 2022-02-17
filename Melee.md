```yaml
  Melee:
    Enable_Melee: <true/false>
    Melee_Attachment: <melee weapon name>
    Melee_Range: <maximum melee range>
    Melee_Hit_Delay: <ticks>
    Melee_Miss:
      Mechanics: <MechanicsSerializer>
      Melee_Miss_Delay: <ticks>
      Consume_On_Miss: <true/false>
```

Melees support everything that normal weapons can also use. Even things such as headshot, damage drop off, firearm actions and so on... The same weapon can have projectile configured to shoot while also allowing melee hits. Although it is recommended to use `Melee_Attachment` in that case to allow more customization for melee hits.

#### `Enable_Melee`: \<Boolean\>
Defines if this weapon is a melee weapon, or can be used as a melee weapon.  
When using the `Melee` keyword, either `Enable_Melee` has to be `true` or `Melee_Attachment` has to be defined.

#### `Melee_Attachment`: \<String\>
Represents the weapon title of melee weapon which has `Enable_Melee: true`.  
Meaning on melee hit, properties of a given weapon title are used instead.

#### `Melee_Range`: \<Double\>
Defines the melee range. Don't use this option if you want to use Minecraft's default melee range.  
This allows decimal values, and the range is checked from the shooter's eye location to the ray-traced hit location.  

#### `Melee_Hit_Delay`: \<Integer\>
This is the time in ticks (20 ticks = 1 second) between being able to hit with melee.

**Developers:** This value is multiplied by 50 during serialization because it is stored as milliseconds.

#### `Melee_Miss`:
* `Mechanics`: \<Mechanics\>
  * See [the wiki for mechanics](General#mechanics)
* `Melee_Miss_Delay`: \<Integer\>
  * This is the time in ticks (20 ticks = 1 second) between being able to hit with melee after missing hit.
  * **Developers:** This value is multiplied by 50 during serialization because it is stored as milliseconds.
* `Consume_On_Miss`: \<Boolean\>
  * If set to `true` things such as ammo will be consumed even when melee hit misses