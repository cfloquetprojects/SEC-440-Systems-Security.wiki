## NetPlan Static IP Configuration:
_Import Note: Always be sure to use spaces to indent in netplan, rather than tabs!_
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