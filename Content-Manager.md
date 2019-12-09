# Introduction
Initial Framework Downloader is based on Java Swing with monolithic thread. This software design brought many feedback in term of lengthy downloads due to queued process instead of parallel (multithread).

The purpose of Content Manager is to move to Java FX with multithread processing.

Content Manager will see the use of a native network based service built upon libgit2. The UI will transfer the requests to this service and display the status.

# Launch Content Manager
## Method 1 : Launch Content Manager through Plugin Installation
The MHC is available as a plugin extension to the MPLAB® X IDE and as a standalone Java application for use with other tool suites (see here for details). Regardless which form you choose, there are some prerequisites that you must have installed first. Additionally, you will need to have a supported 32-bit MCU board on which to program, run, and debug your application.
### Prerequisites for MHC use as an MPLAB® X IDE Plugin
* Install the MPLAB® X IDE, available from www.microchip.com/mplab.
* Install the XC32 C/C++ compiler for support of all Microchip 32-bit MCUs, available from www.microchip.com/xc32.
### Installing MPLAB® Harmony Configurator from the Microchip Plugins Update Center
The MHC is not automatically installed with MPLAB® X IDE. You will need to take additional steps to download and install it through Microchip Plugins Update Center:
### Steps
1. Open the MPLAB® X IDE.
2. In the top-level menu, select to Tools > Plugins.
3. In the Plugins window, select the Available Plugins tab.
4. Select MPLAB® Harmony Configurator 3 from the list of available plugins and click the Install button. The Plugin Installer opens.
5. Click Next and review the License Agreement.
6. Click Install when you are ready for the Plugin Installer to begin downloading the MHC plugin. When the MHC plugin download is complete, MPLAB® X IDE will ask to be restarted.
7. Select Restart Now and click Finish. Upon restart, the plugin is installed. You can now open MHC on a new or already existing MPLAB® X IDE project.

Figure 2-1. Framework Installation Path
![Installing MPLAB® Harmony Configurator Plugin](https://user-images.githubusercontent.com/38458402/70431373-f1aea480-1aa2-11ea-992d-532dd145f429.JPG)
### Launch Content Manager
![Launch Content Manager](https://user-images.githubusercontent.com/38458402/70433817-a39c9f80-1aa8-11ea-82f8-7ff93d0802cf.jpg)

Figure 2-2. Launch Content Manager
## Method 2 : Launch Content Manager Stand alone mode by double clicking the jar
### Cloning harmony content manager repo:
[Content Manager Repo](https://github.com/Microchip-MPLAB-Harmony/contentmanager)





