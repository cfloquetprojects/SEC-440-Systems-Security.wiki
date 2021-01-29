## Initial Config:
 - First I made sure to manually assign the proper static IP addresses using the lab network assignments:
```
vyos@vyos:~$ configure
vyos@vyos# set system host-name vyos01
vyos@vyos# set interfaces ethernet eth0 description WAN
vyos@vyos# set interfaces ethernet eth1 description LAN
vyos@vyos# delete interfaces ethernet eth0 address dhcp
vyos@vyos# set interfaces ethernet eth0 address 10.0.17.X/24 
vyos@vyos# set interfaces ethernet eth1 address 10.0.5.X/24
```
- Then I added a static route to forward all new traffic to the proper gateway on the WAN, and saved the config:
```
vyos@vyos# set protocols static route 0.0.0.0/24 next-hop 10.0.17.2
vyos@vyos# set system name-server 10.0.17.2
vyos@vyos# commit
vyos@vyos# save
```

## VRRP High-Availability Config
### Syntax: 
- set high-availability vrrp group *insert custom group name of routers*:
> * hello-source-address - Use Unicast communication to establish VRRP between two routers, insert your interface IP. 
> *  peer-address - The target address you want to establish VRRP with.

 - We must configure high availability VRRP on each of our vyos boxes to ensure the continued availability of our vyos gateways, and I started doing that by first configuring the 'hello-source-address' as well as interface fields. 
```
vyos@vyos01# set high-availability vrrp group wangroup7 hello-source-address '10.0.17.17'
vyos@vyos01# set high-availability vrrp group wangroup7 interface 'eth0'
vyos@vyos01# set high-availability vrrp group wangroup7 peer-address '10.0.17.57'
vyos@vyos01# set high-availability vrrp group wangroup7 no-preempt
```
- I made similar configurations for internal gateway failover using the commands below, and made sure to create a new 'intgroup7' group to define the peers in. 
```
vyos@vyos01# set high-availability vrrp group intgroup7 hello-source-address '10.0.5.2'
vyos@vyos01# set high-availability vrrp group intgroup7 interface 'eth1'
vyos@vyos01# set high-availability vrrp group intgroup7 peer-address '10.0.5.3'
vyos@vyos01# set high-availability vrrp group intgroup7 no-preempt
```
- I then had to define the 'priority' of the gateway as well as the virtual address and virtual router ID number. 
```
vyos@vyos01# set high-availability vrrp group wangroup7 priority '200'
vyos@vyos01# set high-availability vrrp group wangroup7 virtual-address '10.0.17.77/24'
vyos@vyos01# set high-availability vrrp group wangroup7 vrid '157'
```
- I repeated those commands in vyos02 to establish internal VRRP 
```
vyos@vyos01# set high-availability vrrp group intgroup7 priority '200'
vyos@vyos01# set high-availability vrrp group intgroup7 virtual-address '10.0.5.1/24'
# I documented changing the VRID for the internal networks within my submission, 
# and made sure it was out of the range of the ones used by fellow students for this assignment. 
vyos@vyos01# set high-availability vrrp group intgroup7 vrid '15'
vyos@vyos01# commit
vyos@vyos01# save
```
 - I then repeated those commands by copying them into an SSH terminal for vyos02, while changing the associated IP addresses, and reducing the priority from 200 down to 100. After configuring, commiting, and saving, I was able to test the master/backup relationship with the following:
```
vyos@vyos01:~$ show vrrp
Name      Interface    VRID    State    Last Transition
--------  -----------  ------  -------  -----------------
intgroup7 eth1         15      MASTER   7s
wangroup7 eth0         157     MASTER   7s

vyos@vyos02:~$ show vrrp
Name      Interface    VRID    State    Last Transition
--------  -----------  ------  -------  -----------------
intgroup7 eth1         15      BACKUP   49s
wangroup7 eth0         157     BACKUP   49s
```

## Establish Firewall Zones and Rules
 - I then began working on establishing firewall zones on both routers, and creating default drop policies for the firewall I placed between the two LAN/WAN zones I created. 
```
vyos@vyos01# set zone-policy zone WAN interface eth0
vyos@vyos01# set zone-policy zone LAN interface eth1
vyos@vyos01# set firewall name WAN-to-LAN default-action drop
vyos@vyos01# set firewall name LAN-to-WAN default-action drop
```
- I then began allowing traffic by creating an action accept from LAN-to-WAN for all traffic, as well as rules allowing for ICMP, SSH, and HTTP traffic to sent to and from web01 at 10.0.5.100. 
```
vyos@vyos01# set firewall name LAN-to-WAN rule 1 action accept
vyos@vyos01# set firewall name WAN-to-LAN rule 1 action accept
vyos@vyos01# set firewall name WAN-to-LAN rule 1 state established enable
vyos@vyos01# set firewall name WAN-to-LAN rule 10 action accept
vyos@vyos01# set firewall name WAN-to-LAN rule 10 destination address 10.0.5.100
vyos@vyos01# set firewall name WAN-to-LAN rule 10 destination port 80
vyos@vyos01# set firewall name WAN-to-LAN rule 10 protocol tcp
vyos@vyos01# set firewall name WAN-to-LAN rule 20 action accept
vyos@vyos01# set firewall name WAN-to-LAN rule 20 destination address 10.0.5.100
vyos@vyos01# set firewall name WAN-to-LAN rule 20 destination port 22
vyos@vyos01# set firewall name WAN-to-LAN rule 20 protocol tcp
vyos@vyos01# set firewall name WAN-to-LAN rule 30 action accept
vyos@vyos01# set firewall name WAN-to-LAN rule 30 destination address 10.0.5.6
vyos@vyos01# set firewall name WAN-to-LAN rule 30 protocol ICMP
vyos@vyos01# set zone-policy zone WAN from LAN firewall name LAN-to-WAN 
vyos@vyos01# set zone-policy zone LAN from WAN firewall name WAN-to-LAN
```
 - I was able to quickly deploy these rules by copying them from a doc on the ubuntu box into an SSH terminal for vyos02. I then moved onto writing some NAT source/destination rules to allow for traffic flow and also port forwarding using the following commands:
