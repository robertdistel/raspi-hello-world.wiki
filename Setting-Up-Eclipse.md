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

[Desktop Entry]
Version=1.0
Type=Application
Name=Eclipse
Categories=Development
Icon=/home/MyUserName/eclipse/icon.xpm
Path=/home/MyUserName/eclipse
Exec=/home/MyUserName/eclipse/eclipse
StartupNotify=false
StartupWMClass=Eclipse
Terminal=false

The first time eclipse starts it will want to create its default workspace. Let it have its way unless you have a previous/different version of eclipse you want to keep quarantined. Eclipse and its workspace have caused more version management woes than any other feature, you basically NEVER want to edit or use the workspace and ensure that whenever you create a project it is created under your GIT repository. I strongly suggest you get eclipse to do whatever updating is required before proceeding.

Furthermore you want to ensure that eclipse does not expand out environment variables used in the path to tools or the git repo so that when your .project and .cproject files are created they will actually work in other directory trees. 

For this example we will create a simple project for cross compilation using a 3rd party github repo as the starting point. I assume you have loaded all the RasPi tools.


Now start eclipse

Eclipse is idiosyncratic - if not actively user hostile. 

Go File Import to import the project from git

Import from git repository->clone URI
and set the URI - it will auto fill the other fields
URI https://github.com/BertoldVdb/sdtool.git

set the local destination somewhere in your existing git repo tree and import the project

eclipse now understands that it is a git project, it will import it and look for eclipse project files, there are none and it suggests import using the new project wizard.

You get the new project wizard next - select Makefile Project with existing code

create a project name and point at the src directory for the code, select the toolchain for indexer as Cross GCC

Now return to the C/C++ perspective and go to c/C++ Projects tab
Go to Project->Build Configurations->Manage and create a new configuration called Remote Debug - create it from the Default Configuration, Delete the default configuration and set the Remote Debug Configuration 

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

Setting up to remotely Debug.

Make sure your Pi is on and that you can ping it - I set up raspi in my /etc/hosts.

* 192.168.0.39 raspi raspi.local
 
Ensure that you can ssh onto it with the default user account
ssh pi@raspi

Note that the default password is raspberry - your raspberry pi will moan about the default password has not been changed.















 




