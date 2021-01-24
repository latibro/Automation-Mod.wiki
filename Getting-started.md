A quick guide to get started

1.  Set up a modpack (See [installation](Installation))
    *   You will need to include the at least one of the optional computer mods (ComputerCraft or OpenComputers) to be able to follow this guide)
2.  Start a the modpack
3.  Start a new world
4.  Place down a computer (from CC or OC)
5.  Place down a [Interface Box](Interface-Box) next to the computer
6.  Create a lua script on the computer with the the code from below

First lines if using ComputerCraft

```lua
local interfaceBox = peripheral.find("interface_box")
```

First lines if using OpenComputers

```lua
local component = require("component")
local interfaceBox = component.getPrimary("interface_box")
```

Rest of the lines work for both CC and OC

```lua
local world = interfaceBox.getAPI("world")
local loadedEntities = world.getAllLoadedEntity()
local entities = loadedEntities.getAll()
print("Total number of loaded entities: " .. #entities)

local entity = entities[1]
print("UUID of first entity: " .. entity.getUUID())
```

This script will find all loaded entities, print the number of entities found. Then print the UUID of the first in that list.  
Output might look something like this

```
Total number of loaded entities: 63
UUID of first entity: 03f35948-94a7-4d62-9a1d-47dc64616a3b
```