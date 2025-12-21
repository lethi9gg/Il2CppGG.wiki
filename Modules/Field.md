# Field Module

## Overview
The Field module manages fields, supporting get/set value for instance/static fields, type checking, and offset handling.

## Installation/Usage
```lua
local Field = Il2Cpp.Field
```

## API Reference

### Il2Cpp.Field(addr_name)
- **Description**: Creates a field from an address or name.
- **Parameters**:
  - `addr_name` (string|number).
- **Returns**: Field object or array.
- **Example**:
  ```lua
  local points = Il2Cpp.Field("points")
  ```

### field:GetName()
- **Description**: Gets the field name.
- **Returns**: String.

### field:GetOffset()
- **Description**: Gets the offset.
- **Returns**: Number.

### field:GetType()
- **Description**: Gets the type.
- **Returns**: Type object.

### field:SetValue(obj, value)
- **Description**: Sets value for an instance field.
- **Parameters**:
  - `obj` (table): Array of object addresses.
  - `value` (any).
- **Returns**: Array of results (already set).
- **Example**:
  ```lua
  local instances = class:GetInstance()
  points:SetValue(instances, 1000)
  ```

### field:StaticSetValue(value)
- **Description**: Sets value for a static field.
- **Parameters**:
  - `value` (any).
- **Example**:
  ```lua
  points:StaticSetValue(9999)
  ```

### field:IsInstance()
- **Description**: Checks if it's an instance field.
- **Returns**: Boolean.

### field:IsNormalStatic()
- **Description**: Checks if it's a normal static field (not thread-static or literal).
- **Returns**: Boolean.

## Examples
- Set static field:
  ```lua
  local staticField = Il2Cpp.Field("globalVar")
  staticField:StaticSetValue(42)
  ```

## Notes
- **Errors**: Throws an error if setting incorrect type (instance vs static).
- **Type Mapping**: Uses Il2Cpp.type to map flags (e.g., int = 4).