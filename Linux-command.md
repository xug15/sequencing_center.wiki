# Linux basic command

## Content
* [sed for replace](#sed-for-replace)
* [超时断开](#超时断开)  
* [server port](#server-port)  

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
