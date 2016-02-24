This page outlines steps required for preparing a release for distribution.  **This page is provided as a reference for internal use, and is not relevent for users who want to download and use hashdb.**

# Setup
Configure mingw for a Windows build using `bulk_extractor/src_win/CONFIGURE_F20.bash`.

# Use parallel build trees
Use parallel builds (VPATH builds) for each configuration

* Native Linux:

        mkdir build
        cd build
        ../configure
        make

* Windows:

        mkdir win64
        cd win64
        mingw64-configure
        make win_installer



If not done already, prepare your Fedora 20 system so it can cross-compile to Windows using MinGW.  The following is sufficient preparation for both *bulk_extractor* and *hashdb*:

    cd bulk_extractor/src_win
    ./CONFIGURE_F20.bash

# Old Instructions (hashdb 2.0)
Make sure your git repository of hashdb is current.  Type:

 cd hashdb
 make pull
If `make pull` doesn't work (because the makefile does not exist), build the makefile and try again:

    sh bootstrap.sh
    ./configure
    make pull

If the Version of *hashdb* needs to be updated, edit the version value in the `configure.ac` file.  Also, if needed, prepare the matching `doc/announce/version*.md` file.  After making the changes, push the change:
    git add configure.ac
    git add doc/announce/version*.md
    git commit -m "update version"
    git push

Prepare the .tar.gz source distribution:
    ./configure
    make dist

Upload the .tar.gz file using a tool such as <tt>scp</tt>.

Prepare the Windows distribution:
    make distclean
    cd src_win
    make clean
    make

Upload the Windows .src installer file.

Also, install the hashdb library and header file into the MinGW environment so that '''bulk_extractor''' builds with this latest '''hashdb''':
    sudo make install

The process for preparing for a '''bulk_extractor''' distribution is similar.  Be sure that '''hashdb''' is installed before installing '''bulk_extractor''' so that '''bulk_extractor''' is compiled with the latest '''hashdb'''.