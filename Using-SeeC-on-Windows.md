SeeC's support for Windows is experimental. SeeC is not yet tested on Windows to the same extent as it is tested on Linux and OS X. That said, both the compiler and trace viewer have been used successfully on Windows, at least for simple programs.

## Compiling and executing programs with MinGW-w64

SeeC's compiler does not contain everything that is needed to compile and link a program on Windows.
In this section we will use [Mingw-w64](http://mingw-w64.org/doku.php) to enable SeeC to compile programs.
You can download the [Windows installation package for Mingw-w64 from here](http://mingw-w64.org/doku.php/download/mingw-builds).

With both Mingw-w64 and SeeC installed, we have everything needed to compile programs from the Windows Command Prompt.
However, the Command Prompt also needs to be able to find the Mingw-w64 and SeeC tools,
meaning that the `bin` directories for both packages need to be in the `PATH` environment variable.

The path to Mingw-w64's `bin` directory will depend on the version of Mingw-w64 that was installed (e.g. the GCC version used, whether it was 64-bit, the exception handling model used, etc.).
By default the path will be of the form `C:\mingw-w64\VERSION\mingw64\bin`, where `VERSION` describes a particular Mingw-w64 version.
You can browse to `C:\mingw-w64` to check the version that you have installed.
The version I currently have installed is `x86_64-4.9.2-win32-seh-rt_v4-rev2`, thus the complete path to the `bin` directory for this version is `C:\mingw-w64\x86_64-4.9.2-win32-seh-rt_v4-rev2\mingw64\bin`.

SeeC's default installation directory is `C:\Program Files (x86)\SeeC\SeeC` and thus the path to SeeC's `bin` directory is `C:\Program Files (x86)\SeeC\SeeC\bin`.
If you installed SeeC in an alternative location, then you will have to find the appropriate path.

Within a Windows Command Prompt, we will add both paths to the `PATH` environment variable as follows:  
`set PATH=%PATH%;C:\mingw-w64\x86_64-4.9.2-win32-seh-rt_v4-rev2\mingw64\bin;C:\Program Files (x86)\SeeC\SeeC\bin`  
Note that we include the existing value of `PATH` in our new value by using `%PATH%`,
each individual path is separated by a semicolon (`;`),
and the Mingw-w64 path appears _before_ SeeC's path.

Because this is somewhat tedious, you might like to create a batch file to automatically set the PATH environment variable and then leave the Command Prompt open.
You can do this by creating a file with the extension `.bat` containing the following:  
`cmd /k set PATH=%PATH%;C:\mingw-w64\x86_64-4.9.2-win32-seh-rt_v4-rev2\mingw64\bin;C:\Program Files (x86)\SeeC\SeeC\bin`

With the `PATH` environment variable set appropriately, `seec-cc` should automatically find and use the required Mingw-w64 files.
You should be able to [compile and execute programs as described here](Compiling-and-executing-programs).
A minimal example:  
`seec-cc -std=c99 -o test.exe test.c`  
`test`  
`seec-view test.seec`

Note that SeeC's `bin` directory must be in the `PATH` environment variable when executing programs that were compiled by SeeC (e.g. when executing `test` in the above example).
This is because these programs use a dynamically linked library that is provided in SeeC's `bin` directory.
If the compiler does not function as expected (e.g. it does not find header files from the C standard library), it might be failing to find the required files from the Mingw-w64 installation.
Please post an issue or email [mheinsen](https://github.com/mheinsen) describing your problem.

## Viewing programs

If you installed SeeC using the installer (MSI), then `.seec` files should automatically be associated with the trace viewer. If you are using SeeC from a Command Prompt, then you should also be able to open the trace viewer on a particular file like so (where `myfile.seec` is the name of the trace file that you wish to open):  
`seec-view` `myfile.seec`

For the graph display of `seec-view` to work, you will need the Graphviz package installed.
You can [download Windows packages of Graphviz from here](http://www.graphviz.org/Download_windows.php).
You can set the location of Graphviz's `dot.exe` through SeeC's preferences menu.

1. In the SeeC Trace Viewer, Click _Edit_, then _Preferences_.
2. In the Preferences menu, Click on _Graph_.
3. Select the location of the `dot.exe` (it should be in `graphviz\bin\dot.exe`).
4. This change will take effect the next time you start the SeeC Trace Viewer.

