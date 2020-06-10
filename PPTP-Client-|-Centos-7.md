```
yum install -y pptp
```
```
yum install -y pptp-setup
```
```
pptpsetup --create attaqwavpn --server 172.104.161.119 --username server5 --password server5 --encrypt
```
```
cat /etc/ppp/chap-secrets
```
```
# Secrets for authentication using CHAP
# client        server  secret                  IP addresses

# added by pptpsetup for attaqwavpn
yourusername attaqwavpn yourpassword *
```

```
cat /etc/ppp/peers/attaqwavpn
```
```
# written by pptpsetup
pty "pptp 172.104.161.119 --nolaunchpppd"
lock
noauth
nobsdcomp
nodeflate
name yourusername
remotename attaqwavpn
ipparam attaqwavpn
require-mppe-128
```
```
/usr/sbin/pppd call attaqwavpn
```