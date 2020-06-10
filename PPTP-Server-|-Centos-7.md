
yum -y install ppp pptpd net-tools

mv /etc/pptpd.conf /etc/pptpd.conf.ori

mv /etc/ppp/options.pptpd /etc/ppp/options.pptpd.ori

mv /etc/pptpd.conf /etc/pptpd.conf.ori
mv /etc/ppp/options.pptpd /etc/ppp/options.pptpd.ori
nano /etc/ppp/options.pptpd
nano /etc/pptpd.conf
echo net.ipv4.ip_forward = 1 >> /etc/sysctl.conf
sysctl -p
nano /etc/ppp/chap-secrets
systemctl enable pptpd
systemctl start pptpd

