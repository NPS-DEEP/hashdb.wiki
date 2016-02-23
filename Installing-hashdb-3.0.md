**hashdb** v3.0 is becoming available for Windows, Linux, and Mac platforms.  This guide describes installing **hashdb** to Fedora 23.  Windows and Macintosh instructions will be available soon.

# Fedora 23
## Setup
Set up the build environment:

    sudo dnf update
    sudo dnf groupinstall development-tools
    sudo dnf install libtool
    sudo dnf install gcc-c++
    sudo dnf install openssl-devel

## Download hashdb
    sudo dnf install git
    git clone https://github.com/NPS-DEEP/hashdb.git
    cd hashdb

## Build hashdb
### Build as administrator
    sh bootstrap.sh
    ./configure
    ./make
    ./sudo make install

### Build as user
    sh bootstrap.sh
    ./configure --prefix=$HOME/local/ --exec-prefix=$HOME/local CPPFLAGS=-I$HOME/local/include/ LDFLAGS=-L$HOME/local/lib
    make
    make install

# Mac
We recommend using MacPorts:

    sudo port install autoconf automake pkgconfig
