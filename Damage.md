```yaml
  Damage:
    Base_Damage: <amount>
    Base_Explosion_Damage: <amount>
    Fire_Ticks: <ticks>
    Enable_Owner_Immunity: <true/false>
    Ignore_Teams: <true/false>
    Armor_Damage: <Integer>
    Mechanics: <Mechanics>
    Head:
      Bonus_Damage: <amount>
      Mechanics: <Mechanics>
    Body:
      Bonus_Damage: <amount>
      Mechanics: <Mechanics>
    Arms:
      Bonus_Damage: <amount>
      Mechanics: <Mechanics>
    Legs:
      Bonus_Damage: <amount>
      Mechanics: <Mechanics>
    Feet:
      Bonus_Damage: <amount>
      Mechanics: <Mechanics>
    Backstab:
      Bonus_Damage: <amount>
      Mechanics: <Mechanics>
    Critical_Hit:
      Chance: <1-100>
      Bonus_Damage: <amount>
      Mechanics: <Mechanics>
    Kill:
      Mechanics: <Mechanics>
    Dropoff:
    - <travel distance> <damage amount>
```

#### `Base_Damage`: \<Double\>
A projectile's base damage is the amount of damage it would apply in "normal"
conditions. Many rates are applied to this base damage. See `config.yml` to
edit specific rates.

Note; `1` damage is equal to `0.5` hearts. Therefore `20` damage is equal to `10` hearts.

#### `Base_Explosion_Damage`: \<Double\>
Explosion damage is calculated based on exposure. A high exposure probably means there were
no blocks between the entity and the explosion, and/or the entity was very close to the explosion's origin. 
To change how an explosion's exposure behaves, see [explosion exposure](Explosion#explosion_exposure).

#### `Fire_Ticks`: \<Integer\>
The amount of time, in ticks, the victim will be lit on fire.

Note; 20 ticks = 1 second.

#### `Enable_Owner_Immunity`: \<true/false\>
`true` means that the shooter is immune to this damage.

#### `Ignore_Teams`: \<true/false\>
By default, WeaponMechanics checks scoreboard teams (`/team`) to disable
friendly fire between teammates. Setting `Ignore_Teams: true` allows friendly fire. 

#### `Armor_Damage`: \<Integer\>
Defines the amount of durability loss on a victim's armor.
If the hit point (`HEAD`, `BODY`, `LEGS`, `FEET`) is found then only the armor piece in that slot is damaged.
Otherwise, all armor pieces are damaged, and this is most likely only in explosion damage.

#### `Mechanics`: \<Mechanics\>
These mechanics are run for the shooter when doing any damage. See [the wiki for mechanics](Mechanics).

`@Source{}`: The shooter of the weapon
`@Target{}`: The victim who was damaged (always has an entity) 

#### `Head`:

* `Bonus_Damage`: \<Double\>
  * The bonus damage hitting the head will cause.
* `Mechanics`: \<Mechanics\>
  * These mechanics are run when damaging the head.
  * `@Source{}`: The shooter of the weapon
  * `@Target{}`: The victim who was damaged (always has an entity) 
  * See [the wiki for mechanics](Mechanics).

#### `Body`:

* `Bonus_Damage`: \<Double\>
  * The bonus damage hitting the body will cause.
* `Mechanics`: \<Mechanics\>
  * These mechanics are run for when damaging the body.
  * `@Source{}`: The shooter of the weapon
  * `@Target{}`: The victim who was damaged (always has an entity) 
  * See [the wiki for mechanics](Mechanics).

#### `Arms`:

* `Bonus_Damage`: \<Double\>
  * The bonus damage hitting arms will cause.
* `Mechanics`: \<Mechanics\>
  * These mechanics are run when damaging the arms.
  * `@Source{}`: The shooter of the weapon
  * `@Target{}`: The victim who was damaged (always has an entity) 
  * See [the wiki for mechanics](Mechanics).

#### `Legs`:

* `Bonus_Damage`: \<Double\>
  * The bonus damage hitting legs will cause.
* `Shooter_Mechanics`: \<Mechanics\>
  * These mechanics are run when damaging legs.
  * `@Source{}`: The shooter of the weapon
  * `@Target{}`: The victim who was damaged (always has an entity) 
  * See [the wiki for mechanics](Mechanics).

#### `Feet`:

* `Bonus_Damage`: \<Double\>
  * The bonus damage hitting feet will cause.
* `Shooter_Mechanics`: \<Mechanics\>
  * These mechanics are run when damaging feet.
  * `@Source{}`: The shooter of the weapon
  * `@Target{}`: The victim who was damaged (always has an entity) 
  * See [the wiki for mechanics](General#mechanics).

#### `Backstab`:
A backstab occurs when the projectile/damage/hit originates from BEHIND the 
victim being damaged. Backstab applies to projectiles, melee hits, and explosions.

* `Bonus_Damage`: \<Double\>
  * The bonus damage doing backstab will cause.
* `Mechanics`: \<Mechanics\>
  * These mechanics are run for when doing backstab.
  * `@Source{}`: The shooter of the weapon
  * `@Target{}`: The victim who was damaged (always has an entity) 
  * See [the wiki for mechanics](General#mechanics).

#### `Critical_Hit`:

* `Chance`: \<Integer\>
  * The critical hit chance
  * This value has to be between `1` and `100`. Where `100` means that
    all the shots would be critical hits.
* `Bonus_Damage`: \<Double\>
  * The bonus damage caused by the critical hit.
* `Mechanics`: \<Mechanics\>
  * These mechanics are run when a critical hit occurs.
  * `@Source{}`: The shooter of the weapon
  * `@Target{}`: The victim who was damaged (always has an entity) 
  * See [the wiki for mechanics](Mechanics).

#### `Kill`:

* `Mechanics`: \<Mechanics\>
  * These mechanics are run when a shooter's weapon kills a victim.
  * `@Source{}`: The shooter of the weapon
  * `@Target{}`: The victim who was killed (always has an entity) 
  * See [the wiki for mechanics](Mechanics).

#### `Dropoff`:
Defines how much projectile travel distance will increase or decrease damage.

* `travel distance`: \<Double\>
  * How far must the projectile go before this dropoff activates?
  * If the projectile has traveled `9` blocks and this list only has `10 -3`, then
    damage won't be decreased by `3` since that `10` blocks wasn't reached.
  * See [#100](https://github.com/WeaponMechanics/MechanicsMain/issues/100) if you want a "smooth" dropoff instead.
* `damage amount`: \<Double\>
  * The amount to increase (`+`) or decrease (`-`) damage.
  * This number should probably *always* be negative since you want projectiles to deal less damage