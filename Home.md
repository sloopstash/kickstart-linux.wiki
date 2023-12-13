# Introduction


## What is Kickstart Linux Repository?

The Kickstart Linux Repository is a project designed to simplify the process of building virtual machines for various Linux distributions. It provides pre-configured setups for Alma Linux, Amazon Linux, CentOS, Rocky Linux, and Ubuntu on different virtualization platforms.



## Key Features

- Supports multiple Linux distributions.
- Compatible with macOS, Windows, and Linux host machines.
- Easily configurable for CPU and memory adjustments.
- Open-source and actively maintained.

## Prerequisites
Before you begin, ensure that you have the following prerequisites installed on your system:

To ensure a smooth usage experience, it is recommended that your host machine meets the following minimum specifications:

- RAM: 8GB or higher
- Processor: Intel Core i5 or equivalent

> [!NOTE]
Make sure to disable Secure Boot from your machine BIOS settings. If there is a Virtualization Technologies option available on BIOS settings, then please enable it to avoid unwanted issues when building VMs.

1. **VirtualBox** (for all platforms)
  - Linux Ubuntu: [How to install VirtualBox on Linux Ubuntu host machine?](https://sloopstash.zohodesk.com/portal/en/kb/articles/how-to-install-virtualbox-on-linux-ubuntu-18-04-desktop-machine)
  - Windows 10/11: [How to install VirtualBox on Windows host machine?](https://sloopstash.zohodesk.com/portal/en/kb/articles/how-to-install-virtualbox-on-windows-10-11-desktop-machine)
  - Mac: [How to install VirtualBox on Mac host machine?](https://sloopstash.zohodesk.com/portal/en/kb/articles/how-to-install-virtualbox-on-mac-desktop-machine)

2. **Vagrant** (for all platforms)
  - Linux Ubuntu: [How to install Vagrant on Linux host machine?](https://sloopstash.zohodesk.com/portal/en/kb/articles/how-to-install-vagrant-on-linux-ubuntu-18-04-desktop-machine)
  - Windows 10/11: [How to install Vagrant on Windows host machine?](https://sloopstash.zohodesk.com/portal/en/kb/articles/how-to-install-vagrant-on-windows-10-11-desktop-machine)
  - Mac: [How to install Vagrant on Mac host machine?](https://sloopstash.zohodesk.com/portal/en/kb/articles/how-to-install-vagrant-on-mac-desktop-machine)

3. **Git Bash** (for only Windows)
  - Windows 10/11: [How to install and configure Git Bash on Windows host machine?](https://sloopstash.zohodesk.com/portal/en/kb/articles/how-to-install-configure-git-bash-on-windows-10-11-desktop-machine)



## Getting Started

### Download Starter-kits from GitHub

```
# Download Linux starter-kit from GitHub to local filesystem path.
$ git clone https://github.com/your-username/kickstart-linux.git

# Switch to Linux starter-kit directory.
$ cd kickstart-linux

```

### To build Ubuntu 18.04 VM, use the following steps: 

```
# Boot Linux Ubuntu 18.04 VM using Vagrant.
$ VAGRANT_CWD=./vagrant/ubuntu-18-04/virtualbox/amd64/server vagrant up

# SSH to Linux Ubuntu 18.04 VM using Vagrant.
$ VAGRANT_CWD=./vagrant/ubuntu-18-04/virtualbox/amd64/server vagrant ssh

# Exit from Linux Ubuntu 18.04 VM.
$ exit

# Halt Linux Ubuntu 18.04 VM using Vagrant.
$ VAGRANT_CWD=./vagrant/ubuntu-18-04/virtualbox/amd64/server vagrant halt
```

### To build Ubuntu 22.04 VM, use the following steps: 

```
# Boot Linux Ubuntu 22.04 VM using Vagrant.
$ VAGRANT_CWD=./vagrant/ubuntu-22-04/virtualbox/amd64/server vagrant up

# SSH to Linux Ubuntu 22.04 VM using Vagrant.
$ VAGRANT_CWD=./vagrant/ubuntu-22-04/virtualbox/amd64/server vagrant ssh

# Exit from Linux Ubuntu 22.04 VM.
$ exit

# Halt Linux Ubuntu 22.04 VM using Vagrant.
$ VAGRANT_CWD=./vagrant/ubuntu-22-04/virtualbox/amd64/server vagrant halt
```
### To build Amazon Linux 2 VM, use the following steps: 

```
 # Boot Amazon Linux 2 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/amazon-linux-2/virtualbox/amd64/server vagrant up

 # SSH to Amazon Linux 2 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/amazon-linux-2/virtualbox/amd64/server vagrant ssh

 # Exit from Amazon Linux 2 VM.
 $ exit

 # Halt Linux Amazon Linux 2 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/amazon-linux-2/virtualbox/amd64/server vagrant halt
```
### To build CentOS 7 VM, use the following steps: 

```
 # Boot Linux CentOS 7 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/centos-7/virtualbox/amd64/server vagrant up

 # SSH to Linux CentOS 7  VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/centos-7/virtualbox/amd64/server vagrant ssh

 # Exit from Linux CentOS 7  VM.
 $ exit

 # Halt Linux CentOS 7  VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/centos-7/virtualbox/amd64/server vagrant halt
```

### To build Rocky Linux 8 VM, use the following steps: 
```
 # Boot Rocky Linux 8 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/rocky-linux-8/virtualbox/amd64/server vagrant up

 # SSH to Rocky Linux 8 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/rocky-linux-8/virtualbox/amd64/server vagrant ssh

 # Exit from Rocky Linux 8 VM.
 $ exit

 # Halt Linux Rocky Linux 8 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/rocky-linux-8/virtualbox/amd64/server vagrant halt
```

### To build Rocky Linux 9 VM , use the following steps: 

```
 # Boot Rocky Linux 9 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/rocky-linux-9/virtualbox/amd64/server vagrant up

 # SSH to Rocky Linux 9 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/rocky-linux-9/virtualbox/amd64/server vagrant ssh

 # Exit from Rocky Linux 9 VM.
 $ exit

 # Halt Linux Rocky Linux 9 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/rocky-linux-9/virtualbox/amd64/server vagrant halt
```

### To build AlmaLinux 9  VM , use the following steps: 

```
 # Boot AlmaLinux 9 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/alma-linux-9/virtualbox/amd64/server vagrant up

 # SSH to AlmaLinux 9 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/alma-linux-9/virtualbox/amd64/server vagrant ssh
 
 # Exit from AlmaLinux 9 VM.
 $ exit

 # Halt Linux AlmaLinux 9 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/alma-linux-9/virtualbox/amd64/server vagrant halt
```

### To build AlmaLinux 8  VM , use the following steps: 

```
 # Boot AlmaLinux 8 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant up

 # SSH to AlmaLinux 8 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant ssh

 # Exit from AlmaLinux 8 VM.
 $ exit

 # Halt Linux AlmaLinux 8 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant halt
```


## Troubleshooting

### Common Issues

**1. Virtual Machine Fails to Boot**

  If your virtual machine fails to boot or encounters errors during the process, please check the following:

* Ensure that virtualization technology is enabled in the BIOS settings of your host machine.
* Verify that your host machine meets the system requirements.
* Ensure that VirtualBox and Vagrant are properly installed and updated.
* Check if your third-party antivirus has enabled its internal setting to use hardware virtualization for its scanning. This setting can interfere with VirtualBox. If encountered, disable the antivirus setting for hardware virtualization.

**2. SSH Connection Issues**

  If you encounter issues with SSH connections to the virtual machine:

* Confirm that the SSH key is generated and associated correctly.
* Check firewall settings that may be blocking the SSH connection.

**3. Resource Allocation Problems**

  If you experience resource-related problems:

* Adjust the CPU and memory settings in the vagrant file to meet your requirements.
* Check if other applications are consuming significant resources on your host machine.


## Solution Guidelines

When reporting issues or providing solutions, please adhere to the following guidelines:

1. Clearly describe the problem or enhancement you are addressing.
2. Include detailed steps to reproduce the issue, if applicable.
3. Provide information about your host machine's operating system and version.
4. Include relevant logs, error messages, or screenshots.
5. If suggesting a solution, explain the rationale behind the proposed changes.

## Contributing
We welcome contributions! If you find a bug, have a feature request, or want to contribute in any way, please [create an issue](https://github.com/sloopstash/kickstart-linux/issues) or submit a [pull request](https://github.com/sloopstash/kickstart-linux/pulls).

## # License
Distributed under the MIT License. See [LICENSE](https://github.com/sloopstash/kickstart-linux/blob/master/LICENSE) for more information.