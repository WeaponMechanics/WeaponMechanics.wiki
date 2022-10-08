## Developer API
This page is for developers. If you are not a Java developer, [click here](Home) to go back home.

* [Auto Download](#Auto-Download)
* [Maven Repository](#Maven-Repository)
* [Cloning Repository](#Cloning-Repository)
* [WeaponMechanicsAPI](#WeaponMechanicsAPI)
* [Weapon Events](#Events)
* [Projectile Scripts](#Projectile-Script)
* [Config Serialization](#Config-Serialization)
* [Commands](#Commands)

## Auto Download
We have a small library you can shade into your jar to automatically download our free plugins! Check
it out [here](https://github.com/WeaponMechanics/MechanicsAutoDownload).

## Maven Repository
We may forget to publish the latest version. If we do, you can send us a message on our discord or 
simply use the latest version provided, which you can find [here](https://github.com/orgs/WeaponMechanics/packages?repo_name=MechanicsMain).

1) Generate personal access token [here](https://github.com/settings/tokens). Token requires at least permission to `read:packages`.
2) Create file `gradle.properties` in your project root and add the following information there:
3) Add your `gradle.properties` to a line in your `.gitignore` file. [Here is an example](https://github.com/WeaponMechanics/MechanicsMain/blob/master/.gitignore#L25).
```properties
user=<your GitHub name>
pass=<generated personal access token>
```
3) In your `build.gradle.kts` add following:
```gradle
repositories {
    maven {
        name = "GitHubPackages"
        url = uri("https://maven.pkg.github.com/WeaponMechanics/MechanicsMain")
        credentials {
            username = findProperty("user").toString()
            password = findProperty("pass").toString()
        }
    }
}
dependencies {
    compileOnly("me.deecaad:mechanicscore:+") // consider replacing '+' with the latest version
    compileOnly("me.deecaad:weaponmechanics:+") // consider replacing '+' with the latest version
}
```
<details>
<summary>Legacy using system path</summary>

```xml
<dependency>
    <groupId>me.deecaad</groupId>
    <artifactId>mechanicscore</artifactId>
    <version>LATEST</version>
    <systemPath>folder/of/MechanicsCore-1.0.0.jar</systemPath>
    <scope>system</scope>
</dependency>
<dependency>
    <groupId>me.deecaad</groupId>
    <artifactId>weaponmechanics</artifactId>
    <version>LATEST</version>
    <systemPath>folder/of/WeaponMechanics-1.0.0.jar</systemPath>
    <scope>system</scope>
</dependency>
```
System paths using gradle (kotlin):
```gradle
dependencies {
    compileOnly(files(file("folder/of/MechanicsCore-1.0.0.jar")))
    compileOnly(files(file("folder/of/WeaponMechanics-1.0.0.jar")))
}
```
</details>

## Cloning Repository
See the [full video tutorial](https://www.youtube.com/watch?v=2hT9ZuDQ5MA&t=1s) on cloning WeaponMechanics.

After cloning the git repository, you need to download the spigot dependencies. To build a `WeaponMechanics-x.x.x.jar` file, 
we need each spigot server file from 1.8.8 -> LATEST. Luckily, there is a `.batch` file that will do all the work for you. 
Navigate to `MechanicsMain > lib > download-spigot-lib.bat`, and run that file.

This batch file just downloads and runs the latest `BuildTools.jar` for each version. This process will take *a long time* (20 minutes minimum), 
I personally recommend running the batch file and then grabbing some lunch. You will only need to run this process once. For new Minecraft
versions (1.17.1+) the jar file is downloaded automatically using [paperweight](https://github.com/PaperMC/paperweight-test-plugin).
After this process is complete, you will find all of the jar files in the `MechanicsMain > lib > nms` folder. 

This part is optional. We don't need to keep the build tools data and CraftBukkit jar files, so let us remove them. Run 
the `remove-craftbukkit-jars.bat` file and `clean-buildtools.bat`. 

Now, you can run the Gradle task
`MechanicsMain > Tasks > shadow > shadowJar`. Your compiled jar files will be located in the `BuildMechanicsCore` and `BuildWeaponMechanics` modules. 

## WeaponMechanicsAPI
#### Getting Started
The [WeaponMechanicsAPI class](https://github.com/WeaponMechanics/MechanicsMain/blob/master/WeaponMechanics/src/main/java/me/deecaad/weaponmechanics/WeaponMechanicsAPI.java) 
does not contain all API methods. Instead, it contains methods
from a few different API classes that you may like to use. Try tracing the API calls
to their source to find more specialized/specific methods. Feel free to create a feature
request if you believe we should add a new API method.

#### Checking if a Player is scoping/reloading/whatever
WeaponMechanics has player wrappers. Use `WeaponMechanics.getEntityWrapper(entity)` to get a wrapper. You probably
want to get `HandData` (use `IEntityWrapper#getMainHandData()` and `IEntityWrapper#getOffHandData()`). 

#### Generating/Giving weapon items
The `InfoHandler` handles weapon generation. Use `WeaponMechanics.getWeaponHandler().getInfoHandler()`. It
can also be used to check if an existing `ItemStack` is a WeaponMechanics weapon.

#### Spawning Projectiles
Perhaps after implementing your own custom projectile, or using one of the premade projectile classes, 
you want to spawn in a projectile. While you can create your own repeating task, this becomes messy. 
Instead, add projectiles to the `ProjectilesRunnable` instance 
(Use `WeaponMechanics.getProjectilesRunnable()`) then add projectiles through that. 

#### Checking for block regeneration
When working in protected regions, you probably don't want to interfere with block regeneration. 
Or perhaps you are implementing a feature that causes block damage, and you want to use WeaponMechanic's
premade system. Either way, look at `BlockDamageData`.

## Events
You can find events in the [`me.deecaad.weaponmechanics.weapon.weaponevents`](https://github.com/WeaponMechanics/MechanicsMain/tree/master/WeaponMechanics/src/main/java/me/deecaad/weaponmechanics/weapon/weaponevents) 
package. All weapon events extend from the base [`WeaponEvent`](https://github.com/WeaponMechanics/MechanicsMain/blob/master/WeaponMechanics/src/main/java/me/deecaad/weaponmechanics/weapon/weaponevents/WeaponEvent.java) class. For the most up-to-date information, click on the links for each event... 
The classes will have comments/method details. 

| Event                                                                                                                                                                                                             | Description                                           | Notes                                                              |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------|--------------------------------------------------------------------|
| [`ProjectileEndEvent`](https://github.com/WeaponMechanics/MechanicsMain/blob/master/WeaponMechanics/src/main/java/me/deecaad/weaponmechanics/weapon/weaponevents/ProjectileEndEvent.java)                         | When a projectile is removed                          | * Consider using a [projectile script](#Projectile-Script) instead |
| [`ProjectileExplodeEvent`](https://github.com/WeaponMechanics/MechanicsMain/blob/master/WeaponMechanics/src/main/java/me/deecaad/weaponmechanics/weapon/weaponevents/ProjectileExplodeEvent.java)                 | When a projectile explodes                            |                                                                    |
| [`ProjectileHitBlockEvent`](https://github.com/WeaponMechanics/MechanicsMain/blob/master/WeaponMechanics/src/main/java/me/deecaad/weaponmechanics/weapon/weaponevents/ProjectileHitBlockEvent.java)               | When a projectile hits a block                        | * Consider using a [projectile script](#Projectile-Script) instead |
| [`ProjectileHitEntityEvent`](https://github.com/WeaponMechanics/MechanicsMain/blob/master/WeaponMechanics/src/main/java/me/deecaad/weaponmechanics/weapon/weaponevents/ProjectileHitEntityEvent.java)             | When a projectile hits an entity                      | * Consider using a [projectile script](#Projectile-Script) instead |
| [`ProjectilePreExplodeEvent`](https://github.com/WeaponMechanics/MechanicsMain/blob/master/WeaponMechanics/src/main/java/me/deecaad/weaponmechanics/weapon/weaponevents/ProjectilePreExplodeEvent.java)           | Right before a `ProjectileExplodeEvent` is calculated |                                                                    |
| [`WeaponAssistEvent`](https://github.com/WeaponMechanics/MechanicsMain/blob/master/WeaponMechanics/src/main/java/me/deecaad/weaponmechanics/weapon/weaponevents/WeaponAssistEvent.java)           | When entity dies after being damaged by weapon |                                                                    |
| [`WeaponDamageEntityEvent`](https://github.com/WeaponMechanics/MechanicsMain/blob/master/WeaponMechanics/src/main/java/me/deecaad/weaponmechanics/weapon/weaponevents/WeaponDamageEntityEvent.java)               | When an entity is hurt by a projectile                |                                                                    |
| [`WeaponEquipEvent`](https://github.com/WeaponMechanics/MechanicsMain/blob/master/WeaponMechanics/src/main/java/me/deecaad/weaponmechanics/weapon/weaponevents/WeaponEquipEvent.java)                             | When an entity equips a weapon                        |                                                                    |
| [`WeaponFirearmEvent`](https://github.com/WeaponMechanics/MechanicsMain/blob/master/WeaponMechanics/src/main/java/me/deecaad/weaponmechanics/weapon/weaponevents/WeaponFirearmEvent.java)                         | When a firearm opens/closes                           |                                                                    |
| [`WeaponKillEntityEvent`](https://github.com/WeaponMechanics/MechanicsMain/blob/master/WeaponMechanics/src/main/java/me/deecaad/weaponmechanics/weapon/weaponevents/WeaponKillEntityEvent.java)                   | When an entity is killed by a weapon                  |                                                                    |
| [`WeaponMeleeHitEvent`](https://github.com/WeaponMechanics/MechanicsMain/blob/master/WeaponMechanics/src/main/java/me/deecaad/weaponmechanics/weapon/weaponevents/WeaponMeleeHitEvent.java)                       | When a melee swing hits                               |                                                                    |
| [`WeaponMeleeMissEvent`](https://github.com/WeaponMechanics/MechanicsMain/blob/master/WeaponMechanics/src/main/java/me/deecaad/weaponmechanics/weapon/weaponevents/WeaponMeleeMissEvent.java)                     | When a melee swing misses                             |                                                                    |
| [`WeaponPostShootEvent`](https://github.com/WeaponMechanics/MechanicsMain/blob/master/WeaponMechanics/src/main/java/me/deecaad/weaponmechanics/weapon/weaponevents/WeaponPostShootEvent.java)                     | After all `WeaponShootEvent`s are called              |                                                                    |
| [`WeaponPreReloadEvent`](https://github.com/WeaponMechanics/MechanicsMain/blob/master/WeaponMechanics/src/main/java/me/deecaad/weaponmechanics/weapon/weaponevents/WeaponPreReloadEvent.java)                     | Before the reload calculations occur                  |                                                                    |
| [`WeaponPreShootEvent`](https://github.com/WeaponMechanics/MechanicsMain/blob/master/WeaponMechanics/src/main/java/me/deecaad/weaponmechanics/weapon/weaponevents/WeaponPreShootEvent.java)                       | Before the shooting calculations occur                |                                                                    |
| [`WeaponReloadCancelEvent`](https://github.com/WeaponMechanics/MechanicsMain/blob/master/WeaponMechanics/src/main/java/me/deecaad/weaponmechanics/weapon/weaponevents/WeaponReloadCancelEvent.java)               | When a reload is cancelled part-way through           |                                                                    |
| [`WeaponReloadCompleteEvent`](https://github.com/WeaponMechanics/MechanicsMain/blob/master/WeaponMechanics/src/main/java/me/deecaad/weaponmechanics/weapon/weaponevents/WeaponReloadCompleteEvent.java)           | When a reload is completed successfully               |                                                                    |
| [`WeaponReloadEvent`](https://github.com/WeaponMechanics/MechanicsMain/blob/master/WeaponMechanics/src/main/java/me/deecaad/weaponmechanics/weapon/weaponevents/WeaponReloadEvent.java)                           | When a player reloads their weapon                    |                                                                    |
| [`WeaponScopeEvent`](https://github.com/WeaponMechanics/MechanicsMain/blob/master/WeaponMechanics/src/main/java/me/deecaad/weaponmechanics/weapon/weaponevents/WeaponScopeEvent.java)                             | Weapon a player scopes in with a weapon               |                                                                    |
| [`WeaponSelectiveFireChangeEvent`](https://github.com/WeaponMechanics/MechanicsMain/blob/master/WeaponMechanics/src/main/java/me/deecaad/weaponmechanics/weapon/weaponevents/WeaponSelectiveFireChangeEvent.java) | When a weapon switches between single/burst/auto      |                                                                    |
| [`WeaponShootEvent`](https://github.com/WeaponMechanics/MechanicsMain/blob/master/WeaponMechanics/src/main/java/me/deecaad/weaponmechanics/weapon/weaponevents/WeaponShootEvent.java)                             | When a projectile is launched                         | * Called multiple times each shot for shotguns                     |


## Projectile Script
When coding WMC, I realized that I needed a system to execute code every tick for each projectile,
but I wanted to avoid the overhead from Bukkit's event system. So now we have the 
[`ProjectileScript`](https://github.com/WeaponMechanics/MechanicsMain/blob/master/WeaponMechanics/src/main/java/me/deecaad/weaponmechanics/weapon/projectile/ProjectileScript.java). 

The system is relatively easy to use. In each of your plugins, you will need a class that extends 
[`ProjectileScriptManager`](https://github.com/WeaponMechanics/MechanicsMain/blob/master/WeaponMechanics/src/main/java/me/deecaad/weaponmechanics/weapon/projectile/ProjectileScriptManager.java) (You'll call `new MyCustomScriptManager().register()`). The `register()` method will cause
it to start to listen for projectile spawns. Every time ANY projectile spawns, the `attach(AProjectile)` method will be
called. This is where you can attach your scripts.

For example, here is a script from WMC: 
```java
// Notice how it uses 'WeaponProjectile' instead of 'AProjectile'. Sometimes we 
// specifically want a projectile shot from a gun (The falling blocks from explosions are projectiles!!)
public class ProjectileSplashScript extends ProjectileScript<WeaponProjectile> {

    private Mechanics mechanics;
    private boolean wasInWater;

    public ProjectileSplashScript(@NotNull Plugin owner, @NotNull WeaponProjectile projectile) {
// snipped
    }

    @Override
    public void onTickEnd() {
        boolean isInWater = isInWater();

        if (isInWater && !wasInWater) {
// snipped
        }

        wasInWater = isInWater;
    }

    public boolean isInWater() {
        Block block = projectile.getWorld().getBlockAt((int) projectile.getX(), (int) projectile.getY(), (int) projectile.getZ());

        // Weird water check for version compatibility... "STATIONARY_WATER"
        return block.isLiquid() && block.getType().name().endsWith("WATER");
    }
}
```

Now we can attach that script to our manager
```java
// Make sure you create an instance of your manager in your main plugin class onEnable,
// and call 'register()' on it. 
public class CosmeticsScriptManager extends ProjectileScriptManager {

    public CosmeticsScriptManager(Plugin plugin) {
        super(plugin);
    }

    @Override
    public void attach(@NotNull AProjectile aProjectile) {
        if (aProjectile instanceof WeaponProjectile) {
            projectile.addProjectileScript(new ProjectileSplashScript(getPlugin(), projectile));
        }
    }
}
```
So this will add the script for every projectile that is shot from a weapon. The projectiles will
then use Mechanics whenever the projectile enters the water. A `ProjectileScript` can override the
following methods:

* `void onStart()` - When the projectile starts
* `void onTickStart()` - The beginning of a tick, before the movement calculations
* `void onTickEnd()` - The ending of a tick, after the movement calculations
* `void onEnd()` - When the projectile ends
* `void onCollide(RayTraceResult)` - When the projectile collides with a block, liquid, or entity


## Config Serialization
The config files are all loaded into 1 `me.deecaad.core.file.Configuration`.
It's easy to pull values from config, but it's important to remember that not
every line is saved, and some types are different than you may expect. Consider
the following:
```yaml
My_Weapon:
  Explosion:
    Explosion_Exposure: Default
    Explosion_Shape: Default
```
The object at key `My_Weapon.Explosion` is an instance of 
`me.deecaad.weaponmechanics.weapon.explode.Explosion`. All keys
within serializers are not loaded into config, as they have already
been serialized into that `Explosion`. This means 
`Configuration#getString("My_Weapon.Explosion.Explosion_Shape")` will actually
return `null` instead of `Default`.

The same thing applies to all serializers.

If you want to replace a serializer, say you want to replace the explosion serializer,
you can do something like this:
```java
import me.deecaad.core.file.Serializer;
import me.deecaad.weaponmechanics.weapon.explode.Explosion;

public class CustomExplosion extends Explosion implements Serializer<CustomExplosion> {
    // Missing implementation 
}
```
It's important to make sure your `Serializer` serializes an `Explosion` or a sub-class of
`Explosion`. This will ensure that WeaponMechanics can still use the `Explosion` as you
would expect. This applies to all serializers.

#### Creating serializer
Let us create a serializer that saves a circle with x points into the config. Here is what that might look like:

```yaml
Hello_World:
  Circle:
    Points: 16  # how many points of the circle to calculate
```

```java
public class Circle implements Serializer<Circle> {

    // Vec2 is a class that has an x double and a y double
    private final List<Vec2> points;

    // All serializers (that you want FileReader to use) must have a default constructor.
    // The FileReader will use this constructor reflectively
    public Circle() {
    }

    // You should also have another constructor(s) for the data important for your circle
    public Circle(List<Vec2> points) {
        this.points = points;
    }

    // All serializers (that you want FileReader to use) must have a non-null keyword. The 
    // FileReader will check this value to determine when a configuration key needs to be
    // serialized. Note that any key in config that ends with the keyword, like "Options.Plugin.Circle"
    // will be serialized, so the keyword should be pretty unique. 
    public String getKeyword() {
        return "Circle";
    }

    // SerializeData is an error checking class, and it is good for type checking
    // and other assertions. We will use a few simple examples here, but I suggest
    // you look deeper into WeaponMechanics serializer code if you want to learn more.
    public Circle serialize(SerializeData data) throws SerializerException {

        // assertExists -> Throws an error if the user forgot to input the value
        // assertPositive -> Throws an error if the user input a non-number or a negative number.
        // getInt -> Returns an int, or throws an exception if the value is not an int. 
        int points = data.of("Points").assertExists().assertPositive().getInt();

        List<Vec2> temp = new ArrayList(points);

        // Just some geometry... not important to serializers
        double deltaTheta = 2 * Math.PI / points;
        for (double theta = 0.0; theta <= 2 * Math.PI; theta += deltaTheta) {
            temp.add(new Vec2(Math.cos(theta), Math.sin(theta)));
        }

        // Notice how we return a new circle with the data INSTEAD OF setting
        // this circle's data. You can think of this circle as a supplier
        // of circles.
        return new Circle(temp);
    }
}
```
Now that we have our serializer, we need to add it to the `FileReader`. Use `FileReader#addSerializer` 
whenever you read your config. If you want to add your serializer to WeaponMechanics, listen for the 
`QueueSerializerEvent`.

## Commands
MechanicsCore comes with a command API that uses [mojang's brigadier](https://github.com/Mojang/brigadier) system. 
This is what allows colorful arguments and type validation (And things like `@e`). At the time of writing, this
command system only works in 1.13+, but we may add *partial support* for older versions at a later date.

Basically, you use a `CommandBuilder` to construct a series of commands/subcommands, and add arguments, then register the command.
Here is a simple example:

```java
new CommandBuilder("teleport")
    .withAliases("tp", "tele") // allow lazy people to type less
    .withPermission("myplugin.commands.teleport") // automatically sets up bukkit permission
    .withArgument("location", new LocationArgumentType()) // The "~ ~10 ~" arguments
    .executes(CommandExecutor.entity((sender, args) -> { // use 'entity' to only allow entities to use the command
        Location loc = (Location) args[0]; // this is safe, the type checking already happened
        // handle teleportation code... idk google it
    }))
```
I don't have the patience to type a wiki out for this... If you want a more complete command API
checkout [CommandAPI](https://commandapi.jorel.dev/), the developer is very active and helpful (Our API is a simpler
version of his!). Ping me `@CJCrafter` on discord for help with this.

For more examples, check out the [`WeaponMechanicsCommand`](https://github.com/WeaponMechanics/MechanicsMain/blob/master/WeaponMechanics/src/main/java/me/deecaad/weaponmechanics/commands/WeaponMechanicsCommand.java), 
and [`ArmorMechanicsCommand`](https://github.com/WeaponMechanics/ArmorMechanics/blob/master/src/main/java/me/cjcrafter/armormechanics/Command.java).
