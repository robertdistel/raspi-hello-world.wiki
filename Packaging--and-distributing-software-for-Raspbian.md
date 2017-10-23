In this section we cover packaging and distributing software for Raspbian and Debian.

We need to do three things:
1. Configure a webserver to serve the relevant data out
2. Package up our software after building into a .deb file
3. Create a repository structure with the correct metadata and correctly signed


## Using a Drobo5N as a repository server

Rather than set up (yet another) piece of hardware in the office I decided to use the NAS as the web server. It doesn't have to be publicly available, it just needs to serve up the repository on the internal AKA safe network. The NAS is a Drobo5N which packs a lot of functionality into a very small box, holding 10TB of NAS storage in the size of a shoe box. It turned out to be surprisingly easy to turn the NAS into a small web server but very badly documented, and there are a number of gotcha's along the way.

Firstly you will need to enable Apache through the Drobo Dashboard in the Drobo Applications section. It may be helpfull to install Dropbear as well, but it's not required. Dropbear is a lightweight ssh server, I have no idea how its meant to be configured, but it seems to support logging in though the Drobo admin account. ie. although you may have multiple SAMBA accounts configured, only the admin account will actually work. 
Apache appears to be a more or less normal default configuration (with all the security problems that entails) that is bound to port 8080. There are a bunch of drobo framework shell scripts that seems to set this port, and the apache service is used to deliver other drobo functionality, so you cant really fiddle with the configuration like a default apache install. 

Using ssh 
`ssh Admin@Drobo5n`

the path to the apache web directory is

`/mnt/DroboFS/Shares/DroboApps/apache/www`

with all subdirectories owned by root. ewh.

Fortunately this can also be accessed as a samba mount point. Drobo5N is my alias in my /etc/hosts file for the NAS

`//Drobo5N/DroboApps/`

at 

`apache/www`

You will need to login as the Drobo Admin user to get access to these locations. smbd on the drobo runs as root (ewh) and when logged in as Admin you have complete abilty to write all over the apache install via samba. Its a good thing this box isnt connected to the internet, I don't think it would last a minute....

From my Debian development box I can go
`mount -t cifs //Drobo5N/DroboApps /media/drobo5n/DroboApps -o credentials=~/.smbcredentials,sec=ntlm,uid=myuid,forceuid,gid=mygid,forcegid`

or add an entry into fstab

`//Drobo5N/DroboApps /media/drobo5n/DroboApps cifs credentials=~/.smbcredentials,sec=ntlm,uid=myuid,forceuid,gid=mygid,forcegid`

note the forceuid, forcegid lines - this lets you operate on the drobo directories as yourself, rather than having to be root...


## making the package - quick and dirty method

this builds boost from the boost install directory

Copy the description from the previous version of libboost

`cat << EOF > description-pak`
`The Boost web site provides free, peer-reviewed, portable C++ source`
 `libraries. The emphasis is on libraries which work well with the C++`
 `Standard Library. One goal is to establish "existing practice" and`
 `provide reference implementations so that the Boost libraries are`
 `suitable for eventual standardization. Some of the libraries have`
 `already been proposed for inclusion in the C++ Standards Committee's`
 `upcoming C++ Standard Library Technical Report.`
`EOF`

and run checkinstall, providing the package name, version and architecture

`sudo checkinstall -D --fstran=yes --install=no --pkgname=libboost-all-dev --pkgversion=1.64.0 --pkgarch=amd64 ./bjam install `

## Adding debian repositories

The reference to your repository must be added to the list of sources used by apt.

`add-apt-repository "http://drobo5n:8080/ amd64/"`

Watch out for the quotes!

You may need to add the apt software management tools for the add-apt-repository tool

`sudo apt-get install software-properties-common`

or add an entry 
`vi /etc/apt/sources.list` 
or add a file into  
`/etc/apt/sources.list.d` 
that ends with .list which contains the repository description

It's just a little buggy, for the drobo the repo doesn't run on port 80, according to the documentation I should be able to suffix a port number, but if I include a path and a port number in my URL it ignores the port number, so there is very little variablility in structure

ie. only

`deb http://drobo5n:8080/ stretch main`

works.

Note that I can't use 
`http://drobo5n/myPathToTheRepo:8080/ stretch main `
as the port gets ignored, as does
`http://drobo5n/myPathToTheRepo/:8080 stretch main `
or even
`http://drobo5n/myPathToTheRepo:8080 stretch main `

## Signing the Repo

You need to sign the repo in order to prove the provenance of the repo, and to stop warning messages about using unsigned repos.
First you need a gpg RSA key - this is the mandrolic section, you will need to enter an identity (ie. an email address and name)

`gpg --gen-key`

and turn the binary gpg entry into a file that can be used by apt

`gpg --armor --export my@email.address > my@email.address.gpg.key`

To sign a package, get the package signing tools

`apt-get install dpkg-sig reprepro`

Sign the package - this uses the default gpg key - which should/may be the gpg key you just generated - this seems really dodgy and I would like to see some more options to specify the signing identity

`dpkg-sig --sign builder mypackage_0.1.2_amd64.deb`

After signging all your packages you need to construct the repo and import them into the repository

From the root of the webserver you create a conf folder and create a file called distributions - this describes the distribution

`cat << EOF >> distribution`
`Origin: apt.myserver.com`
`Label: apt repository`
`Codename: stretch`
`Architectures: amd64`
`Components: main`
`Description: My debian package repo`
`SignWith: yes`
`Pull: stretch`
`EOF`

For multiple distros concatenate the sections together in the same distribution file.

Now at the root of your repository (ie. at www/ - aka conf/..) add in the required packages

`reprepro --ask-passphrase -Vb . includedeb stretch  /absolute/path/to/mypackage_0.1.2_amd64.deb`

this creates the repository structure, signs the package(s) and copy the packages into the repository.

Finally we need to make apt aware of our public key. this needs to be done for each user of the repository. The easiest way to do this is copy the public key to the root of the web server

`cp my@email.address.gpg.key www/public.key`


and then for each user of the repo

`wget -O - http://drobo5n.local:8080/public.key | sudo apt-key add -`

to make apt aware of the public key.

you can now use apt-get update to reload your view of the repo, and apt-get install to install your packages

