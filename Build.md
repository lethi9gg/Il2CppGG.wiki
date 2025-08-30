# Hướng dẫn Build

Để build Il2CppGG thành file sử dụng được:

1. **Clone Repository**:
   ```bash
   git clone https://github.com/lethi9gg/Il2CppGG.git
   cd Il2CppGG
   ```
2. **Chạy Build Script**:
   - Mở GameGuardian trên thiết bị Android.
   - Load file `buildLT9.lua` trong thư mục dự án.
   - Chạy script để tạo file `build/Il2CppGG.lua`.
3. **Sử dụng**:
   - Load `Il2CppGG.lua` vào GameGuardian.
   - Khởi tạo API:
     ```lua
     local Il2Cpp = require("Il2Cpp")()
     ```
4. **Kiểm tra**:
   - Đảm bảo ứng dụng mục tiêu đang chạy với Il2Cpp backend.
   - Test với lệnh như `Il2Cpp.Class:From("System.Int32")`.

**Lưu ý**: 
- File `Il2CppGG.lua` là script bundle, chứa tất cả modules.
- Đảm bảo GameGuardian có quyền truy cập bộ nhớ ứng dụng.