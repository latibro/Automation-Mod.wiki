API to access a collection of entities ([Entity API](entity-api)).

This will give a collection of entities. The collection may be dynamic, so the entities in the collection may change over time.

An example of a dynamic collection would be the "loaded entities" (from [World API](world-api) or [Server API](server-api)), where the list will change while chunks are loaded and unloaded, and entities are killed/spawned.

**Example**

```lua
local world = interfaceBox.getAPI("world")
local loadedEntities = world.getAllLoadedEntity()
local entities = loadedEntities.getAll()
print("Total number of loaded entities: " .. #entities)
```

# Lua functions

## getAll

`function getAll() : array<entity : userdata<EntityAPI>>`

Returnes the entities as an array (lua table)

**Returns**

1.  array (_table_) of [_EntityAPI_](entity-api) (_userdata_)

**Usage**

```lua
local entities = entityCollection.getAll()
```

## getByUUID

`function getByUUID(uuid: string) : userdata<EntityAPI>`

Returns the entity with the gives UUID.

**Parameters**

1.  UUID (_string_) of the entity

**Returns**

1.  [_EntityAPI_](entity-api) (_userdata_) with the given UUID (or _nil_ on errors)

**Errors**

*   Entity not in collection

**Usage**

```lua
local entity = entityCollection.getByUUID("f2654a86-f752-4109-9279-ce67b46c3a4e")
```