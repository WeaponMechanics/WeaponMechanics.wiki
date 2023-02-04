## Contents
* [Item Serializer](#Item-Serializer)
* [Message Color Codes](#Message-Color-Codes)
* [Color Serializer](#Color-Serializer)
* [Trigger](#Trigger)
* [Vector Serializer](#Vector-Serializer)

## Item Serializer
```yaml
Item:
  Type: <Material>
  Name: <name>
  Lore:
  - <Lore line>
  - <etc.>
  Durability: <durability>
  Unbreakable: <true/false>
  Custom_Model_Data: <custom model data number>
  Hide_Flags: <true/false>
  Enchantments:
  - <Enchantment>-<Level>
  Skull_Owning_Player: <UUID of player or name of player>
  Potion_Color: <ColorSerializer>
  Attributes:
  - <Attribute>-<Amount>-<Slot>
  Leather_Color: <ColorSerializer>
  Firework:
    Power: <firework power>
    Effects:
      - <Firework.Type>-<ColorSerializer>
      - <Firework.Type>-<ColorSerializer>-<Trail>-<Flicker>
      - <Firework.Type>-<ColorSerializer>-<Trail>-<Flicker>-<fade ColorSerializer>
      - <etc.>
  Deny_Use_In_Crafting: <true/false>
  Recipe:
    Shape:
      - "012"
      - "345"
      - "678"
    Ingredients:
      '0': <ItemSerializer>
      '1': <ItemSerializer>
      <etc.>
    Output_Amount: <Integer>
  Tags:
    - <String> <Integer>
```

#### Inline Items
For simple items (items with no name/lore/enchants/anything, just plain vanilla items), you can use *inline items*.
This just means you give only the [material](References#Material), and nothing else.

Examples:
```yaml
Item: DIRT
Item: DIAMOND_HOE
```

#### `Type`: \<String\>
This is the material of your item, e.g. `diamond_hoe`. This is not case-sensitive. **NEVER USE MAGIC NUMBERS**.
This plugin does not support numerical item ids. Instead of using 294, you **must** use `golden_hoe`.

If you are in legacy versions (minecraft versions 1.8.9 through 1.12.2) then you may have to use extra data.
If you want to use red dye as your item, you should use: `Type: dye:1`.

For material lists for each version, please look [here](References).

#### `Name`: \<String\>
This is the display name for your item, like renaming your item in an anvil. You can use [color codes](#Message-Color-Codes).

#### `Lore`: \<String List\>
This is the lore of your item. There can be as many lines as you want. You can use [color codes](#Message-Color-Codes).

#### `Durability`: \<Integer\> 
How damaged your item is. Make sure you only use this with things that can be damaged (bows, tools, swords, fishing rod).

#### `Unbreakable`: \<Boolean\>
Sets if your weapon is unbreakable by vanilla durability.

#### `Custom_Model_Data`: \<Integer\>
Sets the [custom model data](https://www.planetminecraft.com/forums/communities/texturing/new-1-14-custom-item-models-tuto-578834/)
introduced in minecraft 1.14. You probably shouldn't use this for weapons, use [skins](Skins) instead.

#### `Hide_Flags`: \<Boolean\>
Hides all item flags (Enchantments, Attributes, Unbreakable, Destroys, Placed on, Potion effects, Dye color).

#### `Enchantments`:
Adds enchantments with given levels to the item. The format is `Enchant Level`. For the complete list of
enchantments, please look [here](https://github.com/WeaponMechanics/MechanicsMain/wiki/References#Enchantments).

Example:
```yaml
  Enchantments:
  - "sharpness 5"
  - "smite 5"
```

#### `Skull_Owning_Player`: \<String\>
Sets the skull data of the skull. Make sure to use `Type: player_head` or `Type: player_skull` with this depending on your server version.

You can use Custom Skulls using the format `"UUID URL"`, check out [this video](https://www.youtube.com/watch?v=16XfZm3xqPs) for more information.

#### `Potion_Color`: \<String\>
Sets the color of the potion. You can use [color codes](#color). Note that this requires server version 1.11 or higher.

#### `Attributes`: 
The format is `attribute value slot`. 
When you don't define slot, the attribute will be applied no matter which
slot it is in. For armor, it is recommended that you always define the slot. 

Attributes:
* `GENERIC_MOVEMENT_SPEED`
* `GENERIC_MAX_HEALTH`
* `GENERIC_ATTACK_DAMAGE`
* `GENERIC_ATTACK_SPEED`
* `GENERIC_KNOCKBACK_RESISTANCE`
* `GENERIC_ARMOR`
* `GENERIC_ARMOR_TOUGHNESS`  

Slots:
* `MAIN_HAND`
* `OFF_HAND`
* `FEET`
* `LEGS`
* `CHEST`
* `HEAD`

Example:
```yaml
  Attributes:
  - GENERIC_MAX_HEALTH 5 feet               # gain 2.5 hearts
  - GENERIC_KNOCKBACK_RESISTANCE 0.25 feet  # take 25% less knockback
  - GENERIC_MOVEMENT_SPEED -0.07 feet       # go very slow
```

#### `Leather_Color`: \<Color\>
See [color serializer](#Color).

#### `Firework`:
Sets the firework data of the firework. Make sure to use `Type: firework_rocket` or `Type: firework` with this depending
on your server version.

* `Power`: \<Integer\>
  * Defines the power of firework
* `Effects`: \<String List\>
  * Format: `<shape> <color> <trail> <flicker> <fadeColor>`
  * `shape`: 
    * Required value which defines firework type
    * Available values: `BALL`, `BALL_LARGE`, `STAR`, `BURST`, `CREEPER`
  * `color`:
    * Required value which defines firework color
    * For example, `#ff0000` is red.
    * See [color serializer](#Color)
  * `trail`: 
    * true or false
    * Optional value which defines whether firework has [trail](https://minecraft.fandom.com/wiki/Firework_Star#Additional_effects)
  * `flicker`: 
    * true or false
    * Optional value which defines whether firework has [flicker](https://minecraft.fandom.com/wiki/Firework_Star#Additional_effects) (twinkle).
  * `fadeColor`:
    * Optional value which defines firework fade color
    * For example, `#ffff00` is yellow.
    * See [color serializer](#Color)

#### `Deny_Use_In_Crafting`: \<Boolean\>
If `true` this item can't be used in any kind of crafting (This also disables shift clicking).

#### `Recipe`: 
This creates a crafting recipe for your item so you can craft it in a 
crafting table. You can only make recipes with shapes (So you have to
specify a shape, like an iron sword. You can not have a shapeless recipe,
like a flint and steel).

* `Shape`:
  * This is where you define where your items go.
  * Each item gets a unique character.
  * You can have 3 items each line.
* `Ingredients`:
  * These are the actual items that you put in the crafting table.
  * You can use simple materials or advanced.
  * Please check out the [video below]() for how to use this feature. 
* `Output_Amount`:
  * The number of items made from each recipe
  * ![crafting_output](https://user-images.githubusercontent.com/43940682/190881222-e6df9d5c-2934-4494-b8b5-93032097e52a.png)
  * Defaults to 1

[![image](https://user-images.githubusercontent.com/43940682/181919499-91ec8804-95e7-4dfb-847b-6e2ba3ae1bd6.png)](https://www.youtube.com/watch?v=OUhRLyh1mAg)


The following creates a recipe like an emerald sword
```yaml
  Recipe:
    Shape:
      - "e"
      - "e"
      - "s"
    Ingredients:
      'e': EMERALD
      's': STICK
```
![crafting](https://user-images.githubusercontent.com/43940682/151718278-4619f84c-072c-46dc-958d-6c11db10534c.png)
```yaml
  Recipe:
    Shape:
      - "e e"
      - " # "
      - "e e"
    Ingredients:
      'e':
        Type: "diamond"
        Name: "&eTest"
        Lore:
          - "&7Testing testing 123"
      '#': STICK
```

#### `Tags`:
These are custom NBT tags given to your item that have **NO EFFECT** on the behavior of the item. This is
useful for commands, like: `/minecraft:clear @p feather{"PublicBukkitValues":{"custom:<your_tag_here>":<your number here>}}`.

## Message Color Codes
You're probably used to legacy color codes, like `&4` and `&6`. While they **can** be used, we highly recommend using
the adventure format. We made a nice reference sheet for common usage (See image below), but for more complicated 
usage, check out [their wiki](https://docs.adventure.kyori.net/minimessage/format.html). They also made a nice 
[web editor](https://webui.adventure.kyori.net/) to help you construct your messages!

![colorcodes](https://user-images.githubusercontent.com/43940682/181638380-921e157d-15d2-46ab-abe6-189ce1795b9b.png)

(You can use `/mechanicscore table colors` to see this table in game)

## Color Serializer

```yaml
Color: <String>
```
There are 3 valid formats for colors: `simple`, `rgb`, and `hex`. (Pick
whichever one you like the most. I prefer `hex`)

Colors using the `simple` format are like the vanilla minecraft chat
colors. Here is the predefined list:
* `"black"`
* `"dark_blue"`
* `"dark_green"`
* `"dark_aqua"`
* `"dark_red"`
* `"dark_purple"`
* `"gold"`
* `"gray"`
* `"dark_gray"`
* `"blue"`
* `"green"`
* `"aqua"`
* `"red"`
* `"light_purple"`
* `"yellow"`
* `"white"`

To use the `rgb` format, use `red-green-blue`. For example, purple could
look like this: `255-0-255`. Online color calculators should have support
for rgb.

For `hex`, use `#<code>`, where \<code\> is the 6 digit hex. [Online color
calculators](https://htmlcolorcodes.com/color-picker/) should have support for hex

Examples:
```yaml
Color: "red" # RED
```
```yaml
Color: "255-0-0" # RED 
```
```yaml
Color: "#FF0000" # RED
```

## Trigger
```yaml
  Trigger:
    Main_Hand: <TriggerType>
    Off_Hand: <TriggerType>
    Dual_Wield:
      Main_Hand: <TriggerType>
      Off_Hand: <TriggerType>
    Circumstance:
      Reloading: <DENY/REQUIRED>
      Zooming: <DENY/REQUIRED>
      Sneaking: <DENY/REQUIRED>
      Standing: <DENY/REQUIRED>
      Walking: <DENY/REQUIRED>
      Riding: <DENY/REQUIRED>
      Sprinting: <DENY/REQUIRED>
      Dual_Wielding: <DENY/REQUIRED>
      Swimming: <DENY/REQUIRED>
      In_Midair: <DENY/REQUIRED>
      Gliding: <DENY/REQUIRED>
```
Triggers are actions that are used to call specific methods in code. For example,
in order for a weapon to shoot, there has to be a trigger for shooting. 

Triggers:
* `"start_sneak"`
* `"end_sneak"`
* `"double_sneak"`
* `"start_sprint"`
* `"end_sprint"`
* `"right_click"`
* `"left_click"`
* `"drop_item"`
* `"jump"`
* `"double_jump"`
* `"start_swim"`
* `"end_swim"`
* `"start_glide"`
* `"end_glide"`
* `"swap_hands"`
* `"start_walk"`
* `"end_walk"`
* `"start_in_midair"`
* `"end_in_midair"`
* `"start_stand"`
* `"end_stand"`

#### `Main_Hand`: \<String\>
This is what trigger the plugin will listen for when your gun is in your main hand.  

Use one of the triggers from the list above.

#### `Off_hand`: \<String\>
This is what trigger the plugin will listen for when your gun is in your offhand.  

Use one of the triggers from the list above.

#### `Dual_Wield`:
If defined, these triggers are used while dual-wielding this weapon. This is useful when for example 
you want to allow scoping with `left_click` while not dual-wielding, and when dual-wielding
you want to allow shooting using `left_click`. See default weapon `.50 GS` for an example of this.  

* `Main_Hand`: \<String\>
  * This is what trigger the plugin will listen when your gun is in your main hand and the entity is dual-wielding
* `Off_Hand`: \<String\>
  * This is what trigger the plugin will listen when your gun is in your offhand and the entity is dual-wielding

Use one of the triggers from the list above.

#### `Circumstance`:
This is a list of things that can stop or allow the plugin to trigger things. Say you
don't want people to be able to reload guns in water, you can do that here. As another example
you can use this to disable shooting while player is not zooming.
If any of these circumstances isn't valid, then the trigger does not occur.

* `Reloading`: \<DENY/REQUIRED\>
  * If the player is reloading.
* `Zooming`: \<DENY/REQUIRED\>
  * If the player is scoping.
* `Sneaking`: \<DENY/REQUIRED\>
  * If the player is sneaking (holding shift).
* `Standing`: \<DENY/REQUIRED\>
  * If the player isn't doing anything.
* `Walking`: \<DENY/REQUIRED\>
  * If the player is moving.
* `Riding`: \<DENY/REQUIRED\>
  * If the player is riding.
* `Sprinting`: \<DENY/REQUIRED\>
  * If the player is sprinting.
* `Dual_Wielding`: \<Boolean\>
  * If the player is dual wielding (having item in both hands).
* `Swimming`: \<DENY/REQUIRED\>
  * If the player is in water.
* `In_Midair`: \<DENY/REQUIRED\>
  * If the player is not on the ground.
* `Gliding`: \<DENY/REQUIRED\>
  * If the player is gliding using an elytra.

## Vector Serializer
Vectors are sets of 3 numbers used to define a direction. Format is usually `<x> <y> <z>`.

We support many different formats:
* Simple
  * `LEFT`, `RIGHT`, `UP`, `DOWN`, `FORWARD`, `BACKWARD`
  * This is relative to the player's head. 
* Absolute
  * `<x> <y> <z>`
  * This is NOT relative to anything, this is an absolute direction.
* Relative
  * `~<x> <y> <z>`
  * This is the advanced version of left/right/up/etc. 
  * This is relative to the player's head. 
* Random
  * `r<speed>`

Examples:
```yaml
Direction: UP  # 1 block up
Offset: 0 2 1  # 2 blocks up and 1 block in the positive z direction, regardless of player direction
Velocity: ~0 2 1  # 2 blocks up and 1 block in front of the player
Location: r2  # in a random direction at 2 blocks per second. 
```