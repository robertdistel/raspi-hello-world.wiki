This page describes the modifications required by a Debian 9.0 (Stretch) installation to set up a Standard Development Environment

## Development tools and toolchains

The purpose of this environment is to perform IDE hosted cross-platform development for Raspberry Pi family boards using the Eclipse (Oxygen) environment.

Firstly we need a (large) bunch of packages - and banging in and out of root is annoying

Set up sudo. If you created a root account when you set stretch up you wont have a working sudo

* su - 
* apt-get install sudo
* adduser myusername sudo

Close the shell down and reload - so that the new shell process can inherit your new group membership

Now install a whole bunch of new packages

* apt-get install build-essential module-assistant linux-headers-4.9.0-3-amd64 gitk chromium cifs-utils openjdk-8-jre openjdk-8-jdk gdb gdb-multiarch linux-perf valgrind iperf bc libncurses5-dev automake libtool bison flex texinfo gawk curl cvs libexpat1-dev python-dev subversion gcj-jdk gperf help2man quilt parted realpath qemu-user-static debootstrap zerofree pxz zip dosfstools bsdtar libcap2-bin grep rsync

This grabs the local build tools and system headers, gitk and chrome (cause I like them), tools so I can mount my NAS java stuff at the right version for eclipse (java 8 ) gdb with multiarch (setting up for cross platform debugging) and some useful tools (perf, valgrind and iperf) bc (used by the Raspbian build scripts) libncurses5-dev automake libtool bison flex texinfo gawk curl cvs libexpat1-dev python-dev subversion gcj-jdk gperf help2man are used by cross compiler tool build chains (crosstool-ng), quilt parted realpath qemu-user-static debootstrap zerofree pxz zip dosfstools bsdtar libcap2-bin grep rsync are used to build raspberry pi images


## Profiles
Many tools require environment settings, paths etc, and may be invoked either from your shell, or from your X Desktop Manager. Ideally you want to configure in one place only, rather than all over the show. With this setup you get environments that are available to both your terminals and when you start an application through a desktop shortcut.

Create a .profile in your ~/ directory if its not already there and then add in

* if [ -f ~/.profile ]; then
*  . ~/.profile
* fi

at the end of your bash_profile and .xsessionrc

this ensures that you can add path changes and environment variables into one place that will be picked up by both your bash shells and eclipse if you start it from a short cur (or anything else started from the GUI)

## NAS - Quick And Dirty
To get your NAS mounting the quick and dirty way you need to edit /etc/fstab and add

* //MyNAS/MyNasMountPoint /media/MyNas/MyNasMountpoint cifs credentials=/home/MyDebianHomeDirectory/.smbcredentials

and then put my credentials in my home directory in the smbcredentials file

* username=MyNASUserName
* password=MyNASUserNamePassword

Not the most elegant method, but it gets the job done.








 
