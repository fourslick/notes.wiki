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
```