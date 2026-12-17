# Menus

## Creating a menu

```lua
local menu = RageUIX.Menu.new({ title = "Garage", subtitle = "~b~YOUR VEHICLES", mouse = true })
local tuning = menu:createSubMenu({ subtitle = "~b~TUNING" })

menu:addButton({ label = "Tuning", rightLabel = ">>>", submenu = tuning })
menu:open()
```

A submenu inherits every option of its parent except the callbacks. `display` is merged key by key. Selecting an item with `submenu` opens it, and Back returns to the parent.

## Options

| Option | Default | Meaning |
|---|---|---|
| `title` | `""` | Text drawn on the banner |
| `subtitle` | `""` | Text of the black bar under the banner, shown in capitals with its colour codes kept |
| `x`, `y` | `0`, `0` | Offset of the menu, in pixels of a 1920×1080 screen |
| `align` | `"left"` | Horizontal anchor: `"left"`, `"center"` or `"right"` |
| `widthOffset` | `0` | Extra width added to the default 431 pixels |
| `safezone` | `true` | Keep the menu inside the game's safe zone |
| `mouse` | `false` | Show the cursor and accept clicks |
| `closable` | `true` | Whether Back works. With `false`, Back neither closes the menu nor returns to the parent |
| `pageSize` | `10` | Items shown at once |
| `display` | all `true` | Table of `banner`, `subtitle`, `background`, `navigation`, `instructionalButtons`, `pageCounter` |
| `bannerDictionary`, `bannerTexture` | `commonmenu`, `interaction_bgd` | Banner sprite |
| `bannerColor` | none | A plain `RageUIX.Color` banner instead of the sprite |
| `bannerTint` | none | Colour applied to the banner sprite |
| `glare` | `false` | The animated glare of GTA Online menus |
| `onOpen(menu)` | none | Called when the menu starts being shown |
| `onClose(menu)` | none | Called when the menu stops being shown |
| `onIndexChange(menu, index)` | none | Called when the selected item changes |

`onOpen` and `onClose` fire each time the menu is opened, closed, left for a submenu, or returned to.

## Opening and navigation

| Method | Effect |
|---|---|
| `menu:open()` | Shows the menu. Only one menu is shown at a time |
| `menu:close()` | Closes the menu if it is the one shown |
| `menu:toggle()` | Opens or closes |
| `menu:isOpen()` | Whether this menu is the one shown |
| `menu:navigate(other)` | Shows `other` at the end of the frame |
| `menu:back()` | Returns to the parent, or closes a root menu |
| `menu:goUp()`, `menu:goDown()` | Moves the selection, skipping separators |
| `menu:select(index)` | Selects an item and fires `onIndexChange` and the item's `onFocus` |
| `menu:currentItem()` | The selected item |
| `menu:refreshIndex()` | Back to the first item |
| `RageUIX.currentMenu()` | The menu shown, or `nil` |
| `RageUIX.closeAll()` | Closes the menu shown and resets it and its parents to their first item |

## Content

| Method | Effect |
|---|---|
| `menu:add<Item>(options)` | Adds an item and returns it, see [[Items]] |
| `menu:add(item)` | Adds an item created with `RageUIX.<Item>.new(options)` |
| `menu:remove(item)` | Removes an item, returns whether it was found |
| `menu:clear()` | Removes every item |
| `menu:setWindow(window)` | Sets or removes the window drawn above the items, see [[Panels and Windows]] |
| `menu:addPart(part, position)`, `menu:removePart(part)` | Adds or removes a section of the menu, see [[Extending]] |

## Appearance

Every setter returns the menu, so calls can be chained.

| Method | Effect |
|---|---|
| `setTitle(title)`, `setSubtitle(subtitle)` | Banner and subtitle text |
| `setPageCounter(text)` | Replaces the `2 / 10` counter, `nil` restores it |
| `setPosition(x, y)`, `setAlign(align)`, `setWidthOffset(offset)` | Position and width |
| `setPageSize(size)` | Items shown at once |
| `setBannerSprite(dictionary, texture)`, `setBannerColor(color)`, `setBannerTint(color)` | Banner |
| `setDisplay(key, enabled)` | One of the `display` keys |
| `setMouse(enabled)`, `toggleMouse()` | Mouse support |

## Instructional buttons

The bar at the bottom right shows Select and Back by default. Add your own with a control id:

```lua
local hint = menu:addInstructionalButton(RageUIX.InstructionalButtons.control(22), "Jump")
menu:removeInstructionalButton(hint)
```

## Position on screen

Sizes and offsets are pixels of a 1920×1080 screen at 16:9. RageUIX places them the way the game places its own HUD: the menu keeps its proportions on any aspect ratio (narrower on 21:9, wider on 4:3, never stretched), stays in the central 16:9 area of super wide screens, and sits on the edge of the safe zone that `align` selects. Mouse hit testing follows the same layout.

```lua
local menu = RageUIX.Menu.new({ title = "Radio", align = "right", x = -20 })
```
