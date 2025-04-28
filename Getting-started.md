# Dependencies

The Natrium repository handles some dependencies as git submodules, so it is important to either clone it recursively:

```
git clone --recursive https://github.com/vicultraviolet/natrium-cpp.git
```

Or init the submodules manually by running:

```
git submodule init
git submodule update
```
## GLFW

### Linux

You will need X11 to build GLFW, so install the following packages:

```
sudo apt install xorg-dev
```

or

```
sudo dnf install libXcursor-devel libXi-devel libXinerama-devel libXrandr-devel
```

or

```
sudo pacman -S libx11
```

## Vulkan

### Windows

Download the Vulkan SDK installer by going to https://vulkan.lunarg.com/sdk/home

In the installer, make sure "Shader Toolchain Debug Symbols - 64 bit" is checked on

![image](https://github.com/user-attachments/assets/9f7b3525-a6eb-4c7f-bd6e-17410ce93181)

_Natrium already comes with glm as a submodule, so you don't need to install glm in the sdk_

### Linux

Install the following packages:
```
sudo apt install vulkan-tools
sudo apt install libvulkan-dev
sudo apt install vulkan-validationlayers spirv-tools
sudo apt install libshaderc-dev
```

or

```
sudo dnf install vulkan-tools
sudo dnf install vulkan-loader-devel
sudo dnf install mesa-vulkan-drivers vulkan-validation-layers-devel
sudo dnf install shaderc
```

or

```
sudo pacman -S vulkan-devel
sudo pacman -S shaderc
```

# Building
Natrium uses [premake5](https://premake.github.io/), a meta build system, which means it's used to generate other build system files like Visual Studio project files or Makefiles, but, you can use the existing premake files as a reference if you wish to use another build system

You can download premake5 from https://premake.github.io, although you can find binaries in `dependencies/premake/bin/`

To generate project files, you first need to define a workspace and output directories, e.g.:

```lua
OUTPUT_DIR = "%{cfg.buildcfg}-%{cfg.system}"

workspace "Example"
    architecture "x64"
    configurations { "dbg", "rel", "dist" }
    startproject "YourProjectName"

    targetdir "bin/%{OUTPUT_DIR}/%{prj.name}/"
    objdir "bin-int/%{OUTPUT_DIR}/%{prj.name}/"

include "natrium-cpp/Natrium-Premake.lua"

project "YourProjectName"
    -- your project info
```

_For more info on the premake files, see https://github.com/vicultraviolet/natrium-cpp-example_

You can generate project files by running, for example:

```
.\natrium-cpp\dependencies\premake\bin\windows\premake5.exe vs2022
```

or

```
./natrium-cpp/dependencies/premake/bin/linux/premake5 gmake
```

Then, just build it by hitting F5 on Visual Studio, running `make config=dbg`, or whatever build system you generated and you should get binaries in the directory you provided!

# Library initialization
To initialize the Natrium library, simply do:

```cpp
Na::Context context = Na::Context::Initialize();
// do awesome stuff here
context.Shutdown();
```

**IMPORTANT: The context variable should live for the entire duration of the program**

A minimal application of the Natrium library looks like this:

```cpp
#include "Pch.hpp" // your precompiled header
#include "Natrium-Core/Natrium.hpp" // includes all files from Natrium

Na::Logger<> logger{"Example", &std::cout};

int main(int argc, char* argv[])
{
    try {
	Na::Context context = Na::Context::Initialize();

        logger(Na::Trace, "Hello, world!");

	context.Shutdown();
    } catch (const std::exception& e)
    {
	logger.fmt(Na::Fatal, "Unhandled exception reached main! {}", e.what());
	return -1;
    }
    return 0;
}

#if (defined(NA_PLATFORM_WINDOWS) && defined(NA_CONFIG_DIST))
int APIENTRY WinMain(
    HINSTANCE hInst,
    HINSTANCE hInstPrev,
    PSTR cmdline,
    int cmdshow
)
{
	return main(__argc, __argv);
}
#endif 

```

Enjoy!
