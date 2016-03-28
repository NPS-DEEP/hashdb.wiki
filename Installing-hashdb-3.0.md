A pre-Alpha preview of *hashdb* v3.0 is now available for Windows, Linux, and Mac platforms.  *hashdb* v3.0 provides the following components:

  * The *hashdb* program.
  * The *hashdb* C++ library
  * The *hashdb* Python module (not available on Windows yet)

# Windows
1. Uninstall any previous versions of *hashdb* and *bulk_extractor*.
1. Download and install the pre-alpha *hashdb* and *bulk_extractor* Windows installers from [here](http://digitalcorpora.org/downloads/hashdb/experimental).  A compatible version of SectorScope is also available at this link.

# Linux Flavors
The syntax shown here is for Fedora 23.  Several *hashdb* components may be built, depending on how much you have installed:

* The *hashdb* C++ library, the *hashdb* program, and test set 1 for testing LMDB components are always built.
* The Python test set 2 for testing the *hashdb* program, if Python is installed.
* Python bindings and test set 3 for testing Python bindings, for Linux, if Python and SWIG are installed.
* The Windows installer if the MingGW cross-compiler environment is set up.
* Python bindings for Windows is still underway.

Once configured, please run `make check` to verify that all three of the test sets ran successfully.  If a test set is unexpectedly missing, please inspect output from running the configure script for warnings about missing packages.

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
    git clone https://github.com/NPS-DEEP/hashdb.git
    cd hashdb

## Select the hashdb 3.0 branch
Until hashdb 3.0 is moved to the master branch, use the `new_hashdb_3.0` branch:

    git checkout new_hashdb_3.0

## Build hashdb
Note: Currently, GCC 5.3.1 20151207 on FC23 does not pass all tests. Please use another compiler, for example select clang by typing `configure CC=clang CXX=clang++`.  To run the test suite, type `make check`.

### Build as administrator
    ./bootstrap.sh
    ./configure CC=clang CXX=clang++
    ./make
    ./sudo make install

### Build as user
    sh bootstrap.sh
    ./configure CC=clang CXX=clang++ --prefix=$HOME/local/ --exec-prefix=$HOME/local CPPFLAGS=-I$HOME/local/include/ LDFLAGS=-L$HOME/local/lib
    make
    make install

## Running *hashdb*
The following shell variable settings allow *hashdb* resources to be visible at the command prompt.  Please see output from `make install` to find your paths if they are different.  If you like, you might put these settings in your `~/.bashrc` file.

### When installed as administrator
* The *hashdb* tool should automatically be accessible.
* The *hashdb.py* interface can be made available by typing `export PYTHONPATH=/usr/local/lib/python2.7/site-packages:/usr/local/lib64/python2.7/site-packages`, which provides access the installed `python.py` and `_python.so` resources, respectively.

### When installed as user
* The *hashdb* tool can be made available by typing `export PATH=$HOME/local/bin:$PATH`.  
* The *hashdb.py* interface can be made available by typing `export PYTHONPATH=~/local/lib/python2.7/site-packages:~/local/lib64/python2.7/site-packages`, which provides access the installed `python.py` and `_python.so` resources, respectively.


# Mac
Homebrew:

    ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

MacPorts:

    sudo port install autoconf automake pkgconfig

