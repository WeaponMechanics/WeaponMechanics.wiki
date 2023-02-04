## Range Condition
The range condition controls how far away a location should be. You can use
both a minimum and a maximum boundary. 

| Argument | Description                      | Default Value |
|----------|----------------------------------|:-------------:|
| `min`    | The minimum distance (in blocks) |       0       |
| `max`    | The maximum distance (in blocks) |     None      |

The range condition can be used with sounds in order to customize the sound dropoff
effects.

## Example 1
```yaml
Mechanics:
  - "CustomSound{sound=shoot.ak47, volume=8, noise=0.05, listenerConditions=[Range{max=40}]}"
  - "CustomSound{sound=shoot.ak47far, volume=8, noise=0.05, listenerConditions=[Range{min=40, max=80}]}"
  - "CustomSound{sound=shoot.ak47veryfar, volume=8, noise=0.05, listenerConditions=[Range{min=80}]}"
```
This example plays the shoot.ak47 sound from the resource pack's [sounds.json](https://minecraft.fandom.com/wiki/Sounds.json).
The sound can be heard from the range `[0, 40)` blocks. For players `[40, 80)` blocks away, they hear
the `shoot.ak47far` sound instead. For players more than 80 blocks away, they hear the `shoot.ak47veryfar`
sound. 