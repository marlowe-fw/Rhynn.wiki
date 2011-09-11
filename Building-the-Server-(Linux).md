The server sources depend on some third-party libraries. When running the server, you will also need to have the MySQL Community Server installed. Before you proceed with compiling the server make sure you have the libraries set up as mentioned in the [Third-Party Components Setup Guide](https://github.com/marlowe-fw/Rhynn/wiki/Building-the-Server:-Required-Third-Party-Components (Linux\)).

## Platform
The instructions mentioned here use Linux.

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

## Premake
I use Premake to build makefiles on Linux systems. If you want to use your favorite IDE, the process should be easily transferable since the premake script details the dependencies very clearly.

* Get premake from http://industriousone.com/premake/download
* Unpack it to a directory of your choice, I will refer to this directory as PREMAKE-DIR.

## The server sources come with the a Lua configuration script for premake (see `Rhynn/server/MinServer/premake4.lua`):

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
				"/usr/local/include"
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

## Continue
That's it for building the server. Next step is to [configure and run the server](https://github.com/marlowe-fw/Rhynn/wiki/Running-the-Server).