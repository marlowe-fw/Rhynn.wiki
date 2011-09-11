The server sources depend on some third-party libraries. When running the server, you will also need to have the MySQL Community Server installed. Before you proceed with compiling the server make sure you have the libraries set up as mentioned in the [Third-Party Components Setup Guide](https://github.com/marlowe-fw/Rhynn/wiki/Building-the-Server (Windows\):-Required-Third-Party-Components).

## Platforms and IDEs
The instructions mentioned here use Windows conventions in some places because Visual Studio is used as an example IDE. Why? I think Visual Studio is both popular and one of the best development tools out there and I had to decide on one for the documentation. This guide assumes Visual Studio 2010 which you can get for free in a light version but should work very similar with older versions.  
The server sources should build on Unix-based systems without changes, the build process is pretty much identical. Note however that although development of the server can be done on other systems like Windows, the target environment for the production server is Linux (you can guess why).

## Get the sources
`git clone git://github.com/marlowe-fw/Rhynn.git`

## File Structure and Sub-Components
Once you have cloned / downloaded the server sources you will see that all the server-related sources reside in the `Rhynn/server` sub-folder - big surprise. Below the `Rhynn/server/MinServer` folder, several sub-folders contain components which are meant to be built as libraries which in turn will be used by the server itself:

* **MinServer**: Core networking and low-level messaging implementation with the minimum required functionality
* **FWUtil**: Basic utilities and helpers used throughout the server, common database tasks, file operations, etc.
* **FWWorld**: Classes defining world entities / content, including Database-to-Object mapping (Object-Relational Mapping, ORM)
* **FWServer**: The rhynn server logic, including high-level message handling and game mechanics
* **FWServerLauncher**: Launcher program to actually start the server (resulting from the design choice to compile the FWServer sources as a library)
* **FWShutdown**: Shutdown program to terminate the server when it is running
* **FWWorldGraphics**: Contains the images used in the game (they are streamed to the client)

When you build the server you can ignore the additional folders under `Rhynn/server/MinServer` for the moment.

## Set Environment Variables
I use environment variables which represent certain paths in the instructions further down. You may set up the same variables to follow along:

* Set `MINSERVER_BASE` to point to you `Rhynn/server/MinServer` path
* Set `MYSQLDIR` to point to the MySQL server folder which contains the include and lib directories directly underneath
* Set `MYSQLPPDIR` to point to the mysql++ folder (containing lib and vc2008)
* Set `BOOSTDIR` to point to the boost top level folder (containing boost and stage)

## Visual Studio Solution Setup (similar with other IDEs)
It is sensible to set up all the sub-folders (FWUtil, FWServer etc.) mentioned above as sub-projects of one solution.
The solution will reside under `Rhynn/server/MinServer` which is `MINSERVER_BASE`.

* Create a new Visual Studio solution under `Rhynn/server`:
* New Project
* Other Languages / C++ / Win32 Console
* Solution Name: MinServer
* Location: <your-path-to: Rhynn/server>
* Be sure to **not** check the "Create directory for solution" checkbox
* Empty Project

## Notes for Adding the Sub-Projects
I recommend that the folder structure in the various sub-projects be reflected in the same way in your IDE. That means in Visual Studio, you should add the source files folder by folder and create a filter (a folder in the solution view) for each sub-folder such that you can copy each source file in a sub-folder to its filter equivalent in the VS project.

## Building sources under Rhynn/server/MinServer/MinServer
This is the low-level server core which lays the foundation for the FWServer sources.

### Project and Files
* The project should already exist in the solution if you followed above steps
* Add files under `Rhynn/server/MinServer/MinServer` to the MinServer project in the solution. As mentioned, I recommend you create filters for any sub-folder.

### Project Settings
* Right-click on project - Properties
* Select "All Configurations" on the top
* Under General, select	`Static library`, click on Apply
* Under Librarian/General/Additional Dependencies add `ws2_32.lib`
* Build Debug and Release configuration

## Building sources under Rhynn/server/MinServer/FWUtil
Utilities.

* Add Project to solution / C++ / Win32 Console App / FWUtil / Static Library / No Precompiled header
* Add files under `Rhynn/server/MinServer/FWUtil`
* Build Debug and Release configuration

## Building sources under Rhynn/server/MinServer/FWWorld
Game entity definitions.

### Project and Files
* Add Project to solution / C++ / Win32 Console App / FWWorld / Static Library / No Precompiled header
* Add files under `Rhynn/server/MinServer/FWWorld`

### Project Settings

* Properties, All Configurations:
* Common Properties / Framework and References: Reference the FWUtil project
* Configuration Properties / C++ / General / Additional Include Directories: add these entries:
 * `%BOOSTDIR%`
 * `%MYSQLPPDIR%\lib`
 * `%MYSQLDIR%\include`
 * `%MINSERVER_BASE%\FWUtil`
* Build Debug and Release configuration

## Building sources under Rhynn/server/MinServer/FWServer
Game entity definitions.

### Project and Files
* Add Project to solution / C++ / Win32 Console App / FWServer / Static Library / No Precompiled header
* Add files under `Rhynn/server/MinServer/FWServer`

### Project Settings

* Properties, All Configurations:
* Common Properties / Framework and References: Reference these projects:
 * FWUtil
 * FWWorld
 * MinServer
* Configuration Properties / C++ / General / Additional Include Directories: add these entries:
 * `%BOOSTDIR%`
 * `%MYSQLPPDIR%\lib`
 * `%MYSQLDIR%\include`
 * `%MINSERVER_BASE%\FWUtil`
 * `%MINSERVER_BASE%\FWWorld`
 * `%MINSERVER_BASE%\MinServer`
* Build Debug and Release configuration

## Building sources under Rhynn/server/MinServer/FWServerLauncher
Game entity definitions.

### Project and Files
* Add Project to solution / C++ / Win32 Console App / FWServerLauncher / *Console Application* / Empty Project
* Add files under `Rhynn/server/MinServer/FWShutdown`

### Project Settings

* Properties, All Configurations:
* Common Properties / Framework and References: Reference these projects:
 * FWUtil
 * FWWorld
 * MinServer
 * FWServer
* Configuration Properties / C++ / General / Additional Include Directories: add these entries:
 * `%BOOSTDIR%`
 * `%MYSQLPPDIR%\lib`
 * `%MYSQLDIR%\include`
 * `%MINSERVER_BASE%\FWUtil`
 * `%MINSERVER_BASE%\FWWorld`
 * `%MINSERVER_BASE%\MinServer`
 * `%MINSERVER_BASE%\FWServer`

At this point you will have to reference the libraries in the properties. The actual libraries referenced differ between the debug and release configuration. See noted below where you need to adjust release and debug configuration separately.

* Linker / General / Additional Library Directories
 * `%BOOSTDIR%\stage\lib`
 * for debug: `%MYSQLPPDIR%\vc2008\Debug`, for release: `%MYSQLPPDIR%\vc2008\Release`
 * `%MYSQLDIR%\lib`
* Linker / General / Additional Library Directories / Input / Additional Dependencies
 * for debug: `mysqlpp_d.lib`, for release: `mysqlpp.lib`
 * `libmysql.lib`
 * `libboost_regex-vc100-mt-x_xx.lib` (replace x_xx with the actual version)
* Build Debug and Release configuration

## Building sources under Rhynn/server/MinServer/FWShutdown
Game entity definitions.

### Project and Files
* Add Project to solution / C++ / Win32 Console App / FWShutdown / *Console Application* / Empty Project
* Add files under `Rhynn/server/MinServer/FWShutdown`

### Project Settings

* Properties, All Configurations:
* Common Properties / Framework and References: Reference the MinServer project
* Configuration Properties / C++ / General / Additional Include Directories: add these entries:
 * `%MINSERVER_BASE%\MinServer`
* Build Release configuration

## Continue
That's it for building the server. Next step is to [configure and run the server](https://github.com/marlowe-fw/Rhynn/wiki/Running-the-Server).