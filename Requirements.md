# Yêu cầu Hệ thống

Để sử dụng Il2CppGG, cần đáp ứng các yêu cầu sau:

- **GameGuardian**: 
  - Phiên bản mới nhất, cài đặt trên thiết bị Android.
  - Download tại: [GameGuardian](https://gameguardian.net).
- **Thiết bị**: 
  - Android với quyền root hoặc môi trường ảo (như F1VM, VirtualXposed) để chạy GameGuardian.
  - Hỗ trợ cả x64 và x32 architectures.
- **Ứng dụng Mục tiêu**: 
  - Phải sử dụng Unity Il2Cpp backend (thường gặp ở game mobile).
  - Kiểm tra file `libil2cpp.so` trong ứng dụng.
- **Kiến thức**:
  - **Lua cơ bản**: Hiểu về tables, functions, metatables, và cách sử dụng Lua trong GameGuardian.
  - **Reverse Engineering**: Kiến thức về bộ nhớ, pointers, và Il2Cpp structures (metadata, classes, types).
- **Phụ thuộc**: 
  - Không cần package ngoài, chỉ dựa vào GameGuardian API (gg.searchNumber, gg.getValues, gg.loadResults, v.v.).
- **Phiên bản Il2Cpp**: Hỗ trợ từ v22 đến v31 (xác định qua [[Modules/Version|Version.lua]]).