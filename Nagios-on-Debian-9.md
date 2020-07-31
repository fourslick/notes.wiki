```
apt-get install -y fcgiwrap
systemctl enable fcgiwrap.socket
systemctl start fcgiwrap.socket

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

apt-get -y install apache2-utils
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

```
        location /nagios {
                alias /usr/local/nagios/share;
                allow all;

                auth_basic "Private";
                auth_basic_user_file /usr/local/nagios/etc/htpasswd.users;

                location ~ \.php$ {
                    include snippets/fastcgi-php.conf;
                    fastcgi_param SCRIPT_FILENAME $request_filename;
                    fastcgi_param AUTH_USER $remote_user;
                    fastcgi_param REMOTE_USER $remote_user;
                    fastcgi_pass unix:/run/php/php7.2-fpm.sock;
                }
                location ~ \.cgi$ {
                    root /usr/local/nagios/sbin;
                    rewrite ^/nagios/cgi-bin/(.*)\.cgi /$1.cgi break;
                    include /etc/nginx/fastcgi_params;
                    fastcgi_param SCRIPT_FILENAME $request_filename;
                    fastcgi_param AUTH_USER $remote_user;
                    fastcgi_param REMOTE_USER $remote_user;
                    fastcgi_pass unix:/var/run/fcgiwrap.socket;
                }
        }


```