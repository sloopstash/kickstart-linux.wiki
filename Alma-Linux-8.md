## VirtualBox
Follow the instructions to build and manage Alma Linux 8 virtual machine using Vagrant and VirtualBox hypervisor software. 


### Alma Linux 8 AMD64 server edition

##### Windows 10/11
Open Git Bash terminal in administrator mode and use the below commands to build and boot the Alma Linux 8 virtual machine effectively.
  
```  
$\color{green}{Switch\ to\ Linux\ starter-kit\ directory}$
 # Switch to Linux starter-kit directory.
 $ cd /opt/kickstart-linux  

 # Boot AlmaLinux 8 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant up

 # SSH to AlmaLinux 8 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant ssh 

 # Provision AlmaLinux 8 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant provision
 
 # Exit from AlmaLinux 8 VM.
 $ exit

 # Halt AlmaLinux 8 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant halt  

 # Destroy AlmaLinux 8 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant destroy

```  
  

##### Linux Ubuntu & Mac
Open the terminal and use the below commands to build and boot the Alma Linux 8 virtual machine effectively.

``` ruby 

 # Switch to Linux starter-kit directory.
 $ cd /opt/kickstart-linux  

 # Boot AlmaLinux 8 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant up

 # SSH to AlmaLinux 8 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant ssh  

 # Provision AlmaLinux 8 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant provision
 
 # Exit from AlmaLinux 8 VM.
 $ exit

 # Halt AlmaLinux 8 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant halt 

 # Destroy AlmaLinux 8 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant destroy

```  

