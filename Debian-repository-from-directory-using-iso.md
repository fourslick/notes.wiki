**> Repository from directory **

```
  # mount -o loop /usr/local/src/iso/debian-8.6.0-amd64-DVD-1.iso /iso
  # nano /etc/apt/sources.list
```

> add this line in /etc/apt/sources.list

	deb file:/iso/ jessie main contrib
```
  # apt-get update
```

