```
# yum install -y epel-release
```

```
# yum instlal -y nginx
```

```
# yum install -y yum-utils
```

```
# yum install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
```

```
# yum install -y http://rpms.remirepo.net/enterprise/remi-release-7.rpm
```

```
# yum-config-manager --enable remi-php72
```

```
# yum install -y php php-fpm php-curl
```

```
# yum install -y php-opcache php-pecl-apcu php-cli php-pear php-pdo php-mysqlnd php-pgsql php-pecl-mongodb php-pecl-redis php-pecl-memcache php-pecl-memcached php-gd php-mbstring php-mcrypt php-xml 
```


```
---------------------- SEMANAGE ------------------------
# semanage port -a -t mysqld_port_t -p tcp 33306
```

```
---------------------- FIREWALL ------------------------
# firewall-cmd --list-all
# firewall-cmd --state
# firewall-cmd --get-active-zones
# firewall-cmd --zone=public --add-service=http
# firewall-cmd --zone=public --add-service=https
# firewall-cmd --zone=public --permanent --add-service=http
# firewall-cmd --zone=public --permanent --add-service=https
# firewall-cmd --reload


# firewall-cmd --list-all
# firewall-cmd --state
# firewall-cmd --get-active-zones
# firewall-cmd --zone=public --add-service=mysql
# firewall-cmd --zone=public --permanent --add-service=mysql
# firewall-cmd --reload
```