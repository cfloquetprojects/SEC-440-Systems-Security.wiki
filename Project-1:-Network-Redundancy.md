## Initial Config:
 - First I made sure to manually assign the proper static IP addresses using the lab network assignments:\
```
vyos@vyos:~$ configure
vyos@vyos# set system host-name vyos01
vyos@vyos# set interfaces ethernet eth0 description WAN
vyos@vyos# set interfaces ethernet eth1 description LAN
vyos@vyos# delete interfaces ethernet eth0 address dhcp
vyos@vyos# set interfaces ethernet eth0 address 10.0.17.X/24 
vyos@vyos# set interfaces ethernet eth1 address 10.0.5.X/24
```
- Then I added a static route to forward all new traffic to the proper gateway on the WAN, and saved the config:\
```
vyos@vyos# set protocols static route 0.0.0.0/24 next-hop 10.0.17.2
vyos@vyos# set system name-server 10.0.17.2
vyos@vyos# commit
vyos@vyos# save
```

## VRRP/Redundancy Config
 - We must configure high availability VRRP on each of our vyos boxes to ensure the continued availability of our vyos gateways, and I started doing that by first configuring the 'hello-source-address' as well as interface fields. 
```
vyos@vyos# set high-availability vrrp group public hello-source-address '10.0.17.X'
vyos@vyos# set high-availability vrrp group public interface 'eth0'
vyos@vyos# set high-availability vrrp group public peer-address '10.0.17.X'
vyos@vyos# set high-availability vrrp group public no-preempt
```
- I then had to define the 'priority' of the gateway as well as the virtual address and virtual router ID number. 
```
vyos@vyos# set high-availability vrrp group public priority '200'
vyos@vyos# set high-availability vrrp group public virtual-address '10.0.17.77'
vyos@vyos# set high-availability vrrp group public vrid '157'
vyos@vyos# commit
vyos@vyos# save
```
 - I then repeated those commands by copying them into an SSH terminal for vyos02, while changing the associated IP addresses, and reducing the priority from 200 down to 100. After configuring, commiting, and saving, I was able to test the master/backup relationship with the following:
```
vyos@vyos01:~$ show vrrp
Name      Interface    VRID    State    Last Transition
--------  -----------  ------  -------  -----------------
wangroup7 eth0         157     MASTER   7s
```