# Tính năng của Il2CppGG

Dưới đây là các tính năng chính của Il2CppGG:

- **Dynamic Il2Cpp Versioning**: Tự động phát hiện và thích nghi với phiên bản Il2Cpp từ v22 đến v31, sử dụng module [[Modules/Version|Version.lua]] và [[Modules/Struct|Struct.lua]].
- **Full Il2Cpp Metadata Support**: Truy cập và phân tích metadata toàn cục, bao gồm header, strings, types, methods, fields, generics, và assemblies thông qua [[Modules/Meta|Meta.lua]].
- **Class Inspection**: Lấy thông tin lớp (name, namespace, parent, fields, methods, interfaces) và kiểm tra generics/nested types qua [[Modules/Class|Class.lua]].
- **Type System**: Phân tích kiểu dữ liệu (reference, struct, enum, array, pointer, generic), lấy tên, kích thước, token, và so sánh types qua [[Modules/Type|Type.lua]].
- **Object Manipulation**: Tìm và lọc đối tượng trong bộ nhớ, hỗ trợ vùng REGION_ANONYMOUS, fix references cho Android SDK >=30 qua [[Modules/Object|Object.lua]].
- **Memory Management**: Sử dụng GameGuardian API (gg.searchNumber, gg.getValues, v.v.) để truy cập bộ nhớ an toàn, xử lý pointers x64/x32 qua [[Modules/Il2Cpp|Il2Cpp.lua]].
- **Caching System**: Cache classes, types, strings, và kết quả tìm kiếm để tối ưu hiệu suất (ví dụ: Class.__cache, Utf8ToStringCache).
- **Name-based Search**: Tìm classes/fields/methods theo tên, hỗ trợ generics, nested types, và exported types qua [[Modules/Class|Class.lua]] và [[Modules/Image|Image.lua]].
- **Struct Definitions**: Định nghĩa cấu trúc version-specific (Header, Type, Class, MethodInfo, Generic, v.v.) qua [[Modules/Struct|Struct.lua]].
- **Image/Assembly Handling**: Lấy images, types, classes từ assemblies, hỗ trợ corlib và exported types qua [[Modules/Image|Image.lua]].
- **Method/Field Operations**: Lấy/đặt giá trị fields (instance/static), kiểm tra access, generics, và parameters qua [[Modules/Field|Field.lua]] và [[Modules/Method|Method.lua]].
- **Universal Searcher**: Tìm metadata và Il2CppMetadataRegistration trong bộ nhớ qua [[Modules/Universalsearcher|Universalsearcher.lua]].