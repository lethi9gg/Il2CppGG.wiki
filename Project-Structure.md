# Project Structure

The Il2CppGG directory structure is as follows:

- **Androidinfo.lua**: Android device information helper (platform, SDK) used to handle pointer fixes for Android SDK >=30.
- **buildLT9.lua**: Build script to bundle all modules into a single `build/Il2CppGG.lua` file.
- **Class.lua**: Handles Il2Cpp classes, supporting caching, name/index search, and metadata retrieval (name, namespace, fields, methods, interfaces).
- **Field.lua**: Handles fields, including getting/setting instance/static values and checking type/access.
- **Il2Cpp.lua**: Core module defining types, flags, enums, pointer handling, alignment, and UTF8 strings.
- **Image.lua**: Handles images/assemblies, retrieving types/classes, and supporting corlib and exported types.
- **init.lua**: Initialization entry point that locates metadata, sets up headers/types, and returns the API.
- **Meta.lua**: Handles metadata, finding strings, generic containers/parameters, and method/parameter definitions.
- **Method.lua**: Handles methods, retrieving parameters/return types, and checking instance/static/generic status.
- **Object.lua**: Finds and filters objects in memory, supporting `REGION_ANONYMOUS` and Android SDK >=30 fixes.
- **Struct.lua**: Defines version-specific structs (Header, Type, Class, MethodInfo, Generic, etc.).
- **Type.lua**: Handles types via address/index, checking categories (reference, struct, enum, array), and retrieving name/size/token.
- **Universalsearcher.lua**: Locates metadata and `Il2CppMetadataRegistration` within memory.
- **Version.lua**: Detects the Il2Cpp version and selects the appropriate structures.
- **build/Il2CppGG.lua**: Bundled production file, ready for use in GameGuardian.