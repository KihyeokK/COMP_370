## Task 2 : Steps for setting up a database server

Install MariaDB
1. sudo apt install mariadb-server mariadb-client

Configure MariaDB to be publically accessible
1. Do `sudo vim /etc/mysql/mariadb.conf.d/50-server.cnf` and change bind-address to `0.0.0.0` to allow public access
2. Add an EC2 security group inbound rule for port `3306` which is default mariadb port.

Access db using
1. `sudo systemctl start mariadb`

Create an empty DB
1. Login to MariaDB with `sudo mariadb -u root -p`
2. Do `CREATE DATABASE comp370_test;` to create db. Do `SHOW DATABASES;` to check that db is created.

Create a user
1. `CREATE USER 'comp370'@'%' IDENTIFIED BY '$ungl@ss3s';`
2. `GRANT ALL PRIVILEGES ON comp370_test.* TO 'comp370'@'%';`

To connect from local machine
1. In local machine, install `mysql` command line tool. I did with `brew install mysql`.
2. `mysql -u comp370 -p -h http://3.80.104.43 -P 3306`
