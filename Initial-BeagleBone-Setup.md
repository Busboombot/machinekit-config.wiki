# General Advice
  
* [BEST RECENT OVERVIEW!](https://jetforme.org/2018/04/machinekit-on-bbb/)
* [General Machinekit/ELinux advice.](https://elinux.org/Beagleboard:BeagleBoneBlack_Debian) 
* [Configure u-Boot overlay](https://elinux.org/Beagleboard:BeagleBoneBlack_Debian#U-Boot_Overlays)
# Expand Flash partition

    cd /opt/scripts/tools/
    git pull || true
    sudo ./grow_partition.sh
    sudo reboot

# Install TI PRU Code Generation Tools

http://software-dl.ti.com/codegen/non-esd/downloads/download.htm#PRU

Install:

   sudo apt-get update
   sudo apt-get install ti-pru-cgt-installer
