# Class Module

## Overview
The Class module manages classes in Il2Cpp, supporting lookup by name/address/index, retrieving fields/methods, checking type (value/enum), and dumping C#.

## Installation/Usage
```lua
local Class = Il2Cpp.Class
```

## API Reference

### Il2Cpp.Class(addr_name_index, add)
- **Description**: Creates a class from an address, name, or index.
- **Parameters**:
  - `addr_name_index` (string|number): Name, address, or index.
  - `add` (any, optional): Additional parameter (add to list).
- **Returns**: Class object or array.
- **Example**:
  ```lua
  local player = Il2Cpp.Class("PlayerScript")
  ```

### class:GetName()
- **Description**: Gets the class name (supports generic with <T>).
- **Returns**: String.

### class:GetNamespace()
- **Description**: Gets the namespace.
- **Returns**: String.

### class:GetFields()
- **Description**: Gets all fields (cached).
- **Returns**: Array of field objects.

### class:GetField(name)
- **Description**: Finds a field by name.
- **Parameters**:
  - `name` (string).
- **Returns**: Field object or nil.

### class:GetMethods()
- **Description**: Gets all methods (cached).
- **Returns**: Array of method objects.

### class:GetMethod(name)
- **Description**: Finds a method by name.
- **Parameters**:
  - `name` (string).
- **Returns**: Method object or nil.

### class:GetInstance()
- **Description**: Finds instances of the class in memory (using the Object module).
- **Returns**: Array of object addresses.
- **Example**:
  ```lua
  local instances = player:GetInstance()
  print(#instances)  -- Number of objects
  ```

### class:IsValueType()
- **Description**: Checks if it's a value type.
- **Returns**: Boolean.

### class:IsEnum()
- **Description**: Checks if it's an enum.
- **Returns**: Boolean.

### class:Dump(config)
- **Description**: Dumps the class into a C# string.
- **Parameters**:
  - `config` (table, optional): Dump configuration.
- **Returns**: String.
- **Example**:
  ```lua
  io.open("class_dump.cs", "w"):write(player:Dump())
  ```

## Examples
- Finding a class and its fields:
  ```lua
  local player = Il2Cpp.Class("Namespace.PlayerScript")
  local fields = player:GetFields()
  for _, f in ipairs(fields) do
    print(f:GetName(), f:GetOffset())
  end
  ```

## Notes
- **Cache**: Class objects are cached for reuse.
- **Generic**: Supports generic classes with type parameters.
- **Index**: Use GetIndex() for faster lookups when iterating repeatedly.