When qemu is running and is connected to vhost:

```
$ netstat -a | grep vhost
unix  3      [ ]         STREAM     CONNECTED     35169    /var/tmp/vhost.0
unix  2      [ ACC ]     STREAM     LISTENING     60158    /var/tmp/vhost.0
```

From `ss -x -a -p -e` output:

```
Netid State  Recv-Q Send-Q                                                       Local Address:Port  Peer Address:Port Process
...
u_str ESTAB  0      0                                                         /var/tmp/vhost.0 35169            * 36535 <-> ino:11272700 dev:0/64513
...
u_str ESTAB  0      0                                                                        * 36535            * 35169 <->
...
u_str LISTEN 0      128                                                       /var/tmp/vhost.0 60158            * 0
```

After killing qemu:

```
$ ss -x -a -p | grep "/var/tmp/vhost.0"
u_str LISTEN 0      128                                                       /var/tmp/vhost.0 60158            * 0

$ netstat -a | grep vhost
unix  2      [ ACC ]     STREAM     LISTENING     60158    /var/tmp/vhost.0
```


## Live
```
# ip netns exec vm7s9ycb ss -xap
Netid               State                Recv-Q               Send-Q                                             Local Address:Port                               Peer Address:Port                Process                                                  u_str               LISTEN               0                    4096                                    /vm/vm7s9ycb/ch-api.sock 29844                                         * 0                    users:(("cloud-hyperviso",pid=2814,fd=10))              u_str               ESTAB                0                    0                                                              * 111663                                        * 111662               users:(("cloud-hyperviso",pid=2814,fd=17))              u_str               ESTAB                0                    0                                                              * 111733                                        * 49171                users:(("cloud-hyperviso",pid=2814,fd=62))              u_str               ESTAB                0                    0                                  /var/storage/vhost/vm7s9ycb_0 49171                                         * 111733               users:(("reactor_0",pid=1890,fd=38))                    u_str               ESTAB                0                    0                                                              * 111662                                        * 111663               users:(("cloud-hyperviso",pid=2814,fd=16))              u_dgr               ESTAB                0                    0                                                              * 77890                                         * 105501               users:(("dnsmasq",pid=2812,fd=14))
```
