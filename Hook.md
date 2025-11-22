# Hook Module

## Overview
Hook module hỗ trợ hooking memory cho method/param/field/call, sử dụng opcode để inject code (LDR/STR/Jump).

## Installation/Usage
```lua
local Hook = require("Hook")
```

## API Reference

### Hook:method()
- **Description**: Tạo hook cho method (param).
- **Returns**: Hook instance.

### hook:setValues(table)
- **Description**: Set giá trị hook (params/flags/values).
- **Parameters**:
  - `table` (array): Array {param, flags, value}.
- **Returns**: Self.
- **Example**:
  ```lua
  hook:setValues({{param=1, flags="int", value=999}})
  ```

### hook:off()
- **Description**: Tắt hook, restore original.
- **Returns**: Void.

### Hook:field()
- **Description**: Tạo hook cho field.
- **Returns**: Hook field instance.

### Hook:call()
- **Description**: Tạo hook call.
- **Returns**: Hook call instance.

## Examples
- Hook field:
  ```lua
  local _hook = method:field()
  _hook:setValues({{offset=0x10, flags="int", value=9999}})
  _hook:off()
  ```

## Notes
- **Opcode**: Sử dụng LDR/STR cho load/store, jump để redirect.
- **Alloc**: Sử dụng gg.allocatePage() cho memory exec.
- **Types**: Hỗ trợ flags như "int", "float", "pointer".
