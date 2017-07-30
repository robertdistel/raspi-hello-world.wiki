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

2. We still need a driver to support the hardware, the overlay has the hardware in the correct state, but nothing is going to happen until the module is loaded as well. The kernel has a standard way of parsing "cmd line" arguments for booting. You can add `modules-load=dwc2,g_ether` on the command line after rootwait in /boot/cmdline.txt. The modules-load= is a method provided by systemd-modules-load.service - hence launched by system d after the start of the kernel. The usual way of configuring this is by adding an entry under `/usr/lib/modules-load.d/*.conf`. The neatest way to do this is by adding individual entries under modules-load.d so that it is easy to configure them on or off by overriding them in /etc/modules-load.d/ 
`echo "dwc2" > /usr/lib/modules-load.d/dwc2.conf`
This loads the usb gadget driver with the rest of its dependent stack dwc2.ko and friends. Helpfully named the same as dwc2.dto, the device tree overlay file which has nothing to do with it. An even simpler way is to do absolutely nothing. Despite examples on the web there is actually no need to do anything if your system has been built correctly. In arch/arm/boot/dts/overlays/dwc2-overlay.dts - the source for the actual dwc overlay is the section

`		dwc2_usb: __overlay__ {`
			`compatible = "brcm,bcm2835-usb";`

which is used to define the hardware. If we look at the `/sys/devices/platform/soc ` we can see all the devices that were detected and loaded by the device tree and presented to the kernel. Look for the file called modalias. That is the string used to lookup the appropriate module, used by /lib/modules/4.9..../modules.alias. Look at the usb directory under the soc directory - you will find a modalias file. The string in that file is matched against the strings in modules.alias until a match is found (includes wildcard matches). So the process goes like
* The DWC2 overlay is loaded by configuration.
* The compatible = "brcm,bcm2835-usb" line is used by the device-tree implementation to populate the /sys/devices/platform ... entry. The entire structure is defined by the loaded device-tree structure after applying all the overlays.
* The modalias entries in /sys/devices/platform/... are scanned on boot, and used to lookup the correct modules to load by checking the module.alias file for your kernel version. 

`cat /sys/devices/platform/soc/20980000.usb/modalias`
**of:NusbTCbrcm,bcm2835-usb**

* If a match is found it is modprobed in, applying all the configurations found in the modprobe.d directories.
Looking we see

`cat /lib/modules/4.9.35+/moduels.alias`
**of:N\*T\*C\*brcm,bcm2835-usb dwc2**

an entry that matches (treat * as wildcards) which tells the kernel to modprobe dwc2. Thus automagically loading dwc2 without lifting a finger.

3. The final phase is loading a class driver that performs the required functionality, ie. acts as an interface to the file system, look like s serial port or a virtual ethernet interface. The various supported classdrivers are provided as gadget moduels with a g_, ie. g_serial, g_ether. To make the pi0 look like its at the end of hosts USB port as an IP address we use the g_ether driver.
`echo "g_ether" > /usr/lib/modules-load.d/g_ether.conf`
Most OS's will recognise the ethernet gadget and load the RNDIS stack on the host side talk to it. 

4. Set up a resolvable name and assign an IP address. As with all IP related configuration there is still some pain to follow. The Pi0 has the zeroconf protocol enabled by default, and when a new ethernet interface appears it will allocate a link local address (ip4 and ip6) and advertise itself with mDNS. This is all performed using the avahi daemon. The difficulties start with your host (and maybe your virtualisation provider). In order for IP to work you must
* Be able to see the interface - check to see if a new interface has shown up with 
`ip addr sh`
* Be able to configure that interface to get an ip address. The easiest way is to configure it to use link level addressing - in Debian Stretch use the network connections editor to configure the USB ethernet connection. On the ethernet tab set the device (copy and paste from ip addr sh - you want the new device). Set the IP4 and IP6 address mode to link layer only. 
* Be able to resolve the name of your pi. The avahi daemon should provide this automatically, when the usb interface comes up mDNS will detect the new device.
* Be able to route the IP address assigned to the Pi through your host and to your external firewall aka hosts default route.

