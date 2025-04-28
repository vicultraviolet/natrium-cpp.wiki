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

Natrium already comes with glm as a submodule, so you don't need to install glm in the sdk

### Linux

Install the following packages:
```
sudo apt install vulkan-tools
sudo apt install libvulkan-dev
sudo apt install vulkan-validationlayers spirv-tools
sudo apt install shaderc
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
Natrium uses the premake5 build system, but here is info if you wish to use a [custom build system](https://github.com/vicultraviolet/natrium-cpp/wiki/Getting-started#custom-build-systems)

You can download premake5 from https://premake.github.io, although you can find premake5 binaries in dependencies/premake/bin/

You can find an example application here: https://github.com/vicultraviolet/natrium-cpp-example

To generate project files, you first need to define a workspace and output directories, e.g.:

```lua
OUTPUT_DIR = "%{cfg.buildcfg}-%{cfg.system}"`

workspace "Example"
    architecture "x64"
    configurations { "dbg", "rel", "dist" }
    startproject "YourProjectName"

    targetdir "bin/%{OUTPUT_DIR}/%{prj.name}/"
    objdir "bin-int/%{OUTPUT_DIR}/%{prj.name}/"

include "natrium-cpp/Natrium-Premake.lua"

project "YourProjectName"
```

# Custom build systems
