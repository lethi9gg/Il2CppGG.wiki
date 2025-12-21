# Param Module

## Overview
Manages method parameters, including retrieving name, type, and token.

## Usage
```lua
local Param = require("Param")
local p = Param:From(index)
print(p:GetName())

```

## API Reference

* `Param:GetName()`, `GetType()`, `GetToken()`: Retrieve parameter metadata.
* `Param:From(index, add)`: Creates a parameter object.

## Notes

* Integrated with `Method:GetParam()`.