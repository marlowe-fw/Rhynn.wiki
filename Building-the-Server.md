The server sources depend on some third-party libraries. When running the server, you will also need to have the MySQL Community Server installed. Before you proceed with compiling the server make sure you have the libraries set up as mentioned in the [Third-Party Components Setup Guide](https://github.com/marlowe-fw/Rhynn/wiki/Building-the-Server:-Required-Third-Party-Components).

## Platforms
The instructions mentioned here use Windows conventions in some places because Visual Studio is used as an example IDE.
The server sources build on unix-based systems without changes.

## File Structure and Sub-Components
If you have forked or downloaded the server sources you will see that all the server-related sources reside in the /server sub-folder - big surprise. Below the server/MinServer folder, several sub-folders contain components which are meant to be built as libraries which in turn will be used by the server itself:

* **MinServer**: Core networking and low-level messaging implementation with the minimum required functionality
* **FWUtil**: Basic utilities and helpers used throughout the server, common database tasks, file operations, etc.
* **FWWorld**: Classes defining world entities / content, including Database-to-Object mapping (Object-Relational Mapping, ORM)
* **FWServer**: The rhynn server logic, including high-level message handling and game mechanics
* **FWServerLauncher**: Launcher program to actually start the server (resulting from the design choice to compile the FWServer sources as a library)
* **FWShutdown**: Shutdown programm to terminate the server when it is running
* **FWWorldGraphics**: Contains the images used in the game (they are streamed to the client)

When you build the server you can ignore the additional folders under /server/MinServer for the moment.

