When qemu is running and is connected to vhost:

```
$ netstat -a | grep vhost
unix  3      [ ]         STREAM     CONNECTED     35169    /var/tmp/vhost.0
unix  2      [ ACC ]     STREAM     LISTENING     60158    /var/tmp/vhost.0
```