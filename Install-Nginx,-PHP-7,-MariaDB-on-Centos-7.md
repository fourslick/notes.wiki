```
yum update
yum install epel-release
```

# Nginx
```
yum install nginx
systemctl start nginx
systemctl enable nginx
```

# MariaDB
```
yum install mariadb-server
systemctl start mariadb
systemctl enable mariadb
mysqladmin -u root -p password 'yourpassword
```

# Memcached
```
yum install memcached
nano /etc/sysconfig/memcached
```

```
PORT=”1337″
USER=”memcached”
MAXCONN=”2000″
CACHESIZE=”4096″
OPTIONS=””

```

```
systemctl enable memcached
systemctl start memcached
```
# PHP 7.2
```
yum install -y http://rpms.remirepo.net/enterprise/remi-release-7.rpm
yum-config-manager --enable remi-php72
yum update
yum search php72 | egrep 'fpm|gd|mysql|memcache'
yum install -y php php-fpm php-curl
yum install -y php-opcache php-pecl-apcu php-cli php-pear php-pdo php-mysqlnd php-pgsql php-pecl-mongodb php-pecl-redis php-pecl-memcache php-pecl-memcached php-gd php-mbstring php-mcrypt php-xml
```
```
yum install php72w-xml php72w-soap php72w-xmlrpc php72w-mbstring php72w-json 
yum install php72w-gd 
yum install php72w-mcrypt 
yum install php72w-mysql`
yum install php72w-intl php72w-tidy
yum install php72w-pecl-redis
yum install php72w-fpm
yum install php72w-devel php72w-pear
yum install php72w-pecl-apcu php72w-opcache
```

# PHP-FPM

`nano /etc/php.ini`

find `cgi.fix_pathinfo=1` replace to `cgi.fix_pathinfo=0`

`nano /etc/php-fpm.d/www.conf`

find and replace : 
```
listen = /var/run/php-fpm/php-fpm.sock
```
```
listen.owner = nobody
listen.group = nobody
```
```
user = nginx
group = nginx
```
```
listen.owner = nginx
listen.group = nginx
```

> ### **restart php-fpm service and enable on boot up**
```
systemctl start php-fpm
systemctl enable php-fpm
```

> ### **Edit nginx config**

`nano /etc/nginx/nginx.conf`

```
user nginx;
worker_processes auto;
error_log /var/log/nginx/error.log;
pid /run/nginx.pid;

# Load dynamic modules. See /usr/share/nginx/README.dynamic.
include /usr/share/nginx/modules/*.conf;

events {
    worker_connections 1024;
}

http {
    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';

    access_log  /var/log/nginx/access.log  main;

    sendfile            on;
    tcp_nopush          on;
    tcp_nodelay         on;
    keepalive_timeout   65;
    types_hash_max_size 2048;

    include             /etc/nginx/mime.types;
    default_type        application/octet-stream;

    # Load modular configuration files from the /etc/nginx/conf.d directory.
    # See http://nginx.org/en/docs/ngx_core_module.html#include
    # for more information.
    include /etc/nginx/conf.d/*.conf;
}
```

`nano /etc/nginx/conf.d/default.conf`

```
server {
    listen       80 default_server;
    server_name  localhost;

    # note that these lines are originally from the "location /" block
    root   /usr/share/nginx/html;
    index index.php index.html index.htm;

    location / {
        try_files $uri $uri/ =404;
    }
    error_page 404 /404.html;
    error_page 500 502 503 504 /50x.html;
    location = /50x.html {
        root /usr/share/nginx/html;
    }

    location ~ \.php$ {
        try_files $uri =404;
        fastcgi_pass unix:/var/run/php-fpm/php-fpm.sock;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }
}
```
`nano /etc/nginx/conf.d/www.example.com.conf`
```
server {
    listen       80;
    server_name  example.com www.example.com;


    location / {
        root   /var/www/html;
        index  index.php index.html index.htm;
    }

    location ~ \.php$ {
        try_files $uri =404;
        fastcgi_pass unix:/var/run/php-fpm/php-fpm.sock;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME /var/www/html$fastcgi_script_name;
        include fastcgi_params;
    }
}
```

> ### **Restart nginx and php-fpm**
```
systemctl restart nginx
systemctl restart php-fpm
```
