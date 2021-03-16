## Requisites:
 - This guide assumes that we have already networked all of the Ubuntu Host VM's using netplan. 

## Setting Up Load Balancing (w/ KeepAlived) on Centos Hosts 1-3:
- We will be sharing one virtual IP between 3 databases to provide maximum uptime and redundancy, the way that my network is setup, these hosts will sit on the 10.0.6.0/24 (OPT) zone and use 10.0.6.55 as the virtual IP. 
- Keep in mind that this guide will reflect each command being entered on "u1", but that each should be echoed across as many systems as you are planning to include on this server pool.
- First let's get an updated package list and then install keepalived on each host. 
```
cfloquet@u1:~$ sudo yum update
cfloquet@u1:~$ sudo yum -y install keepalived
```
 - I won't be going into the specific lines to configure for each host, as I've covered this in previous documentation. I did however upload the 'keepalived.conf.template' file to my code section of this wiki, and you are welcome to download & replace the sections surrounded in asterixis with the values specific to your environment.  
 - We are able to test this arrangement by first enabling, starting and viewing the status of keepalived. 
 - The highest priority host (in my case u1) should always be the master whenever it is online, and failover to u2 (second highest priority) when/if it should go offline.
 - Lastly, we don't want to forget to enable and start our keepalived service: 
```
cfloquet@u1:~$ sudo systemctl enable keepalived
cfloquet@u1:~$ firewall-cmd --add-rich-rule='rule protocol value="vrrp" accept' --permanent
cfloquet@u1:~$ firewall-cmd --reload
cfloquet@u1:~$ sudo systemctl start keepalived
```
## Installing MariaDB on CentOS Hosts:
 - MariaDB will allow us to store important data and files within a MySQL database for our WordPress web application, so we will install it across all three of our Ubuntu servers. 
```
cfloquet@u1:~$ sudo yum update
cfloquet@u1:~$ sudo yum -y install mariadb-server
cfloquet@u1:~$ sudo systemctl enable mariadb
cfloquet@u1:~$ sudo systemctl start mariadb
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
- Now that we have our initial Wordpress database setup, we need to allow for the web servers to connect via our IP by specifying the `bind-address` within /etc/mysql/mariadb.conf.d/50-server.conf: \
```
cfloquet@u1:~$ nano /etc/mysql/mariadb.conf.d/50-server.conf
[mysqld]
 . . . 
bind-address = shared_virtual_db_server_ip
```
 - Lastly, lets start and enable firewalld and allow the specific port we need for MySQL (3306/tcp) through. 
```
cfloquet@u1:~$ systemctl enable firewalld
cfloquet@u1:~$ systemctl start firewalld
cfloquet@u1:~$ firewall-cmd --add-port=3306/tcp --permanent
cfloquet@u1:~$ firewall-cmd --reload
cfloquet@u1:~$ firewall-cmd --list-all
```

## Installing LAMP Stack and Testing Remote Access to CentOS Database Pool:
 - First we need to grab a package update and install apache2 before allowing it through our UFW. 
```
cfloquet@db01:~# sudo apt -y update
cfloquet@db01:~# sudo apt -y install apache2
cfloquet@db01:~# sudo ufw enable
cfloquet@db01:~# sudo ufw allow in "Apache Full"
cfloquet@db01:~# sudo ufw status
```
- Now we need to install PHP to allow for our wordpress website to work
```
cfloquet@db01:~# sudo apt -y install php libapache2-mod-php php-mysql
```
 - Lastly we need to make a minor chance to the mods-enabled file within apache2, by moving index.php to the front of the Directory Index.
```
cfloquet@db01:~# sudo nano /etc/apache2/mods-enabled/dir.conf
<IfModule mod_dir.c>
    DirectoryIndex index.php index.cgi index.pl index.xhtml index.htm
