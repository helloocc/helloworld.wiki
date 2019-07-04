#### 获取文件目录
```
WORKSPACE=$(readlink -f $(dirname $0)/..)
WORKSPACE=$(cd $(dirname $0)/..; pwd)
```

#### 获取ip地址
```
/sbin/ifconfig eth0|grep inet|grep -v 127.0.0.1|grep -v inet6|awk '{print $2}'|tr -d "addr:"
```
#### 计算时间差
```
start=$(date +%s) && sleep 2 && end=$(date +%s) && echo $(( $end - $start ))
```

#### 字符串截取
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

