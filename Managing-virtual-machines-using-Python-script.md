Follow the below instructions to build and manage virtual machines using Python script.

### Windows 10/11
Open Git Bash terminal in administrator mode and use the below commands to build and boot virtual machines effectively. 
> [!TIP] 
[Refer Environment variables input options](https://github.com/sloopstash/kickstart-linux/wiki/Managing-virtual-machines-using-Python-script#Guidance-to-set-environment-variables)
  
``` ruby 
 # Switch to Linux starter-kit directory.
 $ cd /opt/kickstart-linux

 # Set Environment variables.
 $ export OS_NAME=$value
 $ export HYPERVISOR=$value
 $ export OS_ARCHITECTURE=$value
 $ export OS_EDITION=$value
 $ export HOST_OS=$value

 
 # Sample Environment variables. For further reference navigate to 
   Guidance to set Environment variables section at the bottom. 

 $ export OS_NAME=ubuntu-linux-22-04
 $ export HYPERVISOR=virtualbox
 $ export OS_ARCHITECTURE=amd64
 $ export OS_EDITION=server
 $ export HOST_OS=windows

 # Boot VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/$OS_NAME/$HYPERVISOR/$OS_ARCHITECTURE/$OS_EDITION vagrant up

 # SSH to VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/$OS_NAME/$HYPERVISOR/$OS_ARCHITECTURE/$OS_EDITION vagrant ssh 

 # Provision VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/$OS_NAME/$HYPERVISOR/$OS_ARCHITECTURE/$OS_EDITION vagrant provision
 
 # Exit from VM.
 $ exit

 # Halt VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/$OS_NAME/$HYPERVISOR/$OS_ARCHITECTURE/$OS_EDITION vagrant halt  

 # Destroy VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/$OS_NAME/$HYPERVISOR/$OS_ARCHITECTURE/$OS_EDITION vagrant destroy

```  
 
### Linux Ubuntu & Mac
Open the terminal and use the below commands to build and boot virtual machine effectively. 
> [!TIP]
[Refer Environment variables input options.](https://github.com/sloopstash/kickstart-linux/wiki/Managing-virtual-machines-using-Python-script#Guidance-to-set-environment-variables)

``` ruby 

 # Switch to Linux starter-kit directory.
 $ cd /opt/kickstart-linux  

 # Set Environment variables.
 $ export OS_NAME=$value
 $ export HYPERVISOR=$value
 $ export OS_ARCHITECTURE=$value
 $ export OS_EDITION=$value
 $ export HOST_OS=$value

 # Sample Environment variables. For further reference navigate to 
   Guidance to set Environment variables section at the bottom. 

 $ export OS_NAME=ubuntu-linux-22-04
 $ export HYPERVISOR=virtualbox
 $ export OS_ARCHITECTURE=amd64
 $ export OS_EDITION=server
 $ export HOST_OS=mac or ubuntu

 # Boot VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/$OS_NAME/$HYPERVISOR/$OS_ARCHITECTURE/$OS_EDITION vagrant up

 # SSH to VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/$OS_NAME/$HYPERVISOR/$OS_ARCHITECTURE/$OS_EDITION vagrant ssh  

 # Provision VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/$OS_NAME/$HYPERVISOR/$OS_ARCHITECTURE/$OS_EDITION vagrant provision
 
 # Exit from VM.
 $ exit

 # Halt VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/$OS_NAME/$HYPERVISOR/$OS_ARCHITECTURE/$OS_EDITION vagrant halt 

 # Destroy VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/$OS_NAME/$HYPERVISOR/$OS_ARCHITECTURE/$OS_EDITION vagrant destroy 

```  
### Guidance to set Environment variables

Set the environment variables based on the required OS distribution, OS edition and available hypervisor based on your system architecture. 
> [!TIP]
To get the detailed idea on the OS distributions list check [kickstart-linux](https://github.com/sloopstash/kickstart-linux/tree/master/vagrant) repository.

``` python 

OS_name expected values:  
* alma-linux-8 
* alma-linux-9 
* amazon-linux-2 
* centos-linux-7
* rocky-linux-8
* rocky-linux-9
* ubuntu-linux-18-04
* ubuntu-linux-22-04  

Hypervisor expected values: 
* virtualbox
* vmware  

Architecture expected values: 
* amd64
* arm64  

OS_edition expected values: 
* server
* desktop  
``` 
