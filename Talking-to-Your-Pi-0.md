## The theory.

The Pi0 supports the USB-OTG standard, allowing the USB interface to act as a slave device rather than the more typical host. This capability is provided by a USB-OTG stack known as the USB Gadget API framework.
the framework comprises of three layers (from http://www.linux-usb.org/gadget/ - very old but still relevant at a high level)

> Peripheral Controller Drivers implement the gadget API, and are the only layers that talk directly to hardware. Different controller hardware will need different drivers, which may also need board-specific customization. These provide a software "gadget" device, visible in sysfs. You can think of that device as being the virtual hardware to which the higher level drivers are written. Other operating systems use other names for this component, perhaps labeling the API plus its libraries as a "Platform Independent Layer" and its implementation as a "Platform Specific Layer".

> Gadget Drivers use that gadget API, and can often be written to be hardware-neutral. Certain hardware facts need to affect the implementation of configuration management parts of ep0 logic. Those issues may be handled at various points: build time, initialization time, or run time. For example, some controllers have more endpoints than others, many don't support high speed or isochronous transfers, and sometimes endpoints have fixed configurations. A gadget driver implements one or more "functions", each providing a different capability to the USB host, such as a network link or speakers. Other operating systems use other names for this component, such as a "USB Client driver". (These are directly analogous to host side "interface drivers", except for multi-function "composite" gadget drivers.)

> Upper Layers, such as the network, file system, or block I/O subsystems. These generate and consume the data that the gadget driver transfers to the host through the controller driver. There will often be several such layers, perhaps including user mode components. (Again, this is directly analogous to what host side drivers do, though producer and consumer roles are probably reversed.) On most hardware, several different layers can be fed by the gadget driver at the same time. For example, the functions on a composite device might give hosts concurrent access to local audio, internet, and file servers.

In order to make it all work we need to configure and load a driver stack when the pi0 boots.

First you need a suitable USB Peripheral Controller driver - for the pi0 the Broadcom chipset uses the Design Ware USB2 hardware core in its SoC. We need the DWC2 driver to be loaded or compiled into the kernel.

We also need an appropriate class driver (in USB.org terminology) that implements the appropriate protocol variations on the USB interface, and presents the right API to user space.


## The Practice

1. We have to initialize the USB firmware in the SoC. Add the dwc2 device tree overlay into the base device tree. The base device tree describes the method of initializing the hardware on the Pi zero - it doesn't seem to actually load the required modules.The device tree sets up the right pins and allocates hardware resources - this is particularly relevant in many SoC as there is insufficient pin count to allocate all possible internal peripherals to external resources. The device trees are "discovered" in three ways. The first part of the booststrap (running on the videocore GPU - the ARM has not yet been started) determines the type of baseboard (ie. pi2B+). This determines the base device tree *.dtb file to load from the /boot partition. The external i2c is then enabled and is probed for a Pi Hat eprom. The eprom contains the name of the device tree overlay to use. The *.dto file is merged into the device tree. Next the config.txt is parsed and applies any device overlays specified to the base device tree. We add the command
`dtoverlay=dwc2`
at the end of the config.txt file to force the loading of the dwc2 overlay - this enables the USB interface hardware into an OTG supportable mode.

2. We still need a driver to support the hardware, the overlay has the hardware in the correct state, but nothing is going to happen until the module is loaded as well. The kernel has a standard way of parsing "cmd line" arguments for booting. You can add `modules-load=dwc2,g_ether` on the command line after rootwait in /boot/cmdline.txt. The modules-load= is a method provided by systemd-modules-load.service - hence launched by system d after the start of the kernel. The usual way of configuring this is by adding an entry under `/usr/lib/modules-load.d/*.conf` ,
The neatest way to do this is by adding individual entries under modules-load.d so that it is easy to configure them on or off by overriding them in /etc/modules-load.d/ 
`echo "dwc2" > /usr/lib/modules-load.d/dwc2.conf`
This loads the usb gadget driver with the rest of its dependent stack dwc2.ko and friends. Helpfully named the same as dwc2.dto, the device tree overlay file which has nothing to do with it.

3. The final phase is loading a class driver that performs the required functionality, ie. acts as an interface to the file system, look like s serial port or a virtual ethernet interface. The various supported classdrivers are provided as gadget moduels with a g_, ie. g_serial, g_ether. To make the pi0 look like its at the end of hosts USB port as an IP address we use the g_ether driver.
`echo "g_ether" > /usr/lib/modules-load.d/g_ether.conf`
Most OS's will recognise the ethernet gadget and load the RNDIS stack on the host side talk to it. 

4. Set up a resolvable name and assign an IP address. As with all IP related configuration there is still some pain to follow. The Pi0 has the zeroconf protocol enabled by default, and when a new ethernet interface appears it will allocate a link local address (ip4 and ip6) and advertise itself with mDNS. This is all performed using the avahi daemon. The difficulties start with your host (and maybe your virtualisation provider). In order for IP to work you must
* Be able to see the interface - check to see if a new interface has shown up with 
`ip addr sh`
* Be able to configure that interface to get an ip address. The easiest way is to configure it to use link level addressing - in Debian Stretch use the network connections editor to configure the USB ethernet connection. On the ethernet tab set the device (copy and paste from ip addr sh - you want the new device). Set the IP4 and IP6 address mode to link layer only. 
* Be able to resolve the name of your pi. The avahi daemon should provide this automatically, when the usb interface comes up mDNS will detect the new device.
* Be able to route the IP address assigned to the Pi through your host and to your external firewall aka hosts default route.

What actually goes wrong. 
1. You must make sure the VM actually sees the device being plugged in - it may not always enumerate as the same device depending on your virtualisation stack, under virtual box it may occasionally look like a different device on the usbtree. (typically if you unplug and plug rapidly - sometimes it leads to virtual box crashing if its feeling flakey) You can find out if it has been seen by your host using lsusb. If it has loaded the rndis modules may not have loaded, use lsmod to find out.
2. Even it is there both the device name and the mac address change. If it is present prior to booting - ie. you are running a vm and the device is left plugged into your vm host, the name changes slightly from the name that it gets if it is hotplugged. The device is named enp0s12u2i1 if the device is present in the pre-boot environment versus enp0s12u2 if it was just plugged in after boot. For extra fun the default behavior in the RNDIS gadget driver is to assign random mac addresses - so you cannot configure the host using the MAC address. ie. you CANNOT configure correct operation for a device that may be plugged in before or after booting - it just doesn't work in Debian Stretch out of the box.
We can fix this if we could hard allocate the MAC addresses
