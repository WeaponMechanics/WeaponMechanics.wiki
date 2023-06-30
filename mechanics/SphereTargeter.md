## Sphere Targeter
The sphere targeter target a list of points that are evenly spaced on a sphere. 

| Argument | Description                                                   | Default Value |
|----------|---------------------------------------------------------------|:-------------:|
| `points` | The number of evenly spaced points, usually you want this >20 |   *Required   |
| `radius` | The radius of the circle, in blocks                           |   *Required   |

![](https://user-images.githubusercontent.com/43940682/250197044-54f1918f-aeed-4bf1-9cc2-4b2b1a33e7d1.png)

## Example 1
```yaml    
Mechanics:
  - "Particle{particle=FLAME} @Sphere{points=100, radius=2, offset=0 1 0}"
```
This example creates a sphere of fire, 1 block above the source location.
