# Module init.lua

Điểm vào khởi tạo Il2Cpp.

## Mô tả

`init.lua` là điểm khởi tạo cho Il2CppGG, thiết lập metadata, header, types, và trả về API chính.

## Nội dung chính

- **Require Il2Cpp**:
  ```lua
  Il2Cpp = require "Il2Cpp"()
  ```
- **Tìm metadata**: Gọi `Il2Cpp.Universalsearcher:FindGlobalMetaData()` để lấy metaStart/metaEnd.
- **Setup Meta**:
  - Set `Il2Cpp.Meta.metaStart`, `metaEnd`.
  - Tạo `Il2Cpp.Meta.Header` từ `Il2CppGlobalMetadataHeader(metaStart)`.
  - Set `regionClass` (REGION_ANONYMOUS cho v29.1+, REGION_C_ALLOC cho khác).
- **Metadata Registration**: Gọi `Il2Cpp.Universalsearcher.Il2CppMetadataRegistration()`.
- **Xử lý offsets**: Cập nhật offsets cho `Meta.Header` (stringOffset, typeDefinitionsOffset, v.v.).
- **Tính typeSize**: `typeDefinitionsSize / typeCount`.
- **Setup Type**: Set `Il2Cpp.Type.typeCount` và `type` từ metaReg.
- **Return**: Trả về Il2Cpp API.

## Lưu ý

- File này chạy đầu tiên để khởi tạo.
- Đảm bảo `Universalsearcher` hoạt động để tìm metadata.