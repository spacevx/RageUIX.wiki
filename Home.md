# RageUIX

Native GTA V menus for the [LS:MP](https://lsmp.gg) platform.

![Shop menu](images/home.png)

```lua
local menu = RageUIX.Menu.new({ title = "Shop", subtitle = "~b~WELCOME" })

menu:addButton({
    label = "Buy a pistol",
    rightLabel = "$500",
    onSelect = function(item)
        lsmp.callServer("shop:buy", "pistol")
    end,
})

lsmp.registerCommand("shop", {}, function() menu:toggle() end)
```

## Pages

| Page | What it covers |
|---|---|
| [[Installation]] | Load RageUIX from another resource (or ship/include it directly in your codebase) |
| [[Menus]] | Creating menus and submenus, every option and method, position on screen |
| [[Items]] | Buttons, checkboxes, lists, sliders, progress bars, separators and badges |
| [[Panels and Windows]] | Colour, grid, percentage and statistics panels, the heritage window |
| [[Themes]] | Changing the look of a menu, the example themes, making your own with animations |
| [[Callbacks]] | How callbacks run, waiting, errors and order |
| [[Draw Cache]] | When a menu is drawn again, and when you must ask for it |
| [[Extending]] | Your own items, panels, menu sections and menu classes |

## Showcase

The repository ships a demo resource in `demo/` that uses every item, panel and window. Once it runs, type `/rageuix` in the F8 console.
