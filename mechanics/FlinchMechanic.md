## Flinch Mechanic
The flinch mechanic causes the targeted entity to receive "fake damage," which makes them flash red
and causes screen shaking. 

| Argument         | Description                                                                            | Default Value |
|------------------|----------------------------------------------------------------------------------------|:-------------:|
| `showToEveryone` | false=only shown to the targeted entity, true=shown to everyone who can see the target |     false     |

Note that `showToEveryone` **IS ALWAYS TRUE** on any version before `1.19.4`, since the SpigotAPI only
added the option in `1.19.4`. So in all older versions, the effect will be shown to everyone regardless. 

## Example 1
```yaml
Mechanics:
  - "Flinch{}"
```
This example causes the source entity to flinch (flash red and screen shake).

## Example 2
This example is specifically on a WeaponMechanics weapon config:
```yaml
  Scope:
    Trigger:
      Main_Hand: "LEFT_CLICK"
      Off_Hand: "LEFT_CLICK"
    Zoom_Amount: 1.5
    Shoot_Delay_After_Scope: 16
    Mechanics:
      - "CustomSound{sound=scope.in, volume=0.5, noise=0.1, listeners=Source{}}"
      - "Flinch{}"
    Zoom_Off:
      Mechanics:
        - "CustomSound{sound=scope.out, volume=0.5, noise=0.1, listeners=Source{}}"
        - "Flinch{}"
    Zoom_Stacking:
      Stacks:
        - 4
        - 10
      Mechanics:
        - "CustomSound{sound=scope.in, volume=0.5, noise=0.1}"
        - "Flinch{}"
```
This example will cause the player to flinch whenever they scope in/stack/out, which causes their
screen to shake as they enter the scope. If you want a more dramatic shake, you can use `repeatInterval`
and `repeatAmount` to cause more shaking. 