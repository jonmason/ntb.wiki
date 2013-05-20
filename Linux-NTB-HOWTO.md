### NTB HOWTO
#### BUILD INSTRUCTIONS

#### Clone the git tree
    git clone git://github.com/jonmason/ntb.git
    or
    git clone http://github.com/jonmason/ntb.git
    

##### Change directory to the git tree
    cd ntb

##### Checkout the latest stable branch
    git checkout -b upstream-stable origin/upstream-stable

##### Configure the kernel
    cp /boot/config-3.0.0-12-server .config
    make menuconfig
##### Notice that NTB is listed under "-> Device Drivers" as "Intel Non-Transparent Bridge support"
##### hit 'm' to make this a module
##### Notice that NTB virtual Ethernet is listed under "-> Device Drivers -> Network device support -> Network core driver support" as "Virtual Ethernet over NTB"
##### hit 'm' to make this a module

##### Compile the kernel
    make -j32 && make modules_install install

##### Reboot and boot into the new kernel

##### The ntb module should be probed when the hardware is discovered by the kernel
    lsmod | grep ntb

##### To make use of NTB, a "client" driver will need to be used.  Currently, only a virtual Ethernet client driver exists.  Probe this driver.
    modprobe ntb_netdev

##### Configure the interface as you would a normal network device
    ifconfig eth4 192.168.1.100 up

##### Run the same steps above on the other system sharing the backplane
##### You should be able to ping and run normal network traffic between the systems