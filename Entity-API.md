API to access entities ([_Entity_](Entity)).

The _Entity API_ may be obtained using the [_Interface Box API_](Interface Box API).

**Usage**

```lua
local entityAPI = interfaceBox.getAPI("entity")
```

# Lua functions

## getAllLoaded

`function getAllLoaded() : array<entity : userdata<Entity]>>`

Returnes all currently loaded entities. 

Entities are only loaded when they are in a loaded chunk.

**Returns**

1.  array (_table_) of [_Entity_](Entity) (_userdata_)

**Usage**

```lua
local entities = entityAPI.getAllLoaded()
```

## getAllLoadedAsUUID

`function getAllLoadedAsUUID() : array<uuid : string>`

Returnes the UUID of all loaded entities.

Entities are only loaded when they are in a loaded chunk.

**Returns**

1.  array (_table_) af UUID (_string_)

**Usage**

```lua
local entities = entityAPI.getAllLoadedAsUUID()
```

## getByUUID

`function getByUUID(uuid: string) : userdata<Entity>`

Returns the entity with the gives UUID.

This will only return to entity if the entity is currently loaded.

Entities are only loaded when they are in a loaded chunk.

**Parameters**

1.  UUID (_string_) of the entity

**Returns**

1.  [_Entity_](Entity) (_userdata_) with the given UUID (or _nil_ on errors)

**Errors**

*   Entity is not loaded

**Usage**

```lua
local entity = entityAPI.getByUUID("f2654a86-f752-4109-9279-ce67b46c3a4e")
```