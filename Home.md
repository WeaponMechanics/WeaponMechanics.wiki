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
  * [Installation]()
  * [Resource Pack Help]()

## Frequently Asked Questions
> **There is an error in the console when the plugin starts!**

This may be either because you forgot to install [MechanicsCore], *or* because you made an error in your config. 
Make sure to watch the [WeaponMechanics installation tutorial](youtube).

If there is an error in your config, chances are, WeaponMechanics is trying to tell you exactly the mistake you made. 
Make sure to look out for lines starting with `[Server thread/ERROR]: [MechanicsCore]`, as these will give you more 
information on what went wrong.

Sometimes, an error can also be a YAML formatting issue. Make sure to use notepad++ to edit `.yml` files! Common issues:
  * Using tabs instead of spaces (notepad++ fixes this for you)
  * Correct indentation for each line
  * "All strings are surrounded by quotes". 
    * No, really, make sure you do this! It may not cause an issue immediately but it WILL cause issues for you in the future
  * Incorrectly spelling a config option. Check the wiki to make sure.

If you are unsure if your YAML file is correctly formatted, try using a [YAML Validator](https://jsonformatter.org/yaml-validator). 
  
Now that you have tried EVERYTHING possible, you should [get in contact with us]()
so we can help fix your issue.
  
> **Can you add gun (Insert Gun Here)?**  

This plugin is programmed so people can be creative and design their own weapons.
The default weapons exist to give people inspiration, not for you to build your server around.
If you do not want to make the weapons yourself, somebody may be willing to commission a weapon pack for you (Try looking on MCMarket).

> **I think I found a bug, where can I report it?**

We prefer you make bug reports on the [github](), so it is easier for everyone to keep track
of issues and when they are fixed. You can also make feature requests on the github.
