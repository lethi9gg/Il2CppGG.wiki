# Cấu trúc Dự án

Cấu trúc thư mục Il2CppGG như sau:

- **Androidinfo.lua**: Helper lấy thông tin thiết bị Android (platform, SDK) để xử lý fix pointers cho Android SDK >=30.
- **buildLT9.lua**: Script build để bundle tất cả modules thành file `build/Il2CppGG.lua`.
- **Class.lua**: Xử lý Il2Cpp classes, hỗ trợ cache, tìm kiếm theo tên/index, lấy thông tin (name, namespace, fields, methods, interfaces).
- **Field.lua**: Xử lý fields, lấy/đặt giá trị instance/static, kiểm tra type/access.
- **Il2Cpp.lua**: Module cốt lõi, định nghĩa types, flags, enums, xử lý pointers, align, và UTF8 strings.
- **Image.lua**: Xử lý images/assemblies, lấy types/classes, hỗ trợ corlib và exported types.
- **init.lua**: Điểm vào khởi tạo, tìm metadata, setup header, types, và return API.
- **Meta.lua**: Xử lý metadata, tìm strings, generic containers/parameters, method/parameter definitions.
- **Method.lua**: Xử lý methods, lấy params/return type, kiểm tra instance/static/generic.
- **Object.lua**: Tìm/filter đối tượng trong bộ nhớ, hỗ trợ REGION_ANONYMOUS và fix Android SDK >=30.
- **Struct.lua**: Định nghĩa structs version-specific (Header, Type, Class, MethodInfo, Generic, v.v.).
- **Type.lua**: Xử lý types, từ address/index, kiểm tra (reference/struct/enum/array), lấy name/size/token.
- **Universalsearcher.lua**: Tìm metadata và Il2CppMetadataRegistration trong bộ nhớ.
- **Version.lua**: Phát hiện phiên bản Il2Cpp và chọn structs phù hợp.
- **build/Il2CppGG.lua**: File bundle, sẵn sàng sử dụng trong GameGuardian.