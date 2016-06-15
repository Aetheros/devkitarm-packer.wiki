Installing this box is stupidly simple, there is only a few prequisites to be checked.

# 0. Setting up your PC

### Linux/Mac
1. Make sure that you can execute either VMWare (paid) or VirtualBox (free) on your system and that it's compatible with Vagrant
2. Download Vagrant if you can't install it through a package manager ([link](https://www.vagrantup.com/downloads.html))
3. Install Vagrant and follow the Installer instructions

### Windows
1. Make sure that your System supports hardware virtualization and that Hyper-V is disabled
2. Download Vagrant ([link](https://www.vagrantup.com/downloads.html))
3. Install Vagrant 
4. Reboot or add it to your Path manually if you know what you're doing.

# 1. Setting up the Box
1. Create a directory somewhere you feel safe about
2. Open some kind of command line application
3. Open the command line application
4. Type `vagrant init Aetheros/devkitarm` or `vagrant init Aetheros/devkitarm-64` depending on your desired vm type
5. Enter `vagrant box add Aetheros/devkitarm` or `vagrant box add Aetheros/devkitarm-64` depending on Step 4
6. Enter vagrant up and wait, you may have to install virtualbox since vagrant uses a specific verison of it.