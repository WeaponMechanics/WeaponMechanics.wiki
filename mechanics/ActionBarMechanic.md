## ActionBar Mechanic
The action bar mechanic sends a message in the player's action bar. The action bar is
a bit of text right above the hotbar.

![action bar](https://user-images.githubusercontent.com/43940682/213801725-74be10e5-7954-4b34-9a31-0531dc5c3c9e.png)

| Argument  | Description                                                                                                                                                                                                                        | Default Value |
|-----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------:|
| `message` | The colorable message to show in the action bar. Uses [MiniMessage](https://docs.adventure.kyori.net/minimessage/format.html) to handle [colors](General#Color-Serializer), use their [editor](https://webui.adventure.kyori.net/) |   *Required   |
| `time`    | The amount of time, in ticks, for the message to be shown. Due to limitations in Minecraft, the minimum value is 40.                                                                                                               |      40       |

If you need more examples or want other message options, check out the [Message Mechanic](MessageMechanic),
the [Title Mechanic](TitleMechanic), and the [BossBar Mechanic](BossBarMechanic). 

## Example 1
```yaml
Mechanics:
  - "ActionBar{message=<red>I am a 40 foot tall platypus bear} @World{}"
```
This example sends the red action bar message to everyone in the world. 

## Example 2
```yaml
Mechanics:
  - "ActionBar{message=<rainbow>You headshot your target for double damage!} @Source{}"
```
This example sends a rainbow message to the source of the mechanics.
