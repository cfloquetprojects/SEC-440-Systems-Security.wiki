## Requisites:
 - This guide assumes that we have already networked all of the Ubuntu Host VM's using netplan. 

## Setting Up Load Balancing (w/ KeepAlived) on Ubuntu Hosts 1-3:
- We will be sharing one virtual IP between 3 databases to provide maximum uptime and redundancy, the way that my network is setup, these hosts will sit on the 10.0.6.0/24 (OPT) zone and use 10.0.6.55 as the virtual IP. 
- Keep in mind that this guide will reflect each command being entered on "u1", but that each should be echoed across as many systems as you are planning to include on this server pool.
- First let's get an updated package list and then install keepalived on each host. 
```
cfloquet@u1:~$ sudo apt-get update
cfloquet@u1:~$ sudo apt-get install keepalived
```