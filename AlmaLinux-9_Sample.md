## VirtualBox   
Follow the instructions to build and manage Alma Linux 9 virtual machine using Vagrant and VirtualBox hypervisor software.  
  

## Alma Linux 8 AMD64 server edition  

### Windows 10/11  
Open Git Bash terminal in administrator mode and use the below commands to build and boot the AlmaLinux 9 virtual machine effectively.
  
```  

 # Switch to Linux starter-kit directory.
 $ cd /opt/kickstart-linux  

 # Boot AlmaLinux 9 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/alma-linux-9/virtualbox/amd64/server vagrant up

 # SSH to AlmaLinux 9 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/alma-linux-9/virtualbox/amd64/server vagrant ssh 

 # Provision AlmaLinux 9 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/alma-linux-9/virtualbox/amd64/server vagrant provision
 
 # Exit from AlmaLinux 9 VM.
 $ exit

 # Halt Linux AlmaLinux 9 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/alma-linux-9/virtualbox/amd64/server vagrant halt  

 # Destroy Linux AlmaLinux 9 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/alma-linux-9/virtualbox/amd64/server vagrant destroy

```  
  

### Linux Ubuntu & Mac 
Open the terminal and use the below commands to build and boot the AlmaLinux 9 virtual machine effectively.

```  

 # Switch to Linux starter-kit directory.
 $ cd /opt/kickstart-linux  

 # Boot AlmaLinux 9 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/alma-linux-9/virtualbox/amd64/server vagrant up

 # SSH to AlmaLinux 9 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/alma-linux-9/virtualbox/amd64/server vagrant ssh  

 # Provision AlmaLinux 9 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/alma-linux-9/virtualbox/amd64/server vagrant provision
 
 # Exit from AlmaLinux 9 VM.
 $ exit

 # Halt Linux AlmaLinux 9 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/alma-linux-9/virtualbox/amd64/server vagrant halt 

 # Destroy Linux AlmaLinux 9 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/alma-linux-9/virtualbox/amd64/server vagrant destroy

```  
  
## Additional Resources  
* [AlmaLinux 8](https://github.com/DivyaPriya-Muthuvel/Demo/wiki/AlmaLinux-8)  
* [AlmaLinux 9](https://github.com/DivyaPriya-Muthuvel/Demo/wiki/AlmaLinux-9)  
* [Amazon Linux 2](https://github.com/DivyaPriya-Muthuvel/Demo/wiki/Amazon-Linux-2)  
* [Centos 7](https://github.com/DivyaPriya-Muthuvel/Demo/wiki/CentOS-7)  
* [Rocky Linux 8](https://github.com/DivyaPriya-Muthuvel/Demo/wiki/Rocky-Linux-8)  
* [Rocky Linux 9](https://github.com/DivyaPriya-Muthuvel/Demo/wiki/Rocky-Linux-9)    
* [Ubuntu 18.04](https://github.com/DivyaPriya-Muthuvel/Demo/wiki/Ubuntu-18.04)  
* [Ubuntu 22.04](https://github.com/DivyaPriya-Muthuvel/Demo/wiki/Ubuntu-22.04)  
* FAQ  
* [Issues/Clarifications](https://github.com/sloopstash/kickstart-linux/issues)  
* [Knowledge Base](https://sloopstash.zohodesk.com/portal/en/kb)  
* [LinkedIn](https://www.linkedin.com/company/sloopstash/)

