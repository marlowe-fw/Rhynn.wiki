After [you have built the server](https://github.com/marlowe-fw/Rhynn/wiki/Building-the-Server:-Required-Third-Party-Components) you will be able to run the server with minimal configuration effort.

Again, since this document is a continuation of the [build guide](https://github.com/marlowe-fw/Rhynn/wiki/Building-the-Server:-Required-Third-Party-Components), Windows and Visual Studio 2010 is used as the environment.

## Server Executable
If you followed the [build guide](https://github.com/marlowe-fw/Rhynn/wiki/Building-the-Server:-Required-Third-Party-Components), the server executable should be under Rhynn/server/MinServer/Release and Rhynn/server/MinServer/Debug respectively.

## Library files
When running the server it will need to access libmysql.dll and mysqlpp.dll (mysqlpp_d.dll when you run the debug version).
To make this work one possibility is to copy these .dll files from %MYSQLDIR%/lib and %MYSQLPPDIR%/vc2008/Release (or %MYSQLPPDIR%/vc2008/Debug) to Rhynn/server/MinServer/Release (Rhynn/server/MinServer/Debug).

## Database Initialization
Locate the Rhynn/server/MinServer/_db folder. You should see some .sql files which you have to use to initialize the database to contain required Rhynn data. Here is how:

* Open a command prompt and change the working directory to Rhynn/server/MinServer/_db
* Type the following commands and replace <username> with your appropriate MySQL user name:
 * `mysql  -u <username> -p < init.sql`
 * `mysql  -u <username> -p fw_core < fw_core.sql`
 * `mysql  -u <username> -p fws_messages < fws_messages.sql`

You will be prompted for your password and if the scripts are read into MySQL successfully you should have all the required data. Two database schemas have been created:

* fw_core: contains all actual Rhynn game data
* fws_messages: meta information about network messages (this is used by the MessageGenerator tool)

## Configuration

* Adjust the config file Rhynn/server/MinServer/config.txt:
Change the values under `[database]` settings at the beginning of the file to match your database access settings.
There should be no need to adjust anything else.
* Copy Rhynn/server/MinServer/config.txt AND Rhynn/server/MinServer/config_world.txt into the Rhynn/server/MinServer/Release and Rhynn/server/MinServer/Debug folders
* Create a folder "logs" named logs in the Rhynn/server/MinServer/Release and Rhynn/server/MinServer/Debug folders, the log file will go there.

## Start the Server

Execute Rhynn/server/MinServer/Release/FWServerLauncher.exe

If all works fine you should see the server starting up and staying up, waiting for clients to connect.
If the server seems to just briefly launch and then shut down again, launch it manually from a command window and see what the output is.

## Stop the Server

Execute Rhynn/server/MinServer/Release/FWShutdown.exe

The server should receive the signal to stop and terminate.