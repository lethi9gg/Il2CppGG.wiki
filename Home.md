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
├── Androidinfo.lua (Android device information helper)
├── buildLT9.lua (Module bundling build script)
├── Class.lua (Il2Cpp class module)
├── Field.lua (Il2Cpp field module)
├── Il2Cpp.lua (Core module for versioning and utilities)
├── Image.lua (Il2Cpp image/assembly module)
├── init.lua (Development entry point)
├── Meta.lua (Il2Cpp metadata module)
├── Method.lua (Il2Cpp method module)
├── Object.lua (Memory object manipulation)
├── Struct.lua (Version-specific Il2Cpp structures)
├── Type.lua (Il2Cpp type module)
├── Universalsearcher.lua (Metadata and pointer locator)
├── Version.lua (Version detection and structure selection)
├── Param.lua (Parameter operations module)
├── Hook.lua (Memory hooking for modification and reverse engineering)
├── Patch.lua (Memory Patch)
├── Dump.lua (Class dumping to C# format)
├── test.lua (Usage examples for hooking and dumping)
└── build/
    └── Il2CppGG.lua (Bundled production script)
```

Đối với sử dụng chung, bạn chỉ cần file `build/Il2CppGG.lua`. Các file khác dành cho phát triển và đóng góp.

## 📝 Lưu ý

- Công cụ này được thiết kế cho mục đích giáo dục và nghiên cứu.
- Một số tính năng có thể yêu cầu phiên bản Il2Cpp cụ thể.
- Luôn cẩn thận khi sửa đổi bộ nhớ trong ứng dụng đang chạy.
- Sử dụng các tính năng một cách có trách nhiệm và chỉ trên ứng dụng bạn sở hữu hoặc có quyền phân tích.

## 👤 Tác giả

**LeThi9GG**

## 🤝 Đóng góp

Đóng góp, báo lỗi và yêu cầu tính năng đều được chào đón! Vui lòng kiểm tra trang [[issues|https://github.com/lethi9gg/Il2CppGG/issues]].

## 📄 Giấy phép

Dự án này được cấp phép cho mục đích giáo dục và nghiên cứu. Vui lòng tôn trọng điều khoản sử dụng của bất kỳ ứng dụng nào bạn phân tích bằng công cụ này.

---

**Disclaimer**: Công cụ này chỉ dành cho mục đích giáo dục. Sử dụng có trách nhiệm và chỉ trên ứng dụng bạn sở hữu hoặc có quyền phân tích.
