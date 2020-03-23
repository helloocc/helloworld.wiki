vim /usr/lib/systemd/system/xxx.service

```
[Unit]
Description=Devpi Server
After=syslog.target network.target

[Service]
Type=simple
User=root
ExecStart=/usr/bin/python2 /usr/bin/devpi-server --role=master --host=0.0.0.0
Restart=on-failure

[Install]
WantedBy=multi-user.target
```
systemctl daemon-reload 
