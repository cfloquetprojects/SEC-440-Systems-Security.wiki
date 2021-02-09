## NetPlan Static IP Configuration:
_Import Note: Always be sure to use spaces to indent in netplan, rather than tabs!_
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

## 