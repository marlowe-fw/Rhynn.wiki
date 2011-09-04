When referring to the client we are talking about the J2ME version.

## Required Tools

### Java
[Download and install the Java SE JDK and JRE](http://www.oracle.com/technetwork/java/javase/downloads/index.html).

### NetBeans
This guide uses NetBeans for building the client. You may use other tools like Eclipse but note that some part of the client use #ifdef preprocessor statements which are recognized in NetBeans. This might not be the case or pose problems for other tools.

[Download and install Netbeans including the J2ME module](http://netbeans.org/downloads/index.html)  
The J2ME module is currently only part of the full download.

## Basic Project Setup
I have not found Netbeans to be very friendly when it comes to creating projects from existing sources, it won't allow you to create projects in non-empty folders. I recommend you follow this procedure:

* Temporarily move all folders under Rhynn/client to a separate folder, e.g. to Rhynn/client/temp, so there won't be conflicts when you create the projects in NetBeans
* Create new projects as follows: 
 * File /  New Project .. / Java ME  / **Mobile Class Library**
 * Name: FWClientData
 * Project Location: <your path to Rhynn>/client
 * Click "Finish"
* Do the same for all of the components, except for FWClient: 
 * FWClientData (already done above)
 * FWClientGraphics
 * FWClientNet
 * FWClientSound
 * FWClientUtils
* Now, add the application project for FWClient:
 * File /  New Project .. / Java ME  / **Mobile Application**
 * Name: FWClientData
 * Project Location: <your path to Rhynn>/client
 * **Uncheck** "Create Hello MIDlet"
 * Click "Finish"
* For all the folders you moved to a temporary directory:
 * Locate the src folder inside each of those folders, e.g. Rhynn/client/temp/FWClient/src, and copy the contents of "src" to the folder which has been created by NetBeans, e.g. Rhynn/client/FWClient
 * The sources should show up in NetBeans automatically or after you refresh the projects.

## Configure and Build
All of these projects should compile straight away without errors:

* FWClientData
* FWClientSound
* FWClientUtils

For **FWClientGraphics**:

* Properties / Build / Libraries & Resources
 * On the right pane click “Add Project”
 * Select `FWClientUtils`
* Build the project

For **FWClientNet**:

Contains some conditional preprocessor macros (ability blocks). 
In order to make it work do this:

* Properties / Abilities / Add..
 * Ability: `_AB_NetMethod_readFully1`
 * Value: `1`
* Build the project


***

For **FWClient**:

This one requires a bit more work.

* Properties / Build / Libraries & Resources
* On the right pane click “Add Project”, select all library projects:
 * FWClientUtils
 * FWClientData
 * FWClientNet
 * FWClientGraphics
 * FWClientSound

Before you can build, add the configurations which will be recognized in the #ifdef preprocessor conditions.

**Default Configuration**  
The Default Configuration is present from the start.
The Default Configuration is the one optimized for Nokia. When compiling it you will need to install the Nokia SDK and integrate it with NetBeans. You can do that at a later point, for now just configure it properly:

* Right-click on the FWClient project and select "Properties"
* Select "Application Descriptor"
* Edit the values under "Attributes":
 * MIDlet-Name : Rhynn
* Edit the values under "MIDlets":
 * If no MIDlet is present yet, click on Add..
 * Select MIDlet Class: rhynn.FantasyWorlds
 * MIDlet Name: FantasyWorlds
 * Icon: /icon.png
* Click OK to save

**Add Other Configurations**

* FWClient / Properties
* On the top right click "Manage Configurations"
* Click "Add"
* Name it **exactly** `SonyEricssonWTK2_0MIDP2_0`
* In the same way, add configurations:
 * `MIDP_2_0_GENERIC_KEYS`
 * `WebEmulator`

**Build FWClient**

* Activate the `SonyEricssonWTK2_0MIDP2_0` configuration, this the configuration used for most mobile phones except Nokia. You activate it on the top drop-down or select it under Properties / Project Configuration.
* Right-click on FWClient, click on "Build", that's it, the compiled .jad / .jar will be under Rhynn/client/FWClient/dist.

### Continue
Once you have the .jar file, you can proceed to run the client.
