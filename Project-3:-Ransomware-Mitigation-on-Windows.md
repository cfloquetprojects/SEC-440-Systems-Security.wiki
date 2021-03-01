## Prep Windows 10 Box:
 - We had to disable several safeguards, and run our ps1 script in elevated powershell to be able to actually see the results that we wanted from our program (several accounts and subfolders within those accounts encrypted). 
 - For the purposes of this lab we assumed that the victim box already had and .ssh folder within the local user directory, but this can be easily modified to simply create that folder before moving our imported keys over. 
 - For our AD01 environments, we both installed AD/DNS services and implemented a GPO allowing for the execution of remotely signed Powershell scripts by doing the following:
### Creating a Windows Domain:
 - On a Windows Server with a set hostname and static IP address, select “Manage” -> “Add Roles and Features” from the Windows Server Manager Application: \ 
```
Select “Next”
Select “Next” after choosing “Role-based or feature-based installation”
Choose the local server and then select “Next”
Select the box next to “Active Directory Domain Services” and then choose “Add Features”
Select the box next to “DNS Server” and then choose “Add Features”
Choose “Next” three times and then “Install”
Choose “Close” after the install finishes
Click on the notification panel in the Windows Server Manager Application and then select “Promote this server to a domain controller”
Select “Add a new forest” and then enter the “Root domain name” (e.x. example.local)
Click “Next”
Keep the default options and enter a DSRM password, followed by clicking “Next” five times
Click “Install” (The Server will eventually reboot)
```
### Initial Configurations for a new Windows Domain:
 - Configure DNS by opening Windows Server Manager and choosing “Tools” -> “DNS”: \
```
Under “DNS” -> “Server name” -> “Forward Lookup Zones” -> “example.local”, add any A records that are necessary for hosts in the network
Under “DNS” -> “Server name” -> “Reverse Lookup Zones”, right click and select “New Zone”
```
- Follow the wizard to create a new Reverse lookup zone for the LAN
- Repeat the above two steps for the DMZ
### Create a new, domain administrator account
 - Open the Windows Server Manager Application and choose “Tools” -> “Active Directory Users and Computers”
```
Under “example.local” right click and create a new OU (I named it SEC440)
In that new OU, right click and select “New” -> “User”, and walk through the steps in the Wizard, making sure to add the user to the “Domain Admins” group
```
### Creating a Windows GPO to allow PowerShell script execution domain wide:
```
Open the Windows Server Manager Application and choose “Tools” -> “Group Policy Management”
Under “Forest: example.local” -> “example.local”, right click on “Default Domain Policy” and select “Edit”
Navigate to “Computer Configuration” -> “Policies” -> “Administrative Templates” -> “Windows Components” -> “Windows PowerShell”
Right click “Turn on Script Execution” and choose “Edit”
Change the setting to “Enabled” and select “Allow all scripts” from the dropdown
Click “Apply”
```
## Leveraging Client-Backup.ps1 to store user files on separate physical disk before taking offline.  
 - Copies all files from all existing user's directories over to B:\ before offlining that disk to prevent unauthorized access or unnecessary file exposure. 
 - For the purposes of this assignment, we simply added a physical disk to our Win10 victim box on VMWare Workstation, but in a production environment it's advised to use a completely separate physical disk when trying to thwart more advanced ransomware proliferation techniques on a local device. 
 - We formatted the external disk as a simple backup disk by doing the following on our victim01 host:
### Formatting and preparing a local HDD for backups:
```
Open “Administrative Tools” and then select “Computer Management”
From there, select the “Disk Management” snap-in from the “Storage” menu
Verify that “Disk 1” is present and unused
Right-click “Disk 1” and select “Online”
Right-click “Disk 1” and select “Initialize Disk” with an MBR
Right-click the unallocated space and select “New Simple Volume”
Follow the wizard and choose “B” as the drive letter, “NFTS” as the file system, and “Backup” as the “Volume label”
```

## Malware Prep on attacker01 Box:
 - While there is a good deal of prep work to do on 