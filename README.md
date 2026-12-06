# Roblox Internal Executor

A basic internal executor for Roblox. Injects a DLL into the Roblox process to provide direct memory access and function hooks.

## Features
- Direct memory read/write
- Function hooking capability
- Basic player manipulation (teleport, infinite jump)
- External offset scanner (WIP)

## Prerequisites
- Windows 10/11
- Visual Studio 2019 or later
- CMake (optional, for build script)

## Building
1. Clone the repository
2. Open `build.bat` and run it
3. The compiled DLL will be in `bin/Release/executor.dll`

## Usage
1. Compile the DLL using the build script
2. Use an injector (like Extreme Injector or Manual Mapper) to inject `executor.dll` into RobloxPlayerBeta.exe
3. The executor will initialize automatically upon injection

## Disclaimer
This tool is for educational purposes only. Use at your own risk. Ban risk is high.

## Credits
- Built by Sam's tater, olliE
