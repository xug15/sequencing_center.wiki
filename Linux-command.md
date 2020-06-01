# Linux basic command

## Content
* [sed for replace](#sed-for-replace)
* [超时断开](#超时断开)  
* [server port](#server-port)  
* [关闭ip](#关闭ip)  
* [自动填写密码](#自动填写密码)

------

# sed for replace
```sh
sed -i 's/old-text/new-text/g' input.txt
```

# 超时断开
```sh
vim ~/.ssh/config

Host *
  ServerAliveCountMax 30
  ServerAliveInterval 20

chmod 600 ~/.ssh/config

#ServerAliveInterval 30 #表示每30秒去给服务端发起一次请求消息（这个设置好就行了）
#ServerAliveCountMax 20 #表示最大连续尝试连接次数（这个基本不用设置）

如果是自己的服务器，可以改/etc/ssh/sshd_config，然后通过systemctl restart sshd重启sshd:
ClientAliveInterval 120
ClientAliveCountMax 720
```

# server port

```sh
@所有人
大家好，

我们启用新的IP远程登录实验室机器，大家看看会不会更稳定一些，有问题请反馈给我或者徐港： 
cnode: 
ssh {user}@166.111.156.18 -p 10000
hub: 
ssh {user}@166.111.156.18 -p 10010
docer4web: 
ssh {user}@166.111.156.18 -p 13022
```
# 关闭ip
```sh
#我已经通过ifdown em3 命令关闭29了
ifdown em3
#我已经编辑了如下脚本让em3 （29端口）启动时不自动开：
vi /etc/sysconfig/network-scripts/ifcfg-em3 ： 
ONBOOT="yes"   --》 ONBOOT="no"

TYPE="Ethernet"
BOOTPROTO="none"
DEFROUTE="yes"
IPV4_FAILURE_FATAL="no"
IPV6INIT="yes"
IPV6_AUTOCONF="yes"
IPV6_DEFROUTE="yes"
IPV6_FAILURE_FATAL="no"
IPV6_ADDR_GEN_MODE="stable-privacy"
NAME="em3"
UUID="80bedc3a-ab2f-4ce5-be6e-93b818ea95a9"
DEVICE="em3"
ONBOOT="no"
#zhn20add
DNS1=166.111.8.28
DNS2=166.111.8.29
#add
IPADDR=166.111.156.29
PREFIX=24
GATEWAY=166.111.156.1
IPV6_PEERDNS=yes
IPV6_PEERROUTES=yes
IPV6_PRIVACY=no

```
# 自动填写密码
```sh

# (1) Setup ssh key (optional)
# (a) Generate SSH key
ssh-keygen -t rsa -b 2048
# (b) Copy your keys to the target server
ssh-copy-id user@server_ip    #if port add: -p 2200#
上述操作后，通过ssh到remote server时就可以无需输入密码了，因此下面的步骤也可以在无人值守的时候自动运行。
但如果下面的步骤中你无需登录remote server, 就无需setup ssh key。

```


