## Requisites:
 - This guide assumes that we have already networked all of the Ubuntu Host VM's using netplan. 

## Setting Up Load Balancing (w/ KeepAlived) on Ubuntu Hosts 1-3:
- We will be sharing one virtual IP between 3 databases to provide maximum uptime and redundancy, the way that my network is setup, these hosts will sit on the 10.0.6.0/24 (OPT) zone and use 10.0.6.55 as the virtual IP. 
- Keep in mind that this guide will reflect each command being entered on "u1", but that each should be echoed across as many systems as you are planning to include on this server pool.
- First let's get an updated package list and then install keepalived on each host. 
```
cfloquet@u1:~$ sudo apt-get update
cfloquet@u1:~$ sudo apt-get install keepalived
```
 - I won't be going into the specific lines to configure for each host, as I've covered this in previous documentation. I did however upload the 'keepalived.conf.template' file to my code section of this wiki, and you are welcome to download & replace the sections surrounded in asterixis with the values specific to your environment.  
 - We are able to test this arrangement by first enabling, starting and viewing the status of keepalived. 
 - The highest priority host (in my case u1) should always be the master whenever it is online, and failover to u2 (second highest priority) when/if it should go offline. 

## Installing MariaDB on Ubuntu Hosts:
 - MariaDB will allow us to store important data and files within a MySQL database for our WordPress web application, so we will install it across all three of our Ubuntu servers. 
```
cfloquet@u1:~$ sudo apt-get update
cfloquet@u1:~$ sudo apt -y install mariadb-server
cfloquet@u1:~$ sudo mysql_secure_installation
```
- MariaDB provides a very simple installation process, with it initially asking if there's already a root password for the MySQL server that we have set, and since there isn't we can hit 'N':
 - Once you enter & confirm the root password you will use to access the database locally, you should be able to proceed hitting yes as default for the remainder of the questions. 
- Now that we have MariaDB installed, we can create the database we will use for wordpress, as well as user we will use for remote access to the database from the web servers. 
```
cfloquet@u1:~$ mysql -u root -p
mysql> CREATE DATABASE wordpress;
## We are creating users which will be used for remotely access the database
mysql> CREATE USER 'cfloquet'@'PRIMARY WEB SERVER IP';
mysql> CREATE USER 'cfloquet'@'SECONDARY WEB SERVER IP';
# We are now granting perms on our created database to the users we just created
mysql> GRANT ALL PRIVILEGES ON wordpress.* to 'cfloquet'@'10.0.5.100' IDENTIFIED BY 'chooseAStrongPW';
mysql> GRANT ALL PRIVILEGES ON wordpress.* to 'cfloquet'@'10.0.5.101' IDENTIFIED BY 'chooseAStrongPW';
mysql> FLUSH PRIVILEGES;
mysql> quit
```
- Now that we have our initial wordpress database setup, we need to allow for the web servers to connect via our IP by specifying the `bind-address` within /etc/mysql/mariadb.conf.d/50-server.conf: \
```
cfloquet@u1:~$ nano /etc/mysql/mariadb.conf.d/50-server.conf
[mysqld]
 . . . 
bind-address = shared_virtual_db_server_ip
```
 - Lastly, lets enable our UFW (uncomplicated firewall) and allow the specific port we need for MySQL (3306/tcp) through. 
```
cfloquet@u1:~$ ufw enable
cfloquet@u1:~$ ufw allow 3306/tcp
cfloquet@u1:~$ ufw status
cfloquet@u1:~$ systemctl restart mysqld
```

## Installing LAMP Stack and Testing Remote Access to Database Pool:
 - To install Wordpress on CentOS 7, we need to combine a variety of different software into what's called a LAMP (Linux, Apache, MySQL, and PHP) Stack which each provide a very critical service. 
 - First things first, lets get the most recent Remi repository, as well as yum-utils to assist us in installation:
```
cfloquet@web01:~$ sudo yum -y install http://rpms.remirepo.net/enterprise/remi-release-7.rpm
cfloquet@web01:~$ sudo yum -y install yum-utils
cfloquet@web01:~$ sudo yum-config-manager --disable remi-php54
cfloquet@web01:~$ sudo yum-config-manager --enable remi-php73
```
 - Now that we have the requisite repositories added, we can install the LAMP stack:
```
cfloquet@web01:~$ sudo yum -y install httpd mariadb mariadb-server php php-common php-mysql php-gd php-xml php-mbstring php-mcrypt
```
 - After that is finished installing, we can enable & start mariadb and proceed with that installation:
```
cfloquet@web01:~$ systemctl enable mariadb
cfloquet@web01:~$ systemctl enable httpd
cfloquet@web01:~$ systemctl start mariadb
cfloquet@web01:~$ mysql_secure_installation
```
 - You will be prompted to set a root password, since we have not setup one yet you should take this opportunity to do so. After this just respond with Y to the rest of the prompts. 
 - Now that you have set up MariaDB, we can test our credentials for remote access to our db servers:
 - NOTE: You will not be able to connect if you are using a different username and IP than what we defined/allowed within the MySQL commands we issued earlier. 
```
#    mysql -u *username* -p -h *virtualSharedIP*
cfloquet@web01:~$ mysql -u cfloquet -p -h 10.0.6.55
Welcome to the MariaDB monitor
MariaDB [(none)]>
```
## Installing Wordpress onto Web Servers:



