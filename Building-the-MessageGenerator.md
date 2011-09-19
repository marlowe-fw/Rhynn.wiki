This guide uses Windows and Visual Studio 2010 as the example platform. The MessageGenerator should build equally well on other platforms.

Before you start, [make sure you have properly set up Qt on your system](https://github.com/marlowe-fw/Rhynn/wiki/Setting-up-Qt).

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

For all header files in the project which define the Q_OBJECT macro (all .h files whose names do not start with `ui_`), add a custom compilation step as follows: Hold CTRL and click all of the header files to select them all at the same time. Then proceed as follows:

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

You can now build the project, release and debug. You should get Linker errors, read on below.

## Add moc_* and ui_* files to the project
The build rules we have set up above make sure that required Qt meta files are automatically built. However, you will need to add those generated files to the project after the first successful build. Add all files which have been newly created (they start with moc_ and ui_) to the project. Make sure to look in sub-folders for those files, too. Once added to the project, all should build and link fine.

## Set up database.config
Copy Rhynn/server/MinServer/FWMessageGenerator/database.config.default to database.config. Edit it to contain your username and password for the MySQL database (schema fws_messages) in the form `username:password`. Note that the file needs to be present in the same folder where the MessageGenerator is executed.  
If you run it from the IDE you do not need to copy the file elsewhere for now.

## Next
Read [Using the MessageGenerator](https://github.com/marlowe-fw/Rhynn/wiki/Using-the-MessageGenerator). This guide shows you how to implement messages and get started with coding.