### What actually goes wrong. 
1. You must make sure the VM actually sees the device being plugged in - it may not always enumerate as the same device depending on your virtualisation stack, under virtual box it may occasionally look like a different device on the usbtree. (typically if you unplug and plug rapidly - sometimes it leads to virtual box crashing if its feeling flaky) You can find out if it has been seen by your host using lsusb. If it has loaded the rndis modules may not have loaded, use lsmod to find out.
2. Even it is there both the device name and the mac address change. If it is present prior to booting - ie. you are running a vm and the device is left plugged into your vm host, the name changes slightly from the name that it gets if it is hotplugged. The device is named enp0s12u2i1 if the device is present in the pre-boot environment versus enp0s12u2 if it was just plugged in after boot. (actually its even weirder - it may be due to the device flicking between host and gadget configuration when the USB plug is pulled versus when the connection to the VM is enabled and disabled). For extra fun the default behavior in the RNDIS gadget driver is to assign random mac addresses - so you cannot configure the host using the MAC address. ie. you CANNOT configure correct operation for a device that may be plugged in before or after booting - it just doesn't work in Debian Stretch out of the box.
3. Assuming you get a stable configuration and MAC address you still need to get an IP address into the Pi0 that can be routed by the external equipment. This could be via static configuration (yuk!), link-layer IP (ok, ish if everyone uses it), or via DHCP (at least consistent with other equipment). All of these could work with various levels of pain. In theory the host can act as a bridge between the usb interface and its ethernet interface to the "rest of the world". This would allow the Pi0 to be a first class citizen of the hosts network - all other pieces of equipment could see it, mDNS/avahi would "just work" and the ip address could be handed out through DHCP, and I could just look at the leases on my router. This would be great, if it worked. Unfortunately there are a number of weirdnesses with the bridge configuration on Debian - and I could not chase them down to make this work... sigh. The second attempt uses link layer addressing and avahi. This sorta works, letting you access your pi from the debian host, but this doesn't allow traffic to be forwarded through the host, making it impossible to update the Pi or really do anything useful beyond using ssh from the debian box. The third method uses the cryptically named option in the network settings gui tool called "shared to other computers". What on earth does this mean, and no help options to explain... cryptic much! This setting does a whole bunch of stuff auto-magically. It creates a DHCP server and dynamic NAT configuration attached to the interface. It defines a new IP address range and allocates the interface an address from that range. In effect its acting like a NATted firewall to anything hanging off the interface. Now when the Pi fires up it gets handed an IP address from your host, with appropriate default routes and DNS server addresses. I can access the internet through the NAT firewall on the Pi - doing updates and all that good stuff. I can ssh to the pi and access other boxes on the local network. The bad news is that all the usual NAT problems are present, mDNS doesn't work so the Pi cant be discovered and I cant log into it from anything other than the host. I went with this - its not as transparent as bridging but it worked simply using the available configuration tools.
### Making It Work
To get the same MAC address we need to make sure g_ether initializes with something constant and sane. Setting options for module loading is the job of /etc/modprobe.d. If its a constant value then you can set an options entry, but I wanted to have the MAC address initialised by the serial number of the Pi0. I add two files to the raspberry pi file system. 

1. Create /etc/modprobe.d/g_ether.conf

`install g_ether /etc/modprobe.d/g_ether.sh`

2. Create /etc/modprobe.d/g_ether.sh

`#!/bin/bash`
`host_addr=$(/bin/sed "s/.*\(..\)\(..\)\(..\)\(..\)\(...\)/02:\1:\2:\3:\4:\5/" /proc/device-tree/serial-number)`
`dev_addr=$(/bin/sed "s/.*\(..\)\(..\)\(..\)\(..\)\(...\)/06:\1:\2:\3:\4:\5/" /proc/device-tree/serial-number)`
`/sbin/modprobe --ignore-install g_ether host_addr=$host_addr dev_addr=$dev_addr`

and then make sure its executable

`chmod a+x /etc/modprobe.d/g_ether.sh`

This grabs the serial number from the device tree, and uses sed to format it and generate two max addresses (a weirdness of the USB ethernet implementation). Finally we do the modprobe, forcing the two parameters in. The g_ether.conf file is used by modprobe (it only pays attention to .conf files) and basically just calls the shell script to install the driver, scanning and configuring the module.
### This still doesn't work right.
The method above works correctly almost always - but its still NQR(Not Quite Right). What is observed is that if the Pi is booted while plugged into the host g_ether gets loaded but it doesn't enable RNDIS. If a keyboard is plugged into the OTG port, and then the host is plugged in again, RNDIS comes up correctly. Alternatively if the loading of g_ether is put slightly later, in rc.local rather than in etc/modprobe.d everything works ok. Looks like we have a race condition somewhere.

