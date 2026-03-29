## Anchors

Sets anchor point for element.
```lua
setAnchor(String element, number x, number y)
```
* **element** - element id.
* **x, y** - anchor coordinates, where (0,0) is top-left and (1,1) is bottom-right.

## Line

Draws a line on the screen.

```lua
drawLine2D(String id, number color, number thickness, number x, number y, number bx, number by)
```

* **id** – element ID.
* **color** – [color](https://github.com/kito1z/CC-AR/wiki#colors) of the line.
* **thickness** - thickness of the line.
* **x, y** – start position of the line (from the top-left corner of the screen).
* **bx, by** – coordinates of the line's end point.

## Item

Draws an item on the screen.

```lua
drawItemIcon2D(String id, number x, number y, String item)
```

* **id** – element ID.
* **x, y** – position of the item icon (from the top-left corner of the screen).
* **item** – Minecraft item ID, for example: `"minecraft:apple"`

## Text

draws text on the screen.

```lua
drawText2D(String id, number color, number x, number y, String text, boolean centered)
```

* **id** – element ID.
* **color** – [color](https://github.com/kito1z/CC-AR/wiki#colors) of the text.
* **x, y** – position of the text (from the top-left corner of the screen).
* **text** - label content.
* **centered** - whether the text should be centered.

## Rect

draws colored rect on the screen.

```lua
drawRect2D(String id, number color, number x1, number y1, number x2, number y2)
```

* **id** – element ID.
* **color** – [color](https://github.com/kito1z/CC-AR/wiki#colors) of the rect.
* **x1, y1** - start coordinates of the rect.
* **x2, y2** - end coordinates of the rect.