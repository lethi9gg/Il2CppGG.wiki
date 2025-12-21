# Il2CppGG Features

Below are the main features of Il2CppGG:

- **Dynamic Il2Cpp Versioning**: Automatically detects and adapts to Il2Cpp versions from v22 to v31, using [[Modules/Version|Version.lua]] and [[Modules/Struct|Struct.lua]].
- **Full Il2Cpp Metadata Support**: Access and analyze global metadata, including headers, strings, types, methods, fields, generics, and assemblies via [[Modules/Meta|Meta.lua]].
- **Class Inspection**: Retrieve class information (name, namespace, parent, fields, methods, interfaces) and inspect generics/nested types via [[Modules/Class|Class.lua]].
- **Type System**: Analyze data types (reference, struct, enum, array, pointer, generic), retrieve names, sizes, tokens, and compare types via [[Modules/Type|Type.lua]].
- **Object Manipulation**: Locate and filter objects in memory, supporting REGION_ANONYMOUS and fixing references for Android SDK >=30 via [[Modules/Object|Object.lua]].
- **Memory Management**: Uses GameGuardian API (gg.searchNumber, gg.getValues, etc.) for secure memory access, handling x64/x32 pointers via [[Modules/Il2Cpp|Il2Cpp.lua]].
- **Caching System**: Caches classes, types, strings, and search results to optimize performance (e.g., Class.__cache, Utf8ToStringCache).
- **Name-based Search**: Search for classes/fields/methods by name, supporting generics, nested types, and exported types via [[Modules/Class|Class.lua]] and [[Modules/Image|Image.lua]].
- **Struct Definitions**: Defines version-specific structures (Header, Type, Class, MethodInfo, Generic, etc.) via [[Modules/Struct|Struct.lua]].
- **Image/Assembly Handling**: Retrieve images, types, and classes from assemblies, supporting corlib and exported types via [[Modules/Image|Image.lua]].
- **Method/Field Operations**: Get/set field values (instance/static), check access modifiers, generics, and parameters via [[Modules/Field|Field.lua]] and [[Modules/Method|Method.lua]].
- **Universal Searcher**: Locate metadata and Il2CppMetadataRegistration in memory via [[Modules/Universalsearcher|Universalsearcher.lua]].
