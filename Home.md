
Follow the instructions to install and configure the tools required for creating and maintaining Linux virtual machines.
     
  
## Install VirtualBox 
- [Windows 10/11](https://sloopstash.zohodesk.com/portal/en/kb/articles/how-to-install-virtualbox-on-windows-10-11-desktop-machine)  
- [Mac](https://sloopstash.zohodesk.com/portal/en/kb/articles/how-to-install-virtualbox-on-mac-desktop-machine)
- [Linux Ubuntu](https://sloopstash.zohodesk.com/portal/en/kb/articles/how-to-install-virtualbox-on-linux-ubuntu-18-04-desktop-machine)


## Install and configure Git Bash
- [Windows 10/11](https://sloopstash.zohodesk.com/portal/en/kb/articles/how-to-install-configure-git-bash-on-windows-10-11-desktop-machine)  
>  If you have a host machine that runs Linux Ubuntu or Mac operating system, then you don't need to install Git Bash. You can use the default terminal to run commands.  
  

## Install Vagrant 
- [Windows 10/11](https://sloopstash.zohodesk.com/portal/en/kb/articles/how-to-install-vagrant-on-windows-10-11-desktop-machine)  
- [Mac](https://sloopstash.zohodesk.com/portal/en/kb/articles/how-to-install-vagrant-on-mac-desktop-machine)
- [Linux Ubuntu](https://sloopstash.zohodesk.com/portal/en/kb/articles/how-to-install-vagrant-on-linux-ubuntu-18-04-desktop-machine)  

## Download Linux starter-kit 

**Windows 10/11**  
```ruby
# Download Linux starter-kit from GitHub to local filesystem path.
$ git clone https://github.com/sloopstash/kickstart-linux.git /opt/kickstart-linux  
  
# Change ownership of Linux starter-kit directory.
$ sudo chown -R $USER:$USER /opt/kickstart-linux

```    
**Mac**
```ruby  
# Install Git.
$ brew install git

# Download Linux starter-kit from GitHub to local filesystem path.
$ sudo git clone https://github.com/sloopstash/kickstart-linux.git /opt/kickstart-linux

# Change ownership of Linux starter-kit directory.
$ sudo chown -R $USER /opt/kickstart-linux

```   
**Linux Ubuntu**  
```ruby
# Install Git.
$ sudo apt install git

# Download Linux starter-kit from GitHub to local filesystem path.
$ sudo git clone https://github.com/sloopstash/kickstart-linux.git /opt/kickstart-linux  

# Change ownership of Linux starter-kit directory.
$ sudo chown -R $USER:$USER /opt/kickstart-linux

```   

> [!TIP]
> > To build VM's disable secure boot and enable virtualization in  BIOS settings. Entering the machine BIOS settings depends upon your brand and model, so please check the internet to find perfect way to do it. This has to be done in all sort of host machines whether Linux, Unix, or Windows.

