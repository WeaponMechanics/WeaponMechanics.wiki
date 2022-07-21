```yaml
  Info:
    Weapon_Item: <item serializer>
    Weapon_Info_Display:
      Action_Bar:
        Message: <string>
        Dual_Wield:
          Main_Hand: <string>
          Off_Hand: <string>
      Boss_Bar:
        Title: <string>
        Bar_Color: <string>
        Bar_Style: <string>
        Dual_Wield:
          Main_Hand: <string>
          Off_Hand: <string>
      Show_Ammo_In:
        Boss_Bar_Progress: <true/false>
        Exp_Level: <true/false>
        Exp_Progress: <true/false>
    Dual_Wield:
      Whitelist: <true/false>
      Weapons:
      - <weapon title>
      - <etc.>
      Mechanics_On_Deny: <MechanicsSerializer>
    Weapon_Converter_Check:
      Type: <true/false>
      Name: <true/false>
      Lore: <true/false>
      Enchants: <true/false>
    Weapon_Get_Mechanics: <MechanicsSerializer>
    Weapon_Equip_Mechanics: <MechanicsSerializer>
    Weapon_Equip_Delay: <ticks>
    Weapon_Holster_Mechanics: <MechanicsSerializer>
    Show_Cooldown:
      Delay_Between_Shots: <true/false>
      Shoot_Delay_After_Scope: <true/false>
      Weapon_Equip_Delay: <true/false>
      Reload_Time: <true/false>
      Firearm_Actions_Time: <true/false>
      Melee_Hit_Delay: <true/false>
      Melee_Miss_Delay: <true/false>
    Cancel:
      Block_Interactions: <true/false>
      Item_Interactions: <true/false>
      Break_Blocks: <true/false>
      Drop_Item: <true/false>
      Swap_Hands: <true/false>
      Arm_Swing_Animation: <true/false>
```

