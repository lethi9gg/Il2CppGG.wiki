# Il2CppGG Wiki

**Repository:** [https://github.com/lethi9gg/Il2CppGG](https://github.com/lethi9gg/Il2CppGG)  
**Author:** LeThi9GG   
**License:** MIT (or as specified in repository)

Il2CppGG is a powerful Lua-based framework designed for GameGuardian on Android, providing advanced tools for interacting with Unity Il2Cpp games. It supports metadata parsing, class/field/method introspection, memory patching, hooking, object finding, and C# style dumping.

The framework automatically detects Unity Il2Cpp versions (v22 to v31) and handles both 32-bit and 64-bit architectures.

## Table of Contents

- [Installation & Setup](#installation--setup)
- [Initialization](#initialization)
- [Core Concepts](#core-concepts)
- [API Reference](#api-reference)
  - [Il2Cpp Global Functions](#il2cpp-global-functions)
  - [Image API](#image-api)
  - [Class API](#class-api)
  - [Field API](#field-api)
  - [Method API](#method-api)
  - [Type API](#type-api)
  - [Param API](#param-api)
  - [Object API](#object-api)
- [Utilities](#utilities)
  - [Patching](#patching)
  - [Hooking](#hooking)
  - [Dumping](#dumping)
- [Examples](#examples)
- [Supported Versions](#supported-versions)
- [Troubleshooting](#troubleshooting)

## Installation & Setup

1. Download the latest release or clone the repository:
   ```bash
   git clone https://github.com/lethi9gg/Il2CppGG.git
   ```

2. For development: Use the folder structure with individual modules. Place all files in the same directory as your script.

3. For production: Use the bundled file `build/Il2CppGG.lua` (generated via `buildLT9.lua`).

4. In your GameGuardian Lua script:
   ```lua
   require("init")  -- For development mode
   -- OR
   -- Load the bundled build.Il2CppGG.lua
   ```

## Initialization

```lua
Il2Cpp({
    log = {
        INFO = true,   -- Enable info logging (default: false)
        WARN = true,
        ERROR = true
    }
})
```

This initializes the framework, detects the Il2Cpp version, locates metadata, and prepares all APIs.

Optional configuration:
- `il2cppStart` / `il2cppEnd`: Manually specify code region.
- `metaStart` / `metaEnd`: Manually specify metadata region.

## Core Concepts

- **Image**: Represents a loaded assembly (e.g., `Assembly-CSharp.dll`).
- **Class**: Represents an Il2Cpp class with namespace and name.
- **Field**: Instance or static field with offset and type.
- **Method**: Function with parameters, return type, and pointer.
- **Type**: Il2Cpp type information (value type, reference, enum, etc.).
- **Object**: Runtime instances of classes in memory.
- **Hooking/Patching**: Modify method behavior, parameters, fields, or calls at runtime.

## API Reference

### Il2Cpp Global Functions

- `Il2Cpp.Image(name)` → Returns Image object or table of all images if name is nil.
- `Il2Cpp.Class(searchParams)` → Find class by address, name, or index.
- `Il2Cpp.Field(searchParams)` → Find field by name or address.
- `Il2Cpp.Method(searchParams)` → Find method by name or address.
- `Il2Cpp.Type(addressOrIndex)` → Create Type object.
- `Il2Cpp.ToHex(value)` → Convert number to hex string.

### Image API

```lua
local assembly = Il2Cpp.Image("Assembly-CSharp")
```

**Methods:**
- `image:GetName()` → Assembly name.
- `image:Class(namespace, className)` → Find class in this image (faster than global search).
- `image:GetCachedResourceData(name)` → Retrieve embedded resource data.

### Class API

```lua
local PlayerClass = Il2Cpp.Image("Assembly-CSharp"):Class(nil, "PlayerScript")
-- OR
local PlayerClass = Il2Cpp.Class("PlayerScript")  -- Global search
```

**Key Methods:**
- `class:GetName()` → Full class name (handles generics like `List<int>`).
- `class:GetNamespace()` → Namespace string.
- `class:GetParent()` → Parent class object.
- `class:GetInstance()` → Find runtime object instances (returns table of objects).
- `class:GetFields()` → Table of all Field objects.
- `class:GetMethods()` → Table of all Method objects (use `GetMethod(name)` for specific).
- `class:GetMethod(name)` → Specific method.
- `class:GetField(name)` → Specific field.
- `class:GetIndex()` → Type definition index (useful for fast lookup).
- `class:Dump(config)` → Dump class to C# source code (see [Dumping](#dumping)).

**Checks:**
- `class:IsValueType()`
- `class:IsEnum()`

### Field API

```lua
local pointsField = PlayerClass:GetField("points")
```

**Properties:**
- `field.name`
- `field.offset` → Instance field offset.
- `field:GetType()` → Type object.
- `field:GetParent()` → Owning class.

**Methods:**
- `field:IsInstance()` → True if not static.
- `field:IsNormalStatic()` → True if readable static field.
- `field:GetValue(obj)` → Get value from instance(s). `obj` can be single object or table.
- `field:SetValue(obj, value)` → Set value on instance(s).

### Method API

```lua
local addPoints = PlayerClass:GetMethod("addPoints")
```

**Properties:**
- `method.name`
- `method.methodPointer` → Native function address.
- `method:GetDeclaringType()` → Owning class.
- `method:GetReturnType()` → Return Type object.
- `method:GetParamCount()`
- `method:GetParam()` → Table of parameter info.

**Patching:**
- `method:SetValue(value)` → Patch return value (e.g., always return false).
- `method:RestoreValue()` → Revert patch.

### Type API

```lua
local typeObj = Il2Cpp.Type(address)
```

**Checks:**
- `Type.IsReference(type)`
- `Type.IsStruct(type)`
- `Type.IsEnum(type)`
- `Type.IsValueType(type)`
- `Type.IsArray(type)`
- `Type.GetArrayInfo(type)` → Element type and rank.

**Info:**
- `type:GetName()`
- `type:GetSize()`

### Param API

Used internally but exposed:
- `param:GetName()`
- `param:GetType()`
- `param:GetToken()`

### Object API

```lua
local objects = Il2Cpp.Object(PlayerClass)  -- Find all instances
-- OR
local objects = PlayerClass:GetInstance()
```

**Static call:**
```lua
Il2Cpp.Object.From({class1, class2, ...})  -- Search multiple classes
```

Handles Android SDK 30+ pointer obfuscation automatically.

## Utilities

### Patching

Simple return value patch:
```lua
method:SetValue(false)      -- Always return false
method:RestoreValue()       -- Revert
```

### Hooking

Advanced hooking via `Hook.lua`:

1. **Hook Field in Method**
   ```lua
   local hook = LateUpdate:field()
   hook:setValues({{offset = points.offset, flags = "int", value = 9999}})
   hook:off()  -- Disable
   ```

2. **Hook Parameter**
   ```lua
   local hook = addPoints:method()
   hook:param({{param = 1, flags = "int", value = 999999}})
   hook:off()
   ```

3. **Hook Method Call**
   ```lua
   local hook = LateUpdate:call()(addPoints)
   hook:setValues({{param = 1, flags = "int", value = 999}})
   hook:off()
   ```

### Dumping

Dump class to C# file:
```lua
local cs = PlayerClass:Dump({
    DumpField = true,
    DumpProperty = true,
    DumpMethod = true,
    DumpFieldOffset = true,
    DumpMethodOffset = true,
    DumpTypeDefIndex = false
})
io.open("PlayerScript.cs", "w"):write(cs):close()
```

Global dump:
```lua
Il2Cpp:Dumper({
    DumpField = true,
    DumpMethod = true,
    DumpFieldOffset = true,
    DumpMethodOffset = true
}, {
    path = "dump.cs",                    -- Output file
    image = {Il2Cpp.Image("Assembly-CSharp")}  -- Optional filter
})
```

## Examples

See `test.lua` in repository for full working example:
- Finding class/image
- Modifying fields
- Patching methods
- Multiple hook types

## Supported Versions

- Unity Il2Cpp versions: 22 → 31 (including 24.x, 27.x, 29.x)
- Android architectures: ARM32 and ARM64
- Tested on Android 8–14 (SDK 26–34)

## Troubleshooting

- **"Metadata file not valid"**: Wrong metadata region. Try manual `metaStart` config.
- **No classes found**: Ensure game uses Il2Cpp (not Mono).
- **Crashes on hook**: Invalid method pointer or protected memory.
- **Obfuscated metadata**: Framework auto-detects and warns.

For issues, open a GitHub issue with game name, Unity version, and error log.

---