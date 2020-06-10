```
#!/bin/bash

HOST="10.0.0.1"

DATE=`date`
PINGRES=`ping -c 2 $HOST`
PLOSS=`echo $PINGRES : | grep -oP '\d+(?=% packet loss)'`
echo "$DATE : Loss Result : $PLOSS"

if [ "100" -eq "$PLOSS" ];
then
    echo "$DATE"
    echo "Try Connecting To VPN server"
    /usr/sbin/pppd call attaqwavpn
else
    echo "$DATE : Already Connected To : $HOST"
fi
```