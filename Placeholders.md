## Placeholders
This page contains all placeholders added by WeaponMechanics.
All placeholders from [clip's PlaceholderAPI](https://www.spigotmc.org/resources/6245/) are also supported.

##### Weapon
* `%weapon-title%` - Returns the weapon title
* `%reload%` - Returns the reload symbol or empty if not reloading
  * The symbol is taken from `config.yml` > `Placeholder_Symbols` section
* `%ammo-left%` - Returns the ammo left in weapon
* `%ammo-type%` - Returns the current ammo type symbol
  * The symbol is taken from `Symbol` of ammo type configuration or ammo name if not used
* `%ammo-available%` - Returns the available ammo amount of current ammo type
* `%selective_fire_state%` - Returns the selective fire state
  * The symbol is taken from `config.yml` > `Placeholder_Symbols` section
* `%firearm-state%` - Returns the firearm state symbol or empty if not used
  * The symbol is taken from `config.yml` > `Placeholder_Symbols` section

##### Entity
* `%shooter%` - Returns the shooter name
* `%victim%` - Returns the victim name on damage mechanics