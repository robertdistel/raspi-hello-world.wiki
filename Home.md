This project demonstrates the capabilities of Eclipse as a cross-development platform for Raspberry Pi development.
It demonstrates using Eclipse Neon to 
* IDE for building and debugging on a local Debian Host
* IDE for cross-building and remote debugging on a Rasperian Pi across a network
* IDE for doing distributed building (both for the cross compiler and local compiler) using distcc
* Using a unit test framework for performing code coverage and fuzz testing
* Fuzz testing using AFL and the unit test framework
* Coverage testing using gcov and the unit test framework


setting up debian installation

install these pacakges
apt-get install build-essential module-assistant linux-headers-4.9.0-3-amd64 gitk chromium cifs-utils openjdk-8-jre openjdk-8-jdk gdb gdb-multiarch linux-perf valgrind iperf 

get these tarballs - just unzip eclipse into your local user directory - dont try to do a multi-user eclipse install - this is the path to madness
wget -o eclipse-cpp-oxygen-RC3-linux-gtk-x86_64.tar.gz http://www.eclipse.org/downloads/download.php?file=/technology/epp/downloads/release/oxygen/RC3/eclipse-cpp-oxygen-RC3-linux-gtk-x86_64.tar.gz\&r=1
wget -o afl-latest.tgz http://lcamtuf.coredump.cx/afl/releases/afl-latest.tgz

get the following repos from github
git clone git://github.com/raspberrypi/tools.git
git clone https://github.com/BertoldVdb/sdtool.git

configuration

add the following to .profile - update based on where you installed the git repos and afl tarball

<-----------
if [ -d "$HOME/Desktop/repo/tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian-x64/bin" ] ; then
	export PATH=$PATH:$HOME/Desktop/repo/tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian-x64/bin
fi

if [ -d "$HOME/Desktop/repo/afl-2.44b" ] ; then
	export AFL_PATH=$HOME/Desktop/repo/afl-2.44b
fi

export NO_CORES=`grep -c ^processor /proc/cpuinfo`
---------->

and then add in 

<-----------
if [ -f ~/.profile ]; then
     . ~/.profile
fi
----------->

to .bash_profile and .xsessionrc to ensure that your profile environment variabels are loaded into both your shells and your eclipse instance
 
 make sure your raspberry pi has dns or at least a hosts entry so it can be resolved - the configurations use RasPi for my attached pi
 
setting up cross compiling and debugging
 
http://www.hertaville.com/development-environment-raspberry-pi-cross-compiler.html
http://www.hertaville.com/remote-debugging.html

The setup is for manual debugging - the automated version is less secure. For the example project provided I set up for automatic debugging - for a device on your desk there is no security difference and it is significantly more convenient. It uses the default ssh login for a pi - user name pi;password raspberry

