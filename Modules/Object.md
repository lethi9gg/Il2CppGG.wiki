# Module Object.lua

Module xử lý việc tìm và thao tác đối tượng Il2Cpp trong bộ nhớ.

## Mô tả

`Object.lua` cung cấp API để tìm, lọc, và xử lý các đối tượng Il2Cpp trong bộ nhớ ứng dụng, sử dụng GameGuardian. Module hỗ trợ vùng bộ nhớ REGION_ANONYMOUS và fix references cho Android SDK >=30.

## Các hàm chính

- **FilterObjects(self, Objects)**:
  - Lọc danh sách đối tượng, chỉ giữ các object có flags 'A' (valid).
  - Hỗ trợ fix references cho Android SDK >=30 bằng cách search QWORD với mask `0xB400000000000000`.
  - Trả về danh sách đối tượng đã lọc.
- **FindObjects(self, ClassAddress)**:
  - Tìm đối tượng từ địa chỉ lớp, set ranges (REGION_ANONYMOUS), search pointer bằng `gg.searchPointer`.
  - Hỗ trợ fix cho Android SDK >=30.
  - Trả về danh sách đối tượng đã lọc qua `FilterObjects`.
- **From(self, ClassesInfo)**:
  - Tìm đối tượng từ danh sách thông tin lớp (`ClassesInfo`), gộp kết quả từ nhiều `FindObjects`.
  - Trả về danh sách tất cả đối tượng.
- **FindHead(Address)**:
  - Tìm header của đối tượng bằng cách kiểm tra ngược lên 1000 offsets (4 bytes mỗi bước).
  - Kiểm tra class info bằng `Class.IsClassInfo`.

## Metatable

- `__call = ObjectApi.From`: Cho phép gọi module như hàm để tìm đối tượng từ `ClassesInfo`.

## Ví dụ sử dụng

```lua
local ObjectApi = require("Object")
-- Tìm đối tượng từ class address
local objects = ObjectApi:From({{address = "0x12345678"}})
for _, obj in ipairs(objects) do
  print(string.format("Object at: 0x%x", obj.address))
end
-- Tìm header
local head = ObjectApi.FindHead(0x12345678)
print(string.format("Header value: 0x%x", head.value))
```

## Lưu ý

- Module sử dụng `gg.loadResults`, `gg.searchPointer`, và `gg.getValuesRange` để tìm kiếm và lọc.
- Fix references (Android SDK >=30) đảm bảo tương thích với hệ thống mới.
- Đảm bảo set ranges đúng (mặc định REGION_ANONYMOUS).