# Initial Setup
1. Make sure you have Git setup.
2. Clone the repo to your local machine
## Vagrant Setup
*Vagrant is a virtual machine provisioner that makes setup of a homogenous dev environment trivial for us.*
1. Install Vagrant for your system (this may also require you to install VirtualBox if it isn't already installed). There are installers for most major distributions on the vagrant website.
2. From inside the repo on your terminal, type `vagrant up`. This will run the vagrantfile, installing and setting up the vm.
3. You can now `vagrant ssh` into the vm. This should drop you into the `/vagrant` folder in the machine, where the project is. ***Anything you do in this folder will be replicated on the host machine***, as it is a **shared folder**.
