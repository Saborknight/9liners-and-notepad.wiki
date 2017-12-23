If you want to contribute your custom sheet, your sheet should be similar to this formal structure:

```
/
    data/
        ui/
    functions/
    gui/
    $PREFIX$
    CfgFunctions.cpp
    CfgPatches.cpp
    CfgVehicles.cpp
    config.cpp
    README.md
```
Legend:

File / Folder | Description
--- | ---
`data` | contains textures, model, e.g.
`functions` | contains any type of predefined functions
`gui` | contains all dialog defines and/or all dialogs itself
`$PREFIX$` | is the prefix of the addon. Please make sure its in [this format](https://github.com/Saborknight/9liners-and-notepad/wiki/Environment-paths-and-variables)
`CfgFunctions.cpp` | is the outsourced config for predefined functions. [More](https://community.bistudio.com/wiki/Functions_Library_(Arma_3))
`CfgPatches.cpp` | is the outsourced config for predefined functions. [More](https://community.bistudio.com/wiki/CfgPatches)
`CfgVehicles.cpp` | ". [More](https://community.bistudio.com/wiki/CfgVehicles_Config_Reference)
`config.cpp` | contains all links to other configs
`README.md` | contains information about what this explicit addon does