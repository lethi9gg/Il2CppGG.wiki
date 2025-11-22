# Object Module

## Overview
Object module tìm và filter objects trong memory, hỗ trợ 64-bit Android SDK 30+ với fix reference.

## Installation/Usage
```lua
local Object = Il2Cpp.Object
```

## API Reference

### Il2Cpp.Object(ClassesInfo)
- **Description**: Tìm objects từ array classes.
- **Parameters**:
  - `ClassesInfo` (array): Array class tables.
- **Returns**: Array object addresses.
- **Example**:
  ```lua
  local objs = Il2Cpp.Object({playerClass})
  ```

### Object:FindObjects(ClassAddress)
- **Description**: Tìm objects của class cụ thể.
- **Parameters**:
  - `ClassAddress` (string|number): Address class.
- **Returns**: Array objects.
- **Example**:
  ```lua
  local objs = Object:FindObjects(player.address)
  ```

### Object:FilterObjects(Objects)
- **Description**: Filter valid objects (remove invalid refs).
- **Parameters**:
  - `Objects` (table): Array objects cần filter.
- **Returns**: Filtered array.

### Object:FindHead(Address)
- **Description**: Tìm class head từ object address.
- **Parameters**:
  - `Address` (number).
- **Returns**: Table {address, value}.

## Examples
- Tìm instances:
  ```lua
  local instances = player:GetInstance()  -- Sử dụng qua Class
  ```

## Notes
- **Region**: Default gg.REGION_ANONYMOUS, có thể set `Object.regionObject`.
- **SDK 30+**: Auto-fix references trên Android 64-bit.