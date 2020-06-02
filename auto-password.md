(1) Setup ssh key (optional)
```sh
(a) Generate SSH key
ssh-keygen -t rsa -b 2048
(b) Copy your keys to the target server
ssh-copy-id user@server_ip    #if port add: -p 2200
```
上述操作后，通过ssh到remote server时就可以无需输入密码了，因此下面的步骤也可以在无人值守的时候自动运行。

但如果下面的步骤中你无需登录remote server, 就无需setup ssh key。