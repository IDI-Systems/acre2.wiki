## Requirements

- [CMake](https://cmake.org/) (>=v3.x)
- [Visual Studio 2015](https://www.visualstudio.com/en-us/downloads/download-visual-studio-vs.aspx)
- [DirectX SDK](https://www.microsoft.com/en-gb/download/details.aspx?id=6812)
- [Qt](https://www.qt.io/download-open-source/)
- [lzo](http://www.oberhumer.com/opensource/lzo/) library
- [DirectXTK](https://github.com/Microsoft/DirectXTK) library

## Prepare Libraries

- Place `lzo` library folder into `extensions\src\ACRE2Arma\lib` folder.
- Rename DirectXTK `Src` folder to `directxtk` and place it into `extensions\src\ACRE2Arma\lib` folder (do not remove `directxtk\CMakeLists.txt` already present in that folder).

## Configure Qt

_This will be made automatic in the future._

- Open `extensions\src\ACRE2UI\CMakeLists.txt` and edit the following with your installed Qt path and version:
```cmake
if(USE_64BIT_BUILD)
	set(CMAKE_PREFIX_PATH "C:/Qt/5.7/msvc2015_64")
else()
	set(CMAKE_PREFIX_PATH "C:/Qt/5.7/msvc2015")
endif()
find_package(Qt5Widgets 5.7.0 EXACT REQUIRED)
find_package(Qt5Core 5.7.0 EXACT REQUIRED)
find_package(Qt5Gui 5.7.0 EXACT REQUIRED)
```
- Do **NOT** commit this file (you may add it in your local ignore `.git\info\exclude`).

## Build Project (Windows)

_This is done automatically when doing a [release build](./Building-ACRE2#create-a-release-build) with `compile` option._

- Open a command prompt and navigate to the folder in which you downloaded or Git cloned out the ACRE2 source.
- Navigate to the `extensions\vcproj` dir.
- Run `cmake ..`
- Visual Studio project should be selected by default, if not use the `-G` option and choose the right CMake generator.
- Compile projects.
- Extensions files will also be copied to their appropriate locations automatically after compilation (ready for [test](./Building-ACRE2#create-a-test-build) and [release](./Building-ACRE2#create-a-release-build) builds).
