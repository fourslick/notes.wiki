```
create user 'zabbix'@'localhost' identified BY 'Papirus789asd';
create database zabbix character set utf8 collate utf8_bin;
rpm -ivh https://repo.zabbix.com/zabbix/4.0/rhel/7/x86_64/zabbix-release-4.0-1.el7.noarch.rpm
yum --enablerepo=remi-php72 install zabbix-get zabbix-server-mysql zabbix-web-mysql zabbix-agent
zcat /usr/share/doc/zabbix-server-mysql*/create.sql.gz | mysql -u zabbix -pPapirus789asd zabbix
nano /etc/zabbix/zabbix_server.conf
systemctl start zabbix
systemctl start zabbix-server
systemctl enable zabbix-server

chmod -R 777 /var/lib/php/
```