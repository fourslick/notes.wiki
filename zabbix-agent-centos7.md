```
rpm -ivh https://repo.zabbix.com/zabbix/4.0/rhel/7/x86_64/zabbix-release-4.0-1.el7.noarch.rpm
yum install zabbix-agent
nano /etc/zabbix/zabbix_agentd.conf
Server=10.0.0.1
Hostname=Server2

systemctl start zabbix-agent
systemctl enable zabbix-agent
```