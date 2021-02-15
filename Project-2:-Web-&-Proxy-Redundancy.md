## Vyos Router Config:
 - For Project 1 last week I had written and implemented default-deny firewall rules, which for the purpose of this lab I'm going to disable to allow for free flowing connectivity. I did this by simply enabling default-action accept for both firewalls, shown below (I repeated all of the following commands within this section on vyos2 immediately after testing on vyos01). \
`vyos@vyos01# set firewall name LAN-to-WAN default-action accept`\
`vyos@vyos01# set firewall name WAN-to-LAN default-action accept`
 - I also needed to create a new zone and new firewalls for the new OPT network, for now we will keep them as default accept. We then need to assign the firewall to the correct zones using zone-policy:
```
vyos@vyos01# set zone-policy zone OPT interface eth2
# Obviously setting a default accept policy is never a good idea for any firewall, 
# especially one with a WAN interface, but Professor Paden said in class that 
# firewalls can take a backseat until later this semester. 
vyos@vyos01# set firewall name OPT-to-WAN default-action accept
vyos@vyos01# set firewall name WAN-to-OPT default-action accept
vyos@vyos01# set zone-policy zone WAN from OPT firewall name OPT-to-WAN 
vyos@vyos01# set zone-policy zone OPT from WAN firewall name WAN-to-OPT
```
- We also need to create the new firewall for between the OPT and LAN networks, which will also for now be set to default accept. 
```
vyos@vyos01# set firewall name LAN-to-OPT default-action accept
vyos@vyos01# set firewall name OPT-to-LAN default-action accept
vyos@vyos01# set zone-policy zone LAN from OPT firewall name OPT-to-LAN 
vyos@vyos01# set zone-policy zone OPT from LAN firewall name LAN-to-OPT
```
- I then setup source nat rules for the new 10.0.6.0/24 subnet using the following commands:
```
vyos@vyos# set nat source rule 30 description "NAT from OPT to WAN"
vyos@vyos# set nat source rule 30 outbound-interface eth0
vyos@vyos# set nat source rule 30 source address 10.0.6.0/24
vyos@vyos# set nat source rule 30 translation address masquerade
# We will repeat the NAT between OPT and LAN networks. 
vyos@vyos# set nat source rule 30 description "NAT from OPT to LAN"
vyos@vyos# set nat source rule 30 outbound-interface eth1
vyos@vyos# set nat source rule 30 source address 10.0.6.0/24
vyos@vyos# set nat source rule 30 translation address masquerade
```

## NetPlan Static IP Configuration:
_Import Note: Always be sure to use spaces to indent in .yaml files, rather than tabs!_
 - On Ubuntu CLI hosts the .yaml file used for networking config is found at /etc/netplan
```
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160: (or other local interface):
     dhcp4: no
     addresses: [*insert static IP here*/CIDR]
     gateway4: *insert IPv4 gateway address*
     nameservers:
       addresses: [1.1.1.1,8.8.8.8]
```
- After saving the file, to enact it just run the following command:\
`sudo netplan apply`

## Generating SSL/TLS Certs for HAProxy:
 - HAProxy comes prebaked in Ubuntu 20.04, but we will still need to install and configure it. Before I did that, I generated the .key, .csr, .crt, and .pem files needed for a secure connection on ha01 and ha02:
```
champuser@ubuntu:/etc/ssl/certs# sudo openssl genrsa -out /etc/ssl/certs/haproxy.key 2048
champuser@ubuntu:/etc/ssl/certs# sudo openssl req -new -key /etc/ssl/certs/haproxy.key -out /etc/ssl/certs/haproxy.csr
```
- You will need to ensure the values below are copied consistently across all devices, and unique to yourself:
```
> Country Name (2 letter code) [AU]:US
> State or Province Name (full name) [Some-State]:VT 
> Locality Name (eg, city) []:Burlington
> Organization Name (eg, company) []:Champlain
> Organizational Unit Name (eg, section) []:SEC440
> Common Name (e.g. server FQDN or YOUR name) []:cfloquet
> Email Address []:
> Please enter the following 'extra' attributes to be sent with your certificate request
> A challenge password []:413Norton
> An optional company name []:
```
 - Finally we need to create a .crt file from both our generated .key as well as .csr files, and write that into a .pem file we can use for haproxy. 
