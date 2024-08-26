> [!IMPORTANT]
> To build virtual machines, disable **secure boot** and enable **virtualization** in machine BIOS settings. Entering the machine BIOS settings depends upon your brand and model, so please check the internet to find perfect way to do it. This has to be done in all sort of host machines whether Windows, Mac, or Linux.

Please follow the instructions mentioned below to install and configure the tools required for creating and managing Linux virtual machines.


## Install and configure VirtualBox
- [How to install and configure VirtualBox on Windows, Mac, and Linux?](https://sloopstash.com/knowledge-base/how-to-install-and-configure-virtualbox-on-windows-mac-and-linux.html)


## Install and configure Git
- [How to install and configure Git on Windows, Mac, and Linux?](https://sloopstash.com/knowledge-base/how-to-install-and-configure-git-on-windows-mac-and-linux.html)


## Install Vagrant
- [How to install Vagrant on Windows, Mac, and Linux?](https://sloopstash.com/knowledge-base/how-to-install-vagrant-on-windows-mac-and-linux.html)


## Download Linux starter-kit
### Windows
```powershell
# Download Linux starter-kit from GitHub to local filesystem path.
$ git clone https://github.com/sloopstash/kickstart-linux.git /opt/kickstart-linux

# Change ownership of Linux starter-kit directory.
$ chown -R $USER:$USER /opt/kickstart-linux
```

### Mac
```bash
# Download Linux starter-kit from GitHub to local filesystem path.
$ sudo git clone https://github.com/sloopstash/kickstart-linux.git /opt/kickstart-linux

# Change ownership of Linux starter-kit directory.
$ sudo chown -R $USER /opt/kickstart-linux
```

### Linux
```bash
# Download Linux starter-kit from GitHub to local filesystem path.
$ sudo git clone https://github.com/sloopstash/kickstart-linux.git /opt/kickstart-linux

# Change ownership of Linux starter-kit directory.
$ sudo chown -R $USER:$USER /opt/kickstart-linux
```