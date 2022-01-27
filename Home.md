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
  * [[General]]
  
## Other
  * [Permissions](Commands-and-Permissions)
  * [Protections](Protections)
  * [Developer API](API)
  * [References](References)
  
## Tutorials
  * This is a W.I.P.

## Getting Started

To install the plugin:
1. Download both `WeaponMechanics-x-x-x.jar` AND `MechanicsCore-x-x-x.jar` from [releases](https://github.com/WeaponMechanics/MechanicsMain/releases/latest).
2. Add both of those files to the `YourServer > plugins` folder
    1. If your server is on your computer, you can just drag and drop
    2. For servers you bought online, use an FTP access like Filezilla. 
3. Run your server (Usually using `start.bat`, or the server's `Start` button)

Now you'll notice a notice a new folder at `YourServer > plugins > WeaponMechanics`. In there, you will
be able to add/change configurations.

## Frequently Asked Questions
> **There is an error in the console when the plugin starts!**

If there is an error in your config, chances are, WeaponMechanics is trying to tell you exactly the mistake you made. 
Make sure to look out for lines starting with `[Server thread/ERROR]: [WeaponMechanics]`, as these will give you more 
information about what went wrong.

Sometimes, an error can also be a YAML formatting issue. Make sure to use notepad++ to edit `.yml` files! Common issues:
  * Using tabs instead of spaces (notepad++ fixes this for you)
  * Correct indentation for each line
  * "All strings are surrounded by quotes". 
    * No, really, make sure you do this! It may not cause an issue immediately but it WILL cause issues for you in the future
  * Incorrectly spelling a config option. Check the wiki to make sure.

If you are unsure if your YAML file is correctly formatted, try using a [YAML Validator](https://jsonformatter.org/yaml-validator). 
  
Now that you have tried EVERYTHING possible, you should [get in contact with us](https://discord.gg/ERVgpfg)
so we can help fix your issue.
  
> **Can you add gun a Minigun, or a Flamethrower, or a (Insert Gun Here)?**  

Sorry, but no. This plugin was programmed to allow people to design their own weapons with 100% customization. The weapons
we provide for you are to give your inspiration to build you own guns. If you are unwilling/unable to design your own weapons,
you can try to commission someone to design your weapons (Try looking on MCMarket, or asking in our Discord).

> **I think I found a bug, where can I report it?**

Make all of your bug reports on the [github](https://github.com/WeaponMechanics/MechanicsMain/issues/new/choose). You can also
report performance problems and make feature requests. 
