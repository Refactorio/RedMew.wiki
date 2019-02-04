The data lifecycle determines what we can and cannot do in scenario code.

Required reading: https://lua-api.factorio.com/latest/Data-Lifecycle.html

With factorio data lifecycle in mind, this is how we define the lifecycle in RedMew:

```
_LIFECYCLE
1 (The settings stage)
2 (The data stage)
3 (Migrations)
4 The control stage (control.lua initialization)
-- `game` is created here
5 On_init (control.lua init/loaded)
6 On_load (control.lua init/loaded)
7 (control.lua script.on_configuration_changed)
-- players can join here
8 Runtime (control.lua runtime)
```

We have no access to 1-3 and no use for 7 due to being scenario code.  
We mark the stages we do have access to in order to determine what can/can't be run and lock out functions that would cause errors or desyncs.

#### Examples

A runtime-only function requires `_LIFECYCLE == 8`  
A module that is available pre-runtime required `_LIFECYCLE < 8`