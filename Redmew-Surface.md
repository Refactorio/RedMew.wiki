## Redmew Surface

`redmew_surface` (hereafter RS) itself does all the work, and there are 3 resource files for the individual aspects of world generation: `map_gen_settings`, `map_settings`, and `difficulty_settings`.

### RS for users

As long as a map hasn't explicitly selected to control an aspect of world generation, a user's choices are respected. Further, a user can also disable RS entirely or the individual aspects of worldgen via config settings.

### RS for devs

RS changes the surface that maps are generated on from `nauvis` to a new surface: `redmew`. It offers a way to acquire the surface name pre-init through `get_surface_name` and allows us to get the surface itself from `get_surface` after init.

```lua
local RS = require 'map_gen.shared.redmew_surface'
local surface = RS.get_surface()
```

These methods are intended for modules that act on a surface without being able to determine which surface to act on.

### RS for map makers

#### Concepts

##### Functions

The strength of RS is its ability to control world generation for maps. We no longer have to forcefully scan for and remove ores and trees or water via LUA. We can now simply disable their placement. However RS doesn't force a map to specify more than it wants/needs. If a map only wants to remove all copper ore generation while leaving all other settings to the user: it can do that.

RS splits worldgen into the 3 components that factorio itself splits them into: map_gen_settings, map_settings, and difficulty_settings.

For each of the 3 components, RS has 2 functions to allow control: an `add` function, and a `set` function.

RS works essentially by overwriting. The base is the user's settings. If we use the `add` function we overwrite only the parts of generation that we explicitly state. For example if a user selects rich resources but a map uses the `add` function to remove all copper: the map will spawn no copper but the others at rich settings.

By contrast, the `set` function ensures all user settings are first overwritten by the default world gen options (ie. the options you get when you create a new world for the first time) and then anything explicitly required will overwrite the default world gen. To use the example from above: user selects rich, map uses `set` to remove all copper: map will spawn no copper but the others at normal settings.

##### Resources

To make things easier on map makers, there are many preset world gen options available to select from. These presets/components are available in 3 resource files named for each of the world gen components: `map_gen_settings.lua`, `map_settings.lua`, and `difficulty_settings.lua`. Each file contains in it tables of varying size/scope and settings. For example `waterworld` in `map_gen_settings.lua` contains a table that ensures nothing but water will spawn. This can be nice for a map that wants to fully create its terrain, ores, and entities.

#### Examples
A world with no: enemies, ores, oil, evolution, pollution, and with a 3x tech cost. The user controls everything else.
```lua
local RS = require 'map_gen.shared.redmew_surface'

local MGSP = require 'resources.map_gen_settings' -- map gen settings presets
local DSP = require 'resources.difficulty_settings' -- difficulty settings presets
local MSP = require 'resources.map_settings' -- map settings presets

RS.add_map_gen_settings({MGSP.enemy_none, MGSP.ore_none, MGSP.oil_none})
RS.add_difficulty_settings({DSP.tech_x3})
RS.add_map_settings({MSP.enemy_evolution_off, MSP.pollution_off})
```
A water world with default map settings but user-selected difficulty:
```lua
local RS = require 'map_gen.shared.redmew_surface'

local MGSP = require 'resources.map_gen_settings' -- map gen settings presets
local MSP = require 'resources.map_settings' -- map settings presets

RS.set_map_gen_settings({MGSP.waterworld})
RS.add_map_settings({MSP.default}) -- the table `default` contains all map_settings so add and set would have the same effect: all user settings will be overwritten
```
A map that wants very high enemies and cliffs, but also wants very specific iron and copper generation. The ore generation is too specific to add to the resource file:
```lua
local RS = require 'map_gen.shared.redmew_surface'
local MGSP = require 'resources.map_gen_settings' -- map gen settings presets
RS.set_map_gen_settings(
    {
        MGSP.enemy_very_high,
        MGSP.cliff_very_high,
        {
            autoplace_controls = {
                ['iron-ore'] = {
                    frequency = 'high',
                    richness = 'very-low',
                    size = 'very-high'
                },
                ['copper-ore'] = {
                    frequency = 'low',
                    richness = 'very-high',
                    size = 'very-low'
                }
            }
        }
    }
)
```
