I am setting up eclipse to do C/C++ development fro a Raspberry Pi using cross development tool chains, with git as my version management tool. To demo this I am going to build and debug the sdtool from //github.com/BertoldVdb/sdtool.git as my example.

## Obtaining Eclipse

For reasons that are completely unfathomable the best way to get eclipse is to obtain the tarball, there is no uptodate deb package. (apt-get install eclipse-c++ in debian sketch will get you eclipse 3.8 - the current is 4.7, the package is years out of date). Fortunately its easy to install from the tar provided you have installed the correct java version already - see previous entries in this wiki.

* wget -v --show-progress -o eclipse-cpp-oxygen-R-linux-gtk-x86_64.tar.gz http://www.eclipse.org/downloads/download.php?file=/technology/epp/downloads/release/oxygen/R/eclipse-cpp-oxygen-R-linux-gtk-x86_64.tar.gz\&r=1
* tar -xzf eclipse-cpp-oxygen-R-linux-gtk-x86_64.tar.gz

this creates eclipse in your home directory in the eclipse directory.

## Installation into the Desktop

if you want to add it to your launcher create a file in 
~/.local/share/applications/eclipse.desktop
with the following in it

* [Desktop Entry]
* Version=1.0
* Type=Application
* Name=Eclipse
* Categories=Development
* Icon=/home/MyUserName/eclipse/icon.xpm
* Path=/home/MyUserName/eclipse
* Exec=/home/MyUserName/eclipse/eclipse
* StartupNotify=false
* StartupWMClass=Eclipse
* Terminal=false

The first time eclipse starts it will want to create its default workspace. Let it have its way unless you have a previous/different version of eclipse you want to keep quarantined. Eclipse and its workspace have caused more version management woes than any other feature, you basically NEVER want to edit or use the workspace and ensure that whenever you create a project it is created under your GIT repository. I strongly suggest you get eclipse to do whatever updating is required before proceeding.

Furthermore you want to ensure that eclipse does not expand out environment variables used in the path to tools or the git repo so that when your .project and .cproject files are created they will actually work in other directory trees. 

For this example we will create a simple project for cross compilation using a 3rd party github repo as the starting point. I assume you have loaded all the RasPi tools.


## Starting Eclipse

Eclipse is idiosyncratic - if not actively user hostile. The use of multiple possible ways of organizing tabs, options and settings is mind blowing. Its as if they were morally obliged to use every single GUI option available within gtk for a tab panel. I will try and add screen shots to show what I'm talking about. Also there are persistent bugs with refreshing screens with options being accessible but greyed out. I have no idea why this is, its just one of eclipses charming quirks, if its greyed out don't assume its not clickable, click it anyway and see what happens. They will give you some reason that revolves around library versions, java versions and your screen manager version and some rubbish xml configuration file blah blah. IDC, for Christs Sake just use the subset of functionality that works reliably or stop adding functions. I really like eclipse, but when I write newby guides like this I realize just how hostile and buggy it is and how I have unconsciously learned to work around its quirks.

Go File Import to import the project from git

Import from git repository->clone URI
and set the URI - it will auto fill the other fields
URI https://github.com/BertoldVdb/sdtool.git

set the local destination somewhere in your existing git repo tree and import the project

eclipse now understands that it is a git project, it will import it and look for eclipse project files, there are none and it suggests import using the new project wizard.

You get the new project wizard next - select Makefile Project with existing code

create a project name and point at the src directory for the code, select the toolchain for indexer as Cross GCC

Now return to the C/C++ perspective and go to c/C++ Projects tab
Go to Project->Build Configurations->Manage and create a new configuration called Remote-Debug - create it from the Default Configuration, Delete the default configuration and set the Remote Debug Configuration 

Go to 

