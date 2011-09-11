The server sources depend on some third-party libraries. When running the server, you will also need to have the MySQL Community Server installed. **Before you proceed with compiling the server make sure you have the libraries set up as mentioned in the [Third-Party Components Setup Guide](https://github.com/marlowe-fw/Rhynn/wiki/Building-the-Server-(Linux\):-Required-Third-Party-Components)**.

## Platform
The instructions mentioned here use Linux there is also a separate Windows guide available in the wiki, see [Building the Server (Windows)](https://github.com/marlowe-fw/Rhynn/wiki/Building-the-Server (Windows\):-Required-Third-Party-Components)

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

## Install Premake
I use Premake to build makefiles on Linux systems. If you want to use your favorite IDE, the process should be easily transferable since the premake script details the dependencies very clearly.

* Get premake from http://industriousone.com/premake/download
* Unpack it to a directory of your choice, I will refer to this directory as PREMAKE-DIR.

## The premake4.lua script

The server sources come with the a Lua configuration script for premake, `Rhynn/server/MinServer/premake4.lua`. If you don't find this file in your sources, they may be outdated, update via git, or download from github. Here are the current contents of this file:

	solution "FWServer"	
		language "C++"	
		configurations {"Release","Debug"}
		linkoptions {"-lrt"}

	
		flags {"ExtraWarnings"}

		configuration "Release"
			flags {"OptimizeSpeed"}

		configuration "Debug"
			defines {"_DEBUG","DEBUG"}
			flags {"Symbols"}		


						
		project "MinServer"	
			location "./MinServer"
			kind "SharedLib"
			targetname "rhynn-minserver"		
			files {
				"./MinServer/**.h","./MinServer/**.cpp"
			}
			postbuildcommands {"cp -f ../librhynn-minserver.so /usr/lib"}


		project "FWUtil"	
			location "./FWUtil"
			kind "SharedLib"
			targetname "rhynn-fwutil"		
			includedirs {
				"/usr/include/mysql",
				"/usr/local/include/mysql++",
			}
			files {
				"./FWUtil/**.h","./FWUtil/**.cpp"
			}
			postbuildcommands {"cp -f ../librhynn-fwutil.so /usr/lib"}

		project "FWWorld"
			location "./FWWorld"	
			kind "SharedLib"
			targetname "rhynn-fwworld"		
			includedirs {
				"./FWUtil",
				"/usr/include/mysql",
				"/usr/local/include/mysql++",
			}
			libdirs {
				"/usr/local/lib"
			}
			links {
				"FWUtil",
				"mysqlpp",			
				"mysqlclient",
				"boost_regex"
			}
			files {
				"./FWWorld/**.h","./FWWorld/**.cpp"
			}	
			postbuildcommands {"cp -f ../librhynn-fwworld.so /usr/lib"}


		project "FWServer"
			kind "SharedLib"
			location "./FWWServer"
			targetname "rhynn-fwserver"		
			includedirs { 
				"./MinServer",
				"./FWUtil",
				"./FWWorld",
				"/usr/include/mysql",
				"/usr/local/include/mysql++",
				"/usr/local/include"
			}
			libdirs {
				"/usr/local/lib"
			}
			links {
				"MinServer",			
				"FWUtil",
				"FWWorld",
				"mysqlclient",	
				"mysqlpp",			
				"boost_regex"
			}
			files {
				"./FWServer/**.h","./FWServer/**.cpp"
			}
			postbuildcommands {"cp -f ../librhynn-fwserver.so /usr/lib"}

		project "FWServerLauncher"	
			kind "ConsoleApp"
			location "./FWServerLauncher"
			targetdir "."
			targetname "ServerStart"
			includedirs { 
				"./FWUtil",
				"./MinServer",
				"./FWWorld",
				"./FWServer",
				"/usr/include/mysql",
				"/usr/local/include/mysql++",
				"/usr/local/include"
			}
			libdirs {
				"/usr/local/lib"
			}
			links {
				"MinServer",			
				"FWUtil",
				"FWWorld",
				"FWServer",
				"mysqlclient",			
				"mysqlpp",			
				"boost_regex"
			}
			files {
				"./FWServerLauncher/**.h","./FWServerLauncher/**.cpp"
			}
		
	
		project "FWShutdown"
			kind "ConsoleApp"
			location "./FWShutdown"	
			targetdir "."
			targetname "ServerStop"
			includedirs {
				"./MinServer"
			}
			libdirs {
				"/usr/local/lib"
			}
			links {
				"MinServer",
			}
			files {
				"./FWShutdown/**.h","./FWShutdown/**.cpp"
			}


What seems like a lot of information is really just a breakdown of all the sources into sub-projects which are compiled into libraries. Read on.

## Generating the Makefile(s)

* On the terminal change your working directory to the `Rhynn/server/MinServer` directory where premake4.lua 
is located
* Invoke `PREMAKE-DIR/premake4 gmake`

Where PREMAKE-DIR is the path to the premake executable, mentioned above. This should generate the master makefile under /Rhynn/server/MinServer and the makefiles for the sub-projects in the corresponding folders (MinServer, FWUtil, FWWorld, FWServer, FWServerLauncher, FWShutdown).

**Remember: Whenever you make changes to premake4.lua, you will have to run premake4 gmake again (this will update your makefiles) before invoking make.**

## Building From the Generated Makefile

If the paths entered in the premake4.lua file are all matching the paths on your system then the make instructions in your makefiles should also be correct. Build the server:

* be sure you are on the terminal under Rhynn/server/MinServer
* invoke `sudo make`

You might get compile errors after above invoking make. These errors are usually due to wrong paths or missing files on your system. See the section "Troubleshooting: Paths and Files" for help.

## Build output

If all goes as planned make will generate the following libraries:

* librhynn-minserver.so
* librhynn-fwutil.so
* librhynn-fwworld.so
* librhynn-fwserver.so

You find these libs under Rhynn/server/MinServer once make has finished. They will also be copied (overwritten) to /usr/lib during the build as defined in the premake4.lua script.

Also, two executables will be generated in the same folder:

* ServerStart
* ServerStop

You can guess what they do.

## Verifying your Executables are Working

* Execute ServerStart and ServerStop, see if they start up. 
* The output for ServerStart should start with "MinServer x.x.x" and a copyright notice. If you see this output the server executable should be fine. Ignore any errors regarding config.txt, database errors or similar.
* The output for ServerStop should be "connecting.. failed" (or success if you happen to have the server running)

If your executables throw linker errors this is probably due to incorrect paths in the premake4.lua file, see section below. You can use `ldd ServerStart` to see which libraries are referenced and if any of them cannot be found. If so, check the next section.

If your files seem fine however, you can move on with the [database and server configuration](https://github.com/marlowe-fw/Rhynn/wiki/Running-the-Server).

## Troubleshooting: Paths and Files

If you get problems I recommend commenting out all the parts of the lua file which are not part of the project which gives you problems. See [multi-line Lua comments](http://www.lua.org/pil/1.3.html). E.g. if you are getting compile problems for the FWWorld project, comment all projects out, except for the FWWorld project. This will help you narrow down the problems.

Also, if you get linker errors use ldd to check if linker dependencies could not be resolved. E.g. run `ldd librhynn-fwworld.so` to see if any dependencies cannot be found.

**Whenever you make changes to premake4.lua, you will have to run premake4 gmake again (this will update your makefiles) before invoking make.**

For the project which gives you problems, check in the lua script if any of the directories mentioned are set to the correct values, adapt whenever these paths are incorrect on your system. Here is the list of the directories in the lua file:

* includedirs
 * `/usr/include/mysql`: The include files for MySQL (mysql.h etc.)
 * `/usr/local/include/mysql++`: The include files for the mysql++ library (mysql++.h etc.)
 * `/usr/local/include`: This is for the boost library include files which are assumed to be under /usr/local/include/boost (the level above the boost directory should be supplied) - if they are elsewhere, adjust accordingly

* libdirs
 * If the files library files for mysql, mysql++, or boost are not to be found under /usr/local/lib, adjust this accordingly for th projects giving you trouble. Note that directories like /usr/lib are usually added to the search path automatically.

## Continue
That's it for building the server. Next step is to [configure and run the server](https://github.com/marlowe-fw/Rhynn/wiki/Running-the-Server).