## How to Use AR Goggles

1. Place and connect the AR Controller to a computer.
2. Right-click the controller with the goggles to link them. (Multiple goggles can be linked to a single controller.)
3. Wear the goggles.

## Code Basics

The AR Controller maintains a buffer of drawable elements. Each draw function requires an `id`. If an element with that `id` already exists in the buffer, it will be overwritten.

To update the buffer and send changes to all connected goggles, use:
```lua
controller.update()
```

To clear all elements from the buffer:
```lua
controller.clear()
```

To delete a specific element by its ID:
```lua
controller.delete(id)
```

To retrieve all elements currently in the buffer:
```lua
controller.getAllElements()
```
This returns a table where each key is an element ID and each value is the element type.

## Colors

Colors should be provided as hexadecimal values in ARGB format. For example:

```lua
0xFF00FF00 -- solid green
```

The ARGB format consists of four two-digit hexadecimal values:

* **A** (Alpha): transparency — `00` is fully transparent, `FF` is fully opaque
* **R** (Red): red component (from `00` to `FF`)
* **G** (Green): green component (from `00` to `FF`)
* **B** (Blue): blue component (from `00` to `FF`)

For example, the color `0xFF00FF00` means:

* `FF` — fully opaque (alpha)
* `00` — red = 0
* `FF` — green = 255
* `00` — blue = 0

This results in a fully opaque green color.

Adjust the values to create custom colors and transparency levels.

