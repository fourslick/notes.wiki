Transfers all file from directory /var/www/ to directory /var/www/ on remote server
```
local-server = 172.16.1.1
remote-server = 172.16.1.2
```
`[root@local-server ~]# rsync -avuz -e "ssh" /var/www/ root@172.16.1.2:/var/www/`