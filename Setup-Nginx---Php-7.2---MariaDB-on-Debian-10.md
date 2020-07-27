```
apt-get update
apt-get install apt-transport-https lsb-release ca-certificates
wget -O /etc/apt/trusted.gpg.d/php.gpg https://packages.sury.org/php/apt.gpg
echo "deb https://packages.sury.org/php/ $(lsb_release -sc) main" | tee
echo "deb https://packages.sury.org/php/ $(lsb_release -sc) main" | tee /etc/apt/sources.list.d/php.list
apt-get update
```
# Php 7.2
```
apt-get install php7.2-cli
apt-get install php7.2-cgi
apt-get install php7.2-fpm
apt-get install php7.2-curl
apt-get install php7.2-mbstring
apt-get install php7.2-mysql
apt-get install php7.2-zip
apt-get install php7.2-xml
apt-get install php7.2-gd
apt-get install php7.2-bcmath
```
# MariaDB
```
apt-get install mariadb-server
apt-get install mariadb-client
```
# Nginx
```
apt-get install nginx
```
# Tools
```
apt-get install curl
apt-get install unzip
apt-get install net-tools
```