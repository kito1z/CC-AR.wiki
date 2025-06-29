## Line

Draws a line between two points.

```lua
drawLine3D(String id, number color, number ax, number ay, number az, number bx, number by, number bz)
```

* **id** – element ID.
* **color** – [color](https://github.com/kito1z/CC-AR/wiki#colors) of the line.
* **ax, ay, az** – coordinates of the start point.
* **bx, by, bz** – coordinates of the end point.

## Item

Draws a static item model in the world.

```lua
drawItemIcon3D(String id, number x, number y, number z, number xRot, number yRot, number size, String item)
```

* **id** – element ID.
* **x, y, z** – coordinates of the item's center.
* **xRot** – pitch (rotation around the X axis).
* **yRot** – yaw (rotation around the Y axis).
* **size** – scale of the item model.
* **item** – Minecraft item ID, for example: `"minecraft:apple"`

## Text

Draws text in the world.

```lua
drawText3D(String id, int color, number x, number y, number z, number xRot, number yRot, number size, String text, boolean centered)
```

* **id** – element ID.
* **color** – text [color](https://github.com/kito1z/CC-AR/wiki#colors).
* **x, y, z** – coordinates of the text.
* **xRot** – pitch (rotation around the X axis).
* **yRot** – yaw (rotation around the Y axis).
* **size** – scale of the text.
* **text** – label content.
* **centered** - whether the text should be centered.
