# Table of Contents   
* [获取根目录](#获取根目录)  
* [获取IP地址](#获取IP地址)  
* [字符串操作](#str)  
* [数组操作](#数组操作) 
* [SSH](#ssh)  
   * [秘钥登录堡垒机](#秘钥登录堡垒机)   
   * [远程执行命令](#远程执行命令)  
* [systemctl](#systemctl)  
 

***

### 获取根目录
```
WORKSPACE=$(readlink -f $(dirname $0)/..)
WORKSPACE=$(cd $(dirname $0)/..; pwd)
```

### 获取IP地址
```
/sbin/ifconfig eth0|grep inet|grep -v 127.0.0.1|grep -v inet6|awk '{print $2}'|tr -d "addr:"
```

<a name="str"/>

### 字符串操作
```bash
var="http://example/a.com"

# 获取字符串长度
>>> echo ${#var}
20

# '#'最小限度 砍前面(*在分隔符之前)
>>> echo ${var#*/}
/example/a.com

# '##'最大限度 砍前面(*在分隔符之前)
>>> echo ${var##*/}
a.com

# '%'最小限度 砍后面(*在分隔符之后)
>>> echo ${var%/*}                                                                                                                                           
http://example

# '%%'最大限度 砍后面(*在分隔符之后)
>>> echo ${var%%/*}
http:

# 指定字符
>>> echo ${var:1:9}
ttp://ex

# 左数第几个字符直到结束
echo ${var:start}
>>> echo ${var:2}
tp://example/a.com

# 右数第几个字符直到结束
echo ${var:0-start}
>>> echo ${var:0-3}
com

# 从右边第几个字符开始以及字符的个数
echo ${var:0-start:len}
>>> echo ${var:0-5:3}
a.c
```
---

### 数组操作
```bash
array=(
    'abc'
    'def'
    'xyz'
    )

# 输出数组长度: 3
echo ${#array[@]}

# 遍历输出数组元素及其索引: 0:abc 1:def 2:xyz
for i in ${!array[@]};do
    echo $i:${array[$i]}
done

# 遍历输出数组元素: abc def xyz
for x in ${array[@]};do
    echo $x
done
```

---

### SSH
#### 秘钥登录堡垒机
1. `.zshrc` content
```
eval `ssh-agent -s`
./vpn.sh
ssh username@ip -p port
```
2. `vpn.sh` content
```
#!/usr/bin/expect
spawn ssh-add xxx.pem
set timeout 10
expect "*xxx.pem:" {send "password\n"}
expect eof
exit
```
3. `chmod 755 vpn.sh`

#### 远程执行命令
```
# 远程机器执行（加双引号）
sshpass -p'password' ssh root@ip -o StrictHostKeyChecking=no "sh /root/gate.sh $TARGET_BRANCH"

# 与本地机器交互（不加引号）
sshpass -p'password' scp root@ip:/root/pytest.html $WORKSPACE/pytest.html
```
---

### systemctl
1. vim /usr/lib/systemd/system/xxx.service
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

2. `systemctl daemon-reload`
