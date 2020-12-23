## systemctl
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

## ssh
### 秘钥登录
```
# .zshrc content

eval `ssh-agent -s`
./vpn.sh
ssh username@ip -p port
```
```
# vpn.sh content

#!/usr/bin/expect
spawn ssh-add xxx.pem
set timeout 10
expect "*xxx.pem:" {send "password\n"}
expect eof
exit
```

### 远程执行
```
# 远程机器执行（加双引号）
sshpass -p'password' ssh root@ip -o StrictHostKeyChecking=no "sh /root/gate.sh $TARGET_BRANCH"

# 与本地机器交互（不加引号）
sshpass -p'password' scp root@ip:/root/pytest.html $WORKSPACE/pytest.html
```


