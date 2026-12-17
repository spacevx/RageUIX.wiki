# Callbacks

Every callback (`onSelect`, `onChange`, `onFocus`, `onOpen`, `onClose`, `onIndexChange` and the panel callbacks) runs in its own LS:MP thread, started right away. The code before its first wait runs during the frame that triggered it.

## Waiting

```lua
menu:addButton({
    label = "Buy",
    onSelect = function(item)
        item:setRightLabel("...")
        local ok = lsmp.callServer("shop:buy", "pistol")
        item:setRightLabel(ok and "Bought" or "Refused")
    end,
})
```

A callback that waits finishes after the frame. Change the menu from there with setters, so that it is drawn again (see [[Draw Cache]]).

## Order of the callbacks

| Action | Callbacks, in order |
|---|---|
| Enter or click on an item | `onSelect`, then the submenu opens if the item has one |
| Enter or click on a checkbox | `onChange`, then `onSelect` |
| Left or right on a list, slider, progress or heritage slider | `onChange` |
| A new item becomes selected | `menu.onIndexChange`, then `item.onFocus` |
| A submenu opens | `parent.onClose`, then `submenu.onOpen` |
| Back from a submenu | `submenu.onClose`, then `parent.onOpen` |

A setter fires the same `onChange` as the player would, so a value set from code also reaches your callback. A setter given the current value does nothing.
