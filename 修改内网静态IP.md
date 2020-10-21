# 1. 登陆路由器，修改动态IP DHCP
修改DHCP的IP 分别范围： 2-199.（个人经验）。剩下 （200-254）可以作为动态IP。
查看路由器的IP。

# 2. 链接电脑到路由器，确定可以上网。

# 3. 查看电脑到IP地址。
```sh
ip addr show

#
wls1: *******
iner 192.168.3.7 ***
*******

```

# 4. 临时添加IP和路由器IP(可以跳过)
```sh
sudo ip addr add 192.168.3.200/24 dev wls1 //注释：如果是ens37，则改成对应的

sudo ip route add default via 192.168.3.1 //路由器IP

ping 192.168.3.1

```

# 5. 配置静态IP

```sh
cd /etc/netplan

sudo vi 02-config.yaml #

```

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    wls1:
      addresses:
        - 192.168.3.200/24 # 24 掩码
      gateway4: 192.168.3.1 # 路由器IP
      nameservers:
          addresses: [166.111.8.28] # DNS 服务器地址。从路由器上看到。

```

# 6. 配置生效

```sh
sudo netplan apply
# check

ip addr show

```
# 删除IP
```sh
ip addr del 1.1.1.2/24 dev eth2

```
查看网卡
```sh
sudo lshw -class network -short
# 查看网卡上网
ip route

 ```
# DHCP  open
```sh
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s3:
      dhcp4: yes
```
# centos 6.4
```sh
vi /etc/sysconfig/network-scripts/ifcfg-em1

DEVICE=em1
TYPE=Ethernet
ONBOOT=yes
BOOTPROTO=none
IPADDR=192.168.3.205
NETMASK=255.255.0.0
GATEWAY=192.168.3.1
DNS1=166.111.8.28

service network restart
```


