When referring to the client we are talking about the J2ME version.

## Required Tools

### Java
[Download and install the Java SE JDK and JRE](http://www.oracle.com/technetwork/java/javase/downloads/index.html).

### NetBeans
This guide uses NetBeans for building the client. You may use other tools like Eclipse but note that some part of the client use #ifdef preprocessor statements which are recognized in NetBeans. This might not be the case or pose problems for other tools.

[Download and install Netbeans including the J2ME module](http://netbeans.org/downloads/index.html)  
The J2ME module is currently only part of the full download.

### Basic Project Setup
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

### Configure and Build
All of these projects should compile straight away without errors:

* FWClientData
* FWClientSound
* FWClientUtils

For **FWClientGraphics**:

* Properties / Build Libraries & Resources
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

