# Module init.lua

Initialization entry point for Il2Cpp.

## Description

`init.lua` is the initialization entry point for Il2CppGG, setting up metadata, header, types, and returning the main API.

## Main Content

- **Require Il2Cpp**:
  ```lua
  Il2Cpp = require "Il2Cpp"()
  ```
- **Find metadata**: Call `Il2Cpp.Universalsearcher:FindGlobalMetaData()` to get metaStart/metaEnd.
- **Setup Meta**:
  - Set `Il2Cpp.Meta.metaStart`, `metaEnd`.
  - Create `Il2Cpp.Meta.Header` from `Il2CppGlobalMetadataHeader(metaStart)`.
  - Set `regionClass` (REGION_ANONYMOUS for v29.1+, REGION_C_ALLOC for others).
- **Metadata Registration**: Call `Il2Cpp.Universalsearcher.Il2CppMetadataRegistration()`.
- **Process offsets**: Update offsets for `Meta.Header` (stringOffset, typeDefinitionsOffset, etc.).
- **Calculate typeSize**: `typeDefinitionsSize / typeCount`.
- **Setup Type**: Set `Il2Cpp.Type.typeCount` and `type` from metaReg.
- **Return**: Return the Il2Cpp API.

## Note

- This file runs first to initialize the module.
- Ensure `Universalsearcher` is functional to locate metadata.