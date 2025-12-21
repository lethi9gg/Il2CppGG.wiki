# Hook Module

## Overview
The Hook module supports memory hooking for methods/parameters/fields/calls, using opcodes to inject code (LDR/STR/Jump).

## Installation/Usage
```lua
local Hook = require("Hook")

```

## API Reference

### Hook:method()

* **Description**: Creates a hook for a method (parameter).
* **Returns**: Hook instance.

### hook:setValues(table)

* **Description**: Sets hook values (params/flags/values).
* **Parameters**:
* `table` (array): Array of `{param, flags, value}`.


* **Returns**: Self.
* **Example**:
```lua
hook:setValues({{param=1, flags="int", value=999}})

```



### hook:off()

* **Description**: Disables the hook and restores the original state.
* **Returns**: Void.

### Hook:field()

* **Description**: Creates a hook for a field.
* **Returns**: Hook field instance.

### Hook:call()

* **Description**: Creates a call hook.
* **Returns**: Hook call instance.

## Examples

* Hook field:
```lua
local _hook = method:field()
_hook:setValues({{offset=0x10, flags="int", value=9999}})
_hook:off()

```



## Notes

* **Opcode**: Uses LDR/STR for load/store and jump for redirection.
* **Alloc**: Uses `gg.allocatePage()` for executable memory.
* **Types**: Supports flags such as "int", "float", "pointer".
