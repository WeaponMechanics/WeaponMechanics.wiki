## Title Mechanic
The title mechanic can be used to send a title or a subtitle that fades in/out on the player's screen.
This covers most of the screen, so it can be used to send really important messages. 

![title](https://user-images.githubusercontent.com/43940682/213801728-0fee5c74-17fe-4767-9a0f-68d56fa71c02.png)

| Argument   | Description                                                                                                                                                                                                                      | Default Value |
|------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------:|
| `title`    | The colorable message to show in the title. Uses [MiniMessage](https://docs.adventure.kyori.net/minimessage/format.html) to handle [colors](General#Color-Serializer), use their [editor](https://webui.adventure.kyori.net/)    |     None      |
| `subtitle` | The colorable message to show in the subtitle. Uses [MiniMessage](https://docs.adventure.kyori.net/minimessage/format.html) to handle [colors](General#Color-Serializer), use their [editor](https://webui.adventure.kyori.net/) |     None      |
| `fadeIn`   | The number of ticks for the titles to fade in                                                                                                                                                                                    |       10      |
| `stay`     | The number of ticks for the titles to stay on the screen                                                                                                                                                                         |      70       |
| `fadeOut`  | The number of ticks for the titles to fade out                                                                                                                                                                                   |       20      |

If you need more examples or want other message options, check out the [Message Mechanic](MessageMechanic),
the [ActionBar Mechanic](ActionBarMechanic), and the [BossBar Mechanic](BossBarMechanic).

## Example 1
```yaml
Mechanics:
  - "Title{title=<gold>Big Message, subtitle=<gray>Little Message} @Target{}"
```
This example sends the red action bar message to everyone in the world.