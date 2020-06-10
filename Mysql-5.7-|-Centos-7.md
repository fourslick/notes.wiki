```
    1  nano /etc/selinux/config
    2  systemctl stop firewalld
    3  systemctl disable firewalld
    4  reboot
    5  yum update
    6  yum install -y pptp
    7  yum install -y pptp-setup
    8  pptpsetup --create attaqwavpn --server 172.104.161.119 --username server2 --password server2 --encrypt
    9  cat /etc/ppp/chap-secrets
   10  cat /etc/ppp/peers/attaqwavpn
   11  nano /etc/ppp/ip-up
   12  /usr/sbin/pppd call attaqwavpn
   13  ping 10.0.0.1
   14  ping 10.0.0.2
   15  ping 10.0.0.3
   16  ping 10.0.0.4
   17  ping 10.0.0.5
   18  nano /usr/local/bin/cek-lan.sh
   19  chmod 755 /usr/local/bin/cek-lan
   20  chmod 755 /usr/local/bin/cek-lan.sh
   21  crontab -e
   22  yum install wget
   23  wget https://dev.mysql.com/get/mysql57-community-release-el7-9.noarch.rpm
   24  md5sum mysql57-community-release-el7-9.noarch.rpm
   25  rpm -ivh mysql57-community-release-el7-9.noarch.rpm
   26  yum install mysql-server
   27  systemctl start mysqld
   28  systemctl enable mysqld
   29  grep 'temporary password' /var/log/mysqld.log[root@li2006-97 ~]# grep 'temporary password' /var/log/mysqld.log
2020-06-10T07:59:18.677934Z 1 [Note] A temporary password is generated for root@localhost: udHe110_IiuI
[root@li2006-97 ~]# historymysql -u root -p

SET GLOBAL validate_password_policy=LOW;
mysql_secure_installation

```