Following instructions from [PyRosetta online documentation](http://www.pyrosetta.org/documentation#TOC-Building-PyRosetta-from-source). All installs are local to the user. 

It is recommended that one uses the default binaries provided by PyRosetta. However, the following scenarios are reasons for installing PyRosetta from source

* You need to have bindings for your own custom C++ code that is not part of Rosetta master branch
* PyRosetta needs to run custom-build Python (for example if you would like to use some Python packages from MacPorts, Fink or Homebrew who deploy its own version of Python)
* You need to use a different version of Python
* You can't install GLIBC required by pre-build binaries
* You are running on a 32Bit system


1. Download Academic Version of Rosetta software  
1. Install Python >= 2.5
1. [Install Cmake](http://www.cmake.org/install/)
```
./bootstrap --prefix=~/Applications/
make
make install
```
1. Install GCCXML
```
mkdir gccxml-cvs
cd gccxml-cvs
cvs -d :pserver:anoncvs@www.gccxml.org:/cvsroot/GCC_XML co -D 2009-04-15 gccxml
mkdir gccxml-build
cd gccxml-build
cmake ../gccxml -DCMAKE_INSTALL_PREFIX:PATH=~/Applications/

make && make install
```
