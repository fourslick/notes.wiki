**> SERVER**
`XXX`
```
#apt-get update
#apt-get install nfs-kernel-server
#mkdir /public
#mkdir /private
#chmod -R 755 /public
#chmod -R 777 /private
#nano /etc/exports
    /public *(ro,sync,no_subtree_check)
    /private 192.168.1.64(rw,sync,no_subtree_check)
#exportfs -arvf
#systemctl start nfs-kernel-server
#systemctl enable nfs-kernel-server
```


**> CLIENT**
```
#apt-get update
#apt-get install nfs-common
#showmount -e 192.168.1.1
#mkdir /mnt/public
#mkdir /mnt/private
#mount -t nfs 192.168.1.1:/public /mnt/public
#mount -t nfs 192.168.1.1:/private /mnt/private
#mount
#nano /etc/fstab
    192.168.1.1:/public /mnt/public nfs defaults,_netdev 0 0
    192.168.1.1:/public /mnt/private nfs defaults,_netdev 0 0
#mount -a
```


