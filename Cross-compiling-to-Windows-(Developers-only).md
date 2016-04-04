**NOTE: For Developers only -- Users should download a pre-built Windows installer instead of doing this.**

Run this setup script to set up a Fedora 23 system to cross-compile *hashdb*:

    cd src_win
    ./CONFIGURE_F23.bash

To build multiple configurations, use VPATH builds.  Build the Windows configuration under `win32/`:

    mkdir win32
    cd win32
    mingw64-configure
    make

`make` will create the Windows installer under `win32/src_win/`.

To keep configurations straight, you may wish to build your native Linux/Mac configuration under `build/`:

    mkdir build
    cd build
    ../configure
