If you have already set up the third-party components on your system, read how to [build the server sources](https://github.com/marlowe-fw/Rhynn/wiki/Building-the-Server-(Linux\)).

In order to compile some parts of the server, you will need to have these tools and libraries on your system:

* [MySQL](http://www.mysql.com): Database Server for storing all Rhynn data
* [mysql++](http://tangentsoft.net/mysql++/): C++ wrapper library for the low-level mysql C-API
* [Boost C++ Library](http://www.boost.org/): Powerful utility library

### MySQL Community Server and Development Files

Download MySQL Community Server: http://dev.mysql.com/downloads/mysql/  
If not already present on your system, install MySQL Community Server with default settings or as you see fit. Also install the MySQL client. You will later need the include files and libraries.

Later you are going to reference:

* Lib: `libmysqlclient.so`, usually under `/usr/lib`
* Include files, usually under `/usr/include/mysql`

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


    Under Ubuntu and others, install via package manager
    Build manually:
	    When using 3.1.0, see compile problem:
		http://gna.org/bugs/?16372
		Add #include <string.h> at the beginning of file ssx/genv2.cpp.

    MySQL++ uses GNU autoconf, so you can build it with the standard
    commands:

    $ ./configure
    $ make
    $ su
    # make install

will install to /usr/local



Later you are going to reference:

* Lib: `mysqlpp.lib` or `mysqlpp_d.lib` (debug version)
* Lib Dir: `%MYSQLPPDIR%\vc2008\Release` or `%MYSQLPPDIR%\vc2008\Debug`
* Incldue Dir: `%MYSQLPPDIR%\lib`
* `mysqlpp.dll` / `mysqlpp_d.dll` will later have to be copied into the directory where the server is executed

### Boost Setup
Most boost functionality resides in header files. However some modules need to be built before use. The server makes use of the regex module which requires building.

Download: http://sourceforge.net/projects/boost/files/boost

* extract downloaded archive
* in the boost top level dir run `sudo ./bootstrap.sh --with-libraries=regex` to build bjam. Note that I use sudo because the command assumes that you have write-access to `/usr/local/`. If you can't sudo or if you want to install the files elsewhere, use `./bootstrap.sh --prefix=path/to/installation/prefix` to install in the spcecified location.
* build boost itself by invoking `sudo b2 install` on the console in the boost directory.
* Optional: If you need to use a specific compiler, specify that in the `--toolset parameter`, see the boost [build documentation](http://www.boost.org/boost-build2/doc/html/bbv2/reference/tools.html#bbv2.reference.tools.compilers) for valid compilers which are supported out of the box.  
* the build takes a while, be patient

Later you are going to reference:

* Lib: `libboost_regex-vc100-mt-x_xx.lib`
* Lib Dir: `BOOSTDIR/stage/lib`
* Include Dir: `BOOSTDIR`



## Continue
With all the above set up you can now proceed to [build the server sources](https://github.com/marlowe-fw/Rhynn/wiki/Building-the-Server).