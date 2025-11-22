# Field Module

## Overview
Field module quản lý fields, hỗ trợ get/set value cho instance/static, kiểm tra type, và offset.

## Installation/Usage
```lua
local Field = Il2Cpp.Field
```

## API Reference

### Il2Cpp.Field(addr_name)
- **Description**: Tạo field từ address hoặc tên.
- **Parameters**:
  - `addr_name` (string|number).
- **Returns**: Field object hoặc array.
- **Example**:
  ```lua
  local points = Il2Cpp.Field("points")
  ```

### field:GetName()
- **Description**: Lấy tên field.
- **Returns**: String.

### field:GetOffset()
- **Description**: Lấy offset.
- **Returns**: Number.

### field:GetType()
- **Description**: Lấy type.
- **Returns**: Type object.

### field:SetValue(obj, value)
- **Description**: Set value cho instance field.
- **Parameters**:
  - `obj` (table): Array object addresses.
  - `value` (any).
- **Returns**: Array results (đã set).
- **Example**:
  ```lua
  local instances = class:GetInstance()
  points:SetValue(instances, 1000)
  ```

### field:StaticSetValue(value)
- **Description**: Set value cho static field.
- **Parameters**:
  - `value` (any).
- **Example**:
  ```lua
  points:StaticSetValue(9999)
  ```

### field:IsInstance()
- **Description**: Kiểm tra instance field.
- **Returns**: Boolean.

### field:IsNormalStatic()
- **Description**: Kiểm tra normal static field (không thread-static hoặc literal).
- **Returns**: Boolean.

## Examples
- Set static field:
  ```lua
  local staticField = Il2Cpp.Field("globalVar")
  staticField:StaticSetValue(42)
  ```

## Notes
- **Errors**: Throw error nếu set sai type (instance vs static).
- **Type Mapping**: Sử dụng Il2Cpp.type để map flags (e.g., int = 4).
