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
We proceed as follows:

We have to initialize the USB firmware in the SoC. 

Add the dwc2 device tree overlay into the base device tree. The base device tree describes the method of initializing the hardware on the Pi zero - it doesn't seem to actually load the required modules.The device tree sets up the right pins and allocates hardware resources - this is particularly relevant in many SoC as there is insufficient pin count to allocate all possible internal peripherals to external resources. The device trees are "discovered" in three ways. The first part of the booststrap (running on the videocore GPU - the ARM has not yet been started) determines the type of baseboard (ie. pi2B+). This determines the base device tree *.dtb file to load from the /boot partition. The external i2c is then enabled and is probed for a Pi Hat eprom. The eprom contains the name of the device tree overlay to use. The *.dto file is merged into the device tree. Next the config.txt is parsed   and applies any device overlays specified to the base device tree.  and the config.txt is parsed to find other overlays to apply. We add the command
dtoverlay=dwc2

to force the loading of the dwc2 overlay - this enables the USB interface into an OTG supportable mode.

we still need a driver to support the hardware, the overlay has the hardware in the correct state, but nothign is going to happen until the module is loaded as well. 

The kernel has a standard way of parseing "cmd line" arguments for booting. The method given sets modules-load=dwc2,g_ether on the command line after rootwait. This seems a little off. modules-load= is a method provided by systemd-modules-load.service - hence launched by system d after the start of the kernel. The usual way of configuring this is by adding an entry under /usr/lib/modules-load.d/*.conf

I would recommend 

echo "g_ether" > /usr/lib/modules-load.d/g_ether.conf
echo "dwc2" > /usr/lib/modules-load.d/dwc2.conf


