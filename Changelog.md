<details> 
    <summary>1.5.5</summary>

* Added [MythicMobs v5 compatibility](https://github.com/WeaponMechanics/MechanicsMain/wiki/Addons#mythicmobs) (1.16+ only)
* Added [per-weapon permissions](https://github.com/WeaponMechanics/MechanicsMain/wiki/Commands-and-Permissions#permissions-to-use-weapons)
* Fixed 1.17.1 non-paper error with multi-block packet
* Added [Maven API](https://github.com/orgs/WeaponMechanics/packages?repo_name=MechanicsMain)

</details>

<details> 
    <summary>1.5.4</summary>

* Firearms are not more realistic.
* Added [SLIDE](https://github.com/WeaponMechanics/MechanicsMain/wiki/Firearms#type-firearmtype) firearm.
* Improved recoil recovery
* Added lores and firearm for default weapons
* Changes hand/offhand trigger to just be `SWAP_HANDS`
* Fixed negative recoil not working
* Fixed falling blocks spawning as real entities instead of fake in 1.18.2
* Fixed skin not updating on swap hand

</details>

<details> 
    <summary>1.5.3</summary>

* Added 1.18.2 support
* Added sprinting modification for recoil/spread
* Fixed swap hand trigger bug
* Fixed holster mechanics not working
* Fixed being able to use reload and using auto/burst at the same time

</details>

<details> 
    <summary>1.5.2</summary>

* Better [dual-wielding](https://github.com/WeaponMechanics/MechanicsMain/wiki/Information#dual_wield) support
  * Note that dual-wielding is disabled on guns by default
  * Consider turning it on for all of your pistols.
  * dual wielding also considers left-handed players
  * Reworked the [Weapon_Info_Display](https://github.com/WeaponMechanics/MechanicsMain/wiki/Information#weapon_info_display)
  * Reworked [triggers](https://github.com/WeaponMechanics/MechanicsMain/wiki/General#trigger) for dual-wielding
* Fixed trigger serializer not checking if the trigger is disabled in the config.yml

</details>

<details> 
    <summary>1.5.1</summary>

* Added voxel shape support for complicated blocks
  * This means that you can shoot between the gap in stairs, anvils, etc.
  * You can save *a tiny bit* of cpu by disabling in [Check_Accurate_Hitboxes](https://github.com/WeaponMechanics/MechanicsMain/wiki/Config#check_accurate_hitboxes-boolean)
* Removed recoil recovering usage from default weapons

</details>

<details> 
    <summary>1.5.0</summary>

* Added [MythicMobs](https://github.com/WeaponMechanics/MechanicsMain/wiki/Addons#mythicmobs) support
* Improvements to `/wm convert`
* Added airstrike and cluster bomb mechanics
* Fixed title stray time
* Fixed `Maximum_Through_Amount: -1`

</details>

<details> 
    <summary>1.4.3</summary>

* Added [Weapon_Equip_Delay](https://github.com/WeaponMechanics/MechanicsMain/wiki/Information#weapon_equip_delay-integer)
* Added [Shoot_Delay_After_Scope](https://github.com/WeaponMechanics/MechanicsMain/wiki/Scoping#shoot_delay_after_scope-integer)
* Added shoot method for API
  * This can be used for allowing entities to shoot
* Added [Show_Cooldown](https://github.com/WeaponMechanics/MechanicsMain/wiki/Information#show_cooldown)
* Fixed flashbang sometimes not passing through blocks that it should pass. 

</details>

<details> 
    <summary>1.4.1</summary>

* Added energy to `/wm convert`
* Fixed attributes in ItemStack serializer
* Fixed NPE in `/wm test nbt` and fixed colors.  

</details>

<details> 
    <summary>1.4.0</summary>

* Added force resource pack option
* Added melee to `/wm convert`
* Added colors for `/wm test nbt` 
* Fixed FAWE compatibility issues
* Fixed weapon reference issue (Caused by other plugins)

</details>

<details> 
    <summary>1.3.0</summary>

* Added `/wm test ray`
* Added [Maximum_Travel_Distance](https://github.com/WeaponMechanics/MechanicsMain/wiki/Projectile#maximum_travel_distance-double) for projectiles
  * Use this along with bullet speed to remove projectiles after a certain amount of time
* Added [bStats](https://bstats.org/plugin/bukkit/WeaponMechanics/14323) to track weapons/plugin version
* Added [Drop_Broken_Block_Chance](https://github.com/WeaponMechanics/MechanicsMain/wiki/Explosion#block_damage) for explosions 
* Added [Melee Weapon Support](https://github.com/WeaponMechanics/MechanicsMain/wiki/Melee)
  * adds combat knife and resource pack

</details>

<details> 
    <summary>1.2.0</summary>

* Fixed explosion test command
* MechanicsCore is not automatically downloaded when it is missing
* Fixed update checker
* Fixed scope issue
* Added [equip](https://github.com/WeaponMechanics/MechanicsMain/wiki/Information#weapon_equip_mechanics) and [holster](https://github.com/WeaponMechanics/MechanicsMain/wiki/Information#weapon_holster_mechanics) mechanics
* Added a [default fire mode](https://github.com/WeaponMechanics/MechanicsMain/wiki/Shooting#selective_fire) option when using selective fire.
* Added shooter and victim [placeholders](https://github.com/WeaponMechanics/MechanicsMain/wiki/Placeholders) for damage mechanics

</details>

<details> 
    <summary>1.1.2</summary>

* Fixed projectiles rolling on ice blocks weirdly
* Removed recoil recovery from automatic weapons
* Fixed MovementMechanic not allow negative values
* Fixed 1.13.2 NBT error
* Fixed NPE with special conditions in PacketHandlerListener
* Fixed item serializer fireworks
* Added experimental CrackShot converter. 

</details>

<details>
    <summary>1.0.1</summary>
    
* Use `Recoil_Millis_Between_Rotations: 20` by default
* Fixed an issue where java version 17 would throw an error, but 17.0.1 wouldn't. 
* Fix for update checker
* Added [feature request template](https://github.com/WeaponMechanics/MechanicsMain/issues/new/choose)

</details>
<details>
    <summary>1.0.0</summary>
    
Initial release

</details>