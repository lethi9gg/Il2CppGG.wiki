# Module Field.lua

Module xử lý fields Il2Cpp.

## Mô tả

`Field.lua` cung cấp API để làm việc với fields, lấy/đặt giá trị (instance/static), kiểm tra type/access.

## Các hàm chính

- **GetName(field)**: Lấy tên field.
- **GetParent(field)**: Lấy parent class.
- **GetOffset(field)**: Lấy offset.
- **GetType(field)**: Lấy type.
- **IsInstance(field)**: Kiểm tra không static (FIELD_ATTRIBUTE_STATIC = 0x0010).
- **IsNormalStatic(field)**: Kiểm tra static, không thread/literal.
- **GetValue(field, obj)**: Lấy value instance từ obj + offset.
- **SetValue(field, obj, value)**: Đặt value instance tại obj + offset.
- **StaticGetValue(field)**: Lấy value static từ static_fields + offset.
- **StaticSetValue(field, value)**: Đặt value static.
- **From(addr_name)**: Tạo field từ address hoặc tên.

## Ví dụ sử dụng

```lua
local Field = require("Field")
local fld = Field:From("m_value")
local objAddr = 0x12345678
local val = fld:GetValue(objAddr)
print(val)
fld:SetValue(objAddr, 100)  -- Đặt value
local staticVal = fld:StaticGetValue()
print(staticVal)
```

## Lưu ý

- Error nếu field không phải instance/static hợp lệ.
- Sử dụng `Il2Cpp.type` để xác định flags cho get/set.
- Tìm field theo tên qua `Meta.GetPointersToString`.