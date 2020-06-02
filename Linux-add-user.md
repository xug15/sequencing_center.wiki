# Add user
```sh
# delete the user if exits.
sudo userdel -rf liuhaiming
# add user
sudo useradd -u 7109 -g 6093 liuhaiming
# set password
sudo passwd liuhaiming

# check user id
id -u foo
# check user group id
id -g foo
```
