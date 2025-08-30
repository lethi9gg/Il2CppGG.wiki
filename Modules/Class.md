# Module Class.lua

Module xử lý classes Il2Cpp.

## Mô tả

`Class.lua` cung cấp API để làm việc với classes Il2Cpp, lấy thông tin chi tiết và hỗ trợ cache để tối ưu.

## Các hàm chính

- **GetName(klass)**: Lấy tên class, hỗ trợ generics (<T>).
- **GetNamespace(klass)**: Lấy namespace.
- **GetImage(klass)**: Lấy tên image.
- **GetParent(klass)**: Lấy parent class.
- **GetFields(klass)**: Lấy danh sách fields, cache và init types.
- **GetField(klass, name)**: Tìm field theo tên.
- **GetMethods(klass)**: Lấy danh sách methods, cache params/return type.
- **GetMethod(klass, name, paramCount)**: Tìm method theo tên và số params.
- **IsGeneric(klass)**: Kiểm tra is_generic flag.
- **IsInflated(klass)**: Kiểm tra generic_class flag.
- **IsNested(klass)**: Kiểm tra nested_type_count.
- **GetInstanceSize(klass)**: Lấy instance size.
- **GetInstance(klass)**: Tìm instances qua [[Modules/Object|Object:FindObjects]].
- **GetInterfaces(klass)**: Lấy danh sách interfaces.
- **GetIndex(klass)**: Lấy index từ byval_arg.data.
- **GetPointersToIndex(index)**: Lấy pointer từ index.
- **IsClassInfo(Address)**: Kiểm tra class info từ image name (cache).
- **From(addr_name_index, add)**: Tạo class từ address/name/index, cache.

## Ví dụ sử dụng

```lua
local Class = require("Class")
local klass = Class:From("System.Int32")
print(klass:GetName())  -- "Int32"
local fields = klass:GetFields()
for _, field in ipairs(fields) do
  print(field:GetName())
end
```

## Lưu ý

- Cache `__cache` và `IsClassCache` để tối ưu.
- Hỗ trợ tìm class theo tên qua `Meta.GetPointersToString`.
- Generic names được xử lý với `<T1, T2>` format.