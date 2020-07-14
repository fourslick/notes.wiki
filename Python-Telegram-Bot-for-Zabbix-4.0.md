```
yum install git
yum install python-pip
pip install --upgrade pip
pip install pyTelegramBotAPI
pip install pyopenssl ndg-httpsclient pyasn1
pip install -U requests

alternative install :
git clone https://github.com/eternnoir/pyTelegramBotAPI.git
cd pyTelegramBotAPI
python setup.py install

mkdir /usr/src/zabbixbot
nano /usr/src/zabbixbot/telegram_notification.py
add bot token
chown -R zabbix: /usr/src/zabbixbot/
chmod +x telegram_notification.py
nano /etc/zabbix/zabbix_server.conf
AlertScriptsPath=/usr/src/zabbixbot/
service zabbix-server restart
systemctl restart zabbix-server
```