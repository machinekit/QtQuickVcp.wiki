# Android
Build instruction for Android toolchain on Linux
## Prerequisites
* Install [Qt SDK for Android](http://www.qt.io/download-open-source/)
* Download and extract [Android NDK](http://developer.android.com/ndk/downloads/index.html) and [Android SDK](http://developer.android.com/sdk/index.html#Other)
* Install curl

### Stand-alone Android toolchain
First create a Android Stand-alone toolchain:

    sudo ~/bin/android-ndk/build/tools/make-standalone-toolchain.sh --install-dir=/opt/android-toolchain --arch=arm
    export PATH=/opt/android-toolchain/bin:$PATH

### libsodium
**Not yet necessary. Skip this step.**

    git clone https://github.com/jedisct1/libsodium.git
    cd libsodium
    git checkout v1.0.8
    sh autogen.sh
    ./configure --enable-static --disable-shared --prefix=$OUTPUT_DIR
    make
    sudo make install

### ZeroMQ
Alter and execute the following commands

    mkdir tmp
    cd tmp/

    export OUTPUT_DIR=/opt/zeromq-android
    export RANLIB=/opt/android-toolchain/bin/arm-linux-androideabi-ranlib

    git clone https://github.com/zeromq/zeromq4-x.git
    cd zeromq4-x/
    git checkout v4.0.7

    # fix compile problems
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

    # Latest and greatest, you might prefer 2.5.0 since it is usually installed in your distro
    git clone https://github.com/google/protobuf.git
    cd protobuf
    git checkout v2.6.1

    ./autogen.sh
    ./configure --enable-static --disable-shared --host=arm-eabi --with-sysroot=$SYSROOT CC=$CC CXX=$CXX --enable-cross-compile --with-protoc=protoc LIBS="-lc" --prefix=$OUTPUT_DIR
    make
    sudo make install
    
# Mac - OS X and iOS
## Prerequisites
* Update [OSX to the latest version](http://www.apple.com/osx/how-to-upgrade/) (or you may not be able to deploy to your device)
* Install [XCode from the App Store](https://itunes.apple.com/us/app/xcode/id497799835)
* Install [XCode command line tools](http://railsapps.github.io/xcode-command-line-tools.html)
* Install [MacPorts](http://www.macports.org/install.php)
* Install [Qt SDK for Mac OSX and iOS](http://www.qt.io/download-open-source/)

Then run

    sudo port selfupdate
    sudo port install libtool automake m4 autoconf pkgconfig


### ZeroMQ
#### OSX
Install ZeroMQ to `/opt/local`

    git clone https://github.com/zeromq/zeromq4-x.git
    cd zeromq4-x
    git checkout v4.0.5
    sh autogen.sh
    ./configure --disable-static --enable-shared --prefix=/opt/local CC=clang CXX=clang++ CXXFLAGS="-std=c++11 -stdlib=libstdc++ -O3" LDFLAGS="-stdlib=libstdc++"
    make
    sudo make install

#### iOS
Installs ZeroMQ libraries for iOS to `/opt/zeromq-ios`

    mkdir tmp
    cd tmp
    git clone https://github.com/strahlex/libzmq-ios
    cd libzmq-ios
    chmod +x libzmq-ios.sh
    sudo ./libzmq-ios.sh

### protobuf
#### OSX
Since Yosemite one needs to compile a protobuf library that is compatible with libstdc++.

    git clone https://github.com/google/protobuf.git
    cd protobuf
    git checkout v2.6.1
    sh autogen.sh
    ./configure --disable-shared --enable-static --prefix=/opt/local CC=clang CXX=clang++ CXXFLAGS="-std=c++11 -stdlib=libstdc++ -O3" LDFLAGS="-stdlib=libstdc++"
    make
    sudo make install

#### iOS
See https://gist.github.com/strahlex/847dc5f320a21f1a9977 installs protobuf to `/opt/protobuf-ios`

    curl    https://gist.githubusercontent.com/strahlex/847dc5f320a21f1a9977/raw/f3baa89c9aa7ff3300d4453b847fc3d786d02ba8/build-protobuf-2.6.1.sh --output build-protobuf-2.6.1.sh
    chmod +x build-protobuf-2.6.1.sh
    sudo ./build-protobuf-2.6.1.sh

# Linux

Debian Wheezy 64-bit

Enable 3D acceleration and add user to vboxguest and video for OpenGL to work.

Use this script: https://gist.github.com/strahlex/e4b9137710e23723ab7a or

    sudo apt-get install build-essential subversion dh-autoreconf libgl1-mesa-dev

    mkdir tmp
    cd tmp
    git clone https://github.com/google/protobuf.git
    cd protobuf
    git checkout v2.6.1
    ./autogen.sh
    ./configure
    make
    sudo make install
    
    cd ..
    
    git clone https://github.com/zeromq/zeromq4-x.git
    cd zeromq4-x/
    git checkout v4.0.5
    ./autogen.sh
    ./configure     # add other options here
    make
    make check
    sudo make install

# Windows
VirtualBox Users: Enable 3D acceleration and install VirtualBox Guest Additions for OpenGL to work.

## Prerequisites
* Install everything to `C:\bin`
* Install Microsoft Visual Studio of your choice
 * [2015 Community Edition](https://www.visualstudio.com/en-us/downloads/download-visual-studio-vs.aspx)
 * [2013 Express Edition](https://www.microsoft.com/en-us/download/details.aspx?id=44914)
* Install [Qt SDK](http://www.qt.io/download-open-source/) for Windows (Use the MSVC2015 or MSVC2013 version depending on Visual Studio)
* Install [Python 2.7](https://www.python.org/download/releases/2.7/) and add the install folder to the Path environment variable
* Install a git command line client (VS2015 comes with Python or [Git for Windows](https://git-for-windows.github.io/) is fine, select add to Windows Path in setup)
* Create a link from your users directory to `C:\bin`
 * Run in cmd window as administrator: `mklink /D C:\Users\%USERNAME%\bin C:\bin`

### ZeroMQ
Open a cmd window:

    cd C:\bin
    git clone https://github.com/zeromq/zeromq4-x.git
    cd zeromq4-x
    git checkout v4.0.5

Now start Visual Studio and open the solution `C:\zeromq4-x\builds\msvc\msvc11.sln` say yes to migrating the project to the new format.

Wait a few seconds until parsing the header files is finished. Then select the Release build.

Now right click on the libzmq project in the Solutions Explorer and click build.

Now select the x64 build.

Now right click on the `libzmq11` project in the Solutions Explorer and click build.

Copy the `libzmq.dll` and `libzmq.pdb` files from `zeromq4-x\bin\Win32` to the `Qt\<version>\<release>\bin` folder.

Same for `x64`

### protobuf
Open a cmd window:

    cd C:\bin
    git clone https://github.com/google/protobuf.git
    cd protobuf
    git checkout v2.6.1

Now start Visual Studio and open the solution `C:\protobuf\vsprojects\protobuf.sln` say yes to migrating the project to the new format.

Wait a few seconds until parsing the header files is finished. Then select the Release build.

Now right click on the libprotobuf project in the Solutions Explorer and click build. Also see [MSVC2015](#msvc2015)

Repeat this step for libprotobuf-lite, libprotoc and protoc.

Copy the `libprotobuf.lib` files from `protobuf\vsprojects\Release` to the `Qt\<version>\<release>\lib` folder.

Copy the `libprotobuf.pdb` files from `protobuf\vsprojects\Release` to the `Qt\<version>\<release>\bin` folder.

Repeat for `x64` in `protobuf\vsprojects\x64\Release`.

#### MSVC2015
Even if you have the option to use MSVC2015, use MSVC2013 instead by changing the platform tool set to Visual Studio 2013,
as you will get this kind of compiler error with MSVC2015:  
````
error C2338: <hash_*> is deprecated and will be REMOVED. Please use <unordered_*>.  
You can define _SILENCE_STDEXT_HASH_DEPRECATION_WARNINGS to acknowledge that you have received this warning.  
````
If MSVC2015 is the only option you have, add  `_SILENCE_STDEXT_HASH_DEPRECATION_WARNINGS=1;`  to "Preprocessor Definitions" entry under Project Properties.  
See also [C++ Hash Deprecation Warning](http://stackoverflow.com/q/30430789/4599792)

**TODO**

# Sailfish OS

**TODO**