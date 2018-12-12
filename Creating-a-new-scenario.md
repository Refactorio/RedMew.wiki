## Creating a New Scenario Using the RedMew Framework
To add a new scenario and make it available to everyone that wants to use RedMew, make a Pull Request on github to
request adding your scenario to the repository.

### Starting From Scratch
Depending on the size of the scenario, it could be desired to have its own dedicated directory. By default a scenario
is added in `map_gen/combined/your_scenario.lua`.

#### Step 1
If you're not experienced with git, it's advised to read up on how git works first or ask someone else to help out. To
get your change into the repository, you need to [fork the repository](https://help.github.com/articles/fork-a-repo/)
and eventually make your Pull Request from there. [Clone](https://help.github.com/articles/cloning-a-repository/) the
fork to your local environment and get your favorite IDE or Editor ready.

#### Step 2
Small scenarios can go into a single lua file, bigger scenarios might need their own dedicated directory. To follow the
RedMew structure for scenarios, create your scenario file: `map_gen/combined/your_scenario_file.lua`.

#### Step 3 (Optional)
If you plan on making a bigger scenario, create a directory: `map_gen/combined/your_scenario_file/` where you can place
your scenario specific lua files.

#### Step 4
Regardless, the `map_gen/combined/your_scenario_file.lua` file will be the entry point for your scenario and will be
loaded via `map_layout.lua`. Underneath `--combined--`, add your require: `require map_gen.combined.your_scenario_file`.

When making the Pull Request, make sure to comment the require in `map_layout.lua` as by default it should be off. To
enable debugging and get some extra feedback during development, enable `_DEBUG` in `config.lua`.

Addendum on modules: If you want to add more than 1 entity or terrain module to a map there are special considerations:

1) Entity modules must be added before terrain modules.

2) Multiple modules of the same type should be acted on all at once as a table.

To illustrate both concepts at once:

```lua
-- Your module tables can be created anywhere in the map file, though usually near the top.
local entity_modules = {
    require "map_gen.misc.loot_items",
    require "map_gen.terrain.mines",
    require "map_gen.terrain.deathworld",
    require "map_gen.ores.glitter_ores",
}

local terrain_modules = {
    require "map_gen.misc.tris_chunk_grid",
}

-- Applying the modules should be done immediately before the "return map" line,
-- after all other modifications to "map" have been made.

map = b.apply_entities(shape, entity_modules) -- applying entities first as a table
for _, m in pairs(terrain_modules) do -- applying terrain modules second as a table
    map = b.overlay_tile_land(map, m)
end

return map -- return map immediately after applying entities and terrain modules
```