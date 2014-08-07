# What is QtQuickVcp?

QtQuickVcp is a Machinekit component which adds the ability create new user interfaces for 
Machinekit. Unlike [GladeVCP](http://www.linuxcnc.org/docs/2.5/html/gui/gladevcp.html) all user interface
functionality can be implemented in QML only.

QtQuickVcp is designed with the aspect of remote interfaces on mobile devices and embedded systems
in mind. A UI is designed once for a specific form factor and can then be deployed to any mobile, embedded
or desktop device over the network.

## Installing QtQuickVcp
On Debian you can use this install script: [qtquickvcp_install.sh](https://gist.github.com/strahlex/e4b9137710e23723ab7a) for all other distributions and OS please follow the instructions. **Note that there is a ready-to-develop Debian Wheezy VirtualBox image available:** [MachinekitSDK VirtualBox Image](https://github.com/strahlex/MachinekitSDK/wiki/Getting-Started-with-the-Machinekit-SDK#using-the-machinetalk-preview-virtualbox-image)

First make sure you have all the requirements installed:

### Requirements
* [Qt SDK](http://qt-project.org/downloads) for Qt 5.2.1 or newer
* [protobuf](https://code.google.com/p/protobuf/) - you need a very recent development version (2.5.1 you may need to compile from source)
* [zeromq](http://zeromq.org/) - the version from your distro might be sufficient

[Requirements install details](https://github.com/strahlex/QtQuickVcp/wiki/Installing-protobuf-and-zeromq)

### QtQuickVcp

After you have all the requirements installed clone and build the [QtQuickVcp repo](https://github.com/strahlex/QtQuickVcp). 

    git clone https://github.com/strahlex/QtQuickVcp
    
Before building the project **modify the paths.pri file if necessary**.

#### Build from Qt Creator
Open Qt Creator and open the QtQuickVcp.pro file. Select the Qt version you want to build against. Before building the project add these additional make commands to your project settings:
`install, docs and install_docs`
![Description](images/qtc_build_settings.png)

Build the project in release mode (or debug mode if you want to debug QtQuickVcp and you application). Now you should have a working QtQuickVcp installed to your Qt version. 

#### Build from command line (Linux only)
The following steps assume that you have the Qt SDK installed in `~/bin/Qt/`
    
    # set QMAKE
    QMAKE=~/bin/Qt/5.*/gcc*/bin/qmake
    QT_INSTALL_PREFIX=~/bin/Qt/5.*/gcc*
    
    # download and install QtQuickVcp
    git clone https://github.com/strahlex/QtQuickVcp
    mkdir -p build/QtQuickVcp
    cd build/QtQuickVcp
    
    $QMAKE ../../QtQuickVcp
    make
    make docs
    make install
    make install_docs
    
### MachinekitSDK
You may want to try also the MachinekitSDK: [MachinekitSDK](https://github.com/strahlex/MachinekitSDK)

## Creating UIs
Please take a look at "Hello World in QtQuickVcp" tutorial on YouTube. 

[![HelloWorld in QtQuickVcp](http://img.youtube.com/vi/hyY1DoJ3mOA/0.jpg)](http://www.youtube.com/watch?v=hyY1DoJ3mOA)

More detailed videos for specific areas will follow.

## QtQuick modules
* *Machinekit.HalRemote* - Non GUI HAL remote pins and components
* *Machinekit.HalRemote.Controls* - UI items such as Slider and ProgressBar combined with HAL pins
* *Machinekit.Controls* - Generic UI items not combined with HAL pins (can be used for non HAL projects)
* *Machinekit.PathView* - GCode path and progress views
* *Machinekit.VideoView* - Video views, e.g. for mjpeg-webcam streams

# Contributing

## Work flow
* Create an issue in the issue tracker (e.g. Fan control missing)
* Fork the git repository.
* After you have coded some cool new stuff please create a pull request and link it to the issue.

## TODOs
* Make this documentation more complete and easier to understand.
* Backport all GladeVcp components
* Create a nice GCode preview
* Extend QtQuickVcp by .......
