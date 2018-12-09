# Initial Setup
1. Make sure you have Git setup with GitHub.
2. Clone the repo to your local machine
## Vagrant Setup
*Vagrant is a virtual machine provisioner that makes setup of a homogenous dev environment trivial for us.*
1. Install Vagrant for your system (this may also require you to install VirtualBox if it isn't already installed). There are installers for most major distributions on the vagrant website.
2. From inside the repo on your terminal, type `vagrant up`. This will run the vagrantfile, installing and setting up the vm. This will take a while, like probably 10+ minutes, and doesn't always look like it's doing something.
3. This will leave some residual changes in the vm, so `vagrant reload` to restart the vm.
4. You can now `vagrant ssh` into the vm. This should drop you into the `/vagrant` folder in the machine, where the project is. ***Anything you do in this folder will be replicated on the host machine***, as it is a **shared folder**.

## Docker Verify
1. Verify that the dynamo container exists using `docker ps -a`. This will list all the containers, including ones that are off. 