dmesg when using rc.local
[   13.989144] using random self ethernet address
[   13.989158] using random host ethernet address
[   13.989168] using host ethernet address: 02:00:6b:89:8e:a0
[   13.989175] using self ethernet address: 06:00:6b:89:8e:a0
[   13.994658] usb0: HOST MAC 02:00:6b:89:8e:a0
[   13.994824] usb0: MAC 06:00:6b:89:8e:a0
[   13.994872] using random self ethernet address
[   13.994880] using random host ethernet address
[   13.995004] g_ether gadget: Ethernet Gadget, version: Memorial Day 2008
[   13.995012] g_ether gadget: g_ether ready
[   13.995026] dwc2 20980000.usb: bound driver g_ether


using /etc/modules-load.d/
[    3.018561] udc-core: couldn't find an available UDC - added [g_ether] to list of pending drivers
...
[    6.621709] using random self ethernet address
[    6.621729] using random host ethernet address
[    6.621742] using host ethernet address: 02:00:6b:89:8e:a0
[    6.621751] using self ethernet address: 06:00:6b:89:8e:a0
[    6.623152] usb0: HOST MAC 02:00:6b:89:8e:a0
[    6.631471] usb0: MAC 06:00:6b:89:8e:a0
[    6.631548] using random self ethernet address
[    6.631559] using random host ethernet address
[    6.631717] g_ether gadget: Ethernet Gadget, version: Memorial Day 2008
[    6.631729] g_ether gadget: g_ether ready
[    6.631746] dwc2 20980000.usb: bound driver g_ether
The problem appears to be a race in the registration of the g_ether and dwc2 modules. Both modules (indirectly) depend on udc_core, forcing it to load and initialise. If the gadget initialises prior to dwc2 it is supposed to be queued on a list of pending drivers, waiting for a udc driver to be loaded. However when the udc driver (dwc2) is loaded the pending queue is not processed and g_ether is never started. If the order is reversed its all ok. Hence we HAVE to enforce loading dwc2 prior to g_ether, or debug dwc2 and get it to correctly handle pending gadgets (to much like hard work). The easy way to fix this is to alter /etc/modprobe.d/g_ether.sh again to add /sbin/modprobe dwc2 infront of the load og g_ether, forcing the loading to be serialised (they occur on the same thread). 
Now that we have a consistent MAC address set we can configure the debian host. Previously you could do the following steps (perhaps so that you could log in) but every time you reboot the Pi0 it would stop working as the MAC addresses change. Use the Applications->Settings->Network Connections tool. Create a new ethernet device. On the Ethernet tab select the device (you can check this out with ip addr sh as you plug and unplug the pi - see the address that appears and disappears) and edit the entry, removing the device name and leaving ONLY the mac address (remove the brackets too). Next go to the IPv4 Settings tab and for the method select "Shared to other computers" which goes through and sets up the magic required to give the Pi and address, forwarding and masquerading.

## What about name resolution.
After all this work we should have name resolution taking place, using mDNS provided by avahi. This will allow us to resolve names like raspi.local to the ip address of the pi0 hanging off the USB port. But, if you are anything like me you have a love/hate relationship with avahi and for completely unknowable reasons it stops (and starts !!) working. I strongly suggest you install avahi-utils on both your pi and your host

`apt-get install avahi-utils`

and make liberal use of 

`avahi-browse --all -r -t | less`

to find out what avahi thinks is going on. sometimes much pain is caused by avahi not aging out a cache entry while you are messing around with interfaces, configurations and port mappings. By browsing the avahi database you can get a complete look at everything it has found so far, what its called, what it is and where, including which interface. You may notice that you see the same entity on different interfaces, this can cause avahi some grief as to which mapping it actually uses. If an old mapping has not aged out it may continue to use it even if it has seen the same entry on another interface.

## The long and winding road - a recap.
As can be seen there is a lot the goes into making your pi actually talk on the network. A lot of functionality is already baked in, and this post captures some of the work done by the myriad of unsung heroes that work on the kernel. But it also highlights that there is very little documentation out there that really tells you what is really going on and why whats suggested actually works. So now you not only have a pi talking to the internet via its USB interface but you have a small idea of all the things that actually have to line up before this happens.


