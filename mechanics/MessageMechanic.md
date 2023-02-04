## Message Mechanic
The message mechanic sends a message in the player's chat.  

| Argument  | Description                                                                                                                                                                                                                  | Default Value |
|-----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------:|
| `message` | The colorable message to show in the chat. Uses [MiniMessage](https://docs.adventure.kyori.net/minimessage/format.html) to handle [colors](General#Color-Serializer), use their [editor](https://webui.adventure.kyori.net/) |   *Required   |

If you need more examples or want other message options, check out the [ActionBar Mechanic](ActionBarMechanic),
the [Title Mechanic](TitleMechanic), and the [BossBar Mechanic](BossBarMechanic).

## Example 1
```yaml
Mechanics:
  - "Message{message=<gradient:#5e4fa2:#f79459>Hello There} @World{} ?Range{max=50}"
```
This example sends a message with a gradient of colors to everyone within 50 blocks. 
