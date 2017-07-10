I am setting up eclipse to do C/C++ development fro a Raspberry Pi using cross development tool chains, with git as my version management tool. To demo this I am going to build and debug the sdtool from //github.com/BertoldVdb/sdtool.git as my example.

## Obtaining Eclipse

For reasons that are completely unfathomable the best way to get eclipse is to obtain the tarball, there is no uptodate deb package. Fortunately its easy to install from the tar provided you have installed the correct java version already - see previous entries in this wiki.

* wget -o eclipse-cpp-oxygen-RC3-linux-gtk-x86_64.tar.gz http://www.eclipse.org/downloads/download.php?file=/technology/epp/downloads/release/oxygen/RC3/eclipse-cpp-oxygen-RC3-linux-gtk-x86_64.tar.gz\&r=1
* tar -xzf eclipse-cpp-oxygen-RC3-linux-gtk-x86_64.tar.gz

this creates eclipse in your home directory in the eclipse directory.

Grab




