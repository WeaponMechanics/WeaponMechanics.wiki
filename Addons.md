## CrackShot and CrackShotPlus
[CrackShot] is a gun plugin made for older versions of Minecraft. [CrackShotPlus] is an addon for [CrackShot]. WeaponMechanics
has conversion tool which converts **most** of the CrackShot and CrackShotPlus configurations to WeaponMechanics configurations.  

To convert CrackShot and CrackShotPlus configurations, run command `/wm convert`.

## WorldGuard

[WorldGuard] is a plugin that allows you to form regions. In these regions, you add flags to add functionality.
Using these flags allow you to prevent griefers from destroying builds and/or damaging players.

[WorldGuard] is automatically hooked into, as long as you install [WorldGuard] (Both v6 and v7 are supported).

**`weapon-shoot`**: Denies weapon shooting  
**`weapon-shoot-message`**: Message sent to shooter whenever weapon shooting is denied by the weapon-shoot flag  
**`weapon-explode`**: Denies explosions caused by weapons  
**`weapon-explode-message`**: Message sent to shooter whenever an explosion is denied by the weapon-explode flag  
**`weapon-break-block`**: Denies weapons breaking blocks (By either explosions or general block damage)  
**`weapon-damage`**: Denies damaging entities via weapons  
**`weapon-damage-message`**: Message sent to shooter whenever damaging an entity is denied by the weapon-damage flag

## MythicMobs
[MythicMobs] is a plugin that allows you to create custom creatures with abilities. WeaponMechanics adds 1 extra ability
to the plugin, `weaponMechanicsShoot`, which effectively allows creatures to shoot guns! For more information on how
to use skills, check out the [MythicMobs wiki](https://git.mythiccraft.io/mythiccraft/MythicMobs/-/wikis/Skills/Start).

| Attribute   | Alias  | Description                                                    | Default         |
|-------------|--------|----------------------------------------------------------------|-----------------|
| weaponTitle | weapon | The weapon title (from config) of the weapon to shoot          | None (Required) |
| spread      |        | The angle (in degrees) of the maximum random spread            | 0.0             |
| head        |        | true to aim at the target's head (false to aim for the center) | true            |

```yaml
  # This example will shoot 30 ak-47 projectiles towards the target's
  # body (give or take 5 degrees in any direction).
  Skills:
  - weaponMechanicsShoot{weapon=AK-47,spread=5,head=false;repeat=30;repeatInterval=1} @Target
```

## Vault
[Vault] is permission, chat, and economy API to give plugins such as WeaponMechanics easy hooks into these systems. WeaponMechanics
utilizes vault when the economy is required to for example get ammo.  

## PlaceholderAPI
[PlaceholderAPI] is a plugin that allows plugins to use each other's placeholders easily. WeaponMechanics doesn't add placeholders to it,
but still, supports using any already registered placeholders in messages and commands.


[CrackShot]: https://www.spigotmc.org/resources/48301/
[CrackShotPlus]: https://www.spigotmc.org/resources/18085/
[WorldGuard]: https://dev.bukkit.org/projects/worldguard
[MythicMobs]: https://www.spigotmc.org/resources/5702/
[Vault]: https://www.spigotmc.org/resources/34315/
[PlaceholderAPI]: https://www.spigotmc.org/resources/6245/