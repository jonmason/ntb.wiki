### Introduction

There are several test drivers, which have been created to verify whether the
NTB hardware/software basics work correctly on a target system:

* NTB Ping-Pong test (drivers/ntb/test/ntb_pingpong.c)
* NTB Debugging Tool (drivers/ntb/test/ntb_tool.c)
* NTB Raw Performance test (drivers/ntb/test/ntb_perf.c)

Additionally there is a bash-script, which can be used to automate the sequential tests
execution and results verification:

* NTB test shell-script (tools/testing/selftests/ntb/ntb_test.sh)

Although the last one requires the systems with NTB devices being either connected over
Ethernet or the NTB devices located within a single PCIe-bus domain.

----

### NTB Ping-Pong test

The Ping-Pong test has been developed to verify the NTB link, doorbell,
scratchpad/message interfaces. The main idea was to perform an infinite loop of
data send/recv operations and remote nodes notification by setting a
corresponding doorbell bit. Test starts on NTB link up event which causes an initial
ping operation by writing some number to NTB Scratchpad/Message registers and by setting
the corresponding NTB Doorbell bit. When incoming NTB doorbell event happens (it's called
pong event) the local driver reads scratchpad/message registers and executes a timer
with a predefined timeout. The described ping operation is performed when the timer
expires. Each NTB domain determines it unique global index so to have the corresponding
NTB Doorbell notification bit assigned. Sketch of the algorithm looks as follows:

    -> Node 0 (pong, timeout, ping) -> Node 1 (pong, timeout, ping) -> ... -> Node 0 

Such design causes the sequential Ping-Pong infinite loop between all connected to NTB
systems.

#### NTB Ping-Pong test driver installation and usage

    local # modprobe ntb_pingpong delay_ms=1000 unsafe=1

where delay_ms - is timeout in ms between pong and ping events, unsafe - flag of
the test execution even if NTB Doorbell or Scratchpads can't be safely used.
Number of pongs a local domain received can be retrieved by reading from DebugFS
node:

    local # cat /sys/kernel/debug/ntb_pingpong/0000:01:00.0/count 
    238

----

### NTB Debugging Tool
NTB API is pretty much complex. It consists of about 47 kernel methods, three callbacks
executed within IRQ context and other traditional functions. All of them together almost
completely cover the NTB hardware facilities so the higher level driver developer doesn't
need to work on device level. Since NTB API is used within the kernel only, it's handy to
have some user-space test tool, which would help to make sure the NTB hardware driver
consistently implements all the necessary API callbacks. Such driver has been created and
named NTB Debugging Tool.

Since the NTB Debugging Tool interface is mostly based on the NTB API it's highly recommended
to study the last one first. The detailed description of the API can be found in the
in-code documentation of the file include/linux/ntb.h . The NTB API defined in the file consists
of the following operations:

1. Device ports mapping information
2. Doorbell and doorbell mask bits set/get/clear methods
3. Scratchpad read/write methods (optional)
4. Message registers read/write methods and Messages status set/get/clear methods (optional)
5. NTB link up/down methods
6. Inbound/Outbound Memory Windows settings

#### NTB Debugging Tool installation and basic usage

The only requirement is to install the driver on at least two connected to NTB systems.

    local # modprobe ntb_tool

When it's done, there are lots of DebugFS files created at the driver directory:

    local # ls /sys/kernel/debug/ntb_tool/0000:01:00.0/
    db             msg1           msg_outbits    peer4/         spad0
    db_event       msg2           msg_sts        peer5/         spad1
    db_mask        msg3           peer0/         peer6/         spad2
    db_valid_mask  msg_event      peer1/         peer_db        spad3
    link           msg_inbits     peer2/         peer_db_mask
    msg0           msg_mask       peer3/         port
    local # ls /sys/kernel/debug/ntb_tool/0000:01:00.0/peer0
    link           mw_trans2      peer_mw_trans0 peer_mw_trans8
    link_event     mw_trans3      peer_mw_trans1 peer_mw_trans9
    msg0           mw_trans4      peer_mw_trans2 port
    msg1           mw_trans5      peer_mw_trans3 spad0
    msg2           mw_trans6      peer_mw_trans4 spad1
    msg3           mw_trans7      peer_mw_trans5 spad2
    mw_trans0      mw_trans8      peer_mw_trans6 spad3
    mw_trans1      mw_trans9      peer_mw_trans7

