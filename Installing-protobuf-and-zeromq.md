# Android
## Prerequirements
* Install Qt SDK for Android
* Download and extract Android NDK and SDK

### ZeroMQ
See: [http://zeromq.org/build:android](http://zeromq.org/build:android) +
Compile fix: [http://stackoverflow.com/questions/21017296/how-to-build-zeromq-on-windows-with-cygwin](http://stackoverflow.com/questions/21017296/how-to-build-zeromq-on-windows-with-cygwin)

**Alter and execute the following commands**

    sudo ~/bin/android-ndk/build/tools/make-standalone-toolchain.sh --install-dir=/opt/android-toolchain
    export PATH=/opt/android-toolchain/bin:$PATH


    mkdir tmp
    cd tmp/

    export OUTPUT_DIR=/opt/zeromq-android

    git clone https://github.com/zeromq/zeromq4-x.git
    cd zeromq4-x/
    git checkout v4.0.5

    mv tools/curve_keygen.c tools/curve_keygen.cpp
    sed -i 's/\.c\>/&pp/' tools/Makefile.am
    rm -f tools/.deps/curve_keygen.Po
    ./autogen.sh
    ./configure --enable-static --disable-shared --host=arm-linux-androideabi --prefix=$OUTPUT_DIR \
    LDFLAGS="-L$OUTPUT_DIR/lib" CPPFLAGS="-fPIC -I$OUTPUT_DIR/include" LIBS="-lgcc"
    make
    sudo make install

    cd ..

### protobuf

    export PATH=/opt/android-toolchain/bin:$PATH
    export CFLAGS="-fPIC -DANDROID -nostdlib"
    export CC=arm-linux-androideabi-gcc
    export CXX=arm-linux-androideabi-g++
    export NDK=~/bin/android-ndk
    export SYSROOT=$NDK/platform/android-9/arch-arm
    export OUTPUT_DIR=/opt/protobuf-android

    git clone https://github.com/google/protobuf.git
    cd protobuf
    git checkout 2.6.1

    ./autogen.sh
    ./configure --enable-static --disable-shared --host=arm-eabi --with-sysroot=$SYSROOT CC=$CC CXX=$CXX --enable-cross-compile --with-protoc=protoc LIBS="-lc" --prefix=$OUTPUT_DIR
    make
    sudo make install
    
# Mac OSX and iOS
## Prerequirements
* install XCode from the App Store
* install [MacPorts](http://www.macports.org/install.php)

Then run

    sudo port selfupdate
    sudo port install libtool automake m4 autoconf pkgconfig zmq-devel py-protobuf protobuf-cpp


### ZeroMQ

Installs ZeroMQ libraries for iOS to `/opt/zeromq-ios`

    mdir tmp
    cd tmp
    git clone https://github.com/strahlex/libzmq-ios
    cd libzmq-ios
    chmod +x libzmq-ios.sh
    sudo ./libzmq-ios.sh

### protobuf

See https://gist.github.com/strahlex/10585771 installs protobuf to `/opt/protobuf-ios`

    curl    https://gist.githubusercontent.com/strahlex/10585771/raw/5332a281160711795eae7ece509df12580b461d0/build-protobuf-2.5.0.sh --output build-protobuf-2.5.0.sh
    chmod +x build-protobuf-2.5.0.sh
    sudo ./build-protobuf-2.5.0.sh

# Linux

Debian Wheezy 64-bit

Enable 3D acceleration and add user to vboxguest and video for OpenGL to work.

Use this script: https://gist.github.com/strahlex/e4b9137710e23723ab7a or

    sudo apt-get install build-essential subversion dh-autoreconf libgl1-mesa-dev

    mkdir tmp
    cd tmp
    svn checkout http://protobuf.googlecode.com/svn/tags/2.5.0/ protobuf-read-only
    cd protobuf-read-only
    ./autogen.sh
    ./configure
    make
    sudo make install
    
    cd ..
    
    git clone https://github.com/zeromq/zeromq4-x.git
    cd zeromq4-x
    ./autogen.sh
    ./configure     # add other options here
    make
    make check
    sudo make install

# Windows
VirtualBox Users: Enable 3D acceleration and install VirtualBox Guest Additions for OpenGL to work.

## Prerequirements
* Install Microsoft Visual Studio 2013 Express Edition
* Install Qt SDK for Windows (Use the MSVC2013 versions)
* Install Python 2.7 and add the install folder to the Path environemnt variable
* Install a command line git client (the GitHub client includes one)
* Install a command line svn client (http://sourceforge.net/projects/win32svn/)

### ZeroMQ
Open a cmd window:

    cd /
    git clone https://github.com/zeromq/zeromq4-x.git

Now start VS Express 2013 for Desktop and open the solution -C:\zeromq4-x\builds\msvc\msvc.sln- say yes to migrating the project to MSVC2013.

### protobuf
Open a cmd window:

    cd /

**TODO**

# Sailfish OS

**TODO**