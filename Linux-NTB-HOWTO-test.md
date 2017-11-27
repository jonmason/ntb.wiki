### Introduction
There are several test drivers, which have been created to verify whether the
NTB hardware/software basics work correctly on a target system:

* NTB Ping-Pong test (drivers/ntb/test/ntb_pingpong.c)
* NTB Debugging Tool (drivers/ntb/test/ntb_tool.c)
* NTB Raw Performance test ((drivers/ntb/test/ntb_perf.c))

Additionally there is a bash-script, which can be used to automate the sequential tests
execution and results verification:

* NTB test shell-script (tools/testing/selftests/ntb/ntb_test.sh)

Although the last one requires the NTB nodes being either connected over Ethernet or
being available on a single domain.

----

### NTB Ping-Pong test
The Ping-Pong test has been developed to verify the NTB link, doorbell,
scratchpad/message interfaces. The main idea was to perform an infinite loop of
data send/recv operations and remote nodes notification by setting a
corresponding doorbell bit. Test starts on NTB link up event which causes an initial
ping operation by writing some number to NTB Scratchpad/Message registers and by setting
the corresponding NTB Doorbell bit. When incoming NTB doorbell event happens (it's called
pong event) the local NTB node reads scratchpad/message registers and executes a timer
with a predefined timeout. The described ping operation is performed when the timer
expires. Each domain determines it unique index so to have the corresponding
notification NTB Doorbell bit assigned. Sketch of the algorithm looks as follows:

    -> Node 0 (pong, timeout, ping) -> Node 1 (pong, timeout, ping) -> ... -> Node 0 

Such design causes the Ping-Pong infinite loop between all sequential NTB nodes.

####NTB Ping-Pong test driver installation and usage

    # modprobe ntb_pingpong delay_ms=1000 unsafe=1

where delay_ms - is timeout in ms between pong and ping events, unsafe - flag of
the test execution even if NTB Doorbell or Scratchpads can't be safely used.
Number of pongs a local domain received can be retrieved by reading from DebugFS
node:

    # cat /sys/kernel/debug/ntb_pingpong/0000:01:00.0/count 
    238

### NTB Debugging Tool

