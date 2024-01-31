## VirtualBox
Follow the instructions to build and manage Alma Linux 8 virtual machine using Vagrant and VirtualBox hypervisor software. 


### AMD64 server edition

##### Windows 10/11
Open Git Bash terminal in administrator mode and use the below commands to build and boot the Alma Linux 8 virtual machine effectively.
  
``` ruby 
 # Switch to Linux starter-kit directory.
 $ cd /opt/kickstart-linux  

 # Boot Alma Linux 8 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant up

 # SSH to Alma Linux 8 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant ssh 

 # Provision Alma Linux 8 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant provision
 
 # Exit from Alma Linux 8 VM.
 $ exit

 # Halt Alma Linux 8 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant halt  

 # Destroy Alma Linux 8 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant destroy

```  
  

##### Linux Ubuntu & Mac
Open the terminal and use the below commands to build and boot the Alma Linux 8 virtual machine effectively.

``` ruby 

 # Switch to Linux starter-kit directory.
 $ cd /opt/kickstart-linux  

 # Boot Alma Linux 8 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant up

 # SSH to Alma Linux 8 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant ssh  

 # Provision Alma Linux 8 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant provision
 
 # Exit from Alma Linux 8 VM.
 $ exit

 # Halt Alma Linux 8 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant halt 

 # Destroy Alma Linux 8 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant destroy

```  

