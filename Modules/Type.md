# Type Module

## Overview
Type module quản lý types trong Il2Cpp, hỗ trợ kiểm tra (value/enum/reference), get name/size, và string representation.

## Installation/Usage
```lua
local Type = Il2Cpp.Type
```

## API Reference

### Il2Cpp.Type(address)
- **Description**: Tạo type từ address hoặc index.
- **Parameters**:
  - `address` (number): Address hoặc index.
- **Returns**: Type object.
- **Example**:
  ```lua
  local intType = Il2Cpp.Type(0xABC)  -- Address
  ```

### type:GetName()
- **Description**: Lấy tên type (hỗ trợ generic/array/pointer).
- **Returns**: String.
- **Example**:
  ```lua
  print(intType:GetName())  -- "int"
  ```

### type:IsValueType()
- **Description**: Kiểm tra value type.
- **Returns**: Boolean.

### type:IsEnum()
- **Description**: Kiểm tra enum.
- **Returns**: Boolean.

### type:IsReference()
- **Description**: Kiểm tra reference type (string/array/class).
- **Returns**: Boolean.

### type:GetSize()
- **Description**: Lấy size in bytes (pointer size cho reference).
- **Returns**: Number.

### type:ToString()
- **Description**: String representation (với flags như byref/pinned).
- **Returns**: String.

## Examples
- Kiểm tra type:
  ```lua
  local t = field:GetType()
  if t:IsValueType() then
    print(t:GetName(), t:GetSize())
  end
  ```

## Notes
- **Cache**: Cache types để tối ưu.
- **Generic**: Hỗ trợ generic instances và definitions.
