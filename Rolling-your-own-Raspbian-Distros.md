This note covers how to build your own Raspberry Pi Kernel, Raspberry Pi Raspbian distro and install it onto a sdcard.

You will need the cross compilation build chain - the easiest way is to download the Raspbian cross compilation chain

git clone https://github.com/raspberrypi/tools

and kernel source tree 

git clone --depth=1 https://github.com/raspberrypi/linux

You will need to path the cross compiler before building. The latest cross compiler (and the one that matches the target compiler for Raspbian 8.0) is tools/arm-bcm2708/arm-rpi-4.9.3-linux-gnueabihf/bin. Add that to your path - either edit your .profile by adding in

if [ -d "$HOME/git/tools/arm-bcm2708/arm-rpi-4.9.3-linux-gnueabihf/bin" ] ; then
	export PATH=$PATH:$HOME/git/tools/arm-rpi-4.9.3-linux-gnueabihf/bin
fi

or just export it in your own shell

to build the kernel, cd into the linux repository (which is just a linux kernel source tree) and

make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- bcm2709_defconfig
make -j6 ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- zImage modules dtbs

the config (bcm2709_defconfig) is correct for a BCM2836 and BCM2837 equipped RasPi which use the 2709 ARM core. If you are using an older pi (or a pi 0) equipped with a BCM2835 you need a different setup - bcm2835_defconfig  i think...







