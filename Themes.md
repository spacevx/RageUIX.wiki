# Themes

A theme changes the whole look of a menu colours, fonts, spacing, and animated layers drawn behind the text.

![Example themes](images/themes.png)

> **The themes that ship with RageUIX are examples.** They are there to show how far the theme API can go, not to be a finished collection. Use them as they are if you like them, read them to learn, or better, [make your own](#your-own-theme). Each one is a single file in [`src/themes/`](https://github.com/spacevx/RageUIX/tree/main/src/themes).

## Using a theme

```lua
local menu = RageUIX.Menu.new({ title = "Garage", theme = "synthwave" })

menu:setTheme("inferno")
```

The default is `native`, the look of the game. A submenu created with `createSubMenu` inherits the theme of its parent, but `setTheme` only changes the menu it is called on. Please define your theme before you create the menu.

A theme never replaces what a menu chose for itself its own banner (`bannerTexture`, `bannerColor`, `bannerTint`) and the `backgroundColor` and `highlightColor` of an item are kept. While a coloured item is selected without a `highlightColor`, it shows the highlight of the theme.

`RageUIX.Theme.names()` returns every theme, `native` first.

## Example themes

| Name | What it shows |
|---|---|
| `flat` | A clean look with few effects: rows as cards, a left aligned title, a highlight that unfolds |
| `synthwave` | A scene built from several layers, a frame around the menu |
| `matrix` | Scrolling textures, a condensed font, dark text on a bright highlight |
| `sakura` | A light theme, falling and rotating particles |
| `inferno` | Layers of flames over each other, an animated highlight |
| `abyss` | Moving water, a highlight that fills up |
| `frost` | A light theme, an animation when the menu opens |
| `royale` | Patterns and reflections |
| `comic` | Thick outlines, a bounce effect, large gaps between the rows |
| `blueprint` | Rotating sprites, an outline that draws itself |
| `cosmos` | Slow layers at different speeds, an event from time to time |

## Your own theme

`RageUIX.Theme.define(name, palette)` builds a theme from a few colours:

```lua
local Color = RageUIX.Color

RageUIX.Theme.define("mint", {
    body = Color.new(14, 24, 22),
    header = Color.new(20, 36, 32),
    card = Color.new(24, 42, 38),
    highlight = Color.new(36, 92, 78),
    text = Color.new(170, 205, 194),
    strong = Color.new(255, 255, 255),
    disabled = Color.new(84, 110, 102),
    accent = Color.new(80, 230, 180),
    track = Color.new(40, 66, 58),
})

local menu = RageUIX.Menu.new({ title = "Shop", theme = "mint" })
```

| Field | Default | Meaning |
|---|---|---|
| `body` | required | Background of the items, the description and the panels |
| `header` | required | Background of the subtitle bar |
| `highlight` | required | Colour of the selected row. Its brightness decides between light and dark content |
| `text` | required | Text |
| `disabled` | required | Text of disabled items |
| `accent` | required | Sliders and progress bars |
| `track` | required | Background of the sliders and progress bars |
| `card` | none | Background of each row. A light theme needs a light `card`, so that badges and arrows turn dark |
| `strong` | `text` | Text of the selected row, title |
| `ink` | black | Text on a light row |
| `heading` | `strong` | Text of the subtitle bar |
| `font`, `scale` | `0`, `0.33` | Font and size of the labels |
| `title` | none | Changes to `RageUIX.Styles.title`: `font`, `scale`, `color`, `align`, `shadow`, `outline` |
| `titleX`, `titleY` | `215`, `20` | Position of the title on the banner |
| `base` | none | Changes to `RageUIX.Settings.items.base`: `height`, `gap`, `inset`, `paddingTop`, `paddingBottom`, `textX`, `textY`... |
| `paint` | none | Animated layers, see below |

`height` includes `gap`: with `height = 42` and `gap = 4`, a row is 38 pixels high.

These themes ignore the colour codes of the subtitle (`~b~`), and use `heading` instead.

## Animated layers

`paint` is a table of functions, called on every frame while the menu is shown:

| Layer | Drawn |
|---|---|
| `banner` | Instead of the default banner, under the title |
| `background` | Over the background of the items, under the rows |
| `highlight` | Instead of the highlight of the selected row |
| `frame` | Over the menu, from the banner to the navigation arrows |

Each one receives `(x, y, width, height, now, age)`:

* `x`, `y`, `width`, `height`: the area to draw in, in pixels of a 1920×1080 screen.
* `now`: the current time in milliseconds, for loops.
* `age`: milliseconds since the row was selected for `highlight`, since the menu was shown for the others. Use it for animations that play once.

```lua
local Color, Paint = RageUIX.Color, RageUIX.Paint
local mint, dark = Color.new(80, 230, 180), Color.new(10, 60, 50)

RageUIX.Theme.define("mint", {
    -- the colours above, then:
    paint = {
        banner = function(x, y, w, h, now, age)
            Paint.rect(x, y, w, h, dark)
            Paint.tile("stripes", x, y, w, h, now % 4000 / 4000, 0, w / 96, h / 96, mint, 0.15)
        end,
        highlight = function(x, y, w, h, now, age)
            Paint.rect(x, y, w, h, dark)
            Paint.sprite("fade", x, y, w * Paint.ease(age, 250), h, mint, 0.6)
        end,
    },
})
```

The game always draws text above rectangles and textures, so a layer never hides a label. Nothing cuts what you draw outside the area, except with `Paint.tile` and `Paint.shine`.

### Drawing

`alpha` goes from 0 to 1 and is optional.

| Function | Draws |
|---|---|
| `Paint.rect(x, y, width, height, color, alpha)` | A rectangle |
| `Paint.border(x, y, width, height, thickness, color, alpha)` | An outline, inside the area |
| `Paint.sprite(texture, x, y, width, height, color, alpha, heading)` | A texture, `heading` in degrees |
| `Paint.tile(texture, x, y, width, height, u, v, du, dv, color, alpha)` | A repeated texture. `u`, `v` is where it starts: change them to scroll. `du`, `dv` is how many times it repeats |
| `Paint.shine(x, y, width, height, size, progress, color, alpha)` | A reflection that crosses the area while `progress` goes from 0 to 1 |

### Timing

| Function | Returns |
|---|---|
| `Paint.loop(now, period, offset)` | From 0 to 1, then again from 0 |
| `Paint.pulse(now, period, offset)` | From 0 to 1 and back |
| `Paint.ease(age, duration)` | From 0 to 1, slowing down, then stays at 1 |
| `Paint.bounce(age, duration)` | The same, going a little past 1 before it settles |
| `Paint.seed(index)` | A number from 0 to 1, always the same for an index, to spread particles |

### Textures

`Paint` draws the textures of `stream/rageuix_themes.ytd`. They are white, so that `color` tints them, unless noted.

| Use | Textures |
|---|---|
| Light and gradients | `glow`, `fade` (left to right), `fall` (top to bottom), `sweep`, `sparkle`, `rays` |
| Patterns to repeat | `stripes`, `grid`, `halftone`, `deco`, `scanlines`, `glyphs`, `stars`, `caustics`, `marble`, `smoke` |
| Strips to scroll sideways | `flames`, `wave`, `ridge`, `frost`, `icicles` |
| Shapes | `petal`, `snowflake`, `bubble`, `gear`, `floor`, `burst` |
| With their own colours | `sun`, `branch`, `nebula`, `planet`, `pow` |

For your own textures, stream a `.ytd` in your resource and use `RageUIX.Draw.sprite(dictionary, texture, x, y, width, height, color, heading)` or `RageUIX.Draw.tile(dictionary, texture, x, y, width, height, u1, v1, u2, v2, color)`.

## Full control

`define` only fills a table for you. A theme can also be written by hand, with any value of `RageUIX.Settings` and `RageUIX.Styles`:

```lua
RageUIX.Themes.crimson = {
    settings = {
        colors = { sliderThumb = RageUIX.Color.new(200, 40, 40) },
        subtitle = { color = RageUIX.Color.new(70, 0, 10) },
    },
    styles = { title = { font = 7, scale = 1 } },
}
```

The values are applied while a menu with this theme is shown, and put back when it closes.
