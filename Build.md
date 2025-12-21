# Build Instructions

To build Il2CppGG into a usable file:

1. **Clone Repository**:
   ```bash
   git clone [https://github.com/lethi9gg/Il2CppGG.git](https://github.com/lethi9gg/Il2CppGG.git)
   cd Il2CppGG

```

2. **Run Build Script**:
* Open GameGuardian on your Android device.
* Load the `buildLT9.lua` file from the project directory.
* Run the script to generate the `build/Il2CppGG.lua` file.


3. **Usage**:
* Load `Il2CppGG.lua` into GameGuardian.
* Initialize the API:
```lua
local Il2Cpp = require("Il2Cpp")()

```




4. **Verification**:
* Ensure the target application is running with the Il2Cpp backend.
* Test with a command like `Il2Cpp.Class("System.Int32")`.



**Notes**:

* The `Il2CppGG.lua` file is a script bundle containing all modules.
* Ensure GameGuardian has permission to access the application's memory.
