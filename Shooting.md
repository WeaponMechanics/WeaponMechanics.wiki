```yaml
  Shoot:
    Trigger: <TriggerSerializer>
    Projectile_Speed: <speed>
    Projectiles_Per_Shot: <amount>
    Selective_Fire:
      Trigger: <TriggerSerializer>
      Default: <SINGLE/BURST/AUTO>
      Mechanics: <MechanicsSerializer>
    Delay_Between_Shots: <ticks>
    Fully_Automatic_Shots_Per_Second: <amount>
    Burst:
      Shots_Per_Burst: <amount>
      Ticks_Between_Each_Shot: <ticks>
    Consume_Item_On_Shoot: <true/false>
    Destroy_When_Empty: <true/false>
    Ammo_Per_Shot: <amount>
    Reset_Fall_Distance: <true/false>
    Unscope_After_Shot: <true/false>
    Spread:
      Spread_Image:
        Name: <path>
        Field_Of_View_Width: <degrees>
        Field_Of_View_Height: <degrees>
      Base_Spread: <base spread>
      Modify_Spread_When: <ModifySpreadWhenSerializer>  # Scroll down for more information
      Changing_Spread:
        Starting_Amount: <amount>
        Reset_Time: <ticks>
        Increase_Change_When: <IncreaseChangeWhenSerializer>  # Scroll down for more information
        Bounds:
          Reset_After_Reaching_Bound: <true/false>
          Minimum: <minimum spread>
          Maximum: <maximum spread>
    Recoil:
      Push_Time: <push time in millis>
      Recover_Time: <recover time in millis>
      Horizontal:
        - <horizontal recoil>
        - <etc.>
      Vertical:
        - <vertical recoil>
        - <etc.>
      Recoil_Pattern:
        Repeat_Pattern: <true/false>
        List:
          - <horizontal recoil>-<vertical recoil>-<chance to skip>%
          - <etc.>
      Modify_Recoil_When: <ModifyRecoilWhenSerializer>  # Scroll down for more information
    Mechanics: <MechanicsSerializer>
    Custom_Durability: <CustomDurability>  # Scroll down for more information 
```
#### `Trigger`: \<Trigger\>
This is the trigger used to actually shoot the gun. See [the wiki for trigger](General#trigger).

#### `Projectile_Speed`: \<Double\>
Speed is measured in *blocks per second* (`m/s`). Note that `Projectile_Speed: 20` is very slow,
since the projectile will only move 1 block for each tick. You probably don't want to use a value
over 400.

**Developers**: This value is divided by 20.0 when serialized.

#### `Projectiles_Per_Shot`: \<Integer\>
How many projectiles should be spawned for every shot? This is mainly for shotguns.

#### `Selective_Fire`:
Select fire is a simple implementation to allow choosing between `SINGLE`, `BURST` and `AUTO` fire modes.

The first fire mode is always `SINGLE` when the weapon is received unless the `Default` option is used to change it.

The order of changing fire modes is `1. SINGLE`, `2. BURST`, `3. AUTO`.
The order can also be just `1. SINGLE`, `2. AUTO` if `BURST` isn't enabled for this weapon.

Selective fire current state can be shown [weapon info display](Information#weapon_info_display),
and their symbols can be changed in file `WeaponMechanics/config.yml` at the `Placeholder_Symbols` section.

* `Trigger`: \<Trigger\>
  * The trigger which changes fire mode to next one
* `Default`:
  * Determines the first fire mode when weapon is received
  * Options: `SINGLE`, `BURST` and `AUTO`
* `Mechanics`: \<Mechanics\>
  * See [the wiki for mechanics](Mechanics)

#### `Delay_Between_Shots`: \<Integer\>
If your gun is in standard or burst mode, this is the time in ticks (20 ticks = 1 second) between being able
to fire your gun.

Note, if you are holding right-click, this may be inaccurate by 1 tick (Due to how Minecraft
handles holding right-click). This also means it is faster to spam right-click than to hold
right-click.

**Developers**: This value is multiplied by 50 during serialization because it is stored as milliseconds.

#### `Fully_Automatic_Shots_Per_Second`: \<Integer\>
This makes your weapon a fully automatic weapon. It is recommended to use values `[1, 20]`. Numbers `>20` will
cause the gun to launch multiple projectiles during the same tick. Since there are only `20` server ticks
every second, not every fire-rate is perfect. You *shouldn't* be able to hear the `<50` millisecond fluctuations. Either
way:

`Perfect`: No fluctuations of any kind.  
`Good`: Even distribution of fluctuations.

| Fire Rate     | RPM  	 | Rating  |
|---------------|--------|:-------:|
| 1             | 60   	 | Perfect |
| 2           	 | 120  	 | Perfect |
| 3         	   | 180  	 |         |
| 4         	   | 240  	 | Perfect |
| 5         	   | 300  	 | Perfect |
| 6         	   | 360  	 |         |
| 7         	   | 420  	 |         |
| 8         	   | 480  	 |         |
| 9         	   | 540  	 |         |
| 10        	   | 600  	 | Perfect |
| 11        	   | 660  	 |         |
| 12        	   | 720  	 |         |
| 13        	   | 780  	 |         |
| 14        	   | 840  	 |         |
| 15        	   | 900  	 |  Good   |
| 16        	   | 960  	 |  Good   |
| 17        	   | 1020 	 |         |
| 18        	   | 1080 	 |  Good   |
| 19        	   | 1140 	 |  Good   |
| 20        	   | 1200 	 |  Good   |

#### `Burst`:
These options make your gun a burst gun. This is useful for firing a few bullets in rapid succession
while only shooting the gun once.

* `Shots_Per_Burst`: \<Integer\>
  * How many bullets are actually fired.
  * This number should be higher than 1.
    * If you are using burst, what is the point of shooting 1 projectile?
* `Ticks_Between_Each_Shot`: \<Integer\>
  * The amount of time, in ticks, between each bullet.
  * For most use cases, this number should be less than 20.
  * 20 ticks = 1 second.

#### `Consume_Item_On_Shoot`: \<true/false\>
When set to `true`, this will consume one weapon item on shoot.  
The main purpose of this is to be used with things such as grenades.

#### `Destroy_When_Empty`: \<true/false\>
Similar to `Consume_Item_On_Shoot`, this consumes an item when it runs out of
ammo. This can be used for "special 1 time use items". 

#### `Unscope_After_Shot`: \<true/false\>
When set to `true`, this will make the gun automatically unscope after firing a
shot. Works great for bolt action sniper rifles!

#### `Ammo_Per_Shot`: \<Integer\>
How much ammo is consumed from your magazine per shot?
This does not affect the amount of projectiles that come out of your gun.
Ideal for double barreled guns.

#### `Reset_Fall_Distance`: \<true/false\>
When set to `true`, this will reset Minecraft's fall distance counter. So if you
shoot just before you hit the ground, you won't take fall damage. This should only
be used for "rocket jump" type weapons, since players can use it to completely
disable fall damage.

## Spread:
Spread is used to define how "random" a bullet's path is. You obviously don't want a bullet to fly perfectly
straight every time. You can replicate video games by making guns less accurate if the player is moving or jumping,
or you could define exact spread shapes by using images.

**REMEMBER**: Spread and accuracy are 2 different concepts and are inversely related. This
means that if your gun has a *high* spread, it will have a *low* accuracy.

```yaml
    Spread:
      Spread_Image:
        Name: <path>
        Field_Of_View_Width: <degrees> 
        Field_Of_View_Height: <degrees> 
      Base_Spread: <base spread>
      Modify_Spread_When:
        Zooming: <amount> or <amount>%
        Sneaking: <amount> or <amount>%
        Standing: <amount> or <amount>%
        Walking: <amount> or <amount>%
        Riding: <amount> or <amount>%
        Sprinting: <amount> or <amount>%
        Dual_Wielding: <amount> or <amount>%
        Swimming: <amount> or <amount>%
        In_Midair: <amount> or <amount>%
        Gliding: <amount> or <amount>%
      Changing_Spread:
        Starting_Amount: <amount>
        Reset_Time: <ticks>
        Increase_Change_When:
          Always: <amount> or <amount>%
          Zooming: <amount> or <amount>%
          Sneaking: <amount> or <amount>%
          Standing: <amount> or <amount>%
          Walking: <amount> or <amount>%
          Riding: <amount> or <amount>%
          Sprinting: <amount> or <amount>%
          Dual_Wielding: <amount> or <amount>%
          Swimming: <amount> or <amount>%
          In_Midair: <amount> or <amount>%
          Gliding: <amount> or <amount>%
        Bounds:
          Reset_After_Reaching_Bound: <true/false>
          Minimum: <minimum spread>
          Maximum: <maximum spread>
```

#### `Spread_Image`:
Spread images are `.png` files located in `server > plugins > WeaponMechanics > spread_patterns`. If you
use this feature, *you cannot use other spread features*.

* `Name`: \<String\>
  * The name of the image
  * You do not need to add `.png` to the end
* `Field_Of_View_Width`: \<Double\>
  * How wide the image should be translated to spread
  * This is a bit confusing, but basically the edge of your image will use this value
  * Try playing around with numbers like `22.5`, `45`, and `90`
  * Defaults to `45`
* `Field_Of_View_Height`: \<Double\>
  * How wide the image should be translated to spread
  * This is a bit confusing, but basically the edge of your image will use this value
  * Try playing around with numbers like `22.5`, `45`, and `90`
  * Defaults to `45`

You can draw your own spread patterns using a program like paint, paint.net or photoshop. To
make a spread image, use dark blacks to define where bullets will shoot. You can use a
gradient of greys to change how often a bullet will be shot from a certain pixel. I personally
recommend you keep images smaller than 64x64 to save on RAM usage, though there should not be
any impact on CPU usage. Make sure you are not using colours in the image!

Here is a `512 x 512` example of a gear:

![gear](https://user-images.githubusercontent.com/43940682/151718279-668a5398-dcf7-4729-9efa-1b1ed3ceff4d.png)

#### `Base_Spread`: \<Double\>
This is the randomness applied vertically and horizontally.

#### `Modify_Spread_When`:
This modifies the amount from `Base_Spread`. You can use set amounts or percentages.
When using set amounts, the number is added to the base spread. For example, if
`Base_Spread: 5` and `Zooming: -3`, your spread while zooming will be `5 + -3 = 2`.
When using percentages, the formula is `Spread = BaseSpread * Zooming / 100`. For
example, if `Base_Spread: 10` and `Zooming: 25%`, `10 * 25 / 100 = 2.5`.

* `Zooming`: \<Double\>
  * When the shooter is currently scoping/zooming with their weapon.
* `Sneaking`: \<Double\>
  * When the player is sneaking/crouching (`shift` key).
* `Standing`: \<Double\>
  * When not doing any of these others.
* `Walking`: \<Double\>
  * When the shooter is moving.
* `Riding`: \<Double\>
  * When the shooter is riding any entity.
* `Sprinting`: \<Double\>
  * When the player is sprinting.
* `Dual_Wielding`: \<Double\>
  * When the player is dual wielding (Has weapon in both hands).
* `Swimming`: \<Double\>
  * When the shooter is in water (Not 1.13+ player swimming, just if they are in water).
* `In_Midair`: \<Double\>
  * When the shooter is in the air (Not on the ground).
* `Gliding`: \<Double\>
  * When the player is gliding (Using elytra).

Note:
* If your spread goes below 0 (e.x. `7 - 5 - 4 = -2`), it will automatically round up to 0.

Example:
```yaml
Modify_Spread_When:
  Zooming: -5    # Make the gun more accurate when scoping
  Sneaking: -2
  Standing: 0
  Walking: 1.5
  Swimming: 1.5
  In_Midair: 4   # Player is probably jumping, so make them inaccurate
  Gliding: 6     # Player is probably moving super quick, so make them inaccurate
```

#### `Changing_Spread`:
This changes the spread after each shot. This is generally used for guns that get less accurate the more
you fire them. Many online shooters use this (Sometimes very subtly). This is very commonly used in automatic
guns that are being sprayed.

* `Starting_Amount`: \<Double\>
  * The changing spread start amount.
  * Basically if this is `0` there won't be any spread change in the first shot.
* `Reset_Time`: \<Integer\>
  * The time in ticks it takes to spread reset to `Starting_Amount`.
  * Timer starts again after each shot.
* `Increase_Change_When`:
  * This works just like [Modify_Spread_When](#modify_spread_when) (You can use the percentages).
  * Personally, I think you should only use the `Always` option. You can use the others if you want.
  * `Always`: \<Double\>
    * Every shot.
  * `Zooming`: \<Double\>
    * When the shooter is currently scoping/zooming with their weapon.
  * `Sneaking`: \<Double\>
    * When the player is sneaking/crouching (`shift` key).
  * `Standing`: \<Double\>
    * When not doing any of these others.
  * `Walking`: \<Double\>
    * When the shooter is moving.
  * `Riding`: \<Double\>
    * When the shooter is riding any entity.
  * `Sprinting`: \<Double\>
    * When the player sprinting.
  * `Dual_Wielding`: \<Double\>
    * When the player is dual wielding (Has weapon in both hands).
  * `Swimming`: \<Double\>
    * When the shooter is in water (Not 1.13+ player swimming, just if they are in water).
  * `In_Midair`: \<Double\>
    * When the shooter is in midair (Not on the ground).
  * `Gliding`: \<Double\>
    * When the player is gliding (Using elytra).
* `Bounds`:
  * These are the maximum and minimum values for **changing** spread. (CHANGING spread value will always stay within those bounds)
  * `Reset_After_Reach_Bounds`: \<Boolean\>
    * Use `true` to reset the spread back to `Base_Spread + Starting_Amount`. Otherwise use `false`.
    * Most people will want to use `false` so the spread stays high if people are spraying.
  * `Minimum`: \<Double\>
    * The lowest changing spread value allowed
  * `Maximum`: \<Double\>
    * The highest changing spread value allowed

Spread is a very important concept for a server. It defines how people use their guns in their
environment. Some First-Person-Shooters (FPS) don't use spread, and instead, rely on a gun's
[Recoil](#Recoil). Some FPS will use only spread or a combination of spread and recoil. There
is no "right" way to do this, but you should make sure that all of your guns are built off of
the same concept.

## Recoil
Recoil moves the player's screen horizontally and/or vertically, then "recovers" back
to the position, the player was looking.

```yaml
    Recoil:
      Push_Time: <push time in millis>
      Recover_Time: <recover time in millis>
      Horizontal:
        - <horizontal recoil>
        - <etc.>
      Vertical:
        - <vertical recoil>
        - <etc.>
      Recoil_Pattern:
        Repeat_Pattern: <true/false>
        List:
          - <horizontal recoil>-<vertical recoil>-<chance to skip>%
          - <etc.>
      Modify_Recoil_When:
        Zooming: <amount> or <amount>%
        Sneaking: <amount> or <amount>%
        Standing: <amount> or <amount>%
        Walking: <amount> or <amount>%
        Riding: <amount> or <amount>%
        Sprinting: <amount> or <amount>%
        Dual_Wielding: <amount> or <amount>%
        Swimming: <amount> or <amount>%
        In_Midair: <amount> or <amount>%
        Gliding: <amount> or <amount>%
```
#### `Push_Time`: \<Integer\>
The time in **milliseconds** it takes to reach the full recoil amount.
`50` milliseconds is equal to `1` server tick and equal to `0.05` seconds.
Use `0` to instantly push to full recoil amount.

#### `Recover_Time`: \<Integer\>
The time in **milliseconds** it takes to recover back to normal after the full recoil amount is reached.
Note that after push there is also `60` milliseconds cooldown before starting recovery to make it smooth.
`50` milliseconds is equal to `1` server tick and equal to `0.05` seconds.
Use `0` to instantly recover to normal.

#### `Horizontal`: \<Double list\>
The list of possible horizontal changes per shot. WeaponMechanics takes one of these randomly
from this list on each shot and uses it. If you don't want horizontal recoil, then simply don't use this.

Notes:
* Negative value means left and positive right.
* Horizontal means yaw, values like `5`, `-4`, `10` are recommended.

#### `Vertical`: \<Double list\>
The list of possible vertical changes per shot. WeaponMechanics takes one of these randomly
from this list on each shot and uses it. If you don't want vertical recoil, then simply don't use this.

Notes:
* Negative value means down, and positive up.
* Vertical means pitch, values like `5`, `-4`, `10` are recommended.

#### `Recoil_Pattern`:

* `Repeat_Pattern`: \<Boolean\>
  * Whether the recoil pattern should start again after reaching its end.
  * `True` = when `List` has reached its end, the recoil pattern will start again.
  * `False` = when `List` has reached its end, there won't be recoil until push and recovery
    has finished and the new shot is made.
* `List`: \<String list\>
  * `<horizontal recoil>`: First arg means horizontal recoil and it works like said [above](#horizontal-double-list)
  * `<vertical recoil>`: The second arg means vertical recoil and it also works like said [above](#vertical-double-list)
  * `<chance to skip>`: The third arg means the chance to skip this from recoil pattern.
    Value has to be between `0` and `100`. This arg is optional.

#### `Modify_Recoil_When`:
Same as [Modify_Spread_When](#modify_spread_when), but for recoil.

#### Mechanics
See [the wiki for mechanics](Mechanics). This can be used to play shooting sounds.

## Custom Durability
Custom Durability can be used to make guns "wear down" over time. This way,
users cannot use the same weapon forever (Unless they maintain the weapon's
condition by repairing it).

```yaml
    Custom_Durability:
      Max_Durability: <Integer>
      Lose_Max_Durability_Per_Repair: <Integer>
      Min_Max_Durability: <Integer>
      Durability_Per_Shot: <Integer>
      Chance_To_Lose: <Chance>
      Broken_Item: <ItemSerializer>
      Lose_Durability_Mechanics: <Mechanics>
      Break_Mechanics: <Mechanics>
      
      # OPTIONAL REPAIR MODULES
      Repair_Items:
        Repair_Kit_1: 
          Item: <ItemSerializer>
          Repair_Amount: <Integer>
        Repair_Kit_2: 
          Item: <ItemSerializer>
          Repair_Amount: <Integer>
      Repair_Per_Exp: <Integer>
      Repair_Mechanics: <Mechanics>
      Deny_Repair_Mechanics: <Mechanics>
```

<details>
    <summary>Complete Example (Click)</summary>

```yaml
    Custom_Durability:
      Max_Durability: 1000
      Min_Max_Durability: 0
      Lose_Max_Durability_Per_Repair: 100
      Durability_Per_Shot: 1
      Chance_To_Lose: 100%
      Broken_Item: 
        Type: IRON_SHOVEL
        Name: "<red>Broken AK-47"
      Break_Mechanics:
        - "Sound{sound=ENTITY_ITEM_BREAK}"
      Repair_Mechanics:
        - "Sound{sound=BLOCK_ANVIL_USE}"
      Deny_Repair_Mechanics:
        - "Sound{sound=ENTITY_VILLAGER_NO}"
        - "ActionBar{message=<red>Cannot repair item any more}"
      Repair_Per_Exp: 1
      Repair_Items:
        Item_1:
          Item: RED_WOOL
          Repair_Amount: 300
```
</details>

#### `Max_Durability`: \<Integer\>
The maximum durability of the weapon. This is also used as the *starting durability*
of the gun.

#### `Lose_Max_Durability_Per_Repair`: \<Integer>\
Every time you use a [repair item](#Repair_Items), the gun loses some
maximum durability (So it cannot be repaired infinitely). Defaults to `0`.

#### `Min_Max_Durability`: \<Integer\>
The minimum durability after using `Lose_Max_Durability_Per_Repair`. This default to `0`,
which causes the weapon to disable repairing completely so the weapon breaks entirely when
it runs out of durability.

#### `Durability_Per_Shot` \<Integer\>
How much durability to use every time the weapon is used. Defaults to `1`.

#### `Chance_To_Lose`: \<Chance\>
The percentage chance to lose durability each shot. Defaults to `100%`.

#### `Broken_Item`: \<ItemSerializer\>
If you delete this line, when the weapon is broken it is gone forever (Just like
vanilla Minecraft tools/weapons/armor that break before you repair them). But if
you define an item here, the weapon will *"turn into"* this broken weapon (and it
will no longer be able to shoot/reload/scope/anything). This broken weapon can then
be repaired.

Uses the [ItemSerializer](General#item-serializer).

#### `Lose_Durability_Mechanics`: \<Mechanics\>
The [Mechanics](Mechanics) to play when the weapon loses durability.

#### `Break_Mechanics`: \<Mechanics\>
The [Mechanics](Mechanics) to play when the weapon breaks.
Consider playing the `ENTITY_ITEM_BREAK` sound.

#### `Repair_Items`
These are items that can be used to repair your weapons. Like when
you put an `IRON_INGOT` into an anvil to repair your iron tools.
You can use custom named items to control exactly which items can be
used for repairs.

Alternatively, you can use [repair kits](https://gist.github.com/CJCrafter/354748cd5b97c043004fb7b0753eb118).

* `Item`: The [Item](General#item-serializer) to use for repairing.
* `Repair_Amount`: How much durability to repair.

#### `Repair_Per_Exp`: \<Integer\>
Like the [mending enchantment](https://minecraft.fandom.com/wiki/Mending),
this repairs your durability while HOLDING the weapon AND RECEIVING
experience (usually from killing mobs, the `/exp` command doesn't work in
my testing).

#### `Repair_Mechanics`: \<Mechanics\>
The [Mechanics](Mechanics) to play when the weapon is repaired
from an item. Consider playing the `BLOCK_ANVIL_USE` sound.

#### `Deny_Repair_Mechanics`: \<Mechanics\>
The [Mechanics](Mechanics) to play when the player attempts
to repair the weapon with an item BUT the item is already fully
repaired. 