```
champuser@ubuntu:/etc/ssl/certs# sudo openssl x509 -req -days 365 -in /etc/ssl/certs/haproxy.csr \
                    -signkey /etc/ssl/certs/haproxy.key \
                    -out /etc/ssl/certs/haproxy.crt 
champuser@ubuntu:/etc/ssl/certs# sudo cat /etc/ssl/certs/haproxy.crt /etc/ssl/certs/haproxy.key \
           | sudo tee /etc/ssl/certs/haproxy.pem
```
 - I then copied the haproxy.pem file from the first load balancing box to the second using scp:\
`champuser@ha1:~# sudo scp /etc/certs/haproxy.pem champuser@10.0.5.6:/home/champuser`

## Installing HAProxy on HA1 & HA2:
 - First we need to add some of the most updated repos for HA proxy using the following, keep in mind that while the hostname in the commands reflects ha01, all commands entered should be entered across both load balancing systems!
```
champuser@ubuntu:~# sudo apt-get install software-properties-common
champuser@ubuntu:~# sudo add-apt-repository ppa:vbernat/haproxy-2.1 --yes
## Now lets grab an update for our recently added repos
champuser@ubuntu:~# sudo apt update
```
 - Now to begin the installation of HAProxy on Ubuntu Linux, we can check if it's already installed with the following command: 
```
champuser@ubuntu:~# apt-cache policy haproxy
# The above command should return info about HA Proxy, but also a line saying "Installed: None"
champuser@ubuntu:~# sudo apt install haproxy -y
# to check the version of haproxy installed, issue the following command:
champuser@ubuntu:~# haproxy -v
```
 - Now that HAProxy is installed, we need to configure the /etc/haproxy/haproxy.cfg file. Let's make a backup copy of this file to revert back to incase something goes bad with our version: \
`champuser@ubuntu:~# cp /etc/haproxy/haproxy.cfg{,.backup}`
 - We will mainly adding three sections to the haproxy.cfg file, each serving a different purpose:\
`frontend`: When using a reverse proxy to hide servers, this section defines the IP's and ports that clients will be connecting to. \
`backend`: This section defines the server (or servers) that will be fielding the requests made to the proxy server. \
`listen`: Sort of a combination of frontend and backend, and allows us to store stats about how the proxy server is running that we can use later to see if it's working properly. 
 - Now for the actual config of the haproxy.cfg file, each section that requires change has been surrounded in asterixis **:
```
global
	log /dev/log	local0
	log /dev/log	local1 notice
	chroot /var/lib/haproxy
	stats socket /run/haproxy/admin.sock mode 660 level admin expose-fd listeners
	stats timeout 30s
	user haproxy
	group haproxy
	daemon

	ca-base /etc/ssl/certs
	crt-base /etc/ssl/private

        ssl-default-bind-ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384
        ssl-default-bind-ciphersuites TLS_AES_128_GCM_SHA256:TLS_AES_256_GCM_SHA384:TLS_CHACHA20_POLY1305_SHA256
        ssl-default-bind-options ssl-min-ver TLSv1.2 no-tls-tickets
        **tune.ssl.default-dh-param 2048**

defaults
	log	global
	mode	http
	option	httplog
	option	dontlognull
        timeout connect 5000
        timeout client  50000
        timeout server  50000
	errorfile 400 /etc/haproxy/errors/400.http
	errorfile 403 /etc/haproxy/errors/403.http
	errorfile 408 /etc/haproxy/errors/408.http
	errorfile 500 /etc/haproxy/errors/500.http
	errorfile 502 /etc/haproxy/errors/502.http
	errorfile 503 /etc/haproxy/errors/503.http
	errorfile 504 /etc/haproxy/errors/504.http
**frontend nameOfFrontEnd**
        **bind ip_address_of_proxy_server:port_to_forward ssl crt /path/to/.pem/file**
        **bind ip_address_of_proxy_server:port_to_forward** # This was used to forward HTTP
        **default_backend nameOfBackend**
        **option forwardfor**
**backend nameOfBackend**
        **balance roundrobin**
        **server  hostnameOfServer1   ip_of_server1:port check**
        **server  hostnameOfServer2   ip_of_server2:port check**
**listen stats**
        **bind ip_address_of_proxy_server:port_to_forward ssl crt /path/to/.pem/file**
        **stats enable                    # enable statistics reports  **
        **stats hide-version              # Hide the version of HAProxy**
        **stats refresh 30s               # HAProxy refresh time**
        **stats show-node                 # Shows the hostname of the node**
        **stats auth haadmin:C0mpl3xP@ssw0rd!     # Enforce Basic authentication for Stats page**
        **stats uri /stats                # Statistics URL**
```
 - It's important to remember that the IP addresses following the bind above should be the shared virtual IP in a load balancing situation, which is what this lab aims to provide. 
 - After configuring and saving the haproxy.cfg file, we can verify there's no errors with the following: \ 
