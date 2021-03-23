### Downloading PuttyGen onto your host (Windows 10) machine:
 - Let's start by going to the [Putty Developers' website](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) for a trusted download of PuttyGen
 - We want to scroll down and select the 64-bit puttygen.exe
 - Save the file before proceeding.

### Generate Public/Private Key pair using PuttyGen:
 - Open PuttyGen and set your preferred key size (ideally 4096+) and click generate. 
 - Move your mouse around to generate entropy 
 - Name your key something specific, and set a complex password for the key pair, which you should store somewhere very safe, as this is impossible to crack or recover. 
 - Since you've defined the password, we can save the public and private key to the local host. 
 - Now that you've generated/saved your key pair, open Putty SSH Client on the same system. 

### Configure Putty SSH Client to use key pair for authentication:
 - Open Putty on your workstation, and follow the tabs on the left as shown below:
 SSH>Auth>Load Private Key (which you generated/saved earlier using PuttyGen)
 - Next go to Connection>Data and set the username you will be using to login. 
 - Now we are able to go back to Session and create/save the remote host we will be connecting to. 
 - Be sure to use the FQDN or public IP address of the remote host, **before saving as a target host.** 
 - It's crucial that you save this session, or else you will have to redo these settings each time. 
 
### Copy Public Key of Workstation to Remote Server:
 - For this example I'm using a Linux Google Cloud box as the remote host, which has some prerequisites.
 - First we need to make sure that the .ssh folder for the user we will logging in as remotely:
```
charles_floquet@sys300linux:~$ ls --dl .ssh/
drwx------ 2 root root 4096 Feb 16 23:37 .ssh/
```
 - If the user doesn't already have an .ssh folder, we need to create one before limiting access to it with chmod:
```
charles_floquet@sys300linux:~$ mkdir .ssh
# Allow the user to read write and execute, but not any members of a larger group.
charles_floquet@sys300linux:~$ chmod 700 .ssh
charles_floquet@sys300linux:~$ ls --dl .ssh/
drwx------ 2 root root 4096 Feb 16 23:37 .ssh/
```
 - Navigate into the .ssh keys directory, and using a text editor of your choice add your workstations public key into the authorized_keys2 file that we will create below: 
 - We will be copying the value shown at the top of the PuttyGen screen, if you have closed it then simply open the associated private key, enter the password, and copy the public key again. 
```
charles_floquet@sys300linux:~$ cd .ssh/
charles_floquet@sys300linux:~/.ssh$ vi authorized_keys2
...
# Paste the public key from PuttyGen into this file, all in one single line. Save the file. 
...
charles_floquet@sys300linux:~/.ssh$ cat authorized_keys2
```
 - Save and restart the SSHD service on the remote server system. 
 - You should now be able to login remotely using your public key and saved key password to the remote host. 
