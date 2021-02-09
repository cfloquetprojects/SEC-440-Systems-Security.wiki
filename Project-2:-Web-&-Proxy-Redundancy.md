## Vyos Router Config:
 - For Project 1 last week I had written and implemented default-deny firewall rules, which for the purpose of this lab I'm going to disable to allow for free flowing connectivity. I did this by simply enabling default-action accept for both firewalls, shown below (I repeated those commands on vyos2). \
`vyos@vyos01# set firewall name LAN-to-WAN default-action accept`\
`vyos@vyos01# set firewall name WAN-to-LAN default-action accept`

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

## 