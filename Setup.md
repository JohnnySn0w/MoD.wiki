## Base Reqs
1. Make sure you have Git setup with GitHub.
2. Clone the repo to your local machine
(optional) setup an ssh key or other verification method with GitHub so your commits are nice n secure.
## Vagrant Setup
*Vagrant is a virtual machine provisioner that makes setup of a homogenous dev environment trivial for us.*
1. Install Vagrant for your system (this may also require you to install VirtualBox if it isn't already installed). There are installers for most major distributions on the vagrant website.
2. From inside the repo on your terminal, type `vagrant up`. This will run the vagrantfile, installing and setting up the vm. This will take a while, like probably 10-15 minutes, and doesn't always look like it's doing something.
3. This will leave some residual changes in the vm, so `vagrant reload` to restart the vm.
4. You can now `vagrant ssh` into the vm. This should drop you into the `/vagrant` folder in the machine, where the project is. ***Anything you do in this folder will be replicated on the host machine***, as it is a **shared folder**.
## Inside Vagrant
1. run `make dependencies`. This installs the node packages for everything.
2. run `make setDynamo`. This runs the serverless (cool word for a thing) dynamo instance. 