### Quick Links
* [Getting Started](#Getting_Started)
* [Mechanics](#Mechanics)
* [Targeters](#Targeters)
* [Conditions](#Conditions)
* [Examples](#Examples)

This is Weapon<u>**Mechanics**</u> after all, so no wonder Mechanics gets its own wiki page! You may have noticed that
the wiki is filled with lines like `Weapon_Get_Mechanics: <Mechanics>`. Whenever you see that **<Mechanics>** 
tag, that means that it uses this wiki page to explain all of the options. 

### Getting Started

```yaml
  Weapon_Get_Mechanics:
    - Sound(sound=ENTITY_GENERIC_EXPLOSION) @Source ?Biome(biome=PLAINS)
```
Each line consists of 3 important components:
1. The <u>*Mechanic*</u> (`Sound(sound=ENTITY_GENERIC_EXPLOSION)`)
2. The <u>*Targeter*</u> (`@Source`)
3. The <u>*Conditions*</u> (`?Biome(biome=PLAINS)`)

The <u>*Targeter*</u> is **optional**, and defaults to `@Source`. So this example is equivalent to the example above:
```yaml
  Weapon_Get_Mechanics:
    - Sound(sound=ENTITY_GENERIC_EXPLOSION) ?Biome(biome=PLAINS)
```

The <u>*Conditions*</u> are **optional**, and it defaults to NO CONDITIONS (So, the mechanic will ALWAYS run). You can add
as many conditions as you would like to the line

Confusing? I understand, but before you ask for help in our [Discord](https://discord.gg/ERVgpfg), please take a look at 
[the wiki examples](Mechanics#Complete_Examples) and the [default weapons](https://github.com/WeaponMechanics/MechanicsMain/tree/master/WeaponMechanics/src/main/resources/WeaponMechanics/weapons).

### Mechanics
Every Mechanic below has these options available to them:

### Targeters

### Conditions

### Examples