## Install or Update Machinekit
If you have no Machinekit installation please follow the installation steps in the wiki [Debian Packages](http://www.machinekit.io/docs/packages-debian/)

If you already have Machinekit installed make sure it is up to date:

    sudo apt-get update
    sudo apt-get upgrade

In some cases you need a `dist-upgrade` to upgrade packages from non-debian repositories.

    sudo apt-get dist-upgrade

**NOTE:** When executing the `dist-upgrade` make sure you have only the Debian and the Machinekit repositories activated. Alternatively you can update the according Machinekit packages manually by running `sudo apt-get install <machinekit packages>`. 

## Prepare Machinekit
To enable remote communication you have to set `REMOTE` variable to `1` in the ini-file:

    sudo nano /etc/linuxcnc/machinekit.ini

**NOTE:** Enable remote communications only in a **secured private network**. At the moment Machinetalk has no security layer.

## Prepare your Configs
To use mkwrapper and Machinetalk for your existing configurations you have to do 3 modifications.

### Modify the INI-file
Linuxcnc needs to know which user-inferface it should use. For mkwrapper you need to edit following in the *DISPLAY* section:

    DISPLAY = mkwrapper
    INTRO_GRAPHIC =
    INTRO_TIME = 0

### Modify the HAL-file
For some user-interface you need a running Haltalk server. You can add one to you existing configuration by adding following in the beginning of the HAL-file:

    # start haltalk server
    loadusr -W haltalk

### Create a Run-Script
Machinekit configurations need a few actions to be performed before linuxcnc can start. Take a look at the following script and modify it to fit your configuration. 

Name it `<name of your configuration>.py` and run `chmod +x <filename>` to make it executable.

**NOTE:** The example run script contains commands that you may not need for your specific setup. Please **read the comments** carefully and **uncomment and modify commands** that you may need for your setup.
```python
#!/usr/bin/python
    
import sys
import os
import subprocess
import importlib
from machinekit import launcher
from time import *


launcher.register_exit_handler()
launcher.set_debug_level(5)
os.chdir(os.path.dirname(os.path.realpath(__file__)))

try:
    launcher.check_installation()  # make sure the Machinekit installation is sane
    launcher.cleanup_session()  # cleanup a previous session
    # Uncomment and modify the following line if you create a configuration for the BeagleBone Black
    # launcher.load_bbio_file('myoverlay.bbio')  # load a BeagleBone Black universal overlay file
    # Uncomment and modify the following line of you have custom HAL components
    # launcher.install_comp('gantry.comp')  # install a comp HAL component if not already installed
    launcher.start_process("configserver ~/Machineface ~/Cetus/")  # start the configserver with Machineface an Cetus user interfaces
    launcher.start_process('linuxcnc xyz.ini')  # start linuxcnc
except subprocess.CalledProcessError:
    launcher.end_session()
    sys.exit(1)
    
# loop until script receives exit signal
# or one of the started applications exited incorrectly
# cleanup is done automatically
while True:
    sleep(1)
    launcher.check_processes()
```

### Modifications for 3D Printers
The Machineface user interface is especially designed for controlling 3D printers. Therefore it features some additional controls for heatbed, extruder temperature and more. It implements following a set of [MCodes](https://github.com/strahlex/TCT3D/blob/revision2/UNIPRINT-3D.ini#L86) as well as a few [HAL signals](https://github.com/strahlex/TCT3D/blob/revision2/UNIPRINT-3D.hal#L610). You may also want to take a look at the source code of Machineface: [DisplayPanel.qml](https://github.com/strahlex/Machineface/blob/master/Machineface/DisplayPanel.qml#L54)

## Cloning the User Interfaces
At the moment two user interfaces based on QtQuickVcp exist:

[Machineface](https://github.com/strahlex/Machineface): a user interfaces designed for the use with small screens especially for 3D printers

[Cetus](https://github.com/strahlex/Cetus.git): a full-featured user interfaces that should provide something like Axis

Clone both user interfaces on your device with Machinekit installed. I recommend **forking the user interfaces on GitHub** and cloning the fork so you can push modifications upstream quickly. To modify these user interfaces a simple text editor is sufficient. Using a text editor with syntax highlighting for QML might improved the development experience. (e.g. Kate or Qt Creator)

    git clone https://github.com/strahlex/Cetus.git
    git clone https://github.com/strahlex/Machineface.git

## Install the Machinekit-Client
For desktop platforms (**Linux, Windows, Mac**) you can find binaries here: [Machinekit Client releases](http://buildbot.roessler.systems/files/machinekit-client/)

You can find the **Android** client here
[![Get it on Google Play!](https://developer.android.com/images/brand/en_generic_rgb_wo_60.png)](https://play.google.com/store/apps/details?id=io.machinekit.appdiscover)

Please note: the Android client installed on Android >= 5.0 is not able to discover Machinekit.

If you an idea how to deploy the **iOS** client besides the Apple App Store please contact me.

## Test it
Now its time to start your configuration:

    ./<name of your start script>.py

It may be useful to start the configuration at boot: [Starting a Machinekit configuration at boot](https://github.com/strahlex/asciidoc-sandbox/wiki/Starting-a-Machinekit-configuration-at-boot)

Now start the Machinekit-Client on the desired platform. For some networks it may be necessary to enter the IP address of the Machinekit device manually (Unicast).

## Setup mklauncher
With newer versions of QtQuickVcp the entry point for the MachinekitClient has been changed to the mklauncher service. Please follow the steps here for more details [Using mklauncher](https://github.com/strahlex/QtQuickVcp/wiki/Using-mklauncher)