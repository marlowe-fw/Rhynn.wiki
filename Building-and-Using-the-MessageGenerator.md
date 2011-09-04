This guide uses Windows and Visual Studio 2010 as the example platform. The MessageGenerator should build equally well on other platforms.

## Install Qt Libraries
You need to install the Qt development libraries on your system. Qt is a cross-platform GUI toolkit similar to GTK.
Download the libraries, for Windows / Visual Studio you find them here: http://qt.nokia.com/downloads/windows-cpp-vs2008.
Install to a location you remember.

## Define Environment Variable
Add an environment variable named QTDIR which points to the Qt top level directory (it contains lib and include folders).

## Build the QMySQL Module
The MessageGenerator relies on Qt's MySQL module. We need to build it first.
This assumes libmysql.lib is in your system. If you installed MySQL along with the Server build guide, you should have it.

Open a command prompt and change to this directory:  
`%QTDIR%\src\plugins\sqldrivers\mysql`

Invoke qmake (the QTDIR/bin directory should be on your path) to build makefiles as stated below. This assumes MYSQLDIR is an environment variable pointing to the MySQL directory which contains lib and include folders (note libmysql.lib might also be under lib/opt for older versions or on other systems).  
`qmake "INCLUDEPATH+=%MYSQLDIR%\include" "LIBS+=%MYSQLDIR%\lib\libmysql.lib" mysql.pro`

Build the QMySQL module using  
`nmake Release`  
`nmake Debug`

If you get an error on Windows it might be because you have spaces in the MYSQLDIR path. If that is the case, make sure you invoke the qmake command above again with the 8.3 windows path names.
You can find out the 8.3 name of a directory by using the dir /x command, for instance:
`dir /x C:\` will list all directories under C: in the 8.3 format.  
Using these names, you qmake command could look something like this:  
`qmake -win32 "INCLUDEPATH+=C:\Progra~1\MySQL\MYSQLS~1.1\include" "LIBS+=C:\Progra~1\MySQL\MYSQLS~1.1\lib\libmysql.lib" mysql.pro`  
Then repeat the make steps stated above and see if it builds.

Once the library files have been stored to the Release and Debug folders under %QTDIR%\src\plugins\sqldrivers\mysql, you should copy them (.lib and .dll) to %QTDIR%\plugins\sqldrivers\mysql (note, no "src" in this path).

Qt will then automatically locate the mysql driver.

