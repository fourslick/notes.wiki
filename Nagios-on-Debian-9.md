```
apt install -y build-essential autoconf gcc libc6 make wget unzip libgd-dev
wget https://github.com/NagiosEnterprises/nagioscore/archive/nagios-4.4.2.tar.gz
tar zxvf nagios-4.4.2.tar.gz
./configure
make all
make install-groups-users
usermod -a -G nagios www-data
make install
make install-config
make install-init
make install-commandmode

apt-get install apache2-utils
htpasswd -c /usr/local/nagios/etc/htpasswd.users nagiosadmin

apt install -y autoconf gcc libc6 libmcrypt-dev make libssl-dev wget bc gawk dc build-essential snmp libnet-snmp-perl gettext
wget https://github.com/nagios-plugins/nagios-plugins/archive/release-2.2.1.tar.gz
tar zxvf release-2.2.1.tar.gz
cd nagios-plugins-release-2.2.1
./tools/setup
./configure
make 
make install
```