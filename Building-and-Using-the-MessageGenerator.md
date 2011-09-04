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

## Create and Configure the Project

* Add Project to the MinServer Solution / C++ / Win32 / MessageGenerator / Console Application / Empty Project
* Add the files under Rhynn/server/MinServer/FWMessageGenerator
* I recommend you replicate the folder structure in the project tree (sub-folder UI etc.)
* Right-click / Properties / Select "All Configurations"
 * Configuration Properties / C/C++ / General / Additional Include Directories - add: `%QTDIR%\include`
 * Configuration Properties / C/C++ / General / Preprocessor - add: `QT_GUI_LIB;QT_SQL_LIB;`
 * Configuration Properties / Linker / General / Additional Library Directories - add: `%QTDIR%\lib`					
 * Configuration Properties / Linker / General / Input - add: `qtmain.lib;QtCore4.lib;QtGui4.lib;QtSql4.lib;qsqlmysql4.lib;`



## Add Qt Buildrules
In the sources you will find buildruiles for Qt which simplify the compile process for Qt applications under Visual Studio 2010: See Rhynn/server/MinServer/qt_buildrules. Add them as follows:

* Righ-Click Project / Build Customizations … / Find Existing …
* add `buildrule_qt_ui.target` from Rhynn/server/MinServer/qt_buildrules (if not yet present)
* add `buildrule_qt_qrc.target` from Rhynn/server/MinServer/qt_buildrules (if not yet present)
* Be sure to check the checkbox on both rules to activate them for the project.

For all header files in the project which define the Q_OBJECT macro (all .h files not starting with ui_), add a custom compilation step as follows: Hold CTRL and click all of the header files to select them all at the same time. Then proceed as follows:

* Right-click on any of the selected files, select "Properties"
* Select "All Configurations"
* Under "General" adjust Item Type to "Custom Build Tool"
* Click "Apply"
* On the left you should now see a new entry “Custom Build Tool“, click on this entry and edit as follows:
 * Command Line: `$(QTDIR)\bin\moc.exe "%(FullPath)" -o "%(RootDir)%(Directory)moc_%(Filename).cpp"`
 * Description: `Compiling %(Filename)%(Extension) using MOC`
 * Outputs `%(RootDir)%(Directory)moc_%(Filename).cpp`

For details on this, see also  
http://truth2.wordpress.com/2010/09/04/custom-build-rules-for-qt-under-visual-studio-2010/  
http://truth2.wordpress.com/2008/11/19/qt-visual-studio-setup-and-basic-project/

## Set up database.config
Copy Rhynn/server/MinServer/FWMessageGenerator/database.config.default to database.config. Edit it to contain your username and password for the MySQL database (schema fws_messages) in the form `username:password`. Note that the file needs to be present in the same folder where the MessageGenerator is executed.  
If you run it from the IDE you do not need to copy the file elsewhere for now.

You can now build the project, release and debug.


