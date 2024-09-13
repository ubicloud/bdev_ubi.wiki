Observing unix domain sockets

```
# netstat -a | grep -E "vhost|spdk"
Proto RefCnt Flags       Type       State         I-Node   Path
unix  2      [ ACC ]     STREAM     LISTENING     319842   /var/storage/vhost/vm57hq88_0
unix  2      [ ACC ]     SEQPACKET  LISTENING     13840    /home/spdk/dpdk/spdk_pid1890/dpdk_telemetry.v2
unix  2      [ ACC ]     STREAM     LISTENING     13853    /home/spdk/spdk-v23.09-ubi-0.2.sock
unix  2      [ ACC ]     STREAM     LISTENING     226082   /var/storage/vhost/vm7s9ycb_0
```

From `man netstat`:

```
RefCnt
       The reference count (i.e. attached processes via this socket).
```

```
# sudo lsof /home/spdk/spdk-v23.09-ubi-0.2.sock
COMMAND    PID USER   FD   TYPE             DEVICE SIZE/OFF  NODE NAME
reactor_0 1890 spdk   37u  unix 0xff4715464cc69100      0t0 13853 /home/spdk/spdk-v23.09-ubi-0.2.sock type=STREAM

# sudo lsof /var/storage/vhost/vm7s9ycb_0
COMMAND    PID USER   FD   TYPE             DEVICE SIZE/OFF   NODE NAME
reactor_0 1890 spdk   42u  unix 0xff4715464cc69980      0t0 226082 /var/storage/vhost/vm7s9ycb_0 type=STREAM
```
