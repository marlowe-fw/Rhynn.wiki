If you have already set up the third-party components on your system, read how to [build the server sources](https://github.com/marlowe-fw/Rhynn/wiki/Building-the-Server-(Linux\)).

**Note:** Paths given here reflect Ubuntu conventions but should be identical on most other Linux flavors. If you have problems getting any of the third party components installed, refer to the documentation of the corresponding tool / library.**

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
Unless you find a pre-built version for your system you will have to download the library sources and build those. For Ubuntu you can find pre-packaged versions in the packager manager.

Here is how to build manually:

* Unpack the downloaded archive
* Go to the mysql++ top-level directory and build via:
 * `./configure`
 * `make`
 * `./su`
 * `make install`
* this will install to /usr/local/lib and /usr/local/include/mysql++

When using 3.1.0, you might get a **compile problem** with ssx/genv2.cpp. To fix this, add `#include <string.h>` at the beginning of file ssx/genv2.cpp, see also http://gna.org/bugs/?16372
		
Later you are going to reference:

* Lib: `libmysqlpp.so` under `/usr/local/lib`
* Include files under `/usr/local/include/mysql++`

### Boost Setup
Most boost functionality resides in header files. However some modules need to be built before use. The server makes use of the regex module which requires building.

Download: http://sourceforge.net/projects/boost/files/boost

* extract downloaded archive
* in the boost top level dir run `sudo ./bootstrap.sh --with-libraries=regex` to build bjam. Note that I use sudo because the command assumes that you have write-access to `/usr/local/`. If you can't sudo or if you want to install the files elsewhere, use `./bootstrap.sh --prefix=path/to/installation/prefix` to install in the spcecified location.
* build boost itself by invoking `sudo b2 install` on the console in the boost directory.
* Optional: If you need to use a specific compiler, specify that in the `--toolset parameter`, see the boost [build documentation](http://www.boost.org/boost-build2/doc/html/bbv2/reference/tools.html#bbv2.reference.tools.compilers) for valid compilers which are supported out of the box.  
* the build takes a while, be patient

Later you are going to reference:

* Lib: `libboost_regex.so` under `under /usr/local/lib` unless you changed the destination)
* Include files: under `/usr/local/include/boost` unless you changed the destination)


## Continue
With all the above set up you can now proceed to [build the server sources](https://github.com/marlowe-fw/Rhynn/wiki/Building-the-Server (Linux\)).