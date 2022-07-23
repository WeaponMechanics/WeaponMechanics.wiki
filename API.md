## Developer API
This page is for developers. If you are not a Java developer, [click here](Home) to go back home.

* [Auto Download](#Auto-Download)
* [Maven Repository](#Maven-Repository)
* [Cloning Repository](#Cloning-Repository)
* [WeaponMechanicsAPI](#WeaponMechanicsAPI)
* [Weapon Events](#Events)
* [Projectile Scripts](#Projectile-Scripts)
* [Config Serialization](#Config-Serialization)

## Auto Download
We have a small library you can shade into your jar to automatically download our free plugins! Check
it out [here](https://github.com/WeaponMechanics/MechanicsAutoDownload).

## Maven Repository
We may forget to publish the latest version. If we do, you can send us a message on our discord or 
simply use the latest version provided, which you can find [here](https://github.com/orgs/WeaponMechanics/packages?repo_name=MechanicsMain).
```gradle
repositories {
    maven {
        name = "GitHubPackages"
        url = uri("https://maven.pkg.github.com/WeaponMechanics/MechanicsMain")
        credentials {
            username = "CJCrafter"
            password = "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" // this is a public token created in CJCrafter's name which will never expire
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
After cloning the git repository, you need to download the spigot dependencies. To build a `WeaponMechanics-x.x.x.jar` file, 
we need each spigot server file from 1.8.8 -> LATEST. Luckily, there is a `.batch` file that will do all the work for you. 
Navigate to `MechanicsMain > lib > download-spigot-lib.bat`, and run that file.

This batch file just downloads and runs the latest `BuildTools.jar` for each version. This process will take *a long time* (20 minutes minimum), 
I personally recommend running the batch file then grabbing some lunch. You will only need to run this process once. For new minecraft
versions (1.17.1+) the jar file is downloaded automatically using [paperweight](https://github.com/PaperMC/paperweight-test-plugin).
After this process is complete, you will find all of the jar files in the `MechanicsMain > lib > nms` folder. 

This part is optional. We don't need to keep the build tools data and craftbukkit jar files, so lets remove them. Run 
the `remove-craftbukkit-jars.bat` file and `clean-buildtools.bat`. 

Now, you can run the gradle task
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
All events are subclasses of the `WeaponEvent`, so all events inherit the following methods:
* `String getWeaponTitle()` - Returns the nonnull [weapon title] of the weapon used
* `ItemStack getWeaponStack()` - Returns the nonnull item weapon used to shoot
  * Never try to get the weapon item yourself, use this method.
* `LivingEntity getShooter()` - Returns the nonnull living entity that caused the event

Many events are split into 2 parts, the *pre-event* (The class with be prefixed with "Pre") and the *event*. The *pre-event*
is fired before most calculations happen (Excluding [protection checks](Protections)). By cancelling
a *pre-event*, WeaponMechanics skips the calculations necessary to complete the task (This can save CPU power, think about 
the amount of resources it takes to calculate an explosion). *Events* generally allow more control over what is happening (e.g. Changing the amount of damage a weapon does).

#### ProjectileEndEvent
This event is called whenever a project ends. This may be because it hit a block, hit an
entity, or timed out (There could be other reasons for this event to occur).
 
 * `ICustomProjectile getProjectile()` - Gets the custom projectile involved with this event
 * `Location getLocation()` - Gets the current location of the projectile
 * `Location getLastLocation()` - Gets the previous location the projectile

#### ProjectileExplodeEvent
This event is called right before a projectile explodes.

* `boolean isCancelled()` - Returns true if this event has been cancelled
* `void setCancelled(boolean)` - Sets the cancellation state of this event
  * It's probably a bad idea to cancel this, but you can
* `ICustomProjectile getProjectile()` - Gets the custom projectile involved with this event
* `Location getLocation()` - Gets the current location of the projectile
* `Location getLastLocation()` - Gets the previous location the projectile
* `Explosion getExplosion()` - Gets the explosion that will be used

#### ProjectileHitBlockEvent
This event is called whenever a projectile hits a block. This event is useful if you
want to bounce the projectile off of the block or apply changes to the block (Maybe
your gun is a paintball gun).

* `boolean isCancelled()` - Returns true if this event has been cancelled
* `void setCancelled(boolean)` - Sets the cancellation state of this event
* `ICustomProjectile getProjectile()` - Gets the custom projectile involved with this event
* `Location getLocation()` - Gets the current location of the projectile
* `Location getLastLocation()` - Gets the previous location the projectile
* `Block getHitBlock()` - Gets the block that was hit
* `BlockFace getHitFace()` - Gets the hit block face

#### ProjectileHitEntityEvent
This event is called whenever a projectile hits an entity. Not to be confused with
`ProjectileDamageEntityEvent` (which is called later). Any changes to the projectile should
be made here, changes to the entity should be done in the `WeaponDamageEntityEvent`.

* `boolean isCancelled()` - Returns true if this event has been cancelled
* `void setCancelled(boolean)` - Sets the cancellation state of this event
* `ICustomProjectile getProjectile()` - Gets the custom projectile involved with this event
* `Location getLocation()` - Gets the current location of the projectile
* `Location getLastLocation()` - Gets the previous location the projectile
* `Location getHitLocation()` - Gets the exact location the projectile hits the entity at
* `LivingEntity getEntity()` - Gets the entity that was hit
* `EntityType getEntityType()` - Gets the type of the entity that was hit
* `DamagePoint getPoint()` - Gets the nullable body part the projectile hit
* `void setPoint(DamagePoint)` - Sets the nullable point the projectile hit
* `boolean isBackStab()` - Returns true if the bullet hit the entity's back
* `void setBackStab(boolean)` - Sets the back stab state

#### WeaponDamageEntityEvent
This event is called before damage is applied to the effected entity.

* `LivingEntity getVictim()` - Returns the nonnull living entity that is getting damaged
* `boolean isCancelled()` - Returns true if this event has been cancelled
* `void setCancelled(boolean)` - Sets the cancellation state of this event
* `ICustomProjectile getProjectile()` - Gets the projectile that hit the victim
* `double getBaseDamage()` - Gets the base damage
* `void setBaseDamage(double)` - Sets the base damage
* `double getFinalDamage()` - Gets the final damage dealt to the entity
* `void setFinalDamage(double)` - Sets the final damage
  * Final damage is reset if `setBaseDamage(boolean)`, `setBackstab(boolean)`, 
    `setCritical(boolean)` or `setDamagePoint(DamagePoint)` is used
* `boolean isBackstab()` - Returns true if this is a backstab
* `void setBackstab(boolean)` - Sets if this is a backstab or not
* `boolean isCritical()` - Returns true if this is a critical hit
* `void setCritical(boolean)` - Sets if this is a critical hit or not
* `DamagePoint getDamagePoint()` - Gets the point where the bullet hit the entity
* `void setDamagePoint(DamagePoint)` - Sets the point where the bullet hit the entity
  * If you set this to null, no damage based on points will be applied

#### WeaponKillEntityEvent
This event is called after a `WeaponDamageEntityEvent` is fired and the damage
kills the entity.

* `LivingEntity getVictim()` - Returns the nonnull living entity that is getting damaged
* `WeaponDamageEntityEvent getDamageEvent()` - Gets the nonnull event from the damage that killed the entity

#### WeaponPreShootEvent
This event is called right after an entity attempts to shoot. This
is a *pre-event* to [WeaponShootEvent]()

* `boolean isCancelled()` - Returns true if this event has been cancelled
* `void setCancelled(boolean)` - Sets the cancellation state of this event

#### WeaponShootEvent
This event is called right after the projectile launches. This event
is called for each projectile (So for shotguns, this can be called multiple
times for every shot).

* `ICustomProjectile getProjectile()` - Gets the nonnull fired projectile
* `void setProjectile(ICustomProjectile projectile)` - Sets the nonnull fired projectile
  * This causes WeaponMechanics to forget about the previous projectile and
    instead fire this projectile

#### WeaponPreReloadEvent
This event is called right after the trigger check for reloading is successful.

* `boolean isCancelled()` - Returns true if this event has been cancelled
* `void setCancelled(boolean)` - Sets the cancellation state of this event

#### WeaponReloadEvent
This event is called right before a reload begins. Remember that reloads can occur
if somebody attempts to shoot with a gun but there is no ammo in it, OR if the player
triggers a reload directly. For weapons using `Ammo_Per_Reload`, this
event will occur multiple times.

* `boolean isCancelled()` - Returns true if this event has been cancelled
* `void setCancelled(boolean)` - Sets the cancellation state of this event
* `int getReloadTime()` - Gets the time in ticks the reload will occur for
  * When using firearm action, this will also contain open and close time
* `void setReloadTime()` - Sets the time in ticks the reload will occur for
* `int getReloadAmount()` - Gets the reload amount that will be added for weapon
* `void setReloadAmount()` - Sets the reload amount that will be added for weapon
* `int getReloadAmount()` - Gets the magazine that will be used with weapon
* `void setMagazineSize()` - Sets the magazine size that will be used with weapon
* `int getFirearmOpenTime()` - Gets the firearm open time
* `void setFirearmOpenTime()` - Sets the firearm open time
  * Used only if weapon has firearm actions
* `int getFirearmCloseTime()` - Gets the firearm close time
* `void setFirearmCloseTime()` - Sets the firearm close time
  * Used only if weapon has firearm actions
* `int getReloadCompleteTime()` - Gets the reload complete time
  * Calculates how long it takes for the reload to complete with firearm actions

#### WeaponReloadCancelEvent
This event is called whenever a player cancels a reload. A player can cancel
a reload by dropping, shooting, or switching their weapon. This event can also
occur if the entity reloading is killed.

* `int getElapsedTime()` - Returns the amount of time that actually passed
  
#### WeaponReloadCompleteEvent
This event is called right after a reload is completed. For weapons 
using `Ammo_Per_Reload`, this event will occur multiple times.

#### WeaponScopeEvent
This event is called right before an entity zooms in.

* `boolean isCancelled()` - Returns true if this event has been cancelled
* `void setCancelled(boolean)` - Sets the cancellation state of this event
* `ScopeType getScopeType()` - Returns the scope type (`IN`, `STACK`, `OUT`)
* `int getZoomAmount()` - Returns the [zoom amount]
  * If this returns 0, it likely means this is zooming out
  * Make sure to check `ScopeType`
* `void setZoomAmount(int)` - Sets the [zoom amount] for this zoom
  * Make sure to set in range [1, 32]
* `int getStackAmount()` - Returns the [stacky zoom] amount
  * If this is 0, the feature is disabled or it is first stack

#### WeaponEquipEvent
This event is called whenever an entity "holds" a weapon. A weapon can be held
if it is put in the mainhand/offhand.

* `boolean isMainHand()` - Returns true if main hand is equipped
* `boolean isOffHand()` - Returns true if off hand is equipped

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
Lets create a serializer that saves a circle with x points into config. Lets say the config looks like this:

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
whenever you read your config. Alternatively, use `MechanicsCore.addSerializer()` to force ALL plugins that
use MechanicsCore to use your serializer. Use with care. 