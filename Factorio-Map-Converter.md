To create your own map from an image first convert the image file into a lua file (For example `image_data.lua`).
Then use our scenario to load the `image_data.lua` file and generate the map from it.

To create your own map preview:
1. Download the Map Converter [here](https://github.com/grilledham/FactorioMapConverter/releases) to generate the
   `image_data.lua`.
2. Place your `image_data.lua` file in the `map_gen/data/presets/` directory.
3. Create new lua file (for example `my_image.lua`) inside the folder `map_gen/presets/`. This file is used to configure
   your map (scale, translate etc.). To do this, you can copy `map_gen/presets/template.lua` and replace line 8 to point
   to your `image_data.lua`
4. Load your new preset by adding a new line to `map_layout.lua`. This should look similar to this:
    ```lua
    MAP_GEN = require "map_gen.presets.my_image.lua"
    ```
5. Load the scenario from the scenario menu.