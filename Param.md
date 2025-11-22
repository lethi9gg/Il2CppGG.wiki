# Param Module

## Overview
Quản lý parameters của methods, get name/type/token.

## Usage
```lua
local Param = require("Param")
local p = Param:From(index)
print(p:GetName())
```

## API Reference
- `Param:GetName()`, `GetType()`, `GetToken()`
- `Param:From(index, add)`: Tạo param object.

## Notes
- Tích hợp với Method:GetParam().
