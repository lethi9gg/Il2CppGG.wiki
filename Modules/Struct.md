# Module Struct.lua

Module định nghĩa các cấu trúc dữ liệu Il2Cpp theo phiên bản.

## Mô tả

`Struct.lua` cung cấp định nghĩa structs cho các thành phần Il2Cpp, với fields được lọc theo phiên bản (min/max) để đảm bảo tương thích.

## Các Structs Chính

- **Il2CppGlobalMetadataHeader**:
  - Fields: sanity, version, stringLiteralOffset, eventsOffset, methodsOffset, typeDefinitionsOffset, v.v.
  - Version-specific: attributesInfo (v21-27.2), attributeData (v29+), rgctxEntries (max 24.1).
- **Il2CppType**:
  - Fields: data, type, bits (attrs, num_mod, byref, pinned).
- **Il2CppClass**:
  - Fields: image, gc_desc, name, namespaze, byval_arg, this_arg, parent, generic_class, fields, methods, flags, token, counts (method_count, field_count, v.v.).
- **MethodInfo**:
  - Fields: methodPointer, name, klass, return_type, parameters, token, flags, v.v.
  - Version-specific: virtualMethodPointer (v29+), methodMetadataHandle (v27+).
- **Il2CppGenericContext**: class_inst, method_inst.
- **Il2CppGenericClass**: type/typeDefinitionIndex, context, cached_class.
- **Il2CppGenericInst**: type_argc, type_argv.
- **Il2CppArrayType**: etype, rank, numsizes, numlobounds, sizes, lobounds.
- **Il2CppGenericParameter**: ownerIndex, nameIndex, constraintsStart, constraintsCount, num, flags.
- **Il2CppGenericContainer**: ownerIndex, type_argc, is_method, genericParameterStart.
- **Il2CppMethodDefinition**: nameIndex, declaringType, returnType, parameterStart, token, flags.
- **Il2CppParameterDefinition**: nameIndex, token, typeIndex.

## Lưu ý

- Fields được lọc theo version (min/max) để tương thích các phiên bản Il2Cpp.
- Structs được dùng trong [[Modules/Il2Cpp|Il2Cpp.lua]] để tạo classGG.