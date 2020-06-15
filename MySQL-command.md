# Content:
* [Delete database from MySQL](#Delete-database-from-MySQL)
* [How to migrate a MySQL database between two servers](#How-to-migrate-a-MySQL-database-between-two-servers)
* [How to start, stop, restart mysqld](#How-to-start-stop-restart-mysqld)
* [Hub mysql remove a database](#Hub-mysql-remove-a-database)
* [Hub how to set the webserver](#Hub-mysql-remove-a-database)  
* [How to clone a database from a mysql](#How-to-clone-a-database-from-a-mysql)  

--------

# Delete database from MySQL
```sh
# login
mysql -u root -p
# show database
SHOW DATABASES;
# remove database
DROP DATABASE testdb;
# other command to delete database.
DROP DATABASE [IF EXISTS] database_name;
```

# How to migrate a MySQL database between two servers
```sh
mysqldump -u root -p database_name table_name > table.sql
```

```sh
# perform a mysql dump;
mysqldump -u root -p --opt [database name] > [database name].sql
# copy the database
scp [database name].sql [username]@[servername]:path/to/database/
# import the database.
mysql -u root -p newdatabase < /path/to/newdatabase.sql

```

# How to start stop restart mysqld
```sh
which mysqladmin
#/usr/bin/mysqladmin
mysqladmin -u root -p shutdown 
service mysqld start 
service mysqld stop 
service mysqld restart
```
# Hub mysql remove a database
```sh
# Backup file in the
/lulab/lustre2/xugang/docker_backup/mysql_20200414
# stop mysql service
service mysql stop
# The data storage in the directory
ls /var/lib/mysql
# remove the file.
rm -rf clipdb2_bk/
rm -rf clipdb2/
docker run --name hub_server8 -p 13022:22 -p 6088:80  -dt  -h hub_server --restart unless-stopped -v /lulab/lustre2/xugang/docker_backup/mysql_20200414:/var/lib/mysql  webdevops/postar2:180603

```
# Hub how to set the webserver
```sh

docker stop hub_server8

docker run --name hub_server9 -p 13022:22 -p 6088:80  -dt  -h hub_server --restart unless-stopped -v /lulab/lustre2/xugang/docker_backup/mysql_20200414:/var/lib/mysql -v  /lulab/lustre2/xugang/docker_backup/app_20200414/app:/app  webdevops/postar2:20200417
万一出问题的恢复
docker stop hub_server9
docker start hub_server8

docker exec -ti hub_server9 bash
chown application:application /app
chown -R 6107:6093 /app
chown -R mysql:mysql /var/lib/mysql
docker commit 2feb6c196305 webdevops/postar2:20200417
 
```

## 文件挂载在lustrue2上面，会报错的话，是因为没有添加用户。通过下面的方法添加用户。

```sh
#ps aux里有显示
root@hub_server:/# ps aux
USER        PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
www-data    139  0.0  0.0 776304  6456 pts/0    Sl   09:28   0:00 apache2 -DFOREGROUND -DAPACHE_LOCK_DIR
applica+    227  0.0  0.0 696556  8976 pts/0    S    09:28   0:00 php-fpm: pool www
mysql     48945  0.1  0.8 1437748 585164 pts/0  Sl   09:36   0:02 /usr/sbin/mysqld --basedir=/usr --data

mysql 用户名为mysql
php 用户名为 application

root@hub_server:/# id application
uid=1000(application) gid=1000(application) groups=1000(application)
root@hub_server:/# id mysql
uid=102(mysql) gid=106(mysql) groups=106(mysql)

exit

ssh root@172.235.81.30
l0ck****
#useradd和groupadd两个命令

groupadd -g 1000 docker_application
# 添加了一个指定gid为1000的docker_application 用户。
useradd -u 1000 -g docker_application docker_application
#添加一个uid 为1000的用户，并加入到 docker_application组中。

groupadd -g 106 docker_mysql
# 添加了一个指定gid为106的docker_mysql 用户。
useradd -u 102 -g docker_mysql docker_mysql
#添加一个uid 为102的用户，并加入到 docker_mysql组中。

cat /etc/passwd
docker_mysql:x:102:106::/home/docker_mysql:/bin/bash
docker_application:x:1000:1000::/home/docker_application:/bin/bash 
```
# How to clone a database from a mysql
```sh
screen -r docker
docker exec -it hub_server9 bash
> mysql -u root -p
> CREATE DATABASE postar3 CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
> SHOW DATABASES
>mysqldump -u root -p clipdb3 > /app/tmpbk/clipdb3.sql
>mysql -u root -p postar3 < /app/tmpbk/clipdb3.sql
> SHOW TABLES FROM postar3;
# export table
mysqldump -u root -padmin clipdb3 yeast_gene > /app/tmpbk/yest_gene.sql;
# import table 
mysql -u root -padmin postar3 < /app/tmpbk/yest_gene.sql;
#export table from clipdb3 
for i in `cat table.txt`;
do echo $i;
echo "mysqldump -u root -padmin clipdb3 ${i} > /app/tmpbk/${i}.sql;";
mysqldump -u root -padmin clipdb3 ${i} > /app/tmpbk/${i}.sql;
done;
# import table into postar3
for i in `ls|grep sql$`;
do
echo ${i};
echo "mysql -u root -padmin postar3 < /app/tmpbk/${i};";
mysql -u root -padmin postar3 < /app/tmpbk/${i};
done

cd /lulab/lustre2/xugang/docker_backup/app_20200414/app/postar2
sudo cp -r server/ ../postar3/
sudo cp -r browse ../postar3/
```
