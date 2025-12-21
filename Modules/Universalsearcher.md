# Module Universalsearcher.lua

Module for searching metadata and registration.

## Description

`Universalsearcher.lua` provides functions to locate global metadata and Il2CppMetadataRegistration in memory.

## Main Functions

- **FindGlobalMetaData()**: Finds metaStart and metaEnd of global metadata.
- **Il2CppMetadataRegistration()**: Finds and initializes Il2CppMetadataRegistration.

## Notes

- Called in [[Modules/init|init.lua]] for initialization.
- Uses GameGuardian API for memory search.