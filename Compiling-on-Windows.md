#  Install g++ (Mingw64)

1. Download MSys2 here : https://www.msys2.org/
2. In MSys2 console, run `pacman -Syu`
3. Add `C:\msys64\mingw64\bin` to the PATH environment variable 
4. Check g++ version in windows command prompt : `g++ --version` If g++ was installed correctly

# Install CMake

https://cmake.org/

# Install VS Code

1. Install C/C++ Microsoft's extension, and CMake extension.

# Libraries
1. Create a folder that will contain all libraries (here `C:\VCLibs`)
2. Add this folder to the PATH environment variable.
3. Download SDL2 devel version : https://github.com/libsdl-org/SDL/releases/
4. Extract inside `VCLibs` folder.
5. Create a file called "sdl-config.cmake" containing the follow code : 
```
set(SDL2_INCLUDE_DIRS "${CMAKE_CURRENT_LIST_DIR}/include")

# Support both 32 and 64 bit builds
if (${CMAKE_SIZEOF_VOID_P} MATCHES 8)
  set(SDL2_LIBRARIES "${CMAKE_CURRENT_LIST_DIR}/lib/x64/SDL2.lib;${CMAKE_CURRENT_LIST_DIR}/lib/x64/SDL2main.lib")
else ()
  set(SDL2_LIBRARIES "${CMAKE_CURRENT_LIST_DIR}/lib/x86/SDL2.lib;${CMAKE_CURRENT_LIST_DIR}/lib/x86/SDL2main.lib")
endif ()

string(STRIP "${SDL2_LIBRARIES}" SDL2_LIBRARIES)
```