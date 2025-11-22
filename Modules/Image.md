# Image Module

## Overview
Image module quản lý các assembly (image) trong Il2Cpp, như Assembly-CSharp.dll. Nó cho phép lấy image bằng tên, đếm types, và truy vấn nested types. Hỗ trợ hash table để tìm class nhanh chóng.

## Installation/Usage
Require qua Il2Cpp core:
```lua
local Image = Il2Cpp.Image
```

## API Reference

### Il2Cpp.Image(name)
- **Description**: Lấy image bằng tên hoặc tất cả images.
- **Parameters**:
  - `name` (string, optional): Tên image (e.g., "Assembly-CSharp.dll").
- **Returns**: Table (image object) hoặc array (tất cả images).
- **Example**:
  ```lua
  local assembly = Il2Cpp.Image("Assembly-CSharp")
  print(assembly:GetName())  -- "Assembly-CSharp.dll"
  ```

### image:GetName()
- **Description**: Lấy tên image.
- **Returns**: String.

### image:GetNumTypes()
- **Description**: Lấy số lượng types/classes trong image.
- **Returns**: Number.
- **Example**:
  ```lua
  print(assembly:GetNumTypes())  -- e.g., 500
  ```

### image:GetClass(namespace, name)
- **Description**: Lấy class bằng namespace và name trong image.
- **Parameters**:
  - `namespace` (string): namespace string Namespace of the class.
  - `name` (string): name string Name of the class
- **Returns**: Class object hoặc nil.
- **Example**:
  ```lua
  local firstClass = assembly:GetClass(nil, “PlayerScript”)
  ```

### image:GetType(index)
- **Description**: Lấy class bằng index trong image.
- **Parameters**:
  - `index` (number): Index từ 0 đến GetNumTypes()-1.
- **Returns**: Class object hoặc nil.
- **Example**:
  ```lua
  local firstClass = assembly:GetType(0)
  ```

### image:InitNameToClassHashTable(key)
- **Description**: Khởi tạo hash table để tìm class nhanh bằng tên (nested types included).
- **Parameters**:
  - `key` (string): Tên class để tìm.
- **Returns**: Void (cập nhật nội bộ hash table).

## Examples
- Lấy tất cả images và đếm types:
  ```lua
  local images = Il2Cpp.Image()
  for _, img in ipairs(images) do
    print(img:GetName(), img:GetNumTypes())
  end
  ```

## Notes
- **Cache**: Sử dụng cache để tránh load lặp lại.
- **Nested Types**: Hỗ trợ recursive add nested types vào hash table.
- **Performance**: Hash table giúp tìm class O(1) sau init.
