Sending a custom `json-rpc` command to SPDK:

```
sudo apt-get install socat jq
```

```
sudo socat - UNIX-CONNECT:/var/tmp/spdk.sock < ~/tmp/req.1 | jq .
```
