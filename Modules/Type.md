# Type Module

## Overview
The Type module manages types in Il2Cpp, supporting checks (value/enum/reference), getting name/size, and string representation.

## Installation/Usage
```lua
local Type = Il2Cpp.Type
```

## API Reference

### Il2Cpp.Type(address)
- **Description**: Creates a type from an address or index.
- **Parameters**:
  - `address` (number): Address or index.
- **Returns**: Type object.
- **Example**:
  ```lua
  local intType = Il2Cpp.Type(0xABC)  -- Address
  ```

### type:GetName()
- **Description**: Gets the type name (supports generic/array/pointer).
- **Returns**: String.
- **Example**:
  ```lua
  print(intType:GetName())  -- "int"
  ```

### type:IsValueType()
- **Description**: Checks if it's a value type.
- **Returns**: Boolean.

### type:IsEnum()
- **Description**: Checks if it's an enum.
- **Returns**: Boolean.

### type:IsReference()
- **Description**: Checks if it's a reference type (string/array/class).
- **Returns**: Boolean.

### type:GetSize()
- **Description**: Gets size in bytes (pointer size for references).
- **Returns**: Number.

### type:ToString()
- **Description**: String representation (with flags like byref/pinned).
- **Returns**: String.

## Examples
- Check type:
  ```lua
  local t = field:GetType()
  if t:IsValueType() then
    print(t:GetName(), t:GetSize())
  end
  ```

## Notes
- **Cache**: Types are cached for optimization.
- **Generic**: Supports generic instances and definitions.