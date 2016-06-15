### OVERVIEW

The PCI-E Non-transparent bridge hardware is a point-to-point PCI-E bus connecting 2 systems.  When configured, writes to the device's PCI mapped memory will be mirrored to a buffer on the remote system.  The size of this "memory window" is configured via BIOS, along with the number of PCI-E lanes used in the point-to-point bus.  The NTB Linux driver uses this point-to-point communication as a method to transfer data from one system to the other.  A number of virtual device drivers will be developed to take advantage of NTB's communication and make it more usable to end users.  For example, a virtual network driver has been developed to transfer Ethernet frames, and thus TCP/IP packets, to the remote system.  This enables the user to run network applications, such as NFS or DRBD, and communicate with the remote system.

### NTB hardware:
####Processors with integrated NTB:
* Intel® Xeon® Processor C5500/C3500 Series
* Intel® Xeon® Processor E5 Series
* Intel® Xeon® Processor E5v2 Series
* Intel® Xeon® Processor E5v3 Series
* Intel® Atom™ Processor S1200 series

####Systems/motherboards with NTB enabled:
* [Intel® Server Board S2600CP Family] (http://www.intel.com/content/www/us/en/motherboards/server-motherboards/server-board-s2600cp.html) (**confirmed**)  [HOWTO](https://github.com/jonmason/ntb/wiki/Intel%C2%AE-Server-Board-S2600CP-Family)
* [Intel® Server System H2312JFJR](http://ark.intel.com/products/56309/Intel-Server-System-H2312JFJR) (requires a non-standard PCIE riser)
* [Intel® Server Board S2600JF Family](http://www.intel.com/content/www/us/en/motherboards/server-motherboards/server-board-s2600jf.html) (requires a non-standard PCIE riser)
* [Trenton Systems Board JXT6966](http://www.trentonsystems.com/products/single-board-computers/picmg-13/jxt6966) (unconfirmed)

### NTB Hardware documentation
* [Intel® Xeon® Processor C5500/C3500 Series Non-Transparent Bridge](http://download.intel.com/design/intarch/papers/323328.pdf)

#### How do I tell if I have one?
\`lspci\` should something an endpoint, similar to:

    00:03.0 Bridge: Intel Corporation Sandy Bridge Non-Transparent Bridge (rev 06)
If you don't see this and have one of the above processors, then it is most likely not enabled in the BIOS.


### [Linux NTB HOWTO](https://github.com/jonmason/ntb/wiki/Linux-NTB-HOWTO)
### [Intel NTB Linux Startup Guide](https://github.com/davejiang/linux/wiki/Intel-NTB-Startup-Guide)