Each file corresponds to the specific NTB API method. As one can see the NTB device
from the listing supports the NTB Doorbell register, four NTB Message and Scratchpad
registers, up to seven nodes connected to the device ports, ten NTB Inbound/Outbound
Memory Windows. In general the number of NTB Inbound and Outbound Memory Windows can
be different for different ports depending on the device internal configuration.

Some of the listed files can be read- or written-only, but some of them permit both
operations. Of course the written data should be formatted in a special way described
in further sections.

#### NTB Port Debugging Tool Interface

There are multiple peers can have access to the local system over the NTB device ports.
For instance, IDT PCIe-switches can have up to eight NTB functions activated and assigned
to the device ports; Microsemi Switchtec devices can have vast 48 NTB functions assigned
to up to 48 ports. Port number is used to distinguish one peer from another. Since ports
can unevenly enumerated (like in IDT PCIe-switches) the NTB API provides the port index
abstraction, which simply enumerates all the available ports excluding the local one.
The rest of the API methods accept the port index (pidx) only.

In order to get the local and peerN port numbers one can simply read from the
corresponding DebugFS files as it shown in the following listing.

    local # cat /sys/kernel/debug/ntb_tool/0000:01:00.0/port 
    12
    local # cat /sys/kernel/debug/ntb_tool/0000:01:00.0/peer0/port 
    0

#### NTB Doorbell Debugging Tool Interface

It is mandatory for NTB hardware to have the NTB Doorbell register, which can be
used to notify local or peer device of some specific events defined by the client
drivers logic. According to the NTB API Doorbell registers are 64-bits wide with
ability to set and clear certain bits. Some of the bits can be masked from
generating the NTB Doorbell IRQs.

Since NTB devices can have different NTB Doorbell configuration, the special API
method can be used to retrieve valid NTB Doorbell bits:

    local # cat /sys/kernel/debug/ntb_tool/0000:01:00.0/db_valid_mask
    0xffffffff

Each set bit in the output data corresponds to the valid NTB Doorbell bit.

NTB Doorbell and Doorbell mask bits can be set by writing a command of format
"s 0x<bits to set>" to the corresponding file. The clear command got the format
"s 0x<bits to set>". So in order to read the local NTB Doorbell, set the very
first bit of peer NTB Doorbell, then get and clear it on the peer side, one
should perform the
commands from the next listing:

    local # cat /sys/kernel/debug/ntb_tool/0000:01:00.0/db
    0x0
    local # echo "s 0x1" > /sys/kernel/debug/ntb_tool/0000:01:00.0/peer_db
    peer # cat /sys/kernel/debug/ntb_tool/0000:01:00.0/db
    0x1
    peer # echo "c 0x1" > /sys/kernel/debug/ntb_tool/0000:01:00.0/db
    peer # cat /sys/kernel/debug/ntb_tool/0000:01:00.0/db
    0x0

There is a way to block the console unless an NTB Doorbell event retrieved.
First of all the NTB Doorbell Event mask should be cleared, then desired
NTB Doorbell bits field should be written to the "db_event" file. When the
corresponding unmasked bits are set in the NTB Doorbell register the last write
call shall be unblocked. See the next listing for details.

    remote # echo "c 0x1" > /sys/kernel/debug/ntb_tool/0000:01:00.0/db_mask
    local # echo "s 0x1" > /sys/kernel/debug/ntb_tool/0000:01:00.0/peer_db
    remote # echo "0x1" > /sys/kernel/debug/ntb_tool/0000:01:00.0/db_event && echo "Got NTB Doorbell event"
    Got NTB Doorbell event

#### NTB Scratchpads Debugging Tool Interface

NTB Scratchpads are the just 32-bits wide registers used to random data exchange. So the
interface is pretty much simple. It consists of just read and write operations from/to
local and peer registers.

    peer # cat /sys/kernel/debug/ntb_tool/0000:01:00.0/spad0
    0x0
    local # echo "0x01020304" > /sys/kernel/debug/ntb_tool/0000:01:00.0/peer0/spad0
    peer # cat /sys/kernel/debug/ntb_tool/0000:01:00.0/spad0
    0x01020304

Since local NTB Scratchpads are read/write available for all the possible peer devices,
it's up to the client driver developer to implement some arbitration so to prevent the
race condition between the remote nodes.

