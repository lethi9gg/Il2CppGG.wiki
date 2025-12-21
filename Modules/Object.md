# Object Module

## Overview
The Object module finds and filters objects in memory, supporting 64-bit Android SDK 30+ with reference fixes.

## Installation/Usage
```lua
local Object = Il2Cpp.Object
```

## API Reference

### Il2Cpp.Object(ClassesInfo)
- **Description**: Finds objects from an array of classes.
- **Parameters**:
  - `ClassesInfo` (array): Array of class tables.
- **Returns**: Array of object addresses.
- **Example**:
  ```lua
  local objs = Il2Cpp.Object({playerClass})
  ```

### Object:FindObjects(ClassAddress)
- **Description**: Finds objects of a specific class.
- **Parameters**:
  - `ClassAddress` (string|number): Class address.
- **Returns**: Array of objects.
- **Example**:
  ```lua
  local objs = Object:FindObjects(player.address)
  ```

### Object:FilterObjects(Objects)
- **Description**: Filters valid objects (removes invalid refs).
- **Parameters**:
  - `Objects` (table): Array of objects to filter.
- **Returns**: Filtered array.

### Object:FindHead(Address)
- **Description**: Finds the class head from an object address.
- **Parameters**:
  - `Address` (number).
- **Returns**: Table {address, value}.

## Examples
- Find instances:
  ```lua
  local instances = player:GetInstance()  -- Using via Class
  ```

## Notes
- **Region**: Default gg.REGION_ANONYMOUS, can set `Object.regionObject`.
- **SDK 30+**: Auto-fix references on Android 64-bit.