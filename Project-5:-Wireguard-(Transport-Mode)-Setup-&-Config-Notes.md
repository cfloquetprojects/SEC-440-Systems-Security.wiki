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
PrivateKey = private_key_of_wg_server
Address = internal_wg_server_ip (ex: 10.20.10.1/24)
ListenPort = 51263 (must be allowed through firewalls)

[Peer]
PublicKey = public_key_of_peer
PreSharedKey = preshared_key
AllowedIPs = ip_of_VPN_client/32
...
root@sec440wg:/etc/wireguard# cat wg0.conf
```
 - The only ports you need to open on the firewall are the port you specified for listening, and DNS.
```
[root@wg01 ~]# firewall-cmd --add-port=51263/udp --permanent
[root@wg01 ~]# firewall-cmd --add-port=53/udp --permanent
[root@wg01 ~]# firewall-cmd --add-port=53/tcp --permanent
[root@wg01 ~]# firewall-cmd --reload
```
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
# client config
[Interface]
PrivateKey = client_private_key
Address = ip_of_client_within_target_subnet/24
DNS = 8.8.8.8
ListenPort = 4826
MTU = 1280

[Peer]
AllowedIPs = 0.0.0.0/0,::/0
Endpoint = _public_ip_of_target_vpn_server
PersistentKeepalive = 25
PresharedKey = pre_shared_key
PublicKey = server_pubic_key

...
cfloquet@wgclient:/etc/wireguard# sudo wg-quick up wg0
```
 - You should now be able to connect to your target wireguard server and ping the gateway interface. 

## Configure Routing, Tunneling, and NAT for WireGuard:
 - First we need to set the wireguard server to be able to route traffic. 
```
root@wireguard:~# cat /proc/sys/net/ipv4/ip_forward
0
# If the returned result is 1, skip the next step, where we make it permanent
root@wireguard:~# echo "net.ipv4.ip_forward = 1" > /etc/sysctl.conf
root@wireguard:~# sysctl -w net.ipv4.ip_forward=1
root@wireguard:~# cat /proc/sys/net/ipv4/ip_forward
1
```
 - Now we can add two lines to our existing wg0.conf file, PostUp and PostDown:
```
root@wireguard:~# nano /etc/wireguard/wg0.conf
<...>
[Interface]
PrivateKey = private_key_of_wg_server
Address = internal_wg_server_ip (ex: 10.20.10.1/24)
ListenPort = 51263 (must be allowed through firewalls)

PostUp = iptables -A FORWARD -i wg0 -j ACCEPT; iptables -t nat -A POSTROUTING -o <name_of_interface> -j MASQUERADE; iptables -A INPUT -s <vpn_network/CIDR> -p udp -m udp --dport 53 -m conntrack --ctstate NEW -j ACCEPT
PostDown = iptables -D FORWARD -i wg0 -j ACCEPT; iptables -t nat -D POSTROUTING -o <name_of_interface> -j MASQUERADE; iptables -D INPUT -s <vpn_network/CIDR> -p udp -m udp --dport 53 -m conntrack --ctstate NEW -j ACCEPT

[Peer]
PublicKey = public_key_of_peer
PreSharedKey = preshared_key
AllowedIPs = ip_of_VPN_client/32
<...>
root@wireguard:~#
```

### Client Config for Split/Full Tunnel
 - Now we are able to configure the client to forward all traffic, or just traffic destined for the remote LAN. 
```
[Peer]
PublicKey = public_key_of_wireguard_server
PreSharedKey = preshared_key
AllowedIps = desired_network_ID/CIDR, 0.0.0.0/0 # use this if you want all VPN traffic (full-tunnel)
EndPoint =  public_ip_of_vpn_server:port
```

