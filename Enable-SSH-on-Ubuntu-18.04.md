
```sh
sudo apt update
sudo apt install openssh-server
sudo systemctl status ssh
sudo ufw allow ssh
sudo systemctl enable ssh


```

# Disabling SSH on Ubuntu
```sh
sudo systemctl stop ssh
sudo systemctl start ssh
sudo systemctl disable ssh
sudo systemctl enable ssh

```