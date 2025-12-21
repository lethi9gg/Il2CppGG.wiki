# Method Module

## Overview
The Method module manages methods, supporting lookup by name/address, getting params/return type, patching pointers, and hooking (integrated with Hook module).

## Installation/Usage
```lua
local Method = Il2Cpp.Method
```

## API Reference

### Il2Cpp.Method(addr_name, addList)
- **Description**: Creates a method from an address or name.
- **Parameters**:
  - `addr_name` (string|number).
  - `addList` (any, optional): Add to GG list.
- **Returns**: Method object.
- **Example**:
  ```lua
  local update = Il2Cpp.Method("Update")
  ```

### method:GetName()
- **Description**: Gets the method name.
- **Returns**: String.

### method:GetReturnType()
- **Description**: Gets the return type.
- **Returns**: Type object.

### method:GetParamCount()
- **Description**: Gets the number of parameters.
- **Returns**: Number.

### method:GetParam()
- **Description**: Gets an array of parameter info.
- **Returns**: Array of param info.

### method:SetValue(value)
- **Description**: Patches the method pointer (e.g., set to false to disable).
- **Parameters**:
  - `value` (any): New value.
- **Example**:
  ```lua
  update:SetValue(false)  -- Disable method
  update:RestoreValue()   -- Restore
  ```

### method:method()
- **Description**: Creates a hook for the method (parameter hooking).
- **Returns**: Hook instance.
- **Example**:
  ```lua
  local hook = update:method()
  hook:param({{param=1, flags="int", value=999}})
  hook:off()
  ```

### method:call()
- **Description**: Creates a hook call for another method.
- **Returns**: Hook call instance.
- **Example**:
  ```lua
  local callHook = update:call()(otherMethod)
  callHook:setValues({{param=1, flags="int", value=100}})
  ```

### method:IsStatic()
- **Description**: Checks if it's a static method.
- **Returns**: Boolean.

### method:IsAbstract()
- **Description**: Checks if it's abstract.
- **Returns**: Boolean.

## Examples
- Hook parameters:
  ```lua
  local addPoints = Il2Cpp.Method("addPoints")
  local _hook = addPoints:method()
  _hook:param({{param=1, flags="int", value=999999}})
  gg.sleep(10000)
  _hook:off()
  ```

## Notes
- **Hooking**: Integrated with Hook module for advanced modding.
- **Params**: Supports version-specific parameter handling (v31+).
- **Patch**: Use RestoreValue() to undo the patch.