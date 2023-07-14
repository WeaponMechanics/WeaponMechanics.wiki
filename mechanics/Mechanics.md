## Quick Links

* [Youtube Tutorial](https://www.youtube.com/watch?v=q8Oh2qsiCH0)
* [Getting Started](#Getting-Started)
* [Mechanics](#Mechanics)
* [Targeters](#Targeters)
* [Conditions](#Conditions)
* [Examples](#Examples)

This is Weapon<u>**Mechanics**</u> after all, so no wonder Mechanics gets its own wiki page! You may
have noticed that the wiki is filled with lines like `Weapon_Get_Mechanics: <Mechanics>`. The
**\<Mechanics\>** tag means the config key uses all the options on this wiki page.

## Getting Started

Make sure to [watch our tutorial](https://www.youtube.com/watch?v=q8Oh2qsiCH0) for using Mechanics!

Each line in the list consists of 3 important components:

| Component                   | Quick Description                        | Example                               |      Required      |
|-----------------------------|------------------------------------------|---------------------------------------|:------------------:|
| [Mechanic](#Mechanics)      | The action                               | `Sound{sound=ENTITY_GENERIC_EXPLODE}` | :heavy_check_mark: |
| [Targeter](#Targeters)      | Who the action is affecting              | `@Source{}`                           |        :x:         |
| [Condition(s)](#Conditions) | Who *exactly* should the targeter affect | `?Biome{biome=PLAINS}`                |        :x:         |

I understand your confusion, but before you ask for help, please take a look at
[the wiki examples](#Examples).

## Mechanics

Mechanics define the action. From sending a message to smiting your enemies. Each line needs to start
with the mechanic (The mechanic always comes before the targeters and conditions).

Every Mechanic has these options available to them:

| Argument          | Description                                    | Default Value |
|-------------------|------------------------------------------------|:-------------:|
| `repeatInterval`  | The number of ticks between repetitions        |       1       |
| `repeatAmount`    | How many times to repeat the mechanic          |       1       |
| `delayBeforePlay` | The number of ticks before the mechanic spawns |       0       |
| `chance`          | The chance the mechanic happens                |     100%      |

#### List of Mechanics

| Mechanic                                       | Quick Description                                           | Requires Entity Targeter | Requires Addon                                                         |
|------------------------------------------------|-------------------------------------------------------------|:------------------------:|------------------------------------------------------------------------|
| [ActionBar](ActionBarMechanic)                 | Sends a colored message to the player's action bar          |    :heavy_check_mark:    |                                                                        |
| [BossBar](BossBarMechanic)                     | Creates a bossbar at the top of the player's screen         |    :heavy_check_mark:    |                                                                        |
| [Command](CommandMechanic)                     | Forces the player (or console) to execute a command         |    :heavy_check_mark:    |                                                                        |
| [CustomSound](CustomSoundMechanic)             | Plays a sound from a resource pack at the targeted location |           :x:            |                                                                        |
| [FakeItem](FakeItemMechanic)                   | Spawns a "fake" dropped item at the targeted location       |           :x:            | [WeaponMechanicsCosmetics](https://www.spigotmc.org/resources/104539/) |
| [Firework](FireworkMechanic)                   | Spawns a "fake" firework at the targeted location           |           :x:            |                                                                        |
| [Flinch](FlinchMechanic)                       | Causes the player's screen to shake                         |    :heavy_check_mark:    | [WeaponMechanicsCosmetics](https://www.spigotmc.org/resources/104539/) |
| [Leap](LeapMechanic)                           | Pushes the source entity towards the target                 |           :x:            |                                                                        |
| [Message](MessageMechanic)                     | Sends a colored message in chat                             |    :heavy_check_mark:    |                                                                        |
| [Particle](ParticleMechanic)                   | Spawns a particle at the targeted location                  |           :x:            | [WeaponMechanicsCosmetics](https://www.spigotmc.org/resources/104539/) |
| [Potion](PotionMechanic)                       | Effects the targeted entity with a potion effect            |    :heavy_check_mark:    |                                                                        |
| [Push](PushMechanic)                           | Pushes the target entity away from the source               |    :heavy_check_mark:    |                                                                        |
| [Sound](SoundMechanic)                         | Plays a sound at the targeted location                      |           :x:            |                                                                        |
| [Title](TitleMechanic)                         | Sends a colored title and subtitle to the player            |    :heavy_check_mark:    |                                                                        |
| [WardenDisturbance](WardenDisturbanceMechanic) | Causes nearby wardens to investigate the target location    |           :x:            | [WeaponMechanicsCosmetics](https://www.spigotmc.org/resources/104539/) |


## Targeters

Targeters define *WHO* or *WHERE* gets effects by the Mechanic. Some targeters only target one entity,
and some targeters affect many entities. Targeters are prefixed with the `@` symbol. You can only have
One targeter on each line (So instead of using multiple targeters, copy)

A targeter is not required (it defaults to `@Source{}`), so these two are equivalent.

```yaml
  - "Sound{sound=ENTITY_GENERIC_EXPLODE} @Source{}"
  - "Sound{sound=ENTITY_GENERIC_EXPLODE}"
```

Every Targeter can use the `offset=<vector>` argument. Check out the [vector serializer](General#vector-serializer)
for more information on how to use vectors. Using the `offset` operation automatically makes that targeter
become a location targeter, even if it previously was an entity targeter. This means that `offset` can not be used with
any mechanic that requires an entity (potions, for example).

When a targeter targets an entity, it can also use the `eye=true/false` argument. This is used to
track the location of the entity's eyes instead of its feet.

| Targeter                               | Quick Description                                  |  Is Entity Target  | Requires Addon |
|----------------------------------------|----------------------------------------------------|:------------------:|----------------|
| [ServerPlayers](ServerPlayersTargeter) | Targets every player connected to the server       | :heavy_check_mark: |                |
| [Source](SourceTargeter)               | The entity/location where the mechanics originated | :heavy_check_mark: |                |
| [Sphere](SphereTargeter)               | The entity/location where the mechanics originated |         :x:        | [WeaponMechanicsCosmetics] |
| [Target](TargetTargeter)               | The entity/location where                          |      depends       |                |
| [World](WorldTargeter)                 | Every entity the current world, or target world    | :heavy_check_mark: |                |

## Conditions

Conditions are used to filter out specific entities from Targeters.
By default, no conditions are used. Conditions are prefixed with the `?` symbol. You can use as
many conditions as you would like on one line.

Conditions are checked for every entity targeted by the targeter. For example, if you use
`@World{} ?EntityType{entity=PLAYER}`, then only players in this world will be targeted.
This can be used to filter out certain entities/locations. Check out the [Sound](SoundMechanic)
and [CustomSound](CustomSoundMechanic) for examples of how this can be used.

Every Condition can use the `inverted=<true/false>` argument. When `true`, the condition will be *inverted*, so
the opposite must be true. For example, `?Biome{biome=PLAINS, inverted=true}` will make sure the mechanic can only
be executed in biomes OTHER THAN plains.

| Condition                                         | Quick Description                                   | Requires Addon                                             |
|---------------------------------------------------|-----------------------------------------------------|------------------------------------------------------------|
| [Biome](BiomeCondition)                           | Ensures the location is in a certain biome          |                                                            |
| [CustomBiome](CustomBiomeCondition)               | Ensures the location is in a certain custom biome   | [BiomeManager](https://www.spigotmc.org/resources/106419/) |
| [EntityType](EntityTypeCondition)                 | Ensures the entity is a certain type, like a PLAYER |                                                            |
| [LightLevel](LightLevelCondition)                 | Ensures the location has a certain light amount     |                                                            |
| [MaterialCategory](MaterialCategoryCondition)     | Ensures the location is in a certain block type     |                                                            |
| [MythicMobsEntity](MythicMobsEntityCondition)     | Ensures the entity is a mythic mob                  | [MythicMobs](https://www.spigotmc.org/resources/5702/)     |
| [MythicMobsFaction](MythicMobsFactionCondition)   | Ensures the entity is a part of a specific faction  | [MythicMobs](https://www.spigotmc.org/resources/5702/)     |
| [OnGround](OnGroundCondition)                     | Ensures the entity is on the ground                 |                                                            |
| [Range](RangeCondition)                           | Ensures the location is within a certain range      |                                                            |
| [Simple conditions](SimpleConditions)             | Such as reloading, scoping, sneaking, sprinting, ...|                                                            |

## Examples

Click on the links in the sidebar to see multiple custom examples for each mechanic,
targeter, and condition. Not enough? Try following these links:

* [Youtube Tutorial (includes examples)](https://www.youtube.com/watch?v=q8Oh2qsiCH0)
* [Default WeaponMechanics Weapons](https://github.com/WeaponMechanics/MechanicsMain/tree/master/WeaponMechanics/src/main/resources/WeaponMechanics/weapons)
* [Default ArmorMechanics Armors](https://github.com/WeaponMechanics/ArmorMechanics/blob/master/src/main/resources/ArmorMechanics/Set.yml)