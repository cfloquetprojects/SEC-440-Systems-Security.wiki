## Requisites:
 - CentOS 7 Minimal Box (networked, able to ping champlain.edu, disabled root SSH login)
 - LAN + OPT/DMZ networks to monitor (and appropriate interfaces for the Cent7 box to use for monitoring)
 - Ability to change gateway DNS server, to point to our internal AdGuard Home appliance. 

## Initial Config of CentOS7-AdGuard:
 - AdGuard home offers both automated and manual installation methods, and has very helpful Docker images to better silo the services you are running on a given box. 
 - For the purposes of this project/assignment, I am just trying to explore the functionality and effectiveness of AdGuard home as a tool, and will likely dive deeper into implementing AdGuard home as a container in my home lab if it works well. 
  - The automated installed worked extremely well within the context of this assignment, and only required some minor config tweaks and changes, the command for which is shown below. 
```
[cfloquet@adguard01 ~]$ sudo curl -sSL https://raw.githubusercontent.com/AdguardTeam/AdGuardHome/master/scripts/install.sh | sh
[cfloquet@adguard01 ~]$ sudo /opt/AdGuardHome/AdGuardHome -s start
[cfloquet@adguard01 ~]# sudo /opt/AdGuardHome/AdGuardHome -s status
<...>
2021/04/05 08:03:57 [info] Service control action: status
2021/04/05 08:03:57 [info] Service is running
2021/04/05 08:03:57 [info] Action status has been done successfully on linux-systemd
<...>
``` 
 - That was the entire installation process, and we are able to interact with the application (to restart, check status, or even uninstall) using the /opt/AdGuardHome/AdGuardHome path.
 - We can now add the nessecary port to our firewall and check that it's running:
```
# we can leave out the --permanent flag for 3000/tcp since this is only required for initial setup
[cfloquet@adguard01 ~]$ firewall-cmd --add-port=3000/tcp 
[cfloquet@adguard01 ~]$ firewall-cmd --add-service=http --permanent
# we can also add the firewall rules for accepting DNS traffic while we are here
[cfloquet@adguard01 ~]$ firewall-cmd --add-port=53/udp --permanent
[cfloquet@adguard01 ~]$ firewall-cmd --add-port=53/tcp --permanent
[cfloquet@adguard01 ~]$ firewall-cmd --reload
[root@adguard01 ~]# netstat -plunt | grep -E '3000|80|53'
tcp6   	0  	0 :::3000          :::*        LISTEN       2969/AdGuardHome
tcp6   	0  	0 10.0.5.150:3000  0.0.0.0:*   LISTEN       2969/AdGuardHome
tcp6   	0  	0 :::53            :::*        LISTEN       2969/AdGuardHome
udp6   	0  	0 :::53            :::*                     2969/AdGuardHome
```
 - Now we should be able to reach out AdGuardHome instance through `http://your_server_ip:3000`:

![AdGuard Home Install](https://github.com/net-330-cfloquet/SEC-440-Systems-Security/blob/4011e0c2fea0063113b74145511a257b52bc3875/adguardinstall.PNG)

 - Below shows the interface settings I applied, only allowing admin logon from the LAN, but listening for DNS queries from both LAN and OPT networks.

![AdGuard config](https://github.com/net-330-cfloquet/SEC-440-Systems-Security/blob/a57afabcafa9475b502395582984bf790eaaba6e/adguardconfig.PNG)

 - The last few steps will ask us to define a username and complex password to use as the admin account for accessing the AdGuard Home Web interace, as well as giving us an overview of what config steps we still have to make to make full use out of AdGuard home. 
 - Namely, this entails changing the preferred DNS server for our primary gateway (vyos01) to match the IP address of our internally hosted AdGuard Home DNS Server for it to start receiving & filtering traffic. 
 - You may be using a different solution for the gateway, but I will put the command I used to alter the DNS server of vyos01 for the sake of completion:
```
vyos@vyos01:~$ configure
vyos@vyos01# set system name-server <address>
vyos@vyos01# set service dns forwarding name-server <address>
vyos@vyos01# commit
vyos@vyos01# save
vyos@vyos01# exit
vyos@vyos01:~$ nslookup champlain.edu
```
 - For the purposes of this project I am using a Windows 2016 Server box to act as the client who will be most closely monitored, and set the DNS server statically as the AdGuardHome box. 

## Resources Use:
 - Any & all documentation associated with this project I was able to find on [AdGuard Home's GitHub Project Page](https://github.com/AdguardTeam/AdGuardHome)

