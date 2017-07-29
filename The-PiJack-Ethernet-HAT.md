## Setup
The nice thing about the PiJack is the ease of setup - it really is a plug and go experience. Attach the HAT to a Pi 0, plug in the ethernet cable and off you go. The device is detected and the appropriate device tree overlay loaded. Out of the box with a default raspbian installation the ethernet interface is enabled for DHCP and autoconfigures. It took about 1 minute to get it going in a basic setup.

## Tweeks
The autodetection works fine, but we can still tweek it further. Before doing any tweeking I add 

`dtdebug=1`

as the first line in /boot/config.txt. This enables logging of the device tree processing by the Video Core GPU bootloader. For those not aware the boot loader of the RPi is actually the GPU, and the initialisation of the device tree is performed by the GPU, reading the system configuration using the GPU's i2c. 
Using

`sudo vcdbg log msg 2>&1 | less`

we can see what is happening during the boot, prior to the kernel (or indeed the ARM CPU) starting. This gives us some interesting tidbits 

`01706.298: brfs: File read: /mfs/sd/bcm2708-rpi-b-plus.dtb`

`001706.320: Loading 'bcm2708-rpi-b-plus.dtb' to 0x435198 size 0x3c60`

I am using a Pi0 - but it is identified as a pi-b-plus. Thus it loads the bcm2708-rpi-b-plus base device tree. Hmm.
Next it detects the HAT overlay - and pulls the overlay information out of the i2c. This is probably a bad idea - because bugs - and it should just load the overlay name from the eprom and load it from /boot/overlay or perhaps not do anything at all (because its not needed for booting). < rant > Really we went through all this crap with PCI and USB (heck, I wrote a 256byte boot loader for the Apple IIe proms once upon a time - this makes me feel right at home in primordial soup) , why do we need to invent ANOTHER way of doing this. < /rant >
Continuing on it then overrides the SPI speed (because I felt like it)

`001783.084: Loaded HAT overlay`

`001783.100: dtparam: speed=25000000`

`001783.290: dtdebug: Found override speed`

`001783.340: dtdebug:   override speed: cell target spi-max-frequency @ offset 0 `

We see the fix ups in the next block as it patches the device tree.

## How it Works

Once the kernel starts it treis to load the correct drivers. In enc28j60-overlay.dts we see that the overlay declares

`eth1: enc28j60@0{`

` compatible = "microchip,enc28j60";`

The device is hooked to the spi port - looking at /sys/devices we see

`cat /sys/devices/platform/soc/20204000.spi/spi_master/spi0/spi0.0/modalias` 

**spi:enc28j60**


a - huh.... this is different from the .dts. The reason appears to be that the overlay pulled out of the eprom is not quite the same as the one in the linux source tree. To deal with this slight difference the kernel module deals with all possible permutations of names

`cat  /lib/modules/4.9.35+/modules.alias | grep enc28j`

**alias spi:enc28j60 enc28j60**

**alias of:N\*T\*Cmicrochip,enc28j60C\* enc28j60**

**alias of:N\*T\*Cmicrochip,enc28j60 enc28j60**

so it can deal with all flavors of device tree - sigh...

## Performance

We can use two tools to probe the PiJack performance - iperf and ethtool
`apt-get ethtool iperf`

Firstly probing with ethtool we get
`pi@raspi0:~ $ sudo ethtool eth0`

`Settings for eth0:`

	`Supported ports: [ TP ]`

	`Supported link modes:   10baseT/Half 10baseT/Full `

	`Supported pause frame use: No`

	`Supports auto-negotiation: No`

	`Advertised link modes:  Not reported`

	`Advertised pause frame use: No`

	`Advertised auto-negotiation: No`

	`Speed: 10Mb/s`

	`Duplex: Half`

	`Port: Twisted Pair`
	`PHYAD: 0`

	`Transceiver: internal`

	`Auto-negotiation: off`

	`MDI-X: Unknown`

	`Current message level: 0x00000036 (54)`

			       ` probe link ifdown ifup`

Not many suprises other than the duplex mode. Almost nothing is half duplex - my hub supports full so lets turn that on. 

`pi@raspi0:~ $ sudo ip link set eth0 down`

`pi@raspi0:~ $ sudo ethtool -s eth0 duplex full`

`pi@raspi0:~ $ sudo ip link set eth0 up`








