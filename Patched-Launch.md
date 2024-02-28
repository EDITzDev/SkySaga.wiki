# Patched Launch
The Patched Launch tool is an executable and DLL which patches the SkySaga client.

![image](https://github.com/EDITzDev/SkySaga/assets/7481152/c81df681-5893-4900-8611-3748a9a7031f)

# Features & Patches
 - Allocates a new console to view logs.
 - [NOP](https://wikipedia.org/wiki/NOP_(code)) code to prevent lowering log level.

# Prerequisites
 - MSVC v143 build tools
 - Visual Studio 17.8 or later

# Usage
1. Compile the `PatchedLaunch.sln` project with Visual Studio.
2. Copy the `PatchedLaunch.exe` and `Patches.dll` to the same directory as `SkySaga.exe`.
3. Launch the `PatchedLaunch.exe`