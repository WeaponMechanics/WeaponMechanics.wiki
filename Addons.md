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


[WorldGuard]: https://dev.bukkit.org/projects/worldguard
[MythicMobs]: https://www.spigotmc.org/resources/%E2%9A%94-mythicmobs-free-version-%E2%96%BAthe-1-custom-mob-creator%E2%97%84.5702/