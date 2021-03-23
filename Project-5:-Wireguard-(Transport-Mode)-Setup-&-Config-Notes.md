## Wireguard Prerequisite Installation:
 - Prerequisites:\
 -> Apache, php7+, php-ssh2, HTTPS connection to the VPN server.  
 -> Wireguard-Manager has its own dependencies (jq, qrencode)   
 -> PHP Sqlite Module and Sqlite if you use OTP

### Installing Apache and PHP:
 - We will begin by installing the requisite software, which starts with updating packages and getting apache2:
```
charles_floquet@sec440wg:~$ apt -y update
charles_floquet@sec440wg:~$ apt-get -y install apache2
charles_floquet@sec440wg:~$ systemctl enable apache2
charles_floquet@sec440wg:~$ systemctl start apache2
```
