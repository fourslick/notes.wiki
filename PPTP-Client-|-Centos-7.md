   33  yum install pptp
   34  yum intall pptp-linux
   35  yum install pptp-setup
   36  pptpsetup --create attaqwavpn --server 172.104.161.119 --username server5 --password server5 --encrypt
   37  cat /etc/ppp/chap-secrets
   38  cat /etc/ppp/peers/attaqwavpn
