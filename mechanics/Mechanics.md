## Quick Links
* [Getting Started](#Getting_Started)
* [Mechanics](#Mechanics)
* [Targeters](#Targeters)
* [Conditions](#Conditions)
* [Examples](#Examples)

This is Weapon<u>**Mechanics**</u> after all, so no wonder Mechanics gets its own wiki page! You may 
have noticed that the wiki is filled with lines like `Weapon_Get_Mechanics: <Mechanics>`. The 
**<Mechanics>** tag means the config key uses all the options on this wiki page.

## Getting Started
Each line in the list consists of 3 important components:

| Component                   | Quick Description                        | Example                                 |      Required      |
|-----------------------------|------------------------------------------|-----------------------------------------|:------------------:|
| [Mechanic](#Mechanics)      | The action                               | `Sound(sound=ENTITY_GENERIC_EXPLOSION)` | :heavy_check_mark: |
| [Targeter](#Targeters)      | Who the action is affecting              | `@Source`                               |        :x:         |
| [Condition(s)](#Conditions) | Who *exactly* should the targeter affect | `?Biome(biome=PLAINS)`                  |        :x:         |

I understand your confusion, but before you ask for help, please take a look at 
[the wiki examples](#Examples) and the [default weapons](https://github.com/WeaponMechanics/MechanicsMain/tree/master/WeaponMechanics/src/main/resources/WeaponMechanics/weapons).

## Mechanics
Mechanics define the action. From sending a message to smiting your enemies. Each line needs to start
with the mechanic (The mechanic always comes before the targeters and conditions). 

Every Mechanic has these options available to them:

| Argument          | Description                                    | Default Value |
|-------------------|------------------------------------------------|:-------------:|
| `repeatInterval`  | The number of ticks between repetitions        |       1       |
| `repeatAmount`    | How many times to repeat the mechanic          |       1       |
| `delayBeforePlay` | The number of ticks before the mechanic spawns |       0       |

#### List of Mechanics

| Mechanic      | Quick Description                                           | Requires Entity Targeter | Requires Addon                                                         |
|---------------|-------------------------------------------------------------|:------------------------:|------------------------------------------------------------------------|
| `ActionBar`   | Sends a colored message to the player's action bar          |    :heavy_check_mark:    |                                                                        |
| `BossBar`     | Creates a bossbar at the top of the player's screen         |    :heavy_check_mark:    |                                                                        |
| `CustomSound` | Plays a sound from a resource pack at the targeted location |           :x:            |                                                                        |
| `Firework`    | Spawns a "fake" firework at the targeted location           |           :x:            |                                                                        |
| `Leap`        | Pushes the source entity towards the target                 |           :x:            |                                                                        |
| `Message`     | Sends a colored message in chat                             |    :heavy_check_mark:    |                                                                        |
| `Particle`    | Spawns a particle at the targeted location                  |           :x:            | [WeaponMechanicsCosmetics](https://www.spigotmc.org/resources/104539/) |
| `Potion`      | Effects the targeted entity with a potion effect            |    :heavy_check_mark:    |                                                                        |
| `Sound`       | Plays a sound at the targeted location                      |           :x:            |                                                                        |
| `Title`       | Sends a colored title and subtitle to the player            |    :heavy_check_mark:    |                                                                        |


## Targeters
Targeters define *WHO* or *WHERE* gets effects by the Mechanic. Some targeters only target 1 entity, 
and some targeters effect many entities. Targeters are prefixed with the `@` symbol. You can only have
1 targeter on each line (So instead of using multiple targeters, copy)

A targeter is not required, and defaults to `@Source`, so these 2 are equivalent.
```yaml
  - Sound(sound=ENTITY_GENERIC_EXPLOSION) @Source
  - Sound(sound=ENTITY_GENERIC_EXPLOSION) 
```



## Conditions
Conditions are used to filter out specific entities from Targeters. Conditions are not required. 
By default, no conditions are used. Conditions are prefixed with the `?` symbol. You can use as 
many conditions as you would like on one line. 

## Examples