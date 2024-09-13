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
