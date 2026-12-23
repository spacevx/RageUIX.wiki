# Installation

RageUIX can be used in two ways. Both run the library inside your resource's own Lua state, so menus, inheritance and callbacks behave the same.

| | As a dependency | Embedded copy |
|---|---|---|
| Where the code lives | The `rageuix` resource, installed once on the server | A copy of `src/` inside your resource |
| Updating | Update `rageuix`, every resource follows | Update each copy |
| Best for | Servers that run several resources with menus | A resource you distribute on its own |

## As a dependency

Put the `rageuix` folder in your server's `resources/` folder. It runs nothing by itself: it exports its files to the resources that depend on it, and streams two texture dictionaries: one the game lacks, one for the [[Themes]].

Declare the dependency and load the library before your own scripts:

```json
{
    "title": "My shop",
    "dependencies": "rageuix",
    "client_scripts": ["@rageuix/src/init.lua", "client/main.lua"]
}
```

`RageUIX` is then a global of your resource. You can also load it from code, which returns the same table:

```lua
local RageUIX = require("@rageuix/src/init")
```

A resource that does not declare the dependency cannot load the files: `require` fails with `resource 'x' does not depend on 'rageuix'`.

## Embedded copy

Copy `src/` into your resource (here as `rageuix/`) and the files of `stream/` into your own `stream/` folder. The library files must be packaged with `files`, so that `init.lua` can load them:

```json
{
    "title": "My shop",
    "files": ["rageuix/**/*.lua"],
    "client_scripts": ["rageuix/init.lua", "client/main.lua"]
}
```

`stream/RageUI.ytd` is only needed by the horizontal and vertical grid panels, and `stream/rageuix_themes.ytd` by the example themes and `RageUIX.Paint`. With the `native` theme only, you can leave the second one out.

## Good to know

Each resource that uses RageUIX has its own instance. Two resources can therefore show a menu at the same time, and one cannot close the other's menu.
