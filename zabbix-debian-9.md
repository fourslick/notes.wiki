```
wget https://repo.zabbix.com/zabbix/4.0/debian/pool/main/z/zabbix-release/zabbix-release_4.0-2+stretch_all.deb
dpkg -i zabbix-release_4.0-2+stretch_all.deb
apt-get update
apt install zabbix-server-mysql
apt install zabbix-frontend-php
apt install zabbix-agent

MariaDB [(none)]> create database zabbix character set utf8 collate utf8_bin;
MariaDB [(none)]> grant all privileges on zabbix.* to 'zabbix'@'localhost' identified by 'zabbix';
MariaDB [(none)]> flush privileges;

zcat /usr/share/doc/zabbix-server-mysql/create.sql.gz | mysql -uzabbix -p zabbix
```

```
**nano /etc/zabbix/zabbix_server.conf**

DBHost=localhost
DBUser=zabbix
DBPassword=zabbix
```

```
**nano /etc/nginx/sites-available/default**

        location /zabbix {
                alias /usr/share/zabbix;
                index index.php;

                location ~ \.php$ {
                    try_files $uri =404;
                    fastcgi_pass unix:/run/php/php7.2-fpm.sock;
                    index index.php;
                    fastcgi_index index.php;
                    fastcgi_param SCRIPT_FILENAME $request_filename;
                    include fastcgi_params;
                }
        }

```