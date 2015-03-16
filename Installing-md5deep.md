**md5deep** is available [here](https://github.com/jessek/hashdeep/releases/tag/release-4.4).  Here are platform-specific instructions for installing **md5deep**.

# Windows Users
Download and configure to use **md5deep**:

1. Download `md5deep-4.4.zip` from [here](https://github.com/jessek/hashdeep/releases/download/release-4.4/md5deep-4.4.zip).
2. Unzip the downloaded `.zip` file into a directory.
3. Please either copy the unzipped `md5deep64.exe` file to your working directory or else update your `PATH` environment variable to include the path to the directory containing the `md5deep64.exe` file.

# Fedora Users
Please install **md5deep** by typing:

    sudo yum install md5deep

# CentOS/RHEL Users

Depending on which version of CentOS/RHEL you are using and the repos you have installed, you might be able to using yum to install md5deep, that is,

    sudo yum install md5deep

If md5deep isn't found, you can try to enable all the repos you have to search for and install it:

    sudo yum install --enablerepo=* md5deep

Otherwise, please download **md5deep** using `wget` or from [here](https://github.com/jessek/hashdeep/archive/release-4.4.tar.gz), build it, and install it.  To install globally using sudo, please type:

    wget https://github.com/jessek/hashdeep/archive/release-4.4.tar.gz
    tar -xvf release-4.4.tar.gz
    cd hashdeep-release-4.4
    sh bootstrap.sh
    ./configure
    make
    sudo make install
To install in your local space without sudo, please type:

    ./configure --prefix=$HOME/local/ --exec-prefix=$HOME/local CPPFLAGS=-I$HOME/local/include/ LDFLAGS=-L$HOME/local/lib
    make
    make install

# Mac Users
Please install **md5deep** using MacPorts:

    sudo port install md5deep