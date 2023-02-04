```yaml
  Explosion:
    Knockback_Multiplier: <Double>>
    Explosion_Exposure: <Default/Distance/None>
    Explosion_Shape: <Sphere/Cube/Parabola/Default>
    Explosion_Type_Data:
      Yield: <Double>
      Radius: <Double>
      Angle: <Double>
      Depth: <Double>
      Width: <Double>
      Height: <Double>
      Rays: <Integer>
    Detonation:
      Delay_After_Impact: <Ticks>
      Remove_Projectile_On_Detonation: <true/false>
      Impact_When:
        Spawn: <true/false>
        Entity: <true/false>
        Block: <true/false>
    Cluster_Bomb:
      Split_Projectile: <ProjectileSerializer> 
      Projectile_Speed: <Double>
      Number_Of_Bombs: <Integer> 
      Number_Of_Splits: <Integer> 
      Detonation:
        Delay_After_Impact: <Ticks>
        Remove_Projectile_On_Detonation: <true/false>
        Impact_When:
          Spawn: <true/false>
          Entity: <true/false>
          Block: <true/false>
      Mechanics: <Mechanics>
    Airstrike:
      Dropped_Projectile: <ProjectileSerializer>
      Minimum_Bombs: <Integer> 
      Maximum_Bombs: <Integer>
      Height: <Double> 
      Vertical_Randomness: <Double> 
      Distance_Between_Bombs: <Double> 
      Maximum_Distance_From_Center: <Double>
      Layers: <Integer> 
      Delay_Between_Layers: <Integer>
      Detonation:
        Delay_After_Impact: <Ticks>
        Remove_Projectile_On_Detonation: <true/false>
        Impact_When:
          Spawn: <true/false>
          Entity: <true/false>
          Block: <true/false>
      Mechanics: <Mechanics>
    Block_Damage:
      Spawn_Falling_Block_Chance: <Chance>
      Drop_Broken_Block_Chance: <Chance>
      Damage_Per_Hit: <Integer>
      Default_Block_Durability: <Integer>
      Default_Mode: <CANCEL/BREAK/CRACK>
      Default_Mask: <Material>
      Blocks:
        - <Material*> <CANCEL/BREAK/CRACK*> <ShotsToBreakBlock> <Mask>
    Regeneration:
      Ticks_Before_Start: <Integer> 
      Max_Blocks_Per_Update: <Integer> 
      Ticks_Between_Updates: <Integer>
    Flashbang:
      Effect_Distance: <Double>
      Mechanics: <Mechanics>
    Mechanics: <Mechanics>
```

#### `Knockback_Multiplier`: 
If this is `0.0`, entities will not be knocked back. Knockback is based on your `Explosion_Exposure` (more
explosion exposure = more knockback). `1.0` is the default amount of knockback. `2.0` is double knockback.

#### `Explosion_Exposure`:
An entity's exposure determines how much damage they take. Let say the maximum damage an explosion can do is `10`.
If the entity has `58%` exposure, then the entity will take `10 * 0.58 = 5.8` damage. Some explosion exposures
use more CPU resources than others.
* `Default`:
  * Replicates vanilla Minecraft explosion behavior.
  * This is the most resource-intensive method.
  * Influenced by block obstructions and distance to the explosion.
* `Distance`:
  * An entity's distance to the explosion's origin decides "how exposed" they are to the explosion.
* `None`:
  * Most lightweight method.
  * Exposure is always `100%`.
  * You should only use this if your server is super laggy due to explosions (Even then, you should not use this!).

#### `Explosion_Shape`:
Determines the shape of the blocks that are blown up.
* `Sphere`: 
  * Spherical shaped explosion, takes the argument(s): `Radius`.
* `Cube`: 
  * Cubical shaped explosion, takes the argument(s): `Height`, `Width`.
* `Parabola`: 
  * Parabolic shaped explosion, takes the argument(s): `Depth`, `Angle`.
* `Default`: 
  * Replicates the [Vanilla_Explosion], takes the argument(s): `Yield`, `Rays`.

#### `Explosion_Type_Data`:
The arguments taken by the shape of the explosion. Note, only arguments used from the explosion's shape will be used.
For example, `Explosion_Shape: SPHERE` will only use `Radius`.
* `Yield`:
  * This is like the explosion's radius, but it will always be smaller than the radius.
  * For reference, `tnt = 4`, `creeper = 3`, `charged creeper = 6`.
* `Radius`:
  * The radius is how far from the center of the explosion blocks will be destroyed.
* `Angle`:
  * This one requires algebra to understand. Consider the following: `y = mx^2 + b`, 
  point slope formula. `Angle` is the same as `m`, so `Angle` is the slope of the parabola.
  * For reference, `0.5` is a good value for smaller explosions.
* `Depth`:
  * This one requires algebra to understand. Consider the following: `y = mx^2 + b`, 
  point slope formula. `Depth` is the same as `b`, so `Depth` is the y-offset of the parabola.
  * Note: This should be a negative value!
* `Width`:
  * How wide the explosion is.
* `Height`:
  * How tall the explosion is.