```
vyos@vyos01# set nat destination rule 10 description "HTTP Port Forwarding for WEB01"
vyos@vyos01# set nat destination rule 10 destination port 80
vyos@vyos01# set nat destination rule 10 inbound-interface eth0
vyos@vyos01# set nat destination rule 10 protocol tcp
vyos@vyos01# set nat destination rule 10 translation address 10.0.5.100
# Now we will repeat a similar set of commands to allow for SSH port forwarding
vyos@vyos01# set nat destination rule 20 description "SSH Port Forwarding for WEB01"
vyos@vyos01# set nat destination rule 20 destination port 22
vyos@vyos01# set nat destination rule 20 inbound-interface eth0
vyos@vyos01# set nat destination rule 20 protocol tcp
vyos@vyos01# set nat destination rule 20 translation address 10.0.5.100
```
- Now we define the source NAT, allowing traffic flow between the two networks. 
```
vyos@vyos01# set nat source rule 10 description "NAT from LAN to WAN"
vyos@vyos01# set nat source rule 10 outbound-interface eth0
vyos@vyos01# set nat source rule 10 source address 10.0.5.0/24
vyos@vyos01# set nat source rule 10 translation address masquerade
vyos@vyos01# set nat source rule 20 description "NAT from WAN to LAN"
vyos@vyos01# set nat source rule 20 outbound-interface eth1
vyos@vyos01# set nat source rule 20 source address 10.0.17.0/24
vyos@vyos01# set nat source rule 20 translation address masquerade
```

## Installing/Configuring Web Server:
 - First thing I did was edit the /etc/ssh/sshd_config file to disallow root login on SSH, given that we are allowing SSH logins through our firewall from the WAN. I then added the elevated user 'cfloquet' to use when accessing via SSH.  
 - After setting a static IP address of 10.0.5.100, I enabled and adjusted firewalld to allow for the http/s service as well as the ssh service (which was already allowed). 
```
[cfloquet@web01-cfloquet ~]$ sudo firewall-cmd --add-port=80/tcp --permanent
[cfloquet@web01-cfloquet ~]$ sudo firewall-cmd --add-port=443/tcp --permanent
[cfloquet@web01-cfloquet ~]$ sudo firewall-cmd --reload
[cfloquet@web01-cfloquet ~]$ sudo firewall-cmd --list-all
```
 - I then moved on to installing apache web server, to use as the web server for web01. The final line replaces the default test web page with a custom one with a hostname unique to our server. 
```
[cfloquet@web01-cfloquet ~]$ yum -y install httpd
[cfloquet@web01-cfloquet ~]$ systemctl enable httpd
[cfloquet@web01-cfloquet ~]$ systemctl start httpd
[cfloquet@web01-cfloquet ~]$ systemctl status httpd
[cfloquet@web01-cfloquet ~]$ cat "web01-cfloquet" >> /var/www/html/index.html
```
 - I was able to test connection of xubuntu-wan to web01 via SSH and HTTP by executing the following commands on xubuntu-wan:
```
# We have not configured MFA yet, but we should be able to login with a user account. 
champuser@xubuntu:~$ ssh cfloquet@10.0.5.100
#check return of primary gateway IP
champuser@xubuntu:~$ curl 10.0.17.17
#check return of virtual redundant IP
champuser@xubuntu:~$ curl 10.0.17.77
# This should show that the MAC of our virtual IP (10.0.17.77) matches that of our P1 server (10.0.17.17)
champuser@xubuntu:~$ arp -a
```
## MFA SSH on Web01
 - Adding MFA to SSH on CentOS isn't as hard as I expected, and began with me installing the google-authenticator package. 
```
[cfloquet@web01-cfloquet ~]$ sudo yum -y install google-authenticator
[cfloquet@web01-cfloquet ~]$ google-authenticator
```
 - I was then able to scan a QR code allowing me to add that account to my Google Auth app on my phone. I answered 'y' to all security related options, which after reading mostly prevented against MITM attacks by enabling more security features. 
 - I then had to add the following line to the bottom of the /etc/pam.d/sshd file on the web01-cfloquet host. \
`auth required pam_google_authenticator.so`
 - Next I went into /etc/ssh/sshd_config and uncommented "ChallengeResponseAuthentication yes". Also this is an excellent opportunity to prevent root logins as well if you haven't done so already. 
 - Finally I restarted the sshd service, and tested the SSH login from xubuntu-WAN where I was prompted for both my password and my two factor code. 
