Transfers all file from directory /var/www/ to directory /var/www/ on remote server
```
local-server = 172.16.1.1
remote-server = 172.16.1.2
```
`[root@local-server ~]# rsync -avuz -e "ssh" /var/www/ root@172.16.1.2:/var/www/`

```
- a = archive mode
- v = increase verbose
- u = skip files that are newer on the receiver
- z = compress file data during the transfer
- e = specify the remote shell to use
```