* `Rays`:
  * How many rays are shot out of each block face.
  * The default value that Minecraft uses is 16
    * The vanilla Minecraft value **NEVER** changes, regardless of `yield`. You can change it here for lag reasons or to allow more giant explosions to look better
    * If `Yield` is above ~10, then you should increase this number (To make explosions look better)
    * If `Yield` is below ~5, then you should decrease this number (To help cause less lag)
  * Here is a [wiki](https://minecraft.gamepedia.com/Explosion) explaining how this works
  
Alright, I understand that is probably a bit confusing, so I suggest looking at [the examples](#Examples)
for some help.

#### `Detonation`:
Determines when the explosion triggers. For some explosives, you may want the explosion
to occur on impact with anything, but for others, you may want them to explode on a 10
second timer.

* `Delay_After_Impact`: 
  * The delay, in ticks, before the explosion occurs.
* `Remove_Projectile_On_Detonation`:
  * Whether to remove projectile on detonation.
  * Should be used when `Impact_When.Spawn: true`.
* `Impact_When`:
  * `Spawn`: Explosion triggers after spawning. Good for grenades.
  * `Entity`: Explosion triggers after colliding with an entity.
  * `Block`: Explosion triggers after colliding with a **solid** block.

#### `Cluster_Bomb`:
Cluster bombs are a fun explosion option that, after the initial explosion, spawns more
bombs that explode. This feature can spread out explosions and make them feel
more randomized.

  * `Split_Projectile`:
    * This is the projectile that is spawned from the initial explosion.
    * If you delete this line, the projectile defaults to the weapon's projectile.
  * `Projectile_Speed`:
    * The speed to spawn the split projectiles with.
    * If you use 40, for example, 40 / 10 * 20 = 80 blocks per second.
  * `Number_Of_Bombs`:
    * The number of projectiles to spawn for every explosion. 
  * `Number_Of_Splits`:
    * The number of times an explosion should split off into more explosions.
    * For most uses, this number can be 1.
    * For programmers, this is [recursion]
  * `Detonation:`
    * Same as detonation [above](#detonation), but this is only used for bombs after the first split
  * `Mechanics`:
    * See the [Mechanics wiki](Mechanics).
    * `@Source{}`=The shooter of the weapon, `@Target{}`=The split location (never has an entity)

#### `Airstrike`:
An air strike is a dropping of explosives from the sky. This is generally used for flare guns. For
some inspiration, an airstrike could be a nuclear missile, a bunker buster, a volley of missiles, a
carpet bombing, or gas bombing (Mojang does not comply with the Geneva conventions).

  * `Dropped_Projectile`: 
    * This is the projectile that is dropped from the air.
    * If you delete this line, the projectile defaults to the weapon's projectile.
    * I strongly recommend using this feature.
      * This is because you want a flare to look one way and a missile/bomb to look another.
      * You may also want to change how the missile moves compared to the flare.
      * You can [increase the gravity](Projectile#gravity-double) on this projectile to make it fall faster.
    * How to configure a [[Projectile]].
  * `Minimum_Bombs`:
    * The minimum number of bombs that will be dropped.
    * Make sure `Minimum_Bombs <= Maximum_Bombs`.
  * `Maximum_Bombs`:
    * The maximum number of bombs that will be dropped.
    * Make sure `Maximum_Bombs >= Minimum_Bombs`.
  * `Height`:
    * How many blocks above the projectile to drop the bombs.
  * `Vertical_Randomness`:
    * The randomness, in blocks, to apply to the dropped bomb's starting y position.
    * This is to make the bombs staggered.
  * `Distance_Between_Bombs`:
    * The minimum amount of horizontal distance between any two dropped bombs.
    * Setting this to `0` may give a minor performance increase.
    * Try to ensure enough space (Defined as `Maximum_Distance_From_Center`) to
    fit the `Maximum_Bombs`. Otherwise, WeaponMechanics will get confused and use
    more CPU power every time it tries to spawn this air strike.
  * `Maximum_Distance_From_Center`:
    * How far away from the explosion's origin should we spawn air strikes?
  * `Layers`:
    * How many times to loop the airstrike (Effectively spawning multiple air strikes).
    * Defaults to `1`.
  * `Delay_Between_Layers`:
    * This is the delay, in ticks, between each layer defined in `Layers`.
  * `Detonation:`
    * Same as detonation [above](#detonation), but this is only used for the actual airstrike bombs
  * `Mechanics`:
    * See the [Mechanics wiki](Mechanics).
    * `@Source{}`=The shooter of the weapon, `@Target{}`=The flare's location (never has an entity)

#### `Block_Damage`:
`Block_Damage` allows control over how damage applies to blocks. For example, if you only
want blocks to crack instead of break, or if you want blocks like stone/concrete/bricks/etc to take
more damage before breaking.

If you don't want to cause any sort of block damage, don't add `Block_Damage` to your weapon.
This will cause block calculations to be skipped entirely.

* `Spawn_Falling_Block_Chance`:
  * The chance of spawning a falling block of the block that is broken.
  * Setting this to `50%` means that half of the broken blocks will be "flung" up.
  * Note that these falling blocks are completely fake and will not affect your world in any way.
* `Drop_Broken_Block_Chance`:
  * The chance of spawning an item from breaking a block. 
  * This probably shouldn't be used with block regeneration (Since the block might regenerate AND drop).
  * Set this to a number between 0% and 100% (**make sure to include the %**)
* `Damage_Per_Hit`: 
  * How much damage to deal to the block. Defaults to 1.
* `Default_Block_Durability`:
  * Defines how many hits it takes to break blocks. 
  * This can be overridden per block in the `Blocks` list.
* `Default_Mode`:
  * Defines how blocks should be damaged.
  * `CANCEL`: Don't apply any damage to blocks.
  * `CRACK`: Show block cracking animation, but don't break the blocks.
  * `BREAK`: Show block cracking animation, then break the blocks. 
  * This can be overridden per block in the `Blocks` list.
* `Default_Mask`:
  * Defines the [material](References#materials) used to replace the block.
  * Default value is `AIR`, which breaks the blocks.
  * For paintball-style guns, you could set this to `RED_CONCRETE`.
  * This can be overridden per block in the `Blocks` list.
* `Block_List`:
  * Format is: `<Material> <CANCEL/CRACK/BREAK> <Integer>~<Material>`
  * See [Materials for your version](References#materials).
  * Examples:
    * `- BEDROCK CANCEL` Stops bedrock from being broken
    * `- DIRT BREAK` Destroys dirt with one shot.
    * `- OBSIDIAN CRACK 5` Shows the full crack animation after five shots but doesn't break.
    * `- GRAY_STAINED_GLASS_PANE BREAK 1 DIRT` Destroys gray stained-glass panes and replaces it with dirt with one shot (`1.13` and higher).
    * `- $glass BREAK 2` breaks all glass block types in 2 shots.

#### `Regeneration`:
This should be used together with `Block_Damage`. If you don't want blocks to regenerate, 
don't add this. [Look here](https://gist.github.com/CJCrafter/91bf4828ca8401977eeb7e56207fbf26) for examples.

Note: Block regeneration isn't perfect. Redstone (especially redstone loops) can cause redstone to break
before/during block regeneration. Hopper-reliant systems (Like item sorters) will also have minor issues.
To my knowledge, everything else works fine, and blocks regenerate as you would expect. If this worries you, you
can protect your Redstone using world guard flags.

* `Ticks_Before_Start`: 
  * The time, in ticks, before blocks will begin to regenerate.
* `Max_Blocks_Per_Update`: 
  * How many blocks to regenerate at a time.
* `Ticks_Between_Updates`: 
  * The time, in ticks, between block regenerations.

#### `Flashbang`:
A flashbang is a suppressive weapon commonly used by SWAT teams. [Click here](https://www.youtube.com/watch?v=BAb_LpCbD7M)
for a video demonstrating what a flashbang is. In video game design, it is common for a flashbang to cause your
screen to turn white, but in reality, they only stun your ears (not your eyes).

* `Effect_Distance`:
  * The distance, in blocks, that the flashbang will affect players
* `Mechanics`:
  * These mechanics affect all players hit by the flashbang. 
  * You should probably play an ear-ringing sound.
  * `@Source{}`=The shooter of the weapon, `@Target{}`=The victim who was flashed (always has an entity) 
  * See the [wiki for Mechanics](Mechanics)

#### `Mechanics`:
These mechanics are played the moment the explosion occurs. See the [wiki for Mechanics](Mechanics).

`@Source{}`=The shooter of the weapon, `@Target{}`=The origin of the explosion (never has an entity) 

## Example:
This explosion breaks a few specific blocks (see below) in a 5.5-block radius (using the vanilla explosion
method). Blocks begin to regenerate after 2 minutes. 

Bedrock, obsidian, and netherite cannot be damaged. Any material that has "glass"
in its name is broken in 2 shots, except for any material with "glass_pane" in the name, which can
be broken in 1 shot. Any material with "wood" in the name can be broken in 6 shots, and dirt can be
broken in 4 shots. All other materials cannot be broken, but they appear to take 12 shots of damage
and show the crack animation. 10 seconds after a block is broken, it is regenerated.
```yaml
  Explosion:
    Explosion_Exposure: DEFAULT
    Explosion_Shape: DEFAULT
    Explosion_Type_Data:
      Yield: 5.5
    Block_Damage: 
      Spawn_Falling_Block_Chance: 20% 
      Default_Block_Durability: 12
      Default_Mode: CRACK
      Blocks:
        - bedrock CANCEL
        - obsidian CANCEL
        - netherite_block CANCEL
        - $glass BREAK 2
        - $glass_pane BREAK 1
        - $wood BREAK 6
        - dirt BREAK 4
    Regeneration:
      Ticks_Before_Start: 2400 
      Max_Blocks_Per_Update: 4
      Ticks_Between_Updates: 5
```

[Vanilla_Explosion]: https://minecraft.gamepedia.com/Explosion