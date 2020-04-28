# Linux basic command

## Content
* [sed for replace](#sed-for-replace)
* [超时断开](#超时断开)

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