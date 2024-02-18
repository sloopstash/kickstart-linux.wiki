## VirtualBox   
Follow the instructions to build and manage CentOS Linux 7 virtual machine using Vagrant and VirtualBox hypervisor software.  
  
### AMD64 server edition  

##### Windows 10/11  
Open Git Bash terminal in administrator mode and use the below commands to build and boot the CentOS Linux 7 virtual machine effectively.
  
``` ruby 

 # Switch to Linux starter-kit directory.
 $ cd /opt/kickstart-linux  

 # Boot CentOS Linux 7 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/centos-linux-7/virtualbox/amd64/server vagrant up

 # SSH to CentOS Linux 7 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/centos-linux-7/virtualbox/amd64/server vagrant ssh 

 # Provision CentOS Linux 7 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/centos-linux-7/virtualbox/amd64/server vagrant provision
 
 # Exit from CentOS Linux 7 VM.
 $ exit

 # Halt CentOS Linux 7 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/centos-linux-7/virtualbox/amd64/server vagrant halt  

 # Destroy CentOS Linux 7 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/centos-linux-7/virtualbox/amd64/server vagrant destroy

```  
  

##### Linux Ubuntu & Mac 
Open the terminal and use the below commands to build and boot the CentOS Linux 7 virtual machine effectively.

```ruby

 # Switch to Linux starter-kit directory.
 $ cd /opt/kickstart-linux  

 # Boot CentOS Linux 7 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/centos-linux-7/virtualbox/amd64/server vagrant up

 # SSH to CentOS Linux 7 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/centos-linux-7/virtualbox/amd64/server vagrant ssh  

 # Provision CentOS Linux 7 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/centos-linux-7/virtualbox/amd64/server vagrant provision
 
 # Exit from CentOS Linux 7 VM.
 $ exit

 # Halt CentOS Linux 7 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/centos-linux-7/virtualbox/amd64/server vagrant halt 

 # Destroy CentOS Linux 7 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/centos-linux-7/virtualbox/amd64/server vagrant destroy

```  
