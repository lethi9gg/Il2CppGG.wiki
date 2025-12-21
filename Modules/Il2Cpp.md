# Il2Cpp Core Module

## Overview
Il2Cpp is the main module of the Il2CppGG toolkit, providing the core framework for initializing and managing Il2Cpp within GameGuardian. It automatically detects and registers global-metadata.dat and libil2cpp.so, supporting Il2Cpp versions from 22 to 31 (including obfuscated metadata). This module integrates sub-modules like Image, Class, Method, etc., and provides utility functions such as pointer fixing, UTF-8 string reading, and complete metadata dumping.

The toolkit is designed for reverse engineering and modding Unity games, running on Lua within GameGuardian, supporting both ARM32 and ARM64.

## Installation/Usage
Requirements: GameGuardian installed on Android.

1. Require the module in a Lua script:
   ```lua
   require("init")
   Il2Cpp()  -- Automatic initialization
   ```

2. Optional configuration (if manual specification is needed):
   ```lua
   Il2Cpp({ metaStart = 0x12345678, metaEnd = 0x87654321, il2cppStart = 0xABCDEF, il2cppEnd = 0xFEDCBA })
   ```

## API Reference

### Il2Cpp(config)
- **Description**: Initializes Il2Cpp, finding metadata and il2cpp if no config is provided.
- **Parameters**:
  - `config` (table, optional): `{metaStart, metaEnd, il2cppStart, il2cppEnd}` to override auto-detection.
- **Returns**: Il2Cpp API table with sub-modules (Image, Class, etc.).
- **Example**:
  ```lua
   require("init")
  local il2cpp = Il2Cpp()
  print(il2cpp.Version)  -- Prints detected Il2Cpp version
  ```

### Il2Cpp:Dumper(config, target)
- **Description**: Dumps metadata to a C# file (dump.cs), supports filtering by image or class.
- **Parameters**:
  - `config` (table, optional): `{DumpField = true, DumpMethod = true, DumpFieldOffset = true, ...}` to customize dump content.
  - `target` (table, optional): `{path = "dump.cs", image = {Il2Cpp.Image("Assembly-CSharp")}}` to specify output file and image filter.
- **Returns**: String (dump file path).
- **Example**:
  ```lua
  il2cpp:Dumper({DumpMethod = true}, {path = "/sdcard/dump.cs"})
  gg.toast("Dump completed at /sdcard/dump.cs")
  ```

### Il2Cpp.FixValue(val)
- **Description**: Masks pointer for 32/64-bit compatibility (removes unnecessary high bits).
- **Parameters**:
  - `val` (number): Pointer value to fix.
- **Returns**: Number (fixed value).
- **Example**:
  ```lua
  local fixedPtr = Il2Cpp.FixValue(0xFFFFFFFFFFFFFFFF)  -- Becomes 0xFFFFFFFFFFFFFFF on 64-bit
  ```

### Il2Cpp.GetPtr(address)
- **Description**: Reads pointer value from a memory address.
- **Parameters**:
  - `address` (number): Memory address.
- **Returns**: Number (pointer value).
- **Example**:
  ```lua
  local classPtr = Il2Cpp.GetPtr(0xABCDEF)
  ```

### Il2Cpp.Utf8ToString(address, length)
- **Description**: Converts UTF-8 bytes from memory to a string, with caching for optimization.
- **Parameters**:
  - `address` (number): Starting address of the string.
  - `length` (number, optional): String length (default: auto-detect).
- **Returns**: String.
- **Example**:
  ```lua
  local className = Il2Cpp.Utf8ToString(0x123456, 20)
  print(className)  -- "PlayerScript"
  ```

## Examples
- Initialization and full dump:
  ```lua
  require("init")
  Il2Cpp():Dumper()
  ```

- Fix pointer and read string:
  ```lua
  local addr = 0xDEADBEEF
  local fixed = Il2Cpp.FixValue(addr)
  local str = Il2Cpp.Utf8ToString(fixed)
  ```

## Notes
- **Compatibility**: Supports Il2Cpp v22-31, auto-detects version via the Version module.
- **Performance**: Uses internal caching to avoid repeated memory reads.
- **Errors**: If metadata is not found, alerts via gg.alert().
- **Logging**: Uses `Il2Cpp.log:info()` for debugging (requires enabling logs).