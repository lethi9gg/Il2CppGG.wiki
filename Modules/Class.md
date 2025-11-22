# Class Module

## Overview
Class module quản lý classes trong Il2Cpp, hỗ trợ tìm bằng tên/address/index, lấy fields/methods, kiểm tra type (value/enum), và dump C#.

## Installation/Usage
```lua
local Class = Il2Cpp.Class
```

## API Reference

### Il2Cpp.Class(addr_name_index, add)
- **Description**: Tạo class từ address, tên, hoặc index.
- **Parameters**:
  - `addr_name_index` (string|number): Tên, address, hoặc index.
  - `add` (any, optional): Tham số bổ sung (add to list).
- **Returns**: Class object hoặc array.
- **Example**:
  ```lua
  local player = Il2Cpp.Class("PlayerScript")
  ```

### class:GetName()
- **Description**: Lấy tên class (hỗ trợ generic với <T>).
- **Returns**: String.

### class:GetNamespace()
- **Description**: Lấy namespace.
- **Returns**: String.

### class:GetFields()
- **Description**: Lấy tất cả fields (cached).
- **Returns**: Array field objects.

### class:GetField(name)
- **Description**: Tìm field bằng tên.
- **Parameters**:
  - `name` (string).
- **Returns**: Field object hoặc nil.

### class:GetMethods()
- **Description**: Lấy tất cả methods (cached).
- **Returns**: Array method objects.

### class:GetMethod(name)
- **Description**: Tìm method bằng tên.
- **Parameters**:
  - `name` (string).
- **Returns**: Method object hoặc nil.

### class:GetInstance()
- **Description**: Tìm instances của class trong memory (sử dụng Object module).
- **Returns**: Array object addresses.
- **Example**:
  ```lua
  local instances = player:GetInstance()
  print(#instances)  -- Số lượng objects
  ```

### class:IsValueType()
- **Description**: Kiểm tra có phải value type.
- **Returns**: Boolean.

### class:IsEnum()
- **Description**: Kiểm tra có phải enum.
- **Returns**: Boolean.

### class:Dump(config)
- **Description**: Dump class thành C# string.
- **Parameters**:
  - `config` (table, optional): Cấu hình dump.
- **Returns**: String.
- **Example**:
  ```lua
  io.open("class_dump.cs", "w"):write(player:Dump())
  ```

## Examples
- Tìm class và fields:
  ```lua
  local player = Il2Cpp.Class("Namespace.PlayerScript")
  local fields = player:GetFields()
  for _, f in ipairs(fields) do
    print(f:GetName(), f:GetOffset())
  end
  ```

## Notes
- **Cache**: Cache class objects để tái sử dụng.
- **Generic**: Hỗ trợ generic classes với type parameters.
- **Index**: Sử dụng GetIndex() để lấy index nhanh hơn khi tìm lặp lại.
