## Initial Config:
 - First I made sure to manually assign the proper static IP addresses using the lab network assignments:\
```
vyos@vyos:~$ configure
vyos@vyos# set system host-name vyos01
vyos@vyos# set interfaces ethernet eth0 description WAN
vyos@vyos# set interfaces ethernet eth1 description LAN
vyos@vyos# delete interfaces ethernet eth0 address dhcp
vyos@vyos# set interfaces ethernet eth0 address 10.0.17.146/24 
vyos@vyos# set interfaces ethernet eth1 address 172.16.50.2/29
```
- Then I added a static route to forward all new traffic to the proper gateway on the WAN, and saved the config:\
```
vyos@vyos# set protocols static route 0.0.0.0/24 next-hop 10.0.17.2
vyos@vyos# set system name-server 10.0.17.2
vyos@vyos# commit
vyos@vyos# save
```

## VRRP/Redundancy Config

