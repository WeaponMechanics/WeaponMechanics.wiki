This section defines how your projectile moves and interacts with the environment. Remember that your projectiles
are not actual entities. Instead, WeaponMechanics uses math and ray-tracing to simulate the position/movement of the 
projectile. 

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
      Drag:
        Base: <multiplier>
        In_Water: <multiplier>
        When_Raining_Or_Snowing: <multiplier>
      Disable_Entity_Collisions: <true/false>
      Maximum_Alive_Ticks: <ticks>
      Maximum_Travel_Distance: <distance>
      Size: <projectile size>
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
          - <Material> <speed multiplier>
          - <etc.>
      Entities:
        Allow_Any: <true/false>
        Default_Speed_Multiplier: <multiplier>
        Whitelist: <true/false>
        List:
          - <EntityType>
          - <EntityType> <speed multiplier>
          - <etc.>
      Rolling:
        Required_Motion_To_Start_Rolling: <speed>
        Blocks:
          Allow_Any: <true/false>
          Default_Speed_Multiplier: <multiplier>
          Whitelist: <true/false>
          List:
            - <Material>
            - <Material> <speed multiplier>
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
          - <EntityType> <speed multiplier>
          - <etc.>
    Mechanics: <Mechanics>
```

#### Projectile: \<path to another Projectile key\>

Usually, you want to reuse projectile configurations between weapons (to avoid retyping the same
config over and over). Here is a basic example:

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
Which entity does the projectile look like? It can look like an arrow, a snowball, a fireball, an end dragon, or any kind of entity type you want.
Projectiles can also be hidden by using `"invisible"` for this option (This helps save some CPU performance). For a list of entites, check
[here](References#entities).

#### `Projectile_Item_Or_Block`: \<ItemSerializer\>
Some entities can use an item for extra data. A `DROPPED_ITEM` ***requires*** it to determine which item to drop. `FALLING_BLOCK`
***requires*** it to determine which block to use. `ARMOR_STAND` will add any item here on it's head. The armor stand is very useful
for showing custom ammo models, like a rocket for an RPG. 

This uses the [item serializer](General#item-serializer).  

#### `Gravity`: \<Double\>
This defines vertical acceleration. Positive numbers make the projectile fall down over time, and negative numbers
make the projectile float up over time. The numbers are in `blocks/second^2`. Vanilla Minecraft uses `10` here. 
Earth's gravity is about `9.8`, and the Moon's gravity is about `1.62`. Using `0` will make the projectile float 
in a straight line.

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

#### `Drag`:
Drag allows you to multiply projectile velocity by a number every tick. Of course, this means that you cannot 
use a negative number, since that will cause the projectile to "flip-flop" back and fourth. Since we want the
projectile to slow down, we should use a number between `0.0` and `1.0` (But you probably want to keep this 
between `0.9` and `1.0`, otherwise the projectile may slow down too quickly). Using exactly `1.0` will keep 
speed constant, and using any number above `1.0` will increase speed over time. 

* `Base`: \<Double\>
    * The amount to multiply the speed by every tick.
* `In_Water`: \<Double\>
    * The amount to multiply the speed by when the projectile is in liquid.
* `When_Raining_Or_Snowing`: \<Double\>
    * The amount to multiply the speed by when it is raining or snowing.

#### `Disable_Entity_Collisions`: \<Boolean\>
Setting this to `true` will stop the projectile from colliding with entities. This is useful for providing
a CPU performance boost to your projectile, but it will disable all entity interacts (YES, that includes
damaging entities!!!). You should probably only use this with grenades, since they don't need to be able to
hit entities. 

#### `Maximum_Alive_Ticks`: \<Integer\>
Defines the maximum amount of time, in ticks, in which projectile can be alive.  
Defaults to `600` which is equal to `30` seconds.  

#### `Maximum_Travel_Distance`: \<Double\>
Defines the maximum amount of distance this projectile can travel before being removed.  

#### `Size`: \<Double\>
Defines the size of projectile that is used for hit detection. This size is added to each direction. Meaning `0.5` is
same as 1x1x1 in size. Important note about using this is that, this only works
for entities and NOT for blocks.  
Defaults to `0.1`. As an example `arrow` and `snowball` have this set to `0.3` in vanilla.

## Sticky
Defines which blocks and entities this projectile can stick to.

#### `Blocks`:
* `Allow_Any`: \<Boolean\>
    * If this is true then the projectile can stick to all blocks.
    * This overrides `Whitelist` and `List`.
* `Whitelist`: \<Boolean\>
    * Whether the use `List` as whitelist or blacklist.
    * `True` = only blocks listed in `List` can be stuck to. 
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
    * The second argument is `speed multiplier` which multiplies the projectile's current speed with its value.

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
    * Second argument is `speed multiplier` which multiplies the projectile's current speed with its value.

#### `Rolling`:
This is useful for grenades for example. First, you want them to bounce off walls and
when the motion gets low enough they'll just start rolling on the ground. When the motion of the projectile decreases to near `0`, it is automatically stuck to the current block below.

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
    * Second argument is `speed multiplier` which multiplies the projectile's current speed with its value.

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
    * The second argument is `speed multiplier` which multiplies the projectile's current speed with its value.

## Mechanics:
Casts mechanics to projectile's location. Useful when you want to make beeping for a grenade.  
See [the wiki for mechanics](Mechanics)