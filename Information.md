```yaml
  Info:
    Weapon_Item: <item serializer>
    Weapon_Info_Display: <weapon info display serializer>
    Dual_Wield:
        Whitelist: <true/false>
        Weapons:
        - <weapon title>
        - <etc.>
        Mechanics_On_Deny: <MechanicsSerializer>
    Weapon_Converter_Check: <weapon converter serializer>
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
        Time: <ticks>
      Title:
        Title: <string>
        Subtitle: <string>
        Time: <fade in ticks>-<stay ticks>-<fade out ticks>
      Boss_Bar:
        Title: <string>
        Bar_Color: <string>
        Bar_Style: <string>
        Time: <ticks>
      Update_Item_Name: <true/false>
      Show_Ammo_In:
        Boss_Bar_Progress: <true/false>
        Exp_Level: <true/false>
        Exp_Progress: <true/false>
```

#### `Action_Bar`:
This message is sent for player in action bar.
Action bar is the message box right above hotbar.

* `Message`: \<String\>
  * The message to send.
  * Supports [colors].
* `Time`: \<Integer\>
  * The time in ticks action bar message is shown.
  * Note that only increments of 40 will properly show, due to limitations in Minecraft.

For example, you can use message like this:
```yaml
    Weapon_Info_Display:
      Action_Bar:
        Message: "%weapon-title% %selective_fire_state%%firearm-state% <%ammo-left%>%reload%"
        Time: 80
```

#### `Title`:
These messages are sent to either title and/or subtitle
right into middle of the screen.

* `Title`: \<String\>
  * The message to send as title, this is shown bigger in player screen than subtitle.
  * Supports [colors].
* `Subtitle`: \<String\>
  * The message to send as subtitle.
  * Supports [colors].
* `Time`: \<Integer\>-\<Integer\>-\<Integer\>
  * Defines the fade in, stay and fade out time in ticks.
  * For example `Time: 5-20-5` would make the title and subtitle fade in for `5` ticks,
    stay on screen for `20` ticks and then fade out for `5` ticks.

#### `Boss_Bar`:
These messages are sent to boss bar. When using weapon info display
boss bars won't stack and old boss bar is replaced by new one
when new weapon info is sent to player.
**This feature is only available in 1.9 and newer server versions!**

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
* `Time`: \<Integer\>
  * Defines the time in ticks boss bar is shown.

#### `Update_Item_Name`: \<Boolean\>
Whether weapon item name should be updated everytime weapon info is displayed.
It is better option to show ammo for example in action bar using messages.

#### `Show_Ammo_In`:
Defines where ammo should also be shown when displaying weapon info.
It is better option to show ammo for example in action bar using messages.

* `Boss_Bar_Progress`: \<Boolean\>
  * Whether ammo should be shown as boss bar progress.
  * Requires valid `Boss_Bar` configuration in `MessageMechanics` at this `Weapon_Info_Display`.
* `Exp_Level`: \<Boolean\>
  * Whether ammo should be shown as exp levels.
  * This only fakes exp level for players and its reset back to normal after `40` ticks.
* `Exp_Progress`: \<Boolean\>
  * Whether ammo should be shown as exp progress.
  * This only fakes exp progress for players and its reset back to normal after `40` ticks.

#### `Dual_Wield`:
Dual wielding with weapons is always disabled by default. If you want
to be able to shoot with both hands at same time, you'll have to add dual wielding
for both weapons while allowing them to dual wield with each other.

Only other hand may reload weapon at time and only other weapon may apply zooming.
Both weapons can still shoot simultaneously.

```yaml
    Dual_Wield:
      Whitelist: <true/false>
      Weapons:
      - <weapon title>
      - <etc.>
      Mechanics_On_Deny: <MechanicsSerializer>
```

* `Whitelist`: \<Boolean\>
  * Whether to use `Weapons` as whitelist or blacklist.
    * A whitelist means that only X options are allowed to be used.
    * A blacklist means that that X options are NOT allowed to be used.
  * `true` = only weapons listed in `Weapons` can be used.
* `Weapons`: \<String list\>
  * List of valid weapons. You should enter in the weapon titles of the guns.
  * This list's behavior changes based on `whitelist`
* `Mechanics_On_Deny`: \<Mechanics\>
  * These mechanics will be ran when dual wielding is denied.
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
* `Drop_Item`: \<Boolean\>
  * Cancels people from dropping their guns.
* `Swap_Hands`: \<Boolean\>
  * Cancels people swapping weapons from the main hand to offhand and vice versa.
* `Arm_Swing_Animation`: \<Boolean\>
  * Cancels the arm swing animation.
  * This only cancels the arm swing animation visibility for other players, not for the shooter.

[colors]: https://github.com/DeeCaaD/WeaponMechanics-wiki/wiki/General#message-color-codes 