#### NTB Messages Debugging Tool Interface

NTB Message registers are a bit more complex than NTB Scratchpads even though they are
usually used for the same purpose. Aside from the data exchange, they provide the
arbitration interface to prevent the race condition between the remote nodes. NTB Message
registers are also 32-bits wide. In addition to that there is a status register, which
is used to notify the local node of incoming data as well as a failure of the outgoing
data write operation.

The NTB Message status register got mixed oncoming and outgoing status bits. So in order
to distinguish one from another, there are special NTB API methods

    local # cat /sys/kernel/debug/ntb_tool/0000:01:00.0/msg_inbits 
    0xf0000
    local # cat /sys/kernel/debug/ntb_tool/0000:01:00.0/msg_outbits 
    0xf

As one can see 0xf0000 bits of the NTB Message status register reflects the incoming
data events, but 0xf bits - the failures of the outgoing data transfer.

The demonstration of the NTB Message registers is presented in the next listing. We check
the peer device NTB Message status register, then we send some random data to the device with
local port index 0, then we check local and peer status registers and read the incoming data
on the peer, which is supposed to be the same as the sent one.

    local # cat /sys/kernel/debug/ntb_tool/0000:01:00.0/msg_sts
    0x0
    peer # cat /sys/kernel/debug/ntb_tool/0000:01:00.0/msg_sts
    0x0
    local # echo "0x01020304" > /sys/kernel/debug/ntb_tool/0000:01:00.0/peer0/msg0
    local # cat /sys/kernel/debug/ntb_tool/0000:01:00.0/msg_sts 
    0x0
    peer # cat /sys/kernel/debug/ntb_tool/0000:01:00.0/msg_sts 
    0x10000
    peer # cat /sys/kernel/debug/ntb_tool/0000:01:00.0/msg0
    0x01020304<-4

As one can see the transfer has been successfully performed. The peer has been notified
of the data sent by the local node, which got index 4 within the peer port indexes set.

If we try to send a new data to the same peer, we'll fail, since the peer still hasn't
cleared the corresponding NTB Message status bit.

    local # echo "0x04030201" > /sys/kernel/debug/ntb_tool/0000:01:00.0/peer0/msg0 
    local # cat /sys/kernel/debug/ntb_tool/0000:01:00.0/msg_sts 
    0x1
    peer # cat /sys/kernel/debug/ntb_tool/0000:01:00.0/msg0
    0x01020304<-4

As soon as we cleared the NTB Message incoming data bit, the transfer shall succeed.

    peer # echo "c 0x10000" > /sys/kernel/debug/ntb_tool/0000:01:00.0/msg_sts 
    peer # cat /sys/kernel/debug/ntb_tool/0000:01:00.0/msg_sts 
    0x0
    local # echo "0x04030201" > /sys/kernel/debug/ntb_tool/0000:01:00.0/peer0/msg0
    peer # cat /sys/kernel/debug/ntb_tool/0000:01:00.0/msg0
    0x04030201<-4

#### NTB Link Settings Debugging Tool Interface

The main NTB devices ability is the interface to perform the read/write operation
from/to the remote device memory through the MMIO area. But before it can be used
the NTB link should be correspondingly configured. NTB API hides all the possible
complex configurations behind the simple NTB link enable/disable methods.

NTB Debugging Tool provides the DebugFS files to manually set the link up/down by
writing a bool value to the them. Similarly one can check whether the NTB link is
enabled for the specific peer device just by reading from one.

    local # cat /sys/kernel/debug/ntb_tool/0000:01:00.0/peer0/link
    N
    local # echo Y > /sys/kernel/debug/ntb_tool/0000:01:00.0/link
    peer # echo Y > /sys/kernel/debug/ntb_tool/0000:01:00.0/link
    local # cat /sys/kernel/debug/ntb_tool/0000:01:00.0/peer0/link
    Y

#### NTB Memory Windows Debugging Tool Interface

Finally when the NTB link got up, the NTB Memory Windows can be configured and used.
NTB Memory Windows are a technology to perform IO operations with remote preallocated
DMA memory buffer. Obviously the memory buffer size and address restrictions are NTB
hardware specific. The NTB API provides specific methods to satisfy them and properly
set the NTB Memory Windows up.

The general algorithm of the NTB Memory Window configuration is:

