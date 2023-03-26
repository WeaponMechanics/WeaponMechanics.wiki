## Reloading Condition

The Reloading Condition checks to see if the given entity is reloading their
weapon.

```yaml
Mechanics:
  - "Message{message=You are reloading} ?Reloading{}"
  - "Message{message=You are not reloading} ?Reloading{inverted=true}"
```

This example tells the source entity whether they are reloading a weapon.

## Scoping Condition

The Scoping Condition makes sure that the target entity is a player, and
that they are scoping (zooming in with their weapon).

```yaml
Mechanics:
  - "Message{message=You are scoping} ?Scoping{}"
  - "Message{message=You are not scoping} ?Scoping{inverted=true}"
```

This example tells the source entity whether they are scoping.

## Sneaking Condition

The Sneaking Condition makes sure that the target entity is a player, and
that they are sneaking (pressing the `shift` key).

```yaml
Mechanics:
  - "Message{message=You are sneaking} ?Sneaking{}"
  - "Message{message=You are not sneaking} ?Sneaking{inverted=true}"
```

This example tells the source player whether they are sneaking.

## Gliding Condition

The Gliding Condition makes sure that the target entity is gliding (for example using `elytra`).

```yaml
Mechanics:
  - "Message{message=You are gliding} ?Gliding{}"
  - "Message{message=You are not gliding} ?Gliding{inverted=true}"
```

This example tells the source entity whether they are gliding.

## Riding Condition

The Riding Condition makes sure that the target entity is riding (inside vehicle).

```yaml
Mechanics:
  - "Message{message=You are riding} ?Riding{}"
  - "Message{message=You are not riding} ?Riding{inverted=true}"
```

This example tells the source entity whether they are riding.

## Sprinting Condition

The Sprinting Condition makes sure that the target player is sprinting.

```yaml
Mechanics:
  - "Message{message=You are sprinting} ?Sprinting{}"
  - "Message{message=You are not sprinting} ?Sprinting{inverted=true}"
```

This example tells the source entity whether they are sprinting.

## Dual Wielding Condition

The Dual Wielding Condition makes sure that the target player is dual wielding (holding item in both hands).

```yaml
Mechanics:
  - "Message{message=You are dual wielding} ?DualWielding{}"
  - "Message{message=You are not dual wielding} ?DualWielding{inverted=true}"
```

This example tells the source entity whether they are dual wielding.

## In Midair Condition

The In Midair Condition makes sure that the target player is in midair.

```yaml
Mechanics:
  - "Message{message=You are in midair} ?InMidair{}"
  - "Message{message=You are not in midair} ?InMidair{inverted=true}"
```

This example tells the source entity whether they are in midair.

## Right-Clicking Condition

The Right-Clicking Condition makes sure that the target player is right-clicking (has right-clicked once withing 200
milliseconds).

```yaml
Mechanics:
  - "Message{message=You are right-clicking} ?RightClicking{}"
  - "Message{message=You are not right-clicking} ?RightClicking{inverted=true}"
```

This example tells the source entity whether they are right-clicking.

## Standing Condition

The Standing Condition makes sure that the target player is standing (at least 3 ticks at same location and not
swimming).

```yaml
Mechanics:
  - "Message{message=You are standing} ?Standing{}"
  - "Message{message=You are not standing} ?Standing{inverted=true}"
```

This example tells the source player whether they are standing.

## Swimming Condition

The Swimming Condition makes sure that the target player is swimming (either 1.13 swimming mode is activated, or head is
underwater).

```yaml
Mechanics:
  - "Message{message=You are swimming} ?Swimming{}"
  - "Message{message=You are not swimming} ?Swimming{inverted=true}"
```

This example tells the source player whether they are swimming.

## Walking Condition

The Walking Condition makes sure that the target player is walking (not standing, in midair, or swimming).

```yaml
Mechanics:
  - "Message{message=You are walking} ?Walking{}"
  - "Message{message=You are not walking} ?Walking{inverted=true}"
```

This example tells the source player whether they are walking. 
