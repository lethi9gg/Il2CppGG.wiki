# Image Module

## Overview
The Image module manages assemblies (images) in Il2Cpp, such as Assembly-CSharp.dll. It allows retrieving images by name, counting types, and querying nested types. Supports hash table for fast class lookups.

## Installation/Usage
Require via Il2Cpp core:
```lua
local Image = Il2Cpp.Image
```

## API Reference

### Il2Cpp.Image(name)
- **Description**: Gets an image by name or all images.
- **Parameters**:
  - `name` (string, optional): Image name (e.g., "Assembly-CSharp.dll").
- **Returns**: Table (image object) or array (all images).
- **Example**:
  ```lua
  local assembly = Il2Cpp.Image("Assembly-CSharp")
  print(assembly:GetName())  -- "Assembly-CSharp.dll"
  ```

### image:GetName()
- **Description**: Gets the image name.
- **Returns**: String.

### image:GetNumTypes()
- **Description**: Gets the number of types/classes in the image.
- **Returns**: Number.
- **Example**:
  ```lua
  print(assembly:GetNumTypes())  -- e.g., 500
  ```

### image:GetClass(namespace, name)
- **Description**: Gets a class by namespace and name within the image.
- **Parameters**:
  - `namespace` (string): Namespace of the class.
  - `name` (string): Name of the class.
- **Returns**: Class object or nil.
- **Example**:
  ```lua
  local firstClass = assembly:GetClass(nil, "PlayerScript")
  ```

### image:GetType(index)
- **Description**: Gets a class by index within the image.
- **Parameters**:
  - `index` (number): Index from 0 to GetNumTypes()-1.
- **Returns**: Class object or nil.
- **Example**:
  ```lua
  local firstClass = assembly:GetType(0)
  ```

### image:InitNameToClassHashTable(key)
- **Description**: Initializes a hash table for fast class lookup by name (includes nested types).
- **Parameters**:
  - `key` (string): Class name to find.
- **Returns**: Void (updates internal hash table).

## Examples
- Get all images and count types:
  ```lua
  local images = Il2Cpp.Image()
  for _, img in ipairs(images) do
    print(img:GetName(), img:GetNumTypes())
  end
  ```

## Notes
- **Cache**: Uses cache to avoid repeated loading.
- **Nested Types**: Supports recursively adding nested types to the hash table.
- **Performance**: Hash table enables O(1) class lookup after initialization.