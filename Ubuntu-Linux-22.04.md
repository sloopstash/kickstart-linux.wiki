## VirtualBox   
Follow the instructions to build and manage Ubuntu Linux 22.04 virtual machine using Vagrant and VirtualBox hypervisor software.  
  
### AMD64 server edition  

##### Windows 10/11  
Open Git Bash terminal in administrator mode and use the below commands to build and boot the Ubuntu Linux 22.04 virtual machine effectively.
  
```ruby  

 # Switch to Linux starter-kit directory.
 $ cd /opt/kickstart-linux  

 # Boot Ubuntu Linux 22.04 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/ubuntu-linux-22-04/virtualbox/amd64/server vagrant up

 # SSH to Ubuntu Linux 22.04 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/ubuntu-linux-22-04/virtualbox/amd64/server vagrant ssh 

 # Provision Ubuntu Linux 22.04 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/ubuntu-linux-22-04/virtualbox/amd64/server vagrant provision
 
 # Exit from Ubuntu Linux 22.04 VM.
 $ exit

 # Halt Ubuntu Linux 22.04 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/ubuntu-linux-22-04/virtualbox/amd64/server vagrant halt  

 # Destroy Ubuntu Linux 22.04 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/ubuntu-linux-22-04/virtualbox/amd64/server vagrant destroy

```  
  

##### Linux Ubuntu & Mac 
Open the terminal and use the below commands to build and boot the Ubuntu Linux 22.04 virtual machine effectively.

```ruby  

 # Switch to Linux starter-kit directory.
 $ cd /opt/kickstart-linux  

 # Boot Ubuntu Linux 22.04 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/ubuntu-linux-22-04/virtualbox/amd64/server vagrant up

 # SSH to Ubuntu Linux 22.04 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/ubuntu-linux-22-04/virtualbox/amd64/server vagrant ssh  

 # Provision Ubuntu Linux 22.04 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/ubuntu-linux-22-04/virtualbox/amd64/server vagrant provision
 
 # Exit from Ubuntu Linux 22.04 VM.
 $ exit

 # Halt Ubuntu Linux 22.04 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/ubuntu-linux-22-04/virtualbox/amd64/server vagrant halt 

 # Destroy Ubuntu Linux 22.04 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/ubuntu-linux-22-04/virtualbox/amd64/server vagrant destroy

```  
    
