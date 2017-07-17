sing a drobo as a repository server

Install dropbear and enable apache through the Drobo Dashboard  -Drobo Applications

Drobo runs an apache server on 8080 which you can load pages onto through samba

The drobo places this data under the DroboApps share

You will need to login as Admin to get access to these locations

mount -t ciapt-get install dpkg-sigfs //Drobo5N/DroboApps /media/drobo5n/DroboApps -o credentials=~/.smbcredentials,sec=ntlm,uid=robert,forceuid,gid=robert,forcegid

add to fstab as
//Drobo5N/DroboApps /media/drobo5n/DroboApps cifs credentials=~/.smbcredentials,sec=ntlm,uid=robert,forceuid,gid=robert,forcegid

note the forceuid, forcegid lines - this lets you operate on the drobo directories as yourself, rather than having to be root...


making the package - quick and dirty

this builds boost from the boost install directory

Copy the description from the previous version of libboost

cat << EOF > description-pak
The Boost web site provides free, peer-reviewed, portable C++ source
 libraries. The emphasis is on libraries which work well with the C++
 Standard Library. One goal is to establish "existing practice" and
 provide reference implementations so that the Boost libraries are
 suitable for eventual standardization. Some of the libraries have
 already been proposed for inclusion in the C++ Standards Committee's
 upcoming C++ Standard Library Technical Report.
EOF

sudo checkinstall -D --fstran=yes --install=no --pkgname=libboost-all-dev --pkgversion=1.64.0 --pkgarch=amd64 ./bjam install 




adding debian repositories

add-apt-repository http://drobo5n:8080/ amd64/

either add an entry into vi /etc/apt/sources.list or add a file into vi /etc/apt/sources.list.d that ends with .list which contains the repository description

its just a little buggy,

for the drobo the repo doesnt run on port 80, according to the documentation I should be able to suffix a port number, but if I include a path and a port number in my URL it ignores the port number, so there is very little variablility in structure

deb http://drobo5n:8080/ stretch main

note that I cant use 
http://drobo5n/myPathToTheRepo:8080/ stretch main 
as the port gets ignored, as does
http://drobo5n/myPathToTheRepo/:8080 stretch main 
or even
http://drobo5n/myPathToTheRepo:8080 stretch main 

You need to sign the repo in order to prove the provenance of the repo

First you need a gpg RSA key - this is the mandrolic section, you will need to enter an identity (ie. an email address and name)

gpg --gen-key

and turn the binary gpg entry into a file that can be used by apt

gpg --armor --export my@email.address > my@email.address.gpg.key

To sign a package 

Get the package signing tools

apt-get install dpkg-sig reprepro

sign the package - this uses the default gpg key - which should/may be the gpg key you just generated - this seems really dodgy and I would like to see some more options to specify the signing identity

dpkg-sig --sign builder mypackage_0.1.2_amd64.deb

After signging all your packages you need to construct the repo and import them into the repository

From the root of the webserver you create a conf folder and create a file called distributions - this describes the distribution

cat << EOF >> distribution
Origin: apt.myserver.com
Label: apt repository
Codename: stretch
Architectures: amd64
Components: main
Description: My debian package repo
SignWith: yes
Pull: stretch
EOF

For multiple distros concatenate the sections together in the same distribution file.

Now at the root of your repository (ie. at www/ - aka conf/..) set up add in the requried packages

reprepro --ask-passphrase -Vb . includedeb stretch  /absolute/path/to/mypackage_0.1.2_amd64.deb

this creates the repository structure and signs it copying the packages into the repository

Finally we need to make apt aware of our public key. this needs to be done for each user of the repository. The easiest way to do this is copy the public key to the root of the web server

cp my@email.address.gpg.key www/public.key


and then for each user of the repo

wget -O - http://drobo5n/public.key | sudo apt-key add -

to make apt aware of the repo

you can now use apt-get update to reload your view of the repo, and apt-get install to install your packages

