After [you have built the server](https://github.com/marlowe-fw/Rhynn/wiki/Building-the-Server:-Required-Third-Party-Components) you will be able to run the server with minimal configuration effort.

Again, since this document is a continuation of the [build guide](https://github.com/marlowe-fw/Rhynn/wiki/Building-the-Server:-Required-Third-Party-Components), Windows and Visual Studio 2010 is used as the environment.

## Server Executable
If you followed the [build guide](https://github.com/marlowe-fw/Rhynn/wiki/Building-the-Server:-Required-Third-Party-Components), the server executable should be under Rhynn/server/MinServer/Release and Rhynn/server/MinServer/Debug respectively.

## Library files
When running the server it will need to access libmysql.dll and mysqlpp.dll (mysqlpp_d.dll when you run the debug version).
To make this work one possibility is to copy these .dll files from %MYSQLDIR%/lib and %MYSQLPPDIR%/vc2008/Release (or %MYSQLPPDIR%/vc2008/Debug) to Rhynn/server/MinServer/Release (Rhynn/server/MinServer/Debug).

## Database Initialization
