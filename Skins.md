```yaml
  Skin:
    Default:
      Type: <Material>:<Data>
      Custom_Model_Data: <Integer>
      Durability: <Integer>
    Scope:
      Type: <Material>:<Data>
      Custom_Model_Data: <Integer>
      Durability: <Integer>
    Reload:
      Type: <Material>:<Data>
      Custom_Model_Data: <Integer>
      Durability: <Integer>
    Sprint:
      Type: <Material>:<Data>
      Custom_Model_Data: <Integer>
      Durability: <Integer>
```
Only 1 of these models can show at a time. The order to show the models is Scope -> Reload -> Sprint -> Default

The `Default` skin is the hip-fire skin. It should probably be positioned like a normal item on the player's screen.  
The `Scope` skin is used for aiming down iron-sights. It should probably be positioned in the middle of the player's screen.
The `Reload` skin is used while reloading. It should probably be positioned pointed up on the player's screen. You could also animate a reload animation for your guns.
The `Sprint` skin is used while the player is sprinting. It should probably positioned horizontally across the players screen.

Each of `Default`, `Scope`, `Reload`, and `Sprint` uses the same config options below:
* `Type`: <Material>:<Data>
  * The material of the skin, if the material changed.
  * For **most** usages, you can delete this line. I personally recommend keeping your weapon skins to 1 item type.
* `Custom_Model_Data`: <Integer>
  * A number where your model is defined. 
  * For help creating a resource pack using model data, see [CustomModelData].
  * This can only be used in minecraft versions 1.14 and higher.
* `Durability`: <Integer>
  * A number where your model is defined. 
  * For help creating a resource pack using durability, see [Durability].
  * If your server uses versions 1.14 or higher, I highly recommend using `Custom_Model_Data` instead.
  * This can only be used in minecraft versions 1.9 and higher.



[CustomModelData]: https://www.planetminecraft.com/forums/communities/texturing/new-1-14-custom-item-models-tuto-578834/
[Durability]: https://www.spigotmc.org/wiki/custom-item-models-in-1-9-and-up/