# Draw Cache

An open menu draws itself once, records what it drew, and replays the recording every frame while nothing changes. An idle menu costs about half as much as a menu drawn in full.

The animated layers of a [theme](Themes) are the exception: they are drawn on every frame, over the recording of the rest.

## When a menu is drawn again

RageUIX draws the menu again by itself after any of these.

| Cause | Examples |
|---|---|
| Player input | A menu control, a click, the mouse button held, the cursor moving |
| A setter that changes a value | `setLabel`, `setChecked`, `setIndex`, `setValue`, `setItems`, `setStat`, `setParents`, `setVisible`, every `menu:set*` |
| A change of content | `add`, `remove`, `clear`, `addPanel`, `addStat`, `select`, `setWindow`, `addPart` |
| A change of menu | Opening, closing, entering or leaving a submenu |
| A change of screen | Resolution, aspect ratio or safe zone |

## When you must ask for it
After writing a field directly, or changing `RageUIX.Settings`, `RageUIX.Styles`, a `RageUIX.Color` or a badge, call `RageUIX.invalidate()`. `menu:invalidate()` does the same. Without it the change only shows at the next input.

```lua
item:setRightLabel(("%d $"):format(price))   -- drawn again by the setter

item.label = "Done"                           -- a field written directly
RageUIX.invalidate()                          -- so ask for it
```