</IfModule>
cfloquet@db01:~# systemctl restart apache2
```
 - We should now be able to test our web server by viewing the Apache2 test page from a web browser. 
 - Since we will be using a remote database, we only need to install mysql-client on this box:
```
cfloquet@db01:~# sudo apt -y install mysql-client
```
 - Now we should be able to test the remote connection to the database using the credentials we assigned earlier. 
```
#    mysql -u *username* -p -h *virtualSharedIP*
cfloquet@web01:~$ mysql -u cfloquet -p -h 10.0.6.55
Welcome to the MariaDB monitor
MariaDB [(none)]>
```

## Installing Wordpress onto Ubuntu Web Servers:
 - Let's head over to our /tmp directory and grab the latest wordpress file. 
```
cfloquet@db01:~# cd /tmp && sudo wget https://wordpress.org/latest.tar.gz
```
 - Now we can copy over the downloaded wordpress file over to our html folder, and apply some permissions:
```
cfloquet@db01:~# cd /var/www/ && sudo tar -xvf /tmp/latest.tar.gz 
cfloquet@db01:/var/www$ rm -rf html/
cfloquet@db01:/var/www$ mv wordpress html
cfloquet@db01:/var/www$ sudo chown -R www-data:www-data html/
cfloquet@db01:/var/www$ sudo chmod -R 755 html/
```
 - Let's make a copy of the sample config that wordpress gives us and name it wp-config.php
 - This will be the file where we specify our credentials for our remote database. 
```
cfloquet@db01:/var/www$ cd html
cfloquet@db01:/var/www/html$ cp wp-config-sample.php wp-config.php
cfloquet@db01:/var/www/html$ nano wp-config.php
... 
/** The name of the database for WordPress */
define('DB_NAME', 'nameOfDatabase');
/** MySQL database username */
define('DB_USER', 'nameofRemoteWPuser');
/** MySQL database password */
define('DB_PASSWORD', 'password');
/** MySQL hostname */
define('DB_HOST', 'db_server_ip');
...
```
  - Now we should also make and set permissions for an uploads folder for our website content:
```
cfloquet@db01:/var/www/html$ mkdir wp-content/uploads
cfloquet@db01:/var/www/html$ chown -R www-data:www-data wp-content/uploads/
```
 - Lastly we need to create a file at /etc/apache2/sites-available/wordpress.conf to lay out where our folder and files for wordpress are stored. 
```
# in our example this path was /var/www/html
Alias /blog /path/to/wordpress
<Directory /path/to/wordpress>
    Options FollowSymLinks
    AllowOverride Limit Options FileInfo
    DirectoryIndex index.php
    Order allow,deny
    Allow from all
</Directory>
<Directory /path/to/wordpress/wp-content>
    Options FollowSymLinks
    Order allow,deny
    Allow from all
</Directory>
```
 - Our final step is editing the 000-default.conf file to switch the "DocumentRoot" to your wordpress folder
`cfloquet@db01:~# systemctl restart apache2`

 - You should now be able to reach your wordpress installation page, if not, then be sure your credentials for wp-config.php on your web server match up with your database user, and test remotely logging in again. 

## Setting up Automatic Replication on DB01 and DB02:
 - If one of our databases goes down or becomes corrupted, we want to have a failover that has all of the data that our primary has come online immediately. 
 - We can set this up with relative ease using MySQL replication, so lets start by configuring our /etc/my.cnf file on db01. Please remember that these commands are only shown being entered on one host, but should be reflected across as many hosts you would like to add to your redundant pool of databases. 
```
cfloquet@db01:~# sudo nano /etc/my.cnf
...
bind-address           = *reachableIPofDatabase*  # This should already be set as keepalive virtual IP
server-id              = 1   # This associates to the number of hosts you have in pool, db02 will be 2!
log_bin                = mysql-bin
...
cfloquet@db01:~# sudo systemctl restart mariadb
```
 - Now we need to go into our MySQL database and configure a replication user for our slave host:
```
cfloquet@db01:~# sudo mysql -u root -p
mysql> CREATE USER 'replicate'@'IP_ADDRESS_OF_SLAVE' IDENTIFIED BY 'strong_password';
# MySQL Replication only works for entire hosts, not specific databases, hence the *.*
mysql> GRANT REPLICATION SLAVE ON *.* TO 'replica'@'IP_ADDRESS_OF_SLAVE';
mysql> SHOW MASTER STATUS\G   # Make note of File and Position!
```
- Now that we have written down our file and position of the db to be replicated, we can configure our slave:
```
cfloquet@db02:~# sudo nano /etc/my.cnf
...
bind-address           = 0.0.0.0  # Since this is the backup, this will be switching around 
server-id              = 2   # This associates to the number of hosts you have in pool, db02 will be 2!
log_bin                = mysql-bin
...
cfloquet@db02:~# sudo systemctl restart mariadb
```
 - Next we need to add some extended configuration for the slave to connect to the master with:
