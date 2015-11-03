### Dependencies
- CMake

    Just download [the installer](http://www.cmake.org/files/v3.2/cmake-3.2.3-win32-x86.exe) and install it wherever you want, make sure one of the "Add to path" radio buttons is checked.

- Boost

    You can either opt to [build](http://www.boost.org/doc/libs/1_58_0/more/getting_started/windows.html#or-build-binaries-from-source) the libraries yourself, but you can just as easily download [prebuilt](http://netcologne.dl.sourceforge.net/project/boost/boost/1.58.0/boost_1_58_0.zip) binaries. 

    Copy the 2nd `boost_1_58_0` folder to `C:\Boost`.

- Qt

    Depending on which compiler you want to use ([mingw](https://en.wikipedia.org/wiki/MSYS) or [msvc](https://en.wikipedia.org/wiki/Visual_C%2B%2B)), you'll need to install a version of Qt that is compatible with your setup. Currently, we're primarily targeting msvc but mingw doesn't require you to install Visual Studio, and there's an [issue](https://github.com/Proj-Ascension/Client/issues/52) with tray icons on mingw. Nevertheless, instructions are exactly the same for both so we will leave the decision up to you.
    - Install the qt version from [this](http://www.qt.io/download-open-source/#section-2) list. (If installing the mingw version, make sure it's checked under Tools->mingw-(version))

- MSVC (if applicable)

    Microsoft has now made C++ build tools separate from Visual Studio, which can be acquired [here](https://www.microsoft.com/en-us/download/details.aspx?id=49512) if you don't wish to install Visual Studio to build. However, if you were so inclined, the [community](http://go.microsoft.com/fwlink/?LinkId=517284) edition compiles just fine, free of charge. You don't need any of the extra features, so feel free to untick everything.

- Project Ascension (duh)
    
    The client team uses git, but if you just want to test the project, you can download a [stable](https://github.com/Proj-Ascension/Client/archive/master.zip) or [unstable](https://github.com/Proj-Ascension/Client/archive/dev.zip) archive of the repo.

## Process

### CLion

0. Install [msysgit](https://git-for-windows.github.io/) and make sure that you tick either the 2nd option or the 3rd option.

1. Open CLion

2. "Check out from version control" -> "Git"

3. Input the Git URL

4. Choose a directory to clone the repo to

5. Open the directory

6. Click play

### Qt Creator

1. Open Qt Creator

2. Open project, navigate to where you unzipped the project & open CMakeLists.txt

3. Run CMake without arguments.

4. Click the play button on the bottom left panel, or press `Ctrl-R`

### Visual Studio

Currently, Visual Studio doesn't natively support CMake projects, so CMake needs to be run externally in order to get the Visual Studio project files.

1. Open CMake GUI

2. Locate the source directory (The root directory containing CMakeLists.txt) and the build directory (The root directory where you would like the binary to be compiled)

3. Click "configure" and choose the correct Visual Studio version from the drop-down menu (ARM builds haven't been tested yet, but x86 & 64 work)

4. After it complains about not finding Qt, click "Add Entry" and add a variable called `CMAKE_PREFIX_PATH` of type `PATH` and direct it to the location where the Qt CMake files are installed (Default: C:\Qt\Qt<version>\<minor version>\msvc<version>\lib\cmake)

5. Click "generate"

6. Open "ProjectAscension.sln" (If it asks you to sign in, you don't need to)

7. Open the Solution Explorer pane and right-click on `ZERO_CHECK` and `ALL_BUILD` and unload each one.

8. `Ctrl-F5` or Debug->Run without debugging.