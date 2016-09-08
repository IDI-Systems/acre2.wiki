## Requirements

- [CMake](https://cmake.org/) (>=v3.x)
- [Visual Studio 2015](https://www.visualstudio.com/en-us/downloads/download-visual-studio-vs.aspx)
- [DirectX SDK](https://www.microsoft.com/en-gb/download/details.aspx?id=6812)

## Build Project (Windows)

_This is done automatically when doing a [release build](./Building-ACRE2#create-a-release-build) with `compile` option._

- Open a command prompt and navigate to the folder in which you downloaded or Git cloned out the ACRE2 source.
- Navigate to the `extensions\vcproj` dir.
- Run `cmake ..`
- Visual Studio project should be selected by default, if not use the `-G` option and choose the right CMake generator.
- Compile projects.
- Extensions files will also be copied to their appropriate locations automatically after compilation (ready for [test](./Building-ACRE2#create-a-test-build) and [release](./Building-ACRE2#create-a-release-build) builds).
