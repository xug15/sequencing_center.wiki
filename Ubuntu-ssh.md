```sh
sudo apt-get update
apt-get install openssh-server
systemctl status sshd
netstat -tulpn|grep 22
ufw allow ssh
ufw status
systemctl enable ssh
#/etc/ssh/sshd_config
sudo systemctl restart sshd

sudo systemctl status sshd


```