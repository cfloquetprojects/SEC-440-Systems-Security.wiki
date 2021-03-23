## Downloading PuttyGen onto your host (Windows 10) machine:
 - Let's start by going to the [Putty Developers' website](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) for a trusted download of PuttyGen
 - We want to scroll down and select the 64-bit puttygen.exe
 - Save the file before proceeding.

## Generate Public/Private Key pair using PuttyGen:
 - Open PuttyGen and set your preferred key size (ideally 4096+) and click generate. 
 - Move your mouse around to generate entropy 
 - Name your key something specific, and set a complex password for the key pair, which you should store somewhere very safe, as this is impossible to crack or recover. 
 - Since you've defined the password, we can save the public and private key to the local host. 
 - Now that you've generated/saved your key pair, open Putty SSH Client on the same system. 

## Configure Putty SSH Client to use key pair for authentication:
 - Open Putty on your workstation, and follow the tabs on the left as shown below:
 SSH>Auth>Load Private Key (which you generated/saved earlier using PuttyGen)
 - Next go to Connection>Data and set the username you will be using to login. 
 - Now we are able to go back to Session and create/save the remote host we will be connecting to. 
 - Be sure to use the FQDN or public IP address of the remote host, **before saving as a target host.** 
 - It's crucial that you save this session, or else you will have to redo these settings each time. 
 
## Copy Public Key of Workstation to Remote Server:
 - For this example I'm using a Linux Google Cloud box as the remote hos.t 