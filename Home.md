## Modules
  * [[Information]]
  * [[Skins]]
  * [[Projectile]]
  * [[Shooting]]
  * [[Reloading]]
  * [[Damage]]
  * [[Explosion]]
  * [[Scoping]]
  * [[Firearms]]
  * [[Melee]]
  * [[General]]
  
## Other
  * [Permissions](Commands-and-Permissions)
  * [Addons](Addons)
  * [Developer API](API)
  * [References](References)

## Getting Started

To install the plugin:
1. Download the latest version of `ProtocolLib` [here](https://ci.dmulloy2.net/job/ProtocolLib/lastSuccessfulBuild/artifact/target/ProtocolLib.jar).
2. Download both `WeaponMechanics-x-x-x.jar` AND `MechanicsCore-x-x-x.jar` from [releases](https://github.com/WeaponMechanics/MechanicsMain/releases/latest).
3. Add both of those files to the `YourServer > plugins` folder
    1. If your server is online (Pebblehost, for example), you may need to use FileZilla to upload your files.
4. Start your server.

Now you'll notice a new folder at `YourServer > plugins > WeaponMechanics.` In there, you will
be able to add/change configurations.

## Frequently Asked Questions
> **There is an error in the console when the plugin starts!**

If there is an error in your config, chances are, WeaponMechanics is trying to tell you which mistake you made. 
Look in the console for lines starting with `[Server thread/ERROR]: [WeaponMechanics]`, as these will give you more 
information about what went wrong.

Sometimes, an error can also be a YAML formatting issue. Make sure to use notepad++ to edit `.yml` files! Common issues:
  * Using tabs instead of spaces (notepad++ fixes this for you)
  * Correct indentation for each line
  * "All strings are surrounded by quotes"
    * This is especially important when using color codes.
  * Incorrect spelling. Double check your spelling using the wiki.

If you are unsure if your YAML file is correctly formatted, try using a [YAML Validator](https://jsonformatter.org/yaml-validator). 
  
Now that you have tried EVERYTHING possible, you should [get in contact with us](https://discord.gg/ERVgpfg)
so we can help fix your issue.
  
> **Can you add a Minigun, or a Flamethrower, or a (Insert Gun Here)?**  

Unfortunately not. The default weapons are just that: default. Usually, these are not great to build your
server around. Instead, you should design a weapon system specifically for your server. If you are unwilling/unable to develop your weapons,
you can try to commission someone to design your weapons (Try looking on MCMarket, or asking in our Discord).

> **I think I found a bug; where can I report it?**

Please make all your bug reports and feature requests on our [github](https://github.com/WeaponMechanics/MechanicsMain/issues/new/choose).

> **Where can I download the resource pack?**  

The resource pack is automatically sent to players who join the server (This can be disabled in the `config.yml`). It is also automatically downloaded to the `YourServer > plugins > WeaponMechanics` folder. You can find the latest resource pack on our [github](https://github.com/WeaponMechanics/MechanicsMain).
