## VirtualBox   
Follow the instructions to build and manage Rocky Linux 9 virtual machine using Vagrant and VirtualBox hypervisor software.    

### AMD64 server edition  

##### Windows 10/11  
Open Git Bash terminal in administrator mode and use the below commands to build and boot the Rocky Linux 9 virtual machine effectively.
  
```ruby  

 # Switch to Linux starter-kit directory.
 $ cd /opt/kickstart-linux  

 # Boot Rocky Linux 9 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/rocky-linux-9/virtualbox/amd64/server vagrant up

 # SSH to Rocky Linux 9 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/rocky-linux-9/virtualbox/amd64/server vagrant ssh 

 # Provision Rocky Linux 9 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/rocky-linux-9/virtualbox/amd64/server vagrant provision
 
 # Exit from Rocky Linux 9 VM.
 $ exit

 # Halt Rocky Linux 9 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/rocky-linux-9/virtualbox/amd64/server vagrant halt  

 # Destroy Rocky Linux 9 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/rocky-linux-9/virtualbox/amd64/server vagrant destroy

```  
  

##### Linux Ubuntu & Mac 
Open the terminal and use the below commands to build and boot the Rocky Linux 9 virtual machine effectively.

``` ruby 

 # Switch to Linux starter-kit directory.
 $ cd /opt/kickstart-linux  

 # Boot Rocky Linux 9 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/rocky-linux-9/virtualbox/amd64/server vagrant up

 # SSH to Rocky Linux 9 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/rocky-linux-9/virtualbox/amd64/server vagrant ssh  

 # Provision Rocky Linux 9 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/rocky-linux-9/virtualbox/amd64/server vagrant provision
 
 # Exit from Rocky Linux 9 VM.
 $ exit

 # Halt Rocky Linux 9 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/rocky-linux-9/virtualbox/amd64/server vagrant halt 

 # Destroy Rocky Linux 9 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/rocky-linux-9/virtualbox/amd64/server vagrant destroy

```  
    
