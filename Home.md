## Prerequisites
INCOMPLETE
* VirtualBox
* Git Bash
* Vagrant

### Install VirtualBox
VirtualBox is a hypervisor software that lets you to build and configure virtual machines. You can’t build a virtual machine without an hypervisor software, that's why you need to install VirtualBox.

**Related SloopStash knowledge base articles**
- Linux Ubuntu: [How to install VirtualBox on Linux Ubuntu host machine?](https://sloopstash.zohodesk.com/portal/en/kb/articles/how-to-install-virtualbox-on-linux-ubuntu-18-04-desktop-machine)
- Windows 10/11: [How to install VirtualBox on Windows host machine?](https://sloopstash.zohodesk.com/portal/en/kb/articles/how-to-install-virtualbox-on-windows-10-11-desktop-machine)
- Mac: [How to install VirtualBox on Mac host machine?](https://sloopstash.zohodesk.com/portal/en/kb/articles/how-to-install-virtualbox-on-mac-desktop-machine)

### Install and configure Git Bash
Git Bash is a simulation of Bash terminal on Windows operating system that let's you run few simple Linux commands.

- If you have a host machine that runs Linux Ubuntu or Mac operating system, then you don't need to install Git Bash. You can use the default terminal to run commands.

**Related SloopStash knowledge base articles**
- [How to install and configure Git Bash on Windows host machine?](https://sloopstash.zohodesk.com/portal/en/kb/articles/how-to-install-configure-git-bash-on-windows-10-11-desktop-machine)
- [How to load multiple Git Bash tabs using Windows Terminal app?](https://sloopstash.zohodesk.com/portal/en/kb/articles/how-to-load-multiple-git-bash-tabs-using-windows-terminal-app)

### Install Vagrant
Vagrant is a powerful open source software developed by HashiCorp that helps you to automate and manage virtual machines by integrating with hypervisors such as VirtualBox, VMware, Hyper-V, Libvirt, Parallels, etc.

**Related SloopStash knowledge base articles**
- Linux Ubuntu: [How to install Vagrant on Linux host machine?](https://sloopstash.zohodesk.com/portal/en/kb/articles/how-to-install-vagrant-on-linux-ubuntu-18-04-desktop-machine)
- Windows 10/11: [How to install Vagrant on Windows host machine?](https://sloopstash.zohodesk.com/portal/en/kb/articles/how-to-install-vagrant-on-windows-10-11-desktop-machine)
- Mac: [How to install Vagrant on Mac host machine?](https://sloopstash.zohodesk.com/portal/en/kb/articles/how-to-install-vagrant-on-mac-desktop-machine)

## Download starter-kit
`# Download Kubernetes starter-kit from GitHub to local filesystem path.
$ sudo git clone https://github.com/sloopstash/kickstart-kubernetes.git /opt/kickstart-kubernetes`
 
`# Change ownership of Kubernetes starter-kit directory.
$ sudo chown -R $USER:$USER /opt/kickstart-kubernetes`