* project->properties->C/C++ Build->
* Builder Settings tab 
*  Select Generate Makefiles automatically, 
*  Deselect Expand Env.Variables Refs in Makesfiles
* project->properties->C/
* C++ Build->Behavior tab 
*  Select Enable parallel build
* project->properties->C/C++ Build->Settings
* Tool Settings Tab
*  Cross Settings Prefix arm-linux-gnueabihf-
*  Path ${HOME}/Desktop/repo/tools/arm-bcm2708/arm-rpi-4.9.3-linux-gnueabihf/bin  <== the path to the cross compiler chain

You should be able to build the project now - click on Project->Build Project

## Setting up to remotely Debug.

Make sure your Pi is on and that you can ping it - I set up raspi in my /etc/hosts.

* 192.168.0.39 raspi raspi.local
 
Ensure that you can ssh onto it with the default user account
ssh pi@raspi

Note that the default password is raspberry - your raspberry pi will moan about the default password if it has not been changed.

In order to debug you need a Debug Configuration for the project. Go to
Run -> Debug Configurations
Then click on C/C++ remote application

You may/will already have a configuration for sdtool there as you imported the project as a cross build project, if not add it in

Look at the main tab. Find the connection option and click new. Choose the SSH connection type and fill in the connection details, use password based authentication. it stores the credentials on your key chain - I've had problems with the keychain being uninitialised but I'm unable to duplicate this. logging off and logging on seems to clean this up. You will need to setup a remote location to run sdtool. Note that you are connected as user pi so 
* /home/pi/Download
seems appropriate
On the arguments tab you need to put 
* /dev/mmblck0 status
In order to get anything interesting to happen.
Finally on the debugger tab you will need to point at your cross compiled version of gdb. Something like
GDB debugger /YourPathToYourRaPiToolsDirectory/tools/arm-bcm2708/arm-rpi-4.9.3-linux-gnueabihf/bin/arm-linux-gnueabihf-gdb

so that you have a debugger that understands ARM rather than x86-64....

Note that you will need to do something similar for just plain running sdtool, ie. set up a run configuration, set up a download directory and select your ssh transport and define the command line.

## Debugging

You should have seen the program fail with some kind of permission denied error message. Running the program in the debugger we find that we cant open the /dev/mmblck0. The pi user is not a member of the disk group and consequently we can't open the device. So we simply go 
* adduser pi disk

and start a new shell instance on the pi (so that the new group membership is used). That should fix it.

## Linux root and CAP_SYS capers

Nope. Oops - Operation Not Permitted - huh, whats this? Some more debugging leads to an ioctl call failing with EPERM, Operation Not Permitted. We have group membership and if we test as root sdtool works just fine, so whats going on.

Checking through kernel source we find two places that generate EPERM in the sdcard drivers, both in drivers/mmc/card/block.c on a  test that looks like

`if ((!capable(CAP_SYS_RAWIO)) || (bdev != bdev->bd_contains))`
		`return -EPERM;`

apparently the pi user doesn't have CAP_SYS_RAWIO.

And so I get lost in the linux kernel capabilities.
These once were useful as a way of handing out slices of capability to users or tools without requiring them to be root (ie.CAP_SYS_PTRACE - to allow or deny debugging other users processes) but some, like CAP_SYS_RAWIO have turned into general purpose rubbish bins that are bizarrely (and undocumentedly) distributed throughout the code pool.

Alright - if I set 

sudo setcap  CAP_SYS_RAWIO=ep sdtool

I can run sdtool as a non-privileged user with disk group membership. Basically we now have a new form of setuid root capability - YAY?
But I still can't debug this - why? Because every time I load a new binary for execution by gdbserver the capabilities are reset (like setuid).
The only solution I have is rebuild the driver, patching out the test. Wont this make it more dangerous, not really as I need access to the block device, which would let me read and write anything to anything anyway, so the CAP_SYS_RAWIO doesn't bring anything to the table. Patch out the capability test in drivers/mmc/card/block.c (two locations), rebuild the kernel and install it onto the flash disk (see roll your own RasPi distribution). Yay - I can debug my userland tool without running as root by giving the pi user disk group membership

























 




