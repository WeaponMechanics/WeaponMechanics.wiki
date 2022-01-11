This section defines how your projectile moves and interacts with the environment. Remember that your projectiles
are not actually entities, this plugin just uses math to determine if a projectile hits something instead of letting
minecraft handle it.

```yaml
  Projectile: <path to another Projectile key>
    Projectile_Settings:
      Type: <ProjectileType>
      Projectile_Item_Or_Block:
        Type: <Material>:<Data>
        Durability: <durability>
        Unbreakable: <true/false>
        Custom_Model_Data: <custom model data number>
        Skull:
          Owning_Player: <UUID of player or name of player>
        Potion:
          Color: <ColorType>
      Gravity: <gravity>
      Minimum:
        Speed: <minimum speed of projectile>
        Remove_Projectile_On_Speed_Reached: <true/false>
      Maximum:
        Speed: <maximum speed of projectile>
        Remove_Projectile_On_Speed_Reached: <true/false>
      Decrease_Motion:
        Base: <multiplier>
        In_Water: <multiplier>
        When_Raining_Or_Snowing: <multiplier>
      Disable_Entity_Collisions: <true/false>
      Maximum_Alive_Ticks: <ticks>
    Sticky:
      Blocks:
        Allow_Any: <true/false>
        Whitelist: <true/false>
        List:
          - <Material>
          - <etc.>
      Entities:
        Allow_Any: <true/false>
        Whitelist: <true/false>
        List:
          - <EntityType>
          - <etc.>
    Bouncy:
      Maximum_Bounce_Amount: <amount>
      Blocks:
        Allow_Any: <true/false>
        Default_Speed_Multiplier: <multiplier>
        Whitelist: <true/false>
        List:
          - <Material>
          - <Material>-<speed multiplier>
          - <etc.>
      Entities:
        Allow_Any: <true/false>
        Default_Speed_Multiplier: <multiplier>
        Whitelist: <true/false>
        List:
          - <EntityType>
          - <EntityType>-<speed multiplier>
          - <etc.>
      Rolling:
        Required_Motion_To_Start_Rolling: <speed>
        Blocks:
          Allow_Any: <true/false>
          Default_Speed_Multiplier: <multiplier>
          Whitelist: <true/false>
          List:
            - <Material>
            - <Material>-<speed multiplier>
            - <etc.>
    Through:
      Maximum_Through_Amount: <amount>
      Blocks:
        Allow_Any: <true/false>
        Default_Speed_Multiplier: <multiplier>
        Whitelist: <true/false>
        List:
          - <Material>
          - <Material>-<speed multiplier>
          - <etc.>
      Entities:
        Allow_Any: <true/false>
        Default_Speed_Multiplier: <multiplier>
        Whitelist: <true/false>
        List:
          - <EntityType>
          - <EntityType>-<speed multiplier>
          - <etc.>
    Mechanics: <MechanicsSerializer>
```

#### Projectile: \<path to another Projectile key\>

If you don't want to duplicate same kind of `projectile` settings for each weapon,
you can simply make one and use it in each weapon. It is optional to use this, but recommended.

Example where weapons `my_weapon` and `my_other_weapon` would both use `my_projectile`
as their projectile configurations.
```yaml
my_weapon:
  Projectile: "my_projectile.Projectile"
  Shoot: <shoot configurations>
  Reload: <reload configurations>
  <etc.>

my_other_weapon:
  Projectile: "my_projectile.Projectile"
  Shoot: <shoot configurations>
  Reload: <reload configurations>
  <etc.>

my_projectile:
  Projectile:
    Projectile_Settings: ...
    Sticky: ...
    <etc.>
```

## Projectile_Settings
Defines the appearance and movement of the projectile

#### `Type`: \<ProjectileType\>

