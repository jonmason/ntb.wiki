### NTB hardware:
####Processors with integrated NTB:
* Intel® Xeon® Processor C5500/C3500 Series (formerly Jasper Forest)
* Intel(R) Xeon(R) CPU E5-2450L (formerly Jaketown)

####Systems/motherboards with NTB enabled:
* [Intel® Server System H2312JFJR](http://ark.intel.com/products/56309/Intel-Server-System-H2312JFJR) (unconfirmed)
* [Intel® Server Board S2600JF Family](http://www.intel.com/content/www/us/en/motherboards/server-motherboards/server-board-s2600jf.html) (unconfirmed)

### NTB Hardware documentation
* [Intel® Xeon® Processor C5500/C3500 Series Non-Transparent Bridge](http://download.intel.com/design/intarch/papers/323328.pdf)

### NTB Howto
#### OVERVIEW

The PCI-E Non-transparent bridge hardware is a point-to-point PCI-E bus connecting 2 systems.  When configured, writes to the device's PCI mapped memory will be mirrored to a buffer on the remote system.  The size of this "memory window" is configured via BIOS, along with the number of PCI-E lanes used in the point-to-point bus.  The ntb Linux driver uses this point-to-point communication as a method to transfer data from one system to the other.  A number of virtual device drivers will be developed to take advantage of ntb's communication and make it more usable to end users.  For example, a virtual network driver has been developed to transfer Ethernet frames, and thus TCP/IP packets, to the remote system.  This enables the user to run network applications, such as NFS or DRBD, and communicate with the remote system.

#### BUILD INSTRUCTIONS

##### Copy the patch to the system you are building on
cp ntb-bwd-v17.patch /tmp

##### Download the latest kernel if one is not already available
wget http://www.kernel.org/pub/linux/kernel/v3.0/linux-3.3.8.tar.bz2

##### Untar the kernel
tar -xvjpf linux-3.3.8.tar.bz2

##### change directory into the new kernel
cd linux-3.3.8

##### Apply the patch to the kernel
patch -p1 < /tmp/ntb-bwd-v17.patch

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
