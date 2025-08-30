# Module Type.lua

Module xử lý kiểu dữ liệu Il2Cpp.

## Mô tả

`Type.lua` cung cấp API để phân tích và thao tác với các kiểu dữ liệu Il2Cpp (reference, struct, enum, array, pointer, generic), lấy thông tin như tên, kích thước, token, và kiểm tra đặc tính.

## Các hàm chính

- **From(address)**: Tạo đối tượng Type từ địa chỉ hoặc index, init struct, set metatable (index=Type, tostring=ToString).
- **IsReference(typeStruct)**: Kiểm tra kiểu là reference (STRING, SZARRAY, CLASS, OBJECT, ARRAY).
- **IsStruct(typeStruct)**: Kiểm tra kiểu là struct (VALUETYPE không enum, TYPEDBYREF).
- **IsEnum(typeStruct)**: Kiểm tra kiểu là enum (bitfield hoặc recursive cho GENERICINST).
- **IsValueType(typeStruct)**: Kiểm tra flag valuetype.
- **IsArray(typeStruct)**: Kiểm tra SZARRAY hoặc ARRAY.
- **IsPointer(typeStruct)**: Kiểm tra PTR.
- **GetClass(typeStruct, add)**: Lấy class cho CLASS/VALUETYPE.
- **GetSimpleName(typeStruct)**: Lấy tên cơ bản (Void, Boolean, Int32, String, v.v.).
- **GetName(typeStruct, addNamespace)**: Lấy tên đầy đủ, hỗ trợ PTR (*), SZARRAY ([]), ARRAY, GENERICINST (<T>), VAR/MVAR.
- **GetToken(typeStruct)**: Lấy token từ metadata (generic hoặc class).
- **IsGenericInstance(typeStruct)**: Kiểm tra GENERICINST.
- **IsGenericParameter(typeStruct)**: Kiểm tra VAR/MVAR.
- **GetGenericParameterHandle(typeStruct)**: Lấy handle cho generic params.
- **GetGenericParameterInfo(typeStruct)**: Lấy info generic params.
- **GetDeclaringType(typeStruct)**: Lấy declaring type cho VAR/MVAR.
- **GetDeclaringMethod(typeStruct)**: Lấy declaring method cho MVAR.
- **GetGenericTypeDefinition(typeStruct)**: Lấy definition cho generic instance.
- **AreEqual(type1, type2)**: So sánh types (address hoặc chi tiết, TODO chi tiết).
- **GetSize(typeStruct)**: Lấy kích thước (instance_size cho value, pointer size cho reference).
- **GetArrayInfo(typeStruct)**: Lấy info array (elementType, rank, sizes, lobounds).
- **ToString(typeStruct)**: Chuỗi mô tả (name + flags như byref, pinned).

## Ví dụ sử dụng

```lua
local Type = require("Type")
local t = Type:From(0x12345678)
print(t:GetName())        -- "System.Int32"
print(t:IsEnum())         -- false
print(t:GetSize())        -- 4 (cho Int32)
print(t:ToString())       -- "Int32"
local arrInfo = t:GetArrayInfo()
if arrInfo then
  print(arrInfo.elementType:GetName())  -- Element type của array
end
```

## Lưu ý

- Sử dụng `Il2Cpp.Il2CppTypeEnum` để xác định type (VOID, BOOLEAN, CLASS, v.v.).
- Hỗ trợ complex types như generics và arrays.
- Cache không được áp dụng trực tiếp, nhưng có thể kết hợp với [[Modules/Class|Class.lua]] cache.