What the projectile appears as, which is either an entity or invisible.  
For entity types, check [references](References#entities).  
If you want the projectile to be invisible, use `"invisible"`. Using `invisible` has better performance since pitch and yaw calculations aren't required and there isn't a need to send movement packets of the entity.  

#### `Projectile_Item_Or_Block`: \<ItemSerializer\>
The extra data `Type` requires or is optional to use.
* `falling_block`, `dropped_item`
  * Requires this data and the entity is represented as the serializer item's type
* `armor_stand`
  * Optional data. Item is set to armor stand head, the entity is set invisible and offset is added so that armor stand head is at the correct location

This just uses the [item serializer](General#item-serializer).  

#### `Gravity`: \<Double\>
How much vertical deceleration to apply. Negative numbers
make the projectile float upwards. `0.05` is a good number for this.

#### `Minimum`:
* `Speed`: \<Double\>
    * The minimum speed the projectile can travel at.
* `Remove_Projectile`: \<Boolean\>
    * Whether to remove the projectile when the minimum speed is reached.
    * true = The projectile will be removed when the minimum speed is reached.

#### `Maximum`:
* `Speed`: \<Double\>
    * The maximum speed the projectile can travel at.
* `Remove_Projectile`: \<Boolean\>
    * Whether to remove the projectile when the maximum speed is reached.

#### `Decrease_Motion`:
Think about speed. You cannot multiply the speed by a negative number. A number `(0.0, 1.0)` will slow the
projectile down. A number `1.0` will keep the projectile at a constant speed. A number `(1.0, ∞)` will
increase the speed.

* `Base`: \<Double\>
    * The amount to multiply the speed by every tick.
* `In_Water`: \<Double\>
    * The amount to multiply the speed by when the projectile is in liquid.
* `When_Raining_Or_Snowing`: \<Double\>
    * The amount to multiply the speed by when it is raining or snowing.

#### `Disable_Entity_Collisions`: \<Boolean\>
Allows disabling entity collision checks for a performance boost.  
If this is `true` only block collisions are checked when ticking this projectile.  
For example useful when using explosives that don't necessarily need to care about entities.  

#### `Maximum_Alive_Ticks`: \<Integer\>
Defines the maximum amount of ticks projectile can be alive.  
Defaults to `600` which is equal to `30` seconds.

## Sticky
Defines to which blocks and entities this projectile can stick to.

#### `Blocks`:
* `Allow_Any`: \<Boolean\>
    * If this is true then all blocks are stickable.
    * This overrides `Whitelist` and `List`.
* `Whitelist`: \<Boolean\>
    * Whether the use `List` as whitelist or blacklist.
    * `True` = only blocks listed in `List` can be sticked to.
* `List`: \<Material list\>
    * [Material](References#materials) list of stickable/unstickable blocks depending on `Whitelist`.

#### `Entities`:
* `Allow_Any`: \<Boolean\>
    * If this is true then all entities are stickable.
    * This overrides `Whitelist` and `List`.
* `Whitelist`: \<Boolean\>
    * Whether the use `List` as whitelist or blacklist.
    * `True` = only entities listed in `List` can be sticked to.
* `List`: \<EntityType list\>
    * [Entity](References#entities) list of stickable/unstickable entities depending on `Whitelist`.

## Bouncy
Defines from which blocks and entities this projectile bounce off.

#### `Maximum_Bounce_Amount`: \<Integer\>

The maximum amount this projectile can bounce off from entities and blocks.  
Defaults to `1`. Setting value to `-1` means infinite.

#### `Blocks`:
* `Allow_Any`: \<Boolean\>
    * If this is true then all blocks are valid.
    * This overrides `Whitelist` and `List`.
* `Default_Speed_Multiplier`: \<Double\>
    * The number to multiply the projectile speed by.
    * This is the default speed multiplier, meaning that if the following list
      does not contain specific information for speed about the hit block, then it defaults
      to this value.
* `Whitelist`: \<Boolean\>
    * Whether the use `List` as whitelist or blacklist.
    * `True` = only blocks listed in `List` can be bounced off.
* `List`: \<Material list\>
    * [Material](References#materials) list of bounceable blocks depending on `Whitelist`.
    * Second arg is `speed multiplier` which multiplies the projectile's current speed with its value.

#### `Entities`:
* `Allow_Any`: \<Boolean\>
    * If this is true then all entities are valid.
    * This overrides `Whitelist` and `List`.
* `Default_Speed_Multiplier`: \<Double\>
    * The number to multiply the projectile speed by.
    * This is the default speed multiplier, meaning that if the following list
      does not contain specific information for speed about the hit entity, then it defaults
      to this value.
* `Whitelist`: \<Boolean\>
    * Whether the use `List` as whitelist or blacklist.
    * `True` = only entities listed in `List` can be bounced off.
* `List`: \<EntityType list\>
    * [Entity](References#entities) list of bounceable entities depending on `Whitelist`.
    * Second arg is `speed multiplier` which multiplies the projectile's current speed with its value.

#### `Rolling`:
This is useful for grenades for example. First, you want them to bounce off walls and
when the motion gets low enough they'll just start rolling on the ground. When the motion of the projectile decreases to near `0`, it is automatically sticked to the current block below.

* `Required_Motion_To_Start_Rolling`: \<Double\>
    * Defines the required motion to start rolling.
    * When the speed of projectile goes below this value, it will start rolling instead of bouncing
* `Blocks`: \<Blocks\>
    * Same as above `Blocks` configuration, but used with rolling and the speed multiplier is based on the block below the projectile.

## Through
Defines which blocks and entities the projectile can pass through. This is how you define bullet penetration.

#### `Maximum_Through_Amount`: \<Integer\>

The maximum amount of this projectile can go through entities and blocks.  
Defaults to `1`. Setting value to `-1` means infinite.

#### `Blocks`:
* `Allow_Any`: \<Boolean\>
    * If this is true then all blocks are valid.
    * This overrides `Whitelist` and `List`.
* `Default_Speed_Multiplier`: \<Double\>
    * The number to multiply the projectile speed by.
    * This is the default speed multiplier, meaning that if the following list
      does not contain specific information for speed about the hit block, then it defaults
      to this value.
* `Whitelist`: \<Boolean\>
    * Whether the use `List` as whitelist or blacklist.
    * `True` = only blocks listed in `List` can be passed through.
* `List`: \<Material list\>
    * [Material](References#materials) list of valid blocks depending on `Whitelist`.
    * Second arg is `speed multiplier` which multiplies the projectile's current speed with its value.

#### `Entities`:
* `Allow_Any`: \<Boolean\>
    * If this is true then all entities are valid.
    * This overrides `Whitelist` and `List`.
* `Default_Speed_Multiplier`: \<Double\>
    * The number to multiply the projectile speed by.
    * This is the default speed multiplier, meaning that if the following list.
      does not contain specific information for speed about the hit entity, then it defaults
      to this value.
* `Whitelist`: \<Boolean\>
    * Whether the use `List` as whitelist or blacklist.
    * `True` = only entities listed in `List` can be passed through.
* `List`: \<EntityType list\>
    * [Entity](References#entities) list of valid entities depending on `Whitelist`.
    * Second arg is `speed multiplier` which multiplies the projectile's current speed with its value.

## Mechanics:
Casts mechanics to projectile's location. Useful when you want to make beeping for a grenade.  
See [the wiki for mechanics](General#mechanics)