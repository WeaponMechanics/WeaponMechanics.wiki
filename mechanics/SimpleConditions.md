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
