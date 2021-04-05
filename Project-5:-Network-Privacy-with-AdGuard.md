## Requisites:
 - CentOS 7 Minimal Box (networked, able to ping champlain.edu, disabled root SSH login)
 - LAN + OPT/DMZ networks to monitor (and appropriate interfaces for the Cent7 box to use for monitoring)
 - Ability to change gateway DNS server, to point to our internal AdGuard Home appliance. 

## Initial Config of CentOS7-AdGuard:
 - AdGuard home offers both automated and manual installation methods, and has very helpful Docker images to better silo the services you are running on a given box. 
 - For the purposes of this project/assignment, I am just trying to explore the functionality and effectiveness of AdGuard home as a tool, and will likely dive deeper into implementing AdGuard home as a container in my home lab if it works well. 
  - The automated installed worked extremely well within the context of this assignment, and only required some minor config tweaks and changes, the command for which is shown below. 

## Resources Use:
 - Any & all documentation associated with this project I was able to find on [AdGuard Home's GitHub Project Page](https://github.com/AdguardTeam/AdGuardHome)