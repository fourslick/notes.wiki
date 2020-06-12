yum -y install fcgiwrap  

[root@www ~]# vi /usr/lib/systemd/system/fcgiwrap.service
# create new

[Unit]
Description=Simple CGI Server
After=nss-user-lookup.target
Requires=fcgiwrap.socket

[Service]
EnvironmentFile=/etc/sysconfig/fcgiwrap
ExecStart=/usr/sbin/fcgiwrap ${DAEMON_OPTS} -c ${DAEMON_PROCS}
User=nginx
Group=nginx

[Install]
Also=fcgiwrap.socket

[root@www ~]# vi /usr/lib/systemd/system/fcgiwrap.socket
# create new

[Unit]
Description=fcgiwrap Socket

[Socket]
ListenStream=/run/fcgiwrap.socket

[Install]
WantedBy=sockets.target

[root@www ~]# systemctl enable --now fcgiwrap 



eate Systemd file for FastCGI Wrap service and Start them.
[root@www ~]# vi /usr/lib/systemd/system/fcgiwrap.service
# create new

[Unit]
Description=Simple CGI Server
After=nss-user-lookup.target
Requires=fcgiwrap.socket

[Service]
EnvironmentFile=/etc/sysconfig/fcgiwrap
ExecStart=/usr/sbin/fcgiwrap ${DAEMON_OPTS} -c ${DAEMON_PROCS}
User=nginx
Group=nginx

[Install]
Also=fcgiwrap.socket

[root@www ~]# vi /usr/lib/systemd/system/fcgiwrap.socket
# create new

[Unit]
Description=fcgiwrap Socket

[Socket]
ListenStream=/run/fcgiwrap.socket

[Install]
WantedBy=sockets.target

[root@www ~]# systemctl enable --now fcgiwrap 