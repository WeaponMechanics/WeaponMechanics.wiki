## Target Targeter
The target targeter targets a target entity or location (say that 5 times fast). Who is this
target? <u>I don't know</u>. The plugin gets to decide. Whenever you see that `Mechanics:` option in a
wiki page, the page will tell you if the target is defined.

For example, for `Explosion.Mechanics`, the `@Target{}` targets the center of the explosion. 
For explosions, `Source{}` targets the player who shot the projectile (which tends to be pretty
far away from the explosion!)

## Example 1
```yaml
Mechanics:
  - "Particle{particle=FLAME} @Target{}"
```
This example spawns a flame particle at the targeted location. 
