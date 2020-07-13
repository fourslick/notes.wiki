```
wget https://repo.zabbix.com/zabbix/4.0/debian/pool/main/z/zabbix-release/zabbix-release_4.0-3+buster_all.deb
dpkg -i zabbix-release_4.0-3+buster_all.deb
apt update
apt -y install zabbix-server-mysql zabbix-frontend-php zabbix-agent

MariaDB [(none)]> create database zabbix character set utf8 collate utf8_bin;
MariaDB [(none)]> grant all privileges on zabbix.* to 'zabbix'@'localhost' identified by 'zabbix';
MariaDB [(none)]> flush privileges;

zcat /usr/share/doc/zabbix-server-mysql/create.sql.gz | mysql -uzabbix -p zabbix

nano /etc/zabbix/zabbix_server.conf
DBHost=localhost
DBUser=zabbix
DBPassword=zabbix

```