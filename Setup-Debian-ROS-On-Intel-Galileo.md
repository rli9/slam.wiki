## Create Debian image (on Ubuntu 14.04 host machine)
* Export http_proxy and https_proxy appropriately, and use `sudo -E` when requiring proxy
* Have a copy of debian-archive-keyring.gpg from other debian machine under /usr/share/keyrings/

#### Get Yocto Linux image
    $ cd ~/Downloads
    $ wget http://downloadmirror.intel.com/23171/eng/LINUX_IMAGE_FOR_SD_Intel_Galileo_v1.0.0.7z
    $ sudo apt-get install p7zip-full
    $ 7z x LINUX_IMAGE_FOR_SD_Intel_Galileo_v1.0.0.7z
#### Create initial debian image
    $ cd ~
    $ mkdir galileo-debian
    $ cd galileo-debian
    $ mkdir mnt-loop sdcard image
    $ cp -r ~/Downloads/LINUX_IMAGE_FOR_SD_Intel_Galileo_v1.0.0/* sdcard/
    $ dd if=/dev/zero of=loopback.img bs=1G count=3
    $ mkfs.ext3 loopback.img
    $ sudo mount -o loop loopback.img mnt-loop
    $ sudo apt-get install debootstrap
    $ sudo debootstrap --arch i386 wheezy ./mnt-loop http://http.debian.net/debian/ 
    $ sudo mount -o loop ~/Downloads/LINUX_IMAGE_FOR_SD_Intel_Galileo_v1.0.0/image-full-galileo-clanton.ext3 image
    $ sudo cp -r image/lib/modules mnt-loop/lib
    $ cd mnt-loop
    $ sudo mkdir media sketch
    $ sudo mkdir -p opt/cln
    $ cd media
    $ sudo mkdir card cf hdd mmc1 net ram realroot union
    $ cd ../dev
    $ sudo mkdir mtdblock0 mtd0 
    $ cd ../..
    $ sudo cp -avr image/opt/cln mnt-loop/opt
    $ sudo cp image/etc/init.d/*.sh mnt-loop/etc/init.d/
    $ sudo echo "grst:5:respawn:/opt/cln/galileo/galileo_sketch_reset -v" >> mnt-loop/etc/inittab
    $ sudo umount image

#### Setup Debian image
###### chroot to new image 
    $ sudo mount -t proc proc mnt-loop/proc
    $ sudo mount -t sysfs sysfs mnt-loop/sys
    $ sudo chroot mnt-loop /bin/bash
    # passwd
    set new root password
    # vi /etc/hostname
    change the hostname to clanton
    # vi /etc/inittab
    uncomment the T1 line (ttyS1) and change 9600 to 115200

* Export http_proxy and https_proxy appropriately after chroot, and use `sudo -E` when requiring proxy

###### Rollback SSH/GIT   
* Refer to http://wiki.ros.org/IntelGalileo/Debian

###### Make your own user account
* Refer to http://wiki.ros.org/IntelGalileo/Debian

###### Install ROS
    # sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu wheezy main" > /etc/apt/sources.list.d/ros-latest.list'
    # wget http://packages.ros.org/ros.key -O - | sudo apt-key add -
    # sudo apt-get update
    # sudo apt-get install python-pip python-nose python-imaging python-dev python-empy python-netifaces build-essential
    # pip install -U rosinstall
> if error ImportError: No module named pkg_resources occurs. 

> wget https://bitbucket.org/pypa/setuptools/raw/bootstrap/ez_setup.py -O - | python 

> easy_install -U pip

    # pip install -U rosinstall-generator
    # pip install -U wstool
    # pip install -U rosdep
    # sudo rosdep init
    # rosdep update
    # mkdir ~/ros_catkin_ws
    # cd ~/ros_catkin_ws
    # rosinstall_generator ros_base --rosdistro hydro --deps --wet-only > hydro-desktop-full-wet.rosinstall
    # sudo apt-get install cmake libboost-all-dev libtinyxml-dev libbz2-dev
    # wstool init -j8 src hydro-desktop-full-wet.rosinstall
    # rosdep install --from-paths src --ignore-src --rosdistro hydro -y --os=debian:wheezy
    # su <myusername>
    # bash
    # cd ~/ros_catkin_ws
    # ./src/catkin/bin/catkin_make_isolated --install

###### Configure the network interface
* Refer to http://wiki.ros.org/IntelGalileo/Debian

###### Copy the image to the sdcard
    # exit
    $ sudo umount mnt-loop/proc
    $ sudo umount mnt-loop/sys
    $ sudo umount mnt-loop
    $ sudo rm sdcard/image-full-galileo-clanton.ext3
    $ sudo cp loopback.img sdcard/image-full-galileo-clanton.ext3
    $ sudo umount sdcard

* Copy contents in sdcard folder to SDCARD
* Boot Galileo

#### Test ROS
    $ ssh clanton
    $ screen
    $ source ~/ros_catkin_ws/install_isolated/setup.bash
    $ roscore
    may need `apt-get install python-netifaces`

#### Install wifi 
* Assume having Intel Advanced N + WiMAX 6250 PCIe card (connecting w/ antennas)
* Login galileo board as root

###### Prerequisites
    $ apt-get install wireless-tools
    $ apt-get install wpasupplicant

###### Install driver and configure
* Refer to https://wiki.debian.org/iwlwifi (Debian 7 "Wheezy" section)

## Reference
* http://wiki.ros.org/IntelGalileo/Debian
* https://wiki.debian.org/WiFi