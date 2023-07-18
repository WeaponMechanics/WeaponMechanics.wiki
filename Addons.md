* [WeaponMechanicsCosmetics](#WeaponMechanicsCosmetics)
* [CrackShot](#CrackShot-and-CrackShotPlus)
* [Worldguard](#WorldGuard)
* [MythicMobs](#MythicMobs)
* [Vault](#Vault)
* [PlaceholderAPI](#PlaceholderAPI)
* [Vivecraft](#Vivecraft)
* [ArmorMechanics](#ArmorMechanics)

## WeaponMechanicsCosmetics
[WeaponMechanicsCosmetics] is a premium addon to WeaponMechanics. It adds visual/audio effects that make your arsenal feel
much more professional. 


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
[MythicMobs] is a plugin that allows you to create custom creatures with abilities. WeaponMechanics adds `weaponMechanicsShoot`, 
which effectively allows creatures to shoot guns! For more information on how
to use skills, check out the [MythicMobs wiki](https://git.mythiccraft.io/mythiccraft/MythicMobs/-/wikis/Skills/Start).

Note that mobs cannot reload, scope, sneak, etc. Instead, each shot is simulated as if it is the "first shot" from 
a magazine. 

#### `weaponMechanicsShoot` ([Skill](https://git.mythiccraft.io/mythiccraft/MythicMobs/-/wikis/Skills/Start))
| Attribute   | Alias  | Description                                                    | Default         |
|-------------|--------|----------------------------------------------------------------|-----------------|
| weaponTitle | weapon | The weapon title (from config) of the weapon to shoot          | None (Required) |
| spread      |        | The angle (in degrees) of the maximum random spread            | 0.0             |
| head        |        | true to aim at the target's head (false to aim for the center) | true            |

#### `weaponMechanicsWeapon` ([Item](https://git.mythiccraft.io/mythiccraft/MythicMobs/-/wikis/Mobs/Equipment))
| Attribute   	| Alias  	| Description                                           	| Default         	|
|-------------	|--------	|-------------------------------------------------------	|-----------------	|
| weaponTitle 	| weapon 	| The weapon title (from config) of the weapon to equip 	| None (Required) 	|
| amount      	| a      	| The number of weapons to equip                        	| 1               	|

#### `weaponMechanicsArmed` ([Condition](https://git.mythiccraft.io/mythiccraft/MythicMobs/-/wikis/Skills/conditions))
Checks if the target is holding a weapon. You can check for specific weapons, like `AK-47,RPG-7,Tactical_Knife`, 
or use `*` for any weapon.
| Attribute 	| Alias 	| Description                                         	| Default 	|
|-----------	|-------	|-----------------------------------------------------	|---------	|
| weapons   	|       	| The weapons to check for, or use `*` for any weapon 	| *       	|

#### `weaponMechanicsReloading` ([Condition](https://git.mythiccraft.io/mythiccraft/MythicMobs/-/wikis/Skills/conditions))
Checks if the target is currently reloading. Doesn't have any config options. 


Here is an example
```yaml

Gunner:
  Type: zombie
  Display: '&aGunner'
  Health: 40
  Damage: 0.1
  Equipment:
  # Hold an AK-47 (THIS IS NOT REQUIRED TO SHOOT THE AK)
  - weaponMechanicsWeapon{weapon=AK-47} HAND
  Skills:
  # This example will shoot 5 ak-47 projectiles towards the target's
  # body (give or take 8 degrees in any direction).
  - weaponMechanicsShoot{weapon=AK-47;spread=12;head=true;repeat=5;repeatInterval=1} @Target ~onTimer:80
  # This example will shoot a cluster grenade at all players every 20 seconds
  - weaponMechanicsShoot{weapon=Cluster_Grenade;spread=30;head=false} @PIR{r=20} ~onTimer:400
```



## Vault
[Vault] is permission, chat, and economy API to give plugins such as WeaponMechanics easy hooks into these systems. WeaponMechanics
utilizes vault when the economy is required to for example get ammo.  



## PlaceholderAPI
[PlaceholderAPI] is a plugin that allows plugins to use each other's placeholders easily. WeaponMechanics doesn't add placeholders to it,
but still, supports using any already registered placeholders in messages and commands.



## Vivecraft
[Vivecraft] is a mod for Minecraft which allows usage of VR. WeaponMechanics adds support for Vivecraft so weapons actually use hand location and direction when shooting. Check out the [youtube VR demo](https://youtu.be/1UTBIDCkwdU).

When in VR:
* shoot recoil doesn't work
* scoping trigger is disabled, and player is considered to be zooming when hand and head direction is nearly the same


## ArmorMechanics
[ArmorMechanics] is an addon to WeaponMechanics. It adds the ability to create custom armor sets with bonus effects and bullet resistances. It also uses Mechanics, so you can add sound effects, titles, etc. to your armor. Supports 1.13+. 


[WeaponMechanicsCosmetics]: https://www.spigotmc.org/resources/104539/
[CrackShot]: https://www.spigotmc.org/resources/48301/
[CrackShotPlus]: https://www.spigotmc.org/resources/18085/
[WorldGuard]: https://dev.bukkit.org/projects/worldguard
[MythicMobs]: https://www.spigotmc.org/resources/5702/
[Vault]: https://www.spigotmc.org/resources/34315/
[PlaceholderAPI]: https://www.spigotmc.org/resources/6245/
[Vivecraft]: https://www.spigotmc.org/resources/111303/
[ArmorMechanics]: https://www.spigotmc.org/resources/103179/