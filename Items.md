# Items

Each item type has a menu method that creates it, adds it and returns it:

```lua
local armour = menu:addCheckbox({ label = "Armour", checked = true })
armour:setChecked(false)
```

`RageUIX.Checkbox.new(options)` followed by `menu:add(item)` does the same.

## Common options

Every item accepts these options.

| Option | Default | Meaning |
|---|---|---|
| `label` | `""` | Text on the left |
| `description` | none | Text shown under the menu while the item is selected |
| `rightLabel` | none | Text on the right |
| `enabled` | `true` | A disabled item shows a lock and plays the error sound |
| `leftBadge`, `rightBadge` | none | Icons, see [Badges](#badges) |
| `submenu` | none | Menu opened when the item is selected |
| `backgroundColor` | none | Background of the row |
| `highlightColor` | none | Plain colour instead of the white highlight of the selected row |
| `onSelect(item)` | none | Called when the item is selected with Enter or a click |
| `onFocus(item)` | none | Called when the item becomes the selected one |

## Common methods

| Method | Effect |
|---|---|
| `setLabel(label)` | Text on the left |
| `setDescription(text)` | Description, `nil` removes it |
| `setRightLabel(text)` | Text on the right, `nil` removes it |
| `setEnabled(enabled)` | Enables or disables the item |
| `setBadges(left, right)` | Both badges |
| `setBackgroundColor(color)`, `setHighlightColor(color)` | Colours of the row, `nil` removes them |
| `add<Panel>(options)`, `addPanel(panel)` | Panels, see [[Panels and Windows]] |

Setters return the item, so calls can be chained.

## Colours

![Coloured items](images/colors.png)

```lua
local purple = RageUIX.Color.new(93, 63, 211)
local lilac = RageUIX.Color.new(180, 160, 255)
local yellow = RageUIX.Color.new(240, 200, 50)

menu:addButton({ label = "Colored button", backgroundColor = purple, highlightColor = lilac })
menu:addList({ label = "Fruit", items = { "Banana", "Lemon" }, backgroundColor = yellow })
```

Text, arrows, badges and check boxes turn dark on a light colour and stay white on a dark one. The limit is `RageUIX.Settings.items.base.darkTextLuminance`, `150` out of `255`. Without `highlightColor`, the selected row keeps the white highlight.

## Button

![Centered button](images/buttons.png)

```lua
menu:addButton({ label = "Start the mission", centered = true })
```

| Option | Meaning |
|---|---|
| `centered` | Draws the label in the middle of the row |

## Checkbox

![Checkbox](images/checkbox.png)

```lua
menu:addCheckbox({ label = "Armour", checked = false, onChange = function(item, checked) end })
```

| Option | Meaning |
|---|---|
| `checked` | Initial state, `false` by default |
| `style` | `"tick"` (default) or `"cross"` |
| `onChange(item, checked)` | Called when the box is ticked or unticked |

`setChecked(checked)` changes the state and fires `onChange`.

## List

![List](images/list.png)

```lua
menu:addList({
    label = "Colour",
    items = { "Red", "Blue", { label = "Matte black", id = 12 } },
    onChange = function(item, index, value) end,
})
```

| Option | Meaning |
|---|---|
| `items` | Values shown as text, or tables with a `label` or `name` field |
| `index` | Initial position, `1` by default |
| `submenus` | One menu per position, opened when the item is selected |
| `onChange(item, index, value)` | Called when the player moves left or right |

| Method | Effect |
|---|---|
| `setIndex(index)` | Moves to a position and fires `onChange`. An index without an item is refused |
| `setItems(items, index)` | Replaces the values |
| `value()`, `valueText()` | The current value and its text |

## Slider

![Slider](images/slider.png)

```lua
menu:addSlider({ label = "Volume", value = 5, max = 10, divider = true })
```

| Option | Meaning |
|---|---|
| `value` | From 1 to `max`, `1` by default |
| `max` | `10` by default |
| `divider` | Draws a mark in the middle of the bar |
| `onChange(item, value)` | Called when the value changes |

`setValue(value)` clamps the value and fires `onChange`.

`addSliderProgress` is a slider drawn as a filled bar. It also takes `progressColor` and `trackColor`.

![Slider progress](images/slider-progress.png)

```lua
menu:addSliderProgress({ label = "Volume", value = 5, max = 10 })
```

## Progress

![Progress](images/progress.png)

A bar the player fills with left, right or a click.

```lua
menu:addProgress({ label = "Progress", value = 4, max = 10, counter = true })
```

| Option | Meaning |
|---|---|
| `value` | From 0 to `max`, `0` by default |
| `max` | `10` by default |
| `counter` | Shows `4/10` instead of `4` |
| `onChange(item, value)` | Called when the value changes |

`setValue(value)` clamps the value and fires `onChange`.

## Heritage slider

![Heritage slider](images/heritage-slider.png)

A slider from 0 to 10 in steps of 0.1.

```lua
menu:addHeritageSlider({ label = "Resemblance", value = 5, onChange = function(item, percent, value) end })
```

| Option | Meaning |
|---|---|
| `value` | From 0 to 10, `5` by default |
| `onChange(item, percent, value)` | `percent` goes from 0 to 1, `value` from 0 to 10 |

`setValue(value)` rounds to one decimal and fires `onChange`. `value()` and `percent()` read it back.

## Separator

![Separator](images/separator.png)

A title row that navigation skips.

```lua
menu:addSeparator("Weapons")
menu:addSeparator({ label = "Weapons" })
```

## Badges

![Crown badge](images/badges.png)

Badges are icons drawn on the left or the right of an item.

```lua
menu:addButton({ label = "VIP", rightBadge = RageUIX.Badge.Crown })
```

| Group | Badges |
|---|---|
| Shop | `Ammo`, `Armour`, `Barber`, `Clothes`, `Bike`, `Car`, `Gun`, `Heart`, `Makeup`, `Mask`, `Tattoo`, `Star`, `Lock`, `Tick` |
| Characters | `Franklin`, `Michael`, `Trevor` |
| Online | `Alert`, `Crown`, `RP`, `BronzeMedal`, `SilverMedal`, `GoldMedal` |
| Inventory | `Boat`, `Heli`, `Plane`, `BoatPickup`, `Card`, `Key`, `Cash`, `Package`, `Coke`, `Heroin`, `Meth`, `Weed` |
| Crews | `LSPD`, `Vagos`, `Bikers` |
| Casino awards | `Badbeat`, `CashingOut`, `FullHouse`, `HighRoller`, `HouseKeeping`, `LooseCheng`, `LuckyLucky`, `PlayToWin`, `StraightFlush`, `StrongArmTactics`, `TopPair` |

Any texture can be a badge:

```lua
local badge = RageUIX.Badge.new(texture, selectedTexture, tinted, dictionary)
```

`selectedTexture` is used while the row is selected. `tinted` draws the badge black on the selected row. `dictionary` is `commonmenu` by default.
