# Module Meta.lua

Module for processing Il2Cpp metadata.

## Description

`Meta.lua` provides an API to access and analyze Il2Cpp metadata, including strings, generic containers/parameters, and method/parameter definitions.

## Main Functions

- **GetPointersToString(name, addList)**: Finds pointers to a string within metadata, searches by byte and pointer, supports x64 mask `0xB400000000000000`.
- **GetStringFromIndex(index)**: Gets a string from an index (uses stringOffset).
- **GetGenericContainer(index)**: Gets a generic container from an index or offset.
- **GetGenericParameter(index)**: Gets a generic parameter from an index or offset.
- **GetMethodDefinition(index)**: Gets a method definition from an index.
- **GetParameterDefinition(index)**: Gets a parameter definition from an index.

## Usage Example

```lua
local Meta = require("Meta")
local str = Meta:GetStringFromIndex(123)
print(str)  -- "System.Int32"
local pointers = Meta.GetPointersToString("System.Int32")
for _, ptr in ipairs(pointers) do
  print(ptr.address)
end
```

## Notes

- String search uses `gg.searchNumber` with byte and pointer formats.
- Supports x64 fix for Android SDK >=30.
- Ensure correct range settings (regionClass).