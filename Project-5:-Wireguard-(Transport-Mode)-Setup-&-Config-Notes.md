## Wireguard Prerequisite Installation:
 - Prerequisites:\ 
 -> Wireguard Installed
 -> Apache, php7+, php-ssh2, HTTPS connection to the VPN server.  
 -> Wireguard-Manager has its own dependencies (jq, qrencode)   
 -> PHP Sqlite Module and Sqlite if you use OTP

### Installing Wireguard on Remote Linux Server and Client Host:
 - First we need to make sure we have a publicly available IP address for the system we plan on connecting to, and I added in my personal public SSH key to help authenticate me in the future, though this isn't required. 
 - Once we have a publicly available server networked, we can grab an update as well as wireguard:
```
charles_floquet@sec440wg:~$ apt -y update
charles_floquet@sec440wg:~$ apt -y upgrade
charles_floquet@sec440wg:~$ apt-get -y install wireguard-dkms
```
 - 

### Installing Apache and PHP:
 - We will begin by installing the requisite software, which starts with updating packages and getting apache2:
```
charles_floquet@sec440wg:~$ apt-get -y install apache2
charles_floquet@sec440wg:~$ systemctl enable apache2
charles_floquet@sec440wg:~$ systemctl start apache2
```
