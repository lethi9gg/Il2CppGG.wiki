# Module Meta.lua

Module xử lý metadata Il2Cpp.

## Mô tả

`Meta.lua` cung cấp API để truy cập và phân tích metadata Il2Cpp, bao gồm strings, generic containers/parameters, và method/parameter definitions.

## Các hàm chính

- **GetPointersToString(name, addList)**: Tìm pointers đến string trong metadata, search byte và pointer, hỗ trợ x64 mask `0xB400000000000000`.
- **GetStringFromIndex(index)**: Lấy string từ index (dùng stringOffset).
- **GetGenericContainer(index)**: Lấy generic container từ index hoặc offset.
- **GetGenericParameter(index)**: Lấy generic parameter từ index hoặc offset.
- **GetMethodDefinition(index)**: Lấy method definition từ index.
- **GetParameterDefinition(index)**: Lấy parameter definition từ index.

## Ví dụ sử dụng

```lua
local Meta = require("Meta")
local str = Meta:GetStringFromIndex(123)
print(str)  -- "System.Int32"
local pointers = Meta.GetPointersToString("System.Int32")
for _, ptr in ipairs(pointers) do
  print(ptr.address)
end
```

## Lưu ý

- Search string dùng `gg.searchNumber` với format byte và pointer.
- Hỗ trợ x64 fix cho Android SDK >=30.
- Đảm bảo set ranges đúng (regionClass).