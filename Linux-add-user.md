# Add user
```sh
# delete the user if exits.
sudo userdel -rf liuhaiming
# add user
sudo useradd -md /home/test test
sudo useradd -u 7109 -g 6093 liuhaiming
# set password
sudo passwd liuhaiming

# check user id
id -u foo
# check user group id
id -g foo

# 1、修改foo用户的uid
usermod -u 2005 foo

# 2、修改foo组的gid
groupmod -g 3000 foo



```
## group
```sh
创建test组
sudo groupadd test  
查看所有的组
groupmod    
 删除test组
sudo groupdel test  

# 在docker组里面加用户
usermod -a -G docker geek

# 在组999添加用户 
groupadd -g 999 stone1

# 添加sudo 权限
usermod -aG sudo surao

chgrp -R seqlab dirname/filename

 sudo chgrp workgroup work/    ##将work目录交给workgroup组
 sudo chmod g+rwx work/        ##增加workgroup组对work的读写执行权限
 sudo chmod o-rwx work/        ##撤销其他用户对其的读写执行权限
 sudo chown tom work/   

```
