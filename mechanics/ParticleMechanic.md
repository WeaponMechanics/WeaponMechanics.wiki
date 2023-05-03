## Particle Mechanic
The particle mechanic can be used to spawn particles. These can be used for muzzle flashes,
water splash effects, blood, and anything else you can think of. This requires 
[WeaponMechanicsCosmetics](https://www.spigotmc.org/resources/104539/) (PREMIUM) to be installed.

| Argument           | Description                                                                                                                                                                          | Default Value |
|--------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------:|
| `particle`         | Which [particle](References#particles)                                                                                                                                               |   *Required   |
| `color`            | The [color](General#color-serializer) of particle if you are using `REDSTONE`, `SPELL_MOB`, or `DUST_COLOR_TRANSITION` for your particle                                             |     None      |
| `fade_color`        | The [color](General#color-serializer) of the particle to FADE INTO if you are using the `DUST_COLOR_TRANSITION` particle                                                             |     None      |
| `size`             | The scale of the particle if you are using the `REDSTONE` or `DUST_COLOR_TRANSITION` particles. Values between 0 and 1 make the particle smaller.                                    |      1.0      |
| `count`            | Defines the number of particles to spawn. Please don't use this option unless you know what you are doing.                                                                           |       1       |
| `noise`            | Defines how randomly to spread out the particles. So `1 2 1` will spread the particles 1 block horizontally and 2 blocks vertically. This option cannot be used with velocity        |  0.0 0.0 0.0  |
| `velocity`         | Defines the motion of the particles after they spawn. This option cannot be used with the `count`, nor `velocity` options                                                            |  0.0 0.0 0.0  |
| `alwaysShow`       | If set to `true`, the player will see the particle from very far away. `false` will hide the particle if it is too far away                                                          |     false     |
| `viewers`          | This is a [targeter](Mechanics#Targeters) that defines who can see the particle. Do not use the `@` symbol, remove it for this. [What is this option?](https://youtu.be/pFsVM4fQNHo) |    World()    |
| `viewerConditions` | This is a [list of conditions](Mechanics#Conditions) that defines who can see the particle. Used to make per-player sound effects. Do not use the `?` symbol, remove it for this.    |  empty list   |

Only want 1 particle? Then **Leave the `count` option blank**. The plugin will automatically
fill in the number for you. If you use this count option, you will not be able to use the `velocity`
option. 

## Example 1
```yaml
Mechanics:
  - "Particle{particle=FLAME} @World{}"
```
This example spawns 1 flame particle on every player in the current world. 

## Example 2
```yaml
Mechanics:
  - "Particle{particle=SMOKE, velocity=~0 0 1} @Source{offset=~0 1 0.5}"
```
This example spawns 1 smoke particle. The particle will be spawned 1 block above and 0.5 blocks in front
of the source. The smoke particle will be moving forward at 1m/s after it spawns. This can be used to make
the muzzle flash effect (but you will have to adjust the numbers slightly, so it looks like the particle
is coming out of the gun). 

## Example 3
```yaml
Mechanics:
  - "Particle{particle=DUST_COLOR_TRANSITION, color=#FF0000, fade_color=#00FF00, size=0.5, repeatAmount=10, repeatInterval=9} @Target"
```
This example spawns 1 dust particle that changes color from red to green. The particle will be half of its
original size. The particle will spawn 10 times in total (1 time every half second).
