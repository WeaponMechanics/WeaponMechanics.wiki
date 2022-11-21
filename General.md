## Contents
* [Item Serializer](#Item-Serializer)
* [Message Color Codes](#Message-Color-Codes)
* [Color Serializer](#Color-Serializer)
* [Trigger](#Trigger)
* [Vector Serializer](#Vector-Serializer)
* [Mechanics](#Mechanics)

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

## Mechanics
Mechanics are widely usable in WeaponMechanics. Using these you can play additional
effects during certain events.

```yaml
Mechanics:
  Message:
    Send_All_Server: <true/false>
    Send_All_World: <true/false>
    Chat_Message: <String>
    Action_Bar:
      Message: <String>
      Time: 40/80/120/160/etc
    Title:
      Title: <String>
      Subtitle: <String>
      Fade_In: <ticks>
      Stay: <ticks>
      Fade_Out: <ticks>
    Boss_Bar:
      Title: <String>
      Color: <BossBar.Color>
      Style: <BossBar.Overlay>
      Progress: <0..1>
      Time: <ticks>
  Sounds:
  - <sound> <volume> <pitch>
  - <sound> <volume> <pitch> <delay> <pitchNoise> <distance> <material> <category>
  - custom:<sound> <volume> <pitch>
  - custom:<sound> <volume> <pitch> <delay> <pitchNoise> <distance> <material> <category>
  - <etc.>
  Potion_Effects:
  - <PotionEffectType>-<Duration>-<Level>
  - <PotionEffectType>-<Duration>-<Level>-<Allow Particles>-<Extra Particles>-<Icon>
  - <etc.>
  Firework:
    Location_Adjuster: <x>~<y>~<z>
    Item: <ItemSerializer>
  Movement:
    Movement_Speed: <speed>
    Towards_Target: <true/false>
    Vertical_Speed: <speed>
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
  Commands:
  - <command>
  - console:<command>
  Particles:  # requires WeaponMechanicsCosmetics
    Particle_1: <particle>
    Particle_2: <particle>
    etc: <particle>
  Items:  # requires WeaponMechanicsCosmetics
    Item_1: <ItemSerializer>
      Time: <ticks>
      Offset: <VectorSerializer>
      Velocity: <VectorSerializer>
    Item_2: <ItemSerializer>
    etc: <ItemSerializer>
```
#### Quick Links
* [Message](#Message)
* [Sounds](#Sounds)
* [Potion Effects](#Potion_Effects)
* [Firework](#Firework)
* [Movement](#Movement)
* [Commands](#Commands)
* [Particles](#Particles)

#### `Message`:
All messages support [[Placeholders]].

```yaml
Message:
  Send_All_Server: <true/false>
  Send_All_World: <true/false>
  Chat_Message: <String>
  Action_Bar:
    Message: <String>
    Time: 40/80/120/160/etc
  Title:
    Title: <String>
    Subtitle: <String>
    Fade_In: <ticks>
    Stay: <ticks>
    Fade_Out: <ticks>
  Boss_Bar:
    Title: <String>
    Color: <BossBar.Color>
    Style: <BossBar.Overlay>
    Progress: <0..1>
    Time: <ticks>
```

#### `Send_All_Server`: \<Boolean\>
If this is `true`, the messages (actionbar, title, bossbar... everything) will be sent to all
players connected to the server. This is useful for broadcasting information to everyone.

#### `Send_Globally_For_World`: \<Boolean\>
If this is `true`, the messages will be sent to all players in the world where this mechanic happens.
This is useful for servers that separate their gamemodes by world instead of using bungee. 

#### `Chat_Message`:
This is sent in the player's chat. 

* Uses [color codes](#Message-Color-Codes).
* You can add click/hover actions using [minimessage](https://docs.adventure.kyori.net/minimessage/format.html#standard-tags).

#### `Action_Bar`:
This is sent in the player's action bar, which is located right above the hotbar.

* `Message`: \<String\>
  * The message to send.
* `Time`: \<Integer\>
  * The time in ticks action bar message is shown.
  * Use increments of 40 (40/80/120/160/200/240...). 

#### `Title`:
This is sent in the player's title and/or subtitle, which is located in the center of their screen.

* `Title`: \<String\>
  * Titles are sent in large text in the middle of the screen.
  * Uses [color codes](#Message-Color-Codes).
* `Subtitle`: \<String\>
  * Subtitles are sent right beneath the title.
  * Uses [color codes](#Message-Color-Codes).
* `Fade_In`: \<Integer\>
  * The amount of time, in ticks, for the message to fade into view.
* `Stay`: \<Integer\>
  * The amount of time, in ticks, for the message to stay at full boldness.
  * You can find the total time a message is on screen by adding `Fade_In + Stay + Fade_Out = Total`
* `Fade_Out`: \<Integer\>
  * The amount of time, in ticks, for the message to fade out of view.

#### `Boss_Bar`:
These messages are sent to boss health bar, like when you fight the wither/dragon. 

* `Title`: \<String\>
  * The boss bar message, which is displayed above the actual health bar.
  * Uses [color codes](#Message-Color-Codes).
* `Bar_Color`: \<BarColor\>
  * **CAN ONLY BE SPECIFIC COLORS, see list below**.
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
    * `PROGRESS`
    * `NOTCHED_6`
    * `NOTCHED_10`
    * `NOTCHED_12`
    * `NOTCHED_20`
* `Time`: \<Integer\>
  * Defines the time in ticks boss bar is shown.

#### `Sounds`:
```yaml
Sounds:
- <sound> <volume> <pitch>
- <sound> <volume> <pitch> <delay> <pitchNoise> <distance> <material> <category>
- custom:<sound> <volume> <pitch>
- custom:<sound> <volume> <pitch> <delay> <pitchNoise> <distance> <material> <category>
- <etc.>
```

* `sound`: \<String\>
  * See list of available sounds [here](References#sounds)
  * To use a custom (resource pack) sound:
    * Find the name of the sound from your `sounds.json`.
    * Replace the \<sound\> argument with that name.
    * Add `custom:` before that sound.
  * Not sure what a custom sound is? Check out our [sound converter tutorial](Resource-Pack#Converting-Sounds). 
* `volume`: \<Double\>
  * A number between `0.0` and `1.0` will play the sound quietly. 
  * A number `>1` will increase the distance that you can hear the sound (*PLEASE DON'T USE THIS, I ADDED `distance` FOR THIS!*). 
* `pitch`: \<Double\>
  * Defines how fast the sound is played.
  * Pitch has to be between `0.5` and `2.0`. `0.5` means sound is played in half speed 
    and `2.0` again means that sound is played in double speed.
  * `1.0` is the default pitch.
  * It is optional to use pitch.
* `delay`: \<Integer\>
  * Defines the amount of ticks this sound is delayed.
  * It is optional to use delay.
* `pitchNoise`: \<Double\>
  * Defines the noise for pitch. Basically if pitch noise is `0.1` and pitch is `1.0`
    then when sound is played the pitch can be anything between `0.9` and `1.1`.
  * It is optional to use pitch noise.
  * This is very useful for gun sounds since it can add a little bit of variation to the sound.
* `distance`: \<Double\> OR \<Double\>:\<Double\>
  * The distance, in blocks, that players around you can hear the sound.  
  * When `distance: 48`, maximum distance is `48` blocks. Meaning players within 48 blocks can only hear the sound.
  * When `distance: 48-96`, minimum is `48` and maximum distance is `96` blocks. Meaning players within 48-96 blocks can only hear the sound.
  * For guns, I recommend higher maximum values `>48`. 
* `material`: \<Material\>
  * This defines which material the player's head must be in to hear the sound.
  * This is useful if you want players to hear a different sound if they are underwater, in a cave, etc.
  * See [my tutorial](https://www.youtube.com/watch?v=wn9BCQQdiOY) on how to add reverb to your sounds. 
  * Options: `ALL`, `AIR`, `FLUID`, `CAVE_AIR`, `VOID_AIR`
  * You can use `/minecraft:fill ~-5 ~-5 ~-5 ~5 ~5 ~5 cave_air` to set cave air
  * If you have [WorldEdit](https://dev.bukkit.org/projects/worldedit), you can use `//replace air cave_air`
  * Uses `ALL` by default.
* `category`: \<SoundCategory\>
  * Defines which [SoundCategory](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/SoundCategory.html) to be played in.
  * This is useful if you want to be able to turn down gun sound volume in `esc > Options... > Music & Sounds`
  * Only works in `1.11.2` and higher.
  * Uses `PLAYERS` by default.

Simple example to play vanilla sounds:
```yaml
Sounds:
- BLOCK_ANVIL_FALL-1-1 # BLOCK_ANVIL_FALL with volume 1 (16 blocks) and pitch 1 (normal speed)
- BLOCK_ANVIL_BREAK-3-0.5-20 # BLOCK_ANVIL_BREAK with volume 3 (48 blocks) and pitch 0.5 (half speed) and delay of 20 ticks
```

Simple example to play custom sounds while mixing vanilla sounds:
```yaml
Sounds:
- custom:mySound-1-1 # mySound with volume 1 (16 blocks) and pitch 1 (normal speed)
- BLOCK_ANVIL_FALL-2-2 # BLOCK_ANVIL_FALL with volume 2 (32 blocks) and pitch 2 (double speed).
- custom:myOtherSound-3-0.5-20 # myOtherSound with volume 3 (48 blocks) and pitch 0.5 (half speed) and delay of 20 ticks
```

Complex example to play AK-47 shoot sound normally, but if the player is in cave air use the AK-47 reverb sound. The
sound is played at 75% volume, and the distance the player can hear the sound from varies depending on what material the
player is in. 
```yaml
Sounds:
- custom:shoot.ak47 0.75 1 0 0.1 64 AIR
- custom:shoot.ak47 0.75 1 0 0.1 48 FLUID
- custom:shoot.ak47 0.75 1 0 0.1 64 VOID_AIR
- custom:shoot.ak47.reverb 0.75 1 0 0.1 72 CAVE_AIR
```

#### `Potion_Effects`:
```yaml
Potion_Effects:
- <PotionEffectType>-<Duration>-<Level>
- <PotionEffectType>-<Duration>-<Level>-<Allow Particles>-<Extra Particles>-<Icon>
- <etc.>
```

* `PotionEffectType`: 
  * Which potion effect should be used.
  * See list of available potion effects [here](References#potion-effects).
  * This is a required option. 
* `Duration`:
  * The amount of time in ticks that the potion will be applied.
  * 20 ticks = 1 second.
  * This is a required option. 
* `Level`:
  * Which level should be used.
  * Should be at least level 1.
  * This is a required option. 
* `Allow Particles`:
  * true or false
  * `false` means that the effected mobs/players will not have any potion particles floating around them.
  * Defaults to `true`
* `Extra Particles`:
  * true or false
  * `true` means that this potion effect will produce more particles.
  * This requires `Allow Particles` to be `true`.
* `Icon`:
  * true or false
  * Defines whether the potion effect icon is shown in screen corner.
  * Only available in server version 1.14 and newer.
  * It is optional to use icon.

#### `Firework`:
```yaml
Firework:
  Location_Adjuster: <x>~<y>~<z>
  Item: <ItemSerializer>
```

* `Location_Adjuster`:
  * Adjusts the firework spawn location based on entity who caused firework to spawn.
  * `1.0` is equal to 1 block
  * `x` positive number means `right` and negative `left`
  * `y` positive number means `up` and negative `down`
  * `z` positive number means `forward` and negative `backward`
* `Item`: <ItemSerializer>
  * This just uses the [item serializer](#item-serializer).  
  * It is required that firework options are used.  
  * `Power` is used as flight time in ticks

#### `Movement`:
```yaml
Movement:
  Movement_Speed: <speed>
  Towards_Target: <true/false>
  Vertical_Speed: <speed>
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

* `Movement_Speed`:
  * Defines the movement speed entity is thrown.
  * To throw backwards use negative number.
  * The direction is either entity's direction or if `Towards_Target: true` then
  the direction is towards the target.
* `Towards_Target`:
  * true or false
  * Defines whether entity is thrown towards some target. This can for example
  be shooter or victim in damage mechanics.
* `Vertical_Speed`:
  * Forces vertical movement amount. `Y` movement is set to `Vertical_Speed` value
  * In order to not allow vertical movement use `0` or if you want it to be
  really low use values like `3`.
* `Circumstance`:
  * Used deny movement when circumstance is met.
  * Works the same as with [triggers](#Circumstance).

#### `Commands`:
All commands support [[Placeholders]].

```yaml
Commands:
- <command>
- console:<command>
```

* `command`: 
  * Makes player run certain command
  * To use a console for running command:
    * Add `console:` before that command.

#### `Particles`:
Spawns particles. Requires [WeaponMechanicsCosmetics](https://www.spigotmc.org/resources/104539/).
```yaml
Particles:
  Particle_1: <particle>
  Particle_2: <particle>
  etc: <particle>
```

Uses the [particle serializer](https://github.com/WeaponMechanics/WeaponMechanicsCosmeticsWiki/wiki/Trails#particle-serializer).


#### `Items`
Spawns fake items that be used as bullet shells. Requires [WeaponMechanicsCosmetics](https://www.spigotmc.org/resources/104539/).

```yaml
Items:
  Item_1: <ItemSerializer>
    Time: <ticks>
    Offset: <VectorSerializer>
    Velocity: <VectorSerializer>
  Item_2: <ItemSerializer>
  etc: <ItemSerializer>
```

Uses all options from the [Item Serializer](#Item-Serializer), but it adds the following: 

* `Time`: 
  * The time, in ticks, before the item is removed.
* `Offset`:
  * The x y z offset to spawn the item at, relative to the player.
  * Uses the [Vector Serializer](#Vector-Serializer).
* `Velocity`:
  * The velocity the item should have when it spawns.
  * Uses the [Vector Serializer](#Vector-Serializer).

Example:
```yaml
  Shoot:
    Mechanics:
      Items:
        My_Shotgun_Shell:
          Time: 60  # 3 seconds
          Offset: ~0.1 0.5 0  # make sure the shell pops out from the gun, not the player's head
          Velocity: RIGHT  # have the shell eject to the right
```