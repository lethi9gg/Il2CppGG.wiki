# Module Struct.lua

Module defining Il2Cpp data structures by version.

## Description

`Struct.lua` provides struct definitions for Il2Cpp components, with fields filtered by version (min/max) to ensure compatibility.

## Main Structs

- **Il2CppGlobalMetadataHeader**:
  - Fields: sanity, version, stringLiteralOffset, eventsOffset, methodsOffset, typeDefinitionsOffset, etc.
  - Version-specific: attributesInfo (v21-27.2), attributeData (v29+), rgctxEntries (max 24.1).
- **Il2CppType**:
  - Fields: data, type, bits (attrs, num_mod, byref, pinned).
- **Il2CppClass**:
  - Fields: image, gc_desc, name, namespace, byval_arg, this_arg, parent, generic_class, fields, methods, flags, token, counts (method_count, field_count, etc.).
- **MethodInfo**:
  - Fields: methodPointer, name, klass, return_type, parameters, token, flags, etc.
  - Version-specific: virtualMethodPointer (v29+), methodMetadataHandle (v27+).
- **Il2CppGenericContext**: class_inst, method_inst.
- **Il2CppGenericClass**: type/typeDefinitionIndex, context, cached_class.
- **Il2CppGenericInst**: type_argc, type_argv.
- **Il2CppArrayType**: etype, rank, numsizes, numlobounds, sizes, lobounds.
- **Il2CppGenericParameter**: ownerIndex, nameIndex, constraintsStart, constraintsCount, num, flags.
- **Il2CppGenericContainer**: ownerIndex, type_argc, is_method, genericParameterStart.
- **Il2CppMethodDefinition**: nameIndex, declaringType, returnType, parameterStart, token, flags.
- **Il2CppParameterDefinition**: nameIndex, token, typeIndex.

## Notes

- Fields are filtered by version (min/max) to be compatible across Il2Cpp versions.
- Structs are used in [[Modules/Il2Cpp|Il2Cpp.lua]] to create classGG.