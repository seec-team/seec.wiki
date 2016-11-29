## Dependencies

SeeC has a number of external dependencies, namely:
* [LLVM](http://www.llvm.org/) 3.9
* [SeeC-Clang](https://github.com/mheinsen/seec-clang) (a slightly modified version of [Clang](http://clang.llvm.org/)) 3.9
* [ICU](http://site.icu-project.org/)
* [wxWidgets](http://www.wxwidgets.org/) 3.1.0


## Getting LLVM with SeeC-Clang [![Build Status](https://travis-ci.org/seec-team/seec-clang.svg?branch=sc_release_39)](https://travis-ci.org/seec-team/seec-clang)

We are currently building with LLVM 3.9. You can directly download the [LLVM source code](http://llvm.org/releases/3.9.0/llvm-3.9.0.src.tar.xz) for this release. We are going to be building outside of the source tree, and installing LLVM and SeeC-Clang into an intermediate location so that we can use them when building SeeC, so we'll extract the LLVM source code into a subdirectory of our build area:

`buildpath/src/llvm-3.9.src`

Next we need to get the SeeC-Clang source code and place it in:

`buildpath/src/llvm-3.9.src/tools/clang`

The release for 3.9 is available on GitHub [here](https://github.com/seec-team/seec-clang/tree/sc_release_39). You can [download the branch as a ZIP](https://github.com/seec-team/seec-clang/archive/sc_release_39.zip) or clone the repository using Git:

`$` `cd` `buildpath/src/llvm-3.9.src/tools`  
`$` `git` `clone` `https://github.com/seec-team/seec-clang.git` `clang`  
`$` `cd` `clang`  
`$` `git` `checkout` `sc_release_39`


## Building LLVM with SeeC-Clang

When building LLVM, we will install to a subdirectory of our build area, because the installation is only needed to build SeeC, and we don't want to interfere with any existing LLVM/Clang installations. We also pass additional options so that LLVM and Clang build with exception handling, -fPIC, and runtime type information. Exception handling and runtime type information are not used by SeeC itself, but all libraries used by SeeC and SeeC itself must be built with the same settings, and wxWidgets builds more reliably with exception handling and runtime type information enabled, therefore we also enable it for LLVM and Clang.

`$` `mkdir` `-p` `buildpath/build/llvm`  
`$` `cd` `buildpath/build/llvm`  
`$` `cmake` `-G` `"Unix Makefiles"` `-DCMAKE_INSTALL_PREFIX=buildpath/install/llvm` `-DCMAKE_BUILD_TYPE=Release` `-DLLVM_ENABLE_EH=true` `-DLLVM_ENABLE_PIC=true` `-DLLVM_ENABLE_RTTI=true` `buildpath/src/llvm-3.9.src/`  
`$` `make`  
`$` `make` `install`

You can find a list of additional options [in the LLVM documentation](http://llvm.org/docs/CMake.html#frequently-used-cmake-variables).


## Building ICU

If you're building on Linux then your distribution may offer prebuilt ICU development packages. Otherwise you will have to build from source.

If you're building on Mac OS X then you will have to build ICU from source. Get the source from the [ICU site](http://site.icu-project.org/download), extract it to wherever you would like to build ICU, then:

`$` `cd icu/source`  
`$` `chmod +x runConfigureICU configure install-sh`  
`$` `./runConfigureICU MacOSX --enable-static --disable-shared`  
`$` `make`  
`$` `sudo make install`

This should install ICU to `/usr/local`.


## Building wxWidgets

SeeC currently uses version 3.1.0 of the wxWidgets libraries. However, we need a one-line patch (which will be in the next release of wxWidgets). You can get the patched version from [this repository](https://github.com/mheinsen/wxWidgets). When configuring the build we must enable WebView, and we can disable shared libraries (SeeC statically links to wxWidgets). SeeC creates a shared library that statically links in some wxWidgets libraries, so we must compile with `-fPIC`. SeeC uses the C++ flags from the LLVM/Clang build, so we must ensure that wxWidgets is built with the same visibility settings: currently this means that we need to specify `-fvisibility-inlines-hidden`, but you can check that this matches your build of LLVM/Clang by running `llvm-config --cxxflags`.

We also disable some unused features (libtiff and regex) and enable wxWidgets' use of the STL.

`$` `mkdir` `-p` `buildpath/build/wxWidgets`  
`$` `cd` `buildpath/build/wxWidgets`  
`$` `buildpath/src/wxWidgets/configure` `--disable-shared` `--enable-webview` `CFLAGS="-fPIC"` `CXXFLAGS="-std=c++11 -fPIC -fvisibility-inlines-hidden"` `--without-libtiff` `--without-regex` `--enable-stl` `--prefix=buildpath/install/wxWidgets`  
`$` `make` `-j4`  
`$` `make` `install`

For Mac OS X, we also need to specify that we want the build to use Cocoa, and to build using Clang in C++11 mode with libc++.

`$` `mkdir` `-p` `buildpath/build/wxWidgets`  
`$` `cd` `buildpath/build/wxWidgets`  
`$` `buildpath/src/wxWidgets/configure` `--with-osx_cocoa` `--with-macosx-version-min=10.7` `--disable-shared` `--enable-webview`  `--without-libtiff` `--without-regex` `--enable-stl` `--prefix=buildpath/install/wxWidgets` `CC="clang"` `CXX="clang++"` `CXXFLAGS="-fPIC -std=c++11 -stdlib=libc++ -fvisibility-inlines-hidden"` `OBJCXXFLAGS="-fPIC -std=c++11 -stdlib=libc++ -fvisibility-inlines-hidden"` `LDFLAGS="-stdlib=libc++"`  
`$` `make` `-j4`  
`$` `make` `install`


## Getting SeeC [![Build Status](https://travis-ci.org/seec-team/seec.svg?branch=master)](https://travis-ci.org/seec-team/seec)

Currently there are no releases of SeeC's source code. We can get the latest source code by cloning the GitHub repository:

`$` `cd` `buildpath/src`  
`$` `git` `clone` `https://github.com/mheinsen/seec.git` `seec`  
`$` `git` `submodule` `update` `--init` `--recursive`


## Building SeeC

Now that we have all of SeeC's dependencies, we can build SeeC itself. SeeC uses CMake to create build files. The CMake system needs to be given the path to each of the dependencies. If no path is provided for a dependency then the build script will look in a default location (typically `/usr`).

`$` `mkdir` `-p` `buildpath/build/seec`  
`$` `cd` `buildpath/build/seec`  
`$` `cmake` `-DCMAKE_BUILD_TYPE=Release` `-DLLVM_DIR=buildpath/install/llvm/share/llvm/cmake` `-DWX_INSTALL=buildpath/install/wxWidgets` `-DICU_INSTALL=path/to/icu/install` `buildpath/src/seec`  
`$` `make`  
`$` `make install`

On Linux systems with Debian-style Multiarch support, SeeC's CMake script will attempt to automatically select the Multiarch by querying `/usr/bin/dpkg-architecture`. If this fails, or you wish to override it, then you can manually specify the property `MULTIARCH` like so: `-DMULTIARCH=x86_64-linux-gnu`.


### Additional options.

The following preprocessor definitions affect SeeC's build.

* `SEEC_USER_ACTION_RECORDING` Enables SeeC's user action recording feature.
* `SEEC_SHOW_DEBUG` Show a debug log window in the trace viewer.
