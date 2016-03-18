**NOTE: Users should download a pre-built Windows installer instead of doing this.**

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
