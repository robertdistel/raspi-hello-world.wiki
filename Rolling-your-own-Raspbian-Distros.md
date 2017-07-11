This note covers how to build your own Raspberry Pi Kernel, Raspberry Pi Raspbian distro and install it onto a sdcard.
There are two parts to this - depending on what your desired outcome is. You may want to build a new kernel after patching it, loading a new version or adding new drivers. Alternatively you want to make a new distribution using the Rspbian build tools.

## Building a Kernel

You will need the cross compilation build chain - the easiest way is to download the Raspbian cross compilation chain

* git clone https://github.com/raspberrypi/tools

and kernel source tree 

* git clone --depth=1 https://github.com/raspberrypi/linux

You will need to path the cross compiler before building. The latest cross compiler (and the one that matches the target compiler for Raspbian 8.0) is tools/arm-bcm2708/arm-rpi-4.9.3-linux-gnueabihf/bin. Add that to your path - either edit your .profile by adding in

* if [ -d "$HOME/git/tools/arm-bcm2708/arm-rpi-4.9.3-linux-gnueabihf/bin" ] ; then
* 	export PATH=$PATH:$HOME/git/tools/arm-rpi-4.9.3-linux-gnueabihf/bin
* fi

or just export it in your own shell

To build the kernel, cd into the linux repository (which is just a linux kernel source tree) and

* make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- bcm2709_defconfig
* make -j6 ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- zImage modules dtbs

The config (bcm2709_defconfig) is correct for a BCM2836 and BCM2837 equipped RasPi which use the 2709 ARM core. If you are using an older pi (or a pi 0) equipped with a BCM2835 you need a different setup - bcm2835_defconfig  i think...

You now need to install the modules and images you have installed, you could do this in one of two ways - the easiest but slightly sketchy way of doing this is to simply blast the kernel into sdcard and make it bootable. Its a bit dangerous because it requires root provaledges and relies on you correctly setting the INSTALL_MOD_PATH directive in your installations process correctly. The reason why this is dangerous is that you can end up hosing your own working system if you screw up just the right (wrong..) way.

From the linux directory, assuming your sdcard is mounted as /dev/sdb...

* mkdir mnt/fat32
* mkdir mnt/ext4
* sudo mount /dev/sdb1 mnt/fat32
* sudo mount /dev/sdb2 mnt/ext4
* sudo make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- INSTALL_MOD_PATH=mnt/ext4 modules_install
* sudo cp mnt/fat32/kernel7.img mnt/fat32/kernel7-backup.img
* sudo cp arch/arm/boot/zImage mnt/fat32/kernel7.img
* sudo cp arch/arm/boot/dts/*.dtb mnt/fat32/
* sudo cp arch/arm/boot/dts/overlays/*.dtb* mnt/fat32/overlays/
* sudo cp arch/arm/boot/dts/overlays/README mnt/fat32/overlays/
* sudo umount mnt/fat32
* sudo umount mnt/ext4

## Building A Distribution
The other activity is to make your own raspbian based distribution. Raspbian is built from Debian sources with some additional patches. The easiest way is to modify the raspbian distro build tool to add your own stuff in.

Grab the build tool
* git clone https://github.com/RPi-Distro/pi-gen.git

and go to the root directory 

* export IMAGE_NAME='my-funny-name-for-my-build'
* ./build.sh

it builds root filesystems using pre-built raspian packages sourced from
http://mirrordirector.raspbian.org/raspbian/


deb http://mirrordirector.raspbian.org/raspbian/ jessie main contrib non-free rpi


look at 

pi-gen/stage0/00-configure-apt/files/sources.list

to set up the location of the sources used to build your distribution. Create your own repo and add it to the list as well.

You can edit the contents of each stages packages to generate your own distribution, you can point at the kernel you just built to have the tool chain create the installation image for you.