#### `Weapon_Item`:
Defines the item used as weapon. This is the actual minecraft item that your gun looks like.  
This uses the [item serializer](General#item-serializer).

#### `Weapon_Info_Display`:
Defines how to display weapon information to the user. You should show weapon title,
firearm state, ammo, selective fire state, etc. When using this feature, it is important
that you take advantage of [[Placeholders]].

Info display messages override any message that was previously being shown, and these messages
can be replaced by other plugins. If you are having trouble viewing the messages, it is possible 
that other plugins are interfering with the messages.

You can also use [colors].

```yaml
    Weapon_Info_Display:
      Action_Bar:
        Message: <string>
        Dual_Wield:
          Main_Hand: <string>
          Off_Hand: <string>
      Boss_Bar:
        Title: <string>
        Bar_Color: <string>
        Bar_Style: <string>
        Dual_Wield:
          Main_Hand: <string>
          Off_Hand: <string>
      Show_Ammo_In:
        Boss_Bar_Progress: <true/false>
        Exp_Level: <true/false>
        Exp_Progress: <true/false>
```

#### `Action_Bar`:
This message is sent to the player in the action bar.
The action bar is the message box right above hotbar.

* `Message`: \<String\>
  * The message to send.
  * Supports [colors] and [[Placeholders]].
* `Dual_Wield`:
  * The messages used when dual wielding.
  * Dual wield messages are split using placeholder symbol `Dual_Wield_Split` from config.yml
  * Supports [colors] and [[Placeholders]].

For example, you can use a message like this:
```yaml
    Weapon_Info_Display:
      Action_Bar:
        Message: "&6.50 GS &7«&6%ammo-left%&7»&6%reload%"
        Dual_Wield:
          Main_Hand: "&6%ammo-left%&7»&6%reload% &6.50 GS"
          Off_Hand: "&6.50 GS &6%reload%&7«&6%ammo-left%"
```

#### `Boss_Bar`:
These messages are sent to the boss bar. When using weapon info display
boss bars won't stack and the old boss bar is replaced by a new one
when new weapon info is sent to the player.

* `Title`: \<String\>
  * The boss bar message.
  * Supports [colors].
* `Bar_Color`: \<BarColor\>
  * Defines the boss bar color.
  * Available bar colors:
    * `PINK`
    * `BLUE`
    * `RED`
    * `GREEN`
    * `YELLOW`
    * `PURPLE`
    * `WHITE`
* `Bar_Style`: \<BarStyle\>
  * Defines the boss bar style.
  * Available bar styles:
    * `SOLID`
    * `SEGMENTED_6`
    * `SEGMENTED_10`
    * `SEGMENTED_12`
    * `SEGMENTED_20`
* `Dual_Wield`:
  * The messages used when dual wielding.
  * Dual wield messages are split using placeholder symbol `Dual_Wield_Split` from config.yml
  * Supports [colors] and [[Placeholders]].

#### `Show_Ammo_In`:
Defines where ammo should also be shown when displaying weapon info.
It is a better option to show ammo for example in the action bar using messages.

* `Boss_Bar_Progress`: \<Boolean\>
  * Whether ammo should be shown as boss bar progress.
  * Requires valid `Boss_Bar` configuration in this `Weapon_Info_Display`.
* `Exp_Level`: \<Boolean\>
  * Whether ammo should be shown as exp levels.
  * This only fakes exp level for players and it's reset back to normal after `40` ticks.
* `Exp_Progress`: \<Boolean\>
  * Whether ammo should be shown as exp progress.
  * This only fakes exp progress for players and it's reset back to normal after `40` ticks.

#### `Dual_Wield`:
Dual-wielding with weapons is always disabled by default. If you want
to be able to shoot with both hands at the same time, you'll have to add dual wielding
for both weapons while allowing them to dual wield with each other.  

Only the other hand may reload the weapon at a time and only other weapon may apply zooming.
Both weapons can still shoot simultaneously.  

See default weapon ``.50 GS`` for dual-wielding example.  

```yaml
    Dual_Wield:
      Whitelist: <true/false>
      Weapons:
      - <weapon title>
      - <etc.>
      Mechanics_On_Deny: <MechanicsSerializer>
```

* `Whitelist`: \<Boolean\>
  * Whether to use `Weapons` as a whitelist or blacklist.
    * A whitelist means that only X options are allowed to be used.
    * A blacklist means that X options are NOT allowed to be used.
  * `true` = only weapons listed in `Weapons` can be used.
* `Weapons`: \<String list\>
  * List of valid weapons. You should enter the weapon titles of the guns.
  * This list's behaviour changes based on `whitelist`
* `Mechanics_On_Deny`: \<Mechanics\>
  * These mechanics will be run when dual wielding is denied.
  * Useful for sending denial messages and denial sounds.
  * See [the wiki for mechanics](General#mechanics).

#### `Weapon_Converter_Check`:
In order for a normal item to become a "weapon", the plugin needs to check if the item should become a weapon. This
is the list of checks the plugin goes through to determine if it should convert an item into a weapon. This is
especially useful if you want players to get weapons through "vanilla means", like trading and crafting.
```yaml
    Weapon_Converter_Check:
      Type: <true/false>
      Name: <true/false>
      Lore: <true/false>
      Enchants: <true/false>
```

* `Type`: \<Boolean\>
  * Checks if the material of the item is the same.
  * Material Examples: `stone`, `stick`, `emerald`.
* `Name`: \<Boolean\>
  * Checks if the name of the item is the same.
  * Note: If your weapon name has a color (e.g. `"&eAK-47"`), then the item must have that color.
  * Note: These 2 options are **NOT** equal `"&e&eM4A1" ≠ "&eM4A1"`.
* `Lore`: \<Boolean\>
  * Checks if the lore of the item is the same. 
  * Enable this if you want *COMPLETE CONTROL* over who gets weapons, since normal players cannot give lore to items.
* `Enchants`: \<Boolean\>
  * Checks if the enchantments of the item is the same.
  * Note: Checks both the enchantments *AND* the levels.

#### `Weapon_Get_Mechanics`:
These mechanics are used when a new weapon is given to a player. This is useful for when a player is given a new weapon
in a game; a bell sound may play to let them know they got a new item.  
See [the wiki for mechanics](General#mechanics).

#### `Weapon_Equip_Mechanics`:
These mechanics are used when the player equips this weapon. For example, you can use this to play sound for players on weapon equip.  
See [the wiki for mechanics](General#mechanics).

#### `Weapon_Equip_Delay`: \<Integer\>
If this gun is being equipped, this is the time in ticks (20 ticks = 1 second) after the entity is able to fire the gun.  

**Developers:** This value is multiplied by 50 during serialization because it is stored as milliseconds.

#### `Weapon_Holster_Mechanics`:
These mechanics are used when the player holsters this weapon. For example, you can use this to play sound for players on weapon holster.  
If the player is `holstering` and `equipping` at the same time, only `Weapon_Equip_Mechanics` are used.  
See [the wiki for mechanics](General#mechanics).

#### `Show_Cooldown`:
Decide when to apply Minecraft's cooldown bar on the weapon items. Note that Minecraft's cooldown bar
is applied by item type, meaning that if your weapons have item type `FEATHER`, all `FEATHER` items appear
to have this cooldown in inventory.

* `Delay_Between_Shots`: \<Boolean\>
  * Whether to show delay when [Delay_Between_Shots](Shooting#delay_between_shots-integer) is used
* `Shoot_Delay_After_Scope`: \<Boolean\>
  * Whether to show delay when [Shoot_Delay_After_Scope](Scoping#shoot_delay_after_scope-integer) is used
* `Weapon_Equip_Delay`: \<Boolean\>
  * Whether to show delay when [Weapon_Equip_Delay](#weapon_equip_delay-integer) is used
* `Reload_Time`: \<Boolean\>
  * Whether to show delay when reload is used
* `Firearm_Actions_Time`: \<Boolean\>
  * Whether to show delay when firearm actions are used
* `Melee_Hit_Delay`: \<Boolean\>
  * Whether to show delay when [Melee_Hit_Delay](Melee#melee_hit_delay-integer) is used
* `Melee_Miss_Delay`: \<Boolean\>
  * Whether to show delay when [Melee_Miss_Delay](Melee#melee_miss) is used

#### `Cancel`:
While holding a weapon, you may want to cancel certain events, like dropping your weapon, breaking
blocks with your weapon, putting your weapon in item frames, etc. It is my personal
recommendation to use `Drop_Item: true`, `Swap_Hands: true`, and `Arm_Swing_Animation: true`.

* `Block_Interactions`: \<Boolean\>
  * Cancels interactions with blocks.
  * So this will cancel guns opening doors, chests, etc.
  * Cancelling this will cause the weapon model to pop up and down more often.
* `Item_Interactions`: \<Boolean\>
  * Cancels item interactions.
  * So this will cancel fishing rods, bows, foods, potions if that is your gun item.
  * Cancelling this will cause the weapon model to pop up and down more often.
* `Break_Blocks`: \<Boolean\>
  * Cancels blocks being broken by the gun.
* `Drop_Item`: \<Boolean\>
  * Cancels people from dropping their guns.
* `Swap_Hands`: \<Boolean\>
  * Cancels people swapping weapons from the main hand to offhand and vice versa.
* `Arm_Swing_Animation`: \<Boolean\>
  * Cancels the arm swing animation.
  * This only cancels the arm swing animation visibility for other players, not for the shooter.

[colors]: https://github.com/DeeCaaD/WeaponMechanics-wiki/wiki/General#message-color-codes 