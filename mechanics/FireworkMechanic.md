## Firework Mechanic
The firework mechanic spawns a firework rocket, and explodes it either instantly or a short time later.
This can be used to celebrate events, such as getting kills.

| Argument           | Description                                                                                                                                                                          | Default Value |
|--------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------:|
| `effects`          | Which firework effects (see below)                                                                                                                                                   |   *Required   |
| `flightTime`       | The time in ticks that the firework should fly upwards. Use `0` to explode instantly. This time is in addition to `delayBeforePlay`                                                  |       0       |
| `viewers`          | This is a [Targeter](Mechanics#Targeters) that defines who can see the firework. Do not use the `@` symbol, remove it for this. [What is this option?](https://youtu.be/pFsVM4fQNHo) |    World()    |
| `viewerConditions` | This is a [list of conditions](Mechanics#Conditions) that defines who can see the firework. Used to make per-player sound effects. Do not use the `?` symbol, remove it for this.    |  empty list   |


The `effects` argument takes a *list* of firework-effects. When making a list, you use
square brackets `[]` and separate each value with a comma `,`. Each firework-effect has these options:

| Argument    | Description                                                                                                         | Default Value |                                                                                     Image                                                                                      |
|-------------|---------------------------------------------------------------------------------------------------------------------|:-------------:|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| `shape`     | The shape of the firework effect. Either `BALL`, `BALL_LARGE`, `BURST`, `CREEPER`, or `STAR`                        |     BURST     |                                                                                See table below                                                                                 |
| `color`     | The [color](General#color-serializer) of the firework particles. Can also be a list like `[ff0000, 00ff00, BLUE]`   |   *Required   |  ![default](https://static.wikia.nocookie.net/minecraft_gamepedia/images/1/19/Firework_Star_%28Small_Sphere%29.gif/revision/latest/scale-to-width-down/200?cb=20200129202358)  |
| `fadeColor` | The [color](General#color-serializer) of the firework particles. Can also be a list like `[ff0000, 00ff00, BLUE]`   |   *Required   |                                                                                    no image                                                                                    |
| `trail`     | `true` if the firework particles should have a "visible trail" (basically just makes the particles fade out slower) |     false     |   ![trail](https://static.wikia.nocookie.net/minecraft_gamepedia/images/4/4f/Firework_Star_%28Trail_effect%29.gif/revision/latest/scale-to-width-down/200?cb=20201013235017)   |
| `flicker`   | `true` makes the particles twinkle as they fade out                                                                 |     false     | ![twinkle](https://static.wikia.nocookie.net/minecraft_gamepedia/images/6/6d/Firework_Star_%28Twinkle_effect%29.gif/revision/latest/scale-to-width-down/200?cb=20201013234955) |

Here is a table of each of the firework shapes:

| Shape      |                                                                                      Image                                                                                      | Shape   |                                                                                     Image                                                                                     |
|------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|---------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| BALL       |    ![BALL](https://static.wikia.nocookie.net/minecraft_gamepedia/images/1/19/Firework_Star_%28Small_Sphere%29.gif/revision/latest/scale-to-width-down/200?cb=20200129202358)    | CREEPER | ![CREEPER](https://static.wikia.nocookie.net/minecraft_gamepedia/images/0/0f/Firework_Star_%28Creeper_Shape%29.gif/revision/latest/scale-to-width-down/200?cb=20200129230228) |
| LARGE_BALL | ![LARGE_BALL](https://static.wikia.nocookie.net/minecraft_gamepedia/images/d/dd/Firework_Star_%28Large_Sphere%29.gif/revision/latest/scale-to-width-down/200?cb=20200129202124) | STAR    |    ![STAR](https://static.wikia.nocookie.net/minecraft_gamepedia/images/c/ca/Firework_Star_%28Star_Shape%29.gif/revision/latest/scale-to-width-down/200?cb=20200129191920)    |
| BURST      |       ![BURST](https://static.wikia.nocookie.net/minecraft_gamepedia/images/1/15/Firework_Star_%28Burst%29.gif/revision/latest/scale-to-width-down/200?cb=20210910145239)       |         |                                                                                                                                                                               |

## Example 1
```yaml
Mechanics:
  - "Firework{effects=[{color=RED}, {color=GREEN}, {color=BLUE}]}"
```
This example spawns a firework with red, green, and blue particles. The firework explodes instantly.

## Example 2
```yaml
Mechanics:
  - "Firework{effects=[{shape=CREEPER, color=GREEN, trail=true, flicker=true}], flightTime=60}"
```
This examples spawns a firework that flies for 3 seconds before exploding. The explosion is green,
and creeper shapes. The particles appear to have a trail, and twinkle as they fade out. 

## Example 3
```yaml
Mechanics:
  - "Firework{effects=[{shape=BALL, color=#FF0000}, {shape=STAR, color=#FFFF00}]}"
```
This example spawns a firework with a red ball effect and a yellow star effect. The firework
explodes instantly. 