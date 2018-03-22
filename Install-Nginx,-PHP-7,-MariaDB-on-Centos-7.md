yum update

yum install epel-release

# Nginx
yum install nginx

systemctl start nginx

systemctl enable nginx


# MariaDB
yum install mariadb

systemctl start mariadb

systemctl enable mariadb

mysqladmin -u root -p password 'yourpassword'

# PHP 7

