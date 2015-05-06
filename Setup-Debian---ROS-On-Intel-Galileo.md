## Create Debian Image (on Ubuntu 14.04 host machine)
* Export http_proxy and https_proxy appropriately, and use sudo -E when requiring proxy
* Have a copy of debian-archive-keyring.gpg from other debian machine under /usr/share/keyrings/

### Get Yocto Linux Image
    cd ~/Downloads
    wget http://downloadmirror.intel.com/23171/eng/LINUX_IMAGE_FOR_SD_Intel_Galileo_v1.0.0.7z
    sudo apt-get install p7zip-full
    7z x LINUX_IMAGE_FOR_SD_Intel_Galileo_v1.0.0.7z
### Create Initial Debian Image
    cd ~
    mkdir galileo-debian
    cd galileo-debian
    mkdir mnt-loop sdcard image
    cp -r ~/Downloads/LINUX_IMAGE_FOR_SD_Intel_Galileo_v1.0.0/* sdcard/
    dd if=/dev/zero of=loopback.img bs=1G count=3
    mkfs.ext3 loopback.img
    sudo mount -o loop loopback.img mnt-loop
    sudo apt-get install debootstrap
    sudo debootstrap --arch i386 wheezy ./mnt-loop http://http.debian.net/debian/ 
    sudo mount -o loop ~/Downloads/LINUX_IMAGE_FOR_SD_Intel_Galileo_v1.0.0/image-full-galileo-clanton.ext3 image
    sudo cp -r image/lib/modules mnt-loop/lib
    cd mnt-loop
    sudo mkdir media sketch
    sudo mkdir -p opt/cln
    cd media
    sudo mkdir card cf hdd mmc1 net ram realroot union
    cd ../dev
    sudo mkdir mtdblock0 mtd0 
    cd ../..
    sudo cp -avr image/opt/cln mnt-loop/opt
    sudo cp image/etc/init.d/*.sh mnt-loop/etc/init.d/
    sudo echo "grst:5:respawn:/opt/cln/galileo/galileo_sketch_reset -v" >> mnt-loop/etc/inittab


## Reference
* http://wiki.ros.org/IntelGalileo/Debian