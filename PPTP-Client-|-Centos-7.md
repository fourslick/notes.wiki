```
yum install pptp
```
```
yum intall pptp-linux
```
```
yum install pptp-setup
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
server5 attaqwavpn server5 *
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
name server5
remotename attaqwavpn
ipparam attaqwavpn
require-mppe-128
```
