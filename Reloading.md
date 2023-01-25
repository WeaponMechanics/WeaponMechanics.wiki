```yaml
  Reload:
    Trigger: <trigger serializer>
    Magazine_Size: <amount>
    Ammo_Per_Reload: <amount>
    Unload_Ammo_On_Reload: <true/false>
    Reload_Duration: <ticks>
    Shoot_Delay_After_Reload: <ticks>
    Start_Mechanics: <MechanicsSerializer>
    Finish_Mechanics: <MechanicsSerializer>
    Ammo:
      Out_Of_Ammo: <MechanicsSerializer>
      Ammo_Type_Switch:
        Trigger: <TriggerSerializer>
        Mechanics: <MechanicsSerializer>
      Ammo_Types: <path to another Ammo Types key>
        Unique_Ammo_Type:
          Symbol: <symbol>
          Item_Ammo:
            Bullet_Item: <ItemSerializer>
            Magazine_Item: <ItemSerializer>
            Ammo_Converter_Check:
              Type: <true/false>
              Name: <true/false>
              Lore: <true/false>
              Enchants: <true/false>
          Experience_As_Ammo_Cost: <experience per one ammo>
          Money_As_Ammo_Cost: <money per one ammo>
        2_Ammo_Type: <etc.>
```

#### `Trigger`: \<Trigger\>
This is the trigger used to actually start reloading the gun. See [the wiki for trigger](General#trigger)
Reloading is also triggered automatically if weapon runs out of ammo.

#### `Magazine_Size`: \<Integer\>
Defines how many bullets can fit into one magazine.

#### `Ammo_Per_Reload`: \<Integer\>
Defines how many bullets are reloaded per one reload. This is useful for
weapons like shotguns where you don't want to allow one reload to fill whole magazine.
For example if `Ammo_Per_Reload: 2`, reloading will loop over and over until reaching `Magazine_Size`
or when reloading is cancelled by shooting for example.

#### `Unload_Ammo_On_Reload`: \<Boolean\>
Defines if ammo is unloaded on reload. This basically means that all remaining ammo in weapon
when reload is triggered is taken off from weapon and if `Ammo` is defined they're given back to player.

#### `Reload_Duration`: \<Integer\>
Defines how long the actual reload will last in ticks before finishing. When using firearm actions
the actual reload finish time also includes open and close times.

#### `Shoot_Delay_After_Reload`: \<Integer\>
If this gun starts reload, this is the time in ticks (20 ticks = 1 second) after the entity is able to fire the gun.  

#### `Start_Mechanics`: \<Mechanics\>
These mechanics are run when reloading starts.
Delayed sound plays will be cancelled if reloading is cancelled.
See [the wiki for mechanics](General#mechanics).

#### `Finish_Mechanics`: \<Mechanics\>
These mechanics are run when reloading is finished.
See [the wiki for mechanics](General#mechanics).

## Ammo

Check out the Ammo Tutorial:  
[![https://youtu.be/eJwB0G1a4cE](http://img.youtube.com/vi/eJwB0G1a4cE/0.jpg)](http://www.youtube.com/watch?v=eJwB0G1a4cE)

`Ammo` is used to make weapons that require something to be able to reload.
If `Ammo` isn't used weapons basically have infinite ammo, even though
they can still need reloading.  

Multiple ammo types may be used at time.

#### `Out_Of_Ammo`: \<Mechanics\>
These mechanics are run when there is an attempt to reload without ammo.  
See [the wiki for mechanics](General#mechanics).

#### `Ammo_Type_Switch`:
The ammo type switch allows players to iterate through different ammo types.  
It is optional to use this, but highly recommended since it gives players control
to choose which ammo they want to use now. If this isn't used, there is still an automatic
ammo type switch when the current ammo type runs out of ammo.  

* `Trigger`: \<Trigger\>
  * The trigger which changes ammo type to next one
* `Mechanics`: \<Mechanics\>
  * See [the wiki for mechanics](General#mechanics)

#### `Ammo_Types`: \<AmmoTypes\>
Defines the ammo types that can be used with this weapon.  

```yaml
      Ammo_Types: <path to another Ammo Types key>
        Unique_Ammo_Type:
          Symbol: <symbol>
          Item_Ammo:
            Bullet_Item: <ItemSerializer>
            Magazine_Item: <ItemSerializer>
            Ammo_Converter_Check:
              Type: <true/false>
              Name: <true/false>
              Lore: <true/false>
              Enchants: <true/false>
          Experience_As_Ammo_Cost: <experience per one ammo>
          Money_As_Ammo_Cost: <money per one ammo>
        2_Ammo_Type: <etc.>
```

#### Ammo_Types: <path to another Ammo Types key>

If you don't want to duplicate the same kind of `ammo types` settings for each weapon,
you can simply make one and use it in multiple weapons. It is optional to use this, but recommended.  

Example where weapons `my_weapon` and `my_other_weapon` would both use `assault_rifle`
as their ammo types configuration.
```yaml
my_weapon:
  Projectile: <projectile configurations>
  Shoot: <shoot configurations>
  Reload:
    ...
    Ammo:
      Ammo_Types: "assault_rifle.Ammo_Types"
  <etc.>

my_other_weapon:
  Projectile: <projectile configurations>
  Shoot: <shoot configurations>
  Reload:
    ...
    Ammo:
      Ammo_Types: "assault_rifle.Ammo_Types"
  <etc.>

assault_rifle:
  Ammo_Types:
    Heavy:
      Symbol: ...
      Item_Ammo: ...
      Experience_As_Ammo_Cost: ...
      <etc.>
    Light:
      Symbol: ...
      Item_Ammo: ...
      Experience_As_Ammo_Cost: ...
      <etc.>
```

Naming different ammo types is simple as in the example below. Ammo name is used in
`%ammo-type%` [placeholder](Placeholders#placeholders) if `Symbol` of ammo type isn't defined.  
In this example, there are two ammo types which are named as `Heavy` and `Light`.  

```yaml
Ammo_Types:
  Heavy:
    Symbol: ...
    Item_Ammo: ...
    Experience_As_Ammo_Cost: ...
    <etc.>
  Light:
    Symbol: ...
    Item_Ammo: ...
    Experience_As_Ammo_Cost: ...
    <etc.>
```

#### `Symbol`: \<String\>
Defines the symbol used in `%ammo-type%` [placeholder](Placeholders#placeholders). 
Not using this means that the ammo name is used instead.  

#### `Item_Ammo`:

`Bullet_Item` and `Magazine_Item` can be used at the same time. When using these at the same time it is **important** 
to make sure that all weapons sharing the same `Ammo_Types` configuration also has the same magazine size to prevent duplicating ammo items. 
When both are used, and checking for ammo items `Bullet_Item` is prioritized meaning that it is consumed first. If there
isn't enough `Bullet_Item` in inventory to match the wanted reload amount, `Magazine_Item` is used if found. If `Magazine_Item` isn't found, then reload will use all remaining `Bullet_Item`. If `Unload_Ammo_On_Reload` is also used, the remaining ammo will be given as `Magazine_Item` if the current magazine of the weapon is full. Otherwise, they're given as `Bullet_Item`.

* `Bullet_Item`: \<Item\>
  * Defines the single ammo item.
  * This uses the [item serializer](General#item-serializer).
* `Magazine_Item`: \<Item\>
  * Defines the single magazine item which is always able to reload weapon to full.
  * This uses the [item serializer](General#item-serializer).
* `Ammo_Converter_Check`:
  * In order for a normal item to become an "ammo/magazine", the plugin needs to check if the item should become an ammo or magazine. This
    is the list of checks the plugin goes through to determine if it should convert an item into an ammo or magazine. This is
    especially useful if you want players to be able to get ammo/magazine by vanilla means although using
    recipes is more recommended approach. The converter has `10` second cooldown, and is only ran when
    player runs fully out of ammo items. 
  * `Type`: \<Boolean\>
    * Checks if the material of the item is the same.
    * Material Examples: `stone`, `stick`, `emerald`.
  * `Name`: \<Boolean\>
    * Checks if the name of the item is the same.
    * Note: If your ammo name has a color (e.g. `"&eMyAmmo"`), then the item must have that color.
  * `Lore`: \<Boolean\>
    * Checks if the lore of the item is the same.
    * Enable this if you want *COMPLETE CONTROL* over who gets ammo (normal players cannot give lore to items).
  * `Enchants`: \<Boolean\>
    * Checks if the enchantments of the item is the same.
    * Note: Checks both the enchantments *AND* the levels.

#### `Experience_As_Ammo_Cost`: \<Integer\>
Defines the amount of experience one ammo costs.

Using this you can use experience as weapon ammo. Basically this takes experience 
from the player's total experience in order to fill weapon's magazine.

#### `Money_As_Ammo_Cost`: \<Integer\>
Defines the amount of money one ammo costs.

Using this you can use economy as weapon ammo. Basically this takes money from the player's
bank in order to fill weapon's magazine.  

This currently only supports `Vault`. Other economy plugin supports can be added by request.