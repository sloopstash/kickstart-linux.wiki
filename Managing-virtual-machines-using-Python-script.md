Follow the below instructions to build and manage virtual machines using Python script.
  
## Install Python module

### Windows

*   Download the latest [Python](https://www.python.org/ftp/python/3.12.3/python-3.12.3-amd64.exe) installer.
*   Open the installer,Check the box Add Python.exe to Path at the bottom.
*   Click customise installation.
*   All Optional features should have already been checked. Click Next.
*   In Advanced option, check Install for all users.
*   Then, customise installation location to C:/Program Files/Git.
*   Now proceed with Install and Finish prompts to install Python.
*   Open the Git Bash terminal and run below commands.

``` ruby
 # Switch to Linux starter-kit directory.
 $ cd /opt/kickstart-linux
  
 # Check Python version.
 $ python --version

 # Check pip version.
 $ pip --version
 
 # Install python module.
 $ pip install python-vagrant
```
### Mac

``` ruby
 # Switch to Linux starter-kit directory.
 $ cd /opt/kickstart-linux

 # Check Python version.
 $ python3 --version

 # Check pip version.
 $ pip3 --version

 # Install python module.
 $ pip3 install python-vagrant
```

### Ubuntu Linux

``` ruby
 # Switch to Linux starter-kit directory.
 $ cd /opt/kickstart-linux

 # Check Python version.
 $ python3 --version

 # Install pip.
 $ sudo apt install python3-pip
 $ pip3 --version

 # Install python module.
 $ pip install python-vagrant
```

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
