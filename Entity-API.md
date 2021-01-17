# Lua functions

## getAllLoaded

_function getAllLoaded() : array\<entity : userdata\<_[_Entity_](Entity)_\>>_

Returnes all currently loaded entities. 

Entities are only loaded when they are in a loaded chunk.

**Returns**

1.  array (_table_) of [_Entity_](Entity) (_userdata_)

**Usage**

```lua
local entities = entityAPI.getAllLoaded()
```

## getAllLoadedAsUUID

_function getAllLoadedAsUUID() : array\<uuid : string>_

Returnes the UUID of all loaded entities.

Entities are only loaded when they are in a loaded chunk.

**Returns**

1.  array (_table_) af UUID (_string_)

**Usage**

```lua
local entities = entityAPI.getAllLoadedAsUUID()
```

## getByUUID

_function getByUUID(uuid: string) : userdata\<_[_Entity_](Entity)_\>_

Returns the entity with the gives UUID.

This will only return to entity if the entity is currently loaded.

Entities are only loaded when they are in a loaded chunk.

**Parameters**

1.  UUID (_string_) of the entity

**Returns**

1.  [_Entity_](Entity) (_userdata_) with the given UUID (or _nil_ if entity is not currently loaded)

**Errors**

*   Entity is not loaded

**Usage**

```lua
local entity = entityAPI.getByUUID("f2654a86-f752-4109-9279-ce67b46c3a4e")
```