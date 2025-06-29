## Line

**!!! DIAGONAL LINES NOT SUPPORTED !!!**

Draws a horizontal line on the screen.

```lua
drawHorizontalLine2D(String id, number color, number x, number y, number targetX)
```

Draws a vertical line on the screen.

```lua
drawVerticalLine2D(String id, number color, number x, number y, number targetY)
```

* **id** – element ID.
* **color** – color of the line.
* **x, y** – start position of the line (from the top-left corner of the screen).
* **targetX, targetY** – coordinates of the line's end point.

## Item

Draws an item on the screen.

```lua
drawItemIcon2D(String id, number x, number y, String item)
```

* **id** – element ID.
* **x, y** – position of the item icon (from the top-left corner of the screen).
* **item** – Minecraft item ID, for example: `"minecraft:apple"`

## Text

draws text on screen.

```lua
drawText2D(String id, number color, number x, number y, String text, boolean centered)
```

* **id** – element ID.
* **color** – color of the text.
* **x, y** – position of the text (from the top-left corner of the screen).
* **text** - label content.
* **centered** - is text should be centered.

## Rect

draws colored box on screen.

```lua
drawRect2D(String id, number color, number x1, number y1, number x2, number y2)
```

* **id** – element ID.
* **color** – color of the text.
* **x1, y1** - start rect coordinates.
* **x2, y2** - end rect coordinates.