# Il2CppGG

A powerful toolset for inspecting and manipulating Il2Cpp for GameGuardian, written in Lua.

## 📖 Description

Il2CppGG is a comprehensive toolkit written in Lua for working with Il2Cpp structures within the GameGuardian environment. It provides a full API to analyze and manipulate metadata, classes, methods, fields, data types, and objects in memory.

**Author**: [LeThi9GG](https://github.com/lethi9gg)

## ✨ Features

- **Dynamic Il2Cpp Versioning**: Automatically detects and adapts to Il2Cpp versions from v22 to v31.
- **Full Il2Cpp Metadata Support**: Access and analyze global Il2Cpp metadata.
- **Class Inspection**: Retrieve class information, including fields, methods, and properties.
- **Type System**: Detailed type analysis with support for generics, arrays, and value types.
- **Object Manipulation**: Find and manipulate Il2Cpp objects in memory.
- **Memory Management**: Secure memory access and manipulation via GameGuardian.
- **Caching System**: Optimizes performance through intelligent caching.
- **Name-based Search**: Easily find fields and classes by name.

## 📋 Requirements

- GameGuardian installed on an Android device.
- Target application using the Il2Cpp framework.
- Basic knowledge of Lua programming.

## ⚒️ Build

- In GameGuardian, run the script `buildLT9.lua` --> `build/Il2CppGG.lua`.

## 📂 Project Structure


```

Il2CppGG/
├── core/
│   ├── Il2Cpp.lua (Core module, handles versioning and utilities)
│   ├── Struct.lua (Defines version-specific Il2Cpp structures)
│   ├── Version.lua (Version detection and structure selection)
│   ├── Universalsearcher.lua (Module for locating metadata and key pointers)
│   └── Meta.lua (Module for Il2Cpp metadata)
├── api/
│   ├── Class.lua (Module for Il2Cpp classes)
│   ├── Field.lua (Module for Il2Cpp fields)
│   ├── Method.lua (Module for Il2Cpp methods)
│   ├── Type.lua (Module for Il2Cpp types)
│   ├── Image.lua (Module for Il2Cpp images/assemblies)
│   ├── Object.lua (Module for memory object manipulation)
│   └── Param.lua (Parameter operations module)
├── utils/
│   ├── Androidinfo.lua (Helper for Android device information)
│   ├── Hook.lua (Memory hooking for modification and reverse engineering)
│   ├── Patch.lua (Memory Patch)
│   └── Dump.lua (Class dumping to C# format)
├── build/
│   └── Il2CppGG.lua (Bundled, production-ready script)
├── buildLT9.lua (Build script to bundle modules)
├── init.lua (Entry point for development)
└── test.lua (Usage examples for hooking and dumping)

```

For general use, you only need the `build/Il2CppGG.lua` file. Other files are for development and contribution.

## 📝 Notes

- This tool is designed for educational and research purposes.
- Some features may require specific Il2Cpp versions.
- Always be careful when modifying memory in a running application.
- Use features responsibly and only on applications you own or have permission to analyze.

## 👤 Author

**LeThi9GG**

## 🤝 Contributing

Contributions, bug reports, and feature requests are welcome! Please check the [[issues|https://github.com/lethi9gg/Il2CppGG/issues]] page.

## 📄 License

This project is licensed for educational and research purposes. Please respect the terms of use of any application you analyze using this tool.

---

**Disclaimer**: This tool is for educational purposes only. Use responsibly and only on applications you own or have permission to analyze.