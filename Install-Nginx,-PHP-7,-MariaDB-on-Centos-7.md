```
yum update
yum install epel-release
```

# Nginx
```
yum install nginx
systemctl start nginx
systemctl enable nginx
```

# MariaDB
```
yum install mariadb
systemctl start mariadb
systemctl enable mariadb
mysqladmin -u root -p password 'yourpassword
```

# PHP 7
```
rpm -Uvh https://mirror.webtatic.com/yum/el7/webtatic-release.rpm
yum install php72w`
php -v
```
```
yum install php72w-xml php72w-soap php72w-xmlrpc php72w-mbstring php72w-json 
yum install php72w-gd 
yum install php72w-mcrypt 
yum install php72w-mysql`
yum install php72w-intl php72w-tidy
yum install php72w-pecl-redis
yum install php72w-fpm
yum install php72w-devel php72w-pear
yum install php72w-pecl-apcu php72w-opcache
```

**# configure**
`nano /etc/php.ini`

find `cgi.fix_pathinfo=1` replace to `cgi.fix_pathinfo=0`

`nano /etc/php-fpm.d/www.conf`

find and replace : 
```
listen = /var/run/php-fpm/php-fpm.sock
```
```
listen.owner = nobody
listen.group = nobody
```
```
user = nginx
group = nginx
```
