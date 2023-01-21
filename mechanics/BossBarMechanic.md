## BossBar Mechanic
The title mechanic can be used to send a title or a subtitle that fades in/out on the player's screen.
This covers most of the screen, so it can be used to send really important messages.

| Argument   | Description                                                                                                                                                                                                                      | Default Value |
|------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------:|
| `title`    | The colorable message to show in the boss bar. Uses [MiniMessage](https://docs.adventure.kyori.net/minimessage/format.html) to handle [colors](General#Color-Serializer), use their [editor](https://webui.adventure.kyori.net/) |   *Required   |
| `color`    | The color of the boss bar. Choose one of: `BLUE`, `GREEN`, `PINK`, `PURPLE`, `RED`, `WHITE`, `YELLOW`                                                                                                                            |     WHITE     |
| `style`    | The style of the boss bar. Choose one of: `NOTCHED_10`, `NOTCHED_12`, `NOTCHED_20`, `NOTCHED_6`, `PROGRESS`                                                                                                                      |   PROGRESS    |
| `progress` | The percentage of progress to fill the boss bar                                                                                                                                                                                  |     100%      |
| `time`     | The number of ticks for the boss bar to stay on screen                                                                                                                                                                           |      100      |

If you need more examples or want other message options, check out the [Message Mechanic](MessageMechanic),
the [ActionBar Mechanic](ActionBarMechanic), and the [Title Mechanic](TitleMechanic).

## Example 1
```yaml
Mechanics:
  - BossBar(title=<yellow>Every good boy deserves fudge) @Target
```
This example sends the yellow boss bar at the top of the target's screen. 