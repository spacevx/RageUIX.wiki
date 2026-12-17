# Extending

Everything in RageUIX is a class, and the library's own items, panels and menu sections use nothing your resource can't use too.

## Class tree

```
Element                         height(), render(context), invalidate()
├─ Item                         label, description, badges, select and focus
│  ├─ Button, Checkbox, Separator, Progress
│  └─ Stepper                   left and right: step(context, direction)
│     ├─ List
│     ├─ Slider → SliderProgress
│     └─ HeritageSlider
├─ Panel                        under the menu, while its item is selected
│  └─ ColourPanel, GridPanel, PercentagePanel, StatisticsPanel
├─ Window                       above the items: HeritageWindow
└─ Part                         a section of the menu: shown(menu), render(context, menu)
   └─ Banner, SubtitleBar, ItemList, Navigation, Description, PanelList
```

## Helpers

| Helper | What it does |
|---|---|
| `RageUIX.class(name, parent, ...)` | Creates a class. `Class.new(...)` calls `self:init(...)`, and an `init` calls its parent's with `Parent.init(self, ...)`. The extra arguments are mixins, tables of methods copied into the class |
| `RageUIX.is(object, Class)` | Whether `object` is a `Class` or a subclass of it |
| `RageUIX.properties(Class, { "price" })` | Generates `setPrice(value)`, which stores the value and draws the menu again when it changes |
| `RageUIX.valued(field, setter)` | Mixin for a value the player changes. The setter runs `self:normalize(value)` (return `nil` to refuse), stores the value, draws the menu again and calls `onChange(self, self:changeArguments(value))` |
| `RageUIX.register("item", Class)` | Adds `menu:add<Name>(options)`. With `"panel"`, adds `item:add<Name>(options)` |
| `RageUIX.invalidate()` | Draws the open menu again, see [[Draw Cache]] |

Methods of the parent and of the mixins are copied into a class when it is created, so an inherited call costs a single lookup. To patch a method at run time, patch the class you use rather than its parent.

## Drawing with the context

Items, panels and parts draw through the `context` they receive. Coordinates are pixels of a 1920×1080 screen, relative to the current position in the menu. Drawing this way keeps your element in the [[Draw Cache]] and in the right place on every screen.

| Member | Use |
|---|---|
| `context.width` | Width of the menu, `431 + widthOffset` |
| `context.offset` | The menu's `widthOffset`, to move right aligned content |
| `context:rect(x, y, width, height, color)` | A rectangle |
| `context:sprite(dictionary, texture, x, y, width, height, color)` | A texture, `color` optional |
| `context:text(text, x, y, style, wrap)` | Text with a `RageUIX.Styles` entry, `wrap` optional |
| `context:advance(height)` | Moves down, for parts |
| `context:hovered(x, y, width, height)` | Whether the cursor is over an area |
| `context:clicked()` | Whether the mouse was clicked this frame |
| `context.controls.<name>.active` | Whether a control fired this frame (`select`, `left`, `right`…) |
| `context.audio:play(name)` | Plays a menu sound |
| `context.menu` | The menu being drawn |

## A custom item

```lua
local PriceItem = RageUIX.class("PriceItem", RageUIX.Item)
RageUIX.properties(PriceItem, { "price" })
RageUIX.register("item", PriceItem)

function PriceItem:init(options)
    RageUIX.Item.init(self, options)
    self.price = options.price or 0
end

function PriceItem:drawContent(context, selected)
    local x = RageUIX.Item.layout.rightX + context.offset
    context:text("~g~$" .. self.price, x, RageUIX.Item.layout.rightY, self:rightStyle(selected))
end

local pistol = menu:addPriceItem({ label = "Pistol", price = 500 })
pistol:setPrice(450)
```

Override these hooks rather than `render`. To pick colours of your own, `self:darkContent(selected)` tells whether the row needs dark content, which `labelStyle` and `rightStyle` already follow.

| Hook | Called |
|---|---|
| `drawContent(context, selected)` | To draw what is specific to the item, after its background, label and badges |
| `handle(context, hovered)` | Every frame while the item is selected and enabled, to react to input |
| `activate(context)` | When the item is selected with Enter or a click |
| `selectable()` | To know whether navigation stops on the item |
| `height()` | To know the height of the row |

A `Stepper` only implements `step(context, direction)`, called with `-1` or `1`. Its class fields `arrows`, `leftControl` and `rightControl` choose the arrows and the controls.

## A custom panel

```lua
local NotePanel = RageUIX.class("NotePanel", RageUIX.Panel)
RageUIX.properties(NotePanel, { "text" })
RageUIX.register("panel", NotePanel)

function NotePanel:init(options)
    RageUIX.Panel.init(self, options)
    self.text = options and options.text or ""
end

function NotePanel:height()
    return 40 + RageUIX.Panel.top()
end

function NotePanel:render(context)
    self:drawBackground(context, 40)
    context:text(self.text, 8, RageUIX.Panel.top() + 8, RageUIX.Styles.panelLeft)
end

item:addNotePanel({ text = "Bulletproof tyres" })
```

## A menu section

A menu is a list of parts drawn from top to bottom: `menu.parts` is `{ banner, subtitle, ItemList, navigation, description, PanelList }`. A part reads what it shows from the menu, and moves down past itself.

```lua
local Footer = RageUIX.class("Footer", RageUIX.Part)

function Footer:init(text)
    self.text = text
end

function Footer:render(context, menu)
    context:rect(0, 0, context.width, 30, RageUIX.Colors.Black)
    context:text(("%s (%d)"):format(self.text, #menu.items), 8, 3, RageUIX.Styles.label)
    context:advance(30)
end

menu:addPart(Footer.new("Shop"), 4)   -- after the items, before the navigation arrows
```

`shown(menu)` decides whether the part is drawn, `true` by default.

## A menu class

```lua
local ShopMenu = RageUIX.class("ShopMenu", RageUIX.Menu)

function ShopMenu:init(options)
    RageUIX.Menu.init(self, options)
    self.cart = {}
end

local shop = ShopMenu.new({ title = "Shop" })
local weapons = shop:createSubMenu({ subtitle = "~b~WEAPONS" })   -- also a ShopMenu
```

## Rules

Draw only through the context, `RageUIX.Draw`, `RageUIX.Text` or `RageUIX.Scaleform`, or the draw cache will not replay it. Every setter of your own must draw the menu again: generate it with `RageUIX.properties` or `RageUIX.valued`, or call `RageUIX.invalidate()`. Never give a field the name of a method, since the field would hide it.
