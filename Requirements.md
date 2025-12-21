# System Requirements

To use Il2CppGG, the following requirements must be met:

- **GameGuardian**: 
  - Latest version installed on an Android device.
  - Download at: [GameGuardian](https://gameguardian.net).
- **Device**: 
  - Android with root access or a virtual environment (such as F1VM, VirtualXposed) to run GameGuardian.
  - Supports both x64 and x32 architectures.
- **Target Application**: 
  - Must use the Unity Il2Cpp backend (commonly found in mobile games).
  - Verify the existence of the `libil2cpp.so` file in the application.
- **Knowledge**:
  - **Basic Lua**: Understanding of tables, functions, metatables, and using Lua within GameGuardian.
  - **Reverse Engineering**: Knowledge of memory, pointers, and Il2Cpp structures (metadata, classes, types).
- **Dependencies**: 
  - No external packages required; relies solely on the GameGuardian API (gg.searchNumber, gg.getValues, gg.loadResults, etc.).
- **Il2Cpp Versions**: Supported from v22 to v31 (determined via [[Modules/Version|Version.lua]]).
