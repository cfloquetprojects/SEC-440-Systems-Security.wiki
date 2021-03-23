## Wireguard Prerequisite Installation:
 - Prerequisites:\ 
 -> Wireguard Installed
 -> Apache, php7+, php-ssh2, HTTPS connection to the VPN server.  
 -> Wireguard-Manager has its own dependencies (jq, qrencode)   
 -> PHP Sqlite Module and Sqlite if you use OTP

### Installing Wireguard on Remote Linux Server:
 - First we need to make sure we have a publicly available IP address for the system we plan on connecting to, and I added in my personal public SSH key to help authenticate me in the future, though this isn't required. 
 - Once we have a publicly available server networked, we can grab an update as well as Wireguard:
```
charles_floquet@sec440wg:~$ apt -y update
charles_floquet@sec440wg:~$ apt -y upgrade
charles_floquet@sec440wg:~$ apt-get -y install wireguard-dkms
# We are able to verify a successful installation by running the following:
charles_floquet@sec440wg:~$ dpkg -l | grep wireguard
```
 - The default installation directory is located at `/etc/wireguard`, which we will navigate into to create the public/private key pair that is needed for this wireguard server. 
```
root@sec440wg:~# cd /etc/wireguard
root@sec440wg:/etc/wireguard# wg genkey > privkey
# this will set our private key to read only for everyone, eliminating tampering
root@sec440wg:/etc/wireguard# chmod 400 privkey
# now we need to create a public key using our generated private key
root@sec440wg:/etc/wireguard# wg pubkey < privkey > pubkey
root@sec440wg:/etc/wireguard# cat pubkey
```
 - Now that we have our key pair, we can create the config file for Wireguard:
```
root@sec440wg:/etc/wireguard# vi wg0.conf
...
[Interface]
Address = lan_ip_of_wireguard_server/CIDR
ListenPort = insert_ephemeral_port (12000)
PrivateKey = insert_generated_private_key
...
root@sec440wg:/etc/wireguard# cat wg0.conf
```
 - The only port you need to open on the firewall is the port you specified for listening. 
 - Now lets move over to our Wireguard client (Linux) to begin the client setup before returning to the server. 

### Wireguard Client Installation & Config (Ubuntu Linux):
 - Similarly to the server, lets start by updating our host packages before installing Wireguard:
```
cfloquet@wgclient:~$ sudo apt -y update
cfloquet@wgclient:~$ sudo apt -y upgrade
cfloquet@wgclient:~$ sudo apt-get -y install wireguard
# We are able to verify a successful installation by running the following:
cfloquet@wgclient:~$ sudo dpkg -l | grep wireguard
```
 - Next let's navigate into Wireguards installation directory and generate a key pair for authentication:
```
root@wgclient:~# cd /etc/wireguard
# Generate public and private keys with one command using piping
root@wgclient:/etc/wireguard# wg genkey | tee privatekey | wg pubkey > publickey
root@wgclient:/etc/wireguard# nano wg0.conf
...
[Interface]
PrivateKey = CLIENT_PRIVATE_KEY
Address = SERVER_PUBLIC_IP
SaveConfig = true
ListenPort = LISTENING PORT (above 1024, ex. 51820)
DNS = 8.8.8.8,1.1.1.1

[Peer]
PublicKey = CLIENT_PUBLIC_KEY
AllowedIPs = CLIENT_IP/24
PreSharedKey = XXYY
...

root@wgclient:/etc/wireguard#

### Installing Apache and PHP:
 - We will begin by installing the requisite software, which starts with updating packages and getting apache2:
```
charles_floquet@sec440wg:~$ apt-get -y install apache2
charles_floquet@sec440wg:~$ systemctl enable apache2
charles_floquet@sec440wg:~$ systemctl start apache2
```
