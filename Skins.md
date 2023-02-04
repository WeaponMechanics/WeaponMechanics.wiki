```yaml
  Skin:
    Default:
      Type: <Material>
      Legacy_Data: <Integer>
      Custom_Model_Data: <Integer>
      Durability: <Integer>
    Scope:
      Type: <Material>
      Legacy_Data: <Integer>
      Custom_Model_Data: <Integer>
      Durability: <Integer>
    Scope_<number>:
      Type: <Material>
      Legacy_Data: <Integer>
      Custom_Model_Data: <Integer>
      Durability: <Integer>
    No_Ammo:
      Type: <Material>
      Legacy_Data: <Integer>
      Custom_Model_Data: <Integer>
      Durability: <Integer>
    Reload:
      Type: <Material>
      Legacy_Data: <Integer>
      Custom_Model_Data: <Integer>
      Durability: <Integer>
    Sprint:
      Type: <Material>
      Legacy_Data: <Integer>
      Custom_Model_Data: <Integer>
      Durability: <Integer>
```
Only 1 of these models can show at a time. The order to show the models is No_Ammo -> Scope_<number> -> Scope -> Reload -> Sprint -> Default

1. The `Default` skin is the hip-fire skin. It should probably be positioned like a normal item on the player's screen.  
2. The `Scope` skin is used for aiming down iron-sights. It should probably be positioned in the middle of the player's screen.
    1. You can also change the model for each [stacked scope level](Scoping#zoom_stacking) 
    2. For example, use `Scope_1` to replace the first stacked zoom (Remember that the first stacked zoom is actually the second zoom)
    3. You can use this to create [canted sights](https://support.pubg.com/hc/en-us/articles/360016470833-What-is-a-Canted-Sight-)
3. The `Reload` skin is used while reloading. It should probably be positioned pointed up on the player's screen. You could also animate a reload animation for your guns by using an animated model (Blockbench has support for this).
4. The `Sprint` skin is used while the player is sprinting. It should probably positioned horizontally across the players screen.
5. The `No_Ammo` skin is used when the gun has no loaded ammo.

If you are new to resource packs, this can seem very complicated. You should check out the skins of the default weapons and look at
the WeaponMechanics Resource Pack for examples on how to use Custom Model Data. 

* `Type`: <Material>
  * The material of the skin, if the material changed.
  * For **most** usages, you can delete this line. I personally recommend keeping your weapon skins to 1 item type.
* `Legacy_Data`: <Integer>
  * The material data used in minecraft versions 1.8.8 through 1.12.2. 
  * Usually used for wool colors.
* `Custom_Model_Data`: <Integer>
  * A number where your model is defined. 
  * For help creating a resource pack using model data, see [CustomModelData].
  * This can only be used in minecraft versions 1.14 and higher.
* `Durability`: <Integer>
  * A number where your model is defined. 
  * For help creating a resource pack using durability, see [Durability].
  * If your server uses versions 1.14 or higher, I highly recommend using `Custom_Model_Data` instead.
  * This can only be used in minecraft versions 1.9 and higher.

## WeaponMechanicsCosmetics (PAID)
```diff
- **You must have WeaponMechanicsCosmetics installed to use this feature!**
```

#### Customizable Skins
When you have [WeaponMechanicsCosmetics], then you can use changeable skins. Currently the only way to 
change skins is using the `/skin` command. You can use all the different skin options with your custom
skin (`No_Ammo`, `Scope_<number>`, `Scope`, `Reload`, `Sprint`, `Default`). At the time of writing, we don't
have any examples of the skins feature. 

```yaml
  Skin:
    Default:
      Type: <Material>
      Legacy_Data: <Integer>
      Custom_Model_Data: <Integer>
      Durability: <Integer>
    Scope:
      Type: <Material>
      Legacy_Data: <Integer>
      Custom_Model_Data: <Integer>
      Durability: <Integer>
    ETC: ...
    skinname: # should be all lowercase
      Default:
        Type: <Material>
        Legacy_Data: <Integer>
        Custom_Model_Data: <Integer>
        Durability: <Integer>
      Scope:
        Type: <Material>
        Legacy_Data: <Integer>
        Custom_Model_Data: <Integer>
        Durability: <Integer>
      ETC: ...
```

You can then see the skin in game using `/skin skinname` while holding the gun. Then any time you pick up that
type of gun, the `skinname` skin will be applied to it automatically. You can use `/skin default` while holding
the gun to go back to default skin.

You can use this by giving people permissions `weaponmechanics.skin.ak-47.skinname`.

#### Hand Skin
Hand skins are items put in the off-hand of the player. This can be used to show a fake hand holding the gun. 
This feature doesn't work for players in creative mode.
```yaml
  Hand:
    Item: <ItemSerializer>
      Default:
        Type: <Material>
        Legacy_Data: <Integer>
        Custom_Model_Data: <Integer>
        Durability: <Integer>
      Scope:
        Type: <Material>
        Legacy_Data: <Integer>
        Custom_Model_Data: <Integer>
        Durability: <Integer>
      ETC: ...
    skinname: # should be all lowercase
      Default:
        Type: <Material>
        Legacy_Data: <Integer>
        Custom_Model_Data: <Integer>
        Durability: <Integer>
      Scope:
        Type: <Material>
        Legacy_Data: <Integer>
        Custom_Model_Data: <Integer>
        Durability: <Integer>
      ETC: ...
```

WIKI IS WIP

[CustomModelData]: https://www.planetminecraft.com/forums/communities/texturing/new-1-14-custom-item-models-tuto-578834/
[Durability]: https://www.spigotmc.org/wiki/custom-item-models-in-1-9-and-up/
[WeaponMechanicsCosmetics]: https://www.spigotmc.org/resources/104539/