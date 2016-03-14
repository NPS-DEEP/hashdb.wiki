**hashdb** v3.0 is becoming available for Windows, Linux, and Mac platforms.  This guide describes installing **hashdb** to Fedora 23.  Windows and Macintosh instructions will be available soon.

The following *hashdb* components are installed:

  * The *hashdb* program.
  * The *hashdb* C++ library
  * The *hashdb* Python module

# Fedora 23
## Setup
Set up the build environment:

    sudo dnf update
    sudo dnf groupinstall development-tools
    sudo dnf install libtool
    sudo dnf install gcc-c++
    sudo dnf install clang
    sudo dnf install openssl-devel
    sudo dnf install swig
    sudo dnf install python-devel

Not all of these packages are required.  Currently, the `clang` compiler is used instead of GCC 5.3.1 to avoid a test failure.  The `swig` and `python-devel` packages are only required if you want to build the *hashdb* Python extension module.

## Download hashdb
    sudo dnf install git
    git clone https://github.com/NPS-DEEP/hashdb.git
    cd hashdb

## Select the hashdb 3.0 branch
Until hashdb 3.0 is moved to the master branch, use the `new_hashdb_3.0` branch:

    git checkout new_hashdb_3.0

## Build hashdb
Note: Currently, GCC 5.3.1 20151207 on FC23 does not pass all tests. Please use another compiler, for example select clang by typing `configure CC=clang CXX=clang++`.  To run the test suite, type `make check`.

### Build as administrator
    sh bootstrap.sh
    ./configure CC=clang CXX=clang++
    ./make
    ./sudo make install

### Build as user
    sh bootstrap.sh
    ./configure CC=clang CXX=clang++ --prefix=$HOME/local/ --exec-prefix=$HOME/local CPPFLAGS=-I$HOME/local/include/ LDFLAGS=-L$HOME/local/lib
    make
    make install

### Cross-compile for Windows
**NOTE: In the future, you may download the Windows installer instead of doing this.**

To build multiple configurations, use VPATH builds.  Build the Windows configuration under `win32/`:

    mkdir win32
    cd win32
    mingw64-configure
    make

`make` will create the Windows installer.

To keep configurations straight, you may wish to build your native Linux/Mac configuration under `build/`:

    mkdir build
    cd build
    ../configure


## Running *hashdb*
The following shell variable settings allow *hashdb* resources to be visible at the command prompt.  Please see output from `make install` to find your paths if they are different.  If you like, you might put these settings in your `~/.bashrc` file.

### When installed as administrator
* The *hashdb* tool should automatically be accessible.
* The *hashdb.py* interface can be made available by typing `export PYTHONPATH=/usr/local/lib/python2.7/site-packages:/usr/local/lib64/python2.7/site-packages`, which provides access the installed `python.py` and `_python.so` resources, respectively.

### When installed as user
* The *hashdb* tool can be made available by typing `export PATH=$HOME/local/bin:$PATH`.  
* The *hashdb.py* interface can be made available by typing `export PYTHONPATH=~/local/lib/python2.7/site-packages:~/local/lib64/python2.7/site-packages`, which provides access the installed `python.py` and `_python.so` resources, respectively.


# Mac
We recommend using MacPorts:

    sudo port install autoconf automake pkgconfig
