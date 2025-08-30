# Module Il2Cpp.lua

Module cốt lõi của Il2CppGG.

## Mô tả

`Il2Cpp.lua` định nghĩa các tiện ích cốt lõi, types, flags, enums, và xử lý pointers, align, strings. Đây là nơi khởi tạo các structs và API.

## Các tiện ích chính

- **type**: Định nghĩa sizes/flags cho:
  - Boolean, Byte, SByte, Int8, UInt8 (1 byte)
  - Int16, UInt16 (2 bytes)
  - Int32, UInt32, Float (4 bytes)
  - Int64, UInt64, Double (8 bytes)
  - Pointer, Size_t (pointSize)
  - Object (0x10 x64, 0x8 x32)
- **GetPtr(address)**: Lấy pointer value, fix x64/x32.
- **FixValue(val)**: Fix value cho x64 (0x00FFFFFFFFFFFFFF) hoặc x32 (0xFFFFFFFF).
- **gV(address, flags)**: Get value(s) từ address, hỗ trợ table hoặc single value.
- **align(offset, align_to)**: Align offset theo kích thước.
- **Utf8ToString(Address, length)**: Chuyển UTF8 thành string, cache kết quả.
- **classGG(fields, version)**: Tạo class từ fields, lọc version, align fields, trả về struct với metatable.
- **Il2CppFlags**: Flags cho Method/Field:
  - Method: Access (private, public, v.v.), STATIC (0x0010), ABSTRACT (0x0400).
  - Field: Access, STATIC (0x0010), LITERAL (0x0040).
- **Il2CppTypeEnum**: Enums cho types (VOID, BOOLEAN, CLASS, STRING, SZARRAY, GENERICINST, v.v.).

## Khởi tạo

- Require [[Modules/Struct|Struct.lua]], [[Modules/Version|Version.lua]].
- Set `Il2Cpp.Version` từ `Version()`, adjust default (22, 24.0, 24.1, 24.2, 27, 29, 29.1).
- Tạo structs từ `Struct` (Il2CppGlobalMetadataHeader, Type, Class, MethodInfo, v.v.).
- Trả về API với modules: Meta, Class, Field, Method, Object, Image, Type, Universalsearcher.

## Lưu ý

- Hỗ trợ cả x64 và x32 architectures.
- Không cần kết nối internet hoặc packages ngoài.
- Cache strings để tối ưu.