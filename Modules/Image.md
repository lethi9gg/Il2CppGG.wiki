# Module Image.lua

Module xử lý images/assemblies Il2Cpp.

## Mô tả

`Image.lua` cung cấp API để làm việc với images/assemblies, lấy types/classes, hỗ trợ corlib, exported types, và nested types.

## Các hàm chính

- **From(name)**: Lấy image từ tên (hoặc tất cả images nếu không có tên), cache info (index, typeCount, typeStart, name, assembly).
- **GetName(image)**: Lấy tên image.
- **GetFileName(image)**: Lấy tên file (giống GetName).
- **GetAssembly(image)**: Lấy assembly pointer.
- **GetEntryPoint(image)**: Lấy entry point method (nếu có).
- **GetCorlib()**: Lấy corlib image.
- **GetNumTypes(image)**: Lấy số types trong image.
- **GetType(image, index)**: Lấy type theo index.
- **GetTypes(image, exportedOnly)**: Lấy danh sách types, lọc exported nếu cần.
- **IsExported(type)**: Kiểm tra visibility (public hoặc nested public).
- **Class(image, namespace, name)**: Tìm class theo namespace và name, dùng hash table cache.
- **FromTypeNameParseInfo(image, parseInfo, ignoreCase)**: Tìm class từ parse info, hỗ trợ exported types.
- **GetExecutingImage()**: Lấy image đang chạy từ stack frames.
- **GetCallingImage()**: Lấy image gọi từ stack frames.
- **IsSystemType(klass)**: Kiểm tra System.Type.
- **IsSystemReflectionAssembly(klass)**: Kiểm tra System.Reflection.Assembly.
- **InitNameToClassHashTable(image, key)**: Khởi tạo hash table để tìm kiếm nhanh.
- **AddNestedTypesToHashTable(image, handle, namespace, parentName)**: Thêm nested types vào hash.
- **InitNestedTypes(image)**: Khởi tạo nested types cho image.
- **GetCachedResourceData(image, name)**: Lấy resource data từ cache.
- **ClearCachedResourceData()**: Xóa cache resource.

## Ví dụ sử dụng

```lua
local Image = require("Image")
local corlib = Image.GetCorlib()
local klass = Image.Class(corlib, "System", "Int32")
print(klass:GetName())  -- "Int32"
local types = Image.GetTypes(corlib, true)  -- Chỉ exported types
```

## Lưu ý

- Cache `__cache` và `nameToClassHashTable` để tối ưu tìm kiếm.
- Hỗ trợ nested types và exported types.
- Sử dụng `Il2Cpp.il2cpp_stack_frames` để lấy executing/calling image.