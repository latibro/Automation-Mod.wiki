InterfaceBoxAPI

# Lua functions

## listAPI - Get list of API's

function() : array\<name : string>

```lua
local apis = interfaceBox.listAPI()
```

## getAPI - Get an instance of an API

function(name : string) : userdata\<API>

```lua
local entityAPI = interfaceBox.getAPI("entity")
```