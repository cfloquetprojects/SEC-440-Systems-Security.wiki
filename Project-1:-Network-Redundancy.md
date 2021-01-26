## Initial Config:
 - First I made sure to manually assign the proper static IP addresses using the lab network assignments:
```
vyos@vyos:~$ configure
vyos@vyos#
vyos@vyos#
vyos@vyos#
vyos@vyos#
set system host-name fw1-cfloquet
set interfaces ethernet eth0 description SEC350-WAN
set interfaces ethernet eth1 description CFLOQUET-DMZ
set interfaces ethernet eth2 description CFLOQUET-LAN
Delete interfaces ethernet eth0 address dhcp
Set interfaces ethernet eth0 address 10.0.17.146/24 
Set interfaces ethernet eth1 address 172.16.50.2/29
Set interfaces ethernet eth2 address 172.16.150.2/24
Set system gateway-address 10.0.17.2
Set system name-server 10.0.17.2
commit
save
exit
```
