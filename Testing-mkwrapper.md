## Install or Update Machinekit
If you have no Machinekit installation please follow the installation steps in the wiki [Debian Packages](http://www.machinekit.io/docs/packages-debian/)

If you already have Machinekit installed make sure it is up to date:

   sudo apt-get update
   sudo apt-get dist-upgrade

**NOTE:** When executing the *dist-upgrade* make sure you have only the Debian and the Machinekit repositories activated. Alternatively you can update the according Machinekit packages manually by running `sudo apt-get install <machinekit packages>`. 

## Prepare Machinekit
For Machinetalk components to work you need to set the *MACHINEKIT_INI* environment variables. This can be automated by adding a bash script to `/etc/profile.d/`.

    sudo nano /etc/profile.d/machinekit.sh

With the following content:

    export MACHINEKIT_INI=/etc/linuxcnc/machinekit.ini

To enable remote communication you have to edit the `REMOTE` variable in the ini-file:

    sudo nano /etc/linuxcnc/machinekit.ini

**NOTE:** Enable remote communications only in a **secured private network**. At the moment Machinetalk has no security layer.

## Prepare your Configs