`champuser@ubuntu:~# haproxy -f /etc/haproxy/haproxy.cfg -c -V`
 - This should return that the `Configuration file is valid`, if not just correct the errors it spits out. \
 - Finally lets start and see the status of the haproxy service, and finally allow the necessary ports through our host's ufw firewall:
```
champuser@ubuntu:~# sudo systemctl start haproxy
champuser@ubuntu:~# sudo systemctl status haproxy
champuser@ubuntu:~# ufw allow 443
champuser@ubuntu:~# ufw allow 8443
champuser@ubuntu:~# ufw allow 80
champuser@ubuntu:~# ufw enable
champuser@ubuntu:~# ufw status
```
## Adding KeepAliveD to HAProxy Servers for Redundancy:
 - ![Helpful Image Displaying VRRP for Web Servers](https://tecadmin.net/wp-content/uploads/2013/03/keepalived-vrrp-network.png)
 - I found the image above very helpful in terms of displaying what we are actually trying to do, which is provide high availability using a pool of proxy servers to a pool of web servers. 
 - I've already gone over the process for setting up static IPs in Ubuntu using Netplan, so this is assuming you've got a working internet connection for your Ubuntu box. 
 - First lets make sure we've got all the latest packages to configure KeepAliveD: \ 
`champuser@ha1:~# sudo apt-get update`
 - Now for the actual installation of keepalived: \
`champuser@ha1:~# sudo apt-get keepalived`
 - Now we will need to write/configure a .conf file for keepalived within /etc/keepalived. A quick note is that my .conf file did not appear even after several installs, so I just wrote out the following and then copied this from ha1 to ha2 with minor adjustments: \ 
`champuser@ha1:~# vi /etc/keepalived/keepalived.conf`
```
global_defs {
   smtp_server localhost
   smtp_connect_timeout 30
}

vrrp_instance VI_1 {
    # define whether this is the MASTER or SLAVE server within the config 
    state MASTER
    #define the name of the interface to add a virtual IP to
    interface ens160
    virtual_router_id 101
    # as long as priority is higher than peer partner, this will be master
    # in my case I chose 200 as the MASTER and 100 as the SLAVE
    priority 101
    advert_int 1
    authentication {
        auth_type PASS
        auth_pass passwordForAuthentication
    }
    virtual_ipaddress {
        XX.XX.XX.XX 
    }
}
```
 - Finally we can start the keepalived service, and see it communicate with the MASTER/BACKUP peer:
```
champuser@ha1:~# systemctl enable keepalived
champuser@ha1:~# systemctl start keepalived
champuser@ha1:~# systemctl status keepalived
```
## Vyos Adjusting Port Forwarding to Load Balancers:
 - Since our current config points HTTP requests to 10.0.5.100 for web requests, we need to change this to the redundant IP shared by out two load balancing servers (commands were entered to both firewalls):\
`vyos@vyos# set nat destination rule 10 translation address 10.0.6.10`
 - I also added new port forwarding rules to account for HTTPS traffic that may be requested:
```
vyos@vyos# set nat destination rule 15 description "HTTPS port forwarding to LB"
vyos@vyos# set nat destination rule 15 destination port 443
vyos@vyos# set nat destination rule 15 protocol tcp
vyos@vyos# set nat destination rule 15 translation address 10.0.6.10
```

## Config Web01 and Web02 to field HTTPS requests: 
 - While the hostname is web02, I repeated these commands on web01 as well.
 - First things first, after networking our Web02 box and disabling root login, we need to install Apache:
```
[champuser@web02]# sudo yum -y install httpd
[champuser@web02]# sudo systemctl start httpd
[champuser@web02]# sudo systemctl status httpd
[champuser@web02]# sudo systemctl enable httpd
```
- We will need to add firewall rules to allow for HTTP and HTTPS traffic:
```
[champuser@web02]# sudo firewall-cmd --add-service=http --permanent
[champuser@web02]# sudo firewall-cmd --add-service=https --permanent
[champuser@web02]# sudo firewall-cmd --reload
[champuser@web02]# sudo firewall-cmd --list-all
```