```
cfloquet@db02:~# sudo -u root -p
mysql> STOP SLAVE;
mysql>CHANGE MASTER TO
-> MASTER_HOST='IP_OF_MASTER_HOST',
-> MASTER_USER='replicate',
-> MASTER_PASSWORD='strong_password',
-> MASTER_LOG_FILE='mysql-bin.000001', # This is the file we made note of earlier
-> MASTER_LOG_POS=1427; # Ensure this matches the value that we noted earlier!
mysql> START SLAVE;
mysql> FLUSH PRIVILEGES;
mysql> exit
cfloquet@db02:~# systemctl restart mariadb
```
 ### Testing Replication on DB01 (Master)
- Now that we have our replication setup, we can go into our master db and create a test database. 
 - This database should show up almost instantaneously after restarting the service

## Installing PhpMyAdmin on DB01 and DB02:
 - We installed PHP on our Web Server hosts for wordpress, but not on our databases, which we will do now. 
 - Since CentOS doesn't have PhpMyAdmin in it's default repository we will need to get access to the EPEL repository – the Extra Packages for Enterprise Linux.
 - The following commands will both add that repository and update our current system, which could take a while. Remember to reflect these commands across both systems. 
```
cfloquet@db01:~# sudo yum install -y epel-release yum-utils && yum -y update
cfloquet@db01:~# sudo yum install -y http://rpms.remirepo.net/enterprise/remi-release-7.rpm
```
 - Lets start by enabling the PHP 7.3 Remi repository: \
`cfloquet@db01:~# sudo yum-config-manager --enable remi-php73`
 - Now we can install all of the most common php modules, and test it with php-v:
```
cfloquet@db01:~# sudo yum install -y php php-common php-opcache php-mcrypt php-cli php-gd php-curl php-mysqlnd
cfloquet@db01:~# php -v
```
- Now that we have an updated PHP installed, we can move onto installing PhpMyAdmin and Apache. 
```
cfloquet@db01:~# sudo yum install -y httpd && sudo yum install -y phpmyadmin
cfloquet@db01:~# cd /var/www/html
cfloquet@db01:~# wget https://files.phpmyadmin.net/phpMyAdmin/4.9.4/phpMyAdmin-4.9.4-all-languages.zip
``` 
- Now that we have everything downloaded, lets extract the zip file and set allow apache access.
```
cfloquet@db01:~# unzip phpMyAdmin-4.9.4-all-languages.zip
cfloquet@db01:~# mv phpMyAdmin-4.9.4-all-languages phpmyadmin
cfloquet@db01:~# chown -R apache:apache /var/www/html/phpmyadmin
```
- Now lets go into /var/www/html/phpmyadmin and set our root password through the config file:
```
cfloquet@db01:~# cd /var/www/html/phpmyadmin
cfloquet@db01:~# mv config.sample.inc.php config.inc.php
cfloquet@db01:~# nano config.inc.php
...
$cfg['blowfish_secret'] = 'your-secure-password';
...
```
- Finally after setting your password and saving the file, import the tables for phpMyAdmin with the following command: \ 
`cfloquet@db01:~# mysql < sql/create_tables.sql -u root -p` 
 - Now we need to go to /etc/http/conf.d/ to edit the Apache virtual host config file:
```
cfloquet@db01:~# nano /etc/httpd/conf.d/phpmyadmin.conf
cfloquet@db01:~# systemctl restart httpd
```
 - Rather than printing the entire conf file here, I've [uploaded a sample of mine](https://github.com/net-330-cfloquet/SEC-440-Systems-Security/blob/main/phpMyAdmin.conf.txt) to the code section
 - After ensuring that your firewall is opened to allow for HTTP traffic, you should be greeted with the login screen where you can login as root using the password you set up earlier. 
 - You should now be able to access the PhpMyAdmin page at http://yourDBIP/phpmyadmin






