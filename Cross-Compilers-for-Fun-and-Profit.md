I had been using the raspberry pi cross compiling tools from git hub for doing my building, but the compiler versions are still not the same as the native compiler - I really want things to be as close to the same when doing C++ cross builds because... C++ (completely stuffed up ABI for that language, but I gotta get stuff to work). On the Pi its GCC 4.9.x eabihf - ie. arm6 hardware floating point support 32 bits. I'm using all kinds of rubbish in this project - including QT stuff so I need an up to date C++ compiler and libstdc++ and I want the self hosted and the cross compiler to generate identical byte code. 

There are a number of reasons:
1. I'm compiling on Debian Stretch - its version of gcc is 6.3.0. I like to use it to prototype stuff, the debugging is easier. I would like to just get stuff working which have no particular hardware dependencies on Debian then fire up the cross compilation tool chain when the thing is pretty much working.
2. The self hosted compiler environment on a Pi is painfully slow - mainly because the sd-card has the speed of an asthmatic snail, but a 900Mhz quad core 32 bit ARM aint going to cut it versus my cluster of build servers. Cross compilation (and distcc on top of it) makes it painless to build big projects and images from source each time.
3. The versions in the tool repository and in the Raspbian repo tend to get out of date, not being dependent on the vagaries of release cycles. Furthermore it means I can keep the versions the same of critical components on my build development box and the rapberry pi, speeding up and simplifying debugging

## So lets start cross compiling. 

Out of the box the Raspbian distro provides a native version of gcc4.9.x with a cross compiled tool chain in the tools repo (you gotta use the arm-bcm2708/arm-rpi-4.9.3-linux-gnueabihf/ directory tools - which is not what most of the web will tell you. But what if you want to use a more modern compiler, say gcc6.3 like stretch uses.

The best/easiest/quickest way is to use the crosstool-ng kit, which is really awesome and does exactly what it says it does with no mess or fuss. It allows you to roll your own version of gcc and associated libraries and tools  (a compiler toolchain) in a completely automatic and repeatable way (and painless).

Get the latest crosstool source.
`wget http://crosstool-ng.org/download/crosstool-ng/crosstool-ng-1.23.0.tar.bz2`

`tar xjf crosstool-ng-1.23.0.tar.bz2 `

Just do the quick and dirty build method - it wont actually "install" crosstool,  just build it all in the crosstool directory

`cd crosstool-ng-1.23.0/`

`./configure --enable-local`

`make`

make a directory for downloaded src to go into - crosstools will cache stuff here if it exists
`mkdir ~/src`


Find the list of example cross compilation examples
`./ct-ng list-samples`

Initalise your build configuration with the armv6 compiler chain
`./ct-ng armv6-rpi-linux-gnueabi`

You can tailor your configuration using a menuconfig-like GUI

`./ct-ng menuconfig `

For the correct ARMv6 support we need to do a little alteration.

* Enable experimental support
* Set the target to linux and select a linux version thats suitable (it will use the kernel header files to set up glibc - it needs to know how to call the kernel funcions, file handles and stuff like that - it does change a little from version to version)
* Select hardware floating point

Save the configuration

and start buidling
./ct-ng build


by default the output goes to ~/x-tools/

