# Method Module

## Overview
Method module quản lý methods, hỗ trợ tìm bằng tên/address, get params/return type, patching pointer, và hooking (tích hợp Hook module).

## Installation/Usage
```lua
local Method = Il2Cpp.Method
```

## API Reference

### Il2Cpp.Method(addr_name, addList)
- **Description**: Tạo method từ address hoặc tên.
- **Parameters**:
  - `addr_name` (string|number).
  - `addList` (any, optional): Add to GG list.
- **Returns**: Method object.
- **Example**:
  ```lua
  local update = Il2Cpp.Method("Update")
  ```

### method:GetName()
- **Description**: Lấy tên method.
- **Returns**: String.

### method:GetReturnType()
- **Description**: Lấy return type.
- **Returns**: Type object.

### method:GetParamCount()
- **Description**: Lấy số params.
- **Returns**: Number.

### method:GetParam()
- **Description**: Lấy array params.
- **Returns**: Array param info.

### method:SetValue(value)
- **Description**: Patch method pointer (e.g., set to false để disable).
- **Parameters**:
  - `value` (any): Giá trị mới.
- **Example**:
  ```lua
  update:SetValue(false)  -- Disable method
  update:RestoreValue()   -- Khôi phục
  ```

### method:method()
- **Description**: Tạo hook cho method (param hooking).
- **Returns**: Hook instance.
- **Example**:
  ```lua
  local hook = update:method()
  hook:param({{param=1, flags="int", value=999}})
  hook:off()
  ```

### method:call()
- **Description**: Tạo hook call cho method khác.
- **Returns**: Hook call instance.
- **Example**:
  ```lua
  local callHook = update:call()(otherMethod)
  callHook:setValues({{param=1, flags="int", value=100}})
  ```

### method:IsStatic()
- **Description**: Kiểm tra static method.
- **Returns**: Boolean.

### method:IsAbstract()
- **Description**: Kiểm tra abstract.
- **Returns**: Boolean.

## Examples
- Hook param:
  ```lua
  local addPoints = Il2Cpp.Method("addPoints")
  local _hook = addPoints:method()
  _hook:param({{param=1, flags="int", value=999999}})
  gg.sleep(10000)
  _hook:off()
  ```

## Notes
- **Hooking**: Tích hợp với Hook module cho advanced modding.
- **Params**: Hỗ trợ version-specific param handling (v31+).
- **Patch**: RestoreValue() để undo patch.
