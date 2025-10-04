# Module Method.lua

Module xử lý methods Il2Cpp.

## Mô tả

`Method.lua` cung cấp API để làm việc với methods, lấy thông tin params, return type, và kiểm tra đặc tính (instance, static, generic).

## Các hàm chính

- **GetName(method)**: Lấy tên method.
- **GetDeclaringType(method)**: Lấy declaring class.
- **GetReturnType(method)**: Lấy return type.
- **SetValue(method)**: Set return value.
- **GetParamCount(method)**: Lấy số params.
- **GetParam(method)**: Lấy danh sách params (type, name, token), cache.
- **IsInstance(method)**: Kiểm tra không static (METHOD_ATTRIBUTE_STATIC = 0x0010).
- **IsAbstract(method)**: Kiểm tra abstract flag.
- **IsStatic(method)**: Kiểm tra static flag.
- **GetAccess(method)**: Lấy access (private, public, v.v.) từ flags.
- **IsGeneric(method)**: Kiểm tra is_generic.
- **IsGenericInstance(method)**: Kiểm tra is_inflated và không generic.
- **From(addrMethodInfo, addList)**: Tạo method từ address.

## Ví dụ sử dụng

```lua
local Method = require("Method")
local meth = Method:From(0x12345678)
print(meth:GetName())      -- "ToString"
print(meth:IsStatic())     -- false
local params = meth:GetParam()
for i, param in ipairs(params) do
  print(param.name, param.type:GetName())
end

-- Patch Memory
meth:SetValue(9999) -- Set return value: 9999
meth:RestoreValue() -- Off Patch

-- Xem thêm test.lua
```

## Lưu ý

- Parameter offsets thay đổi theo version (31+: 16, <=24: 16, khác: 12).
- Cache params để tối ưu.
- Sử dụng `Il2Cpp.Il2CppFlags.Method` để xử lý flags.