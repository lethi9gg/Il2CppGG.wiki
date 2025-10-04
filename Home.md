# Il2CppGG

Một bộ công cụ mạnh mẽ để kiểm tra và thao tác Il2Cpp cho GameGuardian, được viết bằng Lua.

## 📖 Mô tả

Il2CppGG là bộ công cụ toàn diện được viết bằng Lua để làm việc với cấu trúc Il2Cpp trong môi trường GameGuardian. Nó cung cấp API đầy đủ để phân tích và thao tác metadata, lớp, phương thức, trường, kiểu dữ liệu và đối tượng trong bộ nhớ.

**Tác giả**: [LeThi9GG](https://github.com/lethi9gg)

## ✨ Tính năng

- **Phiên bản Il2Cpp động**: Tự động phát hiện và thích nghi với phiên bản Il2Cpp từ v22 đến v31.
- **Hỗ trợ Metadata Il2Cpp đầy đủ**: Truy cập và phân tích metadata toàn cục Il2Cpp.
- **Kiểm tra Lớp**: Lấy thông tin lớp, bao gồm trường, phương thức và thuộc tính.
- **Hệ thống Kiểu**: Phân tích kiểu chi tiết với hỗ trợ generics, mảng và kiểu giá trị.
- **Thao tác Đối tượng**: Tìm và thao tác đối tượng Il2Cpp trong bộ nhớ.
- **Quản lý Bộ nhớ**: Truy cập và thao tác bộ nhớ an toàn qua GameGuardian.
- **Hệ thống Cache**: Tối ưu hóa hiệu suất qua cache thông minh.
- **Tìm kiếm dựa trên Tên**: Dễ dàng tìm trường và lớp theo tên.

## 📋 Yêu cầu

- GameGuardian được cài đặt trên thiết bị Android.
- Ứng dụng mục tiêu sử dụng framework Il2Cpp.
- Kiến thức cơ bản về lập trình Lua.

## ⚒️ Build

- Trong GameGuardian, chạy script `buildLT9.lua` --> build/Il2CppGG.lua.

## 📂 Cấu trúc Dự án

```
Il2CppGG/
├── Androidinfo.lua (Helper cho thông tin thiết bị Android)
├── buildLT9.lua (Script build để bundle modules)
├── Class.lua (Module cho lớp Il2Cpp)
├── Field.lua (Module cho trường Il2Cpp)
├── Il2Cpp.lua (Module cốt lõi, xử lý phiên bản và tiện ích)
├── Image.lua (Module cho hình ảnh/assembly Il2Cpp)
├── init.lua (Điểm vào cho phát triển)
├── Meta.lua (Module cho metadata Il2Cpp)
├── Method.lua (Module cho phương thức Il2Cpp)
├── Object.lua (Module cho thao tác đối tượng bộ nhớ)
├── Struct.lua (Định nghĩa cấu trúc Il2Cpp cụ thể phiên bản)
├── Type.lua (Module cho kiểu Il2Cpp)
├── Universalsearcher.lua (Module để định vị metadata và con trỏ chính)
├── Version.lua (Phát hiện phiên bản và chọn cấu trúc)
├── Hook.lua
├── Patch.lua
└── build/
    └── Il2CppGG.lua (Script đã bundle, sẵn sàng sử dụng)
```

Đối với sử dụng chung, bạn chỉ cần file `build/Il2CppGG.lua`. Các file khác dành cho phát triển và đóng góp.

## 📝 Lưu ý

- Công cụ này được thiết kế cho mục đích giáo dục và nghiên cứu.
- Một số tính năng có thể yêu cầu phiên bản Il2Cpp cụ thể.
- Luôn cẩn thận khi sửa đổi bộ nhớ trong ứng dụng đang chạy.
- Sử dụng các tính năng một cách có trách nhiệm và chỉ trên ứng dụng bạn sở hữu hoặc có quyền phân tích.

## 👤 Tác giả

**LeThi9GG** - Người đam mê reverse engineering Il2Cpp.

## 🤝 Đóng góp

Đóng góp, báo lỗi và yêu cầu tính năng đều được chào đón! Vui lòng kiểm tra trang [[issues|https://github.com/lethi9gg/Il2CppGG/issues]].

## 📄 Giấy phép

Dự án này được cấp phép cho mục đích giáo dục và nghiên cứu. Vui lòng tôn trọng điều khoản sử dụng của bất kỳ ứng dụng nào bạn phân tích bằng công cụ này.

---

**Disclaimer**: Công cụ này chỉ dành cho mục đích giáo dục. Sử dụng có trách nhiệm và chỉ trên ứng dụng bạn sở hữu hoặc có quyền phân tích.
