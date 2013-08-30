### NTB HOWTO
#### BUILD INSTRUCTIONS

If you've never compiled a Linux kernel from source, read this 
[page](https://plus.google.com/106166639023657476261/posts/PHxfFSEwSbE)
for instructions.

####1. Clone the git tree
    git clone git://github.com/jonmason/ntb.git
    
###### If you have problem cloning through git proxy, then use this command
    git clone http://github.com/jonmason/ntb.git
    

##### Change directory to the git tree
    cd ntb

##### Checkout the latest stable branch
    git checkout -b ntb origin/ntb

####2. Configure the kernel
###### Check out for the config directory
    ls /boot/
##### Then copy the .config file
    cp /boot/config-3.0.0-12-server .config

###### make sure libncurses5-dev is installed or else install it
    sudo apt-get install libncurses5-dev 
##### Change the config menu
    make menuconfig

##### Notice that NTB is listed under 
######"-> Device Drivers" 
######as "< > Intel Non-Transparent Bridge support"
###### hit 'M' to make this a module
 
##### Notice that NTB virtual Ethernet is listed under 
######"-> Device Drivers -> Network device support -> Network core driver support" 
######as "< > Virtual Ethernet over NTB"
###### hit 'M' to make this a module 

##### Save the config and exit

####3. Compile the kernel
###### Check out the number of processors on the system
    cat /proc/cpuinfo | grep processor 
##### Compile and install the kernel (Suppose # of procs = 32) 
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