1. Allocate a memory buffer in accordance with the NTB Memory Window restriction
(inbound memory window)
2. Set DMA translation address of the allocated buffer (it can be set on the local
or remote node depending on the NTB hardware specifics)
3. Map NTB Memory Window (outbound memory window)

Since the second step is hardware specific, the NTB API provides methods for both
types. In order to make the client driver code portable, one should accordingly use
all these methods.

NTB Debugging Tool hides most of the NTB Memory Windows configuration complexity
behind a set of DebugFS files. So one should just allocate an inbound memory buffer
by writing to the corresponding file. Then get it translation address and set the
peer outbound NTB Memory Window by using it on the peer side. See the next listing
for details.

    local # echo 65536 > /sys/kernel/debug/ntb_tool/0000:01:00.0/peer0/mw_trans0 
    local # cat /sys/kernel/debug/ntb_tool/0000:01:00.0/peer0/mw_trans0 
    Inbound MW      0
    Port            0 (0)
    Window Address  0xa6030000
    DMA Address     0x0000000006030000
    Window Size     0x0000000000010000[p]
    Alignment       0x0000000000000004[p]
    Size Alignment  0x0000000000000001[p]
    Size Max        0x0000000000100000[p]
    peer # echo 0x0000000006030000:65536 > /sys/kernel/debug/ntb_tool/0000:01:00.0/peer4/peer_mw_trans0 
    peer # cat /sys/kernel/debug/ntb_tool/0000:01:00.0/peer4/peer_mw_trans0 
    Outbound MW:            0
    Port attached           12 (4)
    Virtual address         0xae000000
    Phys Address            0x000000000e000000[p]
    Mapping Size            0x0000000000100000[p]
    Translation Address     0x0000000006030000
    Window Size             0x0000000000010000[p]

From now the peer can perform the IO operations to the locally allocated memory buffer.
NTB Debugging Tool exposes DebugFS files to have the data read/written from/to
them. The next listing shows the way the IO can be done.

    local # head -c 13 /sys/kernel/debug/ntb_tool/0000:01:00.0/peer0/mw0 | hexdump -C
    *
    local # echo "Hello, peer!" > /sys/kernel/debug/ntb_tool/0000:01:00.0/peer0/mw0 
    local # head -c 13 /sys/kernel/debug/ntb_tool/0000:01:00.0/peer0/mw0 | hexdump -C
    00000000  48 65 6c 6c 6f 2c 20 70  65 65 72 21 0a           |Hello, peer!.|
    peer # head -c 13 /sys/kernel/debug/ntb_tool/0000:01:00.0/peer4/peer_mw0 | hexdump -C
    00000000  48 65 6c 6c 6f 2c 20 70  65 65 72 21 0a           |Hello, peer!.|
    peer # echo "Hello, local!" > /sys/kernel/debug/ntb_tool/0000:01:00.0/peer4/peer_mw0 
    peer # head -c 14 /sys/kernel/debug/ntb_tool/0000:01:00.0/peer4/peer_mw0 | hexdump -C
    00000000  48 65 6c 6c 6f 2c 20 6c  6f 63 61 6c 21 0a        |Hello, local!.|
    local # head -c 14 /sys/kernel/debug/ntb_tool/0000:01:00.0/peer0/mw0 | hexdump -C
    00000000  48 65 6c 6c 6f 2c 20 6c  6f 63 61 6c 21 0a        |Hello, local!.|

----

### NTB Raw Performance test

When NTB Memory Windows are configured the first question one would ask how fast the
IO operations actually work. The NTB Raw Performance test driver has been developed to
measure the speed of write operation only without the data integrity verification. So the
test is simple: measure the time of sequential write operations to the outbound NTB Memory
Windows. There are no data delivery acknowledgement or integrity check. It's just raw test.

#### NTB Raw Performance Test driver installation and usage

    local # modprobe ntb_perf max_mw_size=0 chunk_order=19 total_order=30 use_dma=0

where max_mw_size - the maximum size of allocated memory window, chunk_order - size order of
the data written at one iteration (2^value bytes), total_order - total data order (2^value bytes),
use_dma - flag of DMA usage instead of CPU-based memcpy_toio instruction.

