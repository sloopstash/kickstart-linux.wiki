## VirtualBox   
Follow the instructions to build and manage Amazon Linux 2 virtual machine using Vagrant and VirtualBox hypervisor software.  
  
### AMD64 server edition  

##### Windows 10/11  
Open Git Bash terminal in administrator mode and use the below commands to build and boot the Amazon Linux 2 virtual machine effectively.
  
``` ruby 

 # Switch to Linux starter-kit directory.
 $ cd /opt/kickstart-linux  

 # Boot Amazon Linux 2 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/amazon-linux-2/virtualbox/amd64/server vagrant up

 # SSH to Amazon Linux 2 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/amazon-linux-2/virtualbox/amd64/server vagrant ssh 

 # Provision Amazon Linux 2 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/amazon-linux-2/virtualbox/amd64/server vagrant provision
 
 # Exit from Amazon Linux 2 VM.
 $ exit

 # Halt Linux Amazon Linux 2 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/amazon-linux-2/virtualbox/amd64/server vagrant halt  

 # Destroy Linux Amazon Linux 2 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/amazon-linux-2/virtualbox/amd64/server vagrant destroy

```  
  

##### Linux Ubuntu & Mac 
Open the terminal and use the below commands to build and boot the Amazon Linux 2 virtual machine effectively.

```  ruby

 # Switch to Linux starter-kit directory.
 $ cd /opt/kickstart-linux  

 # Boot Amazon Linux 2 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/amazon-linux-2/virtualbox/amd64/server vagrant up

 # SSH to Amazon Linux 2 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/amazon-linux-2/virtualbox/amd64/server vagrant ssh  

 # Provision Amazon Linux 2 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/amazon-linux-2/virtualbox/amd64/server vagrant provision
 
 # Exit from Amazon Linux 2 VM.
 $ exit

 # Halt Linux Amazon Linux 2 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/amazon-linux-2/virtualbox/amd64/server vagrant halt 

 # Destroy Linux Amazon Linux 2 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/amazon-linux-2/virtualbox/amd64/server vagrant destroy

```  
    