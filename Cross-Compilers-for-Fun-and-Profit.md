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
mkdir ~/src


Find the list of example cross compilation examples
./ct-ng list-samples

Initalise your build configuration with the armv6 compiler chain
./ct-ng armv6-rpi-linux-gnueabi

You can tailor your configuration using a menuconfig-like GUI

./ct-ng menuconfig 

For the correct ARMv6 support we need to do a little alteration.

* Enable experimental support
* Set the target to linux and select a linux version thats suitable (it will use the kernel header files to set up glibc - it needs to know how to call the kernel funcions, file handles and stuff like that - it does change a little from version to version)
* Select hardware floating point

Save the configuration

and start building
./ct-ng build
by default the output goes to ~/x-tools/

## What it Does

There are a number of things done when making the build tools
1. The build tools are created - that is a set of tools (like gcc, gdb) that run on your host but understand the format of your target hardware - ie. they are x86-64 tools that understand the ARMv6 machine code
2. The required libraries are built for your hardware and kernel. ie. we build glibc, supporting the appropriate kernel API for your target processor. Thats why we need to know the target kernel version, so we can support the kernel API correctly.
3. The build tools are installed together and some symlinks are set up. A cross tool directory is created, the name is based of the configuration being built and the tools are placed under the bin directory. These are tools that run on your host to build for your target. A sysroot directory is created that contains the include and lib files in a path EXACTLY the same as on your target. ie. there is a /usr/lib and /usr/include as if you had installed the compiler as the native compiler on the target system. If you want to install additional libraries into your default compiler installation (such that they are accessible through #include <...> ) you can install them under the sysroot directory. 

When cross compiling you will need to update your path to point at the cross compiler bin directory when the build script is not correctly setup for cross compiling - generally you will be asked for an install root, a tool path and a tool prefix.

## Building Using A Filesystem Root

A typical activity would require building software that uses additional libraries and headers than the set installed by the cross-compiler chain. One example would be to use a installation image built by another tool to build your own software.
For Raspbian file system images can be built using pi-gen to build a Raspbian image suitable for installation onto a sd card.

pi-gen places the built images in the deploy directory. A zip file with the sd-card image is built as well as a directory containing the "top level" of the deployed image. Inside the directory you will find a root.tar.xz
file which is the root file system of your Raspbian distribution.

You can extract the file system (modern tar understands the 7zip format natively) into a convenient location 

`tar xf root.tar.xz`

and set up your cross-compiler tools chain to use the includes and libs from the file system tree.

Add the include paths
`~/raspi-rootfs/usr/include/arm-linux-gnueabihf`
`~/raspi-rootfs/usr/include`

and the library paths
`~/raspi-rootfs/usr/lib/arm-linux-gnueabihf`

to your tool chain.

And one final fix....

You will have link errors - there are two .so files that are actually linker scripts. They have ABSOLUTE paths to referenced link files - and so rather than using your library paths ld will try and look at your real file system to link your program.

The problems are in the cross-compilers sysroot and the root directory of your image
Assuming you are using the raspbian tools this is at

`~/git/tools/arm-bcm2708/arm-rpi-4.9.3-linux-gnueabihf/arm-linux-gnueabihf/sysroot/usr/lib`

edit libc.so and libpthread.so to remove the absolute paths - make them look like this


`cat libc.so `

`/* GNU ld script`

    `Use the shared library, but some functions are only in`

   `the static library, so try that secondarily.  */`

`OUTPUT_FORMAT(elf32-littlearm)`

`GROUP ( libc.so.6 libc_nonshared.a  AS_NEEDED ( ld-linux-armhf.so.3 ) )`

Do this in both directory trees (the compiler sysroot and your sample image)