In order to start the NTB Raw Performance test one need to write the peer index to the
"run" DebugFS file of the driver. The index can be find in the data read from the "info".
See the next listing for an example.

    local # cat /sys/kernel/debug/ntb_perf/0000:01:00.0/info 
        Performance measuring tool info:

    Local port 12, Global index 5
    Test status: idle
    Port 0 (0), Global index 0:
            Link status: up
            Out buffer addr 0xaa000000
            Out buffer size 0x0000000000100000
            Out buffer xlat 0x0000000000000000[p]
            In buffer addr 0xa6100000
            In buffer size 0x0000000000100000
            In buffer xlat 0x0000000006100000[p]
    ...
    local # echo 0 > /sys/kernel/debug/ntb_perf/0000:01:00.0/run
    local # echo 0 > /sys/kernel/debug/ntb_perf/0000:01:00.0/run 
    local # cat /sys/kernel/debug/ntb_perf/0000:01:00.0/run 
        Peer 0 test statistics:
    0: copied 1073741824 bytes in 34256902 usecs, 31 MBytes/s

Additionally the number of simultaneously run and performing the write operation
kernel threads can be changed via the DebugFS file "threads_count".

    local # echo 2 > /sys/kernel/debug/ntb_perf/0000:01:00.0/threads_count
    local # echo 0 > /sys/kernel/debug/ntb_perf/0000:01:00.0/run
    local # cat /sys/kernel/debug/ntb_perf/0000:01:00.0/run 
        Peer 0 test statistics:
    0: copied 1073741824 bytes in 68211718 usecs, 15 MBytes/s
    1: copied 1073741824 bytes in 68254379 usecs, 15 MBytes/s

----

### NTB Test shell-script

There is a bash-script, which sequentially executes almost all the previously described
type of tests. It starts from NTB Debugging Tools testing all the standard NTB interfaces,
then runs the NTB Ping-Pong and NTB Raw Performance tests. The script is located at the
kernel source files tree tools/testing/selftests/ntb/ntb_test.sh .

#### NTB Test shell-script installation and usage

Obviously the script must be copied to the target system before usage. Then
it should be executed like it's shown in the next listing.

    ./ntb_test.sh 0000:01:00.0 0000:03:00.0

where first and second arguments are the NTB device names of the local and remote
devices. By default the script assumes, that both devices are available on the
local system. In this way you don't need to have network properly setup. But if
you are going to test the NTB devices located on separate hosts you need to have
them connected over Ethernet network with ssh key-based authentication configured.
In this way, the typical command of the script execution may look as follows.

    ./ntb_test.sh -r 192.168.0.2 0000:01:00.0 0000:01:00.0

There are other arguments accepted by the script, which mostly related with the
NTB test drivers options.

    ./ntb_test.sh -m 65536 -p 30 -w 65536 0000:01:00.0 0000:03:00.0
    Starting ntb_tool tests...
    Running port tests on: 0000:01:00.0 / 0000:03:00.0
    Local port 12 with index 4 on remote host
    Peer port 0 with index 0 on local host
       Passed
    Running link tests on: 0000:01:00.0 / 0000:03:00.0
       Passed
    Running link tests on: 0000:03:00.0 / 0000:01:00.0
       Passed
    Running db tests on: 0000:01:00.0 / 0000:03:00.0
       Passed
    Running db tests on: 0000:03:00.0 / 0000:01:00.0
       Passed
    Running spad tests on: 0000:01:00.0 / 0000:03:00.0
       Passed
    Running spad tests on: 0000:03:00.0 / 0000:01:00.0
       Passed
    Running msg tests on: 0000:01:00.0 / 0000:03:00.0
       Passed
    Running msg tests on: 0000:03:00.0 / 0000:01:00.0
       Passed
    Running mw0 test on: 0000:01:00.0 / 0000:03:00.0
       Passed
    Running mw1 test on: 0000:01:00.0 / 0000:03:00.0
       Passed
    ...
    Running mw0 test on: 0000:03:00.0 / 0000:01:00.0
       Passed
    Running mw1 test on: 0000:03:00.0 / 0000:01:00.0
       Passed
    ...
    Starting ntb_pingpong tests...
    Running ping pong tests on: 0000:01:00.0 / 0000:03:00.0
        Passed
    Starting ntb_perf tests...
    Running local perf test with DMA
    0: copied 1073741824 bytes in 34288110 usecs, 31 MBytes/s
        Passed
    Running remote perf test with DMA
    0: copied 1073741824 bytes in 34288110 usecs, 31 MBytes/s
        Passed

where the description of the passed parameters can be found in the help
message of the script (-h).
