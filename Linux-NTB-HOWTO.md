### Forward
If you have never compiled a Linux kernel from source, read 
this [page](https://plus.google.com/106166639023657476261/posts/PHxfFSEwSbE) for instructions.

----

### Prerequisites
You should make sure you have the following installed on your machine:
* curses - needed for menuconfig step
* make - needed for build
* gcc -  needed for build

On Debian or any Debian-based distribution such as Linux Mint and Ubuntu, run as root (or using sudo(8)):

    # apt-get install make gcc libncurses4-dev

On Red Hat or any Red Hat-based distribution such as Fedora and CentOS, run as root (or using sudo(8)):

    # yum install make gcc curses-devel

----

### Build Instructions

While it is possible to build a kernel on a machine other than the installation target, the standard method is to build the kernel directly on the machine where you will be installing it. The following instructions follow the standard method. Therefore, run these steps on the machine to be installed.

1. Create and/or move to the directory where you wish to clone the NTB repository.

1. Clone the desired NTB git tree

    Most users will clone the [ntb branch](https://github.com/jonmason/ntb). 

    <pre><code> $ git clone https://github.com/jonmason/ntb.git
    $ cd ntb
    $ git checkout -b ntb origin/ntb </code></pre>

    If you would like to work with the
    [ntb-next branch](https://github.com/jonmason/ntb/tree/ntb-next),
    you can do the following.

    <pre><code> $ git clone https://github.com/jonmason/ntb.git
    $ cd ntb
    $ git checkout ntb-next</code></pre>

    _TIP_  
    After you have cloned the repository, you may want to run <code>$ git status</code>
    and verify that your clone is clean. It should look something like this:  
    <pre><code> $ git status
    On branch ntb
    Your branch is up-to-date with 'origin/ntb'.
    nothing to commit, working directory clean</code></pre>  
    If status reports a number of modified files in the working directory, then you may
    be using a case-insensitive file system (often seen on Mac OS X). The Linux repository
    requires a case-sensitive file system.

1. Copy the system's current configuration to .config.

    All existing configurations reside in /boot. You can see what is present like this:

    <pre><code>$ ls /boot/config*</code></pre>

    To use the configuration associated with the currently booted kernel (this is typical), do this:

    <pre><code>$ cp /boot/config-$(uname -r)  .config</code></pre>

    Or explicitly, something like this:

    <pre><code>$ cp /boot/config-4.13.2-1.el7.elrepo.x86_64 .config </code></pre>

    As an alternative, if you know there's a particular configuration that you want, copy that one to .config.

1. Run menuconfig so the kernel build can be configured.

    The following will start a curses-based configuration utility int
    he window where you run it. (Note that in the Prerequistes section
    above that you were to ensure that curses was installed.)

    <pre><code>$ make menuconfig</code></pre>

1. Navigate menuconfig set the NTB configuration

    Note that the following are only the steps required for NTB
    functionality. If you have configuration requirements in addition
    to these, they should also be put into place at this time.

    For those not familiar with menuconfig, there's a diversity of
    online help. Essential instructions are at the top of the
    window. 

    * The up/down arrows will navigate the menu hierarchy. 
    * The left/right arrows will navigate the four options at the bottom of
    the screen. 
    * By default, the "Select" option is chosen at the bottom. That
      means that the Enter key will select the menu option which is
      highlighted. 
    * The "Exit" option will move you up a level, or exit menuconfig
      if you are at the top of the hierarchy. Menuconfig will ask if
      you want to save the configuration exit, if you have not.
    * The "Save" option will save to the file you want at any point.

    Now, on with the configuration.

    1. Down arrow to move to "Device Drivers --->". Then press Enter
       to select.

    1. Down arrow to "Non-Transparent Bridge Support --->". Press 'M'
       to modularize it.

        Note: The character between the square brackets [ ] now shows
        an 'M'.

    1. Now press Enter to select Non-Transparent Bridge Support

    1. Using the up/down arrow keys, press 'M' for all desired
       options.

        NOTE: If you wish to use ntb_netdev (and perform the network
        test at the bottom of this wiki, then you must include the NTB
        Transport Client.

        For example, one might press 'M' to modularize the following
        if one desired Intel NTB support and the ntb_transport module,
        but no debugging modules:

        * Intel Non-Transparent Bridge Support
        * NTB Transport Client

        To exclude all other modules, press 'N' for each line.

        As another example, if you are using Switchtec hardware and
        desire all of the debug modules, then press 'M' for the
        following:

        * Microsemi Switchtec Non-Transparent Bridge Support
        * NTB Ping Pong Test Client
        * NTB Debugging Tool Test Client
        * NTB RAW Perf Measuring Tool
        * NTB Transport Client

        And press 'N' to exclude all other modules.

    1. Exit back to Device Drivers. (Press the right arrow to move to
       the "Exit" menu option, then press ENTER.)

    1. Move to "Network device support --->". Press ENTER to select.

    1. Move to "Virtual Ethernet over NTB Transport". (It appears as a
       sub-selection below "Network core driver support".) Press 'M'
       to modularize it.

    1. Exit back to "Device Drivers".

    1. Exit back to the root menu.

    1. Move to "Processor type and features". Press ENTER to select.

    1. Move to "Contiguous Memory Allocator". Press SPACE to include
       this built-in module.

    1. Exit back to the root menu. Then re-enter "Device Drivers --->". 

    1. Move to "Generic Driver Options". Press ENTER to select.

    1. Move to "DMA Contiguous Memory Allocator (NEW)". Press SPACE to
       include.

        When you include this module, two options show up.

    1. Move to "Size in Mega Bytes". Press ENTER to get pop-up.

        This is the memory BAR size. For example, 4 MiB.

    1. You should be able to ignore "Select region size" as this
       should already be in megabytes.

    1. Move to "Maximum PAGE_SIZE order of alignment for contiguous
       buffers". Press ENTER to get pop-up.

        This value expresses the alignment of the region. This is
        expressed as a power-of-two multiple of 4 KiB pages. For
        example, the default value is 8, which results in 1 MiB
        alignment (i.e 4 KiB * 2^8). You could choose alignment which
        matches the region size (e.g. 10 matches 4 MiB). If in doubt,
        leave this value at 8.

    1. Save the configuration (as .config). Exit menuconfig.

1. Personalize the build (optional).

    If you would like to be able to uniquely identify this build,
    either or both of the following two methods can be used. This is
    entirely optional.

    1. CONFIG_LOCALVERSION

        This method will result in placing the desired string in the
        information presented by 'uname -r' output.

        Edit .config, and place the desired string in the line:

        <pre><code>CONFIG_LOCALVERSION=""</pre></code>

    1. KBUILD_BUILD_USER environment variable

        This method will result in placing additional information in
        the boot banner string, which appears both in the dmesg boot
        output and in the ASCII file /proc/version.

        For this method, export the KBUILD_BUILD_USER environment
        variable using whatever method your shell supports. For
        example, when using bash, you would do this:

        <pre><code>$ export KBUILD_BUILD_USER="dmeyer-custombuild"

1. Determine the number of threads in the machine

    You will specify the number of threads in the processor using
    the -j# option. At least for Intel machines, this number can
    be determined by looking at how many "processors" there are in
    the file /proc/cpuinfo. Thus, you can run the following.

    <pre><code>$ cat /proc/cpuinfo | grep processor</code></pre>

    Though these are called processors, they are threads. For
    example, for a particular i7 CPU, it has eight processors
    (threads). And so the compilation is run like this.

1. Compile the kernel.

    IMPORTANT: You must compile the kernel as a normal user. Not as
    root.

    For the example number of threads given in the previous step:

    <pre><code>$ make -j8 </code></pre>

    _TIP_  
    For some make targets, if you run make and get errors that look like the following:
    <pre><code> ./scripts/gcc-version.sh: line 11: $'\r': command not found
    ./scripts/gcc-version.sh: line 33: syntax error: unexpected end of file
    /bin/sh: 1: [: -lt: unexpected operator
    ./scripts/gcc-goto.sh: line 4: $'\r': command not found</code></pre>  
    This behavior is likely caused by the clone's files being created with incorrect
    line termination for Linux. There are many sources of information on this, and
    how to configure git to use correct line termination. For example, this
    [github line ending article](https://help.github.com/articles/dealing-with-line-endings/)
    can get you started.


1. Install.

    IMPORTANT: Pay special attention to the steps performed as root.

    <pre><code> $ make modules_prepare
    $ sudo make modules_install
    $ sudo make headers_install
    $ sudo make install</pre></code>

    If you want, one telltale of the installation is the following:

    <pre><code>$ ls -l /lib/modules</pre></code>

1. Run grub_customizer (optional).

    This step may be unnecessary, depending on the current grub
    configuration. If grub is configured to boot the last kernel
    booted, then simply rebooting will not result in running the newly
    installed kernel. However, grub is often configured to run the
    most recent installation (which appears as the top-most line in
    grub-customizer).

    If you wish, make sure grub-customizer is installed, and run:

    <pre><code>$ sudo grub-customizer</pre></code>

    Make sure your new build is at the top, that grub will boot the
    top selection, and SAVE. Then exit grub-customizer.

1. Reboot to boot to the new kernel.

### NTB Module Verification and ntb_netdev Test

After rebooting (and assuming that you included the NTB Transport Client in the build, you can run the following steps:

1. Verify the NTB Module is Loaded.

    The ntb module should be probed when the hardware is discovered by the kernel

    <pre><code>lsmod | grep ntb</code></pre>

1. Load the ntb_netdev Driver.

    To make use of NTB, a "client" driver will need to be
    used. Currently, only a virtual Ethernet client driver
    exists. Probe this driver.

    <pre><code>modprobe ntb_netdev</code></pre>

1. Configure the Network Interface.

    Configure the interface as you would a normal network device

    <pre><code>ifconfig eth4 192.168.1.100 up</code></pre>

1. Repeat on the Peer System

    Run the same steps above on the other system sharing the backplane

1. You should be able to ping and run normal network traffic between the systems
