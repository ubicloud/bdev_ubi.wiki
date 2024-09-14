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
