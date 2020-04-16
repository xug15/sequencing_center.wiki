# Content:
* [Delete database from MySQL](#Delete-database-from-MySQL)
* [How to migrate a MySQL database between two servers](#How-to-migrate-a-MySQL-database-between-two-servers)
* [How to stop mysqld](#How-to-stop-mysqld)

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
# perform a mysql dump;
mysqldump -u root -p --opt [database name] > [database name].sql
# copy the database
scp [database name].sql [username]@[servername]:path/to/database/
# import the database.
mysql -u root -p newdatabase < /path/to/newdatabase.sql

```

# How to stop mysqld
```sh
which mysqladmin
#/usr/bin/mysqladmin
mysqladmin -u root -p shutdown 
/usr/local/mysql/bin/mysqladmin -u root -p shutdown 
```

