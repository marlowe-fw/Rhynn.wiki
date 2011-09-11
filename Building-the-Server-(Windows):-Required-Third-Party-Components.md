If you are on Linux, see [Building the Server (Linux)](https://github.com/marlowe-fw/Rhynn/wiki/Building-the-Server (Linux\):-Required-Third-Party-Components)

If you have already set up the third-party components on your system, read how to [build the server sources](https://github.com/marlowe-fw/Rhynn/wiki/Building-the-Server (Windows\)).

In order to compile some parts of the server, you will need to have these tools and libraries on your system:

* [MySQL](http://www.mysql.com): Database Server for storing all Rhynn data
* [mysql++](http://tangentsoft.net/mysql++/): C++ wrapper library for the low-level mysql C-API
* [Boost C++ Library](http://www.boost.org/): Powerful utility library

### MySQL Community Server and Development Files

Download MySQL Community Server: http://dev.mysql.com/downloads/mysql/  
If not already present on your system, install MySQL Community Server with default settings or as you see fit. When you install make sure you install MySQL with include files and libraries when asked. You should be given the option to include them during installation. 
Create an environment variable which points to the MySQL top level directory, e.g. `MYSQLDIR` which contains the `include` and `lib` directories.

Later you are going to reference:

* Lib: `libmysql.lib`
* Lib Dir: `MYSQLDIR/lib`
* Include Dir: `MYSQLDIR/include`

### Boost Setup
Most boost functionality resides in header files. However some modules need to be built before use. The server makes use of the regex module which requires building.

Download: http://sourceforge.net/projects/boost/files/boost

* extract downloaded archive
* create an environment variable named e.g. `BOOSTDIR` which points to the boost top level directory
* in the boost root dir run `bootstrap.bat` / `bootstrap.sh` to build bjam
* build boost itself by invoking `bjam` on the console in the boost directory: 
`bjam --with-regex --toolset=msvc-10.0 --variant=release stage`

**Note:** The `--toolset==msvc-10.0` param will use the Visual Studio 2010 compiler to build boost. if you're using another compiler, specify that in the `--toolset parameter`, see the boost [build documentation](http://www.boost.org/boost-build2/doc/html/bbv2/reference/tools.html#bbv2.reference.tools.compilers) for valid compilers which are supported out of the box.  
The generated libs will be under `BOOSTDIR/stage/lib`

Later you are going to reference:

* Lib: `libboost_regex-vc100-mt-x_xx.lib`
* Lib Dir: `BOOSTDIR/stage/lib`
* Include Dir: `BOOSTDIR`

### mysql++ setup
C++ wrapper for the MySQL C API

Download: http://tangentsoft.net/mysql++/
Unless you find a pre-built version for your system you will have to download the library sources and build those.
The following guide explains how to compile the library files using Visual Studio on Windows, the process is very similar on other systems.

* Unpack the downloaded archive
* create an environment variable named e.g. `MYSQLPPDIR` which points to the mysql++ top level directory
* In Visual Studio open the Visual Studio 2008 Solution and convert to 2010 format if you use VS 2010 (you should be prompted)
* Open the **mysqlpp** project
* Adjust the properties (right-click on project, select properties) for both release and debug configuration as follows:
* Under C++: Additional Include Directories: `%MYSQLPPDIR%\include`
* Under Linker: Additional Library Directories: `%MYSQLPPDIR%\lib`

Build the project, output libraries will be at `%MYSQLPPDIR%\vc2008\Release`, and `%MYSQLPPDIR%\vc2008\Debug`, respectively.

Later you are going to reference:

* Lib: `mysqlpp.lib` or `mysqlpp_d.lib` (debug version)
* Lib Dir: `%MYSQLPPDIR%\vc2008\Release` or `%MYSQLPPDIR%\vc2008\Debug`
* Incldue Dir: `%MYSQLPPDIR%\lib`
* `mysqlpp.dll` / `mysqlpp_d.dll` will later have to be copied into the directory where the server is executed

## Continue
With all the above set up you can now proceed to [build the server sources](https://github.com/marlowe-fw/Rhynn/wiki/Building-the-Server (Windows\)).