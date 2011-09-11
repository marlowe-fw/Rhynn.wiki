After you have built the server on [Linux](https://github.com/marlowe-fw/Rhynn/wiki/Building-the-Server (Linux\):-Required-Third-Party-Components) or [Windows](https://github.com/marlowe-fw/Rhynn/wiki/Building-the-Server (Windows\):-Required-Third-Party-Components) you will be able to run the server with minimal configuration effort.

The instructions work the same on Windows and Linux, I have added additional notes where paths etc. might differ.

## Server Executable

### Linux
On Linux the server executable is Rhynn/server/MinServer/ServerStart.

### Windows
For Windows, the server executable should be under Rhynn/server/MinServer/Release and Rhynn/server/MinServer/Debug respectively (FWServerLauncher.exe).

## Library files

### Linux
The server should run properly if the library links were configured properly in the build. Use `ldd ServerStart` to diagnose dependency problems.

### Windows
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

* Adjust the config file `Rhynn/server/MinServer/config.txt`:
Change the values under `[database]` settings at the beginning of the file to match your database access settings.
There should be no need to adjust anything else.
* Copy `Rhynn/server/MinServer/config.txt` AND `Rhynn/server/MinServer/config_world.txt` into the Rhynn/server/MinServer/Release (and Debug) folder
* Linux: Create a folder named "logs" under Rhynn/server/MinServer/, the log file will go there.
* Windows: Create a folder named "logs" in the Rhynn/server/MinServer/Release (and Debug) folder, the log file will go there.

## Start the Server

* Linux: Execute `Rhynn/server/MinServer/Release/ServerStart`
* Windows: Execute `Rhynn/server/MinServer/Release/FWServerLauncher.exe`

If all works fine you should see the server starting up and staying up, waiting for clients to connect.
If the server seems to just briefly launch and then shut down again, launch it manually from a command window and see what the output is.

## Stop the Server

* Linux: Execute `Rhynn/server/MinServer/ServerStop`
* Windows: Execute `Rhynn/server/MinServer/Release/FWShutdown.exe`

The server should receive the signal to stop and terminate.