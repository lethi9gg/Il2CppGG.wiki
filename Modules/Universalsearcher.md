# Module Universalsearcher.lua

Module tìm kiếm metadata và registration.

## Mô tả

`Universalsearcher.lua` cung cấp các hàm để định vị global metadata và Il2CppMetadataRegistration trong bộ nhớ.

## Các hàm chính

- **FindGlobalMetaData()**: Tìm metaStart và metaEnd của global metadata.
- **Il2CppMetadataRegistration()**: Tìm và khởi tạo Il2CppMetadataRegistration.

## Lưu ý

- Được gọi trong [[Modules/init|init.lua]] để khởi tạo.
- Sử dụng GameGuardian API để search bộ nhớ.