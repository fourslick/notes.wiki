```
yum group install "Development Tools"
yum install gcc glibc glibc-common wget gd gd-devel
wget -O nagioscore.tar.gz https://github.com/NagiosEnterprises/nagioscore/archive/nagios-4.4.2.tar.gz
tar xzf nagioscore.tar.gz
cd nagioscore-nagios-4.4.2
./configure
make all
make install-groups-users
usermod -a -G nagios nginx
make install
make install-daemoninit
make install-config
make install-commandmode
htpasswd -c /usr/local/nagios/etc/htpasswd.users nagiosadmin



Install Nagios Plugins
yum install gcc glibc glibc-common make gettext automake autoconf wget openssl-devel net-snmp net-snmp-utils epel-release perl-Net-SNMP
wget --no-check-certificate -O nagios-plugins.tar.gz https://github.com/nagios-plugins/nagios-plugins/archive/release-2.2.1.tar.gz
tar zxvf nagios-plugins.tar.gz
cd nagios-plugins-release-2.2.1
./tools/setup
./configure
make
make install

systemctl start nagios
systemctl enable nagios
```
# Server Side for NRPE
```
wget http://downloads.sourceforge.net/project/nagios/nrpe-2.x/nrpe-2.15/nrpe-2.15.tar.gz
tar zxvf nrpe-2.15.tar.gz
cd nrpe-2.15
./configure --enable-command-args --with-nagios-user=nagios --with-nagios-group=nagios
make all
make install
```
```
check client nrpe service
/usr/local/nagios/libexec/check_nrpe -H 10.0.0.2
````

# Client Side 
```
yum -y install nrpe nagios-plugins-all
nano /etc/nagios/nrpe.cfg
add this 
allowed_hosts=127.0.0.1,10.0.0.1
command[check_disk] = /usr/lib64/nagios/plugins/check_disk -w 20% -c 10% -p /dev/sda

systemctl start nrpe.service
systemctl enable nrpe.service

```