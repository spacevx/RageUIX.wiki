# Panels and Windows

## Panels

A panel belongs to an item and is drawn under the menu while that item is selected. Panels are driven by the mouse, so enable `mouse` on the menu. To drive a panel from the keyboard, pair it with a list and call the panel's setter from the list's `onChange`.

```lua
local hair = menu:addList({ label = "Hair colour", items = { 1, 2, 3 } })
hair:addColourPanel({ title = "Hair", colors = RageUIX.Palettes.hair })
```

Every panel accepts `visible` (`true` by default) and has `setVisible(visible)`. `RageUIX.<Panel>.new(options)` followed by `item:addPanel(panel)` does the same as `item:add<Panel>(options)`.

### Colour panel

![Colour panel](images/colour-panel.png)

```lua
local panel = item:addColourPanel({
    title = "Hair",
    colors = RageUIX.Palettes.hair,
    onChange = function(panel, index, color) end,
})
```

| Option | Meaning |
|---|---|
| `title` | Shown with the position: `Hair (12 of 64)` |
| `colors` | A list of `RageUIX.Color`, required. `RageUIX.Palettes.hair` holds the 64 hair colours |
| `index` | Initial colour, `1` by default |
| `onChange(panel, index, color)` | Called when the colour changes |

`setIndex(index)` selects a colour and fires `onChange`.

### Grid panel

![Grid panel](images/grid-panel.png)

```lua
item:addGridPanel({
    labels = { top = "Up", bottom = "Down", left = "Left", right = "Right" },
    onChange = function(panel, x, y, characterX, characterY) end,
})
```

| Option | Meaning |
|---|---|
| `x`, `y` | Initial position, from 0 to 1, `0.5` by default |
| `axis` | `"both"` (default), `"horizontal"` or `"vertical"` |
| `labels` | Texts around the grid: `top`, `bottom`, `left`, `right` |
| `onChange(panel, x, y, characterX, characterY)` | `x` and `y` go from 0 to 1, `characterX` and `characterY` from -1 to 1, the range of face features |

`setPosition(x, y)` moves the point and fires `onChange`. The horizontal and vertical grids need the `RageUI` texture dictionary, see [[Installation]].

![Horizontal grid panel](images/horizontal-grid-panel.png)

```lua
item:addGridPanel({ axis = "horizontal", labels = { left = "Narrow", right = "Wide" } })
```

### Percentage panel

![Percentage panel](images/percentage-panel.png)

```lua
item:addPercentagePanel({ header = "Opacity", value = 0.5, onChange = function(panel, value) end })
```

| Option | Meaning |
|---|---|
| `value` | From 0 to 1, `0` by default |
| `header` | `"Opacity"` by default |
| `minLabel`, `maxLabel` | `"0%"` and `"100%"` by default |
| `onChange(panel, value)` | Called when the value changes |

`setValue(value)` clamps the value and fires `onChange`.

### Statistics panel

![Statistics panel](images/statistics-panel.png)

Read only bars.

```lua
local stats = item:addStatisticsPanel({ stats = { { label = "Speed", value = 0.8 }, { label = "Braking", value = 0.3 } } })
stats:setStat(2, 0.5)
```

| Method | Effect |
|---|---|
| `addStat(label, value)` | Adds a bar, `value` from 0 to 1 |
| `setStat(index, value)` | Changes a bar |

## Windows

A window is drawn between the subtitle and the items. A menu has at most one, set with `menu:setWindow(window)` and removed with `menu:setWindow(nil)`.

### Heritage window

![Heritage window](images/heritage-window.png)

Portraits of two parents.

```lua
local parents = RageUIX.HeritageWindow.new({ mum = 0, dad = 0 })
menu:setWindow(parents)

menu:addList({
    label = "Mum",
    items = { 0, 1, 2 },
    onChange = function(_, index) parents:setParents(index - 1, parents.dad) end,
})
```

`mum` goes from 0 to 21 and `dad` from 0 to 23. `setParents(mum, dad)` changes both portraits.
