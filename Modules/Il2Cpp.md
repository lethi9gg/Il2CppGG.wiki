# Il2Cpp Core Module

## Overview
Il2Cpp là module chính của toolkit Il2CppGG, cung cấp framework cốt lõi để khởi tạo và quản lý Il2Cpp trong GameGuardian. Nó tự động detect và đăng ký global-metadata.dat và libil2cpp.so, hỗ trợ các phiên bản Il2Cpp từ 22 đến 31 (bao gồm obfuscated metadata). Module này tích hợp các module con như Image, Class, Method, v.v., và cung cấp các hàm tiện ích như fix pointer, đọc string UTF-8, và dumping toàn bộ metadata.

Toolkit được thiết kế cho reverse engineering và modding game Unity, chạy trên Lua trong GameGuardian, hỗ trợ cả ARM32 và ARM64.

## Installation/Usage
Yêu cầu: GameGuardian cài đặt trên Android.

1. Require module trong script Lua:
   ```lua
   require("init")
   Il2Cpp()  -- Khởi tạo tự động
   ```

2. Config tùy chọn (nếu cần chỉ định thủ công):
   ```lua
   Il2Cpp({ metaStart = 0x12345678, metaEnd = 0x87654321, il2cppStart = 0xABCDEF, il2cppEnd = 0xFEDCBA })
   ```

## API Reference

### Il2Cpp(config)
- **Description**: Khởi tạo Il2Cpp, tìm metadata và il2cpp nếu không cung cấp config.
- **Parameters**:
  - `config` (table, optional): `{metaStart, metaEnd, il2cppStart, il2cppEnd}` để override auto-detection.
- **Returns**: Table Il2Cpp API với các module con (Image, Class, v.v.).
- **Example**:
  ```lua
  require("init")
  local il2cpp = Il2Cpp()
  print(il2cpp.Version)  -- In phiên bản Il2Cpp detect được
  ```

### Il2Cpp:Dumper(config, target)
- **Description**: Dump metadata thành file C# (dump.cs), hỗ trợ filter theo image hoặc class.
- **Parameters**:
  - `config` (table, optional): `{DumpField = true, DumpMethod = true, DumpFieldOffset = true, ...}` để tùy chỉnh nội dung dump.
  - `target` (table, optional): `{path = "dump.cs", image = {Il2Cpp.Image("Assembly-CSharp")}}` để chỉ định file output và filter image.
- **Returns**: String (đường dẫn file dump).
- **Example**:
  ```lua
  il2cpp:Dumper({DumpMethod = true}, {path = "/sdcard/dump.cs"})
  gg.toast("Dump hoàn tất tại /sdcard/dump.cs")
  ```

### Il2Cpp.FixValue(val)
- **Description**: Mask pointer để tương thích 32/64-bit (loại bỏ bit cao không cần thiết).
- **Parameters**:
  - `val` (number): Giá trị pointer cần fix.
- **Returns**: Number (fixed value).
- **Example**:
  ```lua
  local fixedPtr = Il2Cpp.FixValue(0xFFFFFFFFFFFFFFFF)  -- Trở thành 0xFFFFFFFFFFFFFFF trên 64-bit
  ```

### Il2Cpp.GetPtr(address)
- **Description**: Đọc giá trị pointer từ memory address.
- **Parameters**:
  - `address` (number): Địa chỉ memory.
- **Returns**: Number (pointer value).
- **Example**:
  ```lua
  local classPtr = Il2Cpp.GetPtr(0xABCDEF)
  ```

### Il2Cpp.Utf8ToString(address, length)
- **Description**: Chuyển bytes UTF-8 từ memory thành string, với cache để tối ưu.
- **Parameters**:
  - `address` (number): Địa chỉ bắt đầu string.
  - `length` (number, optional): Độ dài string (default: auto-detect).
- **Returns**: String.
- **Example**:
  ```lua
  local className = Il2Cpp.Utf8ToString(0x123456, 20)
  print(className)  -- "PlayerScript"
  ```

## Examples
- Khởi tạo và dump toàn bộ:
  ```lua
  require("init")
  Il2Cpp():Dumper()
  ```

- Fix pointer và đọc string:
  ```lua
  local addr = 0xDEADBEEF
  local fixed = Il2Cpp.FixValue(addr)
  local str = Il2Cpp.Utf8ToString(fixed)
  ```

## Notes
- **Compatibility**: Hỗ trợ Il2Cpp v22-31, auto-detect version qua Version module.
- **Performance**: Sử dụng cache nội bộ để tránh đọc memory lặp lại.
- **Errors**: Nếu metadata không tìm thấy, sẽ alert qua gg.alert().
- **Logging**: Sử dụng `Il2Cpp.log:info()` để debug (cần enable log).
